# 2. Page Object Model

[Previous](1_Automation_Framework_Architecture.md) · [Day 3 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Selenium_WebDriver.md)

## The test clicked the right button yesterday. Why did a sort change break it?

A **page object** gives tests methods for user actions such as checking an order. It keeps element lookup details in one place. Choose the target by its business identity so the test can survive a change in screen layout.

| What you observe | How to interpret it |
|---|---|
| The test always clicks the first row | After a sort it can click the right type of button on the wrong order. |
| The page finds ORD-101 and then searches inside that row | The action stays tied to the requested order even if its position changes. |
| The page returns the displayed order and decision | The test compares both with independent expectations. The helper cannot silently decide what should pass. |

**Try it yourself**

Where would you put a check that the page loaded? Where would you verify that day 30 qualifies?

**Check your reasoning**

The page object can check that its required controls are available before interacting. The test owns the policy expectation for day 30.

### A sample interview answer

> I expose actions with names from the user journey and keep selectors in the page or component object. I scope repeated controls to a specific row, wait for the current operation and return observable results. The test decides whether the business outcome is right.

---

## Worked examples

Start with the reorder example. Then follow the row ID through selection, action and observation. The local fake screen lets you practice the design before adding browser setup.

**Prerequisites** — Day 1 classes and methods, and Day 3 Lesson 1 framework layers.

**Setup** — Python 3.10+ only. Examples use small offline doubles that simulate a returns screen. There is no browser to install and no live service to contact. Copy each Python block into the file named above it and compare its output to the transcript beneath it.

## 1. What is a Page Object?

Imagine a user selects `ORD-101` from an order list, presses **Check eligibility**, and sees that the order is eligible. You wrote the test with “click the first row's first button.” The next release puts more recent orders first. The product still works; your test still clicks a button, but the button now belongs to a different order.

A **Page Object** is a small class that represents a screen's useful actions and observable state. A test asks it to “check eligibility for this order,” while the page object knows which controls to use. The test still decides and checks what should happen. If the page changes layout without changing behavior, the screen details should change in one place rather than in every scenario.

### Watch an index quietly choose the wrong row

Save as `01_position_vs_identity.py`.

```python
before = [
    {"order_id": "ORD-101", "button": "Check eligibility"},
    {"order_id": "ORD-102", "button": "Check eligibility"},
]
after = [before[1], before[0]]

print("First row before:", before[0]["order_id"])
print("First row after:", after[0]["order_id"])

target = next(row for row in after if row["order_id"] == "ORD-101")
print("Selected by ID:", target["order_id"], "| button:", target["button"])
```

Run `python 01_position_vs_identity.py`.

```text
First row before: ORD-101
First row after: ORD-102
Selected by ID: ORD-101 | button: Check eligibility
```

- Both rows have the same button label; the label alone doesn't identify an order.
- Index `0` selects whoever came first. That may be right if **first place** is the behavior you're testing, but here the scenario cares about **which order**.
- The expression inside `next` searches for the intended ID instead. In real automation, check the match is unique when the screen promises it; `next` alone would pick one even if duplicate rows exist.

**Pause and predict:** What if both orders say “Eligible”? An assertion that checks only that phrase can pass even when the wrong row was clicked. Verify the visible order identity with the outcome. Otherwise, your browser can do the wrong thing and still look green.

## 2. Give the page an action and the test an expectation

A clean page API describes what the user can do: `check_order`, `open_return_reason`, or `read_result`. Avoid passing raw locators through every test. A method called `click(selector)` just moves a browser call without giving it meaning. Also, avoid calling a method `check_eligible_order` if it clicks a button used for eligible, denied and unknown results alike.

### Build your first Page Object

Save as `02_returns_page.py`. The two controls and one result below are simulated; their identifiers stand in for real locators.

