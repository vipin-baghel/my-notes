# Day 5 -- SQL and Debugging for SDET 3 / GenAI Quality Engineer

## Lesson 1: SQL Joins and Grain

### Learning objectives

By the end you should be able to predict rows from inner and left joins, name the grain before writing a query, distinguish a real duplicate from ordinary one-to-many output, and test coverage without dropping empty or pending orders. You will also catch a total inflated by joining two independently repeating tables.

**Prerequisite:** Day 1 dictionaries and counting; basic SQL `SELECT`.  
**Setup:** Python 3.10+ and built-in SQLite. Use a new practice folder. Everything uses a fresh in-memory database; no file or real service is modified. Save the fixture once and each example separately. The output blocks are transcripts, not code.

------------------------------------------------------------------------

## 1. What does one row mean?

A dashboard says “3 orders with refunds.” You open its source and find three refund records: two retries for the same order, and one pending refund for a different order. The chief question isn't “did SQL return three?” It's “three **what**?”

The **grain** of a table or result is what one row represents. One row in the order table is one order. One row in the refund table is one refund attempt. A **primary key** uniquely identifies a row. A **foreign key** identifies the related parent. A parent can have zero, one, or many children even though its own primary key is unique. **Cardinality** describes how many can relate; **fanout** is the multiplication of output rows that results when matching detail repeats.

### Build the practice dataset

Save as `joins_fixture.py`. O1 has two settled attempts, each worth 400 minor units. O2 has a pending attempt, and its provider reference hasn't been assigned. O3 has no refunds. O1 also has two order lines. Using equal refund amounts on purpose lets you catch a tempting but broken “deduplicate the amounts” shortcut later.

```python
import sqlite3


def make_db():
    db = sqlite3.connect(":memory:")
    db.execute("PRAGMA foreign_keys = ON")
    db.executescript("""
        CREATE TABLE orders (
            id TEXT PRIMARY KEY NOT NULL
        );
        CREATE TABLE refunds (
            id TEXT PRIMARY KEY NOT NULL,
            order_id TEXT NOT NULL REFERENCES orders(id),
            status TEXT NOT NULL,
            amount_minor INTEGER NOT NULL,
            provider_ref TEXT
        );
        CREATE TABLE order_lines (
            id TEXT PRIMARY KEY NOT NULL,
            order_id TEXT NOT NULL REFERENCES orders(id),
            item TEXT NOT NULL
        );
        INSERT INTO orders VALUES ('O1'), ('O2'), ('O3');
        INSERT INTO refunds VALUES
            ('R1', 'O1', 'settled', 400, 'PROV-A'),
            ('R2', 'O1', 'settled', 400, 'PROV-B'),
            ('R3', 'O2', 'pending', 500, NULL);
        INSERT INTO order_lines VALUES
            ('L1', 'O1', 'mug'), ('L2', 'O1', 'tea');
    """)
    return db
```

The function returns a new database connection every time. SQLite enforces the foreign keys on this connection because the fixture explicitly enables them. It is impossible to add a refund pointing to a missing order through this fixture without changing the contract or disabling enforcement. A missing *child* such as O3 is allowed; foreign keys don't require every order to have a refund. Treat money as integer minor units throughout this exercise.

------------------------------------------------------------------------

## 2. Inner joins: see the difference between orders and pairs

Save as `01_inner_join.py` and run `python 01_inner_join.py`.

```python
from contextlib import closing
from joins_fixture import make_db

with closing(make_db()) as db:
    rows = db.execute("""
        SELECT o.id AS order_id, r.id AS refund_id
        FROM orders AS o
        INNER JOIN refunds AS r ON r.order_id = o.id
        ORDER BY o.id, r.id
    """).fetchall()

print("Pairs:", rows)
print("Pair count:", len(rows))
print("Distinct order count:", len({order_id for order_id, _ in rows}))
```

```text
Pairs: [('O1', 'R1'), ('O1', 'R2'), ('O2', 'R3')]
Pair count: 3
Distinct order count: 2
```

- `FROM orders AS o` names the order input. `r` is a short name for refunds.
- `ON r.order_id = o.id` creates a pair for each matching refund. O1 matches twice.
- `INNER JOIN` doesn't include an order that has no matching row, so O3 is absent. It does not infer that a pending attempt should be excluded.
- The projection identifies both halves of each pair. Ordering by both IDs makes the transcript repeatable. SQL does not promise the display order without `ORDER BY`.
- Python's `closing` closes the connection when the block ends; it is different from SQLite's connection context manager, which handles transaction outcome without closing the connection.

**Pause and predict:** If a third O1 attempt is added, what changes? Pair count becomes four and distinct order count remains two. A test that conflates them will announce an additional order when it only observed an extra attempt.

When the requirement really says “orders that have at least one refund,” you can project unique order IDs or use `EXISTS` (next lesson). But be careful with `DISTINCT`: it changes the visible result, not the underlying data. If your audit is looking for accidental duplicates, don't erase them before inspecting the relevant IDs.

------------------------------------------------------------------------

## 3. Left joins: keep the orders with no match

Save as `02_left_join.py` and run `python 02_left_join.py`.

