# Day 3 -- Automation Framework for SDET 3 / GenAI Quality Engineer

## Lesson 4: Playwright UI Automation

### Learning objectives

By the end of this lesson, you should be able to:

- Explain how browser, context and page fit together, and which one isolates session state.
- Select the proper control when a page has two buttons with the same accessible name.
- Distinguish actionability checks from an assertion about a new business result.
- Write repeatable tests for asynchronous updates, including a second request for the same order.
- Diagnose locator, timing and product failures using a local trace.

**Prerequisites:** Day 1 Python functions, Day 2 pytest fixtures, and basic HTML. Selenium knowledge is useful but not needed.  
**Setup:** Python 3.10+, pytest-playwright and a compatible Chromium installation. Use a new practice folder. The synthetic HTML application uses no accounts or external service.

```bash
python -m pip install pytest-playwright
python -m playwright install chromium
python -m pytest --version
```

Installing packages or browsers can require network access. Use preapproved preinstalled dependencies if your environment is offline. **Runtime note:** the expected browser transcripts require an installed, launchable Chromium. This training environment lacked the browser binary, so browser outcomes are documented as expected rather than observed. The pure Python sample was run separately, and the page logic was checked in a DOM stub. Neither check is a browser run.

------------------------------------------------------------------------

## 1. Start with the manual QA case

A fictional Returns Desk has a main form and a separate Help widget. Both buttons say **Check eligibility**. The main form calculates the status of a synthetic order. The Help widget simply opens guidance. Here is the manual case:

1. Find the Returns region. Enter `ORD-101` in **Order ID**.
2. Click **Check eligibility** inside Returns, not the identically named Help button.
3. Wait for a **new lookup** to finish, then verify `ORD-101: Eligible`.
4. Verify that Help was not opened.

“Click the first button on the page” is not the same requirement. Moving the Help widget above Returns should not invalidate the workflow. Starting with scope expresses the user's intent, not the accident of layout order.

| Object | Plain-language picture | When to use |
|---|---|---|
| Browser | An engine process | Can share startup across independent tests |
| Browser context | A session profile within a browser | Separate contexts for independent actors or test cases |
| Page | One tab within a context | Use two tabs in one context when they should share session state |
| Locator | A recipe describing what to find | Use a stable recipe; don't cache an element that may be replaced |

A context isolates browser cookies and relevant storage; it cannot isolate a shared server record. That requires controlled test data on the server too. The Python pytest plugin normally gives the default `page` fixture a fresh context per test. If you create extra contexts yourself, close them yourself. Reusing one mutable Page across unrelated tests can make them pass alone but fail together.

------------------------------------------------------------------------

## 2. Create the local page

Save as `returns_playwright.html`.

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Playwright Returns Lab</title>
<aside aria-label="Help">
  <button id="help" type="button">Check eligibility</button>
  <p id="help-message">No help requested</p>
</aside>
<main aria-label="Returns">
  <h1>Returns Desk</h1>
  <label for="order">Order ID</label>
  <input id="order">
  <button id="check" type="button">Check eligibility</button>
  <p id="status" data-testid="status" role="status"
     data-completed="0">Ready</p>
</main>
<script>
const orders = {
  "ORD-101": "Eligible",
  "ORD-102": "Not eligible",
};
let sequence = 0;
document.getElementById("help").addEventListener("click", () => {
  document.getElementById("help-message").textContent = "Help opened";
});
document.getElementById("check").addEventListener("click", () => {
  const id = document.getElementById("order").value.trim();
  const attempt = ++sequence;
  const status = document.getElementById("status");
  status.textContent = "Checking " + id;
  setTimeout(() => {
    if (attempt !== sequence) return;
    const next = document.createElement("p");
    next.id = "status";
    next.dataset.testid = "status";
    next.setAttribute("role", "status");
    next.dataset.completed = String(attempt);
    next.textContent = id + ": " + (orders[id] ?? "Unknown");
    status.replaceWith(next);
  }, 200);
});
</script>
</html>
```

The marker `data-completed` advances only after a terminal status is ready. The result element is replaced on completion. Help comes first in the document so a sloppy `first` selector reliably illustrates the wrong behavior. The application's delay simulates asynchronous work; it is not a timer for tests.

------------------------------------------------------------------------

## 3. First test: scope before interacting

Save as `test_01_playwright_controls.py`.

```python
from pathlib import Path

