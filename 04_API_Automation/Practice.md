# Practice

[Day 4 · API automation](README.md)

- [Lesson 1 · REST APIs and HTTP contracts](#lesson-1)
- [Lesson 2 · Python Requests](#lesson-2)
- [Lesson 3 · Authentication and role coverage](#lesson-3)
- [Lesson 4 · JSON Schema validation](#lesson-4)
- [Lesson 5 · Negative functional API testing](#lesson-5)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review REST APIs and HTTP contracts](1_REST_API_Contracts.md)

### Write a returns contract test matrix

Work in `returns_contract_practice.py` using synthetic data. The collection has delivered ORD-101 and ORD-102 and cancelled ORD-103. Get known/unknown order responses from the fake API. Also validate two receipt scenarios for RET-7: completed and still pending. Use pure functions or small in-memory responses; the local HTTP fixture is optional.

#### Starter template

```python
def get_order_fixture(order_id):
    # TODO: return (status, media_type, body) for known and missing order IDs.
    raise NotImplementedError

def assert_lookup(result, order_id, expected_status):
    # TODO: verify exact HTTP and media type, then select the right shape.
    # Success: assert requested identity. Missing: assert the machine error code.
    raise NotImplementedError

def verify_return_observation(receipt, observed):
    # TODO: prove matching operation identity and a terminal completed state.
    # Never treat a passing 202 or pending result as completion.
    raise NotImplementedError

# TODO: known ORD-101 succeeds; unknown ORD-404 has the documented error.
# TODO: introduce a 200 with a valid-looking wrong ID; assert it is rejected.
# TODO: check completed and pending result paths independently.
```

#### Expected behavior

- ORD-101 produces 200, JSON, and identity ORD-101; ORD-404 produces 404 and `ORDER_NOT_FOUND`.
- A well-formed 200 with the wrong ID fails an identity check. A 404 using an undocumented error code also fails.
- A receipt for JOB-7 remains non-passing until a matching completed operation names a return. Pairing JOB-7 with an observed JOB-8 is rejected even if the latter completed.
- Write one extra assertion for a collection page that has the right row count but a duplicate order. Use an exact ID list, set comparison plus duplicate detection, or another equivalent oracle.
- Run `python returns_contract_practice.py`. Completed positive examples must finish without traceback. Exercise deliberate failures using `try/except AssertionError` outside production code or an appropriate test helper; don't catch every error and call it proof.

Try these before reading the key.

### Quiz

**1. Which field indicates the format of the actual response body?**
- A. `Accept` from the request
- B. `Content-Type` from the response
- C. Method alone
- D. The path extension alone

**2. Which best checks whether the correct order was returned?**
- A. Status is 200
- B. There are three JSON fields
- C. Returned order ID equals the independent requested ID
- D. Time spent is under one second

**3. Which demonstrates DELETE idempotency, given the documented route?**
- A. The repeated request always returns the same status
- B. First request removes the resource; a repeat leaves it absent
- C. The resource reappears on the second request
- D. Both responses must contain JSON

**4. What does a 202 tell you?**
- A. The scheduled operation was accepted, not necessarily done
- B. Final state was successfully reached
- C. No body is legal under any contract
- D. The return eventually must succeed

**5. Your first two pages both return the expected row count. What else matters?**
- A. Nothing
- B. Whether JSON printed pretty
- C. Distinct IDs, coverage and contractually specified order/filters
- D. Every page's HTTP status must differ

**6. How should a client handle a legitimate 204 response in this lesson?**
- A. Require a JSON error code
- B. Convert it to 202
- C. Call a JSON parser because all routes are HTTP
- D. Check the no-content contract and do not decode JSON

<details>
<summary>Answer key and explanations</summary>

1. **B.** Accept describes what the client accepts, not the actual format.
2. **C.** The status and shape can remain valid for the wrong entity.
3. **B.** Idempotency concerns identical intended effect, not identical responses.
4. **A.** Verify outcome through a separate documented signal.
5. **C.** Expected lengths cannot detect duplicate pages or missing identities.
6. **D.** Empty content is expected, not malformed JSON.

</details>

### Answer aloud

1. Walk through a GET request and response for one fictional order. Which four checks would distinguish a wrong order, wrong state, wrong media type and wrong HTTP status?
2. A return POST times out. What can you conclude? Explain what evidence or documented guarantees you would need before considering repeating the operation.
3. Design a test for a report served over two cursor pages. What would you assert if order is promised, and what changes if order is unspecified but all IDs must be present exactly once?

### Self-assessment

- [ ] Explain method, path/query, representation, status and response headers.
- [ ] Write success and negative contracts with independent domain expectations.
- [ ] Demonstrate a 200 that fails the identity oracle.
- [ ] Explain safe vs. idempotent and a valid repeat with different status.
- [ ] Distinguish 202 and 204 from completed JSON success.
- [ ] Complete the practical exercise and score at least **5 out of 6** on the MCQs.
- [ ] Answer the three open questions with one runnable or traceable example.

**Submit:** your exercise, exact case outcomes and open-question answers. Review before Lesson 2: Python Requests.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Python Requests](2_Python_Requests.md)

### Write a filtered order-list wrapper

Work in `requests_practice.py`. Use a recording stub like the one above, with requests retained in its calls list. Nothing should contact a real API. The client lists synthetic orders by `status` and `region` and returns the original documented HTTP response. Distinguish transport failures and preserve the original exception. No retry is required.

#### Starter template

```python
import requests

class ListTransportError(RuntimeError):
    pass

def list_orders(session, base_url, status, region):
    # TODO: GET /orders with query params and timeout=(1, 2).
    # TODO: disable redirects so the first response can be asserted.
    # TODO: translate Timeout and ConnectionError, preserving their causes.
    raise NotImplementedError

class RecordingSession:
    def __init__(self, outcome):
        self.outcome = outcome
        self.calls = []

    def get(self, url, **options):
        # TODO: record the exact call; raise exception or return the outcome.
        raise NotImplementedError

# TODO: prove route/query/timeout/redirect settings.
# TODO: retain a synthetic 404 and separate timeout from connection failure.
# TODO: confirm the timeout records only one attempt.
```

#### Expected behavior

- Calling with `"delivered"` and `"North East"` records a GET to `/orders` and the two expected `params` entries. The space stays part of the value.
- The recorded timeout is `(1, 2)` and redirects are disabled.
- Synthetic 200 and 404 are returned unchanged and asserted separately.
- A simulated read timeout raises `ListTransportError` with the original `ReadTimeout` and one recorded request. A different connection error gives a separate explanation and preserves its own cause.
- Run `python requests_practice.py`. Completed assertions end without a traceback and do not contact the fake domain. Print a success line only after all of the above checks.

Attempt these before reading the key.

### Quiz

**1. Which keyword supplies properly encoded URL query arguments?**
- A. `params`
- B. `json`
- C. `headers`
- D. `timeout`

**2. What does `Session.prepare_request(...)` do in Example 1?**
- A. Sends a live GET
- B. Applies relevant session state to a prepared request without sending it
- C. Waits for the server to issue a cookie
- D. Converts all body formats to JSON

**3. When can you assert a negative response's status and error code directly?**
- A. Never, because Requests discards 4xx bodies
- B. Only by disabling exceptions globally
- C. When the HTTP response is received and the client preserves it
- D. Any timeout automatically provides the status

**4. What does `timeout=(1, 2)` mean?**
- A. A one-second connect limit and a two-second read limit
- B. Exactly three seconds from start to finish
- C. One retry followed by two retries
- D. Two seconds to finish all workflow attempts

**5. What if a legitimate response is 204 with no bytes?**
- A. `.json()` must produce an empty dict
- B. The endpoint is broken if JSON decoding fails
- C. Assert no content; do not decode JSON
- D. The next retry will provide the missing body

**6. Why inject a recording stub for the timeout case?**
- A. It confirms the actual endpoint was down
- B. It checks arguments and failure handling without real networking
- C. It confirms a request reached the backend
- D. It forces you to wait for a real timeout

<details>
<summary>Answer key and explanations</summary>

1. **A.** Params encodes query arguments; JSON supplies a request body.
2. **B.** Preparation is not transmission.
3. **C.** A documented 404 can be the expected protocol outcome.
4. **A.** Neither limit is the complete end-to-end deadline.
5. **C.** An intentionally empty 204 is not invalid API behavior.
6. **B.** The stub controls observations without a live network.

</details>

### Answer aloud

1. Sketch where you would own and close Sessions in a pytest suite with separate identities. Which state can persist, and how would you detect it leaking between tests?
2. Contrast a 503 response, a connection failure, and malformed JSON under a 200. What evidence would you report for each and why?
3. A creation request times out. Explain why a generic retry wrapper is risky, how you would check outcome, and what a recording stub can and cannot verify.

### Self-assessment

- [ ] Explain `params`, `json`, `data` and Session ownership.
- [ ] Predict the prepared URL or body and check exact shape.
- [ ] Preserve and assert a documented 404; handle 204 separately.
- [ ] Explain connect/read limits and how a workflow deadline differs.
- [ ] Complete the independent wrapper with deterministic transport tests.
- [ ] Score at least **5 out of 6** on the MCQs and answer all three interview questions.

**Submit:** your exercise file, assertion outcomes, and open-question answers. Review before Lesson 3: API Authentication.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Authentication and role coverage](3_Authentication_and_Role_Coverage.md)

### Receipt summary role matrix

Implement a separate fake for a `receipt_summary` function. Assume the two approved reading roles receive the same summary; catalog is recognized but not permitted for this action. Fill the TODOs yourself.

#### Starter template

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

#### Acceptance criteria

- Anonymous and designated expired fixtures return `401 AUTH_REQUIRED` with the documented classroom challenge `Bearer realm="summary-training"`.
- Recognized catalog role gets `403 ROLE_FORBIDDEN` on RC-202.
- Receipt-reader and support-reader both get `200` and exactly the expected summary. Assert the literal body, not only equality between the two roles.
- An approved reader gets `404 RECEIPT_NOT_FOUND` on one known missing fixture ID.
- Every denial omits receipt fields; each case prints only label, status and stable code. Rerunning in a different order produces the same results by case ID.

### Quiz

**1. Which question does authentication answer?**
- A. Is the returned total correct?
- B. Is this identity recognized?
- C. Is this action permitted?
- D. Does the receipt exist?

**2. Which case specifically exercises role refusal in the worked lab?**
- A. Anonymous.
- B. Expired.
- C. Recognized catalog role.
- D. Approved reader with missing receipt.

**3. What belongs to the `401` contract here?**
- A. Receipt state.
- B. `WWW-Authenticate` challenge.
- C. A successful JSON receipt.
- D. A role change.

**4. Both readers return `200`. What additional check matters?**
- A. Correct allowed representation.
- B. Require identical identities.
- C. Log both credentials.
- D. Ignore wrong receipt IDs.

**5. A valid reader fixture cannot be provisioned. How should the run be reported?**
- A. Role denial passed.
- B. Treat viewer as reader.
- C. Setup blocked/incomplete.
- D. Convert it to `404`.

**6. Why use the same existing receipt in the role comparison?**
- A. To reduce unrelated changes.
- B. It proves all roles have all permissions.
- C. It hides state bugs.
- D. It replaces a positive control.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Identity recognition precedes the permission decision. C is authorization.
2. **C.** That identity is established and its role lacks this documented permission.
3. **B.** The challenge is response metadata; it does not grant access.
4. **A.** A matching status cannot establish that the correct record or allowed fields were returned.
5. **C.** Missing setup means the role branch was not validated.
6. **A.** Holding the record fixed makes role the difference under test and clarifies why the result changed.

</details>

### Answer aloud

1. Walk through `401`, `403` and `404` in this lesson, and explain why a public `404` is not universally proof that a resource never existed.
2. How would you demonstrate two different role fixtures have equivalent read coverage without claiming broad role equivalence or logging credentials?
3. The role matrix passes locally, but the designated test reader cannot be established in approved QA. What conclusions remain useful, and what evidence is still missing?

### Self-assessment

- [ ] I can explain identity and permission with my own example.
- [ ] I ran both worked scripts and reproduced their output.
- [ ] My separate summary matrix checks all six rows, including equivalent allowed roles and error bodies.
- [ ] I treat provisioning failures as incomplete coverage, not successful role denials.
- [ ] I answered at least five of six MCQs and can explain all three open questions.

[Back to the workbook](#practice)

---

## Lesson 4

[Review JSON Schema validation](4_JSON_Schema_Validation.md)

### Validate a return receipt

### Define the contract before writing the schema

- Root object with required `receipt_id`, `status`, and `items`.
- `receipt_id` is a nonempty string. `status` is `received` or `refunded`.
- `items` is an array with at least one object. Each item has a nonempty `sku` and an `amount_minor` integer ≥ 0. Both are required.
- An optional `issued_at` must satisfy `date-time` when present. `null` is not allowed for this field in the exercise.
- Item objects are closed; the root is open for an additive top-level field.
- The actual receipt ID must equal an expected one independently supplied by the test.

#### Starter template

```python
from jsonschema import Draft202012Validator, FormatChecker

SCHEMA = {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    # TODO: declare the three root fields and required list.
    # TODO: add the nested item schema and strictness only at that level.
}

def make_validator():
    # TODO: check the schema, then use FormatChecker when building the validator.
    raise NotImplementedError

def diagnostics(validator, payload):
    # TODO: return sorted (path, rule_name) pairs from iter_errors.
    # Don't include response data or unrelated metadata in the report.
    raise NotImplementedError

def assert_requested_receipt(validator, payload, expected_id):
    # TODO: reject contract errors first; compare identity only if safe to read.
    raise NotImplementedError
```

### Plan cases before implementing the assertions

| Scenario | Required evidence |
|---|---|
| Valid payload for R-104 | No schema error; independent expected ID matches |
| New optional top-level Tracking field | Still schema-valid |
| Empty `items` | Fails `minItems` for `/items` |
| Second item's `amount_minor` is `"2500"` | Fails `type` at `/items/1/amount_minor` |
| First item lacks `sku` and has an extra key | Both `required` and `additionalProperties` are reported at the item |
| `issued_at = "yesterday"` | Fails `format` |
| `issued_at = null` | Fails `type`, not an absent-field error |
| Valid payload but ID R-105 when you requested R-104 | Schema succeeds; independent check fails |

Use synthetic values. Start with one positive case, then change **one** constraint for each failure. The item with both issues is an exception designed to demonstrate aggregation. For each failure attach just the path, rule name, and the corresponding synthetic case label. Don't attach a customer's full raw body.

**Expected submission:** your schema, tests for all eight cases, and a short explanation of why the root is open but items are closed. Include one example that passes the schema and fails an independent business check.

Try these without checking the key first.

### Quiz

**1. HTTP 200 and parseable JSON establish what?**
- A. Correct business state
- B. All contract requirements
- C. Only those two checks
- D. Correct values and IDs

**2. Which statement about `properties` and `required` is true?**
- A. All listed properties are mandatory
- B. Required checks presence; property schemas check permitted values
- C. They are interchangeable
- D. Required always bans null

**3. Which schema allows a present value to be either a string or JSON null?**
- A. `type: string`
- B. Remove required
- C. `"type": ["string", "null"]`
- D. Turn additional properties on

**4. In a path `/items/1/quantity`, which item is failing?**
- A. First
- B. Second
- C. Third
- D. Last

**5. Why not set `additionalProperties: false` everywhere?**
- A. It disables type validation
- B. It can reject harmless additive fields when those should be allowed
- C. It makes fields optional
- D. It stops JSON parsing

**6. When a date-time format must be enforced, what should you do?**
- A. Assume every validator enforces it
- B. Remove the rule
- C. Enable supported checks and test a known good and bad value
- D. Cast the timestamp to string

<details>
<summary>Answer key and explanations</summary>

1. **C.** HTTP and JSON parse checks say nothing by themselves about shape or business state.
2. **B.** Presence is a different test from what a value is allowed to be.
3. **C.** Explicitly name both permitted alternatives.
4. **B.** Array indices start at zero.
5. **B.** Strictness depends on the consumer and provider contract.
6. **C.** Exercise the actual checker; the earlier example shows why a declaration alone is insufficient.

</details>

### Answer aloud

1. A response changed `amount_minor` from integer to string. Walk through how you'd detect the regression and explain it to the API team using a minimal fixture.
2. A deployment adds a root property and breaks many contract tests. How would you determine whether the API broke compatibility or the tests are stricter than the agreed contract?
3. Tests say “all schemas valid,” but customers see the wrong receipt. What additional independent check would you write, and where should its expected ID come from?

### Self-assessment

- [ ] Show a parseable response whose schema validation fails and explain why.
- [ ] Distinguish missing, null, invalid type, and unexpected field.
- [ ] Identify the correct nested item using an error path.
- [ ] Prove date-time checks reject a bad value when enabled.
- [ ] Complete the receipt exercise, including a schema-valid but business-invalid case.
- [ ] Score at least **5 out of 6** and explain all three open questions.

[Back to the workbook](#practice)

---

## Lesson 5

[Review Negative functional API testing](5_Negative_Functional_API_Testing.md)

### A fictional pickup booking

Build a separate in-memory pickup fake. Day 0 through day 7 is allowed, inclusive, with state `ready`. The only accepted time slots are `morning` and `afternoon`. Derive your tests from the acceptance criteria rather than copying the return code unchanged.

#### Starter template

Save as `03_practice_pickup.py`.

```python
ORDERS = {
    "PK-007": ("ready", 7),
    "PK-008": ("ready", 8),
    "PK-CAN": ("cancelled", 3),
}
SLOTS = {"morning", "afternoon"}

class PickupService:
    def __init__(self):
        self._bookings = {}

    def snapshot(self):
        # TODO: Return a comparison-safe snapshot of the synthetic records.
        raise NotImplementedError

    def book(self, order_id, payload):
        # TODO: Return status and body for the contract branches.
        # TODO: Record an ID and slot only on success.
        raise NotImplementedError

def run_suite():
    # TODO: Isolate ordinary cases and construct a duplicate scenario.
    # TODO: Assert each response and verify post-request state.
    raise NotImplementedError

if __name__ == "__main__":
    print("Starter loaded: implement the TODOs and call run_suite().")
```

The untouched starter prints exactly that one line. When you have implemented the TODOs, replace the print with a call to `run_suite()`.

#### Acceptance criteria

- A ready day-7 fixture and valid slot produce `201` and one booking with a matching order ID.
- Missing/null slot yields `400 SLOT_REQUIRED`; wrong type and disallowed slot value yield `422 SLOT_INVALID`.
- Day 8 or cancelled with a valid slot yields `422 PICKUP_NOT_ELIGIBLE`.
- A known absent record with valid slot yields `404 ORDER_NOT_FOUND`.
- An ordinary second booking on the same accepted record yields `409 PICKUP_ALREADY_EXISTS`. The original ID and slot remain intact.
- Every refusal asserts the exact error envelope and unchanged state. Describe one separate timeout case whose result would remain unknown until reconciliation.

### Quiz

**1. What isolates the missing-reason branch?**
- A. Use an absent order.
- B. Omit reason from the known-good case.
- C. Accept any `4xx`.
- D. Restore reason after the check.

**2. What checks inclusivity?**
- A. Day 30 accepted and day 31 denied.
- B. Day 31 denied twice.
- C. Day 29 and 30 both denied.
- D. A count-only result.

**3. Correct `409` with changed stored reason should be graded how?**
- A. Pass because the status matches.
- B. Pass because there is only one record.
- C. Fail the state check.
- D. Not a relevant test.

**4. A client times out and no reliable readback is available. What can you report?**
- A. No write occurred.
- B. A write succeeded.
- C. The outcome remains unknown.
- D. The service returned `409`.

**5. Why create a clean fake for each single-step row?**
- A. Avoid contamination and ordering dependencies.
- B. Simulate credentials.
- C. Avoid evidence collection.
- D. Reuse the prior rejection.

**6. Why check `ORDER_NOT_ELIGIBLE` as well as `422`?**
- A. `422` can be returned for another rule.
- B. It proves success.
- C. It detects response time.
- D. It replaces the positive control.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Keep the intended order and change one input. An absent record could trigger another rule.
2. **A.** These adjacent cases confirm which side includes day 30.
3. **C.** The service must preserve accepted state even if it presents the correct error.
4. **C.** No completed response does not establish commit state.
5. **A.** Test state is explicit. A multi-step scenario can still set up its own record.
6. **A.** The stable code points to the intended domain rule more specifically than a status class.

</details>

### Answer aloud

1. Describe how you derive a small negative matrix from a written API contract and choose a reliable positive control.
2. What evidence would you use to prove a duplicate rejection preserved the original business state? Explain why status and count alone can both be misleading.
3. If a write operation times out, what can you tell a customer-facing system immediately, and which additional observation could change that conclusion?

### Self-assessment

- [ ] I can explain why a refused request can make a negative test pass.
- [ ] I ran both examples and reproduced every expected output row.
- [ ] My pickup assignment verifies outcomes and unchanged state without depending on check order.
- [ ] I distinguish malformed input, domain refusal and unknown commit status.
- [ ] I answered at least five MCQs and can reason through all three open questions.

[Back to the workbook](#practice)
