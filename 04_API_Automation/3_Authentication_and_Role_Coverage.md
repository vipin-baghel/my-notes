# 3. Authentication and role coverage

[Previous](2_Python_Requests.md) · [Day 4 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_JSON_Schema_Validation.md)

## How do you test the difference between “not signed in” and “not allowed”?

**Authentication** checks who the caller is. **Authorization** decides what that identity may do. In this fictional receipt app, change one fact per case so you know which rule you exercised. The status choices below belong to the exercise.

| What you observe | How to interpret it |
|---|---|
| No recognized identity asks for RC-101 | Expect 401, the documented challenge and no receipt data. |
| A recognized catalog user asks for the same receipt | Expect 403 because this role cannot read receipts. |
| A receipt reader asks for RC-101 | Expect 200 and the correct receipt. This confirms the record exists for the positive case. |

**Try it yourself**

Why use a known existing receipt when testing the role restriction?

**Check your reasoning**

If the receipt is missing, the app may reject the request on a different path. Keeping the same known record makes the role difference easier to interpret.

### A sample interview answer

> I prepare a matrix of approved test identities, allowed actions and known records. I check one permitted case, missing identity, a role without permission and a missing receipt separately. I verify both the error contract and absence of receipt data on denial.

---

## Worked examples

The scripts use named synthetic identities and in-memory role decisions. They demonstrate the matrix. They cannot verify a deployed sign-in service. Follow the API’s documented disclosure policy when deciding what to expect.

**Prerequisites** — Python dictionaries and functions; Day 4 Lessons 1–2 on REST responses and client setup.

**Setup** — Python 3.10+. The two worked examples are standard-library scripts. No packages, model account, web server, token, or network are needed.

Open an empty practice folder. Run each example in its own file. Copy the Python blocks, not the terminal commands or expected output. The lesson uses fake fixture names and explicitly documented classroom roles. It does not verify credentials, exercise a real permissions system, or make requests.

## 1. Two questions, in the right order

Imagine a training center with a reception desk and a records room. The receptionist first checks **who you are** using your approved identity record. Then the records-room clerk checks **what your assigned job permits**. Knowing your identity doesn't automatically mean you're allowed to inspect an order. Likewise, “the record doesn't exist” is a different answer from “your job doesn't let you see records.”

A **credential** supplies evidence of identity. A **role** groups permissions for that identity.

- Authentication checks whether the supplied identity is recognized.
- Authorization checks whether that identity may perform this action.

Use the same known receipt in both role cases. That way the expected change comes from the caller’s permissions.

### QA example: a test that claims too much

Test name: `reader_can_fetch_receipt`. Observed result: `401`. The test has not proved the reader is forbidden from reading anything. The caller never made it to the permission decision in this lesson's mock. First verify that the test actually used the designated reader fixture, then inspect the expected authentication outcome. Rename or classify test failures based on what really happened instead of grouping every denial under a generic title.

Think of the decisions as separate gates:

```text
1. Was the identity recognized?
2. Is its assigned role permitted to read this receipt?
3. Does the synthetic receipt exist?
4. What response does the contract allow us to return?
```

This order is the contract for this lesson, not a universal HTTP decision tree. Some APIs deliberately use a different public response for certain protected resources. An expected result must come from the product's documented behavior, not a guess about internal architecture.

## 2. Decide which status, code, and body to expect

A status is the HTTP-level result. An **application error code** is a stable string in the response contract, such as `ROLE_FORBIDDEN`. Each denial in this lesson returns a small error envelope, not a receipt record. The same numeric status might serve multiple branches in another application, so assert both the status and the stable code when they are documented.

| Response | General meaning | This lesson's documented example |
|---|---|---|
| `200 OK` | A successful request | Allowed role reads the existing receipt |
| `401 Unauthorized` | Valid authentication credentials are missing for the target | Anonymous or designated expired fixture; challenge header present |
| `403 Forbidden` | The service understands but refuses the request | Recognized catalog role is not assigned receipt access |
| `404 Not Found` | No public current representation was found, or the service does not disclose one | In this fake, an allowed role requests a missing receipt |

Despite its name, `401 Unauthorized` is the authentication result in this design. A `401` response carries a `WWW-Authenticate` challenge appropriate to the resource. A `403` response means refusal; don't assume every product uses it exclusively for one role branch. A `404` does not universally prove nonexistence to the caller. See [RFC 9110, Client Error 4xx](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5).

