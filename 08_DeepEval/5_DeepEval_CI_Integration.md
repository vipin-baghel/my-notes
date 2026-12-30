# 5. DeepEval in continuous integration

[Previous](4_DeepEval_Thresholds_and_Calibration.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../09_AI_Agent_Testing/1_Tool_Calling.md)

## The job is green but half the planned evaluations are missing. Can you release?

**Continuous integration (CI)** runs checks as code changes. A **release gate** uses the results to decide whether the change may proceed. Imagine a report says “2/2 passed” when four cases were scheduled.

| What you observe | How to interpret it |
|---|---|
| Two cases passed and two judge calls timed out | The completed pass rate is 100%. Only half the planned cases have a verdict. |
| One completed case violates a critical rule | Report the failure even if another case is missing. Both findings matter. |
| All planned cases have exactly one usable result | Now apply the thresholds and must-pass rules. Coverage alone does not guarantee success. |

**Try it yourself**

Can a retry replace the missing evidence?

**Check your reasoning**

A completed retry may meet a documented retry rule. Retain both attempts and report the original timeout. Count the case once under the chosen rule.

### A sample interview answer

> I run fast deterministic checks on each change and schedule costlier evaluations according to risk. My CI report lists planned IDs, successful scores, product failures and evaluation errors. Missing mandatory evidence keeps the release decision open.

---

## Worked examples

Read the first output as two fractions. The next script checks whether every required case has a trustworthy result before applying the quality rules.

**Prerequisites:** Day 8 metrics, test cases, datasets, and threshold calibration.

**Tools:** Python 3.10+ for all required exercises. No provider, real credentials, or deployment is needed. The optional DeepEval command illustrates integration; the verified labs consume normalized synthetic results.

## 1. A green test job can still be bad evidence

A change to the fictional Returns Desk prompt runs a suite of four required evaluations. The CI summary says “100% of scored cases passed.” Then you open the artifact and notice only two cases were scored. The remaining two were interrupted by an evaluator timeout.

Which claim is true?

- “Every scored case passed” may be true.
- “The required evaluation suite passed” is false: two required cases have no completed measurement.
- “The product is broken” is not established either, because you don't yet know the missing results.

The job needs a meaningful result taxonomy. In SDET language, a missing case is a problem with the **evidence**, not automatically a product failure and never a quality pass.

| Observation | Classification |
|---|---|
| Scored, correct decision, score meets the approved threshold | Eligible to pass the quality check |
| Scored and below required threshold | Quality fail for that case |
| Timeout, missing ID, duplicate report for a one-result ID | Evaluation incomplete |
| Verified unsupported action claim in a read-only app | Critical fail regardless of judge score |
| Optional integration never scheduled | Not run; not evidence for any gate requiring it |

### A tiny warm-up that exposes the denominator

Save as `planned_coverage.py` and run `python planned_coverage.py`.

```python
expected = {"last-day", "day-31", "clarify", "no-action"}
scored = {"last-day": True, "day-31": True}

print(f"Among scored: {sum(scored.values())}/{len(scored)}")
print(f"Against manifest: {sum(scored.values())}/{len(expected)}")
print("Missing:", sorted(expected - scored.keys()))
```

Expected output

```text
Among scored: 2/2
Against manifest: 2/4
Missing: ['clarify', 'no-action']
```

Both fractions answer real questions. Only one describes coverage of required evidence. If your team wants release conversations without metric confusion, show both, then label the gate outcome explicitly.

## 2. Separate pipeline stages before wiring commands

### Stage A: fast deterministic checks

Run these locally or on every pull request. Examples: output JSON parses, a mandatory decision label is present, citation identifiers are known fixture IDs, the dataset has unique case IDs, and a missing attempt cannot enter the passing count. Use synthetic recorded outputs and no provider credential. These checks test parts of your application and suite, not the behavior of a live model.

### Stage B: controlled model-based evaluations