```python
from contextlib import closing
from joins_fixture import make_db

with closing(make_db()) as db:
    rows = db.execute("""
        SELECT o.id, r.id, r.provider_ref
        FROM orders AS o
        LEFT JOIN refunds AS r ON r.order_id = o.id
        ORDER BY o.id, r.id
    """).fetchall()

for row in rows:
    print(row)
```

```text
('O1', 'R1', 'PROV-A')
('O1', 'R2', 'PROV-B')
('O2', 'R3', None)
('O3', None, None)
```

A left join preserves every left-side record. O3 gets one output row padded with SQL `NULL` on the right. SQLite returns those values to Python as `None`. O2 is different: it has a real child (`R3`), but the provider reference is missing. That difference matters to QA. If a test asks “which orders have no refund attempts?”, verify `r.id IS NULL` because refund IDs can't be null in a real refund row. Checking `r.provider_ref IS NULL` would incorrectly blame O2.

### Put the filter where the requirement says it belongs

Save as `03_on_vs_where.py` and run `python 03_on_vs_where.py`.

```python
from contextlib import closing
from joins_fixture import make_db

query_on = """
    SELECT o.id, r.id
    FROM orders AS o
    LEFT JOIN refunds AS r
        ON r.order_id = o.id AND r.status = 'settled'
    ORDER BY o.id, r.id
"""

query_where = """
    SELECT o.id, r.id
    FROM orders AS o
    LEFT JOIN refunds AS r ON r.order_id = o.id
    WHERE r.status = 'settled'
    ORDER BY o.id, r.id
"""

with closing(make_db()) as db:
    print("ON:", db.execute(query_on).fetchall())
    print("WHERE:", db.execute(query_where).fetchall())
```

```text
ON: [('O1', 'R1'), ('O1', 'R2'), ('O2', None), ('O3', None)]
WHERE: [('O1', 'R1'), ('O1', 'R2')]
```

In the first query, the status condition determines which rows **match**. O2 has an attempt, but none qualify, so O2 gets a padded row just like O3. In the second, the left join first finds R3 for O2 and supplies a null-padded row for O3. `WHERE` then filters those output rows: pending isn't settled, and comparing `NULL` to `'settled'` evaluates to unknown, not true. This is why “include all orders, showing settled matches when present” and “only list settled attempts” are different queries.

**Pause and predict:** Would `WHERE r.status = 'settled' OR r.id IS NULL` fix the all-orders report? No. It retains O3's padded row, but O2 actually joined to R3 and never got a padded row. The status belongs in `ON` for this report.

------------------------------------------------------------------------

## 4. Count child rows, and handle two repeating sides

### 4.1 A preserved row is not a matched child

Save as `04_child_counts.py`.

```python
from contextlib import closing
from joins_fixture import make_db

with closing(make_db()) as db:
    rows = db.execute("""
        SELECT o.id, COUNT(*) AS output_rows, COUNT(r.id) AS settled_attempts
        FROM orders AS o
        LEFT JOIN refunds AS r
            ON r.order_id = o.id AND r.status = 'settled'
        GROUP BY o.id
        ORDER BY o.id
    """).fetchall()

print(rows)
```

Run `python 04_child_counts.py`.

```text
[('O1', 2, 2), ('O2', 1, 0), ('O3', 1, 0)]
```

`GROUP BY o.id` collapses the joined rows to one group per order, returning the report to order grain. `COUNT(*)` counts rows including the padded one. `COUNT(r.id)` counts only non-null child keys, so it returns zero for O2 and O3. If the UI needs “number of actual settled attempts,” choose the second count. If it needs “orders with any attempts at all,” remove the settled-only condition and name the metric accordingly.

### 4.2 Two refund rows times two lines is four pairs

Save as `05_fanout_totals.py`. Use the same fixture without changes.

```python
from contextlib import closing
from joins_fixture import make_db

with closing(make_db()) as db:
    raw = db.execute("""
        SELECT COUNT(r.id), SUM(r.amount_minor), SUM(DISTINCT r.amount_minor)
        FROM orders AS o
        JOIN refunds AS r ON r.order_id = o.id
        JOIN order_lines AS item ON item.order_id = o.id
        WHERE o.id = 'O1' AND r.status = 'settled'
    """).fetchone()
    fixed = db.execute("""
        WITH refund_totals AS (
            SELECT order_id, SUM(amount_minor) AS total
            FROM refunds WHERE status = 'settled'
            GROUP BY order_id
        ), line_totals AS (
            SELECT order_id, COUNT(*) AS line_count
            FROM order_lines GROUP BY order_id
        )
        SELECT o.id, COALESCE(r.total, 0), COALESCE(item.line_count, 0)
        FROM orders AS o
        LEFT JOIN refund_totals AS r ON r.order_id = o.id
        LEFT JOIN line_totals AS item ON item.order_id = o.id
        ORDER BY o.id
    """).fetchall()

print("Pairs, inflated sum, distinct-amount sum:", raw)
print("Order, actual sum, line count:", fixed)
```

Run `python 05_fanout_totals.py`.

