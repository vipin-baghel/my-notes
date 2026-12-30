# 4. Experiments and paired comparisons

[Previous](3_LangSmith_Datasets.md) · [Day 11 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_LangSmith_Evaluations.md)

## Both versions pass 75% of cases. What changed for users?

A **baseline** is the version you compare against. A **candidate** is the proposed change. In a paired comparison, match old and new results for the same case before calculating totals. A fix and a new failure can cancel each other in an average.

| What you observe | How to interpret it |
|---|---|
| Both versions pass a deadline case | No regression on that example. |
| A verbose reply becomes concise | Record an improvement for the writing requirement. |
| A previously correct final-sale refusal becomes an approval | Record a regression in eligibility. This exercise treats it as a blocker. |

**Try it yourself**

The new version is missing one case but has a duplicate of another. Both files have four rows. Is the comparison complete?

**Check your reasoning**

No. Match required IDs and attempt numbers. Equal row counts cannot establish that the same cases ran.

### A sample interview answer

> I run both versions on a fixed dataset with the same evaluation criteria. I check coverage first, then list improvements, regressions and unchanged failures by risk. I would hold this change because the new eligibility failure outweighs the wording improvement.

---

## Worked examples

Work through the four rows before reading the code. In the second lab, remove one required result and observe why a report should not declare a winner.

**Prerequisites:** Python dictionaries, lists and sets; Day 11 dataset snapshots; basic evaluation labels.

**Setup:** Python 3.10+ and an empty practice folder. The primary examples are local replays from entirely fictional Returns Desk fixtures. No model, LangSmith account, or network access is needed.

## 1. Start with a QA review: both versions score 75%

A team proposes a clearer Returns Desk prompt. The current prompt gets three of four cases right. The new one also gets three of four. Does “no change in score” mean the user experience is unchanged?

| Case | Risk | Baseline | Candidate |
|---|---|---|---|
| Final-sale refusal | Critical | pass | fail |
| Day-30 boundary | Critical | pass | pass |
| Unknown fee | Ordinary | pass | pass |
| Overlong reply | Ordinary | fail | pass |

The baseline did not write concise copy, but it protected the final-sale rule. The candidate fixed the copy and broke the rule. Those changes cancel numerically, not operationally. The priority in this fictional release is to protect eligibility policy; one critical failure holds the candidate even if the aggregate looks unchanged.

A **dataset** is the case collection: exact inputs, optional reviewed references and labels such as slice. An **experiment** evaluates one target against a defined set of examples with named grader settings and captures its observed behavior.

A **run** is one recorded execution or unit within that evidence. An evaluation result or feedback describes what a grader observed; it is not automatically a new, independently verified output from the app.

Think of an experiment as a test cycle with a fixed case pack, fixed scoreboard rules and an identified build. The experiment page helps navigate its runs and compare changed cases. Your release policy still determines which changes are acceptable.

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

Each comparison is **on the same case**. A regression is baseline pass to candidate fail. Candidate failures include both new regressions and unchanged failures; both can matter to the release.

In this lab the hard gate requires every critical case to pass, even one the baseline also failed. In another organization the rule might explicitly track preexisting risk and owners, but it must be established before the comparison.

Pairing is not the same as a significance test. A single improvement and regression on four cases are actionable examples, not an estimate of production effect. Keep slice counts, inspect example-level changes, and avoid interpreting two percentage points as meaningful when a tiny slice makes it one case.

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

A dictionary conversion belongs **after** the completeness check. If you converted rows straight away, a duplicate ID could silently erase an earlier failed or unscored observation.

Multiple issue lists may contain the same ID; add **unique IDs** rather than summing overlapping counts if you need an impacted-case total. `review` is a useful holding label, not an approval to ship; operational gates such as latency and cost may still be outstanding.

### Repetitions and slices

If one case runs five times, report one case and five attempts. Use `(case_id, trial_index)` to distinguish planned attempts from duplicate rows.

Choose the repeat count before running. Report case families separately because closely related questions may fail for the same reason.

Inspect meaningful slices: final sale, ambiguous facts, ordinary clarity, long inputs or locale, when relevant. Keep latency and cost on the same scoped workload and measurement definition; a higher pass count cannot waive a previously declared critical gate. A useful result says “the changed prompt regressed case F; here is the trace”; it doesn't bury that fact behind an average.

## 5. Map the lab to LangSmith without running a hosted experiment

In an approved synthetic workspace, the SDK evaluation flow supplies a callable target, an explicit dataset or collection of examples, and evaluator functions. Metadata and experiment naming help distinguish baseline and candidate. The published Python guide shows `Client.evaluate(target, data=..., evaluators=[...], experiment_prefix=..., metadata=...)`. This invocation may create experiment runs and send their inputs and outputs to the configured service; it is **not** part of this lab. A friendly dataset name or experiment prefix is not a version pin: document the selected snapshot/examples and metadata explicitly. [Official SDK evaluation guide](https://docs.langchain.com/langsmith/evaluate-llm-application) · [Official dataset management guide](https://docs.langchain.com/langsmith/manage-datasets)

For a code review, sketch the arguments you would pass, the dataset snapshot policy, and the privacy/checking steps you would require. Use versioned examples and compare matched case rows in the experiment results. Pick a divergent test ID and inspect that result's app and evaluator evidence. An LLM judge's score is evidence about its rubric, not an independent observation of actual actions.

**Guided diagnosis:** With 45 of 50 cases complete, “45/45” is a survivor-only score. Show the planned denominator, five missing cases, and whether any are required for the release. If a candidate was evaluated by a different judge, freeze outputs and evaluate both under a common rubric before attributing the change to the app.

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

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_LangSmith_Datasets.md) · [Day 11 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_LangSmith_Evaluations.md)
