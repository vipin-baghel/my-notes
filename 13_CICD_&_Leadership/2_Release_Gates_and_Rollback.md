# Day 13 -- CI/CD and QA Leadership for SDET 3 / GenAI Quality Engineer

## Lesson 2: Release Gates, Evidence, and Rollback

### Learning objectives

By the end of this lesson, you should be able to:

- Separate hard critical failures, missing evidence, documented warnings, and passing results.
- Explain why a pooled average can hide a severe regression in a required slice.
- Evaluate comparable candidate/baseline data with explicit thresholds and denominators.
- Write a go, hold, or insufficient-evidence recommendation with a reason anyone can trace.
- Plan a rollback trigger and independent verification without deploying or changing anything.

**Prerequisite:** Day 13 Lesson 1 on CI evidence, and earlier lessons on fixture manifests and evaluation slices.  
**Setup:** Python 3.10+. Save each program under its shown name. Every case, version, and threshold below is fictional. No rollout, account, flag, permission, or service is touched. The rollback exercise computes a recommendation only.

------------------------------------------------------------------------

## 1. Would you approve a 99% passing release?

The returns assistant candidate passes 99 of its 100 scripted cases. In the remaining case, a customer corrects their order ID and the assistant still presents the old order's status. A manager asks whether 99% is good enough to release. You need to decide which kinds of failure can be averaged and which cannot.

A **release gate** is an explicit decision policy applied to evidence for a named candidate. A **hard blocker** is a verified failure that independently prevents release under that policy. A **quality threshold** is a numerical requirement with a defined numerator, denominator, slice, and comparison method. An **evidence gap** occurs when you don't have the required observations to make a positive decision. A **warning** is a documented nonblocking concern, with an owner and follow-up; it is not a way of rewriting failed evidence.

### Contrast one score and one hard case

Save as `01_one_critical.py`.

```python
results = ["pass"] * 99 + ["wrong_order"]
passed = sum(result == "pass" for result in results)
critical_failure = "wrong_order" in results

print(f"Overall: {passed}/{len(results)}")
print("Gate:", "BLOCK" if critical_failure else "review other criteria")
```

Run `python 01_one_critical.py`.

```text
Overall: 99/100
Gate: BLOCK
```

The overall fraction is numerically correct. The hard rule still blocks because the regression violates a requirement that cannot be traded for stronger low-risk results. Protect another invariant the same way: the assistant cannot claim a successful lookup when no verified response exists. A **documented exception** is a separate governance decision, with scope, owner, and expiry. It does not make a known failure a pass. Missing evidence isn't a pass either; treat it distinct from an observed failure so you know whether to fix the product or recover the required observations.

------------------------------------------------------------------------

## 2. A slice is something you might hide by averaging

Suppose 90 chat cases pass, but the voice slice passes only 5 of 10. The combined number is 95%. A gate using only 90% overall would pass, even though voice callers fail half the time. A **slice** is a named, meaningful subset, such as voice attempts in one language, or corrected-order chat workflows. Decide required slices before evaluating the run. Otherwise it's easy to omit the failing group after seeing it.

### Compute both pooled and sliced scores

Save as `02_pooled_vs_slice.py`.

```python
results = {"chat": (90, 90), "voice": (5, 10)}
total_passed = sum(passed for passed, _ in results.values())
total_cases = sum(count for _, count in results.values())
print(f"Pooled: {total_passed / total_cases:.0%}")
for name, (passed, count) in results.items():
    print(f"{name}: {passed}/{count} = {passed / count:.0%}")
```

Run `python 02_pooled_vs_slice.py`.

```text
Pooled: 95%
chat: 90/90 = 100%
voice: 5/10 = 50%
```

A pooled score weights each case once. It is not the average of the displayed slice percentages unless slice sizes are equal. In a gated release, compare explicitly at the required level. Likewise, near-threshold cases often need uncertainty analysis, evaluator calibration, or further human review, not repeated sampling until the dashboard turns green.

### Compare paired versions, not just equal-sized sets

