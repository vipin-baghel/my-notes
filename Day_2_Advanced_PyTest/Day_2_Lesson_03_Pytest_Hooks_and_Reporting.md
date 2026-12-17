# Day 2 -- Advanced Pytest for SDET 3 / GenAI Quality Engineer

## Lesson 3: Pytest Hooks and Reporting

### Learning objectives

By the end of this lesson, you should be able to:

- Explain what a pytest hook is and how it differs from a fixture or ordinary helper.
- Predict when collection ends and when setup, call, and teardown reports appear.
- Read a failed report without changing the assertion, error, or pytest exit status.
- Observe reports with a simple hook and explain when a wrapper is appropriate.
- Enable diagnostics with a custom option and keep them scoped to a practice suite.
- Build a small phase report and explain why a list of passed test bodies is not the same as a successful run.

**Prerequisites:** Lessons 1 and 2 (fixtures and parameterized cases), plus Python functions and exceptions.  
**Setup:** Python 3.10+ with pytest. The wrapper example uses Pluggy 1.1+; if following in an older environment, check both versions first. No network service, real orders, or API keys appear in this lab.

```bash
python -m pytest --version
python -m pip show pluggy
```

Use separate practice folders for the numbered labs. A `conftest.py` pytest discovers may affect tests beneath its directory. Keeping these examples apart also keeps one intentionally red lab from breaking another.

------------------------------------------------------------------------

## 1. What problem does a hook solve?

Imagine a returns QA suite with a hundred tests. For any failed check, you want to know whether data setup failed, the test assertion failed, or cleanup failed. You could add a print statement to each test, but not all failures enter the test function. If the setup fails, the first line of the test body never runs.

A **hook** is a named extension point pytest calls when an event occurs. Instead of asking a test to remember to log itself, one implementation receives lifecycle information from pytest. Think of an event desk that stamps a record as it arrives. The desk doesn't perform the test and doesn't decide that a failed order is acceptable.

| Tool | Question it answers | Returns QA example |
|---|---|---|
| Ordinary function | What reusable logic do I call explicitly? | Decide whether day 30 is within the return window |
| Fixture | What input/resource does this test need? | Build a fresh order dictionary |
| Hook | What should happen when pytest reaches this event? | Record the phase of a failed case |

### A plain example without a hook

In `lab_01/`, save this as `test_policy.py`:

```python
def returnable(age_days):
    return 0 <= age_days <= 30


def test_last_day():
    print("TEST: check day 30")
    assert returnable(30) is True


def test_next_day():
    print("TEST: check day 31")
    assert returnable(31) is False
```

Run `python -m pytest -q -s test_policy.py` from `lab_01/`. Expected: both `TEST:` lines and `2 passed`. The `-s` option exposes prints; ignore pytest’s progress dots and timing.

Each test body made a print happen by explicitly calling `print`. That works for teaching but is the wrong abstraction for suite-wide observation. The denial on day 31 is a **passing** test when it matches the expected rule. Report semantics are about whether an expectation held, not whether the app returned an affirmative result.

------------------------------------------------------------------------

## 2. Your first hook: observe collection

In the same `lab_01/`, add this `conftest.py`:

```python
def pytest_collection_modifyitems(items):
    print(f"COLLECTION: {len(items)} item(s)")
    for item in items:
        print(f"COLLECTED: {item.nodeid}")
```

Run `python -m pytest -q -s test_policy.py` again. The key lines, ignoring progress dots and timing, are:

```text
COLLECTION: 2 item(s)
COLLECTED: test_policy.py::test_last_day
COLLECTED: test_policy.py::test_next_day
TEST: check day 30
TEST: check day 31
2 passed
```

### Understand each line

- The hook name identifies a documented extension point. `conftest.py` makes it available without importing it into `test_policy.py`.
- `items` contains collected test items available at this point in the hook chain. Other plugins or hooks may also implement selection; don't assume every hook with this name sees an identical list.
- `item.nodeid` includes the file and the test name. Parameterized cases usually add a suffix such as `[last-day]`, useful for distinguishing rows.
- This example prints information and leaves `items` alone. Returning a new list from this function is not a way to change which items pytest runs.
- Collection runs before the test assertions. A print of `COLLECTED` is not execution evidence.