from playwright.sync_api import expect


HTML = Path(__file__).with_name("returns_playwright.html").read_text("utf-8")


def test_returns_region_has_its_own_controls(page):
    page.set_content(HTML)
    expect(page).to_have_title("Playwright Returns Lab")
    buttons = page.get_by_role("button", name="Check eligibility", exact=True)
    expect(buttons).to_have_count(2)
    returns = page.get_by_role("main", name="Returns")
    expect(returns.get_by_label("Order ID", exact=True)).to_be_visible()
    expect(returns.get_by_role("button", name="Check eligibility")).to_have_count(1)
    expect(returns.get_by_test_id("status")).to_have_text("Ready")
    print("CONTROL CHECK: 2 global, 1 in Returns")
```

Run `python -m pytest -q -s test_01_playwright_controls.py`. Ignore timings/progress dots:

```text
CONTROL CHECK: 2 global, 1 in Returns
1 passed
```

### Understand each line

- `def test_...(page):` requests a pytest plugin fixture. Pytest supplies a Page inside its context; don't call `page()` directly.
- `set_content(HTML)` loads a fixture into the tab. The inline script changes the DOM without networking.
- `get_by_role("main", name="Returns")` identifies an accessible landmark. Subsequent searches use its descendants. `get_by_label(...)` uses the association between the label and the form field.
- `get_by_test_id("status")` is a deliberate hook for a dynamic node. It does not prove accessibility; use role/name or independent checks where accessibility is the requirement.
- `to_have_count(2)` expects a collection. A single-target `buttons.click()` on that collection would raise a strictness error. A careless `first` would select Help. Fix the query, not the error output.

### Pause and predict

Suppose the button is initially covered by a spinner. A normal click waits for actionability, which commonly includes a unique, visible, stable, enabled target that can receive events. It may still time out if the spinner never clears. Making a forced click does not prove a frustrated user can perform the operation. Once the click succeeds, the status may still say “Checking.” Playwright cannot know which part of the app is your business result. Use a separate, retryable assertion on the observable transition. [Playwright actionability](https://playwright.dev/python/docs/actionability)

------------------------------------------------------------------------

## 4. Write a tiny offline rule, then use it in a real assertion

Save as `expected_marker.py`.

```python
def next_marker(previous):
    if not isinstance(previous, str) or not previous.isdecimal():
        raise ValueError("missing or invalid completed marker")
    return str(int(previous) + 1)


if __name__ == "__main__":
    print("First submission expects:", next_marker("0"))
    print("Second submission expects:", next_marker("1"))
```

Run `python expected_marker.py`. Expected:

```text
First submission expects: 1
Second submission expects: 2
```

The key assumption is **one click at a time** in the demo. Two successive lookups of `ORD-101` can end with identical text; each has a different marker. A concurrent production flow needs an exact app/request ID. Read the previous marker before submitting so you do not accept an already completed operation as proof.


### 4.1 Put the interaction and wait into a component object

Save as `test_02_playwright_returns.py` beside the HTML and helper.

```python
from pathlib import Path

import pytest
from playwright.sync_api import expect

from expected_marker import next_marker


HTML = Path(__file__).with_name("returns_playwright.html").read_text("utf-8")


class ReturnsPanel:
    def __init__(self, page):
        self.root = page.get_by_role("main", name="Returns")
        self.input = self.root.get_by_label("Order ID", exact=True)
        self.check = self.root.get_by_role("button", name="Check eligibility")
        self.status = self.root.get_by_test_id("status")

    def submit(self, order_id):
        marker = next_marker(self.status.get_attribute("data-completed"))
        self.input.fill(order_id)
        self.check.click()
        expect(self.status).to_have_attribute("data-completed", marker)
        return self.status.inner_text()


@pytest.fixture
def returns_panel(page):
    page.set_content(HTML)
    return ReturnsPanel(page)


@pytest.mark.parametrize("order_id, expected", [
    ("ORD-101", "Eligible"),
    ("ORD-102", "Not eligible"),
    ("ORD-404", "Unknown"),
])
def test_order_result(returns_panel, order_id, expected):
    assert returns_panel.submit(order_id) == f"{order_id}: {expected}"


