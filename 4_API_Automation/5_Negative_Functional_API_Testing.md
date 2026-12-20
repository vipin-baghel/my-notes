# Day 4 -- REST API Automation for SDET 3 / GenAI Quality Engineer

## Lesson 5: Negative Functional API Testing

### Learning objectives

By the end of this lesson, you should be able to:

- Explain a negative functional test and design a known-good positive control.
- Choose ordinary input, boundary, lifecycle, and duplicate cases from a written contract.
- Assert the exact response and independently verify that rejected requests leave state unchanged.
- Distinguish a documented rejection from a timeout with unknown outcome.
- Build a small offline test suite and explain how it would catch an ordinary product defect.

**Prerequisite:** Day 4 Lessons 1–4; Day 1 Python functions, dictionaries, and exceptions.  
**Setup:** Python 3.10+. These classroom examples run in memory. No dependencies, web server, API key, credentials, or networking are needed.

Use an empty practice folder. Save the Python examples to the names shown. Do not paste terminal output or headings into a Python file.

------------------------------------------------------------------------

## 1. A negative test should pass when rejection is correct

At a returns counter, a valid form for an eligible order should produce a receipt. A blank form should produce a clear explanation, not open a return behind the customer's back. An order outside the return window needs a different explanation. The QA task is to test these distinct outcomes, not to collect as many errors as possible.

A **positive test** asks whether a permitted operation succeeds under valid conditions. A **negative functional test** asks whether the system handles an unsupported input or business state as the product contract says it should. The test itself passes when the documented handling occurs. A **positive control** is a known-good comparison, such as a delivered order on day 30 with an allowed reason.

Start with the control, then change one meaningful fact. If a missing-reason case also changes to an absent order and expects only “some 4xx,” it can pass on the wrong validation branch. Testing two invalid conditions together can be useful, but deliberately call it a **precedence check**, and assert the documented order rather than assuming every service validates fields the same way.

| Dimension | Positive control | Change one fact | Expected in this lesson |
|---|---|---|---|
| Presence | Day-30 delivered order and valid reason | Omit reason, or set null | `400 REASON_REQUIRED` |
| Accepted value | Same eligible order | Number or unsupported reason string | `422 REASON_INVALID` |
| Boundary | Day 30 allowed | Day 31, all else the same | `422 ORDER_NOT_ELIGIBLE` |
| Lifecycle | Delivered order | Known cancelled order inside window | `422 ORDER_NOT_ELIGIBLE` |
| Lookup | Known existing order | Explicit nonexistent fixture ID | `404 ORDER_NOT_FOUND` |
| Business state | First accepted return | A second request for that recorded order | `409 RETURN_ALREADY_EXISTS` |

The strings and status choices above are fictional. In HTTP a `409` indicates a conflict with current resource state; `422` can indicate that instructions cannot be processed despite understood request content. Use provider-documented error contracts and stable application codes; don't impose this training matrix on unrelated APIs. [RFC 9110: Client Error 4xx](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5)

------------------------------------------------------------------------

## 2. See the change at the boundary

A **boundary** is where permitted behavior changes. Our fixture says the standard return window is zero through 30 calendar days inclusive. Day 30 is inside; day 31 is outside. Day 29 is a nearby interior control, and day 0 checks the inclusive lower bound. This example receives an already validated integer age; converting customer dates or parsing a request would need separate tests.

Save as `01_window.py`.

```python
def in_window(age_days):
    return 0 <= age_days <= 30


for day, expected in [(0, True), (29, True), (30, True), (31, False)]:
    actual = in_window(day)
    assert actual is expected, f"day {day}"
    print(f"day {day}: {'eligible' if actual else 'ineligible'}")
```

Run `python 01_window.py`. Exact output:

```text
day 0: eligible
day 29: eligible
day 30: eligible
day 31: ineligible
```

### Understand the control

