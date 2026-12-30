# 1. Automation framework architecture

[Previous](../02_Advanced_PyTest/6_Pytest_Conftest_and_Project_Design.md) · [Day 3 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Page_Object_Model.md)

## A day-30 order was incorrectly rejected. Which test should catch it first?

A **test framework** organizes setup, interactions, assertions and reporting so that a failure points you toward the cause. Take one rule, “A delivered order is eligible through day 30.” You can check the rule, the service and the screen independently.

| What you observe | How to interpret it |
|---|---|
| A Python function returns False for a delivered order on day 30 | Test the boundary logic directly with days 29, 30 and 31. |
| The rule passes but the API receives a different order ID | Check request construction and mapping. A browser assertion alone gives little detail here. |
| The API returns eligible but the screen displays a refusal | Replay the known response through the UI. Check how it maps the decision to text. |

**Try it yourself**

Do all 50 combinations of order age and status need a browser test?

**Check your reasoning**

Cover the decision table cheaply near the business rule. Choose browser cases that exercise critical journeys and UI-specific risks. Add more where the UI implements its own decisions.

### A sample interview answer

> I separate test data, actions and expected results. I put broad boundary coverage near the rule, verify contracts at the API layer and keep focused browser journeys for important user behavior. A failed test should tell me which operation and case were involved.

---

## Worked examples

Read the first example as three investigations of the same visible symptom. Later examples show why setup must be isolated and how a shared helper can accidentally hide a defect.

**Prerequisites** — Day 1 classes and exceptions, and Day 2 pytest fixtures and test reporting.

**Setup** — Python 3.10+. These exercises run locally with the standard library. They do not connect to a browser, database, or API. Save each example under the shown name; use the text beneath it to check your output, not as Python code.

## 1. What is automation framework architecture?

A customer types `ORD-101`, clicks **Check eligibility**, and sees “Not eligible.” The order was delivered 30 days ago. Our fictional policy includes day 30, excludes day 31, and rejects cancelled orders even inside the window.

From the screen alone, do you know what broke? Perhaps the rule excludes day 30. Perhaps the service sent back an older order. Or perhaps the browser displayed a previous result. A single failure tells you the customer saw a problem, but it doesn't yet tell you where to fix it.

A **test script** performs one check. A **framework** is the organized code and conventions that help multiple scripts prepare data, exercise a system, make assertions, and record what happened. **Architecture** is how those responsibilities are separated and connected. Think of the same division in a QA team: one person maintains test data, another keeps browser interactions stable, and someone owns the decision about whether a feature passes. In code, those responsibilities should be visible too.

### See what an all-in-one test hides

Save as `01_one_result_three_causes.py`. Three simulations all produce the same display text.

```python
target = "ORD-101"

runs = [
    ("policy", target, False, "Not eligible"),
    ("wrong order", "ORD-102", False, "Not eligible"),
    ("display", target, True, "Not eligible"),
]

for scenario, returned_id, eligible, text in runs:
    check = text == "Eligible"
    print(scenario, "| screen passed:", check)
```

Run `python 01_one_result_three_causes.py`.

```text
policy | screen passed: False
wrong order | screen passed: False
display | screen passed: False
```

The test compares only `text`. It detects what the user saw, but it doesn't use `returned_id` or `eligible` to locate the defect. This is a useful browser check, not a bad one. The mistake would be asking this *one* check to explain everything. Retain the full-journey test, then build faster checks that isolate the different responsibilities.

## 2. Put each question at the right test layer

A **unit test** checks a small piece of logic in isolation. A **contract test** checks what two parts of a system agree to send and receive: for example, requesting ORD-101 returns that same order, with the expected fields. A **browser journey** checks that a person can operate the real controls and see the correct effect. An **integration test** checks how actual parts work together; a faked response alone won't prove live integration behavior.

