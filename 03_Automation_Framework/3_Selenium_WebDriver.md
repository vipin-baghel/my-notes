# 3. Selenium WebDriver

[Previous](2_Page_Object_Model.md) · [Day 3 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Playwright_UI_Automation.md)

## Why can a Selenium test pass before the new result is ready?

**WebDriver** lets Python control a browser. A **locator** describes how to find an element. An **explicit wait** repeats a check until the condition is met or time runs out. If the previous result stays visible, waiting for visibility can finish too early.

| What you observe | How to interpret it |
|---|---|
| Before the click, ORD-101 already shows Eligible | Capture the existing attempt number. The old result satisfies a simple text check. |
| After the click, the page says Checking | The event started. Wait for a completed result tied to the requested order. |
| A later attempt finishes for ORD-101 | Read the completed result and assert the expected decision. Save the last state if the wait expires. |

**Try it yourself**

Why submit ORD-101 twice instead of switching straight to ORD-102?

**Check your reasoning**

A changed ID would make stale text easy to detect. Repeating the same ID forces the test to prove that a new operation completed, even when the answer is identical.

### A sample interview answer

> I capture the previous attempt before clicking, then use an explicit wait for a newer completed result for the intended order. I assert the business decision separately. On timeout I record the last observed state and make sure the browser closes.

---

## Worked examples

The HTML page supplies an attempt marker for this exercise. Test the wait condition in pure Python first. In a real product, use an observable signal the application actually provides.

**Prerequisites** — Day 1 functions and exceptions, Day 2 fixture teardown, and basic HTML tags/IDs. You can work through this lesson without the earlier Page Object lesson; it introduces the relevant pattern.

**Setup** — Python 3.10+, Selenium 4, a locally installed Chrome/Chromium browser, and a compatible driver available to Selenium. Use an empty practice folder. The example uses a local HTML page and no credentials or application endpoints.

```bash
python -m pip install selenium
python -c "import selenium; print(selenium.__version__)"
```

Selenium Manager can discover or provision available dependencies in some environments. If your setup is offline, use already approved/preinstalled browser and driver binaries. Browser startup errors are setup failures, not defects in the returns page. If a browser cannot start, run the pure Python helper separately and record the browser test as unverified.

## 1. Start with what a QA engineer actually needs to prove

A customer types a mock order ID and presses **Check eligibility**. The page briefly shows “Checking,” then displays a decision. Our fixture says `ORD-101` is eligible and `ORD-102` is not. It also returns “Unknown” for other IDs. There is no service call and no return is created.

A tempting test waits for any result containing the word “Eligible.” Two mistakes can hide here. First, substring matching sees `Eligible` inside some larger labels (and case-insensitive variants of `Not eligible`). Second, the response for a newly submitted lookup may not have arrived; the page can show an earlier result. QA should prove **which attempt** completed and compare its exact decision.

| What you observe | What it actually proves |
|---|---|
| Input element exists | The DOM has a matching node, not necessarily visible or usable |
| Button is visible and enabled | It is a candidate to click; an overlay could still cover it |
| Selenium's click command returns | The browser processed the interaction, not that the app finished |
| Result reflects a **new** operation and the specified order | The condition belongs to this lookup; now assert the expected decision |

Think of reading a receipt at a checkout counter: the printout being present does not prove it came from the transaction you just ran.

## 2. Build the synthetic page

Save as `returns_selenium.html`. Keep it in the same folder as your scripts. You can open it directly in a working browser to try the flow manually.

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Selenium Returns Lab</title>
<main>
  <h1>Returns Desk</h1>
  <label for="order">Order ID</label>
  <input id="order">
  <button id="check" type="button">Check eligibility</button>
  <p id="result" role="status" data-attempt="0"
     data-order="" data-phase="ready">Ready</p>
</main>
<script>
const lookup = {
  "ORD-101": "Eligible",
  "ORD-102": "Not eligible",
};
let latestAttempt = 0;
const byId = id => document.getElementById(id);

