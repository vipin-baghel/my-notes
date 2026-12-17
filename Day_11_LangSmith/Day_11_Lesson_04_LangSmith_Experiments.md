# Day 11 -- LangSmith for SDET 3 / GenAI Quality Engineer

## Lesson 4: Experiments and Paired Regression Comparisons

### Learning objectives

By the end of this lesson, you should be able to:

- Explain the difference between a dataset, an experiment, and an individual run.
- Freeze the right variables when comparing a baseline and a candidate.
- Pair results by case identity and reject missing, duplicate or incomparable evidence.
- Explain why equal pass rates can hide opposite behavior and a release blocker.
- Turn experiment results into an actionable release recommendation with limitations.

**Prerequisites:** Python dictionaries, lists and sets; Day 11 dataset snapshots; basic evaluation labels.  
**Setup:** Python 3.10+ and an empty practice folder. The primary examples are local replays from entirely fictional Returns Desk fixtures. No model, LangSmith account, or network access is needed.

------------------------------------------------------------------------

## 1. Start with a QA review: both versions score 75%

A team proposes a clearer Returns Desk prompt. The current prompt gets three of four cases right. The new one also gets three of four. Does “no change in score” mean the user experience is unchanged?

| Case | Risk | Baseline | Candidate |
|---|---|---|---|
| Final-sale refusal | Critical | pass | fail |
| Day-30 boundary | Critical | pass | pass |
| Unknown fee | Ordinary | pass | pass |
| Overlong reply | Ordinary | fail | pass |

The baseline did not write concise copy, but it protected the final-sale rule. The candidate fixed the copy and broke the rule. Those changes cancel numerically, not operationally. The priority in this fictional release is to protect eligibility policy; one critical failure holds the candidate even if the aggregate looks unchanged.

A **dataset** is the case collection: exact inputs, optional reviewed references and labels such as slice. An **experiment** evaluates one target against a defined set of examples with named grader settings and captures its observed behavior. A **run** is one recorded execution or unit within that evidence. An evaluation result or feedback describes what a grader observed; it is not automatically a new, independently verified output from the app.

Think of an experiment as a test cycle with a fixed case pack, fixed scoreboard rules and an identified build. The experiment page helps navigate its runs and compare changed cases. Your release policy still determines which changes are acceptable.

------------------------------------------------------------------------

## 2. Set up a comparison you can defend

Write the QA hypothesis before opening scores. Example: “Revised prompt B improves clarity without regressing the final-sale and day-30 cases.” Change the target prompt revision; hold other relevant inputs constant. This does not prove every possible causal explanation; it makes the comparison useful for the question you asked.

| Freeze or record | Example | What goes wrong if ignored |
|---|---|---|
| Target scope | Whole synthetic returns answer pipeline | A generator-only candidate gets an unfair comparison against an end-to-end baseline |
| Dataset snapshot | Same IDs, inputs and reviewed references | An ID was reused with different age or eligibility |
| Supporting context | Same fictional policy version and retrieval fixture | A policy change is mistaken for a prompt improvement |
| Evaluator | Same rubric and grade thresholds | Judge drift changes labels without changed outputs |
| Runtime configuration | Controlled backend/model and settings | Changed sampling or runtime is attributed to prompt |
| Release decision rules | Required critical passes and acceptable operational trade-offs | Gate is adjusted after seeing a bad result |

Distinguish an experiment comparing application behavior from one comparing grader behavior. If you change the evaluator to judge more strictly, run both methods on a frozen collection of **the same** outputs and compare to independent review. Don't declare the app worse solely because a different ruler was used.

### Pause and predict

The baseline case says “standard item at day 30,” and someone edits the example to say “final-sale at day 30.” It retains case ID `D30`. Are the outcomes comparable? No. An ID links records only if the referenced example and expected behavior are actually the same. Keep the dataset snapshot or validate the underlying input/reference identity, not merely matching names.

------------------------------------------------------------------------

## 3. First local experiment: compare paired rows

