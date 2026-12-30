# 5. Debugging SQL and API mismatches

[Previous](4_API_to_Database_Validation.md) · [Day 5 guide](README.md) · [Practice](Practice.md#lesson-5) · [Day 6](../06_GenAI_Fundamentals/README.md)

## The API says zero and your query says one. Which one is wrong?

Start by finishing the sentence “one what?” An order with one pending refund has one attempt and zero settled refunds. The API and query may each be counting exactly what they were asked to count. Find the intended definition before changing either one.

| What you observe | How to interpret it |
|---|---|
| The base query returns no order | Check environment, fixture creation, order key and transaction visibility. |
| The order exists but disappears after a status filter | Inspect the left join. A WHERE condition on the child can remove the parent you meant to keep. |
| The order is present but the amount doubled after another join | List the detail IDs on both sides and look for repeated pairs before adding DISTINCT. |

**Try it yourself**

Would you add a five-second delay whenever the database disagrees with the response?

**Check your reasoning**

Only wait when the product allows delayed visibility. Define a deadline and poll for the specific state. If the contract promises immediate visibility, record the first mismatch. A later match should not erase it.

### A sample interview answer

> I reproduce with one known order, verify the environment and keys, then add joins and filters one at a time. I compare raw rows before totals and check when the data should become visible. I report the smallest query that demonstrates the mismatch and its expected result.

---

## Worked examples

Start with the O-12 example. Write separate assertions for “the order exists” and “its settled count is zero.” The final replay uses a sequence of observations, so no real sleep is needed.

**Prerequisites** — Day 5 joins, subqueries, transactions, and API-to-database validation.

**Setup** — Python 3.10+ and the standard-library `sqlite3` module. Use only the given in-memory fixtures. No real database, live service, or customer data is involved.

## 1. Start with a failure that looks like a product defect

A returns API displays “0 settled refunds” for order `O-12`. The automation report says “expected 1.” A developer says the order was never seeded. Which is right?

You cannot tell from those two numbers. First name the assertion:

> For a fixture-backed order with one **pending** refund, the order details response should report zero **settled** refunds, and the reporting query should still return exactly one row for the order.

This is two assertions: keep the parent order, and count only settled children. An order not returned at all is not the same observation as an order returned with zero settled refunds. Likewise, a test double with an empty database is not proof the actual business rule failed.

### Start with the smallest data you can reason about

Save as `debug_01_identity.py`.

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:")) as db:
    db.execute("CREATE TABLE orders (id TEXT PRIMARY KEY)")
    db.execute("INSERT INTO orders VALUES ('O-12')")
    expected_id = "O-12"
    id_from_test = "O-21"

    for order_id in [expected_id, id_from_test]:
        row = db.execute(
            "SELECT id FROM orders WHERE id = ?", (order_id,)
        ).fetchone()
        print(order_id, "present" if row is not None else "missing")
```

Run `python debug_01_identity.py`. Expected:

```text
O-12 present
O-21 missing
```

A wrong test input can produce a valid lookup for the wrong entity. Always pin identifiers before inspecting aggregates. The bound parameter is data; the SQL statement is unchanged. In a real authorized QA environment, check environment, database/schema, build revision, fixture label, IDs, and time before declaring a mismatch. Do not dump a real database record into a bug report to make this check.

## 2. Isolate the query before blaming the API

Here is a query that looks plausible but drops orders with no settled children.

Save as `debug_02_join.py`.

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:")) as db:
    db.executescript("""
        CREATE TABLE orders (id TEXT PRIMARY KEY);
        CREATE TABLE refunds (id TEXT PRIMARY KEY, order_id TEXT, status TEXT);
        INSERT INTO orders VALUES ('O-11'), ('O-12'), ('O-13');
        INSERT INTO refunds VALUES ('R-1','O-11','settled'),
                                   ('R-2','O-11','settled'),
                                   ('R-3','O-12','pending');
    """)

    wrong = """
        SELECT o.id, COUNT(r.id)
        FROM orders o LEFT JOIN refunds r ON r.order_id = o.id
        WHERE r.status = 'settled'
        GROUP BY o.id ORDER BY o.id
    """
    right = """
        SELECT o.id, COUNT(r.id)
        FROM orders o LEFT JOIN refunds r
          ON r.order_id = o.id AND r.status = 'settled'
        GROUP BY o.id ORDER BY o.id
    """
    print("WHERE:", db.execute(wrong).fetchall())
    print("ON:   ", db.execute(right).fetchall())
```

Expected:

```text
WHERE: [('O-11', 2)]
ON:    [('O-11', 2), ('O-12', 0), ('O-13', 0)]
```

Trace `O-12`. In the first query, it joins to its pending child, then the `WHERE` predicate removes the row. In the second query, the pending child doesn't meet the join predicate, so the left join preserves the order with null child columns. `COUNT(r.id)` counts only non-null IDs; `COUNT(*)` would count the placeholder row as one. `O-13` has no children at all, but both O-12 and O-13 correctly have a settled count of zero.

### Pause and predict

You change the second query to `COUNT(*)`. Which orders now get the wrong count? O-12 and O-13. O-11 still has two settled child rows. A regression that asserts only O-11 would miss the mistake.

## 3. Check the grain before adding DISTINCT

The **grain** of a table says what one row represents. An order can have more than one refund and more than one event. If you join both detail tables and then sum refund amounts without grouping the two sides first, each refund can be repeated once per event.

Save as `debug_03_multiplication.py`.

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:")) as db:
    db.executescript("""
        CREATE TABLE refunds (id TEXT, order_id TEXT, amount_minor INTEGER);
        CREATE TABLE order_events (id TEXT, order_id TEXT);
        INSERT INTO refunds VALUES ('R1','O1',250), ('R2','O1',250);
        INSERT INTO order_events VALUES ('E1','O1'), ('E2','O1'), ('E3','O1');
    """)
    print("Joined rows:", db.execute("""
        SELECT COUNT(*) FROM refunds r JOIN order_events e USING (order_id)
    """).fetchone()[0])
    print("Wrong joined amount:", db.execute("""
        SELECT SUM(r.amount_minor) FROM refunds r JOIN order_events e USING (order_id)
    """).fetchone()[0])
    print("Wrong DISTINCT values:", db.execute("""
        SELECT SUM(DISTINCT r.amount_minor) FROM refunds r JOIN order_events e USING (order_id)
    """).fetchone()[0])
    print("Correct refund amount:", db.execute("""
        SELECT SUM(amount_minor) FROM refunds WHERE order_id = ?
    """, ("O1",)).fetchone()[0])
```

Expected:

```text
Joined rows: 6
Wrong joined amount: 1500
Wrong DISTINCT values: 250
Correct refund amount: 500
```

There are two real refunds of 250. They are not duplicates just because the values are equal. `SUM(DISTINCT amount_minor)` drops one legitimate payment. To add event information to an order-level report, aggregate refund totals to one row per order and event counts to one row per order **before** joining those aggregates. Compare an independently computed control total for one order against the report. To debug ordering, add an explicit `ORDER BY` to diagnostic queries rather than trusting whatever order the engine returns.

## 4. Timing: when to wait, and when waiting hides a bug

Some APIs guarantee synchronous visibility. If an API says a refund is settled and the contract requires an immediate read to reflect that status, the first stale read is a defect candidate. Polling until green would hide it. Other APIs return an accepted status and document a bounded propagation period. In that case use a bounded polling observation and retain the last result.

Save as `debug_04_poll.py` and run `python debug_04_poll.py`. The example simulates successive reads without a running service or a real delay.

```python
from itertools import islice

def verify_visibility(reads, allowed_polls):
    last = "none"
    for attempt, status in enumerate(islice(reads, allowed_polls), start=1):
        if status == "settled":
            return f"confirmed at observation {attempt}"
        last = status
    return f"not confirmed; last observation: {last}"

trace = ["pending", "pending", "settled"]
print("Immediate:", verify_visibility(trace, 1))
print("Bounded:", verify_visibility(trace, 3))
print("Expired:", verify_visibility(["pending", "pending"], 2))
```

Expected:

```text
Immediate: not confirmed; last observation: pending
Bounded: confirmed at observation 3
Expired: not confirmed; last observation: pending
```

The same observations produce different verdicts under different contracts. A timeout is not a pass. This toy harness uses an observation count as a simple illustration; a real polling test also enforces an elapsed deadline, validates identity on each read, and avoids unbounded retries. If the state never reaches the target, include the observed status and timing in a minimal evidence note. If the record was absent altogether, distinguish that from the explicit business status `pending`.

### Do not compare results from different transaction contexts

A second reason for temporary absence is the test itself. If the seed write is uncommitted in connection A and your application reads through connection B, B usually cannot see that uncommitted row. Similarly, two independent connections to SQLite `:memory:` each have their own private database by default. In both cases the symptom is a missing record, but waiting in B will not fix a never-committed write or an entirely different database. Describe where setup happened and what read source your test queried before naming a timing defect.

Suppose setup logs “created O-12,” the API says “not found,” and a query on the setup connection finds O-12.

1. Check whether setup and the API use the same database.
2. Identify which connection wrote the row and whether another connection could see it yet.
3. Reproduce in a disposable test environment with explicit transaction boundaries. Record which observation changes.

If the suite relies on rollback for isolation, adding a commit could leak data into another test. Design the fixture so the service can see the intended rows and cleanup still works.

For a service that reads a replica, prefer the read source specified in the test contract. Changing your validation query from a replica to a primary merely to turn tests green may hide an actual user-visible lag problem. If you use both for diagnosis, document which source each observation represents and why the expectation differs.

### A debugging order you can actually use

1. Restate the contract, including whether the read is instant or eventually consistent.
2. Confirm test revision, fixture setup, exact IDs, and the authorized test environment.
3. Trace one record through raw response, parsed fields, and a narrow read-only query.
4. Compare row grain, inclusion rules, null treatment, and status filters.
5. Verify timing using the agreed contract and record the first observable divergence.
6. Add the smallest useful regression test once the layer is understood.

For an AI-generated test report, “passed” is an assertion made by the report. Verify the actual record or run evidence if the user asked for proof of execution. A trace alone can show an operation was attempted, not that the external state matches the claim.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Identity | Check test input, environment, fixture and correlation first |
| Grain | Name what one row means before aggregating |
| Left join filter | Match eligible child rows in ON if parents must survive |
| Zero vs absent | No matching children is not an unknown order |
| DISTINCT | Equal value does not guarantee duplicate business identity |
| Timing | Poll only under a documented asynchronous contract |
| Evidence | Record minimal actual vs expected and the first divergent layer |

[Open the assignment and quiz](Practice.md#lesson-5)

[Previous](4_API_to_Database_Validation.md) · [Day 5 guide](README.md) · [Practice](Practice.md#lesson-5) · [Day 6](../06_GenAI_Fundamentals/README.md)

