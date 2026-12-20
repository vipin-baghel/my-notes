# Day 4 -- REST API Automation for SDET 3 / GenAI Quality Engineer

## Lesson 3: Authentication and Role Coverage

### Learning objectives

By the end of this lesson, you should be able to:

- Explain authentication and authorization without treating them as synonyms.
- Predict the difference between a missing identity, a denied role, and an allowed role requesting a missing order.
- Write a small decision table with multiple approved, equivalent roles.
- Assert exact status, stable error code, header behavior, and a suitable response shape.
- Keep identity setup and test reporting independent so an authentication failure is not misreported as role coverage.
- Explain which conclusions an offline fake can and cannot support.

**Prerequisite:** Python dictionaries and functions; Day 4 Lessons 1–2 on REST responses and client setup.  
**Setup:** Python 3.10+. The two worked examples are standard-library scripts. No packages, model account, web server, token, or network are needed.

Open an empty practice folder. Run each example in its own file. Copy the Python blocks, not the terminal commands or expected output. The lesson uses fake fixture names and explicitly documented classroom roles. It does not verify credentials, exercise a real permissions system, or make requests.

------------------------------------------------------------------------

## 1. Two questions, in the right order

Imagine a training center with a reception desk and a records room. The receptionist first checks **who you are** using your approved identity record. Then the records-room clerk checks **what your assigned job permits**. Knowing your identity doesn't automatically mean you're allowed to inspect an order. Likewise, “the record doesn't exist” is a different answer from “your job doesn't let you see records.”

An API calls the first decision **authentication**. It establishes that the presented credential is acceptable for that service. The second decision is **authorization**. It determines whether the recognized caller is permitted to perform the requested operation. A **role** groups permissions, such as reading a receipt in the classroom mock. A **credential** is what a service uses to establish the identity; a role is a property assigned to that identity. The two are related, but a credential and a permission are not interchangeable.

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 5. Practical assignment: receipt summary role matrix

Implement a separate fake for a `receipt_summary` function. Assume the two approved reading roles receive the same summary; catalog is recognized but not permitted for this action. Fill the TODOs yourself.

### Starter template

Save as `03_practice_receipt_summary.py`.

```python
ROLES = {
    "summary-training-reader": "receipt-reader",
    "summary-training-support": "support-reader",
    "summary-training-catalog": "catalog-viewer",
}
ALLOWED = {"receipt-reader", "support-reader"}
SUMMARIES = {"RC-202": {"receipt_id": "RC-202", "item_count": 2}}


def receipt_summary(identity_fixture, current, receipt_id):
    # TODO: Return status, headers and a body for the four contract branches.
    # Keep current=False a known synthetic state, not real credential handling.
    raise NotImplementedError


def run_matrix():
    # TODO: Build unique case IDs; include two approved roles on RC-202.
    # TODO: Assert exact contract results and print only sanitized outcomes.
    raise NotImplementedError


if __name__ == "__main__":
    print("Starter loaded: implement the TODOs, then call run_matrix().")
```

The unmodified starter prints the single line shown in `print`. When you implement the missing functions, replace that line with `run_matrix()`.

### Acceptance criteria

- Anonymous and designated expired fixtures return `401 AUTH_REQUIRED` with the documented classroom challenge `Bearer realm="summary-training"`.
- Recognized catalog role gets `403 ROLE_FORBIDDEN` on RC-202.
- Receipt-reader and support-reader both get `200` and exactly the expected summary. Assert the literal body, not only equality between the two roles.
- An approved reader gets `404 RECEIPT_NOT_FOUND` on one known missing fixture ID.
- Every denial omits receipt fields; each case prints only label, status and stable code. Rerunning in a different order produces the same results by case ID.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

1. Which question does authentication answer?  
   A. Is the returned total correct? B. Is this identity recognized? C. Is this action permitted? D. Does the receipt exist?
2. Which case specifically exercises role refusal in the worked lab?  
   A. Anonymous. B. Expired. C. Recognized catalog role. D. Approved reader with missing receipt.
3. What belongs to the `401` contract here?  
   A. Receipt state. B. `WWW-Authenticate` challenge. C. A successful JSON receipt. D. A role change.
4. Both readers return `200`. What additional check matters?  
   A. Correct allowed representation. B. Require identical identities. C. Log both credentials. D. Ignore wrong receipt IDs.
5. A valid reader fixture cannot be provisioned. How should the run be reported?  
   A. Role denial passed. B. Treat viewer as reader. C. Setup blocked/incomplete. D. Convert it to `404`.
6. Why use the same existing receipt in the role comparison?  
   A. To reduce unrelated changes. B. It proves all roles have all permissions. C. It hides state bugs. D. It replaces a positive control.

### Answer key

1. **B.** Identity recognition precedes the permission decision. C is authorization.
2. **C.** That identity is established and its role lacks this documented permission.
3. **B.** The challenge is response metadata; it does not grant access.
4. **A.** A matching status cannot establish that the correct record or allowed fields were returned.
5. **C.** Missing setup means the role branch was not validated.
6. **A.** Holding the record fixed makes role the difference under test and clarifies why the result changed.

### Open interview questions

1. Walk through `401`, `403` and `404` in this lesson, and explain why a public `404` is not universally proof that a resource never existed.
2. How would you demonstrate two different role fixtures have equivalent read coverage without claiming broad role equivalence or logging credentials?
3. The role matrix passes locally, but the designated test reader cannot be established in approved QA. What conclusions remain useful, and what evidence is still missing?

------------------------------------------------------------------------

## 7. Lesson 3 pass checklist

- [ ] I can explain identity and permission with my own example.
- [ ] I ran both worked scripts and reproduced their output.
- [ ] My separate summary matrix checks all six rows, including equivalent allowed roles and error bodies.
- [ ] I treat provisioning failures as incomplete coverage, not successful role denials.
- [ ] I answered at least five of six MCQs and can explain all three open questions.

## Quick revision sheet

| Concept | Remember | Evidence |
|---|---|---|
| Authentication | Recognize the caller first | Identity fixture and challenge behavior |
| Authorization | Permission is action-specific | One fixed record, several approved role fixtures |
| Equivalent roles | Same access for this operation only | Literal expected body for each allowed role |
| Denial contract | Numeric status plus documented shape | Stable error code, headers, no receipt fields |
| Positive control | Known good request using same test record | Expected success with correct representation |
| Safe report | Publish results, not credentials | Case ID, status, stable code, setup classification |

