# 4. API-to-database validation

[Previous](3_Transactions_and_Test_Isolation.md) · [Day 5 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_SQL_Debugging_and_Evidence.md)

## The API and database agree. Could the test still be wrong?

Yes. If you use the response ID to choose the database record, a wrong response can direct your test to the same wrong record. Start from the order and refund IDs prepared by the test. Compare both observations with that independent expectation.

| What you observe | How to interpret it |
|---|---|
| The case expects order O1 and refund R1 | Use these known identifiers to select the expected record. Check exactly one matching row. |
| The API returns a valid R2 for a different order | A lookup using only R2 could agree perfectly. The independent identity assertion catches the defect. |
| A rejected request creates an audit log | Check the documented effects. An audit entry may be allowed even when creating an accepted refund is forbidden. |

**Try it yourself**

An amount is 700 in the API and 7.00 in a report. Is it a mismatch?

**Check your reasoning**

Check currency and units first. If the contract uses 100 minor units per major unit for this currency, the amounts agree. Compare exact values in the same units and still check identity and state.

### A sample interview answer

> I prepare the expected record independently. I assert the response fields, query the store using the planned keys and check the row count before comparing values. I verify the correct visibility deadline and any forbidden writes on negative paths.

---

## Worked examples

The response is a Python dictionary in the local lab. Trace the expected order, refund, currency, amount and state through the test. Notice which values come from the fixture and which come from the application.

**Prerequisites** — Day 4 API contracts and Day 5 joins, subqueries and transactions.

**Setup** — Python 3.10+ and built-in `sqlite3`. All data is fictional. A Python dictionary plays the role of the decoded response. No browser, API client, database server, real user data or credentials are needed.

Save each example in the named file. Each uses an independent in-memory fixture or replay of synthetic evidence.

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

## 5. Choose the point in time that matters

Choose the observation point from the contract.

- **Immediate visibility** — read the store as soon as the API confirms completion. A delayed retry could hide a defect.
- **Asynchronous work** — match the operation ID from the 202 response and check for the final state within the agreed deadline.
- **Missing evidence** — if the read times out, report what remains unknown. Avoid assuming either success or rejection.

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

## Quick revision sheet

| Concept | Remember |
|---|---|
| Oracle | Derive expectations from contract, not current observations |
| Full identity | Bind expected scoped keys and assert cardinality |
| Amount | Compare integer minor units and the matching currency |
| JSON success | Check identity and meaning separately from shape and status |
| Rejection | No forbidden business effect; allowed audit may persist |
| Observation | Read from the right source after the contractual boundary |

Reference: [Python sqlite3 documentation](https://docs.python.org/3/library/sqlite3.html).

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_Transactions_and_Test_Isolation.md) · [Day 5 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_SQL_Debugging_and_Evidence.md)

