# Day 5 -- SQL and Debugging for SDET 3 / GenAI Quality Engineer

## Lesson 4: API-to-Database Validation

### Learning objectives

By the end of this lesson, you should be able to:

- Explain what HTTP status, response schema and independently observed storage each prove.
- Bind a database lookup to the expected order and refund attempt.
- Detect a 200 response and database row that agree with one another but are both wrong.
- Test no forbidden side effect after a documented business rejection.
- Choose an appropriate observation boundary for immediate or eventual state.
- Write a small reconciliation test with useful passing, failing and incomplete evidence cases.

**Prerequisite:** Day 4 API contracts and Day 5 joins, subqueries and transactions.  
**Setup:** Python 3.10+ and built-in `sqlite3`. All data is fictional. A Python dictionary plays the role of the decoded response. No browser, API client, database server, real user data or credentials are needed.

Save each example in the named file. Each uses an independent in-memory fixture or replay of synthetic evidence.

------------------------------------------------------------------------

## 1. What is an independent test oracle?

An **oracle** is how a test decides whether evidence agrees with the expected result. An HTTP status means the server reported a protocol result. A JSON schema check means the message has the promised shape. Neither proves that a refund used the correct order, amount or committed state.

Consider a synthetic return whose approved test contract says R1 on O1 is settled for 700 minor units. The API returns 750. The database also contains 750. If a test only compares response to database, it passes. The missing question is “what should both sources say?” Set the expected value from the case rule or fixture, not from either observed source. Independently check both.

| Layer | Question | Typical evidence |
|---|---|---|
| Transport | Did you observe the expected HTTP outcome? | Exact status or separately classified transport failure |
| Representation | Does the response contain the agreed fields and types? | Required fields and state-specific semantics |
| Identity | Is this the requested entity? | Expected order ID and refund ID matched at each boundary |
| Business state | Did the intended result really occur? | Independently observed rows, amounts, currency and terminal state |

The field names in this lesson are synthetic but the pattern is useful for payments, document status and agent tool outcomes. A trace may state a lookup succeeded, yet the system of record can show a different object. Keep requested identity, reported identity and observed identity distinct.

### Pause and predict

Which test catches a 200 that references R2 instead of R1 when both have amount 700? A check for expected R1, not an assertion on amount or presence of valid JSON. Include an equal-amount wrong-identity fixture precisely because a plausible shortcut would miss it.

------------------------------------------------------------------------

## 2. Start with exact response checks

Save as `01_response_contract.py`. The supplied status and response mapping represent an HTTP reply. You will deliberately catch one wrong record at the boundary instead of blaming SQL.

```python
def check_response(status, body, expected):
    assert status == 200, f"unexpected status: {status}"
    required = {"order_id", "refund_id", "amount_minor", "currency", "state"}
    assert required <= body.keys(), "missing required response fields"
    assert type(body["amount_minor"]) is int, "expected integer amount"
    assert body["order_id"] == expected["order_id"], "wrong order ID"
    assert body["refund_id"] == expected["refund_id"], "wrong refund ID"
    assert body["amount_minor"] == expected["amount_minor"], "wrong amount"
    assert body["currency"] == expected["currency"], "wrong currency"
    assert body["state"] == expected["state"], "wrong state"


expected = dict(order_id="O1", refund_id="R1", amount_minor=700,
                currency="INR", state="settled")
check_response(200, dict(expected), expected)
print("200: exact response contract matches")

try:
    check_response(200, {**expected, "refund_id": "R2"}, expected)
except AssertionError as error:
    assert str(error) == "wrong refund ID"
    print(error)
else:
    raise AssertionError("wrong identity must not pass")
```

Run `python 01_response_contract.py`. Expected:

```text
200: exact response contract matches
wrong refund ID
```

### Understand each line