```python
class FakeScreen:
    def __init__(self):
        self.filled_id = None
        self.result = ("", "Ready")

    def fill(self, control, value):
        assert control == "order-input"
        self.filled_id = value
        print("TYPE:", value)

    def click(self, control):
        assert control == "eligibility-button"
        choices = {"ORD-101": "Eligible", "ORD-102": "Not eligible"}
        self.result = (self.filled_id, choices.get(self.filled_id, "Unknown"))
        print("CLICK:", control)

class ReturnsPage:
    ORDER_INPUT = "order-input"
    CHECK_BUTTON = "eligibility-button"

    def __init__(self, screen):
        self.screen = screen

    def check_order(self, order_id):
        self.screen.fill(self.ORDER_INPUT, order_id)
        self.screen.click(self.CHECK_BUTTON)

    def read_result(self):
        return self.screen.result

page = ReturnsPage(FakeScreen())
page.check_order("ORD-102")
actual = page.read_result()
assert actual == ("ORD-102", "Not eligible")
print("OBSERVED:", actual)
```

Run `python 02_returns_page.py`.

```text
TYPE: ORD-102
CLICK: eligibility-button
OBSERVED: ('ORD-102', 'Not eligible')
```

### Understand each connection

- `FakeScreen` is the test double. It executes a small deterministic simulation of UI actions and their outcomes; it isn't a browser.
- `ReturnsPage(FakeScreen())` supplies the page's dependency, just as you supplied an order reader to a workflow in Lesson 1.
- The class constants keep the control names close to the methods that use them. `check_order` fills the ID before clicking the button.
- `read_result` returns the observed pair without deciding the test outcome. The test's `assert` supplies its own expected pair.

A page object can check prerequisites, such as “the input belongs to this form” or “the result panel is ready,” because these let it perform the interaction. It should not silently turn every nonempty readout into a pass. If the product shows “Unknown” for a missing order, the same action should work in a test that *expects* “Unknown.”

**Pause and predict:** In a scratch copy, switch the test input and expected pair to ORD-404 and “Unknown.” Which lines in the Page Object need to change? None. The fake already supplies a default decision, and the class describes the same action for any ID.

## 3. Give repeated parts their own component objects

A **component** models one useful region, like a result card, dialog, or order row. When a repeated label occurs ten times, start from the row that contains the correct order ID and find the label inside that region. You don't need ten different page methods. One row component can work with each row it is given.

| Question a test asks | Where to start |
|---|---|
| Is there one named “Order ID” input on the form? | A label within the relevant form |
| Which “Check eligibility” belongs to ORD-102? | The row for ORD-102, then its button |
| Which visible status is the current page result? | The result panel with an explicit region or test ID |
| Is the first item really the most recent order? | The first row, because position is the specific behavior under test |

### Find the exact row, then the exact control

Save as `03_scoped_row.py`. A local list models the visible rows. It checks that exactly one row is associated with the requested order.

```python
class OrderRow:
    def __init__(self, row):
        self.row = row

    def click_check(self):
        buttons = [name for name in self.row["buttons"] if name == "Check eligibility"]
        if len(buttons) != 1:
            raise LookupError("expected exactly one eligibility button in the order row")
        return self.row["order_id"], buttons[0]

class OrdersPage:
    def __init__(self, rows):
        self.rows = rows

    def order_row(self, order_id):
        matches = [row for row in self.rows if row["order_id"] == order_id]
        if len(matches) != 1:
            raise LookupError(f"expected one row for {order_id}, found {len(matches)}")
        return OrderRow(matches[0])

rows = [
    {"order_id": "ORD-102", "buttons": ["Check eligibility"]},
    {"order_id": "ORD-101", "buttons": ["Check eligibility", "See receipt"]},
]
page = OrdersPage(rows)
print("Scoped click:", page.order_row("ORD-101").click_check())

try:
    page.order_row("ORD-404")
except LookupError as error:
    print("Selection error:", error)
else:
    raise AssertionError("missing row should not be selected")
```

Run `python 03_scoped_row.py`.

```text
Scoped click: ('ORD-101', 'Check eligibility')
Selection error: expected one row for ORD-404, found 0
```

