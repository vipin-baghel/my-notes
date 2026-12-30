# 2. Subqueries and aggregates

[Previous](1_SQL_Joins_and_Grain.md) · [Day 5 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Transactions_and_Test_Isolation.md)

## How do you list each order with at least one settled refund exactly once?

Use **EXISTS** when the question is whether a matching row exists. Use an aggregate such as **SUM** when you need the amount. For this lesson O1 has settled refunds of 400 and 200. Both belong to one order.

| What you observe | How to interpret it |
|---|---|
| Join orders to settled refund rows | You get two matching pairs for O1. That is useful for investigating the individual refunds. |
| Select orders where a matching settled refund exists | O1 appears once because the outer query visits the order once. |
| Group settled refunds by order and sum their amounts | O1 has a settled total of 600. Compare it with the order total of 1,000. |

**Try it yourself**

A subquery used by `NOT IN` includes NULL. Why might an expected order disappear?

**Check your reasoning**

For a value with no equal match, comparing against NULL can leave the condition unknown. WHERE keeps only true results. A correlated NOT EXISTS lets you express the absence of a matching row directly.

### A sample interview answer

> I use EXISTS for presence, NOT EXISTS for absence and GROUP BY for totals. I filter individual rows with WHERE and groups with HAVING. I test repeated children, missing references and NULLs because they can change counts unexpectedly.

---

## Worked examples

Create `aggregate_fixture.py` in its own folder. Read the outer query first, then ask which inner rows match the current order. The two lessons deliberately use different refund amounts.

**Prerequisites** — Day 5 Lesson 1, especially grain, nullable join results, and group counts.

**Setup** — Python 3.10+ with built-in SQLite. Open a practice folder and create the fixture file first. The examples each open an independent in-memory database and require no external access. All orders and amounts are made up.

## 1. Is the question about evidence or about orders?

Imagine a support reviewer needs a list of orders that have at least one **settled** refund. O1 has two settled rows. The reviewer needs to see O1 once, not twice. “Show me the matching refund records” would be a different request. You learned in Lesson 1 that an inner join returns pairs. A **subquery** is a query nested inside another. Here we can use it to decide whether to keep an order, without adding child rows to the output.

### Create the practice fixture

Save as `aggregate_fixture.py`. O1 has two settled refunds; O2 has one pending; O3 has no attempts; O4 has a failed attempt. The local import column permits a null order ID on purpose: it represents an unlinked staging row, not a valid refund assigned to an order. The same provider reference can appear for two different providers, but the checker will treat repeats **within one provider** as suspect.

```python
import sqlite3

def make_db():
    db = sqlite3.connect(":memory:")
    db.executescript("""
        CREATE TABLE orders (
            id TEXT PRIMARY KEY NOT NULL,
            total_minor INTEGER NOT NULL
        );
        CREATE TABLE refunds (
            id TEXT PRIMARY KEY NOT NULL,
            order_id TEXT,
            amount_minor INTEGER NOT NULL,
            status TEXT NOT NULL,
            provider TEXT NOT NULL,
            provider_ref TEXT
        );
        INSERT INTO orders VALUES
            ('O1', 1000), ('O2', 700), ('O3', 800), ('O4', 500);
        INSERT INTO refunds VALUES
            ('R1', 'O1', 400, 'settled', 'alpha', 'X'),
            ('R2', 'O1', 200, 'settled', 'alpha', 'Y'),
            ('R3', 'O2', 700, 'pending', 'alpha', NULL),
            ('R4', 'O4', 50, 'failed', 'beta', 'X'),
            ('R5', NULL, 25, 'pending', 'beta', NULL);
    """)
    return db
```

The amounts are integer minor units. `status` is required in this fixture, so every row's status is known. `provider_ref` and `order_id` have separate meanings: a missing provider reference does not mean the attempt is absent, and a missing order ID doesn't make the row belong to whichever order happens to lack attempts.

## 2. EXISTS: ask whether a matching child is present

Save as `01_has_settled.py` and run `python 01_has_settled.py`.

```python
from contextlib import closing
from aggregate_fixture import make_db

with closing(make_db()) as db:
    matched_attempts = db.execute("""
        SELECT o.id, r.id
        FROM orders AS o JOIN refunds AS r ON r.order_id = o.id
        WHERE r.status = 'settled'
        ORDER BY o.id, r.id
    """).fetchall()
    matched_orders = db.execute("""
        SELECT o.id
        FROM orders AS o
        WHERE EXISTS (
            SELECT 1 FROM refunds AS r
            WHERE r.order_id = o.id AND r.status = 'settled'
        )
        ORDER BY o.id
    """).fetchall()

print("Matched attempt rows:", matched_attempts)
print("Orders with evidence:", matched_orders)
```

