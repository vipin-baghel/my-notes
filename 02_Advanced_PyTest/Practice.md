# Practice

[Day 2 · Advanced pytest](README.md)

- [Lesson 1 · Fixtures and cleanup](#lesson-1)
- [Lesson 2 · Parametrization and test data](#lesson-2)
- [Lesson 3 · Hooks and reporting](#lesson-3)
- [Lesson 4 · Markers and test selection](#lesson-4)
- [Lesson 5 · Writing and testing pytest plugins](#lesson-5)
- [Lesson 6 · conftest.py and project design](#lesson-6)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review Fixtures and cleanup](1_Pytest_Fixtures_for_SDET.md)

### Build a mini returns-test project

Write your own implementation in `test_returns_practice.py`. Use no live services. The policy includes day 30, excludes day 31, and rejects cancelled orders even at day 12. You're testing the fixtures as well as the business rule.

#### Starter template

```python
import pytest

def is_returnable(order, window):
    # TODO: implement the synthetic returns rule
    raise NotImplementedError

@pytest.fixture(scope="session")
def return_window():
    # TODO: provide an integer so the shared policy value is immutable
    raise NotImplementedError

@pytest.fixture
def make_order():
    # TODO: return a factory creating a new dict on every call
    raise NotImplementedError

@pytest.fixture
def receipt_writer(tmp_path):
    # TODO: open a receipt file inside tmp_path, yield the handle,
    # and guarantee that the handle is closed.
    raise NotImplementedError

def test_last_allowed_day(make_order, return_window):
    # TODO: confirm that a delivered order at day 30 is returnable
    raise NotImplementedError

# TODO: add tests for day 31 and a cancelled order on day 12.
# TODO: add a test that mutates one record without changing another.
# TODO: add a receipt test that writes a line using receipt_writer.
```

#### Expected behavior

- The five completed tests pass when run together.
- The 30/31 boundary cases differ for the stated reason, not due to unrelated fields.
- Two objects created by the factory are independent, even within one test.
- The receipt file is created only in that test's temporary directory and its handle is closed after use.
- Make a **scratch copy** of the receipt test with a deliberately failing assertion. Show teardown evidence (for example, a synthetic print of `handle.closed` after closing it), then remove the deliberate failure from your submission.

Try it yourself before checking the earlier worked labs for hints.

Try the quiz and explain your answers before checking the key.

### Quiz

**1. What does `def test_example(order):` mean when `order` is a fixture?**
- A. The test must call `order()` itself.
- B. Pytest provides the value from the fixture named `order`.
- C. Python creates an empty dictionary named `order`.
- D. `order` is only a type annotation.

**2. What is the default scope of a pytest fixture?**
- A. Function
- B. Class
- C. Module
- D. Session

**3. One test and one dependency both request the same default fixture. How many times does pytest run that fixture for this test?**
- A. Zero
- B. Once
- C. Twice
- D. Once per assertion

**4. A test fails an assertion after a yield fixture successfully provided its client. What normally happens?**
- A. The fixture's teardown is skipped.
- B. The test automatically retries.
- C. Pytest resumes the fixture's teardown.
- D. The test is counted as skipped.

**5. What is wrong with a session-scoped dictionary that tests freely mutate?**
- A. Dictionaries cannot be used as fixture values.
- B. It always creates a new dictionary.
- C. Changes may leak between tests that share that fixture instance.
- D. Session scope automatically freezes the dictionary.

**6. Which built-in fixture provides a test-specific temporary directory?**
- A. `self`
- B. `tmp_path`
- C. `order_factory`
- D. `yield`

<details>
<summary>Answer key and explanations</summary>

1. **B.** Pytest resolves fixture arguments by name and supplies their values.
2. **A.** The default is function scope.
3. **B.** The fixture value is cached for the current applicable test invocation.
4. **C.** A failed assertion does not prevent teardown of a fixture that already yielded.
5. **C.** Scope controls reuse, not mutability or isolation.
6. **B.** `tmp_path` provides a test-specific `Path` object.

</details>

### Answer aloud

Answer in your own words:

1. Walk through how pytest runs a test that requests a fixture which itself requests another fixture. Where does the setup happen, and what do the functions receive?
2. In a Selenium suite, why might you share read-only configuration across a session but create a fresh page per test? What evidence would reveal leaking state?
3. Your API client is opened, but additional setup fails before `yield`. How do you keep the original setup error and still close the client?

### Self-assessment

- [ ] Explain the difference between a fixture definition and a fixture request.
- [ ] Predict setup order and explain caching within one test.
- [ ] Choose a scope for a mutable order, immutable configuration, and a page object.
- [ ] Explain teardown after a failed assertion versus after setup fails before yield.
- [ ] Complete the practical exercise with five passing tests and visible cleanup evidence.
- [ ] Score at least **5 out of 6** in the MCQ assessment.
- [ ] Answer the three conceptual interview questions clearly.

**Submit:** the completed Python file, the successful pytest output, one short excerpt from the intentional cleanup failure, and your three interview answers. Review those before moving to Lesson 2: Parametrization.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Parametrization and test data](2_Pytest_Parametrization.md)

### Build a returns-policy test matrix

Create `test_returns_practice.py`. This is an independent exercise, not a supplied solution.

### Contract

- Standard regions: maximum age 30 days.
- Short-window regions: maximum age 14 days.
- Only delivered orders are eligible; cancelled orders are ineligible.
- Unknown regions, negative ages, strings, and Boolean ages raise `ValueError`.
- Test rows must have stable, descriptive IDs.
- Order data must be freshly constructed per indirect case.

#### Starter template

```python
import pytest

def can_return(order, region):
    # TODO: validate known region and age before checking eligibility.
    raise NotImplementedError

@pytest.fixture
def order(request):
    # TODO: convert request.param into a fresh dictionary.
    raise NotImplementedError

# TODO: build a valid-input matrix with indirect=["order"].
# Use explicit expected booleans; include both region boundaries.
def test_valid_policy_cases():
    raise NotImplementedError

# TODO: add a separate matrix for malformed ages and unknown regions.
def test_invalid_policy_cases():
    raise NotImplementedError
```

#### Expected behavior

- Include day 30/31 for standard and day 14/15 for short, one valid cancellation, a day-zero case, and at least four malformed inputs.
- Capture `--collect-only -q` and explain how its number relates to your rows.
- Run exactly one named boundary via its quoted node ID.
- Temporarily invert one expected decision and show which case fails. Restore it before submitting.
- Explain two potential cross-product combinations you chose not to include, and why.

### Quiz

**1. What does parametrizing four independent rows normally create?**
- A. One test item with four assertions
- B. Four separately collected items
- C. Four fixtures
- D. A hook

**2. Which is the best exact pair to check an inclusive 30-day upper boundary?**
- A. 12 and 15
- B. 29 and 30
- C. 30 and 31
- D. 60 and 90

**3. What receives a value passed indirectly to a fixture?**
- A. `request.param`
- B. `request.args`
- C. `config.param`
- D. The terminal log

**4. Do pytest's direct parameters automatically deep-copy dictionaries?**
- A. Always
- B. Only using the default scope
- C. Only on retries
- D. No

**5. Two independent stacked dimensions of size 3 and 4 create how many combinations?**
- A. 3
- B. 4
- C. 7
- D. 12

**6. A documented input rejection occurs as expected. What should the test report?**
- A. A pass
- B. An xfail every time
- C. A skip
- D. Deselected

<details>
<summary>Answer key and explanations</summary>

1. **B.** Each row becomes a separate test item with its own result.
2. **C.** Test the last allowed day and the first disallowed day.
3. **A.** The named indirect fixture gets its raw value through `request.param`.
4. **D.** Parameter objects are passed without automatic copying; don't mutate shared objects.
5. **D.** Independent stacked dimensions form a Cartesian product.
6. **A.** The tested behavior met the contract. Negative testing does not mean the test itself should fail.

</details>

### Answer aloud

1. A test suite runs one loop over 100 API cases. How would you refactor it to show exactly which independent cases ran without destroying a true multi-step scenario?
2. When would you give each test different fixture parameters versus giving all consumers of one fixture the same set of variants?
3. Today the CI console says “green” but the generated dataset has zero cases. What would you check, and how would you stop the report from implying coverage?

### Self-assessment

- [ ] Explain the difference between collection and execution of a parameterized case.
- [ ] Produce stable IDs and select one case by its node ID.
- [ ] Demonstrate independent 30/31 and 14/15 boundary evidence.
- [ ] Explain direct vs indirect vs fixture parametrization and the no-copy behavior.
- [ ] Complete the practical exercise with a valid matrix and a separate malformed matrix.
- [ ] Score at least **5/6** on the MCQs and answer the open questions clearly.

**Submit:** the completed practice file, collection listing, full test output, and the three open answers. Review the assessment before moving to Lesson 3: Hooks and reporting.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Hooks and reporting](3_Pytest_Hooks_and_Reporting.md)

### Build your own phase report

Create `practice/conftest.py` and `practice/test_returns.py`. Try this without copying the audit implementation line for line. Keep fixtures, actual assertions, and report code separate.

#### Starter template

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

#### Expected behavior

- Add one setup error, one call assertion failure, and one teardown error in local fixtures/tests.
- Add one skipped test and one passing control, with names you can select individually.
- With `--returns-audit`, show each of three failure phases once and the skip separately. Without it, preserve the exact same pytest outcome and original error messages.
- A control-only run must exit successfully with zero failed phases. An intentionally red run remains nonzero.
- Provide no output of raw order/person records, credentials, or environment variables.

Try the six questions before reading the key.

### Quiz

**1. Where does pytest discover a local hook for the practice directory?**
- A. An imported test fixture only
- B. A function with a documented hook name implemented in a discovered `conftest.py`
- C. A print statement inside the test
- D. A JUnit report file

**2. Which phase executes the ordinary test body?**
- A. Collection
- B. Setup
- C. Call
- D. Teardown

**3. A fixture raises before the test body. What evidence is expected?**
- A. A setup error; a call need not occur
- B. A passed assertion
- C. A teardown failure by definition
- D. A deselected case

**4. What should an annotating new-style report wrapper return?**
- A. An arbitrary string
- B. A true/false value
- C. Nothing, even after receiving the report
- D. The report produced by the underlying hook, with any intended annotation

**5. Which hook adds a custom command-line flag?**
- A. `pytest_runtest_logreport`
- B. `pytest_addoption`
- C. `pytest_collection_modifyitems`
- D. `pytest_terminal_summary`

**6. What does an audit line and a normal assertion failure in the same run indicate?**
- A. The audit changed the failure into a pass
- B. The test was not collected
- C. Diagnostic evidence appeared and the test could still fail normally
- D. Failure evidence only exists in the audit line

<details>
<summary>Answer key and explanations</summary>

1. **B.** Pytest discovers local hook implementations as part of its plugin configuration.
2. **C.** Call is the phase in which the test function executes.
3. **A.** A setup error can prevent the call phase entirely.
4. **D.** A wrapper preserves the processing chain; a different object can break other consumers.
5. **B.** Register through the parser before reading the option via the config.
6. **C.** Observation and execution are separate. Keep the original assertion and nonzero exit status.

</details>

### Answer aloud

1. Why would you use a hook to capture reports but a fixture to construct a Selenium page or local API client?
2. A suite shows two passed calls and a teardown error. Explain how both can be true and what CI should report.
3. Two parallel workers each log failure events. Design evidence collection without assuming their process memory is shared or leaking order data.

### Self-assessment

- [ ] Explain collection versus execution without citing a passing count as proof of both.
- [ ] Show three deliberately failed phases with original errors and an unchanged failing exit code.
- [ ] Explain the difference between using an observer and writing a wrapper.
- [ ] Deliver a scoped optional audit, a passing control, and a clearly separate skip.
- [ ] Score **5 out of 6** or more on the MCQs and explain the three interview answers.

**Submit:** the two practice files, the command/output for the red and green runs, and a short note on any missing phases. Review before moving to Lesson 4: Markers and Selection.

[Back to the workbook](#practice)

---

## Lesson 4

[Review Markers and test selection](4_Pytest_Markers_and_Selection.md)

### Design three lanes

Build `returns_lanes/pytest.ini`, `returns_lanes/test_routes.py` and `returns_lanes/audit.py`. Start from the prompts below; this is intentionally incomplete.

#### Starter template

```python
# test_routes.py
import pytest

def return_status(order_id, snapshot):
    # TODO: return the verified status or "UNAVAILABLE" for an unknown ID.
    raise NotImplementedError

@pytest.mark.contract
@pytest.mark.parametrize("order_id,expected", [
    # TODO: add readable row IDs.
    # TODO: one smoke row should exercise a missing order honestly.
    ("R-421", "RECEIVED"),
    ("R-999", "UNAVAILABLE"),
])
def test_lookup_contract(order_id, expected):
    # TODO: assert against a synthetic snapshot; no network calls.
    raise NotImplementedError

# TODO: add a fast correction case, another contract case,
# an integration-shaped tmp_path case, and one conditional optional skip.
```

#### Expected behavior

- At least six collected examples, useful overlap, and two different parameter-row marks.
- Three documented lane selectors: fast smoke, policy contract, and wider local integration. Register names and enable strict markers.
- Show a collection listing for each selector and a run distinguishing passed, skipped, and deselected. Explain why a correct denied/unknown order case is not xfail.
- Declare exact required smoke IDs. Remove one required mark in a scratch copy and show why the audit blocks even if remaining tests pass.
- Submit the expected manifest and commands; don't depend on a live provider or a real account.

Answer first; check your working against the key.

### Quiz

**1. Does adding `@pytest.mark.smoke` make a default run select only smoke tests?**
- A. Yes, in every suite
- B. Yes, unless there are fixtures
- C. No, a selector or plugin policy must use that marker
- D. No, because markers are always removed before collection

**2. Which tool explicitly selects marker expressions?**
- A. `-m`
- B. `-k`
- C. `-s`
- D. `--collect-only`

**3. What should catch `@pytest.mark.somke` when only `smoke` is registered?**
- A. A fixture factory
- B. `--strict-markers`
- C. `tmp_path`
- D. A terminal print statement

**4. How do you make only the day-30 parameter row smoke?**
- A. Put `smoke` on the function
- B. Rename that row to `smoke` only
- C. Select it using a new fixture name
- D. Add `marks=pytest.mark.smoke` to its `pytest.param`

**5. A strict xfail case unexpectedly passes. What does pytest do?**
- A. Reports a failing result for the unexpected pass
- B. Counts it as a deselected case
- C. Deletes the marker
- D. Decides the defect is fixed and closes its issue

**6. One required case is missing, but the selected cases all pass. Is the smoke lane verified?**
- A. Yes, any pass is enough
- B. Yes, if there is a JUnit file
- C. No, required execution evidence is incomplete
- D. No, because a smoke lane must always run the full regression suite

<details>
<summary>Answer key and explanations</summary>

1. **C.** Metadata does not impose selection by itself.
2. **A.** `-m` evaluates requested marker labels and their Boolean relationships.
3. **B.** Strict marker registration catches unknown labels during collection.
4. **D.** Put the mark on the specific row, independent of function labels.
5. **A.** Strict xpass demands review; it doesn't automatically explain why the expectation changed.
6. **C.** A green subset does not prove each required case ran and passed.

</details>

### Answer aloud

1. Design a quick smoke lane and wider regression for returns across UI and API. Which business risks earn a smoke slot and why?
2. Explain how a skipped conditional case is different from a deselected test and how you would report both in CI.
3. A policy test disappeared from smoke after a refactor. Walk through how you'd prove the omission and repair both selection and evidence.

### Self-assessment

- [ ] Register three useful marks and demonstrate strict typo detection in a scratch copy.
- [ ] Correctly predict three Boolean selections and one row-specific mark.
- [ ] Distinguish skip, deselection, xfail, strict xpass, and a plain expected rejection.
- [ ] Show a passing selection that is nevertheless rejected by your required-case audit.
- [ ] Score at least **5 out of 6** and explain the three interview answers.

**Submit:** your configuration, tests, audit, lane commands with expected outputs, and the three interview responses. Review before continuing to Lesson 5.

[Back to the workbook](#practice)

---

## Lesson 5

[Review Writing and testing pytest plugins](5_Pytest_Plugins.md)

### Build a return-channel plugin

Implement a new local `returns_channel_plugin.py` for a fictional fast lane: `portal` gets a 20-day window, `store` gets a 10-day window. Do not import the lab plugin or copy the solved policy test.

```python
# starter: returns_channel_plugin.py
import pytest

def pytest_addoption(parser):
    # TODO: add prefixed --returns-lab-channel with two valid values.
    pass

def pytest_configure(config):
    # TODO: register returns_channel_contract.
    pass

@pytest.fixture(scope="session")
def returns_channel_policy(pytestconfig):
    # TODO: read the channel and return immutable settings.
    raise NotImplementedError
```

Write a separate consumer test module and a short README with the run commands. Submit evidence that:

- Default and explicit `portal` sessions enforce the specified inclusive boundary.
- `store` rejects day 11 and accepts day 10.
- Invalid `kiosk` causes a usage error before a test executes.
- A strict-marker run with the plugin recognizes `returns_channel_contract`.
- An intentionally false assertion still fails in an isolated red-control file. Show exit statuses for valid, invalid, and deliberately failing runs.

### Quiz

**1. A file called `returns_plugin.py` sits next to a test. Will pytest register it automatically?**
- A. Yes, every Python file is a plugin.
- B. Not without a discovery or registration mechanism.
- C. Only if `-s` is used.

**2. What registers a CLI option?**
- A. `pytest_addoption`.
- B. `pytest_runtest_call`.
- C. `@pytest.mark.`

**3. What happens when `--returns-lab-region=typo` is supplied to the lab?**
- A. The test silently uses default.
- B. Test assertion fails.
- C. CLI parsing rejects it before execution.

**4. Which command shows which plugins registered?**
- A. `--trace-config`.
- B. `--maxfail=1`.
- C. `--lf`.

**5. Why prefix a plugin's CLI options and fixture names?**
- A. To run tests alphabetically.
- B. To reduce collisions and communicate ownership.
- C. To avoid registering them.

**6. Does disabling installed-plugin auto-discovery disable explicitly loaded modules?**
- A. Yes.
- B. Only on Windows.
- C. No.

<details>
<summary>Answer key and explanations</summary>

1. **B.** A module must be registered before pytest uses its hooks and fixtures.
2. **A.** This hook registers command-line options.
3. **C.** The allowed choices are checked during argument parsing.
4. **A.** The trace lists registered plugins.
5. **B.** A prefix reduces clashes with other plugins.
6. **C.** Explicit registration still works when automatic loading is disabled.

</details>

### Answer aloud

How did you decide this belonged in a plugin? How would you prove your previously missing flag is registered early enough? Which parts of your shared fixture are safe to reuse between tests and which data do you recreate?

### Self-assessment

 Get 5/6 MCQs correct. Score at least 80/100: explicit interface and loading 25; option validation and immutable fixture 25; boundary, marker, and failure evidence 35; concise diagnostics and interview reasoning 15. Do not pass if malformed values slip through or a genuine assertion failure is hidden.

[Back to the workbook](#practice)

---

## Lesson 6

[Review conftest.py and project design](6_Pytest_Conftest_and_Project_Design.md)

### Day 2 capstone

Build a new local suite for two fictional policies: ordinary accepts through day 21, partner through day 7. Put general and partner tests in separate branches. Use project config, appropriate fixture scopes, a five-row parameterized matrix in the general lane, and a small clearly scoped diagnostic hook or explicit plugin. Do not copy the previous complete test functions unchanged.

```python
# starter: tests/conftest.py
import pytest

@pytest.fixture(scope="session")
def returns_config():
    # TODO: create and return immutable ordinary policy.
    raise NotImplementedError

@pytest.fixture
def order_factory():
    # TODO: return a callable that creates a fresh order on every call.
    raise NotImplementedError
```

Provide a short README and evidence that:

- Both lanes see ordinary order fixtures. A partner-only fake is invisible to general tests.
- Partner days 7 and 8 produce different verdicts. Ordinary days 21 and 22 produce different verdicts.
- Full suite and smoke subset report different exact node counts. Both `smoke` and `contract` are registered under strict markers.
- An intentional bad assertion exits nonzero, and a missing-fixture negative control reports setup error. Keep both out of the passing default run.
- An opt-in diagnostic neither alters outcomes nor prints raw customer inputs.

### Quiz

**1. Can sibling A automatically use a fixture defined only in sibling B’s conftest?**
- A. Always.
- B. No.
- C. Only with `-q`.

**2. Where should a return calculation that is used by ordinary Python live?**
- A. A regular module.
- B. Only in conftest.
- C. In a hook.

**3. What does the regional definition `policy(policy)` request?**
- A. A fixture from a sibling.
- B. An infinite direct call.
- C. The next visible parent fixture.

**4. Does `rootdir` guarantee application importability?**
- A. Yes.
- B. No.
- C. Only on Linux.

**5. What does `2 passed, 2 deselected` claim?**
- A. Four passed.
- B. Two selected cases passed; two did not run.
- C. Two failed.

**6. Why create a fresh config instead of mutating the parent?**
- A. To isolate standard and regional behavior.
- B. To unregister markers.
- C. To change the command syntax.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Sibling directories do not inherit each other’s fixtures.
2. **A.** Shared logic belongs in an importable module.
3. **C.** The local override requests the nearest parent definition.
4. **B.** Root discovery and the Python import path have different jobs.
5. **B.** Deselected cases did not execute.
6. **A.** Separate objects prevent one branch from changing another.

</details>

### Answer aloud

How would you investigate a fixture missing in just one branch? When does deliberately naming a different fixture beat an override? How would you prove release CI ran the full intended regression set?

### Self-assessment

 Answer at least 5/6 MCQs correctly and reach 80/100: tree, visibility and isolation 30; boundary and parametrization 25; strict markers and run evidence 20; useful, noninterfering diagnostic 15; documentation and reasoning 10. No pass if a supposed general test silently uses partner settings or a diagnostic hides failure.

[Back to the workbook](#practice)