byId("check").addEventListener("click", () => {
  const order = byId("order").value.trim();
  const attempt = ++latestAttempt;
  const old = byId("result");
  old.dataset.phase = "checking";
  old.textContent = "Checking " + order;

  setTimeout(() => {
    if (attempt !== latestAttempt) return;
    const done = document.createElement("p");
    done.id = "result";
    done.setAttribute("role", "status");
    done.dataset.attempt = String(attempt);
    done.dataset.order = order;
    done.dataset.phase = "complete";
    done.textContent = order + ": " + (lookup[order] ?? "Unknown");
    byId("result").replaceWith(done);
  }, 200);
});
</script>
</html>
```

Notice what changes: after each click, the page assigns a new attempt number and marks its result as checking. On completion it **replaces** the result node. That deliberate replacement makes stale-element behavior teachable. The sequence guard prevents an obsolete callback from overwriting a newer operation. `200` milliseconds represents application delay; it is **not** a recommended test sleep. An actual app may give you a request identifier, a reliable state transition, or a dedicated test marker. Pick the signal that uniquely identifies completion, not some random timing hint.

## 3. Your first WebDriver session

Save as `selenium_01_smoke.py`.

```python
from pathlib import Path
from selenium import webdriver
from selenium.webdriver.common.by import By

options = webdriver.ChromeOptions()
options.add_argument("--headless")
page_url = Path(__file__).with_name("returns_selenium.html").resolve().as_uri()

with webdriver.Chrome(options=options) as driver:
    driver.get(page_url)
    heading = driver.find_element(By.TAG_NAME, "h1")
    result = driver.find_element(By.ID, "result")
    print(f"TITLE: {driver.title}")
    print(f"HEADING: {heading.text}")
    print(f"STATUS: {result.text}")
```

Run `python selenium_01_smoke.py`. On a working browser, the stable output is:

```text
TITLE: Selenium Returns Lab
HEADING: Returns Desk
STATUS: Ready
```

### Understand each line

- `webdriver.Chrome(...)` starts a browser session. Selenium's Python client sends commands to a WebDriver endpoint, which coordinates with the browser. It is not just a Python HTML parser.
- `driver.get(...)` navigates that session to your local file. A normal completed navigation **does not** promise that later JavaScript actions or asynchronous business operations are done.
- `(By.ID, "result")` is a **locator recipe**. The `result` variable in Python is a **WebElement** handle to a specific DOM node. After the app replaces that node, the old handle can become stale even though the same locator now finds a new node.
- `with` owns teardown: leaving the block quits the session even when an assertion inside raises. In a pytest project, the same lifecycle can live in a yield fixture with `quit()` in `finally`. A thread or worker needs a separately owned session if it runs concurrently; do not share one mutable window between unrelated tests.

### Locator choice and context

Choose a stable ID, scoped CSS selector, or documented test attribute. A CSS selector like `main [data-testid="decision"]` can express a known component boundary. XPath is useful for real relationships when a simpler locator cannot express them, not for copying a long absolute browser path. Selenium's `find_element` returns the first match, so ambiguous locators can silently select the wrong control. Use `find_elements` when diagnosing a count and scope the query to the intended region.

**Pause and predict:** If the result moves into an iframe, will the original locator find it from the top-level document? No. Switch to the correct iframe first and reset with `driver.switch_to.default_content()` afterward. For multiple windows, identify the new handle or match the intended window, rather than assuming that the last handle is the right one.

## 4. Work up to an operation-specific explicit wait

### 4.1 First make the completion rule testable without Selenium

Save as `completion_rule.py`.

```python
def finished_for(snapshot, previous_attempt, order_id):
    """Return decision text for a new completed attempt, or False."""
    if snapshot["attempt"] <= previous_attempt:
        return False
    if snapshot["phase"] != "complete" or snapshot["order"] != order_id:
        return False
    return snapshot["text"] or False

if __name__ == "__main__":
    old = {"attempt": 5, "phase": "complete",
           "order": "ORD-101", "text": "ORD-101: Eligible"}
    pending = {**old, "attempt": 6, "phase": "checking"}
    done = {**old, "attempt": 6}
    for label, row in [("old", old), ("pending", pending), ("done", done)]:
        print(f"{label}: {finished_for(row, 5, 'ORD-101')}")
```

Run `python completion_rule.py`.

```text
old: False
pending: False
done: ORD-101: Eligible
```

This is the repeat-order trap. The old result has the right ID **and** the right visible text, but its attempt did not advance. The pending one advances under this simplified snapshot but isn't complete. The final one passes. The reusable helper never verifies policy; the business expectation belongs to the test. This separation matters: waiting only for the expected business string makes a bad policy result look like a generic timeout.

### 4.2 Connect that rule to live DOM reads

Save as `selenium_02_returns.py` beside the previous two files.

```python
from pathlib import Path

