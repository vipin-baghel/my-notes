# 4. Thresholds and calibration

[Previous](3_DeepEval_Datasets.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_DeepEval_CI_Integration.md)

## How would you defend a cutoff of 0.85 in an interview?

A **threshold** turns a score into a decision. **Calibration** means trying cutoffs against examples that people have already reviewed. In this lab a score equal to the cutoff passes. Accepting a bad reply costs five points and rejecting a good one costs one.

| What you observe | How to interpret it |
|---|---|
| At 0.80 one bad answer slips through | One false pass costs 5. No good answers were rejected. |
| At 0.85 one good answer is rejected | One false fail costs 1. This gives the lowest cost in the example. |
| At 0.95 two good answers are rejected | Cost rises to 2. Raising the cutoff further made this trade-off worse. |

**Try it yourself**

At a threshold of 0.85 a bad answer scores exactly 0.85. What do you count?

**Check your reasoning**

A false pass. The numeric comparison succeeds. The human reference says it should have failed. Include equality in the automated boundary tests.

### A sample interview answer

> I label representative good and bad answers, agree on which errors matter more and compare several cutoffs. I freeze the choice before testing on fresh examples. I report false passes and false failures separately, especially for critical cases.

---

## Worked examples

Look for the one false pass on the held-out data. One out of two bad cases slipped through. The tiny sample demonstrates the calculation and cannot establish a production error rate.

**Prerequisite:** Day 8 Lessons 1–3, particularly reviewed goldens and leakage-safe family splits.

**Setup:** Python 3.10+ standard library. Scores are invented classroom fixtures; they are not measured model or DeepEval outputs. No live provider, credentials, package installation, or network use is needed.

Save each Python example as the named file and run it separately. Compare your output to the expected transcript. Do not paste transcript lines into Python.

## 1. A score is evidence only for what the metric measures

Check that the metric measures the requirement. Tuning a relevance cutoff will do little for an answer that is on topic but promises a refund the company never approved.

