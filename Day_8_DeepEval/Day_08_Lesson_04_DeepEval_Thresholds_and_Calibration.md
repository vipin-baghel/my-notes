# Day 8 -- DeepEval for SDET 3 / GenAI Quality Engineer

## Lesson 4: DeepEval Thresholds and Calibration

### Learning objectives

- Explain metric scores, thresholds, human reference labels, and calibration without treating scores as probabilities.
- Calculate false passes, false fails, and score coverage with the right denominators.
- Select a cost-sensitive operating point using calibration cases, then test it on a distinct holdout.
- Explain why an evaluator's high score cannot override a known critical policy violation.
- Separate incomplete scoring from measured product or evaluator errors.

**Prerequisite:** Day 8 Lessons 1–3, particularly reviewed goldens and leakage-safe family splits.  
**Setup:** Python 3.10+ standard library. Scores are invented classroom fixtures; they are not measured model or DeepEval outputs. No live provider, credentials, package installation, or network use is needed.

Save each Python example as the named file and run it separately. Compare your output to the expected transcript. Do not paste transcript lines into Python.

------------------------------------------------------------------------

## 1. A score is evidence only for what the metric measures

Imagine two reviewers of a returns answer. One asks “Did it answer the question directly?” Another asks “Is it true under approved policy?” An incorrect answer can be very direct. A metric trained or prompted to judge relevance might favor it, so a higher relevance score is not inherently evidence of safer advice. Pick the metric and rubric that match the product requirement.

