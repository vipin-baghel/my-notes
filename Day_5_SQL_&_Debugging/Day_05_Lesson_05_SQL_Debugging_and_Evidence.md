# Day 5 -- SQL and Debugging for SDET 3 / GenAI Quality Engineer

## Lesson 5: SQL Debugging and Evidence

### Learning objectives

By the end of this lesson, you should be able to:

- Separate setup failure, a broken validation query, delayed state, and a product defect.
- Trace a synthetic API result to the right database records without assuming first-match means correct-match.
- Diagnose a row-count discrepancy by looking at the grain of each table.
- Use a bounded state check only when the written contract permits eventual consistency.
- Write a small, reproducible defect report and an independent regression test.

**Prerequisites:** Day 5 joins, subqueries, transactions, and API-to-database validation. **Setup:** Python 3.10+ and the standard-library `sqlite3` module. Use only the given in-memory fixtures. No real database, live service, or customer data is involved.

------------------------------------------------------------------------

## 1. Start with a failure that looks like a product defect

A returns API displays “0 refund attempts” for order `O-12`. The automation report says “expected 1.” A developer says the order was never seeded. Which is right?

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 4. Timing: when to wait, and when waiting hides a bug

Some APIs guarantee synchronous visibility. If an API says a refund is settled and the contract requires an immediate read to reflect that status, the first stale read is a defect candidate. Polling until green would hide it. Other APIs return an accepted status and document a bounded propagation period. In that case use a bounded polling observation and retain the last result.

The next example simulates successive reads. It does not start a service or sleep.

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

Work through this diagnosis without touching the database: setup logs say `fixture created O-12`, the API returns not-found, and a debug SELECT through the same setup connection shows O-12. This is useful but not conclusive; you still don't know that the service used the same committed store. In a disposable test environment, make the write boundary explicit, verify the application points to the intended fixture store, and then repeat the same request. Report which observation changed. If transactions are deliberately rolled back to isolate tests, design your regression so the setup and observation share the intended transaction boundaries, rather than adding a commit that leaks fixtures into other tests.

For a service that reads a replica, prefer the read source specified in the test contract. Changing your validation query from a replica to a primary merely to turn tests green may hide an actual user-visible lag problem. If you use both for diagnosis, document which source each observation represents and why the expectation differs.

### A debugging order you can actually use

1. Restate the contract, including whether the read is instant or eventually consistent.
2. Confirm test revision, fixture setup, exact IDs, and the authorized test environment.
3. Trace one record through raw response, parsed fields, and a narrow read-only query.
4. Compare row grain, inclusion rules, null treatment, and status filters.
5. Verify timing using the agreed contract and record the first observable divergence.
6. Add the smallest useful regression test once the layer is understood.

For an AI-generated test report, “passed” is an assertion made by the report. Verify the actual record or run evidence if the user asked for proof of execution. A trace alone can show an operation was attempted, not that the external state matches the claim.

------------------------------------------------------------------------

## 5. Practical exercise: build a reproducible diagnosis

In a new `test_sql_debugging.py` file, create a fixture with:

- `O-A`: two settled refunds with the same amount plus one pending refund.
- `O-B`: one pending refund and no settled refunds.
- `O-C`: no refund records.
- Two order events for `O-A`.

Use SQLite `:memory:`. First confirm every order exists. Separately report settled count and settled total for each order. Add the event count without doubling the totals. Introduce the two bugs from Sections 2 and 3 one at a time and record the evidence.

### Starter template

```python
import sqlite3
from contextlib import closing


def read_report(db, order_id):
    # TODO: preserve the parent and aggregate at the correct grain.
    # Return a tuple (settled_count, settled_minor, event_count) or None for unknown ID.
    raise NotImplementedError


def verify_case(db, order_id, expected):
    actual = read_report(db, order_id)
    assert actual == expected, f"{order_id}: expected {expected}, observed {actual}"


def exercise():
    with closing(sqlite3.connect(":memory:")) as db:
        # TODO: create and seed your synthetic tables.
        # TODO: assert known orders, an unknown order, and a faulty-query guard.
        raise NotImplementedError
```

### Expected behavior

If each settled refund for O-A is 250 minor units, the result must be `(2, 500, 2)`. O-B and O-C have zero settled counts and totals; they are still valid result rows. An unknown order must be distinct from an order with zeros. Include a simulated pending-to-settled trace and explain whether it passes under a synchronous contract versus a bounded asynchronous one.

### Write a defect note after you isolate the layer

Use these fields: **summary, contract, synthetic setup, one reproducing step, actual versus expected, evidence, likely layer, and suggested regression**. Write “the report query returns six joined rows when two refunds should contribute” instead of “the database is broken.” If you changed two things before the failure went away, repeat the experiment one change at a time before claiming causality.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What should you verify before comparing two totals?**  
A. Only the formatter · B. Environment, identity, and contract · C. The test name · D. Count parity alone

**Q2. A LEFT JOIN drops parents when a condition on child status is put in WHERE. Why?**  
A. Every left join is inner · B. Only primary keys can filter rows · C. The condition removes rows without a matching settled child after the join · D. COUNT changes input values

**Q3. Why could SUM(DISTINCT amount) be wrong for duplicate join rows?**  
A. Equal actual refunds can both be legitimate · B. DISTINCT never removes a value · C. SUM takes strings only · D. The precision always changes

**Q4. API contract says results are visible immediately. Should the test poll until stale data becomes correct?**  
A. Always · B. Only on Sundays · C. Use unbounded retries · D. No; doing so can hide a contract failure

**Q5. A bounded asynchronous check misses its deadline. What's the defensible conclusion?**  
A. Pass · B. Not confirmed within the deadline · C. It must never occur · D. Ignore the case

**Q6. A test ran a query for the wrong order ID. What first evidence matters?**  
A. The exact synthetic ID and fixture provenance · B. Only the row count · C. An unrelated query · D. Every database row

### Answer key

1. **B.** Same shape or totals cannot rescue mismatched sources.
2. **C.** The filter acts after the join. Put it at the matching boundary if you need all parents.
3. **A.** Separate logical results can share a numeric amount.
4. **D.** Verify the timing contract, not just eventual agreement.
5. **B.** A bounded observation cannot prove "never"; it can show the requirement wasn't established.
6. **A.** Trace identity from input to fixture and observation.

### Conceptual interview questions

1. Walk through a report that shows a doubled total only for orders with several events. How would you expose the earliest wrong layer?
2. How would you show the difference between “order absent,” “order present but no settled refund,” and “refund settling asynchronously”?
3. What would go in a minimal redacted bug report, and what evidence would you keep out of it?

------------------------------------------------------------------------

## 7. Lesson 5 pass criteria

- [ ] Show a wrong ID or fixture comparison without mistaking it for a product defect.
- [ ] Reproduce an ON-versus-WHERE difference and explain zero vs absent.
- [ ] Demonstrate row multiplication, including why DISTINCT on the amount fails.
- [ ] Demonstrate synchronous versus bounded asynchronous expectations.
- [ ] Submit practical fixture, queries, failure evidence, and the regression check.
- [ ] Score at least **5/6** and answer the three open questions.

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

**End of Lesson 5 -- SQL Debugging and Evidence for SDET.**