A bearer credential is generally presented to access a protected service; it isn't proof of a job role by itself. Real credentials deserve confidential handling. Examples of approved test authentication can include a provisioned test identity, service credential, or managed session, depending on the app. This lesson passes plain fixture names to a function. They are labels, **not** token samples, and have no meaning outside the exercise.

### First tiny example: predict each decision

Save as `01_identity_then_role.py`.

```python
ALLOWED_ROLES = {"receipt-reader", "support-reader"}

def decision(recognized, role):
    if not recognized:
        return "IDENTITY_REQUIRED"
    if role not in ALLOWED_ROLES:
        return "ROLE_NOT_ALLOWED"
    return "READ_ALLOWED"

print(decision(False, None))
print(decision(True, "catalog-viewer"))
print(decision(True, "support-reader"))
```

Run `python 01_identity_then_role.py`. Exact output:

```text
IDENTITY_REQUIRED
ROLE_NOT_ALLOWED
READ_ALLOWED
```

### Understand each step

1. `recognized=False` returns immediately. There is no authenticated identity whose permissions can be considered.
2. `catalog-viewer` is recognized in the second call. Its role does not appear in the approved permission set.
3. `support-reader` is a separate approved role. It belongs to the same permission set as `receipt-reader` for this **one** action. That does not make the two roles equivalent in the whole application.
4. The function does not test receipt existence or build an HTTP-style response. The next example adds those layers.

**Pause and predict:** What does `decision(False, "receipt-reader")` return? It still returns `IDENTITY_REQUIRED`. A role value passed to this classroom function does not, by itself, establish an authenticated identity.

## 3. Convert a role table into a small repeatable suite

For this fictional reader, both approved reading roles get identical status and the same allowed receipt representation. The `catalog-viewer` is a provisioned, recognized fixture whose ordinary responsibility excludes this action. The expired fixture's state is set in the fake before the test runs; the exercise does not create or edit a credential.

| Case ID | Fixture | Receipt | Expected status and code |
|---|---|---|---|
| `anonymous` | None | RC-101 | `401 AUTH_REQUIRED` with challenge |
| `expired` | `expired-training-account` | RC-101 | `401 AUTH_REQUIRED` with challenge |
| `catalog` | `catalog-training-account` | RC-101 | `403 ROLE_FORBIDDEN` |
| `receipt-reader` | `receipt-training-account` | RC-101 | `200` with receipt |
| `support-reader` | `support-training-account` | RC-101 | `200` with the same receipt |
| `missing-receipt` | `receipt-training-account` | RC-404 | `404 RECEIPT_NOT_FOUND` |

Keep RC-101 fixed while comparing roles. If the viewer case changed both role and receipt ID, it would be harder to tell which branch caused a denial. The known-good reader provides a **positive control**: a matching successful case that demonstrates the test record exists and the action is possible.

### Worked lab: test the complete response, not only the status

Save as `02_receipt_role_matrix.py`.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class IdentityFixture:
    role: str
    current: bool = True

IDENTITIES = {
    "receipt-training-account": IdentityFixture("receipt-reader"),
    "support-training-account": IdentityFixture("support-reader"),
    "catalog-training-account": IdentityFixture("catalog-viewer"),
    "expired-training-account": IdentityFixture("receipt-reader", current=False),
}
READ_ROLES = {"receipt-reader", "support-reader"}
RECEIPTS = {"RC-101": {"receipt_id": "RC-101", "state": "ready"}}

def error(code):
    return {"error": {"code": code}}

def read_receipt(identity_name, receipt_id):
    identity = IDENTITIES.get(identity_name)
    if identity is None or not identity.current:
        return 401, {"WWW-Authenticate": 'Bearer realm="receipt-training"'}, error(
            "AUTH_REQUIRED"
        )
    if identity.role not in READ_ROLES:
        return 403, {}, error("ROLE_FORBIDDEN")
    record = RECEIPTS.get(receipt_id)
    if record is None:
        return 404, {}, error("RECEIPT_NOT_FOUND")
    return 200, {}, dict(record)

CASES = [
    ("anonymous", None, "RC-101", 401, "AUTH_REQUIRED"),
    ("expired", "expired-training-account", "RC-101", 401, "AUTH_REQUIRED"),
    ("catalog", "catalog-training-account", "RC-101", 403, "ROLE_FORBIDDEN"),
    ("receipt-reader", "receipt-training-account", "RC-101", 200, None),
    ("support-reader", "support-training-account", "RC-101", 200, None),
    ("missing-receipt", "receipt-training-account", "RC-404",
     404, "RECEIPT_NOT_FOUND"),
]