1. The test defines its own expected outcome. Copies are used to keep fixture objects independent.
2. Required fields are checked before indexing. Extra fields are allowed in this toy contract, since it doesn't require a closed shape.
3. `type(amount) is int` rejects booleans. Python treats `True` as a subtype member of `int` for some type checks, but a boolean is not a currency amount.
4. ID checks precede business comparisons so an exact-amount wrong refund cannot look valid.
5. The deliberate assertion failure is caught locally, verified by message, and treated as evidence the test can detect the intended bug. Do not wrap every production assertion in a broad handler.

In real service checks verify media type before decoding when JSON is part of the contract. Define amount units, rounding and currency separately. Minor units are integers here, not floating-point decimal approximations. A numeric amount equal to 700 in a different currency is still different business behavior.

------------------------------------------------------------------------

## 3. Compare to a separately selected row and a known target

A database query that selects records by the response amount is circular: it may find a different refund that happens to match. Bind the independently expected identifiers. Include both parts of the business key when necessary and verify exact cardinality. Use arguments to SQLite rather than composing SQL strings with fixture values.

Save as `02_reconcile_readback.py`.

```python
from contextlib import closing
import sqlite3


def reconcile(db, reply, expected):
    order_id, refund_id, amount, currency, state = expected
    assert (reply["order_id"], reply["refund_id"]) == (order_id, refund_id), (
        "wrong response identity"
    )
    rows = db.execute("""
        SELECT amount_minor, currency, state
        FROM refunds
        WHERE order_id = ? AND refund_id = ?
    """, (order_id, refund_id)).fetchall()
    assert len(rows) == 1, f"expected one stored row, got {len(rows)}"
    target = amount, currency, state
    stored = rows[0]
    reported = reply["amount_minor"], reply["currency"], reply["state"]
    assert stored == target, f"stored {stored!r} differs from expected {target!r}"
    assert reported == target, f"reported {reported!r} differs from expected {target!r}"


with closing(sqlite3.connect(":memory:")) as db:
    db.executescript("""
      CREATE TABLE refunds (
        order_id TEXT NOT NULL, refund_id TEXT NOT NULL,
        amount_minor INTEGER NOT NULL, currency TEXT NOT NULL, state TEXT NOT NULL,
        PRIMARY KEY (order_id, refund_id)
      );
      INSERT INTO refunds VALUES
        ('O1','R1',700,'INR','settled'), ('O2','R1',700,'INR','settled');
    """)
    expected = ("O1", "R1", 700, "INR", "settled")
    good = dict(order_id="O1", refund_id="R1", amount_minor=700,
                currency="INR", state="settled")
    reconcile(db, good, expected)
    print("O1/R1: response and store agree with fixture")

    db.execute("""
        UPDATE refunds SET amount_minor = ?
        WHERE order_id = ? AND refund_id = ?
    """, (750, "O1", "R1"))
    echoed_wrong = {**good, "amount_minor": 750}
    assert echoed_wrong["amount_minor"] == 750
    try:
        reconcile(db, echoed_wrong, expected)
    except AssertionError as error:
        assert str(error).startswith("stored (750")
        print(error)
    else:
        raise AssertionError("two agreeing sources are not necessarily correct")
```

Run `python 02_reconcile_readback.py`. Expected:

```text
O1/R1: response and store agree with fixture
stored (750, 'INR', 'settled') differs from expected (700, 'INR', 'settled')
```

### Understand each boundary

- O1/R1 and O2/R1 share a refund label and baseline amount. Looking up only R1 in this synthetic schema is ambiguous.
- The test chooses the full key from expected input. It doesn't choose the first row or query based on what the API claims.
- Each observed source compares to the same external expectation. The selected row and synthetic HTTP reply are different observations; sharing the erroneous value doesn't redefine correctness.
- The deliberate update is a local control within the fixture connection, not evidence of committing an API write. A genuine service integration check uses an appropriate independent read connection and separate fixture ownership.

### Pause and predict

