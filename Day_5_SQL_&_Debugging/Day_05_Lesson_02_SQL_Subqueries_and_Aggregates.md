# Day 5 -- SQL and Debugging for SDET 3 / GenAI Quality Engineer

## Lesson 2: SQL Subqueries and Aggregates

### Learning objectives

By the end you should be able to write correlated `EXISTS` and `NOT EXISTS` checks, explain why nulls can make `NOT IN` drop rows, distinguish `WHERE` from `HAVING`, and build a test that proves financial exceptions don't disappear inside a total. You will use a deliberately bad local row to show that your checker can detect an actual violation.

**Prerequisite:** Day 5 Lesson 1, especially grain, nullable join results, and group counts.  
**Setup:** Python 3.10+ with built-in SQLite. Open a practice folder and create the fixture file first. The examples each open an independent in-memory database and require no external access. All orders and amounts are made up.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

The fixture has a null value in the subquery's returned keys. For O3, no equal value is found, but the unknown member prevents `NOT IN` from becoming true. The correlated `NOT EXISTS` instead asks whether an actual equal row exists; a comparison that is unknown does not constitute a match. This does **not** mean you should ignore R5. Report unlinked keys separately when the system must reconcile imported attempts. You could also use `NOT IN` with an explicitly non-null subquery and a guaranteed non-null outer key for this specific question. Don't replace nulls with arbitrary matching placeholders, as those can collide with genuine data.

**Pause and predict:** If the outer orders also allowed a null ID, would that row belong in a list of valid orders without refunds? `NOT EXISTS` can retain it because it can't match. A correct test should require a real parent identity as part of its contract, not silently treat an invalid parent as a clean business case.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 5. Practical exercise: Build a refund quality oracle

Using the fixture above, build three independent checks in `practice_subqueries.py`. Make one report for orders with no settled attempts, one for duplicate provider references, and one for settled amounts exceeding order totals. Use new fixtures for each deliberate state change so one check doesn't accidentally seed another.

### Starter template

```python
from contextlib import closing
from aggregate_fixture import make_db

no_settled_sql = """
    -- TODO: correlate the result to each order ID and return each ID once.
"""
duplicate_sql = """
    -- TODO: ignore null references, group by the real uniqueness key,
    -- then keep only duplicate groups.
"""
over_refund_sql = """
    -- TODO: pre-aggregate settled, linked refunds and compare integer totals.
"""

# TODO: assert exact baseline IDs and the empty violation results.
# TODO: seed a reference conflict on a fresh fixture and assert its exact group.
# TODO: seed a separate one-unit over-refund and assert its exact output row.
# TODO: demonstrate the unlinked row can still be found by a separate check.
```

### Expected behavior

The absence query returns `[('O2',), ('O3',), ('O4',)]` by order ID. Both baseline violation outputs are empty. A new linked alpha/X refund creates precisely `('alpha', 'X', 2)` in the reference checker; more pending attempts should not affect the over-refund calculation. In a fresh database, a new O1 settled refund of 401 moves the O1 total to 1,001. The unlinked audit continues to identify R5. Explain why you need deliberate controls and not just these baseline zeros.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What does correlated `EXISTS` test?**

A. Whether at least one match qualifies for the current parent  
B. Whether all values in the child are non-null  
C. How many child rows exist  
D. Whether the selected constant equals the order ID

**Q2. Which order in the fixture has no attempts?**

A. O1  
B. O2  
C. O3  
D. O4

**Q3. Why can a null inside `NOT IN` remove O3?**

A. SQL converts null to the letter O  
B. Comparison becomes unknown rather than true  
C. `ORDER BY` drops null comparisons  
D. O3 is an unlinked refund

**Q4. Which clause filters groups where the computed count exceeds one?**

A. `WHERE`  
B. `FROM`  
C. `ORDER BY`  
D. `HAVING`

**Q5. What is the correct uniqueness group in the provider example?**

A. `provider_ref` only  
B. `(provider, provider_ref)`  
C. `amount_minor`  
D. `status`

**Q6. Why plant a one-unit over-refund in a scratch fixture?**

A. To prove the checker can actually detect a real violation  
B. To force the test to pass without calling it  
C. To make the data representative of actual customers  
D. To fix balances automatically

### Answer key

1. **A.** Correlation ties the inner evidence to the current order.
2. **C.** O2 and O4 have attempts, though neither is settled.
3. **B.** `WHERE` retains only true conditions.
4. **D.** `HAVING` filters after aggregation.
5. **B.** The same reference is allowed across providers in this contract.
6. **A.** A broken checker could produce an empty baseline result forever.

### Conceptual interview questions

1. Explain the difference between “no refund,” “no settled refund,” and “pending only.” Name the controls you'd put in the fixture.
2. A `NOT IN` query suddenly returns no orders after a file import. How do you check the null hypothesis and report the actual unlinked rows?
3. Design a gradeable refund-total validation with a boundary, a known violating control, and exact diagnostics. What would make a report look falsely green?

------------------------------------------------------------------------

## 7. Lesson 2 pass criteria

- [ ] Explain the correlation and predict the grain before running the query.
- [ ] Reproduce the null issue and identify R5 separately.
- [ ] Choose the correct group key and distinguish `WHERE` from `HAVING`.
- [ ] Complete all three practical checks and demonstrate seeded detections.
- [ ] Score **at least 5 of 6** and answer the three interview questions clearly.

**Submit:** Completed practice code, exact ordered outputs or assertions, and your interview answers.

------------------------------------------------------------------------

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

**End of Lesson 2 -- SQL Subqueries and Aggregates.**

References: [SQLite expressions](https://www.sqlite.org/lang_expr.html) and [SQLite aggregate functions](https://www.sqlite.org/lang_aggfunc.html).

