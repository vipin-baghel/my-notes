# Practice

[Day 3 · Automation framework design](README.md)

- [Lesson 1 · Automation framework architecture](#lesson-1)
- [Lesson 2 · Page Object Model](#lesson-2)
- [Lesson 3 · Selenium WebDriver](#lesson-3)
- [Lesson 4 · Playwright UI automation](#lesson-4)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review Automation framework architecture](1_Automation_Framework_Architecture.md)

### Build a mini returns framework

Use only Python and synthetic records. Create `policy.py`, `order_reader.py`, `workflow.py` and `test_returns.py`. A delivered order is eligible from day 0 through 30. Cancelled orders aren't eligible. A negative age is invalid. A reader returning a different ID must be rejected before the policy runs.

#### Starter template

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

#### Expected behavior

- Four policy cases and two workflow cases pass, including the expected negative-age and wrong-ID errors.
- A wrong record with an otherwise valid delivered status is still rejected.
- Adding another reader doesn't require changes to the pure policy.
- Draw the test-to-support dependency arrows. Add one API check you would run later and a one-scenario browser plan stating the expected visible result. Don't claim those integrations ran.
- Submit the code and output, plus one example of missing case evidence that a green test count would miss.

### Quiz

**1. Where should the synthetic day-30 versus day-31 boundary be tested first?**
- A. A pure policy test
- B. A browser screenshot comparison
- C. Test report generation
- D. A teardown fixture

**2. What is dependency injection in the order example?**
- A. Storing the expected decision inside the reader
- B. Passing a reader into the workflow rather than creating it there
- C. Running tests in random order
- D. Importing a test from the client

**3. The response has all required fields but describes ORD-999 instead of ORD-101. What catches that?**
- A. A successful HTTP status by itself
- B. A broader browser wait
- C. A comparison of requested and returned order IDs
- D. Checking that the JSON has three fields

**4. What belongs in a pytest fixture?**
- A. The expected eligibility decision of every browser test
- B. The product rule for all callers
- C. A shared mutable dictionary all tests freely change
- D. Setup and cleanup for an owned test resource

**5. A test and its attempt to save a screenshot both fail. What should be reported?**
- A. Only the screenshot error
- B. The original failure, plus the artifact error separately
- C. A pass if the screenshot wasn't available
- D. Only the test count

**6. You planned A, B and C. The report contains A, A and C. What do you know?**
- A. B is missing and A was reported twice
- B. All intended cases ran because totals match
- C. B failed its assertions
- D. A's second run proves the first never happened

<details>
<summary>Answer key and explanations</summary>

1. **A.** The rule is small and independent of rendering or transport.
2. **B.** The caller supplies the dependency and can swap it without rewriting the rule.
3. **C.** A shape check can't tell which otherwise valid object was expected.
4. **D.** Fixtures provide resources; tests retain meaningful expectations.
5. **B.** An artifact problem must not replace the evidence of the original failure.
6. **A.** The rows show a coverage accounting problem; they don't prove what B did.

</details>

### Answer aloud

1. Draw three layers for the returns feature. Which check would you add after a day-30 UI failure and what would its result tell you?
2. How would you let an offline fake replace a real order reader without changing the workflow? What must still be checked with the actual service?
3. A suite passes locally but fails after another test edits test data in CI. How would you prove that sharing caused the failure and prevent it across workers?

### Self-assessment

- [ ] Explain why a customer-facing failure does not yet identify the broken layer.
- [ ] Keep domain rules, resource setup, UI interactions, and expected outcomes separate.
- [ ] Detect a response about the wrong order before using its decision.
- [ ] Finish the six practical tests with independent data and attach a small dependency diagram.
- [ ] Demonstrate the difference between execution coverage and reported passes.
- [ ] Score at least **5 out of 6** on the MCQs and answer all three interview questions.

**Submit:** The four exercise files, the result log, the diagram, and the interview answers. Review before moving to Lesson 2: Page Object Model.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Page Object Model](2_Page_Object_Model.md)

### Model the return reason dialog

The customer selects a row, opens the return reason dialog for that order, sets “damaged,” and confirms. Use a local fake with two orders, in reverse order to the test's requested ID. The confirmation panel initially shows an earlier receipt for `ORD-101` and must not be mistaken for the new receipt. Model one outstanding action at a time.

#### Starter template

```python
class OrdersPage:
    def __init__(self, fake_screen):
        self.screen = fake_screen

    def open_reason_for(self, order_id):
        # TODO: identify one row by ID, then open its dialog.
        # Return a ReturnReasonDialog tied to that order.
        raise NotImplementedError

class ReturnReasonDialog:
    def __init__(self, screen, order_id):
        self.screen = screen
        self.order_id = order_id

    def set_reason(self, reason):
        # TODO: set the reason in the open dialog.
        raise NotImplementedError

    def confirm(self):
        # TODO: submit; return the new operation reference.
        raise NotImplementedError

def request_return(orders_page, order_id, reason):
    # TODO: compose the page and dialog actions in order.
    raise NotImplementedError

# TODO: create a fake screen with two rows and an old receipt.
# TODO: show that the new receipt isn't available immediately.
# TODO: complete the fake operation and check ID, reference, and reason.
# TODO: add a case where the requested row is missing or ambiguous.
```

#### Expected behavior

- Reordering the two rows does not change which order receives the intended action.
- The confirmed reason belongs to the requested order; the old receipt for the same order does not satisfy the new reference.
- Missing or ambiguous rows fail before submission.
- The test owns the expected reason, order ID, and reference check. The page/dialog own the control selection and actions.
- Include a browser test plan for what the fake can't prove. Name an observable wait condition and at least one failure diagnostic, without claiming you ran a browser.

### Quiz

**1. Why put locator names in a Page Object?**
- A. To make all assertions part of the page
- B. To hide test outcomes from the report
- C. To centralize screen details while tests speak in scenario actions
- D. To eliminate browser tests

**2. Twelve rows have a “Check eligibility” button. What should you do?**
- A. Click the first button every time
- B. Find the unique order row by ID, then find its button
- C. Choose the last row because it is newest
- D. Select by the order's decision text before clicking

**3. Which assertion should the test own?**
- A. “ORD-102 is Not eligible”
- B. “There is a visible widget to read” only
- C. “Click the Check button”
- D. “The page abstractly knows how to fill a field”

**4. Why isn't the matching order ID enough after a second check of the same order?**
- A. The old result may have that same ID
- B. IDs in UI tests must always be random
- C. Page Objects cannot expose IDs
- D. A real browser cannot show two orders

**5. What does the offline fake prove?**
- A. The HTML's accessible name is correct
- B. The button was clicked in Chromium
- C. The service committed a return
- D. The modeled interaction and assertions behave as designed in the simulation

**6. Which is an example of composition?**
- A. Let every page inherit every action from one base class
- B. Pass a result card component to the pages that display one
- C. Duplicate the result selector in all tests
- D. Put API parsing into the row button

<details>
<summary>Answer key and explanations</summary>

1. **C.** Centralizing selectors reduces how far markup changes spread.
2. **B.** Scoped search binds the action to the right entity.
3. **A.** This is a scenario-specific business expectation, not an interaction prerequisite.
4. **A.** A stale result could show the same order. Match the new operation.
5. **D.** Full browser or service behavior still requires its own evidence.
6. **B.** Pages can contain reusable components without inheriting unrelated behaviors.

</details>

### Answer aloud

1. Reorganize a raw browser script with repeated selectors into one page and one component. What do you keep in the test, and why?
2. A customer can check the same order twice. Design a wait that cannot accept the old result and describe any new visible signal you would ask the team to expose.
3. Your fake-based tests pass, but the real browser sometimes hits the wrong row. How would you isolate locator ambiguity, stale state, or actual application behavior?

### Self-assessment

- [ ] Separate scenario-specific assertions from locator and interaction code.
- [ ] Select one named row before finding a repeated control.
- [ ] Explain how to check the current operation when a result panel persists.
- [ ] Complete the local dialog exercise, including a missing/ambiguous row and rejected stale receipt.
- [ ] Explain what your offline fake does and does not prove.
- [ ] Score at least **5 out of 6** in the MCQs and answer all three interview prompts.

**Submit:** Your Python exercise, output for the three main behaviors, a short browser test plan, and your interview answers. Review them before Lesson 3: Selenium.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Selenium WebDriver](3_Selenium_WebDriver.md)

### Make your own returns page object

Copy the page to `returns_practice.html`. Add `ORD-103` with outcome “Manual review.” The new page should keep the operation marker and maintain safe sequential behavior. Do not use a live returns website.

#### Starter template

```python
from pathlib import Path
from selenium import webdriver
from selenium.webdriver.common.by import By

class PracticePage:
    RESULT = (By.ID, "result")

    def __init__(self, driver):
        self.driver = driver
        # TODO: define the complete locator and wait setup.

    def open(self):
        # TODO: open returns_practice.html using a resolved local URI.
        raise NotImplementedError

    def lookup(self, order_id):
        # TODO: record previous sequence; enter order; click once.
        # TODO: return this operation's terminal text, not cached text.
        raise NotImplementedError

# TODO: own browser teardown and verify manual review, unknown, and repeated ID.
# TODO: make a scratch run with one intentionally wrong expected decision.
```

**Expected behavior:** Three or more checks pass, including two lookups of the **same** ID. A previously rendered result does not pass the second lookup. In the scratch run, a wrong decision fails an assertion after the fresh result is found; it does not wait forever. Keep one sanitized failure excerpt. If no browser can launch, submit the reproducible setup error and independently tested completion rule; label the UI outcomes **not run**.

### Quiz

**1. What does `(By.ID, "result")` represent?**
- A. A permanent DOM reference.
- B. A locator recipe.
- C. A browser session.
- D. The result text.

**2. Which event can make a `WebElement` stale?**
- A. Renaming a Python variable.
- B. Printing its locator.
- C. Replacing the DOM node it refers to.
- D. Reading the title.

**3. Selenium's “clickable” condition is best described as:**
- A. A completed policy evaluation.
- B. A visibility/enabled check, not proof against every overlay.
- C. A substitute for teardown.
- D. An instruction to force a click.

**4. Two submissions use the same ID. What distinguishes the results?**
- A. Order ID alone.
- B. Longer sleep.
- C. Position of the button.
- D. A new completed operation marker tied to the ID.

**5. How do you handle a stale node during the expected asynchronous read?**
- A. Re-locate during bounded polling.
- B. Retry the entire mutation.
- C. Ignore all errors.
- D. Disable assertions.

**6. How do you reliably end the WebDriver session on assertion failure?**
- A. Print the session ID.
- B. Call `close()` on an unrelated window.
- C. Use a context manager or `quit()` in `finally`.
- D. Rely on a longer wait.

<details>
<summary>Answer key and explanations</summary>

1. **B.** The tuple describes how to locate nodes when requested.
2. **C.** Identical markup can describe a new DOM node; the earlier handle cannot follow it.
3. **B.** App state or an obstruction can still prevent a usable click or valid outcome.
4. **D.** A prior terminal result can have the same ID and text.
5. **A.** Retry the transient read only, not the action or unrelated exceptions.
6. **C.** Teardown must be guaranteed by resource ownership.

</details>

### Answer aloud

1. Walk through Python, WebDriver, browser and app evidence for a button that clicked cleanly but displayed no result. Where do you look first?
2. A CI test reports stale nodes and occasionally passes with the prior order’s result. How do you separate transient stale handles from a missing or misrouted business result?
3. Two selectors match different buttons across iframes. How would you prove what was selected without relying on sleeping or forcing the click?

### Self-assessment

- [ ] Explain locator recipe versus WebElement.
- [ ] Distinguish action readiness, fresh completion, and decision assertion.
- [ ] Test a repeated ID without accepting its old result.
- [ ] Demonstrate teardown and diagnose a failure at the right layer.
- [ ] Complete the local exercise or explicitly document an environment blocker.
- [ ] Score **5/6** in the quiz and answer all three interview questions.

**Submit:** the page and practice script, verified outputs or blocker evidence, one scratch failure excerpt, and your interview answers. For evaluation, a browser blocker means the UI checks are incomplete, not failed policy or an automatic pass.

[Back to the workbook](#practice)

---

## Lesson 4

[Review Playwright UI automation](4_Playwright_UI_Automation.md)

### Add manual review

Copy the fixture to `practice_panel.html`; add `ORD-103` with status “Manual review.” Keep the duplicate button and preserve the completion marker contract. Use the following unsolved template.

#### Starter template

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

### Quiz

**1. Which object isolates cookies for two independent users?**
- A. Test name.
- B. Browser context.
- C. Locator.
- D. HTML paragraph.

**2. Two buttons share one accessible name. Which fix describes intent?**
- A. Longer timeout.
- B. `first`.
- C. Scope to the Returns region.
- D. Force click.

**3. What does a successful `click()` prove?**
- A. The selected interaction completed.
- B. The business response is correct.
- C. Session state is isolated.
- D. The server recorded a change.

**4. What proves a fresh result for the same order in this fixture?**
- A. Matching text alone.
- B. Two browser sessions.
- C. A screenshot at page startup.
- D. The next completed marker plus matching result.

**5. Which line retries an observed UI condition?**
- A. `assert "Ready" == label`.
- B. `expect(status).to_have_text("Ready")`.
- C. `assert status is not None`.
- D. A print statement.

**6. Which plugin option retains traces for failing tests?**
- A. `--tracing=retain-on-failure`.
- B. `--headless=false`.
- C. `--capture=all`.
- D. `--no-context`.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Tabs inside a context can share session data. Different contexts isolate their browser state.
2. **C.** Component scope preserves user intent regardless of incidental element order.
3. **A.** The application can still be processing, rejected, or rendered incorrectly.
4. **D.** The preceding terminal response can have the identical order ID and text.
5. **B.** Playwright's locator assertion keeps testing the condition within a timeout. Plain Python assertions take one value.
6. **A.** The saved artifact can establish what action ran and which state was observed.

</details>

### Answer aloud

1. Explain why auto-wait is useful but cannot prove a business decision. Give one assertion proving the new repeat result.
2. Describe a test for two users’ isolation and two tabs for the same user. What is shown by a cookie check versus the server's test data?
3. From a failed trace, how do you separate strictness, actionability and wrong-policy failures? Name one observable clue for each.

### Self-assessment

- [ ] Explain browser, context, page and locator without relying on definitions alone.
- [ ] Make a uniquely scoped locator while keeping the Help control in the fixture.
- [ ] Prove repeated-ID completion without accepting a prior terminal result.
- [ ] Execute the practice suite, or record a launch blocker with outcomes marked not run.
- [ ] Score at least **5/6** and answer all three interview questions.

**Submit:** page fixture, tests, passing outputs or blocker evidence, your scratch trace observation if available, and the interview answers. Browser execution remains an open criterion if startup was blocked.

[Back to the workbook](#practice)