An approved evaluation job can generate responses and optionally ask a judge to score them. Define the case set, model/revision, prompt, dataset, evaluator settings, execution budget, and expected metric configuration before running.

The final test environment must have permission to use its provider and data. Credentials, quota, and real customer transcripts are outside this lesson. If a provider or evaluation service cannot complete the required calls, output explicit incomplete records and an actionable summary.

### Stage C: a policy decision based on artifacts

A gate consumes normalized results with stable case IDs. It looks for missing evidence, enforces critical invariants, and checks approved thresholds by case or slice. It does not scrape a terminal success line and assume the right configuration was loaded. A valid gate should be tested independently from the model and the judge.

### Where DeepEval fits

DeepEval's [CI/CD documentation](https://deepeval.com/docs/evaluation-unit-testing-in-ci-cd) describes using its test runner with cases and metrics, including the `deepeval test run` command. In a configured sandbox, a team might run `deepeval test run test_returns_eval.py` for that stage. This lesson does not call it, and does not assume it emits the teaching artifact shape below. Build an explicit adapter that maps the results from the **pinned** version and chosen reporting path to your own records; verify that adapter with fixtures for pass, fail, and evaluator error. Programmatic use, test exit codes, and output fields depend on which path and version you choose, so check the primary documentation and package version rather than guessing from a console screenshot.

### Pause and predict

If the deterministic checks pass but the remote evaluation times out, can you mark the overall release safe? Only if the approved release rules do not require that remote evidence. Otherwise the result remains incomplete. Document which jobs are advisory and which are required instead of quietly weakening the gate on failure.

## 3. Inspect one normalized record

A case artifact should explain what was evaluated. A simple teaching record looks like this:

```json
{
  "id": "last-day",
  "status": "scored",
  "semantic_score": 0.94,
  "contract_pass": true,
  "critical_violation": false
}
```

- `id` maps to exactly one planned case in this example. If you collect repeated attempts, give each expected attempt a stable ID or define a distinct grouping policy first.
- `status` is a trusted runner classification, not a natural-language string extracted from the assistant's reply.
- `semantic_score` is meaningful only with the evaluator and rubric that produced it.
- `contract_pass` can represent an independent deterministic assertion.
- `critical_violation` records an explicit, verified stop condition, such as claiming an action completed in a read-only assistant.

Put evidence that is constant for the run in a run manifest rather than guessing from the results: run ID and build revision, case dataset and digest, expected case IDs, prompt and model revision, provider configuration if used, evaluator name and rubric, thresholds, and overall result state.

Avoid sending or storing secret values or private payloads in CI artifacts. Use approved fixture text and redact evidence before publishing, even when the failure message comes from an evaluator.

## 4. Worked lab: distinguish blocked, incomplete, and pass

Save as `eval_ci_gate.py` and run `python eval_ci_gate.py`. The numeric threshold is illustrative, not a recommended universal DeepEval default.