### Pause and predict

What does `python -m pytest --collect-only -q test_policy.py` prove? It shows the two cases were collected, but the test bodies did not run. A run that only prints node IDs cannot be described as two passing tests.

If you eventually build your own collection filter, mutating the list without notifying pytest can hide coverage changes. Prefer native marker selections first. If your plugin does deselect items, use the documented `pytest_deselected` notification and leave an explanation for users of the suite.

------------------------------------------------------------------------

## 3. Reports: setup, call, and teardown

Pytest runs a test through phases. **Setup** acquires applicable fixtures and gets ready. **Call** executes the test function. **Teardown** releases or finalizes what was set up. When setup fails, the call phase may never happen. A failed teardown can still make the run fail even if the test assertion passed.

In a new `lab_02/`, save as `conftest.py`:

```python
def pytest_runtest_logreport(report):
    if report.failed:
        print(f"EVIDENCE: {report.nodeid} phase={report.when}")
```

Place this next to it as `test_phases.py`:

```python
import pytest


@pytest.fixture
def unavailable_order():
    raise RuntimeError("synthetic order setup error")


@pytest.fixture
def receipt():
    yield {"status": "received"}
    raise RuntimeError("synthetic receipt cleanup error")


def test_setup_never_reaches_body(unavailable_order):
    raise AssertionError("BODY SHOULD NOT RUN")


def test_wrong_return_status():
    assert "pending" == "received", "synthetic status mismatch"


def test_body_passes_but_cleanup_fails(receipt):
    assert receipt["status"] == "received"


def test_control():
    assert 30 <= 30
```

Run `python -m pytest -q -s test_phases.py`. This lesson intentionally creates a red run. Pytest returns exit code 1 for these failures; do not treat nonzero output as an installation problem. Expected key lines:

```text
EVIDENCE: test_phases.py::test_setup_never_reaches_body phase=setup
EVIDENCE: test_phases.py::test_wrong_return_status phase=call
EVIDENCE: test_phases.py::test_body_passes_but_cleanup_fails phase=teardown
1 failed, 2 passed, 2 errors
```

The test with broken cleanup is counted as a passing call **and** a teardown error in the terminal categories. That can make totals look strange. The categories describe phase reports rather than an exclusive count of unique cases. The setup case reports a real setup issue, not `BODY SHOULD NOT RUN` as an executed assertion.

### Understand the callback

- `pytest_runtest_logreport` receives a generated report. It can observe setup, call, or teardown; it is not one callback per test.
- `report.failed` tells us the report is failed. It doesn't tell us why. `report.when` gives the phase, and `report.nodeid` gives the identity.
- The hook does not set `report.outcome` and does not catch assertion errors. Pytest still displays the original exception and maintains its exit status.
- `python -m pytest -q -s test_phases.py -k control` selects only the passing control, so you should see `1 passed, 3 deselected` and no `EVIDENCE:` line.

### Pause and predict

Remove the error below `yield` from `receipt`. Which evidence line disappears? Only teardown. The receipt assertion already passed. Reintroduce the deliberate failure before continuing so you can compare the report phases in the next lab.

------------------------------------------------------------------------

## 4. When to observe and when to wrap a report

The previous hook is sufficient if you only want to read existing reports. Use a **wrapper** when your integration needs to annotate a produced report before later observers receive it. A wrapper yields to the underlying hook implementations. When it resumes, it can inspect the report and must return the intended result. It is not a place to replace bad outcomes with good ones.

Copy `test_phases.py` into a new `lab_03/`. In that folder create this `conftest.py`:

```python
import pytest


@pytest.hookimpl(wrapper=True)
def pytest_runtest_makereport(item, call):
    report = yield
    if report.failed:
        report.user_properties.append(("training_phase", report.when))
    return report


def pytest_runtest_logreport(report):
    for key, value in report.user_properties:
        if key == "training_phase":
            print(f"PROPERTY: {report.nodeid} phase={value}")
```

Run `python -m pytest -q -s test_phases.py`. You should see three `PROPERTY:` lines for `setup`, `call`, and `teardown`, the original messages, and the same failing outcome as the preceding lab.

### Understand the wrapper line by line

- `@pytest.hookimpl(wrapper=True)` tells the hook system this implementation wraps the normal processing.
- `report = yield` hands control to the rest of the hook chain and receives its result. The wrapper uses `report` for metadata; `item` and `call` are hook arguments defined by pytest, not fixtures.
- `report.user_properties` is a list of key/value entries. Appending a short synthetic property leaves the failure text and outcome intact.
- `return report` preserves the report so pytest can handle it normally. This form is distinct from older `hookwrapper=True` code, where the yielded value is a wrapper around the result. Do not mix the two idioms.
- The observer prints annotations already present. Report annotation is not a guarantee that every reporter exports every custom field, and not an agreement to record raw test data.

### Pause and predict

Should a browser screenshot hook start a browser when setup failed before the driver existed? No. Collect optional evidence only from an initialized, usable fixture or a stub trace. Failure to write a screenshot must not overwrite the original assertion or setup error. In this lesson, use only synthetic identifiers and phase names.

------------------------------------------------------------------------

## 5. Deeper case: enable optional evidence without touching tests

Copy `test_phases.py` into `lab_04/`. Add this `conftest.py`:

```python
from collections import Counter

_FAILURES = Counter()


def pytest_addoption(parser):
    parser.addoption("--phase-audit", action="store_true",
                     help="Show synthetic failure counts by phase")


def pytest_sessionstart(session):
    _FAILURES.clear()


def pytest_runtest_logreport(report):
    if report.failed:
        _FAILURES[report.when] += 1


def pytest_terminal_summary(terminalreporter, exitstatus, config):
    if config.getoption("--phase-audit"):
        counts = ", ".join(f"{phase}={_FAILURES[phase]}"
                           for phase in ("setup", "call", "teardown"))
        terminalreporter.write_line(f"PHASE AUDIT: {counts}")
```

Run `python -m pytest -q --phase-audit test_phases.py`. Expected audit line: `PHASE AUDIT: setup=1, call=1, teardown=1`. The result is still intentionally red. Without `--phase-audit` the additional line is absent, but the normal errors remain. With `--phase-audit -k control`, all these counters are zero and the run passes.

`pytest_addoption` registers a CLI option instead of making each test parse global arguments. The observer records only failed phase reports. `pytest_terminal_summary` writes a readable result after the run. This lab assumes one pytest process and one session at a time; don't treat a module-level counter as shared memory across workers. Agree on a controller or explicit aggregation before claiming complete parallel coverage.

**SDET application:** Add a report hook to classify a failed returns/API or GenAI-evaluation check as data setup, assertion, or cleanup. Keep the actual oracle in the test. A trustworthy report preserves the case identity and underlying failure while providing enough context to route it.

------------------------------------------------------------------------

## 6. Practical exercise: Build your own phase report

Create `practice/conftest.py` and `practice/test_returns.py`. Try this without copying the audit implementation line for line. Keep fixtures, actual assertions, and report code separate.

### Starter template

```python
# conftest.py
from collections import Counter

COUNTS = Counter()


def pytest_addoption(parser):
    # TODO: register --returns-audit as a boolean.
    raise NotImplementedError


def pytest_sessionstart(session):
    # TODO: reset per-run counters.
    raise NotImplementedError


def pytest_runtest_logreport(report):
    # TODO: count failed phase reports; track skipped reports separately.
    raise NotImplementedError


def pytest_terminal_summary(terminalreporter, exitstatus, config):
    # TODO: print outcome counts only when --returns-audit is on.
    # Do not change exitstatus or call this hook yourself.
    raise NotImplementedError
```