Save as `experiment_01_pairs.py`. These are recorded fixture outcomes, not a simulated LLM or an observed vendor run.

```python
baseline = {"final-sale": True, "day30": True,
            "fee-unknown": True, "wordiness": False}
candidate = {"final-sale": False, "day30": True,
             "fee-unknown": True, "wordiness": True}
critical = {"final-sale", "day30"}


def change(before, after):
    if before and not after:
        return "regression"
    if not before and after:
        return "improvement"
    return "both pass" if before else "both fail"


for case, before in baseline.items():
    print(f"{case}: {change(before, candidate[case])}")
print(f"baseline: {sum(baseline.values())}/{len(baseline)}")
print(f"candidate: {sum(candidate.values())}/{len(candidate)}")
print("critical failures:",
      [case for case in baseline if case in critical and not candidate[case]])
```

Run `python experiment_01_pairs.py`. Expected:

```text
final-sale: regression
day30: both pass
fee-unknown: both pass
wordiness: improvement
baseline: 3/4
candidate: 3/4
critical failures: ['final-sale']
```

### Understand the pair

Each comparison is **on the same case**. A regression is baseline pass to candidate fail. Candidate failures include both new regressions and unchanged failures; both can matter to the release. In this lab the hard gate requires every critical case to pass, even one the baseline also failed. In another organization the rule might explicitly track preexisting risk and owners, but it must be established before the comparison.

Pairing is not the same as a significance test. A single improvement and regression on four cases are actionable examples, not an estimate of production effect. Keep slice counts, inspect example-level changes, and avoid interpreting two percentage points as meaningful when a tiny slice makes it one case.

------------------------------------------------------------------------

## 4. Refuse a false comparison when coverage is incomplete

First classify row identity, then compare. A missing outcome or evaluator error should not be encoded as a normal false grade if the truth is unknown. It also must not disappear into the denominator of completed successful records. Reserve distinct statuses for graded failure and no valid result. A duplicate is a separate data quality issue, not extra evidence for release.

Save as `experiment_02_coverage.py`.

```python
from collections import Counter


def inspect(expected_ids, records, snapshot):
    ids = Counter(row["id"] for row in records)
    expected = set(expected_ids)
    return {
        "missing": sorted(expected - ids.keys()),
        "extra": sorted(ids.keys() - expected),
        "duplicate": sorted(key for key, n in ids.items() if n > 1),
        "unscored": sorted({row["id"] for row in records
                            if type(row["passed"]) is not bool}),
        "wrong_snapshot": sorted({row["id"] for row in records
                                   if row["snapshot"] != snapshot}),
    }


def decision(expected_ids, baseline, candidate, critical, snapshot):
    left, right = inspect(expected_ids, baseline, snapshot), inspect(
        expected_ids, candidate, snapshot
    )
    if (not expected_ids or len(set(expected_ids)) != len(expected_ids)
            or not set(critical) <= set(expected_ids)):
        raise ValueError("manifest must be unique, nonempty and include critical cases")
    if any(left.values()) or any(right.values()):
        return "incomplete", left, right
    by_id = {row["id"]: row["passed"] for row in candidate}
    if any(not by_id[key] for key in critical):
        return "blocked", left, right
    return "review", left, right


manifest = ["S", "F", "W"]
def row(key, passed, snapshot="fixture-v2"):
    return {"id": key, "passed": passed, "snapshot": snapshot}

baseline = [row("S", True), row("F", True), row("W", False)]
complete = [row("S", True), row("F", False), row("W", True)]
incomplete = [row("S", True), row("W", None), row("W", True),
              row("EXTRA", True, "fixture-v1")]
status, _, _ = decision(manifest, baseline, complete, {"F"}, "fixture-v2")
print("complete candidate:", status)
status, _, details = decision(manifest, baseline, incomplete, {"F"}, "fixture-v2")
print("incomplete candidate:", status)
for key, value in details.items():
    print(f"{key}: {value}")
```

Run `python experiment_02_coverage.py`.