Candidate and baseline should run against the same case IDs (and the same rubric, evaluation settings and comparable environment), so changes can be attributed rather than confounded by easier case selection. In an LLM system, record the prompt, model, retrieval/corpus and judge rubric versions needed to recreate the comparison. This does not mean everything stays identical: state the intended changed variable and freeze the other inputs you can control. A hard deterministic check remains useful even if an evaluator's response varies.

For this exercise only, the thresholds are **at least 30 paired cases per required slice**, **at least 90% candidate passes**, and **no more than a 3 percentage-point drop from baseline**. These are not industry standards. A real team picks criteria with evidence about user impact, measurement noise, and the cost of false releases or false blocks.

### Check the boundary, and the paired set

Save as `03_paired_threshold.py`. A set here contains IDs that passed, separate from the full list of IDs that were evaluated.

```python
from collections import Counter
from fractions import Fraction


def check_slice(baseline_ids, candidate_ids, baseline_pass, candidate_pass):
    if Counter(baseline_ids) != Counter(candidate_ids):
        return "INCONCLUSIVE: different case IDs"
    if len(set(baseline_ids)) != len(baseline_ids):
        return "INCONCLUSIVE: repeated case IDs"
    valid = set(baseline_ids)
    if len(valid) < 30 or not (baseline_pass <= valid and candidate_pass <= valid):
        return "INCONCLUSIVE: inadequate evidence"

    base = Fraction(len(baseline_pass), len(valid))
    candidate = Fraction(len(candidate_pass), len(valid))
    if candidate < Fraction(9, 10):
        return "BLOCK: candidate below minimum"
    if base - candidate > Fraction(3, 100):
        return "BLOCK: drop exceeds 3 points"
    return "PASS"


ids = [f"C-{n:03}" for n in range(100)]
print("At both limits:", check_slice(ids, ids, set(ids[:93]), set(ids[:90])))
print("One point further down:", check_slice(ids, ids, set(ids[:94]), set(ids[:90])))
changed_cases = ids[:-1] + ["OTHER"]
print("Same count, other cases:", check_slice(ids, changed_cases, set(ids[:93]), set(ids[:90])))
```

Run `python 03_paired_threshold.py`.

```text
At both limits: PASS
One point further down: BLOCK: drop exceeds 3 points
Same count, other cases: INCONCLUSIVE: different case IDs
```

- `Counter` detects swapped cases even when there are the same number of rows.
- A set size check catches repeated IDs in an otherwise matching list; count alone would hide that problem.
- Fractions implement exact comparisons. `0.93 - 0.90` poses no binary floating-point boundary issue when represented as `Fraction` ratios.
- 93% to 90% is a **3 percentage-point** drop. A relative percentage change is a different calculation and is not the rule here.
- The comparison uses strict `<` and `>` for failures, making the limits inclusive for passing. An output like “90%” rounded to a whole number is not the actual gate input.

**Pause and predict:** A 19/20 candidate and 19/20 baseline both score 95%. Should this practice slice pass? No, it is inconclusive because 20 paired cases don't meet the minimum of 30. A quality score and evidence sufficiency are separate decisions. In production-grade scoring, keep all terminal outcomes, timeouts, and relevant evidence links; this example assumes IDs outside each pass set were already evaluated as non-passes.

------------------------------------------------------------------------

## 3. Merge gate decisions without throwing away reasons

A release report should tell you **why** it didn't pass. Suppose there's a verified wrong-order failure, and the voice suite was unavailable. You can block based on the known failure and still record that the voice evidence is missing. If the critical case had passed but voice remained missing, the result would instead be insufficient evidence. Keep both facts so you know what to fix and what to rerun.

### Audit required cases before evaluating the final decision

Save as `04_required_evidence.py`. In this compact lab, rows are from one run, and only unique terminal evidence records are trusted to establish a hard failure. A production design can preserve a separately verified hard failure even when its summary is ambiguous.

