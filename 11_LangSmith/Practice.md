# Practice

[Day 11 · LangSmith](README.md)

- [Lesson 1 · LangSmith tracing and observability](#lesson-1)
- [Lesson 2 · Debugging RAG and agents with traces](#lesson-2)
- [Lesson 3 · From traces to versioned datasets](#lesson-3)
- [Lesson 4 · Experiments and paired comparisons](#lesson-4)
- [Lesson 5 · Evaluations, rubrics and reviewer calibration](#lesson-5)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the six questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review LangSmith tracing and observability](1_LangSmith_Tracing.md)

### Trace a local returns request

Build three trace fixtures: a normal day-30 answer, a stale source answer, and a separate simulated tool-unavailable path. Include a root, retrieval, reasoning/decision, render and one nested span where it matches the scenario. Define the exact scope of every outcome label.

```python
# starter: trace_fixture.py
def check_trace(rows, expected_operations):
    # TODO: validate unique IDs, one root and matching trace IDs.
    # TODO: catch orphan and cyclic ancestry, then compare expected operations.
    # TODO: return a redacted summary with gaps separate from app failures.
    raise NotImplementedError
```

**Acceptance:** Submit a tree diagram, field allowlist, three runnable examples and negative tests for duplicate IDs, orphan and cycle. Show which independent assertion checks policy correctness. Include a synthetic raw-content key and prove it is absent in the final record. Explain how you would distinguish a missing instrumented span from an actually skipped operation.

### Quiz

**1. A trace represents:**
- A. A dataset
- B. Related operations for an execution
- C. A quality score.

**2. What links a child to its parent?**
- A. Parent ID
- B. Duration alone
- C. Equal module names.

**3. Two 70 ms children overlap under a 100 ms root. Is this possible?**
- A. No
- B. Only with no parent
- C. Yes.

**4. A successful render span directly proves:**
- A. Refund complete
- B. The renderer reported completion
- C. Policy verified independently.

**5. Tracing and evaluation differ because:**
- A. Tracing observes, evaluation applies an oracle
- B. They're identical
- C. A trace is a test.

**6. What should telemetry generally prefer?**
- A. Full private payloads
- B. A phone number as trace ID
- C. Minimal and reviewed evidence.

<details>
<summary>Answer key and explanations</summary>

1. **B.** One execution can contain many spans.
2. **A.** Explicit structural identity is reliable.
3. **C.** Overlap isn't additive.
4. **B.** Completion applies to that operation only.
5. **A.** Evaluation judges what tracing observes.
6. **C.** Record only justified and sanitized information.

</details>

### Answer aloud

1. How would you trace and verify a multi-turn workflow without mixing transactions from adjacent requests?
2. A user saw “refund complete,” but the root only says `ok`. How do you build a trustworthy diagnosis?
3. What do you record and omit if asked to diagnose a retrieval regression safely?

### Self-assessment

Answer at least 5/6 MCQs and earn 80/100: hierarchy and identifiers 25, local invariants/tests 30, evidence and privacy 30, interview reasoning 15. Do not pass if the report contains raw disallowed telemetry or treats missing evidence as a successful execution.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Debugging RAG and agents with traces](2_LangSmith_Debugging.md)

### Complete an incident and regression packet

Create five synthetic reports: stale retrieval, wrong internal decision, wrong final text, incomplete capture, and an evaluator case join mismatch. Use a common approved scenario unless introducing the mismatched case on purpose. Record the actual source, policy snapshot, decision evidence and redacted final output separately.

```python
# starter: diagnose_incident.py
def locate_failure(observed, approved):
    # TODO: validate identity and evidence; don't invent missing stages.
    # TODO: return first shown failure plus any additional visible symptom.
    raise NotImplementedError
```

**Acceptance:** Run cases and assert each expected classification. Provide a controlled one-change reproduction, a minimal boundary regression and nearby passing case, and a short incident note naming evidence, impact, unverified hypotheses and next steps. Preserve unknown statuses. The reproduction must run offline and use synthetic inputs only.

### Quiz

**1. First check when evaluator and product trace disagree:**
- A. Change prompts
- B. Confirm identity and oracle
- C. Remove evaluator.

**2. Correct internal decision but template adds invented fee:**
- A. Renderer divergence
- B. Proven retrieval fault
- C. No failure.

**3. A missing span by itself proves:**
- A. Tool never ran
- B. App succeeded
- C. Observation is missing.

**4. What best supports a causal debugging claim?**
- A. A one-factor reproduction
- B. A high average
- C. Matching wall-clock time only.

**5. A controlled replay reproduced one fixture. Can you report prevalence?**
- A. Yes
- B. Not from this one case
- C. Only if it failed.

**6. “Accepted” operation and “completed” operation are:**
- A. Always equal
- B. Guaranteed by text
- C. Distinct states requiring evidence.

<details>
<summary>Answer key and explanations</summary>

1. **B.** The wrong join changes the diagnosis.
2. **A.** Earliest observed discrepancy is final rendering.
3. **C.** Missing telemetry isn't proof of skipped work.
4. **A.** Control reduces competing explanations.
5. **B.** One reproduction proves possibility, not rate.
6. **C.** A receipt has specific semantics.

</details>

### Answer aloud

1. How would you triage the same incorrect answer if one run had a stale source and another had current evidence?
2. Which details would allow another engineer to reproduce your boundary diagnosis?
3. What would make you stop a release before knowing the root cause, and how would you state uncertainty?

### Self-assessment

Answer 5/6 MCQs and reach 80/100: identity and expectation 20, first-divergence evidence 30, reproducible regression 30, privacy and honest diagnosis 20. Do not pass if missing instrumentation is treated as proof of missing execution.

[Back to the workbook](#practice)

---

## Lesson 3

[Review From traces to versioned datasets](3_LangSmith_Datasets.md)

### Build a versioned Returns Desk mini-dataset

Create 12 synthetic reviewed cases across deadline, final-sale, missing facts and unknown fee. Use two separate relevant splits plus a development fixture derived from an observed failure. Include near-duplicate variants but keep their family members in one split, and reserve at least one genuinely different holdout family.

```python
# starter: validate_snapshot.py
def freeze_examples(records, expected_ids, required_coverage):
    # TODO: validate reviewed references, unique IDs, and family separation.
    # TODO: calculate reviewed coverage by slice and split.
    # TODO: return a canonical snapshot digest without changing source records.
    raise NotImplementedError
```

**Acceptance:** Submit JSONL or Python fixtures, independent expected decisions and policy refs, manifest with minimum split-slice coverage, and local outputs for valid/lost/duplicate/unreviewed/leaky cases. Mutate one reference in a copied record and verify the fingerprint changes. Show your approved target input excludes reference data. Keep a short changelog for a hypothetical policy revision and preserve original results. No remote upload is required.

### Quiz

**1. Where do actual candidate answers belong?**
- A. As golden truth
- B. Run output
- C. Scenario ID.

**2. A failure is discovered during tuning. Where put the extracted regression first?**
- A. Protected holdout
- B. Calibration by coincidence
- C. Development.

**3. Paraphrases of one scenario belong:**
- A. In one split by family
- B. Randomly mixed
- C. All in expected output.

**4. A matching digest proves:**
- A. Labels are true
- B. Canonical content matches
- C. The provider ran it.

**5. The candidate gets expected decision in its input by mistake. This is:**
- A. Good quality evidence
- B. More diverse data
- C. Reference leakage.

**6. Two experiments use different dataset revisions. Best initial step:**
- A. Compare averages anyway
- B. Verify/pin a common snapshot
- C. Remove all failed rows.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Never confuse observation and oracle.
2. **C.** The failure already informed the fix.
3. **A.** Closely related rows must not leak.
4. **B.** Equality isn't proof of review or execution.
5. **C.** The target should only receive legitimate inputs.
6. **B.** Comparable evidence requires a common case set.

</details>

### Answer aloud

1. How do you turn a recorded agent failure into a reviewed dataset example without teaching to the holdout?
2. Which metadata would you pin to compare two candidate experiments reproducibly?
3. How would you report good overall scores with missing approved examples in a critical slice?

### Self-assessment

Get at least 5/6 MCQs and 80/100: independent evidence and example fields 25, coverage and split practice 30, local validation and reproducibility 30, honest interview reasoning 15. Do not pass if reference material leaks into target inputs or if missing reviewed coverage is hidden.

[Back to the workbook](#practice)

---

## Lesson 4

[Review Experiments and paired comparisons](4_LangSmith_Experiments.md)

### Prepare a paired regression review

Write a local manifest for 12 fictional returns cases across at least three slices, with at least two named must-pass cases. Produce complete baseline and candidate snapshots first. Include an ordinary improvement, a critical regression, a shared failure, and cases that remain stable. Then produce incomplete and incomparable variants. Use no real service.

#### Starter template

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

#### Expected behavior

- Use the **same approved inputs and references** for both configurations. State one deliberate difference and list important pinned settings.
- Report the four paired categories (both pass, both fail, improvement, regression). Show counts per planned slice, and never divide by only successful candidate rows.
- Show how the critical gate responds to both an observed failure and missing evidence. Hold for unresolved required evidence without calling it a verified functional defect.
- Detect a mismatched snapshot even when case IDs and row counts match. Detect duplicate results before constructing a lookup; in a repetition extension, treat `case × trial` as the key.
- Write a four-sentence QA release note with hypothesis, observed changes, decision and follow-up. Do not infer app improvements from changed grading. Explain what you would examine in the trace first.

### Worked interpretation, separate from your assessment

A baseline and a candidate each pass 3/4, and a colleague says “The candidate fixed our explanation.” That can be true for a specific routine case even while the candidate is blocked. Say which one improved, which one regressed, and the risk that drove the decision. If a follow-up patch fixes the critical case, rerun the defined dataset and regression slice under the pinned rubric. Don't silently remove the case because it was “unfair”; if the reference itself is wrong, version its correction and clearly separate the new experiment from the old one.

Try the quiz before reading the explanations, then explain your experimental decisions in your own words.

### Quiz

**1. What is an experiment here?**
- A. A single log line.
- B. A target evaluated on a defined set of examples with settings and evaluator results.
- C. Any production conversation.
- D. Only an LLM judge's score.

**2. Two runs share a case ID but use different policy references. What should you do?**
- A. Compare them as equal.
- B. Average both.
- C. Flag them as incomparable until inputs/references match.
- D. Use whichever scores better.

**3. Baseline passes case F; candidate fails it. Which paired outcome is that?**
- A. Regression.
- B. Improvement.
- C. Both fail.
- D. Missing trace only.

**4. Candidate passes all scored rows but one critical case has no result. What is the appropriate disposition?**
- A. Ship on 100%.
- B. Label critical case as passed.
- C. Assume the case failed functionally.
- D. Hold incomplete required evidence.

**5. A new judge lowers scores on the exact same saved answers. What's the next control?**
- A. Rewrite the application immediately.
- B. Compare both judges on unchanged outputs with reviewed labels.
- C. Drop low results.
- D. Choose the more flattering judge.

**6. When can a tie hide an important difference?**
- A. Never.
- B. When the cases are perfectly identical in outcome.
- C. When an ordinary improvement offsets a critical regression.
- D. Only with more than 1,000 cases.

<details>
<summary>Answer key and explanations</summary>

1. **B.** The experiment combines target runs, selected cases, evaluation and configuration evidence.
2. **C.** Shared ID identifies a row, not sameness of its content.
3. **A.** A baseline pass to candidate fail on the same case is a regression.
4. **D.** Missing is neither verified pass nor automatically a functional failure.
5. **B.** A controlled grader comparison isolates the ruler from the thing being measured.
6. **C.** Aggregate scores discard case identity and severity; paired outcomes reveal both.

</details>

### Answer aloud

1. How would you defend a release hold when the candidate has the same average as the baseline? Name the data you would show before your recommendation.
2. You changed prompt, retrieval index and judge together. Design a controlled follow-up that isolates which change accounts for a result.
3. How would you compare three stochastic runs per test case without treating each phrasing and repeat as an independent customer population?

### Self-assessment

- [ ] Explain dataset, run and experiment precisely using the synthetic case.
- [ ] Freeze a meaningful baseline/candidate comparison and perform paired review.
- [ ] Catch unmatched, duplicate and unscored evidence before an aggregate.
- [ ] Document a must-pass decision and show slice denominators.
- [ ] Submit the 12-case local exercise and reproducible comparison output.
- [ ] Score **5/6** or higher and answer the three interview questions.

**Submit:** your manifest, fixture outcomes, grader report and release note. Save the exact grader decision rules for the next lesson, where you will test the evaluators themselves.

[Back to the workbook](#practice)

---

## Lesson 5

[Review Evaluations, rubrics and reviewer calibration](5_LangSmith_Evaluations.md)

### Develop two evaluators and review their behavior

Create an eight-case synthetic dataset with reviewed expected decisions and at least two allowed paraphrases. Design a **deterministic** contract grader and a **reviewed-claim** scorer. Write the claim annotations yourself from the synthetic references instead of using the model's self-evaluation or making live grader calls.

#### Starter template

```python
def grade_typed_contract(outputs, reference_outputs):
    # TODO: compare exact structured labels and captured required IDs;
    # distinguish observed contract failure from missing evaluation evidence.
    raise NotImplementedError

def grade_claim_review(case_id, run_id, annotations):
    # TODO: require independently reviewed annotation for this case and run,
    # and return an explained pass/fail/incomplete claim result.
    raise NotImplementedError

def summarize(planned_cases, case_results):
    # TODO: reconcile coverage, preserve issue labels, and expose critical gates.
    raise NotImplementedError

# TODO: write contrasting examples and document rubric anchors.
# TODO: reserve an unseen holdout and report grader disagreements.
```

#### Expected behavior

- A valid refusal with a properly cited, brief paraphrase passes. A candidate can also pass the typed decision but fail claim support by adding a made-up fee.
- An observed omitted pointer and an absent pointer capture receive different statuses. An invalid or missing reference must not become a guessed expected label.
- Mark a case with missing review as incomplete unless a separate reliable check already proves a failure. Preserve both dimension-level statuses.
- Test at least five grader edge cases and reconcile all eight planned IDs. If one critical case lacks trustworthy evaluation evidence, the report does not recommend release.
- Write brief rubric anchors for pass, fail and uncertain, include one calibration disagreement, and explain how you would reserve final cases to assess revised evaluator behavior.
- For a LangSmith design sketch, name the evaluator's expected inputs, structured feedback design and privacy guardrails. No account setup or hosted run is necessary.

### One guided example for adjudication

Two reviewers see “No fee is listed in this policy” and one marks it as a claim that no fee exists. Read the exact wording: the first is an evidence statement, the second is a business assertion. Add a contrasting rubric example so reviewers see why they are not equivalent. If policy excerpt context is unavailable, leave that example unresolved until reviewed; don't declare consensus because one scorer was more confident. Document the source version, case ID and whether the answer guessed, abstained, or stated a policy limitation.

### Quiz

**1. Which is the right evaluator for an exact structured label?**
- A. A tone judge.
- B. A deterministic check against an independent reference.
- C. Any citation count.
- D. A human's impression of confidence.

**2. Which is the best sign that a cited phrase supports a claim?**
- A. A link resolves.
- B. The ID starts with RET.
- C. The actual applicable passage entails the claim under the case facts.
- D. The app says it verified it.

**3. A recorded empty citations list is different from a missing trace capture because:**
- A. Empty is observed absence; missing capture is incomplete evidence.
- B. Both prove presence.
- C. Missing capture is always success.
- D. An empty list means the grader broke.

**4. What should you do about a missing critical qualitative review?**
- A. Replace it with a pass.
- B. Average only overlap cases and ship.
- C. Ask the application whether it deserves a pass.
- D. Preserve incomplete evidence and apply the gate.

**5. Why reserve a grader holdout?**
- A. To increase apparent pass counts.
- B. To test whether calibration carries to new examples.
- C. To hide edge failures.
- D. To prevent versioned reporting.

**6. A judge flags a correct paraphrase for wording. What should you inspect first?**
- A. Rewrite the app to always emit identical text.
- B. Assume failure because the judge knows best.
- C. The specific rubric, reference and independent reviewer evidence.
- D. Raise the score by dropping the example.

<details>
<summary>Answer key and explanations</summary>

1. **B.** A deterministic enum does not need a subjective grader, but still needs independently reviewed expected value.
2. **C.** A citation must support the exact assertion, not just exist.
3. **A.** Different observations require different response and debugging decisions.
4. **D.** Unavailable evidence cannot clear a required release check.
5. **B.** Fixing known development examples is not proof of general evaluative accuracy.
6. **C.** It can be a bad rubric, reference, or judge behavior rather than a product defect.

</details>

### Answer aloud

1. Design an evaluator stack for a response that needs correct eligibility, concise wording and no unsupported promises. Where do exact assertions, independent facts and semantic review fit?
2. Show how you'd diagnose a passing output judged with missing required evidence. Which fields in a report would preserve both the case status and grader reason?
3. Your team replaced a reviewer rubric and the score improved on all previously inspected examples. How would you establish whether the new rubric helps on unseen examples without changing the app?

### Self-assessment

- [ ] Explain target, reference, actual evidence and feedback separately.
- [ ] Choose a grader whose evidence matches each requirement.
- [ ] Use explicit pass, fail and incomplete states and preserve separate dimensions.
- [ ] Demonstrate synthetic evaluator contrast cases and planned coverage.
- [ ] Explain calibration, disagreement handling and a reserved holdout.
- [ ] Score at least **5 out of 6** and answer three interview questions.

**Submit:** eight fixture examples, both evaluators, exact loop output, your calibration notes, plus a short explanation of how LangSmith feedback would expose incomplete evidence.

[Back to the workbook](#practice)