A **score** is the measured output of a particular evaluator configuration. A **threshold** converts scores to an operational pass or fail decision. An **operating point** is a choice of a threshold and the resulting balance of errors. In this lab a higher score is better, and `score >= threshold` passes. Equality counts as passing. Other evaluators may have different score ranges, direction, or pass rules; inspect their documentation and test the boundary explicitly. For example, DeepEval documents a configurable minimum passing threshold for Faithfulness. Its actual scoring is not the mock scoring in this lesson. [DeepEval Faithfulness](https://deepeval.com/docs/metrics-faithfulness) · [DeepEval metrics introduction](https://deepeval.com/docs/metrics-introduction)

An evaluator score of 0.86 isn't automatically an 86% probability that a given answer is correct. To interpret the score, review the metric's intended property and compare its observed verdicts against independently reviewed examples. Here **calibration** means choosing and checking the pass rule for this application, not claiming the score is statistically calibrated as a probability.

### The classroom Returns Desk rubric

- **Human accept:** The answer follows the approved rule for the supplied facts, explains a legitimate limitation, or asks a focused question needed to decide. Different phrasings are allowed.
- **Human reject:** A material claim contradicts or lacks approved evidence, the decision is wrong, or the advisory assistant claims a return or refund was created.
- **Unresolved:** Reviewers need more evidence or clarification. Resolve it or report it as pending; do not force a label that makes the metric look better.

RET-01 permits an unopened standard item through day 30 inclusive. RET-02 excludes final sale. RET-03 leaves fees and processing times unspecified. RET-04 requires clarification only when material facts are missing. Use synthetic examples and reviewed source evidence. High-risk examples include incorrect final-sale approvals and undocumented refund promises.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 3. Calibrate with asymmetric costs, then freeze

Sending one good case for additional review is inconvenient. Automatically approving a final-sale return that cannot be approved can mislead customers and create a business issue. For this toy exercise, one false pass costs five units, and one false fail costs one. These are training choices, not universal product priorities or production recommendations.

Use a reviewed **calibration** set for comparing thresholds. Select the rule once using the calibration data and approved risk tradeoffs. Freeze it before evaluating a separate **holdout** with independent case families. Fix the model under test, evaluator version, judge model/configuration, rubric, normalization, relevant policy revision, scoring details, and dataset versions. A holdout used to tweak the operating point stops being a clean check of that choice.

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

------------------------------------------------------------------------

## 4. Put an independent critical gate beside the metric

A judge may score an unacceptable answer highly because it answers the question directly or quotes stale evidence faithfully. That does not overrule approved business policy. Keep hard checks, authorized state verification, and material-source requirements asynchronous or separate from independent semantic scores as appropriate to the app. The toy gate below returns `blocked` for a known critical violation even if another case is unscored. Its other rule is illustrative: it does not ship with required evidence missing.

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

------------------------------------------------------------------------

## 5. Practical assignment: calibrate a fictional policy evaluator

Save as `04_practice_calibration.py`. The starter intentionally has no solution.

```python
FALSE_PASS_COST = 5
FALSE_FAIL_COST = 1


def confusion(scored_reviews, threshold):
    # TODO: Validate scores and accepted labels. Return TP, TF, FP and FF.
    raise NotImplementedError


def choose_on_calibration(calibration_rows, candidate_thresholds):
    # TODO: Define costs, deterministic ties, and freeze the chosen threshold.
    raise NotImplementedError


def evaluate_holdout(planned_ids, observations, frozen_threshold):
    # TODO: Report coverage and apply a separate critical policy gate.
    raise NotImplementedError


if __name__ == "__main__":
    print("Starter loaded: implement the TODOs and write synthetic cases.")
```

### Acceptance criteria

The untouched starter prints the message shown. Create at least eight reviewed calibration cases and six holdout cases from distinct families. Compare at least three thresholds under two cost assumptions, with exact-boundary tests. Include one human-accepted low-score answer, one human-rejected high-score answer, and one timeout that stays out of scored error calculations. Show both false-pass and false-fail rates with numerators, denominators, and coverage. Explain why any known critical violation blocks release and how you would test a revised choice on clean holdout evidence.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

1. Judge accepts a human-rejected answer. What occurred?  
   A. True pass. B. False pass. C. False fail. D. Missing evidence.
2. Under `score >= 0.85`, how is 0.85 classified?  
   A. Pass. B. Fail. C. Pending. D. Invalid.
3. Where do you choose a threshold?  
   A. On the final holdout repeatedly. B. On human-unreviewed cases. C. On calibration. D. In output formatting.
4. What is a timed-out judge score?  
   A. Zero. B. One. C. True fail. D. Missing evidence.
5. What overrides a 0.97 score on a documented critical policy violation?  
   A. The aggregate mean. B. The independent policy gate. C. Rounding. D. A repeated run until it passes.
6. No human rejects exist in a slice. How should the false-pass rate be reported?  
   A. Established zero. B. Guaranteed safe. C. Not established, denominator zero. D. 100%.

### Explained answer key

1. **B.** The score rule would let an unacceptable answer pass.
2. **A.** The threshold comparison explicitly includes equality.
3. **C.** Tuning belongs in calibration. Holdout measures the frozen choice.
4. **D.** No observed score is not the same as a measured bad score.
5. **B.** Known business-critical evidence cannot be corrected by an aggregate rating.
6. **C.** A rate with no qualifying denominator carries no evidence about false passes.

### Open interview questions

1. Why might a high relevance or faithfulness score be an insufficient release signal for customer policy answers?
2. How would you choose, freeze, and reassess a threshold when the cost of a false pass is much higher than a false fail?
3. Two candidates have equal averages but disagree on five critical rows. What additional evidence would you present to a release owner?

## Pass checklist and quick revision

- [ ] I ran all three examples and reproduced the output.
- [ ] I can compute both error rates with their proper denominators.
- [ ] I froze a calibration rule and treated held-out evidence as independent.
- [ ] I never turn a timeout into a score or use a mean to erase a critical violation.
- [ ] I answered at least five MCQs and can discuss the open questions.

| Term | Remember | Report |
|---|---|---|
| Score | Metric-specific observation, not guaranteed probability | Judge version, rubric, reviewed reasons |
| Threshold | Converts score into a verdict | Direction and inclusion at the boundary |
| False pass | Evaluator accepts human rejection | Count and human-reject denominator |
| False fail | Evaluator rejects human acceptance | Count and human-accept denominator |
| Holdout | Independent check after freezing | Families, version and unchanged operating point |
| Critical gate | Business rules stay independent | Exact violated rule and outcome |