The page owns row lookup, and the returned `OrderRow` owns only the controls in that row. The command “click” is represented by a return value here so you can trace which control it would select. The same component class can be composed into a returns screen and an order history screen without requiring a common base page that knows every modal, result, or button.

**Pause and predict:** Add another ORD-101 row in a scratch copy. Would `order_row` return the first match or flag a problem? It raises `LookupError` because it found two. That exposes ambiguity instead of picking a result arbitrarily. In real browser tests, agree on stable labels, roles, or test IDs; avoid CSS selectors tied to visual rearrangement unless the rearrangement is precisely the requirement.

## 4. Read the result for this operation, not the previous one

A real application can finish a request *after* the click. “The panel exists” may describe the old panel. Checking the right order ID is necessary but not always sufficient: two successive checks can use the **same** order. If the application exposes a distinct operation reference or a reliable completion signal, use it to recognize the new result.

### Prove how a stale result looks like success

Save as `04_operation_identity.py`. In this fake, only `complete()` advances the simulated application. There is no sleep or background thread.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Result:
    request_number: int
    order_id: str
    decision: str

class FakeResults:
    def __init__(self):
        self.latest = Result(1, "ORD-101", "Eligible")
        self.pending = None

    def submit(self, order_id):
        self.pending = Result(self.latest.request_number + 1, order_id, "Not eligible")
        return self.pending.request_number

    def complete(self):
        self.latest = self.pending
        self.pending = None

class ResultsPanel:
    def __init__(self, screen):
        self.screen = screen

    def result_for(self, request_number, order_id):
        result = self.screen.latest
        if (result.request_number, result.order_id) != (request_number, order_id):
            return None
        return result

screen = FakeResults()
panel = ResultsPanel(screen)
request_number = screen.submit("ORD-101")

print("Order ID alone matches:", screen.latest.order_id == "ORD-101")
print("New result before completion:", panel.result_for(request_number, "ORD-101"))

screen.complete()
result = panel.result_for(request_number, "ORD-101")
assert result == Result(2, "ORD-101", "Not eligible")
print("Completed:", result.request_number, result.order_id, result.decision)
```

Run `python 04_operation_identity.py`.

```text
Order ID alone matches: True
New result before completion: None
Completed: 2 ORD-101 Not eligible
```

`submit` sets a pending result but leaves the old one visible. `result_for` compares the operation number **and** the order ID. It returns `None` while the old result is visible, then returns the new result so the test can assert its decision. This simulation supports one outstanding request; a system that permits overlapping checks must use a reliable way to correlate responses rather than infer a request number from the visible panel.

In a browser, don't implement synchronization by repeatedly calling an accessor as fast as possible or inserting a fixed sleep. Use a bounded, observable wait such as “the result has the new reference.” The Selenium and Playwright lessons show real browser examples. A double can prove scenario orchestration and modeling; it cannot certify accessibility, clickability, animation timing, DOM wiring, or that a backend accepted the request.

**Design check:** A reusable workflow can compose an order row, a reason dialog, and the resulting panel. It represents a goal across steps. The dialog component represents one region. Prefer composing those objects when a page needs them, rather than making every page inherit every operation. Keep real tool-specific waiting behavior visible rather than forcing a complete universal browser wrapper.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Page Object | Models a page's actions and observations |
| Component | Models a named region, such as a row or dialog |
| Workflow | Combines page actions to complete a user goal |
| Locator scope | Find the right parent before selecting a repeated control |
| Test assertion | Compare actual state to an independent expectation |
| Current result | Match operation identity as well as entity identity |
| Test double | Checks modeled behavior, not real DOM or service wiring |
| Composition | Reuse components on pages that need them |

References: [Selenium: Page Object Models](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/) and [Playwright Python: Page object models](https://playwright.dev/python/docs/pom).

[Open the assignment and quiz](Practice.md#lesson-2)

[Previous](1_Automation_Framework_Architecture.md) · [Day 3 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Selenium_WebDriver.md)

