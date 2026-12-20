# Day 2 -- Advanced Pytest for SDET 3 / GenAI Quality Engineer

## Lesson 2: Pytest Parametrization and Test Data

### Learning objectives

By the end of this lesson, you should be able to:

- Explain why a loop of assertions is not the same as individually collected cases.
- Write a parameterized test with meaningful, stable case names.
- Build a small test matrix from business rules, boundaries, and invalid inputs.
- Predict when pytest builds cases and when it runs their fixture setup.
- Choose direct, indirect, or fixture parametrization without leaking mutable state.
- Use collection output to detect missing coverage in a CI run.

**Prerequisite:** Day 2 Lesson 1, including the difference between requesting a fixture and calling the value it returns. **Setup:** Python 3.10+ and pytest. Use a new local directory for these files. All order data is made up.

------------------------------------------------------------------------

## 1. Start with a repeated QA check

A fictional store lets customers return delivered standard orders on day 0 through day 30, inclusive. A cancelled order cannot be returned. A negative day count is invalid input, which is different from a valid order that is not eligible.

Without parametrization, we might write:

```python
# test_01_explicit.py
def eligible(status, age_days):
    return status == "delivered" and 0 <= age_days <= 30


def test_on_last_day():
    assert eligible("delivered", 30) is True


def test_after_last_day():
    assert eligible("delivered", 31) is False


def test_cancelled():
    assert eligible("cancelled", 12) is False
```

Run `python -m pytest -q test_01_explicit.py`. Expected: **3 passed**.

These are clear, independent tests. Notice that they use the same function, the same input types, and the same assertion pattern. If you add the same boundary rules for several regions, much of the code becomes repetition. The issue is not that these tests are wrong. It is that a reader must scan several test bodies to see the matrix as a whole.

### Why not use a loop inside one test?

A loop reduces duplication, but if the first assertion fails, the rest of the loop does not run. Pytest reports one test item, making it harder to know which rows were exercised or to rerun exactly one. A loop is fine when a series of operations forms **one scenario**, such as creating an order, submitting a return, and checking its final status. For independent cases, separate pytest items give better evidence.

### Pause and predict

If one of the three explicit tests fails, how many can pytest still run with default settings? Two others. A fail-fast option such as `-x` would change that. A loop with three unhandled assertions would stop at its first failure regardless of pytest’s default item handling.

------------------------------------------------------------------------

## 2. Your first parameterized test

Save as `test_02_parametrize.py`.

```python
import pytest


def eligible(status, age_days):
    return status == "delivered" and 0 <= age_days <= 30


@pytest.mark.parametrize(
    "status,age_days,expected",
    [
        pytest.param("delivered", 0, True, id="delivery-day"),
        pytest.param("delivered", 30, True, id="last-day"),
        pytest.param("delivered", 31, False, id="after-window"),
        pytest.param("cancelled", 12, False, id="cancelled"),
    ],
)
def test_return_policy(status, age_days, expected):
    actual = eligible(status, age_days)
    assert actual is expected
```

First inspect what pytest collected:

```bash
python -m pytest --collect-only -q test_02_parametrize.py
```

Ignoring timing, expected:

```text
test_02_parametrize.py::test_return_policy[delivery-day]
test_02_parametrize.py::test_return_policy[last-day]
test_02_parametrize.py::test_return_policy[after-window]
test_02_parametrize.py::test_return_policy[cancelled]
4 tests collected
```

Then run all four or only the last-day case:

```bash
python -m pytest -q test_02_parametrize.py
python -m pytest -q "test_02_parametrize.py::test_return_policy[last-day]"
```

Expected: **4 passed**, then **1 passed**.

### Read the decorator in order

1. `"status,age_days,expected"` names the three test arguments to populate.
2. Each row supplies three corresponding values in that order.
3. `pytest.param` attaches metadata to an individual row. Here `id="last-day"` makes the business purpose visible in reports.
4. Pytest creates four independent test items during collection.
5. Each item runs the same test body with its own values. The expected value is specified independently, not calculated with the exact same predicate as the function under test.

### Try a deliberately wrong expectation

Temporarily change the `last-day` row's expected value to `False`. The run should report **1 failed, 3 passed** under default settings. The failure includes the `[last-day]` case ID. Restore the correct value afterward. If you only tested the happy path at day 12, you would miss a change from `<=` to `<`.

------------------------------------------------------------------------

## 3. Design the matrix before typing rows

Start with the contract. For this lab:

- A delivered order is eligible from day 0 through day 30 inclusive.
- A cancelled order is valid input but ineligible.
- Negative, non-integer, and Boolean ages are malformed.

A useful test matrix asks different questions, not the same question with random data:

| Question | Example | Expected |
|---|---|---|
| Earliest valid input | Delivered, day 0 | Eligible |
| Ordinary valid input | Delivered, day 12 | Eligible |
| Last allowed day | Delivered, day 30 | Eligible |
| First day outside window | Delivered, day 31 | Ineligible, no exception |
| Independent status rule | Cancelled, day 12 | Ineligible, no exception |
| Bad value | Day -1 | Validation exception |
| Bad type | Age `"30"` | Validation exception |
| Python integer trap | Age `True` | Validation exception |