- The expected values are literal and reviewed against the written rule. The test does not calculate its expected value with the same comparison used by the function.
- Both accepted and rejected behavior matter. A function that rejects every order would appear to pass a suite with only invalid days.
- On a scratch copy you can replace `<= 30` with `< 30`, run it, and then restore it. You should see `AssertionError: day 30` after the day-29 line. This demonstrates that the suite detects an ordinary off-by-one defect in your own example.

**Pause and predict:** If day 31 remains rejected after that mistake, why isn't it enough? Because the mistake changes only what happens at day 30. The tests on the two sides carry different evidence.

------------------------------------------------------------------------

## 3. Check what the system recorded, not only what it said

The HTTP-style reply is what the caller was told. Independent readback is evidence of what the service recorded. A conflict response could be correct on the surface and still overwrite an accepted reason. An error envelope and an unchanged count would miss that defect. Compare the relevant record identity and values as well.

A **snapshot** is a copy of the state you intend to compare. The fake's values are immutable tuples of strings, so a copied dictionary is sufficient. A more complicated mutable nested record needs an independently captured representation. A real service may use a documented read API or reconciliation result rather than exposing its internals. Use only the sanctioned QA fixtures and observation paths. An immediate empty display does not establish a final outcome in a system that updates asynchronously.

### Worked lab: reason, boundary, lifecycle, lookup, and duplicate

Save as `02_negative_returns.py`.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Order:
    state: str
    age_days: int


class ReturnsService:
    def __init__(self):
        self.orders = {
            "ORD-030": Order("delivered", 30),
            "ORD-031": Order("delivered", 31),
            "ORD-CAN": Order("cancelled", 5),
        }
        self._returns = {}

    def snapshot(self):
        return dict(self._returns)

    @staticmethod
    def error(status, code):
        return status, {"error": {"code": code}}

    def create(self, order_id, payload):
        reason = payload.get("reason")
        if reason is None:
            return self.error(400, "REASON_REQUIRED")
        if not isinstance(reason, str) or reason not in {"damaged", "wrong_item"}:
            return self.error(422, "REASON_INVALID")
        order = self.orders.get(order_id)
        if order is None:
            return self.error(404, "ORDER_NOT_FOUND")
        if order.state != "delivered" or not 0 <= order.age_days <= 30:
            return self.error(422, "ORDER_NOT_ELIGIBLE")
        if order_id in self._returns:
            return self.error(409, "RETURN_ALREADY_EXISTS")
        record_id = f"RET-{len(self._returns) + 1:03}"
        self._returns[order_id] = (record_id, reason)
        return 201, {"return_id": record_id, "order_id": order_id}


CASES = [
    ("missing-reason", "ORD-030", {}, 400, "REASON_REQUIRED"),
    ("null-reason", "ORD-030", {"reason": None}, 400, "REASON_REQUIRED"),
    ("wrong-type", "ORD-030", {"reason": 5}, 422, "REASON_INVALID"),
    ("unsupported-reason", "ORD-030", {"reason": "changed_mind"},
     422, "REASON_INVALID"),
    ("day-31", "ORD-031", {"reason": "damaged"}, 422, "ORDER_NOT_ELIGIBLE"),
    ("cancelled", "ORD-CAN", {"reason": "damaged"}, 422, "ORDER_NOT_ELIGIBLE"),
    ("absent-order", "ORD-404", {"reason": "damaged"}, 404, "ORDER_NOT_FOUND"),
]

for label, order_id, payload, expected_status, code in CASES:
    service = ReturnsService()
    before = service.snapshot()
    status, body = service.create(order_id, payload)
    assert (status, body) == (expected_status, {"error": {"code": code}}), label
    assert service.snapshot() == before, label
    print(f"{label}: {status} {code}; unchanged")

service = ReturnsService()
status, body = service.create("ORD-030", {"reason": "damaged"})
assert (status, body) == (201, {"return_id": "RET-001", "order_id": "ORD-030"})
saved = service.snapshot()
assert saved == {"ORD-030": ("RET-001", "damaged")}
print("day-30-control: 201 RET-001; recorded")