If no matching row is found, should the harness substitute amount zero to simplify the comparison? No. Missing evidence is different from a valid refund with zero amount, and it might mean you chose the wrong snapshot. Report the cardinality failure and inspect the fixture and timing.

------------------------------------------------------------------------

## 4. Negative requests can still leave allowed evidence

Suppose a return request is denied under the synthetic policy: final-sale items cannot create an accepted refund. An audit row recording the rejection is allowed. Checking “nothing in the database changed” would incorrectly fail a compliant implementation. Checking only HTTP 409 would incorrectly pass a rejected response that still inserts an accepted refund. Define forbidden business effects precisely and permit documented audit behavior.

Save as `03_rejected_side_effect.py`.

```python
from contextlib import closing
import sqlite3


def accepted_for(db, order_id):
    return db.execute("""
        SELECT refund_id, amount_minor
        FROM refunds
        WHERE order_id = ? AND state IN ('accepted', 'settled')
        ORDER BY refund_id
    """, (order_id,)).fetchall()


with closing(sqlite3.connect(":memory:")) as db:
    db.executescript("""
        CREATE TABLE refunds (order_id TEXT, refund_id TEXT,
            amount_minor INTEGER, state TEXT);
        CREATE TABLE audit (order_id TEXT, decision TEXT);
        INSERT INTO refunds VALUES ('O-other','R7',300,'accepted');
    """)
    order = "O-final"
    before = accepted_for(db, order)
    simulated_reply = (409, {"error": "FINAL_SALE"})
    db.execute("INSERT INTO audit VALUES (?, ?)", (order, "rejected"))
    assert simulated_reply == (409, {"error": "FINAL_SALE"})
    assert accepted_for(db, order) == before == []
    assert db.execute("SELECT decision FROM audit WHERE order_id = ?", (order,)).fetchall() == [
        ("rejected",)
    ]
    print("409: audit allowed; no accepted refund")

    db.execute("INSERT INTO refunds VALUES (?, ?, ?, ?)", (order, "R-bad", 400, "accepted"))
    assert accepted_for(db, order) != before
    print("intentional forbidden refund detected")
```

Run `python 03_rejected_side_effect.py`. Expected:

```text
409: audit allowed; no accepted refund
intentional forbidden refund detected
```

### Understand the test

The first comparison scopes business rows to the expected order so O-other doesn't interfere. The audit row confirms a rejected attempt was observed. The second check is a positive detection control: after deliberate bad fixture state, the business snapshot changes. A single empty baseline assertion would not establish that the query is capable of detecting the forbidden effect.

In a real permitted test environment, choose correlation keys carefully if expected business work happens asynchronously. A before/after query run too early may miss an unexpected side effect that appears later. Apply the observation policy the product defines, not a fixed delay copied across projects.

------------------------------------------------------------------------

## 5. Choose the point in time that matters

An immediate-read guarantee means the committed state should be visible at a defined boundary, for example after the API confirms completion and before the next authorized read. A documented asynchronous operation may initially return 202 and a handle: compare the expected operation identity and wait, within the agreed deadline, for an independent terminal state. A timeout or unavailable oracle is not proof of a successful refund or a definitive product failure. Record why the evidence remained incomplete.

| Observation | Reasonable next step |
|---|---|
| Correct record and values after documented completion | Verify the user-facing response and retain permitted evidence |
| Wrong row after an independent read of the expected environmental scope | Report a precise state mismatch, not a guessed code cause |
| Correct DB row but wrong API result | Compare projection or response mapping at the same observation boundary |
| Missing row on a lagging replica | Check whether the contract permits lag and which source is authoritative |
| No authoritative result before deadline | Report unavailable evidence and the last known state |

A test with sleep-and-retry can hide violations of a stated immediate guarantee. If polling is appropriate, poll the independent read only, not the creating call. Use a monotonic deadline and stop on a documented terminal failure. Scope evidence to synthetic fixtures and keep sensitive amounts and identities out of shared diagnostic logs when testing real systems under separate authorization.