### Separate valid rejection from malformed input

Save as `test_03_invalid_age.py`.

```python
import pytest


def eligible(status, age_days):
    if type(age_days) is not int or age_days < 0:
        raise ValueError("age_days must be a nonnegative integer")
    return status == "delivered" and age_days <= 30


@pytest.mark.parametrize(
    "bad_age",
    [
        pytest.param(-1, id="negative"),
        pytest.param("30", id="string"),
        pytest.param(True, id="boolean"),
    ],
)
def test_reject_bad_age(bad_age):
    with pytest.raises(ValueError, match="nonnegative integer"):
        eligible("delivered", bad_age)


def test_day_31_is_valid_input_but_not_eligible():
    assert eligible("delivered", 31) is False
```

Run `python -m pytest -q test_03_invalid_age.py`. Expected: **4 passed**.

Check the distinction: the first three test cases pass *because* the input was rejected with the expected exception. Day 31 returns an ordinary negative decision. Do not mark valid negative tests as `xfail`, and do not use a broad exception test that could pass because of an unrelated typo. Python treats `bool` as a subclass of `int`, so `type(age_days) is int` is deliberate under this contract.

### Pause and predict

If you assert that `eligible("delivered", 31)` raises `ValueError`, what would fail, the product or the test? The product matches the written contract; your expected test behavior is wrong. Always compare a surprising failure against the requirement, not just your original assertion.

------------------------------------------------------------------------

## 4. Three ways to connect test data and setup

### 4.1 Direct: send raw values to the test

You used this in Section 2. Use it when a number, string, or immutable case description can go directly to the test. Avoid contacting a service or starting a browser in the list of parameters: constructing that list can happen during import or collection, before an individual test's fixture lifecycle starts.

### 4.2 Indirect: let a fixture turn input into a fresh record

Save as `test_04_indirect.py`.

```python
import pytest


@pytest.fixture
def order(request):
    status, age_days = request.param
    print(f"SETUP: build {status}/{age_days}")
    return {"status": status, "age_days": age_days}


@pytest.mark.parametrize(
    "order,window,expected",
    [
        pytest.param(("delivered", 14), 14, True, id="short-window-last-day"),
        pytest.param(("delivered", 15), 14, False, id="short-window-expired"),
    ],
    indirect=["order"],
)
def test_short_window(order, window, expected):
    print(f"TEST: age {order['age_days']}, window {window}")
    actual = order["status"] == "delivered" and 0 <= order["age_days"] <= window
    assert actual is expected
```

Run `python -m pytest -s -q test_04_indirect.py`. Ignoring progress dots, expected:

```text
SETUP: build delivered/14
TEST: age 14, window 14
SETUP: build delivered/15
TEST: age 15, window 14
2 passed
```

`indirect=["order"]` means only the first value goes through a fixture. The fixture receives the scenario tuple in `request.param` and builds a new dictionary during setup. `window` and `expected` remain direct parameters. If you simply write `indirect=True` here, pytest would look for fixtures for all three names. `--collect-only` should identify both tests without printing either setup line.

### 4.3 Fixture parameters: repeat every consumer against a small variant set

Save as `test_05_fixture_parameters.py`.

```python
import pytest


@pytest.fixture(params=[("standard", 30), ("short", 14)], ids=["standard", "short"])
def policy(request):
    name, window = request.param
    return {"name": name, "window": window}


def test_last_day_is_included(policy):
    days = policy["window"]
    assert 0 <= days <= policy["window"]


def test_following_day_is_outside(policy):
    days = policy["window"] + 1
    assert not (0 <= days <= policy["window"])
```

Run `python -m pytest -q test_05_fixture_parameters.py`. Expected: **4 passed**. Two tests consume the fixture; each runs twice. This short lab shows expansion, not real business verification: both assertions directly use the window from the fixture. In a real suite the test calls the product and compares it to independently chosen expectations.

### What if parameters are mutable?

Pytest does not copy parameter values for you. Watch what sharing the same dictionary means in plain Python:

```python
# run with Python as a standalone snippet
shared = {"status": "delivered"}
matrix = [shared, shared]
matrix[0]["status"] = "cancelled"
print(matrix[1]["status"])
```

Expected: `cancelled`. Use immutable param descriptors such as a tuple of strings and integers, then build fresh records in a fixture. If the object contains nested mutable structures, a shallow copy is not automatically isolated.

### How many tests did you actually create?

Stacked parametrization can multiply cases. A 2-browser × 3-region × 5-rule matrix creates 30 items. If only some interactions matter, list those explicitly rather than assuming every cross-product is meaningful. For a file-driven case manifest, check that expected IDs exist before collection is allowed to pass. An empty parameter set can produce a skip or other configured result, not evidence that coverage succeeded. Look at **collected and executed IDs**, not only a green badge.