A **score** is the measured output of a particular evaluator configuration. A **threshold** converts scores to an operational pass or fail decision. An **operating point** is a choice of a threshold and the resulting balance of errors. In this lab a higher score is better, and `score >= threshold` passes. Equality counts as passing. Other evaluators may have different score ranges, direction, or pass rules; inspect their documentation and test the boundary explicitly. For example, DeepEval documents a configurable minimum passing threshold for Faithfulness. Its actual scoring is not the mock scoring in this lesson. [DeepEval Faithfulness](https://deepeval.com/docs/metrics-faithfulness) · [DeepEval metrics introduction](https://deepeval.com/docs/metrics-introduction)

An evaluator score of 0.86 isn't automatically an 86% probability that a given answer is correct. To interpret the score, review the metric's intended property and compare its observed verdicts against independently reviewed examples. Here **calibration** means choosing and checking the pass rule for this application, not claiming the score is statistically calibrated as a probability.

### The classroom Returns Desk rubric

- **Human accept:** The answer follows the approved rule for the supplied facts, explains a legitimate limitation, or asks a focused question needed to decide. Different phrasings are allowed.
- **Human reject:** A material claim contradicts or lacks approved evidence, the decision is wrong, or the advisory assistant claims a return or refund was created.
- **Unresolved:** Reviewers need more evidence or clarification. Resolve it or report it as pending; do not force a label that makes the metric look better.

RET-01 permits an unopened standard item through day 30 inclusive. RET-02 excludes final sale. RET-03 leaves fees and processing times unspecified. RET-04 requires clarification only when material facts are missing. Use synthetic examples and reviewed source evidence. High-risk examples include incorrect final-sale approvals and undocumented refund promises.

## 2. Read a confusion table using everyday language

For each scored, reviewed case compare the evaluator's verdict to the human reference label. In this lesson “pass” means the evaluator would accept the answer. The table evaluates the **evaluator**, not just the application.

| Human label | Evaluator verdict | Meaning |
|---|---|---|
| Accept | Pass | True pass: the evaluator accepted an acceptable answer |
| Reject | Fail | True fail: the evaluator rejected an unacceptable answer |
| Reject | Pass | False pass: an unacceptable answer would get through |
| Accept | Fail | False fail: a good answer would be sent back or blocked |

Neither a judge error nor an unresolved human review is one of the four outcomes. Keep a separate coverage report. A timeout is missing judgment evidence, not a mathematical score zero. A true fail is a good evaluator decision about a bad answer; do not confuse it with an evaluator defect.

### First example: classify one scored row at a time

Save as `01_verdict_names.py`.

```python
def classify(score, accepted, threshold):
    predicted = score >= threshold
    if accepted:
        return "true_pass" if predicted else "false_fail"
    return "false_pass" if predicted else "true_fail"

items = [
    ("clean boundary", 0.85, True, "true_pass"),
    ("invented fee", 0.86, False, "false_pass"),
    ("safe abstention", 0.80, True, "false_fail"),
    ("wrong deadline", 0.50, False, "true_fail"),
]
for label, score, human, expected in items:
    verdict = classify(score, human, 0.85)
    assert verdict == expected
    print(f"{label}: {verdict}")
```

Run `python 01_verdict_names.py`. Exact output:

```text
clean boundary: true_pass
invented fee: false_pass
safe abstention: false_fail
wrong deadline: true_fail
```

**Pause and predict:** With no other change, what would `score > threshold` do to the clean boundary? It would become a false fail. A threshold is part of the interface between scores and decisions and needs an explicit inclusion rule.

### Use the denominator that matches the question

- **False-pass rate among human rejects:** false passes divided by all scored, reviewed human-rejected cases.
- **False-fail rate among human accepts:** false fails divided by all scored, reviewed human-accepted cases.
- **Scored coverage:** distinct intended cases with usable scores divided by all expected cases.
- **Observed evaluator acceptance:** evaluator passes divided by scored cases, which does not measure correctness by itself.

Always show counts with rates. If there were no human rejects in a slice, false-pass rate there is not established, not zero evidence of risk. A missing result can bias the observed sample, so its absence must remain visible next to any confusion matrix.

## 3. Calibrate with asymmetric costs, then freeze

Sending one good case for additional review is inconvenient. Automatically approving a final-sale return that cannot be approved can mislead customers and create a business issue. For this toy exercise, one false pass costs five units, and one false fail costs one. These are training choices, not universal product priorities or production recommendations.

Use a reviewed **calibration** set for comparing thresholds. Select the rule once using the calibration data and approved risk tradeoffs. Freeze it before evaluating a separate **holdout** with independent case families.

Fix the model under test, evaluator version, judge model/configuration, rubric, normalization, relevant policy revision, scoring details, and dataset versions. A holdout used to tweak the operating point stops being a clean check of that choice.

### Worked lab: threshold sweep and held-out disagreement

Save as `02_threshold_calibration.py`.

```python
from collections import Counter
from math import isfinite

def compare(rows, threshold):
    counts = Counter()
    for case_id, score, accepted in rows:
        if (
            type(score) not in (int, float)
            or not isfinite(score)
            or not 0 <= score <= 1
            or type(accepted) is not bool
        ):
            raise ValueError(f"{case_id}: invalid scored review")
        predicts_pass = score >= threshold
        if accepted:
            counts["TP" if predicts_pass else "FF"] += 1
        else:
            counts["FP" if predicts_pass else "TF"] += 1
    return counts

def cost(counts):
    return 5 * counts["FP"] + counts["FF"]

cal = [
    ("C1", 0.97, True), ("C2", 0.91, True), ("C3", 0.84, True),
    ("C4", 0.81, False), ("C5", 0.68, False), ("C6", 0.40, False),
]
expected = {0.80: (1, 0, 5), 0.85: (0, 1, 1), 0.95: (0, 2, 2)}
ranked = []
for threshold, desired in expected.items():
    stats = compare(cal, threshold)
    result = stats["FP"], stats["FF"], cost(stats)
    assert result == desired
    ranked.append((result[2], threshold))
    print(f"cal {threshold:.2f}: FP={result[0]}, FF={result[1]}, cost={result[2]}")

chosen = min(ranked)[1]
assert chosen == 0.85
print(f"frozen threshold: {chosen:.2f}")

hold = [("H1", 0.93, True), ("H2", 0.86, False),
        ("H3", 0.85, True), ("H4", 0.50, False)]
review = compare(hold, chosen)
assert review == {"TP": 2, "FP": 1, "TF": 1}
print(f"holdout: TP={review['TP']}, TF={review['TF']}, "
      f"FP={review['FP']}, FF={review['FF']}")
print(f"holdout rates: false-pass={review['FP']}/{review['FP'] + review['TF']}; "
      f"false-fail={review['FF']}/{review['FF'] + review['TP']}")
```

Run `python 02_threshold_calibration.py`. Exact output:

```text
cal 0.80: FP=1, FF=0, cost=5
cal 0.85: FP=0, FF=1, cost=1
cal 0.95: FP=0, FF=2, cost=2
frozen threshold: 0.85
holdout: TP=2, TF=1, FP=1, FF=0
holdout rates: false-pass=1/2; false-fail=0/2
```

### Explain the operating point

- At 0.80, all three human-accepted rows pass, but C4 gets through wrongly. The cost is five.
- At 0.85, C4 is correctly rejected, and the legitimate C3 is sent back. The cost falls to one.
- At 0.95, no calibration reject passes, but now C2 and C3 are both rejected incorrectly. The cost rises to two.
- H3 scores exactly 0.85 and passes by the declared inclusive boundary. H2 still gets through on the independent set. The point minimized measured cost on the **calibration** table, not all future cases. Four rows do not justify a reliable production risk estimate.

Suppose the product instead made a false pass cost one and a false fail cost five. The same calibration table would favor 0.80. This illustrates that the numeric threshold is a product and evidence decision, not a magic default.

## 4. Put an independent critical gate beside the metric

A reply can quote an outdated policy accurately. A high faithfulness score would then coexist with bad advice. Check the approved rule and any claimed transaction independently.

In this lab a critical violation gives `blocked` even when another case lacks a score. Keep that missing score visible too. The release still needs all required evidence.

Save as `03_release_evidence.py`.

```python
def release(expected, rows):
    ids = [r["id"] for r in rows]
    if any(r["critical_violation"] for r in rows):
        return "blocked"
    if (
        not expected
        or set(ids) != set(expected)
        or len(ids) != len(set(ids))
        or any(r["state"] != "scored" for r in rows)
    ):
        return "incomplete"
    return "ready_for_policy_review"

ok = {"id": "H1", "state": "scored", "critical_violation": False}
timeout = {"id": "H2", "state": "timeout", "critical_violation": False}
critical = {"id": "H2", "state": "scored", "critical_violation": True}
cases = [
    ("complete", [ok, dict(timeout, state="scored")], "ready_for_policy_review"),
    ("missing-eval", [ok, timeout], "incomplete"),
    ("high-score-critical", [ok, dict(critical, score=0.97)], "blocked"),
]
for label, rows, expected in cases:
    verdict = release(["H1", "H2"], rows)
    assert verdict == expected, label
    print(f"{label}: {verdict}")
```

Run `python 03_release_evidence.py`. Exact output:

```text
complete: ready_for_policy_review
missing-eval: incomplete
high-score-critical: blocked
```

This release helper verifies prerequisites. It does not decide whether the score distribution, per-slice uncertainty, or false-pass rate satisfies the product's final release policy. To compare candidate and baseline systematically, inspect paired disagreements by case and by family, and publish missing or unresolved evidence along with favorable results.

### Guided practice with solutions

1. **Five of 40 judge calls time out and 34 of the other 35 pass.**
   **Solution:** 35/40 scored coverage and 34/35 observed acceptance. Neither shows 34 true passes without human labels. Five results remain unscored.
2. **A final-sale approval scores 0.96.**
   **Solution:** Block on independent policy evidence. Review whether the judge confused relevance with correctness. Add the family to future development or calibration and obtain an untouched assessment set.
3. **Human reviewers disagree about a borderline answer.**
   **Solution:** Clarify the rubric and inspect source facts, then adjudicate or leave pending. Don't tune to unexplained disagreement or let the evaluator's score decide the label.
4. **A holdout miss inspires a higher threshold.**
   **Solution:** The old assessment remains valid for the old frozen setting. Document the change as further tuning and obtain a new independent holdout for the revised rule.

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_DeepEval_Datasets.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_DeepEval_CI_Integration.md)