def test_repeat_is_a_new_operation(returns_panel, page):
    assert returns_panel.submit("ORD-101") == "ORD-101: Eligible"
    assert returns_panel.submit("ORD-101") == "ORD-101: Eligible"
    expect(returns_panel.status).to_have_attribute("data-completed", "2")
    expect(page.locator("#help-message")).to_have_text("No help requested")
```

Run `python -m pytest -q test_02_playwright_returns.py --tracing=retain-on-failure`. Expected: **4 passed**. The three parameter sets use independent managed page contexts. The repeat test deliberately uses one context and page twice. The component owns UI interaction and synchronization; the tests own expected decisions.

The auto-retrying attribute assertion waits for fresh terminal state. Reading `inner_text()` once afterward is valid here because the mock keeps that result stable until another action. Reading it **before** the assertion could race. If the fresh result is wrong, get a decision failure, not a generic wait that keeps hunting for a valid answer. Playwright resolves the locator on each new action or assertion, so DOM replacement is not a reason to cache a handle or blindly repeat the click.

**Pause and predict:** What if you check only `expect(status).to_have_text("ORD-101: Eligible")` on both calls? In a real app preserving the old result during loading, the second assertion could pass immediately. Our lab sets interim text synchronously, but the marker deliberately avoids relying on that UI choice.

------------------------------------------------------------------------

## 5. Prove session isolation and learn to read a trace

### 5.1 Distinct tabs are not the same as distinct contexts

Save as `test_03_playwright_context.py`. This sets a **synthetic** cookie; no page visits the reserved HTTPS URL.

```python
def test_context_cookie_isolation(browser):
    origin = "https://returns.example.test/"
    first = browser.new_context()
    try:
        second = browser.new_context()
        try:
            first.add_cookies([{"name": "training_actor",
                                "value": "fake-A", "url": origin}])
            assert [c["value"] for c in first.cookies(origin)
                    if c["name"] == "training_actor"] == ["fake-A"]
            assert not any(c["name"] == "training_actor"
                           for c in second.cookies(origin))
            print("ISOLATION: cookie in first context only")
        finally:
            second.close()
    finally:
        first.close()
```

Run `python -m pytest -q -s test_03_playwright_context.py`. Expected:

```text
ISOLATION: cookie in first context only
1 passed
```

The positive control matters. A negative-only check for context B would also pass if context A never stored the cookie. Two tabs could show distinct DOM text while sharing a cookie. This verifies browser session state, not user-level separation of a shared backing database. Keep both contexts explicitly owned. If the second context fails to open, the first still closes.

### 5.2 Debug in the right order

1. **Can the browser start?** Record version, resolved executable or missing binary. Missing browser is setup; it isn't a Playwright selector defect.
2. **Did your locator uniquely identify the right control?** Read strictness errors and check role, accessible name and scope. Wrong frame calls for proper frame scoping; broadening the selector is not a substitute.
3. **Could it perform the action?** If the trace shows disabled state or an overlay, check whether the product should unblock. Verify its intended state transition instead of forcing an interaction or blindly increasing timeouts.
4. **Did the correct operation finish?** Compare expected marker, visible interim status, and actual marker. A completed click is only a browser action. A new marker paired with wrong text is different from a marker timeout.
5. **Did fixture state leak?** Reproduce the failing pair in both orders and compare context lifecycle and data. Different pages inside one context can see shared storage; separate contexts still need distinct server fixtures for server-side isolation.

Make a scratch copy of the second test file and change the expected decision for `ORD-102` deliberately. Use `--tracing=retain-on-failure`, then open that run's artifact with `python -m playwright show-trace path/to/trace.zip`. Review action order, locator matches, and before/after DOM states in the local viewer. A screenshot is one moment; the trace shows how the failure became visible. This local app has no service responses to inspect. Restore the intentionally wrong expected value and rerun. Outside the lab a trace can contain private input and session data; keep it restricted and sanitized.

### Guided debugging challenge

- Two matches with the same visible text → count before acting, scope to a real component, then assert one target. Do not choose whichever happens to come first.
- A fresh marker but wrong “Eligible” value → inspect the test case's exact order ID and the policy fixture; an assertion retry is not going to correct the business rule.
- A screenshot of the old result but no trace → reproduce with tracing first. You do not yet know whether the click failed, a pending result timed out, or the screenshot was taken before the operation completed.

------------------------------------------------------------------------

## 6. Practical exercise: add manual review

Copy the fixture to `practice_panel.html`; add `ORD-103` with status “Manual review.” Keep the duplicate button and preserve the completion marker contract. Use the following unsolved template.

### Starter template

```python
from pathlib import Path