status, body = service.create("ORD-030", {"reason": "wrong_item"})
assert (status, body) == (409, {"error": {"code": "RETURN_ALREADY_EXISTS"}})
assert service.snapshot() == saved
print("duplicate: 409 RETURN_ALREADY_EXISTS; original unchanged")
print("9 cases passed")
```

Run `python 02_negative_returns.py`. Exact output:

```text
missing-reason: 400 REASON_REQUIRED; unchanged
null-reason: 400 REASON_REQUIRED; unchanged
wrong-type: 422 REASON_INVALID; unchanged
unsupported-reason: 422 REASON_INVALID; unchanged
day-31: 422 ORDER_NOT_ELIGIBLE; unchanged
cancelled: 422 ORDER_NOT_ELIGIBLE; unchanged
absent-order: 404 ORDER_NOT_FOUND; unchanged
day-30-control: 201 RET-001; recorded
duplicate: 409 RETURN_ALREADY_EXISTS; original unchanged
9 cases passed
```

### Trace the failures and success

1. **Missing vs. null.** `payload.get("reason")` returns `None` in both cases. Both are intentionally mapped to one code by this contract, yet both inputs are separately tested. This fake receives an already parsed dictionary. A separate transport-layer parser test would be needed for malformed JSON; invalid syntax and rejected domain input are different concepts.
2. **Wrong type vs. wrong value.** A number fails the type test. `changed_mind` is a string but not one of the accepted values. These two reasons for rejection share a stable code here, not a test case.
3. **Day 31 vs. cancelled.** The request reason is valid and each record exists. Both fail the eligibility condition, one because of age and one because of lifecycle. Both preconditions independently matter.
4. **Duplicate.** The test arranges a recorded return inside its own scenario, then makes an ordinary second request with a different reason. It checks both the response and the original record contents. It does not depend on the entire suite being run in a specific order.
5. **Positive control.** Accepted day 30 proves both the contract and the observed state. A `201` without a recorded return would not be enough.

### Lab variation

Add a thought experiment, not a change to the production-style fixture: the duplicate returns the expected error and keeps one row, but the second reason replaces the first. Which assertions detect it? Only a check of the accepted record's state, not a status-only or count-only test. Explain why the `saved` comparison detects it even if the status, JSON code, and return ID remain identical.

------------------------------------------------------------------------

## 4. A timeout is not a business rejection

A **documented rejection** returns an observed response such as `409 RETURN_ALREADY_EXISTS`. A **client timeout** means the client did not get a response in time; it does not, on its own, establish whether the operation committed. The same client symptom can arise when nothing was recorded and when the service recorded success but the response did not arrive. Do not infer approval or rejection from that symptom.

| Client observation | Independent evidence | Honest status |
|---|---|---|
| Timeout | Authoritative reconciliation unavailable | Unknown outcome |
| Timeout | Reliable readback shows the expected record | Recorded despite missing response |
| Timeout | Authoritative reconciliation confirms no write | No write confirmed |
| `409` with expected code | Original record preserved | Rejection and state agree |

To test fault handling offline, use labelled fixtures with both possible states behind an identical client timeout, and prove the report waits for appropriate evidence. Don't automatically send another creation to find out. In an approved integration, use the app's documented readback or reconciliation and account for propagation timing. If confirmation never arrives, record that gap rather than inventing certainty.

### Guided exercises with solutions

1. **Missing reason also uses a missing order.**  
   **Solution:** Fix the input to use the known-good order and omit only the reason. Reserve multi-fault cases for documented precedence.
2. **Day 31 is refused; is the deadline covered?**  
   **Solution:** Not yet. Add day 30 for inclusivity and day 29 as an interior comparison. Exercise day 0 separately.
3. **Correct `409` and unchanged count, different reason.**  
   **Solution:** Functional state verification fails. Compare the original stored values, not merely count or returned code.
4. **The response is absent and the record view is unsettled.**  
   **Solution:** Mark the outcome unknown. A client timeout is neither proof of rejection nor proof of a recorded action.

------------------------------------------------------------------------

## 5. Practical assignment: a fictional pickup booking

Build a separate in-memory pickup fake. Day 0 through day 7 is allowed, inclusive, with state `ready`. The only accepted time slots are `morning` and `afternoon`. Derive your tests from the acceptance criteria rather than copying the return code unchanged.

### Starter template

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

### Acceptance criteria

- A ready day-7 fixture and valid slot produce `201` and one booking with a matching order ID.
- Missing/null slot yields `400 SLOT_REQUIRED`; wrong type and disallowed slot value yield `422 SLOT_INVALID`.
- Day 8 or cancelled with a valid slot yields `422 PICKUP_NOT_ELIGIBLE`.
- A known absent record with valid slot yields `404 ORDER_NOT_FOUND`.
- An ordinary second booking on the same accepted record yields `409 PICKUP_ALREADY_EXISTS`. The original ID and slot remain intact.
- Every refusal asserts the exact error envelope and unchanged state. Describe one separate timeout case whose result would remain unknown until reconciliation.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

1. What isolates the missing-reason branch?  
   A. Use an absent order. B. Omit reason from the known-good case. C. Accept any `4xx`. D. Restore reason after the check.
2. What checks inclusivity?  
   A. Day 30 accepted and day 31 denied. B. Day 31 denied twice. C. Day 29 and 30 both denied. D. A count-only result.
3. Correct `409` with changed stored reason should be graded how?  
   A. Pass because the status matches. B. Pass because there is only one record. C. Fail the state check. D. Not a relevant test.
4. A client times out and no reliable readback is available. What can you report?  
   A. No write occurred. B. A write succeeded. C. The outcome remains unknown. D. The service returned `409`.
5. Why create a clean fake for each single-step row?  
   A. Avoid contamination and ordering dependencies. B. Simulate credentials. C. Avoid evidence collection. D. Reuse the prior rejection.
6. Why check `ORDER_NOT_ELIGIBLE` as well as `422`?  
   A. `422` can be returned for another rule. B. It proves success. C. It detects response time. D. It replaces the positive control.

### Explained answer key

1. **B.** Keep the intended order and change one input. An absent record could trigger another rule.
2. **A.** These adjacent cases confirm which side includes day 30.
3. **C.** The service must preserve accepted state even if it presents the correct error.
4. **C.** No completed response does not establish commit state.
5. **A.** Test state is explicit. A multi-step scenario can still set up its own record.
6. **A.** The stable code points to the intended domain rule more specifically than a status class.

### Open interview questions

1. Describe how you derive a small negative matrix from a written API contract and choose a reliable positive control.
2. What evidence would you use to prove a duplicate rejection preserved the original business state? Explain why status and count alone can both be misleading.
3. If a write operation times out, what can you tell a customer-facing system immediately, and which additional observation could change that conclusion?

------------------------------------------------------------------------

## 7. Lesson 5 pass checklist

- [ ] I can explain why a refused request can make a negative test pass.
- [ ] I ran both examples and reproduced every expected output row.
- [ ] My pickup assignment verifies outcomes and unchanged state without depending on check order.
- [ ] I distinguish malformed input, domain refusal and unknown commit status.
- [ ] I answered at least five MCQs and can reason through all three open questions.

## Quick revision sheet

| Concept | Remember | Evidence to retain |
|---|---|---|
| Positive control | Keep a known successful comparison | Valid setup and recorded result |
| Negative branch | Change one relevant fact | Exact status, stable code and response shape |
| Boundary | Check allowed and rejected sides | Day 30 accepted and day 31 denied |
| Duplicate state | Don't overwrite accepted data | Original ID, values and unchanged count |
| Test independence | No hidden previous setup | Fresh rows and self-contained scenarios |
| Response timeout | Unknown until independently verified | Authoritative reconciled outcome |