### Expected behavior

- Add one setup error, one call assertion failure, and one teardown error in local fixtures/tests.
- Add one skipped test and one passing control, with names you can select individually.
- With `--returns-audit`, show each of three failure phases once and the skip separately. Without it, preserve the exact same pytest outcome and original error messages.
- A control-only run must exit successfully with zero failed phases. An intentionally red run remains nonzero.
- Provide no output of raw order/person records, credentials, or environment variables.

------------------------------------------------------------------------

## 7. Interview assessment

Try the six questions before reading the key.

### Multiple-choice questions

**Q1. Where does pytest discover a local hook for the practice directory?**

A. An imported test fixture only  
B. A function with a documented hook name implemented in a discovered `conftest.py`  
C. A print statement inside the test  
D. A JUnit report file

**Q2. Which phase executes the ordinary test body?**

A. Collection  
B. Setup  
C. Call  
D. Teardown

**Q3. A fixture raises before the test body. What evidence is expected?**

A. A setup error; a call need not occur  
B. A passed assertion  
C. A teardown failure by definition  
D. A deselected case

**Q4. What should an annotating new-style report wrapper return?**

A. An arbitrary string  
B. A true/false value  
C. Nothing, even after receiving the report  
D. The report produced by the underlying hook, with any intended annotation

**Q5. Which hook adds a custom command-line flag?**

A. `pytest_runtest_logreport`  
B. `pytest_addoption`  
C. `pytest_collection_modifyitems`  
D. `pytest_terminal_summary`

**Q6. What does an audit line and a normal assertion failure in the same run indicate?**

A. The audit changed the failure into a pass  
B. The test was not collected  
C. Diagnostic evidence appeared and the test could still fail normally  
D. Failure evidence only exists in the audit line

### Answer key

1. **B.** Pytest discovers local hook implementations as part of its plugin configuration.
2. **C.** Call is the phase in which the test function executes.
3. **A.** A setup error can prevent the call phase entirely.
4. **D.** A wrapper preserves the processing chain; a different object can break other consumers.
5. **B.** Register through the parser before reading the option via the config.
6. **C.** Observation and execution are separate. Keep the original assertion and nonzero exit status.

### Conceptual interview questions

1. Why would you use a hook to capture reports but a fixture to construct a Selenium page or local API client?
2. A suite shows two passed calls and a teardown error. Explain how both can be true and what CI should report.
3. Two parallel workers each log failure events. Design evidence collection without assuming their process memory is shared or leaking order data.

------------------------------------------------------------------------

## 8. Lesson 3 pass criteria

- [ ] Explain collection versus execution without citing a passing count as proof of both.
- [ ] Show three deliberately failed phases with original errors and an unchanged failing exit code.
- [ ] Explain the difference between using an observer and writing a wrapper.
- [ ] Deliver a scoped optional audit, a passing control, and a clearly separate skip.
- [ ] Score **5 out of 6** or more on the MCQs and explain the three interview answers.

**Submit:** the two practice files, the command/output for the red and green runs, and a short note on any missing phases. Review before moving to Lesson 4: Markers and Selection.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Hook | Named lifecycle extension, discovered by pytest |
| Fixture | Provides a resource; it doesn't define suite-wide reporting |
| Collection | Finds test items; does not prove that assertions ran |
| Node ID | Stable current case identity including a possible parameter label |
| Setup / call / teardown | Three possible phase reports; setup failure may omit call |
| `pytest_runtest_logreport` | Observe generated reports |
| `wrapper=True` | Yield to the hook chain, then return the intended report |
| `pytest_addoption` | Register an optional project flag |
| `pytest_terminal_summary` | Print additional evidence, not a verdict override |

**End of Lesson 3 -- Pytest Hooks and Reporting.**  
References: [pytest hook API](https://docs.pytest.org/en/stable/reference/reference.html#hooks), [Pluggy wrappers](https://pluggy.readthedocs.io/en/stable/#wrappers).