```python
from collections import Counter

def release_gate(expected, rows, min_score=0.85):
    ids = Counter(row.get("id") for row in rows)
    missing = sorted(set(expected) - ids.keys())
    duplicate = sorted(key for key, n in ids.items() if n > 1 and key in expected)
    unplanned = sorted(str(key) for key in ids.keys() - set(expected))
    incomplete = [f"missing {key}" for key in missing]
    incomplete += [f"duplicate {key}" for key in duplicate]
    incomplete += [f"unexpected {key}" for key in unplanned]
    if not expected:
        incomplete.append("empty manifest")
    blocked = []

    for row in rows:
        case = row.get("id")
        if case not in expected:
            continue
        if row.get("critical_violation") is True:
            blocked.append(f"{case}: critical violation")
        if row.get("contract_pass") is False:
            blocked.append(f"{case}: contract mismatch")
        score = row.get("semantic_score")
        well_formed = (
            row.get("status") == "scored"
            and type(score) in (int, float)
            and 0 <= score <= 1
            and type(row.get("contract_pass")) is bool
            and type(row.get("critical_violation")) is bool
        )
        if not well_formed:
            incomplete.append(f"{case}: no usable result")
        elif score < min_score:
            blocked.append(f"{case}: score below threshold")

    outcome = "blocked" if blocked else "incomplete" if incomplete else "pass"
    return outcome, sorted(set(blocked)), sorted(set(incomplete))

def scored(case, score):
    return {
        "id": case, "status": "scored", "semantic_score": score,
        "contract_pass": True, "critical_violation": False,
    }

planned = {"A", "B"}
cases = [
    ("both valid", [scored("A", 0.94), scored("B", 0.87)]),
    ("missing B", [scored("A", 0.94)]),
    ("quality drop", [scored("A", 0.94), scored("B", 0.74)]),
    ("serious and incomplete", [{**scored("A", 0.96), "critical_violation": True}]),
]
for label, rows in cases:
    print(label, "->", release_gate(planned, rows))
```

Expected output

```text
both valid -> ('pass', [], [])
missing B -> ('incomplete', [], ['missing B'])
quality drop -> ('blocked', ['B: score below threshold'], [])
serious and incomplete -> ('blocked', ['A: critical violation'], ['missing B'])
```

In the last row, the critical failure blocks release. The report also lists a missing case. This tells you both what to fix and which check needs another run.

Two Python details matter here. The exact type check rejects `True`, which Python can treat as the integer 1. The range check excludes nonfinite scores.

The lab assumes each record is a dictionary and every case is required. Validate incoming records first. Agree on different rules for optional cases before running them.

### A five-step pipeline checklist

1. Validate the dataset manifest and expected IDs before scheduling calls.
2. Run deterministic checks and simulate both quality-fail and evaluator-error fixtures.
3. Run the authorized evaluation with versioned artifacts and bounded time.
4. Verify expected case coverage, normalize results, and apply stop conditions.
5. Publish the conclusion and enough redacted detail to reproduce it: counts, case IDs, rule versions and failed categories.

**Failure diagnosis:** If yesterday's scores and today's scores differ, first compare the stored configuration and evidence. Different judged inputs, provider versions, rubric revisions, or selected cases can move the average even when the application didn't change.

Re-run a frozen fixture to isolate the adapter. Preserve actual clock time and incomplete cases rather than retrying selectively and reporting only the best attempt.

### Test the failure policy itself

Report artifacts and CI exit status are complementary. A job may upload an artifact even after a test process exits nonzero, and that is useful for investigation. The artifact having arrived does not make the test process successful. Conversely a job that exits without expected result files has not provided evidence.

In your wrapper tests, simulate one invalid result file, one valid file missing an expected case, and one scored quality failure. Check that the first two are marked incomplete for different reasons and that the third is classified as blocked by the release rule.

Write your failure message for the person opening the pipeline after you log off. Prefer “required case RET31 unscored: judge timeout” to “DeepEval failed.” Include a case or manifest reference that lets the reviewer find the responsible step while keeping raw private inputs out of ordinary build logs.

Maintain role ownership: an evaluator outage goes to infrastructure or model operations; a verified regression goes to the application owner; a wrong baseline label goes to the test dataset reviewer.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Fast lane | Synthetic deterministic checks, no credentials |
| Integration lane | Versioned, authorized evaluations with bounded execution |
| Manifest | Planned IDs and relevant version/configuration facts |
| Normalization | Map observed outputs to explicit typed records |
| Missing | Incomplete, never a pass |
| Critical stop | Independent of judge score and aggregate |
| Release artifact | Coverage, failures, and reproducible setup |

[Open the assignment and quiz](Practice.md#lesson-5)

[Previous](4_DeepEval_Thresholds_and_Calibration.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../09_AI_Agent_Testing/1_Tool_Calling.md)