### Pause and predict

A synthetic service returns 202, then the fixture reports pending. Your assertion expects settled immediately. Is the product wrong? Not necessarily; the test asserted the wrong boundary for an accepted operation. If the business contract requires eventual settlement within a documented window, failure to observe it by then is meaningful. It still does not justify inventing a terminal state.

------------------------------------------------------------------------

## 6. Practical exercise: prove refund settlement using independent records

Write `refund_reconciliation_practice.py`. Create two synthetic orders with equal refund amounts but different identities. Include an unrelated pending record and a final-sale rejection. Design a pass for O10/R10, then three deliberate mismatches: a wrong ID with matching amount, an incorrect amount echoed in both sources, and a forbidden accepted refund after rejection.

### Starter template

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

### Expected behavior

- O10/R10 matches the independent contract; a different identity is rejected even with the same amount.
- A 200 response and stored row that both say 750 fail when the independent expectation is 700.
- Final-sale rejection permits audit evidence but no newly accepted refund for that order.
- Missing DB evidence produces a clear failure/unknown result, not a fabricated zero. Document one check of observation scope and timing.

------------------------------------------------------------------------

## 7. Interview assessment

### Multiple-choice questions

**Q1. What does HTTP 200 alone prove?**  
A. Correct settlement  B. The observed success status  C. Correct order ID  D. Database accuracy

**Q2. If response and DB both show 750 but the contract expects 700, the result is:**  
A. Pass  B. Unknown because two sources agree  C. Fail the expected-value check  D. Ignore the contract

**Q3. Which is the correct query input in the example?**  
A. The first matching amount  B. The independently expected order and refund IDs  C. The latest row  D. Response text

**Q4. What is a valid rejection-side-effect check here?**  
A. Every table must remain identical  B. Audit is always prohibited  C. No newly accepted refund; documented audit is allowed  D. HTTP only

**Q5. How should a required but unobserved refund row be handled?**  
A. Substitute zero  B. Skip the case  C. Trust the reply  D. Report missing evidence and investigate scope/timing

**Q6. When should you poll?**  
A. When the contract specifies eventual visibility with a deadline  B. After every 200 indefinitely  C. Instead of checking IDs  D. By repeating the write

### Answer key

1. **B.** The reported status does not establish independent business state.
2. **C.** Observations don't replace the expected value.
3. **B.** Match the business identity independently of the response and amount.
4. **C.** Allowed audit evidence is different from a forbidden business mutation.
5. **D.** An absent observation is not a proven amount or state.
6. **A.** Poll read-only evidence bounded by the documented timing rule.

### Conceptual interview questions

1. Explain how a “response equals database” test passes when both are wrong. How would you rewrite the oracle?
2. Walk through a rejected synthetic request that records an audit event. Which effects do you assert and how do you scope them?
3. Design evidence for a return accepted for asynchronous work: what happens on pending, independently confirmed completion, and unavailable evidence at the deadline?

------------------------------------------------------------------------

## 8. Lesson 4 pass criteria

- [ ] Assert protocol, representation, independent identity and business state separately.
- [ ] Demonstrate an exact good case and detect wrong identity and equal-but-wrong observations.
- [ ] Check business effects of rejection without prohibiting documented audit.
- [ ] Describe the exact visibility requirement and preserve missing evidence.
- [ ] Complete the exercise, score at least **5/6**, and answer the three interview questions.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Oracle | Derive expectations from contract, not current observations |
| Full identity | Bind expected scoped keys and assert cardinality |
| Amount | Compare integer minor units and the matching currency |
| JSON success | Check identity and meaning separately from shape and status |
| Rejection | No forbidden business effect; allowed audit may persist |
| Observation | Read from the right source after the contractual boundary |

**End of Lesson 4 -- API-to-Database Validation.**

Reference: [Python sqlite3 documentation](https://docs.python.org/3/library/sqlite3.html).

