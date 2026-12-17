# Day 3 -- Automation Frameworks for SDET 3 / GenAI Quality Engineer

## Lesson 1: Automation Framework Architecture

### Learning objectives

By the end of this lesson, you should be able to:

- Explain what an automation framework does beyond running test scripts.
- Choose where to test a rule, an API response, and a browser interaction.
- Draw the boundaries between tests, fixtures, page objects, clients, and workflows.
- Pass a dependency into a workflow so you can test it without a browser or service.
- Explain which evidence narrows a failure, and catch reports that are green but incomplete.
- Build a small, layered returns test project using isolated synthetic data.

**Prerequisite:** Day 1 classes and exceptions, and Day 2 pytest fixtures and test reporting.  
**Setup:** Python 3.10+. These exercises run locally with the standard library. They do not connect to a browser, database, or API. Save each example under the shown name; use the text beneath it to check your output, not as Python code.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

Assignments in the first half create two names for the same object. Two calls to the factory create two objects. In Day 2 you gave pytest a function-scoped fixture to get this behavior between cases. Scope is about **reuse**, not automatically freezing the data. Share immutable config such as a test timeout if justified; don't casually share a mutable record, cookie jar, or order store. For parallel runs against a sanctioned test environment, distinct test-owned IDs and cleanup limited to those IDs matter even when workers run in separate processes.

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

------------------------------------------------------------------------

## 5. Practical exercise: Build a mini returns framework

Use only Python and synthetic records. Create `policy.py`, `order_reader.py`, `workflow.py` and `test_returns.py`. A delivered order is eligible from day 0 through 30. Cancelled orders aren't eligible. A negative age is invalid. A reader returning a different ID must be rejected before the policy runs.

### Starter template

```python
# policy.py
def is_returnable(status, age_days):
    # TODO: reject a negative age and implement the rule.
    raise NotImplementedError


# order_reader.py
class MemoryOrders:
    def __init__(self, rows):
        # TODO: make an ID index owned by this reader.
        raise NotImplementedError

    def read(self, order_id):
        # TODO: return the matching record.
        raise NotImplementedError


# workflow.py
def check_order(reader, order_id):
    # TODO: read the record, verify it belongs to order_id, then call policy.
    # Import the policy function from policy.py in your split project.
    raise NotImplementedError


# test_returns.py
# TODO: write day 30, day 31, cancelled, and negative-age tests.
# TODO: write a matching-ID workflow test and a wrong-reader failure test.
# TODO: use fresh data; don't require one test to run before another.
```

### Expected behavior

- Four policy cases and two workflow cases pass, including the expected negative-age and wrong-ID errors.
- A wrong record with an otherwise valid delivered status is still rejected.
- Adding another reader doesn't require changes to the pure policy.
- Draw the test-to-support dependency arrows. Add one API check you would run later and a one-scenario browser plan stating the expected visible result. Don't claim those integrations ran.
- Submit the code and output, plus one example of missing case evidence that a green test count would miss.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. Where should the synthetic day-30 versus day-31 boundary be tested first?**

A. A pure policy test  
B. A browser screenshot comparison  
C. Test report generation  
D. A teardown fixture

**Q2. What is dependency injection in the order example?**

A. Storing the expected decision inside the reader  
B. Passing a reader into the workflow rather than creating it there  
C. Running tests in random order  
D. Importing a test from the client

**Q3. The response has all required fields but describes ORD-999 instead of ORD-101. What catches that?**

A. A successful HTTP status by itself  
B. A broader browser wait  
C. A comparison of requested and returned order IDs  
D. Checking that the JSON has three fields

**Q4. What belongs in a pytest fixture?**

A. The expected eligibility decision of every browser test  
B. The product rule for all callers  
C. A shared mutable dictionary all tests freely change  
D. Setup and cleanup for an owned test resource

**Q5. A test and its attempt to save a screenshot both fail. What should be reported?**

A. Only the screenshot error  
B. The original failure, plus the artifact error separately  
C. A pass if the screenshot wasn't available  
D. Only the test count

**Q6. Planned IDs are A, B, C; report rows are A, A, C. What do you know?**

A. B is missing and A was reported twice  
B. All intended cases ran because totals match  
C. B failed its assertions  
D. A's second run proves the first never happened

### Answer key

1. **A.** The rule is small and independent of rendering or transport.
2. **B.** The caller supplies the dependency and can swap it without rewriting the rule.
3. **C.** A shape check can't tell which otherwise valid object was expected.
4. **D.** Fixtures provide resources; tests retain meaningful expectations.
5. **B.** An artifact problem must not replace the evidence of the original failure.
6. **A.** The rows show a coverage accounting problem; they don't prove what B did.

### Conceptual interview questions

1. Draw three layers for the returns feature. Which check would you add after a day-30 UI failure and what would its result tell you?
2. How would you let an offline fake replace a real order reader without changing the workflow? What must still be checked with the actual service?
3. A suite passes locally but fails after another test edits test data in CI. How would you prove that sharing caused the failure and prevent it across workers?

------------------------------------------------------------------------

## 7. Lesson 1 pass criteria

- [ ] Explain why a customer-facing failure does not yet identify the broken layer.
- [ ] Keep domain rules, resource setup, UI interactions, and expected outcomes separate.
- [ ] Detect a response about the wrong order before using its decision.
- [ ] Finish the six practical tests with independent data and attach a small dependency diagram.
- [ ] Demonstrate the difference between execution coverage and reported passes.
- [ ] Score at least **5 out of 6** on the MCQs and answer all three interview questions.

**Submit:** The four exercise files, the result log, the diagram, and the interview answers. Review before moving to Lesson 2: Page Object Model.

------------------------------------------------------------------------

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

**End of Lesson 1 -- Automation Framework Architecture for SDET.**

References: [pytest fixture guide](https://docs.pytest.org/en/stable/how-to/fixtures.html) and [Python protocol typing](https://docs.python.org/3/library/typing.html#typing.Protocol).