import pytest
from playwright.sync_api import expect


@pytest.fixture
def panel(page):
    # TODO: load practice_panel.html; return a scoped page component.
    raise NotImplementedError


def test_manual_review(panel):
    # TODO: submit ORD-103 and assert the fresh terminal decision.
    raise NotImplementedError


def test_same_id_has_two_completed_attempts(panel):
    # TODO: verify completion marker progression when the text repeats.
    raise NotImplementedError


# TODO: prove Help did not execute; add a separate context isolation case.
```

**Expected behavior:** the manual-review result refers to `ORD-103`; repeated lookup advances the marker; Help stays unchanged; cookie isolation has both positive and negative assertions. Include a scratch trace observation distinguishing a business failure from a click or selection failure. If the environment cannot launch a browser, show the reproducible startup error, provide your offline marker tests, and label all browser outcomes **not run**.

------------------------------------------------------------------------

## 7. Interview assessment

### Multiple-choice questions

**Q1. Which object isolates cookies for two independent users?**  
A. Test name. B. Browser context. C. Locator. D. HTML paragraph.

**Q2. Two buttons share one accessible name. Which fix describes intent?**  
A. Longer timeout. B. `first`. C. Scope to the Returns region. D. Force click.

**Q3. What does a successful `click()` prove?**  
A. The selected interaction completed. B. The business response is correct. C. Session state is isolated. D. The server recorded a change.

**Q4. What proves a fresh result for the same order in this fixture?**  
A. Matching text alone. B. Two browser sessions. C. A screenshot at page startup. D. The next completed marker plus matching result.

**Q5. Which line retries an observed UI condition?**  
A. `assert "Ready" == label`. B. `expect(status).to_have_text("Ready")`. C. `assert status is not None`. D. A print statement.

**Q6. Which plugin option retains traces for failing tests?**  
A. `--tracing=retain-on-failure`. B. `--headless=false`. C. `--capture=all`. D. `--no-context`.

### Answer key

1. **B.** Tabs inside a context can share session data. Different contexts isolate their browser state.
2. **C.** Component scope preserves user intent regardless of incidental element order.
3. **A.** The application can still be processing, rejected, or rendered incorrectly.
4. **D.** The preceding terminal response can have the identical order ID and text.
5. **B.** Playwright's locator assertion keeps testing the condition within a timeout. Plain Python assertions take one value.
6. **A.** The saved artifact can establish what action ran and which state was observed.

### Conceptual interview questions

1. Explain why auto-wait is useful but cannot prove a business decision. Give one assertion proving the new repeat result.
2. Describe a test for two users’ isolation and two tabs for the same user. What is shown by a cookie check versus the server's test data?
3. From a failed trace, how do you separate strictness, actionability and wrong-policy failures? Name one observable clue for each.

------------------------------------------------------------------------

## 8. Lesson 4 pass criteria

- [ ] Explain browser, context, page and locator without relying on definitions alone.
- [ ] Make a uniquely scoped locator while keeping the Help control in the fixture.
- [ ] Prove repeated-ID completion without accepting a prior terminal result.
- [ ] Execute the practice suite, or record a launch blocker with outcomes marked not run.
- [ ] Score at least **5/6** and answer all three interview questions.

**Submit:** page fixture, tests, passing outputs or blocker evidence, your scratch trace observation if available, and the interview answers. Browser execution remains an open criterion if startup was blocked.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Context | Separates browser session state, not backend records |
| Page fixture | Test-owned tab and managed context |
| Scoped locator | Finds the relevant control and re-resolves on use |
| Auto-wait | Proves action readiness, not business outcome |
| Retrying assertion | Observes a specific condition until it passes or times out |
| Completion marker | Distinguishes equal-looking results across operations |
| Trace | Links action order and DOM evidence around failure |

**End of Lesson 4 -- Playwright UI Automation.**

References: [Playwright locators](https://playwright.dev/python/docs/locators), [browser contexts](https://playwright.dev/python/docs/browser-contexts), [pytest plugin](https://playwright.dev/python/docs/test-runners), [trace viewer](https://playwright.dev/python/docs/trace-viewer).

