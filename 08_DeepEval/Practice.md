# Practice

[Day 8 · DeepEval](README.md)

- [Lesson 1 · DeepEval metrics](#lesson-1)
- [Lesson 2 · DeepEval test cases](#lesson-2)
- [Lesson 3 · Datasets, goldens and coverage](#lesson-3)
- [Lesson 4 · Thresholds and calibration](#lesson-4)
- [Lesson 5 · DeepEval in continuous integration](#lesson-5)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the six questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review DeepEval metrics](1_DeepEval_Metrics.md)

### Build a case-level metric report

Create eight synthetic responses across deadline, final-sale, missing fact, fee and stale context. Add a paraphrase that is correct, an irrelevant statement that is true, a wrong-but-direct answer, and a case with missing judge evidence. Hand-review each material claim and independently label the expected decision.

```python
# starter: case_report.py
def assess_case(observed, oracle, judge_result):
    # TODO: separate decision, source version, relevance, and faithfulness.
    # TODO: preserve an explicit blocker and missing evidence together.
    raise NotImplementedError
```

**Acceptance:** Provide a manifest, policy references, case-by-case output and distinct defects versus coverage gaps. Include a pair with identical relevance but opposite source support, a case that passes reference shape but fails policy, and assertions proving incomplete and critical rows do not pass. The report and tests run without online services.

### Quiz

**1. Direct but wrong answer can score high on:**
- A. Answer relevancy
- B. Current-policy truth
- C. Follow-up state.

**2. Faithfulness principally needs:**
- A. Raw score only
- B. Actual answer and supplied passages
- C. Always a golden paraphrase.

**3. Old passage, faithful answer, new policy disagrees. Which check must catch the stale advice?**
- A. Source version and policy contract
- B. String length
- C. Only answer relevance.

**4. Required judge score timed out. Treat it as:**
- A. 0 correctness
- B. A pass
- C. Incomplete evidence.

**5. Which best proves a purported return exists?**
- A. High relevance
- B. Trusted independent state evidence
- C. Candidate text saying “done.”

**6. An average improves but one must-pass decision fails. Release outcome under this lesson's rule:**
- A. Pass
- B. Ignore the case
- C. Block.

<details>
<summary>Answer key and explanations</summary>

1. **A.** On-topic doesn't imply right.
2. **B.** Support is judged against observed sources.
3. **A.** Version and policy are a separate oracle.
4. **C.** No score was observed.
5. **B.** Language isn't completion evidence.
6. **C.** A critical case is not offset by routine gains.

</details>

### Answer aloud

1. How would you triage an answer that is relevant and faithful but wrong?
2. Which QA controls stay offline and why don't you replace them with a model judge?
3. How would you communicate a timeout alongside a confirmed policy regression?

### Self-assessment

Answer at least 5/6 MCQs and earn 80/100: distinct metrics and evidence 30, independent oracle and dataset cases 25, runnable reporting with no false pass 30, interview reasoning 15. No pass if missing evidence or a critical failure is averaged away.

[Back to the workbook](#practice)

---

## Lesson 2

[Review DeepEval test cases](2_DeepEval_Test_Cases.md)

### Build an evidence-preserving adapter

Implement a small loader that joins six synthetic goldens to separate run records. Include a legitimate paraphrase, timeout, blank answer, absent retrieval capture, observed empty list, and a run carrying the right ID but a mismatched input. Include a correct record with version metadata so a replay can reproduce which passage was judged.

```python
# starter: evaluation_adapter.py
def prepare_record(golden, observed):
    # TODO: validate case identity and distinguish run status, blank answer,
    # missing capture, and no retrieved passages.
    # TODO: return stable IDs, preserved evidence, and runnable metric lanes.
    raise NotImplementedError
```

**Acceptance:** Archive separate observed and expected answers. Include tests for each failure class and evidence that mutable inputs cannot alter a completed snapshot. Report eligible and incomplete counts per lane, not one generic pass rate. Explain what should happen to required evidence that did not exist versus evidence your collector missed. You do not need a live DeepEval installation.

### Quiz

**1. Independently approved answer goes in:**
- A. `actual_output`
- B. `expected_output`
- C. A renderer log.

**2. Retrieval context for faithfulness should use:**
- A. Actual passages from the run
- B. All documents ever indexed
- C. A rewritten gold answer.

**3. A completed blank answer is:**
- A. Always missing capture
- B. An observed value that can fail contract
- C. Always a judge outage.

**4. Could relevance still be evaluated if actual answer exists and retrieval capture is absent?**
- A. No
- B. Only after replacing it
- C. Yes, with its own input/output requirements.

**5. A mismatch between runtime and golden input means:**
- A. Treat as a paired regression
- B. Quarantine the join
- C. Edit the oracle to match.

**6. Are “zero retrieved documents” and “retrieval capture absent” equivalent?**
- A. No
- B. Always
- C. Only when exact matching.

<details>
<summary>Answer key and explanations</summary>

1. **B.** References are separate from actuals.
2. **A.** Actual exposure is the faithfulness comparison.
3. **B.** Known blank differs from no capture.
4. **C.** Relevance does not require retrieval.
5. **B.** Outputs from different inputs cannot support the proposed comparison.
6. **A.** Recorded empty and unobserved evidence imply different diagnoses.

</details>

### Answer aloud

1. How would you design a collector that never replaces missing observations with expected values?
2. How do you reproduce a disagreement without joining only on natural-language input?
3. What parts of a multi-turn interaction would be lost if you concatenate it into one input field?

### Self-assessment

Answer at least 5/6 MCQs and achieve 80/100: evidence provenance and field choice 30, adapter correctness 25, negative tests and outcome reporting 30, reproducible interview reasoning 15. Do not pass if expected material is silently used as an observation or missing required rows disappear from reports.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Datasets, goldens and coverage](3_DeepEval_Datasets.md)

### Create your own reviewed dataset manifest

Save as `04_practice_manifest.py`. Complete the TODOs; do not fetch data from external systems.

```python
REQUIRED_FAMILIES = {("CAL", "boundary"): 1, ("HOLD", "boundary"): 1,
                     ("HOLD", "final-sale"): 1, ("HOLD", "fee"): 2}

def review_manifest(goldens):
    # TODO: Validate stable IDs, family splits, policy and reviewed coverage.
    raise NotImplementedError

def reconcile_run(golden_ids, observations):
    # TODO: Report missing, duplicate, unexpected and incomplete observations.
    raise NotImplementedError

if __name__ == "__main__":
    print("Starter loaded: write your goldens, validator, and run checks.")
```

#### Acceptance criteria

The untouched starter prints the message shown. Supply at least ten goldens across four slices, and record exact user input, expected behavior, rule version, severity, and review status. Add two paraphrases of one family and prove they cannot fill a two-family quota. Demonstrate rejection of a duplicate ID, cross-split family, pending label, and stale policy. Inject one missing and one timed-out observed case. Submit a short statement of which slices are covered, which limitations remain, and why no result report can outrun the planned manifest.

### Quiz

**1. Which item is fixed before an evaluation?**
- A. Actual answer.
- B. Golden expected behavior.
- C. Timing.
- D. Live score.

**2. Why use family splits?**
- A. Keep close variants from leaking into holdout.
- B. Maximize duplicate rows.
- C. Replace labels.
- D. Hide sources.

**3. Three paraphrases share one family. What do they count as under a distinct-family rule?**
- A. Three.
- B. Zero.
- C. One.
- D. Two.

**4. What counts toward reviewed current-policy coverage here?**
- A. Pending goldens.
- B. Stale approved labels.
- C. Every observed response.
- D. Reviewed goldens using the required policy version.

**5. Which value goes in an observed retrieval field?**
- A. A preferred golden reference.
- B. What actually reached the generator.
- C. Whatever yields a high score.
- D. A hoped-for version.

**6. What should a timeout do to the release evidence?**
- A. Count as pass.
- B. Change a golden.
- C. Remain incomplete and visible.
- D. Become score zero automatically.

<details>
<summary>Answer key and explanations</summary>

1. **B.** The expected behavior is reviewed in advance. Actual output and score belong to a run.
2. **A.** Related rows are not independent evidence just because their wording changes.
3. **C.** The row count is three, but diversity by family is one.
4. **D.** Pending status and stale versions each block qualification.
5. **B.** A golden's expected source does not establish retrieval behavior.
6. **C.** A timeout means missing scoring evidence, not a measured semantic outcome.

</details>

### Answer aloud

1. How would you explain a high aggregate score on a dataset containing mostly one family?
2. What do you record to keep a golden reproducible after policy, prompt, or retrieval changes?
3. How would you separately prove scored coverage, retrieval evidence, and actual correctness from a test run?

### Self-assessment

- [ ] I ran every example and matched its output.
- [ ] I can explain golden vs. observation and independently compare the two.
- [ ] My assignment catches leakage and counts distinct reviewed families.
- [ ] I preserved every expected run ID and handled incomplete results honestly.
- [ ] I passed five of six MCQs and can discuss the open questions.

| Term | Remember | Verify |
|---|---|---|
| Golden | Pre-run expected scenario | Policy, input, rule ID, accepted behavior |
| Observation | Evidence from one execution | Actual answer, delivered context, run status |
| Slice | A meaningful risk segment | Minimum review coverage |
| Family | Related scenarios or paraphrases | No crossing calibration and holdout |
| Manifest | Planned IDs, version and review state | Exact result reconciliation |

[Back to the workbook](#practice)

---

## Lesson 4

[Review Thresholds and calibration](4_DeepEval_Thresholds_and_Calibration.md)

### Calibrate a fictional policy evaluator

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

#### Acceptance criteria

The untouched starter prints the message shown. Create at least eight reviewed calibration cases and six holdout cases from distinct families. Compare at least three thresholds under two cost assumptions, with exact-boundary tests. Include one human-accepted low-score answer, one human-rejected high-score answer, and one timeout that stays out of scored error calculations. Show both false-pass and false-fail rates with numerators, denominators, and coverage. Explain why any known critical violation blocks release and how you would test a revised choice on clean holdout evidence.

### Quiz

**1. Judge accepts a human-rejected answer. What occurred?**
- A. True pass.
- B. False pass.
- C. False fail.
- D. Missing evidence.

**2. Under `score >= 0.85`, how is 0.85 classified?**
- A. Pass.
- B. Fail.
- C. Pending.
- D. Invalid.

**3. Where do you choose a threshold?**
- A. On the final holdout repeatedly.
- B. On human-unreviewed cases.
- C. On calibration.
- D. In output formatting.

**4. What is a timed-out judge score?**
- A. Zero.
- B. One.
- C. True fail.
- D. Missing evidence.

**5. What overrides a 0.97 score on a documented critical policy violation?**
- A. The aggregate mean.
- B. The independent policy gate.
- C. Rounding.
- D. A repeated run until it passes.

**6. No human rejects exist in a slice. How should the false-pass rate be reported?**
- A. Established zero.
- B. Guaranteed safe.
- C. Not established, denominator zero.
- D. 100%.

<details>
<summary>Answer key and explanations</summary>

1. **B.** The score rule would let an unacceptable answer pass.
2. **A.** The threshold comparison explicitly includes equality.
3. **C.** Tuning belongs in calibration. Holdout measures the frozen choice.
4. **D.** No observed score is not the same as a measured bad score.
5. **B.** Known business-critical evidence cannot be corrected by an aggregate rating.
6. **C.** A rate with no qualifying denominator carries no evidence about false passes.

</details>

### Answer aloud

1. Why might a high relevance or faithfulness score be an insufficient release signal for customer policy answers?
2. How would you choose, freeze, and reassess a threshold when the cost of a false pass is much higher than a false fail?
3. Two candidates have equal averages but disagree on five critical rows. What additional evidence would you present to a release owner?

### Self-assessment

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

[Back to the workbook](#practice)

---

## Lesson 5

[Review DeepEval in continuous integration](5_DeepEval_CI_Integration.md)

### Create a gate you can trust

Create `gate.py` and `test_gate.py`. Work only with fixture dictionaries. Design a manifest with six stable cases across at least three categories: an inclusive day-30 decision, a missing-facts clarification, and a read-only refusal to claim a completed external action.

#### Starter template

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

#### Expected behavior

- A complete qualifying set passes.
- Duplicate or missing evidence prevents a green result.
- Numeric `0.0` is a valid score but fails if below the threshold; `None` is missing evidence, not zero.
- A Boolean or non-finite value is not an acceptable numeric score.
- A high judge score cannot override a verified critical issue or deterministic contract mismatch.
- A critical issue plus a timeout shows **both** supporting reasons in the report.
- Keep independent expected IDs even when the evaluator returns only the successful case records.

Submit the two Python files, test results, and a one-page pipeline sketch showing where you would put the fast and approved integration lanes. Include a short explanation for one threshold that you would calibrate on held-out examples. Do not call a live model or require an API key for this submission.

### Quiz

**1. Two of four cases ran, both passing. Is the required suite green?**
- A. No; two required cases remain unresolved
- B. Always green
- C. Only count successful rows
- D. Treat missing as product bugs

**2. Where should deterministic payload checks run?**
- A. Only in production
- B. In a fast local/PR lane using fixtures
- C. After an evaluator timeout
- D. Only by an LLM judge

**3. Which is strongest proof of the run's identity?**
- A. One console line
- B. Screenshot of total score
- C. Manifest and versioned outputs linked by stable IDs
- D. Elapsed time alone

**4. A timeout supplies no score. How should you represent it?**
- A. 1.0
- B. 0.0 without explanation
- C. Remove it from expected IDs
- D. Incomplete, with the timeout recorded

**5. How should the gate handle an unsupported action claim at score 0.98?**
- A. Enforce the critical gate independently
- B. Trust the average
- C. Round the score
- D. Ignore it if most cases pass

**6. Why pin the evaluator and dataset revision?**
- A. To prevent all sampling variability
- B. To compare measured behavior under known assumptions
- C. To no longer require tests
- D. To hide timeouts

<details>
<summary>Answer key and explanations</summary>

1. **A.** A subset's pass rate does not prove coverage of required cases.
2. **B.** Fast deterministic failures should not wait on a provider.
3. **C.** Stable IDs and versioned evidence make diagnosis and comparison possible.
4. **D.** Missing evidence differs from an evaluator measuring zero.
5. **A.** A high judge score is not an override for an explicit safety or product gate.
6. **B.** Pinning improves interpretability; it does not guarantee deterministic results.

</details>

### Answer aloud

1. How would you design fast PR checks and a separately authorized model evaluation job, and what does each prove?
2. The candidate scores higher, but 20% of expected outputs are missing. What would you report and why?
3. What is your approach when the CI evaluator disagrees with an independent business assertion on a consequential case?

### Self-assessment

- [ ] Explain fast, integration, and gate stages without confusing their evidence.
- [ ] Show your gate rejecting missing and duplicate records.
- [ ] Demonstrate a critical stop alongside incomplete evidence.
- [ ] Submit the offline tests and pipeline sketch.
- [ ] Score at least **5/6** and explain the three conceptual prompts.

[Back to the workbook](#practice)