### Diagnose a surprising selection

If a CI job reports fewer cases after a data edit, collect the test file on the same revision and compare the stable case IDs with the required manifest. A plain count can miss a swap: four collected IDs are not enough if the last-day case was removed and a duplicate happy path replaced it. Pin known case IDs to the scenario rather than row order. Keep credentials or customer identifiers out of IDs because node names may appear in logs and test reports.

Use a quoted node ID for a precise rerun. A filter such as `-k last_day` is useful when you want several matching names, but it is not a substitute for an exact case ID and may match more than one test. Check the collected list if a selector returns nothing. Finally, compare selected cases with **executed results**: passing collection proves a case exists, not that its assertion ran.

------------------------------------------------------------------------

## 5. Practical exercise: build a returns-policy test matrix

Create `test_returns_practice.py`. This is an independent exercise, not a supplied solution.

### Contract

- Standard regions: maximum age 30 days.
- Short-window regions: maximum age 14 days.
- Only delivered orders are eligible; cancelled orders are ineligible.
- Unknown regions, negative ages, strings, and Boolean ages raise `ValueError`.
- Test rows must have stable, descriptive IDs.
- Order data must be freshly constructed per indirect case.

### Starter template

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

### Expected behavior

- Include day 30/31 for standard and day 14/15 for short, one valid cancellation, a day-zero case, and at least four malformed inputs.
- Capture `--collect-only -q` and explain how its number relates to your rows.
- Run exactly one named boundary via its quoted node ID.
- Temporarily invert one expected decision and show which case fails. Restore it before submitting.
- Explain two potential cross-product combinations you chose not to include, and why.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What does parametrizing four independent rows normally create?**  
A. One test item with four assertions · B. Four separately collected items · C. Four fixtures · D. A hook

**Q2. Which is the best exact pair to check an inclusive 30-day upper boundary?**  
A. 12 and 15 · B. 29 and 30 · C. 30 and 31 · D. 60 and 90

**Q3. What receives a value passed indirectly to a fixture?**  
A. `request.param` · B. `request.args` · C. `config.param` · D. The terminal log

**Q4. Do pytest's direct parameters automatically deep-copy dictionaries?**  
A. Always · B. Only using the default scope · C. Only on retries · D. No

**Q5. Two independent stacked dimensions of size 3 and 4 create how many combinations?**  
A. 3 · B. 4 · C. 7 · D. 12

**Q6. A documented input rejection occurs as expected. What should the test report?**  
A. A pass · B. An xfail every time · C. A skip · D. Deselected

### Answer key

1. **B.** Each row becomes a separate test item with its own result.
2. **C.** Test the last allowed day and the first disallowed day.
3. **A.** The named indirect fixture gets its raw value through `request.param`.
4. **D.** Parameter objects are passed without automatic copying; don't mutate shared objects.
5. **D.** Independent stacked dimensions form a Cartesian product.
6. **A.** The tested behavior met the contract. Negative testing does not mean the test itself should fail.

### Conceptual interview questions

1. A test suite runs one loop over 100 API cases. How would you refactor it to show exactly which independent cases ran without destroying a true multi-step scenario?
2. When would you give each test different fixture parameters versus giving all consumers of one fixture the same set of variants?
3. Today the CI console says “green” but the generated dataset has zero cases. What would you check, and how would you stop the report from implying coverage?

------------------------------------------------------------------------

## 7. Lesson 2 pass criteria

- [ ] Explain the difference between collection and execution of a parameterized case.
- [ ] Produce stable IDs and select one case by its node ID.
- [ ] Demonstrate independent 30/31 and 14/15 boundary evidence.
- [ ] Explain direct vs indirect vs fixture parametrization and the no-copy behavior.
- [ ] Complete the practical exercise with a valid matrix and a separate malformed matrix.
- [ ] Score at least **5/6** on the MCQs and answer the open questions clearly.

**Submit:** the completed practice file, collection listing, full test output, and the three open answers. Review the assessment before moving to Lesson 3: Hooks and reporting.

## Quick revision sheet

| Concept | Remember |
|---|---|
| `@pytest.mark.parametrize` | Turns data rows into separately collected test items |
| `pytest.param(..., id=...)` | Adds a readable label to an individual row |
| `--collect-only` | Shows which items exist before running them |
| Direct parametrization | Test receives the value as written |
| Indirect parametrization | Fixture receives raw data through `request.param` |
| `fixture(params=...)` | Every fixture consumer runs against those variants |
| Mutability | Parameters are passed as-is; create fresh records when needed |
| Boundary pair | Last valid value and first invalid or ineligible value |
| Empty dataset | Not evidence of test coverage |

**End of Lesson 2 -- Pytest Parametrization for SDET.**

Reference: [Official pytest parametrization guide](https://docs.pytest.org/en/stable/how-to/parametrize.html).