for case_id, fixture, receipt_id, expected_status, expected_code in CASES:
    status, headers, body = read_receipt(fixture, receipt_id)
    assert status == expected_status, case_id
    if expected_status == 200:
        assert body == {"receipt_id": "RC-101", "state": "ready"}, case_id
    else:
        assert body == {"error": {"code": expected_code}}, case_id
    expected_headers = (
        {"WWW-Authenticate": 'Bearer realm="receipt-training"'}
        if expected_status == 401
        else {}
    )
    assert headers == expected_headers, case_id
    print(f"{case_id}: {status} {expected_code or 'OK'}")

print(f"{len(CASES)} cases passed")
```

Run `python 02_receipt_role_matrix.py`. Exact output:

```text
anonymous: 401 AUTH_REQUIRED
expired: 401 AUTH_REQUIRED
catalog: 403 ROLE_FORBIDDEN
receipt-reader: 200 OK
support-reader: 200 OK
missing-receipt: 404 RECEIPT_NOT_FOUND
6 cases passed
```

### Understand the assertions

- In this training contract, comparing the entire failure dictionary is appropriate because the envelope is exact. It proves receipt fields are not returned alongside the stable error. In a real service, follow the schema if documented metadata is optional.
- The `401` challenge is part of this explicit contract, not an error code in the JSON body. The exact realm is a classroom constant; a real test should pin it only if the interface requires that exact value.
- The success assertion compares against a literal independent expectation. Don't obtain your expected lesson response by calling the same function under test twice.
- `dict(record)` returns a separate top-level dictionary. The receipt fields in this lab are flat strings. If records have nested values, a shallow copy alone does not isolate nested state.
- Logs print case IDs and non-sensitive status details, not identity fixtures or body values. Test callers have fake labels here, but this is a good reporting habit.

**Pause and predict:** What if support-reader and receipt-reader both return `200`, but support-reader returns RC-999? The identity and role checks appear to pass, yet the success body violates the contract. A test asserting only status would miss that regression.

## 4. Make the test reliable outside the decision table

**Identity isolation.** In a real approved QA setup, create independent clients or request contexts for independently provisioned roles. Do not flip a default identity on a shared long-lived client and hope the earlier role is restored. Keep anonymous checks separate from recognized-account checks. If using fixtures, prefer a fresh or isolated client wherever the identity can change.

**Setup failure vs. denial.** If the reference identity was not provisioned or was not available to the test, that is a setup blocker or infrastructure failure. It is not proof a documented role is forbidden. A valid role denial is observed only when the intended identity is recognized and the expected denied operation is being exercised. In the classroom the fake response gives clear signals; in real QA rely on sanctioned test setup and documented observability.

**Safe artifacts.** Keep method, route label, synthetic case ID, observed status and stable application code. Avoid logging raw credentials, authorization headers, cookies, or private records. When test-account details are unavailable, report missing coverage honestly instead of substituting a different role and claiming success.

### Guided practice with solutions

1. **The role checks aren't comparable.** Both scenarios expect denial; the viewer gets `401`, and the reader sees a missing receipt.
   **Solution:** Repair test setup first. Compare a recognized viewer and approved reader against the same existing receipt; expect different documented outcomes.
2. **An error response also contains a receipt state.**
   **Solution:** Check the documented error envelope and absence of receipt fields, not just the status. The expected error body in this lab does not carry business records.
3. **A recognized user can view the catalog. Does that prove it can read receipts?**
   **Solution:** No. Document access per action. Reuse role names where appropriate, not the permission conclusions from unrelated endpoints.

## Quick revision sheet

| Concept | Remember | Evidence |
|---|---|---|
| Authentication | Recognize the caller first | Identity fixture and challenge behavior |
| Authorization | Permission is action-specific | One fixed record, several approved role fixtures |
| Equivalent roles | Same access for this operation only | Literal expected body for each allowed role |
| Denial contract | Numeric status plus documented shape | Stable error code, headers, no receipt fields |
| Positive control | Known good request using same test record | Expected success with correct representation |
| Safe report | Publish results, not credentials | Case ID, status, stable code, setup classification |

[Open the assignment and quiz](Practice.md#lesson-3)

[Previous](2_Python_Requests.md) · [Day 4 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_JSON_Schema_Validation.md)

