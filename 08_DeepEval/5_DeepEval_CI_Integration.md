# Day 8 -- DeepEval for SDET 3 / GenAI Quality Engineer

## Lesson 5: DeepEval CI Integration

### Learning objectives

By the end of this lesson, you should be able to:

- Explain why one passing evaluation is not evidence that a whole release is safe.
- Organize fast local checks, approved model-based evaluations, and release decisions into separate stages.
- Match evaluation artifacts to a versioned case manifest before applying thresholds.
- Distinguish evaluator error, missing case, quality failure, and critical failure.
- Write and test an offline CI gate that does not silently treat missing data as a pass.

**Prerequisites:** Day 8 metrics, test cases, datasets, and threshold calibration. **Tools:** Python 3.10+ for all required exercises. No provider, real credentials, or deployment is needed. The optional DeepEval command illustrates integration; the verified labs consume normalized synthetic results.

------------------------------------------------------------------------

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

```python
expected = {"last-day", "day-31", "clarify", "no-action"}
scored = {"last-day": True, "day-31": True}

print(f"Among scored: {sum(scored.values())}/{len(scored)}")
print(f"Against manifest: {sum(scored.values())}/{len(expected)}")
print("Missing:", sorted(expected - scored.keys()))
```

Expected:

```text
Among scored: 2/2
Against manifest: 2/4
Missing: ['clarify', 'no-action']
```

Both fractions answer real questions. Only one describes coverage of required evidence. If your team wants release conversations without metric confusion, show both, then label the gate outcome explicitly.

------------------------------------------------------------------------

## 2. Separate pipeline stages before wiring commands

### Stage A: fast deterministic checks

Run these locally or on every pull request. Examples: output JSON parses, a mandatory decision label is present, citation identifiers are known fixture IDs, the dataset has unique case IDs, and a missing attempt cannot enter the passing count. Use synthetic recorded outputs and no provider credential. These checks test parts of your application and suite, not the behavior of a live model.

### Stage B: controlled model-based evaluations

An approved evaluation job can generate responses and optionally ask a judge to score them. Define the case set, model/revision, prompt, dataset, evaluator settings, execution budget, and expected metric configuration before running. The final test environment must have permission to use its provider and data. Credentials, quota, and real customer transcripts are outside this lesson. If a provider or evaluation service cannot complete the required calls, output explicit incomplete records and an actionable summary.

### Stage C: a policy decision based on artifacts

A gate consumes normalized results with stable case IDs. It looks for missing evidence, enforces critical invariants, and checks approved thresholds by case or slice. It does not scrape a terminal success line and assume the right configuration was loaded. A valid gate should be tested independently from the model and the judge.

### Where DeepEval fits

DeepEval's [CI/CD documentation](https://deepeval.com/docs/evaluation-unit-testing-in-ci-cd) describes using its test runner with cases and metrics, including the `deepeval test run` command. In a configured sandbox, a team might run `deepeval test run test_returns_eval.py` for that stage. This lesson does not call it, and does not assume it emits the teaching artifact shape below. Build an explicit adapter that maps the results from the **pinned** version and chosen reporting path to your own records; verify that adapter with fixtures for pass, fail, and evaluator error. Programmatic use, test exit codes, and output fields depend on which path and version you choose, so check the primary documentation and package version rather than guessing from a console screenshot.

### Pause and predict

If the deterministic checks pass but the remote evaluation times out, can you mark the overall release safe? Only if the approved release rules do not require that remote evidence. Otherwise the result remains incomplete. Document which jobs are advisory and which are required instead of quietly weakening the gate on failure.

------------------------------------------------------------------------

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

Put evidence that is constant for the run in a run manifest rather than guessing from the results: run ID and build revision, case dataset and digest, expected case IDs, prompt and model revision, provider configuration if used, evaluator name and rubric, thresholds, and overall result state. Avoid sending or storing secret values or private payloads in CI artifacts. Use approved fixture text and redact evidence before publishing, even when the failure message comes from an evaluator.

------------------------------------------------------------------------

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

Expected:

```text
both valid -> ('pass', [], [])
missing B -> ('incomplete', [], ['missing B'])
quality drop -> ('blocked', ['B: score below threshold'], [])
serious and incomplete -> ('blocked', ['A: critical violation'], ['missing B'])
```

The last row illustrates precedence: preserve the known critical failure even when another case is missing. The gate does not call the run clean, and it does not lose the fact that coverage was incomplete. `type(score) in (int,float)` rejects Boolean values, which Python otherwise treats as integers. The numeric range check also rejects nonfinite values that do not fall inside the inclusive interval. This lab assumes each row reaches the gate as a dictionary; validate normalization at the adapter boundary separately. It also treats every listed case as required. Production systems may have thresholds per slice and different outcomes for advisory evidence; make the rules explicit rather than changing them after seeing an inconvenient score.

### A five-step pipeline checklist

1. Validate the dataset manifest and expected IDs before scheduling calls.
2. Run deterministic checks and simulate both quality-fail and evaluator-error fixtures.
3. Run the authorized evaluation with versioned artifacts and bounded time.
4. Verify expected case coverage, normalize results, and apply stop conditions.
5. Publish the conclusion and enough redacted detail to reproduce it: counts, case IDs, rule versions and failed categories.