| Question | First useful check | Why |
|---|---|---|
| Is delivered day 30 accepted and day 31 rejected? | Unit test | The calendar boundary is independent of browser timing |
| Does an order response represent the order we requested? | API contract test | A good-looking status and schema can still describe the wrong order |
| Can the customer check the order and read the result? | Browser journey | The form, button and visible result must actually cooperate |
| Did the return persist after checkout? | Integration or end-to-end read-back | A success message is not proof the system committed a record |

This isn't a target percentage for each type of test. Ask, “What would a fault here look like, and which evidence can detect it directly?” Keep enough broad tests to prove the pieces meet, but don't make the browser test every age in a policy range if the browser does nothing special for those ages.

### Write the smallest test first

Save as `02_policy_boundaries.py`.

```python
def is_returnable(status, age_days):
    if age_days < 0:
        raise ValueError("age cannot be negative")
    return status == "delivered" and age_days <= 30

for status, age, expected in [
    ("delivered", 30, True),
    ("delivered", 31, False),
    ("cancelled", 12, False),
]:
    actual = is_returnable(status, age)
    assert actual is expected
    print(status, age, "->", actual)
```

Run `python 02_policy_boundaries.py`.

```text
delivered 30 -> True
delivered 31 -> False
cancelled 12 -> False
```

The function receives inputs and returns a decision. It has no browser to start, server to wait for, or account to reuse. The first two rows change **only the day**, so a failure points toward the boundary. The third supplies an age inside the window but changes the status. That isolates the cancellation rule.

**Pause and predict:** Replace `<= 30` with `< 30` in a scratch copy. Which row fails first? The day-30 row. If that row passes here and the customer still sees “Not eligible,” examine the order identity, upstream data, and screen rendering rather than changing the policy.

## 3. Give every layer a clear owner

Imagine replacing the browser library or changing the format of an order response. Which files should change? Put each decision where you would expect to maintain it.

```text
returns_project/
  returns_policy.py      pure business rule
  qa_support/
    clients/             transport, parsing and typed responses
    pages/               locators, page actions and readouts
    workflows/           multi-step scenario operations
    models.py            small objects crossing those boundaries
  tests/
    conftest.py          test-owned data and resource lifecycles
    unit/                focused rule checks
    contract/            provider/consumer expectations
    ui/                  representative customer journeys
  artifacts/             limited diagnostic evidence
```

Tests call support code; support code should not import the tests to get expected outcomes. Keep browser locators out of API clients. Put setup and teardown into fixtures, not into the pure policy function. Depending on the team, product code and QA support may be separate projects; the important part is that each piece avoids depending on an unrelated test.

### Make the test's assertion readable

If a page helper named `check_eligibility` returns `True` whenever it sees *any* nonempty text, the test no longer knows whether the page says “Eligible” or even which order it refers to. Have the helper return an observable result. Let the test assert equality with its own independently chosen expected value.

### Pass in a reader instead of creating it inside the workflow

Save as `03_workflow_reader.py`. Everything is offline. A **reader** is an object that can supply an order given an ID. This example uses a dictionary; a different reader could later supply data from an approved test service.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Order:
    order_id: str
    status: str
    age_days: int

class MemoryOrders:
    def __init__(self, *orders):
        self.rows = {order.order_id: order for order in orders}

    def read(self, order_id):
        return self.rows[order_id]

class WrongOrderReader:
    def read(self, order_id):
        return Order("ORD-999", "delivered", 10)

def check_eligibility(reader, requested_id):
    order = reader.read(requested_id)
    if order.order_id != requested_id:
        raise ValueError(f"asked for {requested_id}, got {order.order_id}")
    return order.status == "delivered" and 0 <= order.age_days <= 30

data = MemoryOrders(Order("ORD-101", "delivered", 30))
print("Good reader:", check_eligibility(data, "ORD-101"))

try:
    check_eligibility(WrongOrderReader(), "ORD-101")
except ValueError as error:
    print("Contract failure:", error)
