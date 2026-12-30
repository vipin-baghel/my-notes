# 4. Markers and test selection

[Previous](3_Pytest_Hooks_and_Reporting.md) · [Day 2 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Pytest_Plugins.md)

## How would you prove a smoke run included the required tests?

A **marker** is a label on a test. The selection expression determines which tests run. Think of smoke as a short list of critical checks and contract as checks of an interface. A test can carry both labels.

| What you observe | How to interpret it |
|---|---|
| `pytest -m "smoke and contract"` | Select items with both labels. |
| `pytest -m "contract and not smoke"` | Select contract cases outside the smoke group. |
| A required case appears as skipped | It was selected but did not execute its normal test body. Investigate why before counting coverage. |

**Try it yourself**

A fix makes a test marked `xfail(strict=True)` pass. What happens?

**Check your reasoning**

It becomes an unexpected pass and fails the run under strict mode. Confirm the fix and review whether the expected-failure marker is still needed.

### A sample interview answer

> I register markers, enable strict marker validation and inspect the collected IDs for the exact selection expression. I compare them with the required list and then check execution outcomes. A green subset only tells me about that subset.

---

## Worked examples

Use `-m` for marker expressions and `-k` for keyword matching. Predict the intersection and union of the labelled tests before looking at the table.

**Prerequisites** — Test functions, fixtures, and Lesson 2 parametrization.

**Setup** — Python 3.10+ and pytest. Make separate folders `lab_01` through `lab_05` beneath an empty practice directory. The examples use fictional returns data and run entirely offline. Run commands from the indicated lab so that they use that lab's configuration.

## 1. A marker is a label, not a command

Imagine you're about to merge a returns change. The full suite tests a hundred combinations, but you want two quick signals: a same-day return still works, and a return is allowed on the last policy day. A **marker** is metadata that tells you what a case represents. A fast lane is a selection policy that **uses** the labels to choose what to run. Adding `@pytest.mark.smoke` does not automatically run only smoke tests.

Think of putting colored tabs on sections in a notebook. The tabs help you find a section. Unless you decide to review only the green tabs, the red and blue sections are still present.

Use marker names that answer a decision someone will make:

| Marker | Meaning | Typical decision |
|---|---|---|
| `smoke` | Small, critical feedback | Run on every pull request |
| `contract` | Validates a stated domain or API contract | Check policy or schema independently |
| `integration` | Exercises a component boundary or more involved setup | Run in a broader lane |

One case can be both `smoke` and `contract`. The labels describe different dimensions. They are not a substitute for a fixture or an assertion.

### Plain example: run both by default

Save `test_returns.py` in `lab_01/`:

```python
import pytest

def eligible(days, delivered):
    return delivered and 0 <= days <= 30

@pytest.mark.smoke
def test_same_day_is_allowed():
    assert eligible(0, True)

def test_cancelled_is_denied():
    assert eligible(12, False) is False
```

Save `pytest.ini` in the same folder:

```ini
[pytest]
addopts = --strict-markers
markers =
    smoke: quick must-pass behavior
```

Run `python -m pytest -q` from `lab_01/`. Expected: **2 passed**. Run `python -m pytest -q -m smoke`. Expected: **1 passed, 1 deselected**. The logic in the two test functions didn't change. Only the selection changed.

### Understand each part

- `@pytest.mark.smoke` attaches metadata to the decorated test function.
- `[pytest]` introduces the pytest settings in this INI file.
- `markers =` registers the name and its useful description.
- `--strict-markers` helps fail on unknown marks instead of quietly letting a typo change lane composition.
- `-m smoke` selects tests carrying that marker. A deselected test did not pass or fail; it simply was not part of this run.

### Pause and predict

Temporarily change `@pytest.mark.smoke` to `@pytest.mark.somke`, then run the normal command. Under strict markers this is a collection error, not an ordinary failed assertion. Restore the decorator after trying it. Do not register the misspelled label just to silence the error.

## 2. Combine marker expressions and read collection first

In `lab_02/` create `pytest.ini` with all three labels:

```ini
[pytest]
addopts = --strict-markers
markers =
    smoke: small fast-feedback set
    contract: documented functional behavior
    integration: exercise a local component boundary
```

Add `test_lanes.py` in the same directory:

```python
import json

import pytest

@pytest.mark.smoke
@pytest.mark.contract
def test_same_day_return():
    assert 0 <= 0 <= 30

@pytest.mark.contract
def test_late_order_rejected():
    assert not 0 <= 31 <= 30

@pytest.mark.integration
def test_receipt_round_trip(tmp_path):
    output = tmp_path / "receipt.json"
    output.write_text('{"return_status":"RECEIVED"}', encoding="utf-8")
    assert json.loads(output.read_text(encoding="utf-8"))["return_status"] == "RECEIVED"
```

The integration is deliberately small and local: it covers a file serialization/reading boundary and uses a fixture from Lesson 1. It is not testing a deployed API.

Run one command at a time:

```bash
python -m pytest --collect-only -q
python -m pytest -q -m "smoke and contract"
python -m pytest -q -m "contract and not smoke"
python -m pytest -q -m "smoke or integration"
python -m pytest -q -k "receipt"
```

| Command after `python -m pytest -q` | Selected cases | Expected test totals |
|---|---|---|
| `--collect-only` | All names | 3 collected, no normal execution |
| `-m "smoke and contract"` | Same-day case | 1 passed, 2 deselected |
| `-m "contract and not smoke"` | Late-order case | 1 passed, 2 deselected |
| `-m "smoke or integration"` | Same-day and receipt cases | 2 passed, 1 deselected |
| `-k "receipt"` | Receipt case | 1 passed, 2 deselected |

### Read an expression out loud

`"smoke and contract"` means both. `"contract and not smoke"` means contracts except the smoke checks. `"smoke or integration"` accepts either label. Use parentheses when you intend grouped logic, and quote expressions with spaces for the shell.

`-m` is the marker selector. `-k` matches keywords, which can include names and other metadata such as marks; it is useful for focused development but is not a reliable way to express a planned marker lane based on accidental substrings. A direct node ID such as `test_lanes.py::test_receipt_round_trip` targets one case explicitly.

### Pause and predict

What happens to the receipt test under `-m "not smoke"`? It is selected along with the late-order case; neither carries smoke. It is not “unmarked only.” What does a `--collect-only` result verify? Presence in the selected collection, not successful execution.

## 3. Mark exactly one parameter row

Copy the `lab_02` configuration into `lab_03/`. Save this as `test_policy_rows.py`:

```python
import pytest

def eligible(days, delivered):
    return delivered and 0 <= days <= 30

@pytest.mark.contract
@pytest.mark.parametrize(
    "days,delivered,expected",
    [
        pytest.param(0, True, True, id="same-day"),
        pytest.param(30, True, True, marks=pytest.mark.smoke, id="last-day"),
        pytest.param(31, True, False, id="past-window"),
        pytest.param(12, False, False, id="cancelled"),
    ],
)
def test_policy_boundary(days, delivered, expected):
    assert eligible(days, delivered) is expected
```

Run `python -m pytest --collect-only -q -m "smoke and contract"`. The selected node ID should be:

```text
test_policy_rows.py::test_policy_boundary[last-day]
```

Run `python -m pytest -q -m "contract and not smoke"`. Expected: **3 passed, 1 deselected**. The full run has **4 passed**.

### Understand each line

- The function-level `contract` mark applies to all four parameterized cases.
- `pytest.param(..., marks=...)` decorates one row, so only `last-day` is also smoke.
- `id="last-day"` gives the case a human-readable ID, useful in CI manifests and failed-run output. Moving or renaming a file still changes its node ID, so change the manifest intentionally.
- The assertion expects `False` for a denied return. That is correct behavior and passes without any xfail mark.

### Pause and predict

If you move `smoke` from the day-30 row to the test function, how many cases enter smoke? All four. If you just remove it, none enter smoke. An unchanged function name doesn't guarantee an unchanged suite.

## 4. Skip, known failure, and unexpected success

In `lab_04/`, add this as `test_outcomes.py`. The defect and feature names are synthetic.