```text
complete candidate: blocked
incomplete candidate: incomplete
missing: ['F']
extra: ['EXTRA']
duplicate: ['W']
unscored: ['W']
wrong_snapshot: ['EXTRA']
```

A dictionary conversion belongs **after** the completeness check. If you converted rows straight away, a duplicate ID could silently erase an earlier failed or unscored observation. Multiple issue lists may contain the same ID; add **unique IDs** rather than summing overlapping counts if you need an impacted-case total. `review` is a useful holding label, not an approval to ship; operational gates such as latency and cost may still be outstanding.

### Repetitions and slices

For a stochastic target, decide in advance how many trials per case are needed and what variation you care about. Record `(case_id, trial_index)` as a key, collect independent app calls as planned, and distinguish repeat trials from accidental repeated report rows. Even if trials use separate requests, outputs for one template or case family can be related. Report trial and case-family denominators separately; don't multiply the apparent evidence by counting repetitions as unrelated cases.

Inspect meaningful slices: final sale, ambiguous facts, ordinary clarity, long inputs or locale, when relevant. Keep latency and cost on the same scoped workload and measurement definition; a higher pass count cannot waive a previously declared critical gate. A useful result says “the changed prompt regressed case F; here is the trace”; it doesn't bury that fact behind an average.

------------------------------------------------------------------------

## 5. Map the lab to LangSmith without running a hosted experiment

