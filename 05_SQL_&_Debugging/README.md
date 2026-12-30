# Day 5 · SQL and debugging

[Previous day](../04_API_Automation/README.md) · [Next day](../06_GenAI_Fundamentals/README.md) · [Practice workbook](Practice.md)

Use small SQLite databases to investigate a returns application. Work out the expected rows by hand before running SQL. Each lesson builds its own data, so the same order ID can have different amounts across exercises.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. SQL joins and row counts](1_SQL_Joins_and_Grain.md) | Why can three refund records belong to only two orders? | [Lesson 1](Practice.md#lesson-1) |
| [2. Subqueries and aggregates](2_SQL_Subqueries_and_Aggregates.md) | How do you list each order with at least one settled refund exactly once? | [Lesson 2](Practice.md#lesson-2) |
| [3. Transactions and test isolation](3_Transactions_and_Test_Isolation.md) | Your test inserted a refund and read it back. Has another connection seen it? | [Lesson 3](Practice.md#lesson-3) |
| [4. API-to-database validation](4_API_to_Database_Validation.md) | The API and database agree. Could the test still be wrong? | [Lesson 4](Practice.md#lesson-4) |
| [5. Debugging SQL and API mismatches](5_SQL_Debugging_and_Evidence.md) | The API says zero and your query says one. Which one is wrong? | [Lesson 5](Practice.md#lesson-5) |

## Terms to know

- **Grain**  What one row represents, such as an order or a refund attempt.
- **Primary key**  The identifier of a record in a table.
- **Foreign key**  A link to a record in a related table.
- **Transaction**  A group of database operations that can be committed or rolled back together.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

Use Python 3.10+ with built-in `sqlite3`. No database server is needed. In Lessons 1 and 2 save the fixture module alongside the scripts that import it. Lesson 3 uses a temporary database file for the two-connection example. The remaining labs use synthetic data.

## Final interview drill

A dashboard shows twice the expected refund amount. State what one output row should mean. Show how you would count raw refund IDs, add each join separately, check the state filter and finally compare the total with the API.

[Previous day](../04_API_Automation/README.md) · [Next day](../06_GenAI_Fundamentals/README.md)
