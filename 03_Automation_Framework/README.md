# Day 3 · Automation framework design

[Previous day](../02_Advanced_PyTest/README.md) · [Next day](../04_API_Automation/README.md) · [Practice workbook](Practice.md)

Follow a single returns check from the business rule to a real browser. Learn which assertions belong in Python, which belong at the interface and which require seeing what a user sees.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. Automation framework architecture](1_Automation_Framework_Architecture.md) | A day-30 order was incorrectly rejected. Which test should catch it first? | [Lesson 1](Practice.md#lesson-1) |
| [2. Page Object Model](2_Page_Object_Model.md) | The test clicked the right button yesterday. Why did a sort change break it? | [Lesson 2](Practice.md#lesson-2) |
| [3. Selenium WebDriver](3_Selenium_WebDriver.md) | Why can a Selenium test pass before the new result is ready? | [Lesson 3](Practice.md#lesson-3) |
| [4. Playwright UI automation](4_Playwright_UI_Automation.md) | Playwright waits automatically. Why do we still need assertions? | [Lesson 4](Practice.md#lesson-4) |

## Terms to know

- **Framework**  The shared organization of tests, setup, reusable interactions and reports.
- **Test double**  A controlled substitute for a dependency, such as a local fake page.
- **Locator**  A way to find the element you want to interact with.
- **Synchronization**  Waiting for evidence that the operation under test has reached the required state.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

Lessons 1 and 2 use only Python 3.10+. For the browser labs, install `selenium` and `pytest-playwright` in your practice environment. Selenium needs Chrome and a compatible driver. Playwright needs a matching Chromium installation. The lessons include setup commands. Use the local HTML fixtures in separate folders.

## Final interview drill

The same order is submitted twice. Both attempts display Eligible. Show how your test proves the second operation finished. Describe one failure a rule test can catch and one that needs a browser.

[Previous day](../02_Advanced_PyTest/README.md) · [Next day](../04_API_Automation/README.md)