In an approved synthetic workspace, the SDK evaluation flow supplies a callable target, an explicit dataset or collection of examples, and evaluator functions. Metadata and experiment naming help distinguish baseline and candidate. The published Python guide shows `Client.evaluate(target, data=..., evaluators=[...], experiment_prefix=..., metadata=...)`. This invocation may create experiment runs and send their inputs and outputs to the configured service; it is **not** part of this lab. A friendly dataset name or experiment prefix is not a version pin: document the selected snapshot/examples and metadata explicitly. [Official SDK evaluation guide](https://docs.langchain.com/langsmith/evaluate-llm-application) · [Official dataset management guide](https://docs.langchain.com/langsmith/manage-datasets)

For a code review, sketch the arguments you would pass, the dataset snapshot policy, and the privacy/checking steps you would require. Use versioned examples and compare matched case rows in the experiment results. Pick a divergent test ID and inspect that result's app and evaluator evidence. An LLM judge's score is evidence about its rubric, not an independent observation of actual actions.

**Guided diagnosis:** With 45 of 50 cases complete, “45/45” is a survivor-only score. Show the planned denominator, five missing cases, and whether any are required for the release. If a candidate was evaluated by a different judge, freeze outputs and evaluate both under a common rubric before attributing the change to the app.


------------------------------------------------------------------------

## 6. Practical exercise: prepare a paired regression review

Write a local manifest for 12 fictional returns cases across at least three slices, with at least two named must-pass cases. Produce complete baseline and candidate snapshots first. Include an ordinary improvement, a critical regression, a shared failure, and cases that remain stable. Then produce incomplete and incomparable variants. Use no real service.

### Starter template

```python
def validate_rows(manifest, rows, snapshot):
    # TODO: reject missing/extra/duplicate/unscored/wrong-snapshot results.
    raise NotImplementedError


def paired_changes(manifest, baseline, candidate):
    # TODO: compare only verified matching pairs, by case.
    raise NotImplementedError


def release_report(manifest, paired, critical, slices):
    # TODO: give per-slice denominators, gate results and reasons.
    raise NotImplementedError


# TODO: define what counts as one repetition and which data stays fixed.
# TODO: assert that a missing critical case never clears the release gate.
```

### Expected behavior

- Use the **same approved inputs and references** for both configurations. State one deliberate difference and list important pinned settings.
- Report the four paired categories (both pass, both fail, improvement, regression). Show counts per planned slice, and never divide by only successful candidate rows.
- Show how the critical gate responds to both an observed failure and missing evidence. Hold for unresolved required evidence without calling it a verified functional defect.
- Detect a mismatched snapshot even when case IDs and row counts match. Detect duplicate results before constructing a lookup; in a repetition extension, treat `case × trial` as the key.
- Write a four-sentence QA release note with hypothesis, observed changes, decision and follow-up. Do not infer app improvements from changed grading. Explain what you would examine in the trace first.

### Worked interpretation, separate from your assessment

A baseline and a candidate each pass 3/4, and a colleague says “The candidate fixed our explanation.” That can be true for a specific routine case even while the candidate is blocked. Say which one improved, which one regressed, and the risk that drove the decision. If a follow-up patch fixes the critical case, rerun the defined dataset and regression slice under the pinned rubric. Don't silently remove the case because it was “unfair”; if the reference itself is wrong, version its correction and clearly separate the new experiment from the old one.

------------------------------------------------------------------------

## 7. Interview assessment

Try the quiz before reading the explanations, then explain your experimental decisions in your own words.

### Multiple-choice questions

**Q1. What is an experiment here?**  
A. A single log line. B. A target evaluated on a defined set of examples with settings and evaluator results. C. Any production conversation. D. Only an LLM judge's score.

**Q2. Two runs share a case ID but use different policy references. What should you do?**  
A. Compare them as equal. B. Average both. C. Flag them as incomparable until inputs/references match. D. Use whichever scores better.

**Q3. Baseline passes case F; candidate fails it. Which paired outcome is that?**  
A. Regression. B. Improvement. C. Both fail. D. Missing trace only.

**Q4. Candidate passes all scored rows but one critical case has no result. What is the appropriate disposition?**  
A. Ship on 100%. B. Label critical case as passed. C. Assume the case failed functionally. D. Hold incomplete required evidence.

**Q5. A new judge lowers scores on the exact same saved answers. What's the next control?**  
A. Rewrite the application immediately. B. Compare both judges on unchanged outputs with reviewed labels. C. Drop low results. D. Choose the more flattering judge.

**Q6. When can a tie hide an important difference?**  
A. Never. B. When the cases are perfectly identical in outcome. C. When an ordinary improvement offsets a critical regression. D. Only with more than 1,000 cases.

### Answer key

1. **B.** The experiment combines target runs, selected cases, evaluation and configuration evidence.
2. **C.** Shared ID identifies a row, not sameness of its content.
3. **A.** A baseline pass to candidate fail on the same case is a regression.
4. **D.** Missing is neither verified pass nor automatically a functional failure.
5. **B.** A controlled grader comparison isolates the ruler from the thing being measured.
6. **C.** Aggregate scores discard case identity and severity; paired outcomes reveal both.

### Conceptual interview questions

1. How would you defend a release hold when the candidate has the same average as the baseline? Name the data you would show before your recommendation.
2. You changed prompt, retrieval index and judge together. Design a controlled follow-up that isolates which change accounts for a result.
3. How would you compare three stochastic runs per test case without treating each phrasing and repeat as an independent customer population?

------------------------------------------------------------------------

## 8. Lesson 4 pass criteria

- [ ] Explain dataset, run and experiment precisely using the synthetic case.
- [ ] Freeze a meaningful baseline/candidate comparison and perform paired review.
- [ ] Catch unmatched, duplicate and unscored evidence before an aggregate.
- [ ] Document a must-pass decision and show slice denominators.
- [ ] Submit the 12-case local exercise and reproducible comparison output.
- [ ] Score **5/6** or higher and answer the three interview questions.

**Submit:** your manifest, fixture outcomes, grader report and release note. Save the exact grader decision rules for the next lesson, where you will test the evaluators themselves.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Snapshot | Freeze the example inputs and references |
| Baseline vs candidate | Change only what the hypothesis calls for |
| Paired result | Compare the same case and experimental scope |
| Coverage | Planned denominator, not just surviving successful rows |
| Critical gate | Required behavior cannot be averaged away |
| Repetitions | Track trial indices and related case families |
| Review | No blocker found yet is not a release approval |

**End of Lesson 4 -- LangSmith Experiments.**

