# Practice

[Day 5 · SQL and debugging](README.md)

- [Lesson 1 · SQL joins and row counts](#lesson-1)
- [Lesson 2 · Subqueries and aggregates](#lesson-2)
- [Lesson 3 · Transactions and test isolation](#lesson-3)
- [Lesson 4 · API-to-database validation](#lesson-4)
- [Lesson 5 · Debugging SQL and API mismatches](#lesson-5)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review SQL joins and row counts](1_SQL_Joins_and_Grain.md)

### Verify the returns dashboard

Build `practice_joins.py` using `joins_fixture.py`. The expected report grain is one row per order. Include orders with zero matching records.

#### Starter template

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

#### Expected behavior

Your first query yields the rows `[('O1', 2, 2, 2), ('O2', 1, 0, 0), ('O3', 0, 0, 0)]` in order ID order. Your no-attempt query returns only `[('O3',)]`. In a fresh database, insert a pending row for O3 and show that O3's attempt count increases, its settled count stays zero, and it disappears from the no-attempt list. Submit both query texts, exact expected/actual rows, and a short prediction you checked.

### Quiz

**1. What does one row of the first inner join represent?**
- A. One distinct order
- B. One matched order/refund pair
- C. One settled refund only
- D. One order even when no attempt exists

**2. Which condition identifies a null-extended row in the all-attempt left join?**
- A. `r.provider_ref IS NULL`
- B. `r.id = NULL`
- C. `r.id IS NULL`
- D. `o.id IS NULL`

**3. Where does the settled filter go to preserve all orders?**
- A. In the matching `ON` predicate
- B. In `WHERE` after an all-attempt join
- C. Into `ORDER BY`
- D. It is sufficient to remove `ORDER BY`

**4. What does `COUNT(r.id)` return for a padded no-match row?**
- A. One
- B. Two
- C. Null
- D. Zero

**5. Why is `SUM(DISTINCT amount_minor)` not a safe fanout fix?**
- A. SQLite doesn't support it
- B. Legitimate different refunds may have the same amount
- C. It always counts every value twice
- D. It only works on strings

**6. Without `ORDER BY`, what can a test assume about the order in which SQL returns rows?**
- A. It always follows insertion order
- B. It always follows ID order
- C. No guaranteed ordering
- D. It always follows the right input table

<details>
<summary>Answer key and explanations</summary>

1. **B.** Each qualifying child produces its own pair with the parent.
2. **C.** A real child row has a non-null ID; its optional fields can still be empty.
3. **A.** It changes which right rows qualify without filtering out the preserved left side.
4. **D.** `COUNT(column)` excludes nulls. `COUNT(*)` counts the padded row.
5. **B.** Amount is a value, not the identity of a refund.
6. **C.** Sort explicitly for comparisons that assert an order.

</details>

### Answer aloud

1. A UI total doubles after the query adds product details. How do you identify the grain at each step and verify the repair?
2. Describe a case where moving a filter from `ON` to `WHERE` changes your coverage. Which fixture rows would prove the difference?
3. How would you prove zero attempts are genuine instead of missing references on records that do exist?

### Self-assessment

- [ ] Predict inner and left join rows before running the code.
- [ ] Explain a padded row versus a real row with a nullable detail field.
- [ ] Show why order counts and refund counts require different expressions.
- [ ] Complete the dashboard and prove a controlled fixture change is detected.
- [ ] Score **at least 5 of 6** and answer all three interview questions.

**Submit:** Your practice file, observed transcripts, grain explanation, and interview answers.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Subqueries and aggregates](2_SQL_Subqueries_and_Aggregates.md)

### Build a refund quality oracle

Using the fixture above, build three independent checks in `practice_subqueries.py`. Make one report for orders with no settled attempts, one for duplicate provider references, and one for settled amounts exceeding order totals. Use new fixtures for each deliberate state change so one check doesn't accidentally seed another.

#### Starter template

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

#### Expected behavior

The absence query returns `[('O2',), ('O3',), ('O4',)]` by order ID. Both baseline violation outputs are empty. A new linked alpha/X refund creates precisely `('alpha', 'X', 2)` in the reference checker; more pending attempts should not affect the over-refund calculation. In a fresh database, a new O1 settled refund of 401 moves the O1 total to 1,001. The unlinked audit continues to identify R5. Explain why you need deliberate controls and not just these baseline zeros.

### Quiz

**1. What does correlated `EXISTS` test?**
- A. Whether at least one match qualifies for the current parent
- B. Whether all values in the child are non-null
- C. How many child rows exist
- D. Whether the selected constant equals the order ID

**2. Which order in the fixture has no attempts?**
- A. O1
- B. O2
- C. O3
- D. O4

**3. Why can a null inside `NOT IN` remove O3?**
- A. SQL converts null to the letter O
- B. Comparison becomes unknown rather than true
- C. `ORDER BY` drops null comparisons
- D. O3 is an unlinked refund

**4. Which clause filters groups where the computed count exceeds one?**
- A. `WHERE`
- B. `FROM`
- C. `ORDER BY`
- D. `HAVING`

**5. What is the correct uniqueness group in the provider example?**
- A. `provider_ref` only
- B. `(provider, provider_ref)`
- C. `amount_minor`
- D. `status`

**6. Why plant a one-unit over-refund in a scratch fixture?**
- A. To prove the checker can actually detect a real violation
- B. To force the test to pass without calling it
- C. To make the data representative of actual customers
- D. To fix balances automatically

<details>
<summary>Answer key and explanations</summary>

1. **A.** Correlation ties the inner evidence to the current order.
2. **C.** O2 and O4 have attempts, though neither is settled.
3. **B.** `WHERE` retains only true conditions.
4. **D.** `HAVING` filters after aggregation.
5. **B.** The same reference is allowed across providers in this contract.
6. **A.** A broken checker could produce an empty baseline result forever.

</details>

### Answer aloud

1. Explain the difference between “no refund,” “no settled refund,” and “pending only.” Name the controls you'd put in the fixture.
2. A `NOT IN` query suddenly returns no orders after a file import. How do you check the null hypothesis and report the actual unlinked rows?
3. Design a gradeable refund-total validation with a boundary, a known violating control, and exact diagnostics. What would make a report look falsely green?

### Self-assessment

- [ ] Explain the correlation and predict the grain before running the query.
- [ ] Reproduce the null issue and identify R5 separately.
- [ ] Choose the correct group key and distinguish `WHERE` from `HAVING`.
- [ ] Complete all three practical checks and demonstrate seeded detections.
- [ ] Score **at least 5 of 6** and answer the three interview questions clearly.

**Submit:** Completed practice code, exact ordered outputs or assertions, and your interview answers.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Transactions and test isolation](3_Transactions_and_Test_Isolation.md)

### A refund and its notification outbox

Write `refund_transaction_practice.py`. Use a disposable file with two connections. A notification must persist exactly when the accepted refund persists. Let a pre-existing outbox key deliberately fail the second write for one synthetic case.

#### Starter template

```python
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory
import sqlite3

def initialize(db):
    # TODO: create refunds and outbox tables with primary keys.
    raise NotImplementedError

def store_refund(writer, refund_id, outbox_id, amount_minor):
    # TODO: begin, write refund and outbox, commit or roll back on failure.
    # Keep the original failure visible to the caller.
    raise NotImplementedError

# TODO: open writer and reader pointing to the same temporary file.
# TODO: stage a writer-only control and assert the reader cannot see it.
# TODO: check committed R1 plus paired outbox; fail R2 via the occupied outbox key.
# TODO: assert exact final state through reader and show separate rollback has no effect.
```

#### Expected behavior

- The writer sees staged work; the independent reader does not before commit.
- Committed R1 and its outbox entry are visible to the reader.
- R2 fails on the second statement; no R2 persists and R1 is unchanged.
- The test fails if your oracle checks only counts and forgets exact identity. Show a deliberate wrong-identity assertion in a scratch copy, then restore it.
- Two invocations use fresh temporary files and won't alter each other's outcome.

### Quiz

**1. A writer can query a newly inserted row before committing. What is established?**
- A. Crash durability
- B. Its current view includes the row
- C. Every replica sees it
- D. API completion

**2. Why use the same temporary file for two connections?**
- A. To check two views of one database
- B. To share a Python dictionary
- C. To remove transactions
- D. To simulate production latency

**3. Does rollback on the reader erase the service writer's committed row?**
- A. Yes
- B. Only if the reader is newer
- C. No, boundaries are connection-specific
- D. Only if IDs match

**4. A statement fails after the earlier refund INSERT. What verifies atomicity?**
- A. Catching any exception
- B. Seeing a traceback
- C. Counting input rows
- D. Checking exact stable state after explicit rollback

**5. Which is suitable for parallel tests with service-owned commits?**
- A. Delete all records
- B. Reuse one mutable order
- C. Isolated namespaces and scoped cleanup
- D. Assume test rollback undoes commits

**6. What's justified when an eventually visible result is not observed by the deadline?**
- A. Call it passed
- B. Repeat the write automatically
- C. Record incomplete/failed evidence under the contract
- D. Assume production lost data

<details>
<summary>Answer key and explanations</summary>

1. **B.** The writer's current view includes its unfinished changes.
2. **A.** Separate `:memory:` connections ordinarily do not share a database.
3. **C.** A reader rolling back its own transaction cannot erase the earlier commit.
4. **D.** Evidence must include what actually remains, not only what raised.
5. **C.** Isolation and named cleanup prevent accidental cross-test interference.
6. **C.** Preserve the observed evidence and avoid unsupported conclusions.

</details>

### Answer aloud

1. Explain why a repository test can use rollback cleanup while an API test using its own DB connection usually cannot.
2. A committed refund is absent in a separately observed report. What facts about the observer, transaction mode and consistency promise would you check first?
3. Describe your tests for paired refund and ledger writes. How do your good and deliberately failed fixtures establish that each assertion is meaningful?

### Self-assessment

- [ ] Trace a writer and reader before and after commit.
- [ ] Demonstrate an intentional second-write failure and exact rollback.
- [ ] Explain which connection owns cleanup and why IDs isolate fixtures.
- [ ] Distinguish immediate vs. eventually visible contract checks.
- [ ] Complete the exercise, score **5/6** or better, and answer all three interview prompts.

[Back to the workbook](#practice)

---

## Lesson 4

[Review API-to-database validation](4_API_to_Database_Validation.md)

### Prove refund settlement using independent records

Write `refund_reconciliation_practice.py`. Create two synthetic orders with equal refund amounts but different identities. Include an unrelated pending record and a final-sale rejection. Design a pass for O10/R10, then three deliberate mismatches: a wrong ID with matching amount, an incorrect amount echoed in both sources, and a forbidden accepted refund after rejection.

#### Starter template

```python
import sqlite3

def create_fixture():
    # TODO: return a disposable database with exact synthetic cases.
    raise NotImplementedError

def check_success(db, reply, expected):
    # TODO: require status, exact response identity and typed amounts.
    # TODO: bind the expected keys, require one match and compare both sources.
    raise NotImplementedError

def check_rejected(db, reply, before, order_id):
    # TODO: check expected machine-readable error and unchanged accepted state.
    # A documented rejection audit row is allowed.
    raise NotImplementedError

# TODO: demonstrate an exact passing result and three intentional failures.
# TODO: close the connection even if an assertion fails.
```

#### Expected behavior

- O10/R10 matches the independent contract; a different identity is rejected even with the same amount.
- A 200 response and stored row that both say 750 fail when the independent expectation is 700.
- Final-sale rejection permits audit evidence but no newly accepted refund for that order.
- Missing DB evidence produces a clear failure/unknown result, not a fabricated zero. Document one check of observation scope and timing.

### Quiz

**1. What does HTTP 200 alone prove?**
- A. Correct settlement
- B. The observed success status
- C. Correct order ID
- D. Database accuracy

**2. If response and DB both show 750 but the contract expects 700, the result is:**
- A. Pass
- B. Unknown because two sources agree
- C. Fail the expected-value check
- D. Ignore the contract

**3. Which is the correct query input in the example?**
- A. The first matching amount
- B. The independently expected order and refund IDs
- C. The latest row
- D. Response text

**4. What is a valid rejection-side-effect check here?**
- A. Every table must remain identical
- B. Audit is always prohibited
- C. No newly accepted refund; documented audit is allowed
- D. HTTP only

**5. How should a required but unobserved refund row be handled?**
- A. Substitute zero
- B. Skip the case
- C. Trust the reply
- D. Report missing evidence and investigate scope/timing

**6. When should you poll?**
- A. When the contract specifies eventual visibility with a deadline
- B. After every 200 indefinitely
- C. Instead of checking IDs
- D. By repeating the write

<details>
<summary>Answer key and explanations</summary>

1. **B.** The reported status does not establish independent business state.
2. **C.** Observations don't replace the expected value.
3. **B.** Match the business identity independently of the response and amount.
4. **C.** Allowed audit evidence is different from a forbidden business mutation.
5. **D.** An absent observation is not a proven amount or state.
6. **A.** Poll read-only evidence bounded by the documented timing rule.

</details>

### Answer aloud

1. Explain how a “response equals database” test passes when both are wrong. How would you rewrite the oracle?
2. Walk through a rejected synthetic request that records an audit event. Which effects do you assert and how do you scope them?
3. Design evidence for a return accepted for asynchronous work: what happens on pending, independently confirmed completion, and unavailable evidence at the deadline?

### Self-assessment

- [ ] Assert protocol, representation, independent identity and business state separately.
- [ ] Demonstrate an exact good case and detect wrong identity and equal-but-wrong observations.
- [ ] Check business effects of rejection without prohibiting documented audit.
- [ ] Describe the exact visibility requirement and preserve missing evidence.
- [ ] Complete the exercise, score at least **5/6**, and answer the three interview questions.

[Back to the workbook](#practice)

---

## Lesson 5

[Review Debugging SQL and API mismatches](5_SQL_Debugging_and_Evidence.md)

### Build a reproducible diagnosis

In a new `test_sql_debugging.py` file, create a fixture with:

- `O-A`: two settled refunds with the same amount plus one pending refund.
- `O-B`: one pending refund and no settled refunds.
- `O-C`: no refund records.
- Two order events for `O-A`.

Use SQLite `:memory:`. First confirm every order exists. Separately report settled count and settled total for each order. Add the event count without doubling the totals. Introduce the two bugs from Sections 2 and 3 one at a time and record the evidence.

#### Starter template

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

#### Expected behavior

If each settled refund for O-A is 250 minor units, the result must be `(2, 500, 2)`. O-B and O-C have zero settled counts and totals; they are still valid result rows. An unknown order must be distinct from an order with zeros. Include a simulated pending-to-settled trace and explain whether it passes under a synchronous contract versus a bounded asynchronous one.

### Write a defect note after you isolate the layer

Use these fields: **summary, contract, synthetic setup, one reproducing step, actual versus expected, evidence, likely layer, and suggested regression**. Write “the report query returns six joined rows when two refunds should contribute” instead of “the database is broken.” If you changed two things before the failure went away, repeat the experiment one change at a time before claiming causality.

### Quiz

**1. What should you verify before comparing two totals?**
- A. Only the formatter
- B. Environment, identity, and contract
- C. The test name
- D. Count parity alone

**2. A LEFT JOIN drops parents when a condition on child status is put in WHERE. Why?**
- A. Every left join is inner
- B. Only primary keys can filter rows
- C. The condition removes rows without a matching settled child after the join
- D. COUNT changes input values

**3. Why could SUM(DISTINCT amount) be wrong for duplicate join rows?**
- A. Equal actual refunds can both be legitimate
- B. DISTINCT never removes a value
- C. SUM takes strings only
- D. The precision always changes

**4. API contract says results are visible immediately. Should the test poll until stale data becomes correct?**
- A. Always
- B. Only on Sundays
- C. Use unbounded retries
- D. No; doing so can hide a contract failure

**5. A bounded asynchronous check misses its deadline. What's the defensible conclusion?**
- A. Pass
- B. Not confirmed within the deadline
- C. It must never occur
- D. Ignore the case

**6. A test ran a query for the wrong order ID. What first evidence matters?**
- A. The exact synthetic ID and fixture provenance
- B. Only the row count
- C. An unrelated query
- D. Every database row

<details>
<summary>Answer key and explanations</summary>

1. **B.** Same shape or totals cannot rescue mismatched sources.
2. **C.** The filter acts after the join. Put it at the matching boundary if you need all parents.
3. **A.** Separate logical results can share a numeric amount.
4. **D.** Verify the timing contract, not just eventual agreement.
5. **B.** A bounded observation cannot prove "never"; it can show the requirement wasn't established.
6. **A.** Trace identity from input to fixture and observation.

</details>

### Answer aloud

1. Walk through a report that shows a doubled total only for orders with several events. How would you expose the earliest wrong layer?
2. How would you show the difference between “order absent,” “order present but no settled refund,” and “refund settling asynchronously”?
3. What would go in a minimal redacted bug report, and what evidence would you keep out of it?

### Self-assessment

- [ ] Show a wrong ID or fixture comparison without mistaking it for a product defect.
- [ ] Reproduce an ON-versus-WHERE difference and explain zero vs absent.
- [ ] Demonstrate row multiplication, including why DISTINCT on the amount fails.
- [ ] Demonstrate synchronous versus bounded asynchronous expectations.
- [ ] Submit practical fixture, queries, failure evidence, and the regression check.
- [ ] Score at least **5/6** and answer the three open questions.

[Back to the workbook](#practice)