```text
Matched attempt rows: [('O1', 'R1'), ('O1', 'R2')]
Orders with evidence: [('O1',)]
```

- The inner query uses `o.id` from the outer query. That's what makes it **correlated**. To reason about the result, mentally substitute each current order's ID.
- `SELECT 1` doesn't count the rows or return a status to the outer result. `EXISTS` asks only whether there is at least one row. Changing the projection to `SELECT r.id` would not change the answer here.
- O1 qualifies because it has matching records; the outer order table still supplies one O1 row. O2 has a refund but not a settled one, so it doesn't qualify.
- Removing `r.order_id = o.id` would change the meaning to “there is a settled refund somewhere.” All orders would qualify if any did. Keep the correlation visible and use positive and negative orders in the same local dataset.

**Pause and predict:** If you insert a third settled refund for O1 only, which printed list grows? The joined attempt list. The existence-filtered order list stays the same. The contract asked about evidence per parent, not a count.

### Negation must name exactly what is absent

Save as `02_absence.py`.

```python
from contextlib import closing
from aggregate_fixture import make_db

with closing(make_db()) as db:
    no_settled = db.execute("""
        SELECT o.id FROM orders AS o
        WHERE NOT EXISTS (
            SELECT 1 FROM refunds AS r
            WHERE r.order_id = o.id AND r.status = 'settled'
        )
        ORDER BY o.id
    """).fetchall()
    no_attempts = db.execute("""
        SELECT o.id FROM orders AS o
        WHERE NOT EXISTS (
            SELECT 1 FROM refunds AS r WHERE r.order_id = o.id
        )
        ORDER BY o.id
    """).fetchall()

print("No settled refund:", no_settled)
print("No attempts:", no_attempts)
```

Run `python 02_absence.py`.

```text
No settled refund: [('O2',), ('O3',), ('O4',)]
No attempts: [('O3',)]
```

O2 and O4 have evidence, just not the qualifying status. O3 has no matching rows at all. If a requirement says “pending only,” neither query is sufficient: require at least one pending attempt **and** no attempt with a different status. The first check excludes an order with zero attempts. Without it, “no bad attempt” is true for an empty set, which might violate the report contract. If a real schema permits a missing status, decide how to classify it explicitly; `status <> 'pending'` alone does not consider a null status non-pending.

## 3. NOT IN and the unknown result

SQL compares values using true, false, and **unknown**. `NULL` represents something missing or unknown. “O3 differs from O1” is true; “O3 differs from a value we don't know” is itself unknown. A `WHERE` filter keeps true, not false or unknown.

Save as `03_not_in_null.py`.

```python
from contextlib import closing
from aggregate_fixture import make_db

with closing(make_db()) as db:
    truth = db.execute("SELECT 'O3' NOT IN ('O1', NULL)").fetchone()[0]
    using_not_in = db.execute("""
        SELECT id FROM orders
        WHERE id NOT IN (SELECT order_id FROM refunds)
        ORDER BY id
    """).fetchall()
    using_exists = db.execute("""
        SELECT o.id FROM orders AS o
        WHERE NOT EXISTS (
            SELECT 1 FROM refunds AS r WHERE r.order_id = o.id
        )
        ORDER BY o.id
    """).fetchall()
    invalid_links = db.execute("""
        SELECT id FROM refunds WHERE order_id IS NULL ORDER BY id
    """).fetchall()

print("Truth value in Python:", truth)
print("NOT IN:", using_not_in)
print("NOT EXISTS:", using_exists)
print("Unlinked refund rows:", invalid_links)
```

Run `python 03_not_in_null.py`.

```text
Truth value in Python: None
NOT IN: []
NOT EXISTS: [('O3',)]
Unlinked refund rows: [('R5',)]
```

For O3, comparing against NULL gives an unknown result. None of the other keys match. SQL therefore cannot conclude that `NOT IN` is true, and the row drops out.

`NOT EXISTS` asks whether any child actually matches O3. None does, so O3 stays. Report the unlinked R5 separately. For this particular query, `NOT IN` also works if both the outer key and every key returned by the subquery are guaranteed non-null.

**Pause and predict:** If the outer orders also allowed a null ID, would that row belong in a list of valid orders without refunds? `NOT EXISTS` can retain it because it can't match. A correct test should require a real parent identity as part of its contract, not silently treat an invalid parent as a clean business case.

