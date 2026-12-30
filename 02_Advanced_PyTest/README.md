# Day 2 · Advanced pytest

[Previous day](../01_Python%20fundamentals/README.md) · [Next day](../03_Automation_Framework/README.md) · [Practice workbook](Practice.md)

Start with a single test that needs a fresh order. Build up to a suite with shared setup, clear case IDs, different policies and a report that tells you where a failure happened.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. Fixtures and cleanup](1_Pytest_Fixtures_for_SDET.md) | Why does pytest pass an order into a function nobody called directly? | [Lesson 1](Practice.md#lesson-1) |
| [2. Parametrization and test data](2_Pytest_Parametrization.md) | Why use parametrization when a Python loop can test all the same inputs? | [Lesson 2](Practice.md#lesson-2) |
| [3. Hooks and reporting](3_Pytest_Hooks_and_Reporting.md) | How can a test show a passing assertion and still produce an error? | [Lesson 3](Practice.md#lesson-3) |
| [4. Markers and test selection](4_Pytest_Markers_and_Selection.md) | How would you prove a smoke run included the required tests? | [Lesson 4](Practice.md#lesson-4) |
| [5. Writing and testing pytest plugins](5_Pytest_Plugins.md) | When would you turn a helper into a pytest plugin? | [Lesson 5](Practice.md#lesson-5) |
| [6. conftest.py and project design](6_Pytest_Conftest_and_Project_Design.md) | Why does a fixture work in the integration folder but fail in the unit folder? | [Lesson 6](Practice.md#lesson-6) |

## Terms to know

- **Fixture**  A named provider of test data, a resource or an operation.
- **Node ID**  The address pytest uses for one collected test, including the parameter ID when present.
- **Hook**  A function pytest calls at a defined point in its lifecycle.
- **Plugin**  Registered code that extends pytest with fixtures, hooks or command-line options.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

Use Python 3.10+ with pytest. Run `python -m pip install pytest` in your practice environment and check `python -m pytest --version`. Use a separate folder per lab. The hook and plugin lessons include deliberate failures to verify that errors stay visible.

## Final interview drill

A teammate says a pull request passed all checks. The summary says two passed and two deselected. Show how you would find the selected IDs, check which branch provided the policy and verify whether the other tests were required.

[Previous day](../01_Python%20fundamentals/README.md) · [Next day](../03_Automation_Framework/README.md)