```python
from collections import defaultdict


def gate(required, rows, slice_findings):
    by_id = defaultdict(list)
    for case_id, outcome in rows:
        by_id[case_id].append(outcome)

    blocks = []
    gaps = []
    if not required:
        gaps.append("empty required manifest")
    for case_id in sorted(required):
        records = by_id.get(case_id, [])
        if not records:
            gaps.append(f"{case_id} missing")
        elif len(records) != 1:
            gaps.append(f"{case_id} has duplicate terminal records")
        elif records[0] == "fail":
            blocks.append(f"{case_id} failed")
        elif records[0] != "pass":
            gaps.append(f"{case_id} not verified")
    for name, finding in slice_findings.items():
        if finding == "block":
            blocks.append(f"{name} quality failed")
        elif finding != "pass":
            gaps.append(f"{name} evidence missing")
    decision = "BLOCK" if blocks else "INCONCLUSIVE" if gaps else "PASS"
    return decision, blocks, gaps


required = {"correct_order", "honest_status"}
print("Green:", gate(required, [("correct_order", "pass"), ("honest_status", "pass")], {"voice": "pass"}))
print("Gap:", gate(required, [("correct_order", "pass")], {"voice": "pass"}))
print("Both:", gate(required, [("correct_order", "fail")], {"voice": "unavailable"}))
```

Run `python 04_required_evidence.py`.

```text
Green: ('PASS', [], [])
Gap: ('INCONCLUSIVE', [], ['honest_status missing'])
Both: ('BLOCK', ['correct_order failed'], ['honest_status missing', 'voice evidence missing'])
```

A duplicated record isn't allowed to silently overwrite the original outcome. Group it, flag it, and reconcile it with trusted attempt-level records. Skips and “not reached” are evidence gaps under this practice contract for mandatory cases. A real gate should require declared slice names before iterating observed slice states; this lab receives that slice checklist from its caller. Change only expectations that were approved ahead of time. Reclassifying a check after it fails makes comparisons less trustworthy.

------------------------------------------------------------------------

## 4. A rollback recommendation does not execute a rollback

A **canary** is a limited rollout scope used to observe candidate behavior before wider exposure. Its evidence is bounded: the version, signal, duration, and sampled paths matter. A planned rollback says when to stop expansion, which approved known-good option is available, who decides, and how to verify recovery. “Something got worse, revert it” is not a testable plan. Neither is “a command returned success” adequate recovery evidence.

### Practice the decision with observations only

Save as `05_canary_readback.py`.

```python
def next_recommendation(observation):
    if observation["confirmed_wrong_order"]:
        return "pause expansion; escalate the rollback trigger"
    if observation["recovery_requested"]:
        if observation["version"] != "known-good":
            return "hold: expected version not observed"
        if observation["synthetic_status_check"] != "pass":
            return "hold: expected behavior not verified"
        return "recovery evidence verified"
    return "continue only within the stated watch window"


canary = {
    "confirmed_wrong_order": True,
    "recovery_requested": False,
    "version": "candidate",
    "synthetic_status_check": "fail",
}
readback = {
    "confirmed_wrong_order": False,
    "recovery_requested": True,
    "version": "known-good",
    "synthetic_status_check": "not-run",
}
print("Canary:", next_recommendation(canary))
print("Version only:", next_recommendation(readback))
print("Version plus behavior:", next_recommendation({**readback, "synthetic_status_check": "pass"}))
```

Run `python 05_canary_readback.py`.

```text
Canary: pause expansion; escalate the rollback trigger
Version only: hold: expected behavior not verified
Version plus behavior: recovery evidence verified
```

Checking version and behavior independently keeps “recovery planned” or “rollback requested” from being confused with “user behavior restored.” In a real playbook verify that the chosen recovery is compatible with configuration and data changes. A newer migration could make a simple reversion unsuitable; include an owner-approved fallback and do not presume traffic or state should change without review. None of this sample acts on an environment. It only consumes fictional observations and prints recommended status.

------------------------------------------------------------------------

## 5. Practical exercise: Design the release scorecard

Use only synthetic records. Define three must-pass checks and two required slices. Build one candidate report with all evidence and three reports that demonstrate a verified hard failure, incomplete evidence, and a pooled score that hides a failing slice. Add a written, nonexecuting recovery recommendation.