## 4. Aggregates: filter details and then filter groups

An **aggregate** summarizes a set of rows: `COUNT` counts, `SUM` adds, and `MAX` finds the largest. `GROUP BY` defines which rows form each group. `WHERE` decides which detail rows enter the grouping. `HAVING` checks the groups after aggregation. Ask “what identifies a group” before writing a duplicate query. In our contract `X` can occur on both alpha and beta, but cannot repeat within alpha.

### Use one known duplicate to test your checker

Save as `04_reference_groups.py`.

```python
from contextlib import closing
from aggregate_fixture import make_db

duplicate_refs = """
    SELECT provider, provider_ref, COUNT(*) AS copies
    FROM refunds
    WHERE provider_ref IS NOT NULL
    GROUP BY provider, provider_ref
    HAVING COUNT(*) > 1
    ORDER BY provider, provider_ref
"""

with closing(make_db()) as db:
    print("Before:", db.execute(duplicate_refs).fetchall())
    db.execute(
        "INSERT INTO refunds VALUES (?, ?, ?, ?, ?, ?)",
        ("R6", "O1", 100, "settled", "alpha", "X"),
    )
    print("After:", db.execute(duplicate_refs).fetchall())
```

Run `python 04_reference_groups.py`.

```text
Before: []
After: [('alpha', 'X', 2)]
```

`WHERE` removes rows without meaningful provider references. The pair `(provider, provider_ref)` defines the group; grouping by reference alone would falsely report a collision between alpha and beta. `HAVING COUNT(*) > 1` retains only the repeated groups. The placeholder arguments bind values, not column names or SQL clauses. The new R6 row is a deliberate local defect that verifies the checker sees the exact offender. A checker that always returned an empty list would pass the first assertion and fail the second. This is why you need a **positive detection control**, not just the absence of errors.

### Compare settled totals to the right parent

Save as `05_over_refund.py`. A common table expression (CTE) is a named query scoped to one SQL statement. Its result here has one row per refunded order. The outer query then compares the grouped settled sum to the order's total.

```python
from contextlib import closing
from aggregate_fixture import make_db

violations = """
    WITH settled AS (
        SELECT order_id, SUM(amount_minor) AS refunded
        FROM refunds
        WHERE status = 'settled' AND order_id IS NOT NULL
        GROUP BY order_id
    )
    SELECT o.id, o.total_minor, s.refunded
    FROM orders AS o
    JOIN settled AS s ON s.order_id = o.id
    WHERE s.refunded > o.total_minor
    ORDER BY o.id
"""

with closing(make_db()) as db:
    print("Baseline:", db.execute(violations).fetchall())
    db.execute("INSERT INTO refunds VALUES ('R6','O1',400,'settled','alpha','Z')")
    print("Exact threshold:", db.execute(violations).fetchall())
    db.execute("UPDATE refunds SET amount_minor = 401 WHERE id = 'R6'")
    print("One unit over:", db.execute(violations).fetchall())
```

Run `python 05_over_refund.py`.

```text
Baseline: []
Exact threshold: []
One unit over: [('O1', 1000, 1001)]
```

O1 starts at 600 against its order total of 1,000, then climbs to 1,000, then 1,001. Only the last state violates `>`. The join is appropriate because this report asks for violations, not every order. A totals dashboard would instead preserve parents through a left join and choose an explicit zero convention. Note that `SUM` of an empty qualifying set can be null even though `COUNT(*)` is zero; don't let Python or SQL quietly turn that into a business decision without defining it.

## Quick revision sheet

| Concept | Remember |
|---|---|
| `EXISTS` | A matching row qualifies the parent without fanout |
| `NOT EXISTS` | Absence of the specific child condition |
| Correlation | Link the subquery to the current outer row |
| `NOT IN` and null | A missing inner key can produce unknown |
| `WHERE` vs. `HAVING` | Detail input filter vs. aggregated group filter |
| CTE | Name and inspect an intermediate result at its intended grain |
| Positive detection control | Seed a known local fault and verify the exact evidence |

References: [SQLite expressions](https://www.sqlite.org/lang_expr.html) and [SQLite aggregate functions](https://www.sqlite.org/lang_aggfunc.html).

[Open the assignment and quiz](Practice.md#lesson-2)

[Previous](1_SQL_Joins_and_Grain.md) · [Day 5 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Transactions_and_Test_Isolation.md)