```text
Pairs, inflated sum, distinct-amount sum: (4, 1600, 400)
Order, actual sum, line count: [('O1', 800, 2), ('O2', 0, 0), ('O3', 0, 0)]
```

O1 has two refunds and two lines. Each refund pairs with both lines, so counting or summing raw refund values duplicates them. `SUM(DISTINCT amount)` is also wrong: two legitimate refunds each have amount 400. It deduplicates the amount, not the refund. Instead, the two named queries inside `WITH` (common table expressions) group each child table **before** joining. Each side now has at most one output row per order. `COALESCE` substitutes zero for missing total rows because that is this report's explicit convention.

In a real schema, check whether keys span an account/site and a business ID. Joining on an ID that is unique only per tenant can pair unrelated rows incorrectly. Use the complete key and confirm expected uniqueness with fixture controls that contain repeated IDs across those legitimate scopes.

------------------------------------------------------------------------

## 5. Practical exercise: Verify the returns dashboard

Build `practice_joins.py` using `joins_fixture.py`. The expected report grain is one row per order. Include orders with zero matching records.

### Starter template

```python
from contextlib import closing
from joins_fixture import make_db

dashboard_sql = """
    -- TODO: Return order ID, total attempts, settled attempts, and line count.
    -- TODO: Aggregate independent child detail without double-counting it.
    -- TODO: Preserve all orders and apply the documented zeros.
"""

missing_attempts_sql = """
    -- TODO: List order IDs with no refund attempt at all.
    -- TODO: Use the required child ID, not nullable provider_ref.
"""

# TODO: execute both queries in a closing(make_db()) block.
# TODO: assert exact rows, not only the total number of orders.
# TODO: add one child row in a fresh local fixture and predict which values change.
```

### Expected behavior

Your first query yields the rows `[('O1', 2, 2, 2), ('O2', 1, 0, 0), ('O3', 0, 0, 0)]` in order ID order. Your no-attempt query returns only `[('O3',)]`. In a fresh database, insert a pending row for O3 and show that O3's attempt count increases, its settled count stays zero, and it disappears from the no-attempt list. Submit both query texts, exact expected/actual rows, and a short prediction you checked.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What does one row of the first inner join represent?**

A. One distinct order  
B. One matched order/refund pair  
C. One settled refund only  
D. One order even when no attempt exists

**Q2. Which condition identifies a null-extended row in the all-attempt left join?**

A. `r.provider_ref IS NULL`  
B. `r.id = NULL`  
C. `r.id IS NULL`  
D. `o.id IS NULL`

**Q3. Where does the settled filter go to preserve all orders?**

A. In the matching `ON` predicate  
B. In `WHERE` after an all-attempt join  
C. Into `ORDER BY`  
D. It is sufficient to remove `ORDER BY`

**Q4. What does `COUNT(r.id)` return for a padded no-match row?**

A. One  
B. Two  
C. Null  
D. Zero

**Q5. Why is `SUM(DISTINCT amount_minor)` not a safe fanout fix?**

A. SQLite doesn't support it  
B. Legitimate different refunds may have the same amount  
C. It always counts every value twice  
D. It only works on strings

**Q6. Without `ORDER BY`, what can a test assume about the order in which SQL returns rows?**

A. It always follows insertion order  
B. It always follows ID order  
C. No guaranteed ordering  
D. It always follows the right input table

### Answer key

1. **B.** Each qualifying child produces its own pair with the parent.
2. **C.** A real child row has a non-null ID; its optional fields can still be empty.
3. **A.** It changes which right rows qualify without filtering out the preserved left side.
4. **D.** `COUNT(column)` excludes nulls. `COUNT(*)` counts the padded row.
5. **B.** Amount is a value, not the identity of a refund.
6. **C.** Sort explicitly for comparisons that assert an order.

### Conceptual interview questions

1. A UI total doubles after the query adds product details. How do you identify the grain at each step and verify the repair?
2. Describe a case where moving a filter from `ON` to `WHERE` changes your coverage. Which fixture rows would prove the difference?
3. How would you prove zero attempts are genuine instead of missing references on records that do exist?

------------------------------------------------------------------------

## 7. Lesson 1 pass criteria

- [ ] Predict inner and left join rows before running the code.
- [ ] Explain a padded row versus a real row with a nullable detail field.
- [ ] Show why order counts and refund counts require different expressions.
- [ ] Complete the dashboard and prove a controlled fixture change is detected.
- [ ] Score **at least 5 of 6** and answer all three interview questions.

**Submit:** Your practice file, observed transcripts, grain explanation, and interview answers.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Grain | Describe what one row means before you count it |
| Inner join | Returns matched pairs only |
| Left join | Preserves left rows; unmatched right fields are null |
| `ON` vs. `WHERE` | Match qualification vs. output filtering |
| `COUNT(*)` vs. `COUNT(child_id)` | Counts padded rows vs. actual non-null children |
| Fanout | Separate one-to-many joins can multiply values |
| Pre-aggregation | Combine each detail set to the intended grain first |

**End of Lesson 1 -- SQL Joins and Grain.**

Reference: [SQLite SELECT and join processing](https://www.sqlite.org/lang_select.html).