else:
    raise AssertionError("the wrong order should not be accepted")
```

Run `python 03_workflow_reader.py`.

```text
Good reader: True
Contract failure: asked for ORD-101, got ORD-999
```

- `Order` gives fields stable names, and `frozen=True` prevents reassignment of fields in this simple record.
- `reader` is passed into the function. The function doesn't decide where or how to fetch the data. This is **dependency injection** without a special library.
- Both reader classes implement `read`. The function can call either. A type hint such as a Python `Protocol` could document that shared shape; it still wouldn't prove either reader returns the right entity.
- Checking identity **before** evaluating policy prevents an otherwise valid wrong order from being treated as a successful scenario.

**Pause and predict:** ORD-999 is delivered and only ten days old. Without the identity check, what happens? It returns `True`, incorrectly attaching ORD-999's eligibility to ORD-101. A response with all the right fields can still be about the wrong thing. In a full project, put that contract check at the adapter/workflow boundary, then call the shared policy function rather than repeat the rule in each browser test.

## 4. Isolate state and preserve useful evidence

### 4.1 Create fresh state when a test can mutate it

The cheapest place to detect leakage is before real browsers or HTTP sessions enter the story. Save as `04_state_ownership.py`.

```python
def make_order():
    return {"order_id": "ORD-101", "status": "delivered"}

shared = make_order()
first_case = shared
second_case = shared
first_case["status"] = "cancelled"
print("Shared setup, case two:", second_case["status"])

first_case = make_order()
second_case = make_order()
first_case["status"] = "cancelled"
print("Fresh setup, case two:", second_case["status"])
```

Run `python 04_state_ownership.py`.

```text
Shared setup, case two: cancelled
Fresh setup, case two: delivered
```

The first two names point to one dictionary. Two calls to the factory give you two independent dictionaries. Fixture scope controls how often pytest reuses a value. The fixture must still create fresh data when a case needs it.

Share immutable settings such as timeouts. Isolate mutable orders and cookies. Parallel workers may share a backend even when they run in separate processes, so use distinct test IDs and clean up only the records each test owns.

### 4.2 The result report must mention what did not run

Save as `05_evidence_check.py`.

```python
from collections import Counter

planned = Counter(["policy-30", "contract-id", "ui-result"])
observed = Counter(["policy-30", "policy-30", "ui-result"])

print("Same totals?", sum(planned.values()) == sum(observed.values()))
print("Missing:", dict(planned - observed))
print("Extra:", dict(observed - planned))
```

Run `python 05_evidence_check.py`.

```text
Same totals? True
Missing: {'contract-id': 1}
Extra: {'policy-30': 1}
```

Treat coverage separately from pass/fail. When a failure occurs, record the case ID, whether it failed in setup, the test body or cleanup, and the smallest safe artifact that explains the difference between expected and observed behavior. If a screenshot itself fails, retain the original assertion and report the screenshot error separately. Don't log credentials or unrelated customer details. A successful report audit still doesn't prove the browser ran; reconcile with trusted runner output or recorded evidence from that same run.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Test layer | Pick the simplest reliable view of the risk |
| Unit test | Isolate the rule, such as day 30 versus day 31 |
| Contract test | Check identity and agreed response behavior |
| Browser journey | Prove a person can complete the intended interaction |
| Dependency injection | Pass the needed reader or client in |
| Fixture | Owns setup and cleanup, not business expectations |
| State isolation | Fresh data or verified independent resource ownership |
| Evidence audit | Missing and duplicate IDs can hide behind matching totals |

References: [pytest fixture guide](https://docs.pytest.org/en/stable/how-to/fixtures.html) and [Python protocol typing](https://docs.python.org/3/library/typing.html#typing.Protocol).

[Open the assignment and quiz](Practice.md#lesson-1)

[Previous](../02_Advanced_PyTest/6_Pytest_Conftest_and_Project_Design.md) · [Day 3 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Page_Object_Model.md)