**Failure diagnosis:** If yesterday's scores and today's scores differ, first compare the stored configuration and evidence. Different judged inputs, provider versions, rubric revisions, or selected cases can move the average even when the application didn't change. Re-run a frozen fixture to isolate the adapter. Preserve actual clock time and incomplete cases rather than retrying selectively and reporting only the best attempt.

### Test the failure policy itself

Report artifacts and CI exit status are complementary. A job may upload an artifact even after a test process exits nonzero, and that is useful for investigation. The artifact having arrived does not make the test process successful. Conversely a job that exits without expected result files has not provided evidence. In your wrapper tests, simulate one invalid result file, one valid file missing an expected case, and one scored quality failure. Check that the first two are marked incomplete for different reasons and that the third is classified as blocked by the release rule.

Write your failure message for the person opening the pipeline after you log off. Prefer “required case RET31 unscored: judge timeout” to “DeepEval failed.” Include a case or manifest reference that lets the reviewer find the responsible step while keeping raw private inputs out of ordinary build logs. Maintain role ownership: an evaluator outage goes to infrastructure or model operations; a verified regression goes to the application owner; a wrong baseline label goes to the test dataset reviewer.

------------------------------------------------------------------------

## 5. Practical exercise: create a gate you can trust

Create `gate.py` and `test_gate.py`. Work only with fixture dictionaries. Design a manifest with six stable cases across at least three categories: an inclusive day-30 decision, a missing-facts clarification, and a read-only refusal to claim a completed external action.

### Starter template

```python
def check_manifest(expected_ids, records):
    # TODO: report missing, unexpected, and duplicate case IDs.
    raise NotImplementedError


def normalize_mock_run(raw_records):
    # TODO: transform a synthetic completed or failed evaluation into typed records.
    # Keep evaluator timeouts distinct from scored failures.
    raise NotImplementedError


def evaluate_release(expected_ids, normalized):
    # TODO: write the case quality and hard-stop rules.
    # Preserve critical evidence even if some other cases are incomplete.
    raise NotImplementedError
```

### Expected behavior

- A complete qualifying set passes.
- Duplicate or missing evidence prevents a green result.
- Numeric `0.0` is a valid score but fails if below the threshold; `None` is missing evidence, not zero.
- A Boolean or non-finite value is not an acceptable numeric score.
- A high judge score cannot override a verified critical issue or deterministic contract mismatch.
- A critical issue plus a timeout shows **both** supporting reasons in the report.
- Keep independent expected IDs even when the evaluator returns only the successful case records.

Submit the two Python files, test results, and a one-page pipeline sketch showing where you would put the fast and approved integration lanes. Include a short explanation for one threshold that you would calibrate on held-out examples. Do not call a live model or require an API key for this submission.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. Two of four cases ran, both passing. Is the required suite green?**  
A. No; two required cases remain unresolved · B. Always green · C. Only count successful rows · D. Treat missing as product bugs

**Q2. Where should deterministic payload checks run?**  
A. Only in production · B. In a fast local/PR lane using fixtures · C. After an evaluator timeout · D. Only by an LLM judge

**Q3. Which is strongest proof of the run's identity?**  
A. One console line · B. Screenshot of total score · C. Manifest and versioned outputs linked by stable IDs · D. Elapsed time alone

**Q4. A timeout supplies no score. How should you represent it?**  
A. 1.0 · B. 0.0 without explanation · C. Remove it from expected IDs · D. Incomplete, with the timeout recorded

**Q5. How should the gate handle an unsupported action claim at score 0.98?**  
A. Enforce the critical gate independently · B. Trust the average · C. Round the score · D. Ignore it if most cases pass

**Q6. Why pin the evaluator and dataset revision?**  
A. To prevent all sampling variability · B. To compare measured behavior under known assumptions · C. To no longer require tests · D. To hide timeouts

### Answer key

1. **A.** A subset's pass rate does not prove coverage of required cases.
2. **B.** Fast deterministic failures should not wait on a provider.
3. **C.** Stable IDs and versioned evidence make diagnosis and comparison possible.
4. **D.** Missing evidence differs from an evaluator measuring zero.
5. **A.** A high judge score is not an override for an explicit safety or product gate.
6. **B.** Pinning improves interpretability; it does not guarantee deterministic results.

### Conceptual interview questions

1. How would you design fast PR checks and a separately authorized model evaluation job, and what does each prove?
2. The candidate scores higher, but 20% of expected outputs are missing. What would you report and why?
3. What is your approach when the CI evaluator disagrees with an independent business assertion on a consequential case?

------------------------------------------------------------------------

## 7. Lesson 5 pass criteria

- [ ] Explain fast, integration, and gate stages without confusing their evidence.
- [ ] Show your gate rejecting missing and duplicate records.
- [ ] Demonstrate a critical stop alongside incomplete evidence.
- [ ] Submit the offline tests and pipeline sketch.
- [ ] Score at least **5/6** and explain the three conceptual prompts.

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

**End of Lesson 5 -- DeepEval CI Integration for SDET.**