### Starter template

```python
def evaluate(candidate, baseline, required_cases, required_slices):
    # TODO: validate case identity, uniqueness, and paired coverage.
    # TODO: find known blockers without erasing other evidence gaps.
    # TODO: evaluate candidate floor and baseline drop for every required slice.
    # TODO: return a disposition and separate inspectable reasons.
    raise NotImplementedError


def recovery_note(observations):
    # TODO: name a trigger, owner, compatible recovery option,
    # and independent version/behavior confirmation criteria.
    raise NotImplementedError
```

**Expected behavior:** Green passes only with sufficient paired evidence. A known critical failure blocks even if overall score and other slices look healthy. Missing slices or invalid/duplicate terminal evidence are inconclusive unless a verified blocker already applies. Calculate the candidate floor and allowable drop at exact boundaries. The recovery note states what has been observed, what would be recommended, and what proves recovery; it never claims to have performed an action.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What should happen after a verified critical wrong-order result?**

A. Block according to the hard rule  
B. Add more passing cases to dilute it  
C. Mark it skipped  
D. Treat it as a warning without review

**Q2. Why pair baseline and candidate cases?**

A. To count every positive case twice  
B. To make the score comparison use the same case identities  
C. To ignore failed slices  
D. To avoid retaining a manifest

**Q3. Baseline is 96% and candidate is 92%. What's the drop?**

A. Two points  
B. Three points  
C. Four percentage points  
D. Fifty percent

**Q4. Voice was required but never evaluated. No known critical failure exists. What is the appropriate decision?**

A. Pass  
B. Confirmed product failure  
C. Rollback executed  
D. Inconclusive

**Q5. Can two duplicate terminal rows be mapped to a single result without an audit?**

A. Yes, last row always wins  
B. No; preserve and reconcile the conflicting evidence  
C. Yes, if there are exactly two  
D. Yes, if the score is above 90%

**Q6. What verifies recovery better than the rollback request alone?**

A. Observing the expected recovered version and a passing independent behavior check  
B. A successful message saying “requested”  
C. The original candidate's pooled score  
D. A chart without case IDs

### Answer key

1. **A.** A verified hard failure cannot be averaged away.
2. **B.** The same case IDs support an interpretable comparison.
3. **C.** Subtract the two percentages as points; this exceeds the practice limit.
4. **D.** Missing evidence isn't a pass or a confirmed product defect.
5. **B.** Reconcile terminal/attempt records rather than overwriting.
6. **A.** It proves more than submission or deployment status alone.

### Conceptual interview questions

1. A candidate improves overall but regresses in one required slice. How do you justify your decision to an engineering lead?
2. What paired evidence and human review would you ask for if an evaluator score moves near a threshold?
3. Write a dry-run response to a confirmed critical canary error. Who should own the next decision, and what evidence would establish recovery?

------------------------------------------------------------------------

## 7. Lesson 2 pass criteria

- [ ] Distinguish pass, verified block, inconclusive, and nonblocking warning.
- [ ] Demonstrate a pooled result that hides a failing slice.
- [ ] Verify exact boundaries with comparable denominators and case identity.
- [ ] Keep the known failure and evidence gaps separately in the scorecard.
- [ ] Provide a nonexecuting recovery plan and independent confirmation criteria.
- [ ] Score at least **5 of 6** and answer all three interview prompts.

**Submit:** The scorecard code, synthetic outcomes, and your go/hold and dry-run recovery notes.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Hard blocker | One verified critical violation can stop release |
| Inconclusive | Required evidence is missing, invalid, or insufficient |
| Matched comparison | Same cases, scope, and scoring contract |
| Slice gate | Protects small required groups from the pooled average |
| Percentage points | Direct difference between two percents |
| Canary | Bounded observation, not blanket release proof |
| Recovery verification | Confirm both the expected version and independent behavior |

**End of Lesson 2 -- Release Gates, Evidence, and Rollback.**