from selenium import webdriver
from selenium.common.exceptions import StaleElementReferenceException
from selenium.webdriver.common.by import By
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import WebDriverWait

from completion_rule import finished_for

class ReturnsPage:
    ORDER = (By.ID, "order")
    CHECK = (By.ID, "check")
    RESULT = (By.ID, "result")

    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, 5, poll_frequency=0.1)

    def open(self):
        url = Path(__file__).with_name("returns_selenium.html")
        self.driver.get(url.resolve().as_uri())

    def check_order(self, order_id):
        prior = self.wait.until(EC.presence_of_element_located(self.RESULT))
        previous_attempt = int(prior.get_dom_attribute("data-attempt"))
        box = self.wait.until(EC.visibility_of_element_located(self.ORDER))
        box.clear()
        box.send_keys(order_id)
        self.wait.until(EC.element_to_be_clickable(self.CHECK)).click()

        def read_new_result(driver):
            node = driver.find_element(*self.RESULT)
            try:
                snapshot = {
                    "attempt": int(node.get_dom_attribute("data-attempt")),
                    "phase": node.get_dom_attribute("data-phase"),
                    "order": node.get_dom_attribute("data-order"),
                    "text": node.text,
                }
            except StaleElementReferenceException:
                return False
            return finished_for(snapshot, previous_attempt, order_id)

        return self.wait.until(read_new_result, f"No fresh result for {order_id}")

options = webdriver.ChromeOptions()
options.add_argument("--headless")
with webdriver.Chrome(options=options) as driver:
    returns = ReturnsPage(driver)
    returns.open()
    for order, expected in [
        ("ORD-101", "Eligible"),
        ("ORD-101", "Eligible"),
        ("ORD-102", "Not eligible"),
        ("ORD-404", "Unknown"),
    ]:
        actual = returns.check_order(order)
        assert actual == f"{order}: {expected}", actual
        print(f"PASS: {actual}")
```

Run `python selenium_02_returns.py`. Expected:

```text
PASS: ORD-101: Eligible
PASS: ORD-101: Eligible
PASS: ORD-102: Not eligible
PASS: ORD-404: Unknown
```

### Why it is reliable under this contract

Follow the wait step by step.

1. Find the element again using its locator. The page can replace the old element while you are reading it.
2. Return `False` to keep waiting, or return the completed result text. Retry only a stale read. Clicking again would start another operation.
3. Assert the decision after the wait. A timeout means a fresh result never appeared. A wrong decision is a separate failure.

The lab submits one operation at a time, so an increased attempt number and matching order are enough here. With concurrent requests, match the exact operation ID.

### Debug by layer

1.

**Setup** — Record the Selenium/browser/driver versions and launch exception. “Cannot find browser binary” does not say anything about eligibility.
2. **Selection:** Check URL, frame/window, locator and match count. Missing selector and wrong browsing context look similar until you inspect where you are.
3. **Action:** `element_to_be_clickable` checks visibility and enabled state. Overlays may still intercept. Inspect the DOM/screenshot for the obstruction and wait for its intended dismissal; don't force a JavaScript click to hide a real UX issue.
4. **Outcome:** On `TimeoutException` report the order, prior sequence, latest sequence/phase and observed text if available. A fresh wrong decision is a business assertion failure, not a reason to increase the wait.
5. **Isolation:** Rerun the pair in both orders and examine fixtures. Avoid arbitrary `sleep`, mixing nonzero implicit waits with explicit polling, or broadly retrying a click.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Driver session | Owns the browser interaction and needs teardown |
| Locator | How to find a node later |
| WebElement | Handle to a node that can go stale |
| Frame/window | Correct context comes before selection |
| Explicit wait | Observe a stated condition under a deadline |
| Attempt correlation | Prevents accepting old same-ID output |
| Page object | Keeps selectors and interactions together; test owns policy assertions |
| Teardown | `with` or fixture `finally`, even after an assertion |

References: [Selenium waiting strategies](https://www.selenium.dev/documentation/webdriver/waits/), [element interactions](https://www.selenium.dev/documentation/webdriver/elements/interactions/), [Selenium Manager](https://www.selenium.dev/documentation/selenium_manager/).

[Open the assignment and quiz](Practice.md#lesson-3)

[Previous](2_Page_Object_Model.md) · [Day 3 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Playwright_UI_Automation.md)

