# Day 2 -- Advanced Pytest for SDET 3 / GenAI Quality Engineer

## Lesson 4: Pytest Markers and Test Selection

### Learning objectives

By the end of this lesson, you should be able to:

- Explain what a marker describes and why it does not automatically select a test.
- Register markers, catch misspelled labels, and write selector expressions.
- Mark one parameter row independently of the test function’s other rows.
- Predict the difference between passed, skipped, deselected, xfailed, and strict xpassed.
- Audit a fast CI lane against required case IDs, not just a positive pass count.
- Design a minimal smoke suite that still covers the highest-risk returns paths.

**Prerequisites:** Test functions, fixtures, and Lesson 2 parametrization.  
**Setup:** Python 3.10+ and pytest. Make separate folders `lab_01` through `lab_05` beneath an empty practice directory. The examples use fictional returns data and run entirely offline. Run commands from the indicated lab so that they use that lab's configuration.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

Expected: that printed sentence and no assertion errors. In this fixture, each row is a normalized, verified **whole-case result**, not a setup/call/teardown event. A real integration should produce each result only after considering any teardown errors, join it to the exact run, and validate all relevant shards. Don't collapse records into a dict first; conflicting or duplicate rows can overwrite the evidence you need. A JUnit artifact or a `--collect-only` listing is not proof that a case passed.

**SDET application:** Put two or three fast cases on a pull request with a declared smoke manifest. Keep deeper contract variants and a separate integration lane. Review the exact affected critical IDs when a refactor changes marker metadata. For a GenAI workflow, a required false-success case remains required even when broader optional evaluation is slower.

------------------------------------------------------------------------

## 6. Practical exercise: Design three lanes

Build `returns_lanes/pytest.ini`, `returns_lanes/test_routes.py` and `returns_lanes/audit.py`. Start from the prompts below; this is intentionally incomplete.

### Starter template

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

### Expected behavior

- At least six collected examples, useful overlap, and two different parameter-row marks.
- Three documented lane selectors: fast smoke, policy contract, and wider local integration. Register names and enable strict markers.
- Show a collection listing for each selector and a run distinguishing passed, skipped, and deselected. Explain why a correct denied/unknown order case is not xfail.
- Declare exact required smoke IDs. Remove one required mark in a scratch copy and show why the audit blocks even if remaining tests pass.
- Submit the expected manifest and commands; don't depend on a live provider or a real account.

------------------------------------------------------------------------

## 7. Interview assessment

Answer first; check your working against the key.

### Multiple-choice questions

**Q1. Does adding `@pytest.mark.smoke` make a default run select only smoke tests?**

A. Yes, in every suite  
B. Yes, unless there are fixtures  
C. No, a selector or plugin policy must use that marker  
D. No, because markers are always removed before collection

**Q2. Which tool explicitly selects marker expressions?**

A. `-m`  
B. `-k`  
C. `-s`  
D. `--collect-only`

**Q3. What should catch `@pytest.mark.somke` when only `smoke` is registered?**

A. A fixture factory  
B. `--strict-markers`  
C. `tmp_path`  
D. A terminal print statement

**Q4. How do you make only the day-30 parameter row smoke?**

A. Put `smoke` on the function  
B. Rename that row to `smoke` only  
C. Select it using a new fixture name  
D. Add `marks=pytest.mark.smoke` to its `pytest.param`

**Q5. A strict xfail case unexpectedly passes. What does pytest do?**

A. Reports a failing result for the unexpected pass  
B. Counts it as a deselected case  
C. Deletes the marker  
D. Decides the defect is fixed and closes its issue

**Q6. One required case is missing, but the selected cases all pass. Is the smoke lane verified?**

A. Yes, any pass is enough  
B. Yes, if there is a JUnit file  
C. No, required execution evidence is incomplete  
D. No, because a smoke lane must always run the full regression suite

### Answer key

1. **C.** Metadata does not impose selection by itself.
2. **A.** `-m` evaluates requested marker labels and their Boolean relationships.
3. **B.** Strict marker registration catches unknown labels during collection.
4. **D.** Put the mark on the specific row, independent of function labels.
5. **A.** Strict xpass demands review; it doesn't automatically explain why the expectation changed.
6. **C.** A green subset does not prove each required case ran and passed.

### Conceptual interview questions

1. Design a quick smoke lane and wider regression for returns across UI and API. Which business risks earn a smoke slot and why?
2. Explain how a skipped conditional case is different from a deselected test and how you would report both in CI.
3. A policy test disappeared from smoke after a refactor. Walk through how you'd prove the omission and repair both selection and evidence.

------------------------------------------------------------------------

## 8. Lesson 4 pass criteria

- [ ] Register three useful marks and demonstrate strict typo detection in a scratch copy.
- [ ] Correctly predict three Boolean selections and one row-specific mark.
- [ ] Distinguish skip, deselection, xfail, strict xpass, and a plain expected rejection.
- [ ] Show a passing selection that is nevertheless rejected by your required-case audit.
- [ ] Score at least **5 out of 6** and explain the three interview answers.

**Submit:** your configuration, tests, audit, lane commands with expected outputs, and the three interview responses. Review before continuing to Lesson 5.

------------------------------------------------------------------------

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

**End of Lesson 4 -- Pytest Markers and Selection.**  
References: [pytest marker guide](https://docs.pytest.org/en/stable/how-to/mark.html), [pytest marker selection examples](https://docs.pytest.org/en/stable/example/markers.html).