```python
import pytest

VOICE_STUB_READY = False

def returned_status():
    return "queued"

@pytest.mark.skipif(not VOICE_STUB_READY, reason="optional voice stub is absent")
def test_optional_voice_playback():
    raise AssertionError("this skipped body must not run")

@pytest.mark.xfail(strict=True, reason="TRAIN-42: status mapping not updated")
def test_tracked_status_mapping_defect():
    assert returned_status() == "received"

def test_day_31_is_ineligible():
    assert (0 <= 31 <= 30) is False
```

Run `python -m pytest -q -ra`. Expected: **1 passed, 1 skipped, 1 xfailed**. The reason summaries are visible because of `-ra`. Temporarily change `returned_status()` to return `"received"` and rerun. The strict xfail unexpectedly passes and is reported as a failed run with `XPASS(strict)`. Restore the training bug after the experiment.

| Outcome | What it says | What it does not say |
|---|---|---|
| Pass | This selected test satisfied its expected outcome | All other cases ran |
| Deselected | Selectors excluded the case | The case is healthy |
| Skip | A selected case did not execute normally because of a condition | The requirement was validated |
| Expected failure | A tracked check failed under a known-debt policy | The defect is acceptable indefinitely |
| Strict unexpected pass | A case passed despite being marked expected to fail; investigate | The old mark can stay without review |
| Setup/teardown error | A lifecycle phase raised before or after the test body | The body assertion itself failed |

An optional driver can be skipped with a specific reason. A must-pass case should not silently skip whenever an environment breaks. A known issue mark should have a traceable ID, owner, and reason to remove it; if the case starts passing, investigate if the defect is fixed or the test is no longer checking it. Using `xfail` for a correct rejection is an incorrect oracle, not useful documentation.

## 5. Deeper case: protect a smoke manifest from false green

Suppose both `same-day` and `last-day` are required. A teammate removes the last-day marker: the overall suite can still pass and the smoke lane still has one successful test. To prove readiness, compare required IDs with verified **passed** results. In `lab_05/` create `audit_demo.py` and run `python audit_demo.py`.

```python
from collections import Counter

REQUIRED = {
    "test_policy.py::test_same_day",
    "test_policy.py::test_boundary[last-day]",
}

def missing_smoke_evidence(required, rows):
    records = Counter(case_id for case_id, _ in rows)
    passes = {case_id for case_id, outcome in rows if outcome == "passed"}
    return sorted(case_id for case_id in required
                  if case_id not in passes or records[case_id] != 1)

same_day = "test_policy.py::test_same_day"
last_day = "test_policy.py::test_boundary[last-day]"
assert missing_smoke_evidence(REQUIRED, [(same_day, "passed")]) == [last_day]
assert missing_smoke_evidence(REQUIRED, [
    (same_day, "passed"), (last_day, "skipped")]) == [last_day]
assert missing_smoke_evidence(REQUIRED, [
    (same_day, "passed"), (last_day, "passed")]) == []
print("Smoke audit detected missing, skipped, and complete evidence correctly.")
```

Expect the printed sentence and no assertion errors. Each input row here describes a complete case. In a real run, combine setup, call and teardown results first. Match them to the run and include all parallel workers.

Check for duplicate rows before building a dictionary. Otherwise the second result could replace the first. A collection listing tells you what was selected. You still need execution results.

**SDET application:** Put two or three fast cases on a pull request with a declared smoke manifest. Keep deeper contract variants and a separate integration lane. Review the exact affected critical IDs when a refactor changes marker metadata. For a GenAI workflow, a required false-success case remains required even when broader optional evaluation is slower.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Marker | Describes a test or row; doesn't select it automatically |
| `pytest.ini` / `--strict-markers` | Declare names and detect unknown marks |
| `-m` | Marker expression, including `and`, `or`, `not` |
| `-k` | Keyword-style selection, not a named lane policy |
| `pytest.param(..., marks=...)` | Attach row-specific metadata |
| `--collect-only` | Check discovered IDs, not pass evidence |
| `skipif` | A condition prevents normal execution |
| `xfail(strict=True)` | Track a known failing case; unexpected pass fails the run |
| Required manifest | Match verified results to every critical case ID |

References: [pytest marker guide](https://docs.pytest.org/en/stable/how-to/mark.html), [pytest marker selection examples](https://docs.pytest.org/en/stable/example/markers.html).

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_Pytest_Hooks_and_Reporting.md) · [Day 2 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Pytest_Plugins.md)

