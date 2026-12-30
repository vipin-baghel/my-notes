# Practice

[Day 7 · LLM testing](README.md)

- [Lesson 1 · Functional evaluation of LLM applications](#lesson-1)
- [Lesson 2 · Groundedness and citation verification](#lesson-2)
- [Lesson 3 · Answer relevance and completeness](#lesson-3)
- [Lesson 4 · Faithfulness to retrieved context](#lesson-4)
- [Lesson 5 · Robustness and regression testing](#lesson-5)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the six questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review Functional evaluation of LLM applications](1_Functional_Evaluation_of_LLM_Applications.md)

### Build an independent replay report

You're comparing two synthetic revisions of the Returns Desk assistant. Requirements did not change. Create `functional_practice.py` and a fixture file containing **14 case IDs that you choose before inspecting results**. Divide cases into normal, boundary, missing fact, and execution failure. Include one candidate with decision/message disagreement, then decide how your grader will review that discrepancy without treating keyword overlap as correctness.

#### Starter template

```python
def expected_for(case):
    # TODO: derive from reviewed policy and frozen case facts.
    raise NotImplementedError

def evaluate(case, raw_response, observed_writes):
    # TODO: separate action evidence, parsing, schema, and rule comparison.
    # TODO: add one manually reviewed decision/prose consistency result.
    raise NotImplementedError

def audit(planned_ids, observed_rows):
    # TODO: find missing, unexpected and duplicate IDs before calculating pass rate.
    raise NotImplementedError

# TODO: seed both an incorrect decision and a timeout paired with a write.
# TODO: generate a short diagnostic note for each distinct failure layer.
```

#### Expected behavior

- The three adjacent age cases exercise one meaningful difference, not three unrelated conditions. Final-sale and clarifying cases show why branch order matters.
- Report a timeout as missing response, not an `unknown` policy answer. Non-string citation values and wrong labels produce useful validation results.
- Preserve unexpected write findings even when parsing or transport fails. Missing ledger evidence does not grant a pass.
- Identify the duplicate, missing and unexpected IDs, and show the verified-pass count over **all planned cases**. Don't hide errors in a percentage over successful parses.
- Give a concise diagnosis for three seeded failures, including one observable fact that would help another QA engineer reproduce each issue.

If the candidate outputs a free-text message inconsistent with its structured status, record the inconsistency separately. A fast grader for a stable enum and an independently reviewed semantic check complement one another; they don't measure the same thing.

Try the quiz before reading the answers. Then use the open questions to describe how you would set up the same evidence for a team.

### Quiz

**1. Which is the strongest expected outcome for the D30 test?**
- A. The model's most frequent decision.
- B. A reviewer-approved decision from the inclusive policy.
- C. The first generated answer.
- D. The answer with the best tone.

**2. A payload parses but `citations` is one string, not a list. What failed?**
- A. JSON syntax.
- B. Schema value type.
- C. HTTP necessarily failed.
- D. No issue, because the string names a policy.

**3. A timed-out response is paired with an independently observed write. What do you report?**
- A. Timeout only.
- B. A pass because the write proves success.
- C. Both no response and unexpected action.
- D. A normal `unknown` policy decision.

**4. Final sale is known and date is absent. Which decision fits v1?**
- A. Clarify.
- B. Eligible.
- C. Unknown.
- D. Ineligible.

**5. Which rule prevents duplication from raising score?**
- A. Verify terminal results against the planned manifest and reconcile duplicates.
- B. Divide by whatever rows parsed.
- C. Keep the first green row.
- D. Ask the agent what passed.

**6. A candidate cites RET-01 and gives the right structured label. What is still unverified?**
- A. Whether JSON can be parsed, if the shape already passed.
- B. The entire product contract automatically passed.
- C. Whether explanations and exact claims are supported by evidence.
- D. Nothing.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Expectations are independently derived and reviewed against the product requirement.
2. **B.** Valid JSON may contain the wrong data type.
3. **C.** Side-effect evidence and missing response are independent observations.
4. **D.** Missing information cannot reverse the final-sale rule.
5. **A.** Planned coverage comes from unique scheduled case IDs; a repeated result is not another case.
6. **C.** A correct object and pointer do not verify support for claims made in prose.

</details>

### Answer aloud

1. Your team says “the assistant passed 95%.” Which denominator, missing cases and outcome evidence would you ask to see before accepting that result?
2. A day-30 test is red even though the case file looks correct. Walk through three observable boundaries before concluding the LLM misunderstood policy.
3. Explain how an action ledger can expose a false pass that would survive both a JSON schema check and a second model's quality rating.

### Self-assessment

- [ ] Define an independent expected result and justify each boundary case.
- [ ] Explain why `clarify`, missing response and policy `unknown` differ.
- [ ] Separate typed contract checks, expected labels, and independent side effects.
- [ ] Report planned coverage without giving credit for missing or duplicate cases.
- [ ] Demonstrate the 14-case local exercise and triage three distinct failures.
- [ ] Score at least **5 out of 6** and answer all three interview questions.

**Submit:** your case fixture, replay and audit script, the console summary, and your three interview answers. In the next lesson, keep the same approved policy and separate citation presence from actual source support.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Groundedness and citation verification](2_Groundedness_and_Citation_Verification.md)

### Annotate, aggregate and explain

Create a synthetic set of at least **eight answers**, then review them against the frozen source catalogue. Use at least one multi-claim answer and cover wrong source version, unknown span, an approved but irrelevant citation, a contradicted statement, a claim requiring multiple facts, a correctly limited answer, and one valid abstention. Add one answer where the retrieved context is obsolete, so the two evidence standards deliberately disagree.

### Guided thinking before you code

- **Correct proposition, wrong pointer:** “Day 30 qualifies [RET-02]” can satisfy the policy recommendation if the case facts fit, but it isn't supported by RET-02. Record the correct label and the evidence mismatch separately.
- **Approved source, unapproved inference:** “RET-03 says no processing time; therefore the refund will go through tomorrow” is a factual conclusion not established by the passage. Mark missing support, not a syntax bug.
- **No quantitative claim vs missing answer:** An explicit “policy does not specify” may be appropriate. An empty or off-topic answer isn't automatically correct because the claim denominator is zero.
- **One material sentence, two citations:** Identify what each source contributes. A reference that proves the return window does not prove the order’s original status. Some team requirements grade per-citation relevance; keep that measure separate from the per-claim verdict.

#### Starter template

```python
def build_ledger(answer_id, answer, reviewed_passages, case_facts):
    # TODO: store one human-reviewed record per material claim,
    # with exact cited version/span and the supporting or opposing excerpt.
    raise NotImplementedError

def grades(ledger, approved_refs, retrieved_refs):
    # TODO: separate resolution, authority, actual retrieval membership,
    # and claim-support results. Do not use a matching ID as the label.
    raise NotImplementedError

def summarize(answer_ids, rows):
    # TODO: ensure full coverage, avoid counting duplicate claims,
    # and preserve a separate status for legitimate abstention.
    raise NotImplementedError
```

#### Expected behavior

- Every material claim has a stable ID within its answer and a concise reason. Keep approved authority separate from retrieval membership: a later looked-up reference cannot repair a replay.
- The supported day-30 claim and unsupported processing-time promise count separately even if they share a sentence. Any critical unsupported claim is visible in the answer verdict.
- Flag evidence and semantic issues independently, but count each failed claim only once. A no-claim answer displays a status and reason, not “100% grounded.”
- Write two short defect notes. One must explain a plausible retrieval/version problem, the other a claim not supported by correct retrieved content. State observed evidence before suggesting a cause.

### Quiz

**1. Which is sufficient evidence for: “An unopened standard item at day 30 qualifies”?**
- A. A citation ID that exists.
- B. The approved inclusive rule plus verified case facts.
- C. A source title containing “returns.”
- D. Another model saying it looks right.

**2. The answer says returns are free and cites RET-03 v1, which says fees are unspecified. What is the best label?**
- A. Supported.
- B. Contradicted because every return has a fee.
- C. Not established.
- D. Unknown source.

**3. Which source problem occurs when RET-01 v0 says 45 days but v1 applies today?**
- A. The old citation exists but is not approved for today's answer.
- B. The pointer cannot exist.
- C. The answer is grounded because 45 appears.
- D. The latest policy needs no test.

**4. One claim has an invalid pointer and unsupported content. How many failed claims does it add to a per-claim total?**
- A. Zero.
- B. Two.
- C. It depends on response length.
- D. One, with both flags preserved.

**5. A response gives 45 days from retrieved v0; correct approved v1 is 30. Which statement is accurate?**
- A. Retrieval and approved grounding both necessarily pass.
- B. The answer can be faithful to retrieved text but fail approved grounding.
- C. Citation presence proves authority.
- D. The malformed JSON needs repair.

**6. What do you report for an answer with no material claim rows?**
- A. 100% grounded.
- B. Automatically a failure.
- C. No material claims evaluated; assess abstention or omission separately.
- D. Add a synthetic claim after grading.

<details>
<summary>Answer key and explanations</summary>

1. **B.** The applicable rule and verified facts together justify the specific conclusion.
2. **C.** The source gives no fee amount. That does not prove a fee or a waiver.
3. **A.** Resolution and current authority are different checks.
4. **D.** Use the union for counts and preserve each issue category for diagnosis.
5. **B.** Fidelity to what was retrieved does not imply that the retrieval was authoritative or current.
6. **C.** Zero eligible claims is not a meaningful support percentage.

</details>

### Answer aloud

1. How would you design a ledger for a multi-clause GenAI answer that cites the correct policy for some but not all claims? Explain the release impact of one unsupported critical claim.
2. Describe how you would debug “45 days” in output when the current policy says 30. Which observations separate stale retrieval, unsupported generation and bad citation attachment?
3. Two reviewers disagree about whether an indirect conclusion follows. What do you preserve for adjudication, and what checks stay deterministic regardless of the disagreement?

### Self-assessment

- [ ] Segment claims and keep scope or qualifiers visible.
- [ ] Resolve exact source/version/span and distinguish access from approval.
- [ ] Check real support, not identifier presence or keyword overlap.
- [ ] Distinguish retrieved-context faithfulness from approved-source groundedness.
- [ ] Produce the eight-answer exercise, visible unique counts, and two specific defect notes.
- [ ] Score at least **5 out of 6** and answer all three interview questions.

**Submit:** your source snapshot, annotated ledger, audit script and output, defect notes, and interview answers. For the relevance lesson, retain which user information was required, not just which individual claims happened to be supported.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Answer relevance and completeness](3_Answer_Relevance_and_Completeness.md)

### Write a small offline review fixture

Use `practice_relevance.py`. Don't copy the completed scorer. Build your own auditable records using only synthetic answers.

```python
def grade(review):
    # TODO: require a nonempty obligation set.
    # TODO: map valid answer spans to exactly one reviewed obligation each.
    # TODO: report covered, missing, material detours, and task-fit category.
    # TODO: keep correctness and evidence labels independent.
    raise NotImplementedError

def build_report(reviews):
    # TODO: summarize total cases and full/partial/miss per request slice.
    # TODO: count reviewed wrong facts independently of the fit results.
    raise NotImplementedError
```

**Acceptance:** Write ten prompts, at least one with three obligations, one with an unknown fee, two clarifications (one necessary, one unnecessary), and one multi-turn follow-up. Replay two candidates per prompt, include one exact omission and one direct but unsupported answer, and have a peer or a second blind pass label four pairs. Preserve each review span and explain disagreements. Report denominators; an empty evaluation slice is unmeasured, not 100%.

### Quiz

**1. Which example can be relevant and incorrect?**
- A. Directly naming an invented fee.
- B. Rejecting a missing question.
- C. Describing weather.
- D. An empty response.

**2. When should obligations be labeled?**
- A. After choosing a preferred answer.
- B. Before evaluating candidates.
- C. Only after deployment.
- D. Only for incorrect facts.

**3. Does repeating an input keyword resolve the obligation?**
- A. Always.
- B. If repeated twice.
- C. Only if it actually addresses the requirement.
- D. Only when long.

**4. The current policy doesn't specify the fee. What can satisfy the information requirement?**
- A. “It's free.”
- B. Omit it.
- C. Invent a range.
- D. State that the policy doesn't specify it.

**5. When can a clarifying question complete the current turn?**
- A. Never.
- B. If the missing fact can change the answer and the question is focused.
- C. Whenever the bot is unsure.
- D. If it adds a request for any file.

**6. What should accompany a high overall full rate?**
- A. Slice counts and separate correctness failures.
- B. A claim that every case passed.
- C. No counts.
- D. A longer answer template.

<details>
<summary>Answer key and explanations</summary>

1. **A.** It targets the request, but invents information.
2. **B.** Independent expectations prevent rewriting the target to match the candidate.
3. **C.** An actual resolution or justified fallback matters, not token overlap.
4. **D.** An honest unknown can satisfy an information request.
5. **B.** Asking only a needed question is a valid current-turn response.
6. **A.** Aggregates can hide omissions or independently critical errors.

</details>

### Answer aloud

1. How would you design a QA rubric for a customer message with three separate questions? Explain how you audit reviewer labels.
2. Give one case where a relevant and complete response is wrong, and one where a correct response is irrelevant.
3. Relevance improved but users complain. Which slices and separate oracles would you check first?

### Self-assessment

- [ ] Define the reviewed obligations before reading outputs.
- [ ] Demonstrate a full but wrong answer, a correct but incomplete answer, and a necessary clarification.
- [ ] Run the independent scorer and verify ten prompts with reviewed evidence and slice counts.
- [ ] Score at least **5 out of 6** and answer the three interview questions.
- [ ] Never mark an answer fully satisfying when an essential obligation is absent.

[Back to the workbook](#practice)

---

## Lesson 4

[Review Faithfulness to retrieved context](4_Faithfulness_to_Retrieved_Context.md)

### Build an evidence and replay matrix

Develop `practice_faithfulness.py` without copying the worked scorer. Define one full independent fixture record per replay.

```python
def record(case_id, approved, candidates, delivered, input_facts, answer):
    # TODO: preserve the exact delivered excerpt and version per passage.
    # TODO: attach reviewed atomic claims and evidence spans separately.
    raise NotImplementedError

def compare_reviewed(item):
    # TODO: validate all supporting references and label conflicts.
    # TODO: count evidence types and set None when there is no valid score.
    # TODO: report correctness separately and point to the first broken layer.
    raise NotImplementedError
```

**Acceptance:** Write eight cases, including correct current context, faithful stale answer, wrong answer with current context, missing context, missing claim, conflicting sources, candidate dropped during assembly, and two clauses with partial support. Provide exact excerpts, reviewed labels and a reason per claim; show how a nullable score is rendered. File two short defect reports at different layers with controlled replays. Use synthetic records only.

### Quiz

**1. Which text is compared with emitted claims for this lesson's faithfulness rubric?**
- A. All indexed docs.
- B. The exact delivered context with permitted input facts.
- C. Any approved document.
- D. Only the citation title.

**2. Can a faithful answer violate current policy?**
- A. Yes, when delivered evidence is stale.
- B. Never.
- C. Only without claims.
- D. Only when quoting nothing.

**3. What should an empty delivered context score be here?**
- A. 1.0.
- B. 0.5.
- C. `None` with a separate no-context state.
- D. A guessed score.

**4. Why split an answer sentence into claims?**
- A. To force every sentence to pass.
- B. To count words.
- C. To eliminate raw evidence.
- D. One clause can be supported while another is not.

**5. Which boundary is suspect if search selected the right text but the actual request dropped it?**
- A. Request assembly.
- B. Only the approved policy.
- C. Always the model.
- D. No boundary.

**6. Does 1/1 supported claims prove a two-part user request was fully answered?**
- A. Yes.
- B. No; measure required-part coverage separately.
- C. Only in setup.
- D. Only with a newer index.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Returned candidates and actual input can differ.
2. **A.** Faithfulness measures agreement with provided context, not validity under the latest source.
3. **C.** Missing context is a separate diagnostic state, with fallback tested independently.
4. **D.** Material claims need individual oracles.
5. **A.** Capturing both snapshots shows loss after retrieval.
6. **B.** Faithfulness can't detect an obligation that was never mentioned.

</details>

### Answer aloud

1. Explain a controlled reproduction where you hold the delivered text constant while varying model version. What must stay paired?
2. A generated answer cites an archived policy accurately. Which checks are green or red, and who owns your first investigation?
3. How would you handle no evidence, source conflict and a critical unsupported transaction claim in a single release report?

### Self-assessment

- [ ] Capture approved, retrieved and delivered sources as separate objects.
- [ ] Correctly label stale, contradicted, insufficient and conflicting examples.
- [ ] Never use a missing-context or no-claim state as a perfect score.
- [ ] Submit the eight-case matrix and two distinct defect reproductions.
- [ ] Score at least **5 out of 6** and answer the three interview questions.

[Back to the workbook](#practice)

---

## Lesson 5

[Review Robustness and regression testing](5_Robustness_Perturbations_and_Regression_Testing.md)

### An offline robustness gate

Create `robustness_cases.py` and `test_robustness.py`. Start with the approved inclusive day-30 policy. Design four families:

1. Wording only: two ordinary phrasing variants with identical facts.
2. Material boundary: one known day-30 case and one day-31 case.
3. Missing or stale context: one clarification case and one wrong policy version fixture.
4. Delivery: one missing response and one recovered response with a distinct attempt ID.

#### Starter template

```python
def classify_pair(pair, observed):
    # TODO: check expected relation and each case's independent decision.
    raise NotImplementedError

def audit_case_coverage(manifest, records):
    # TODO: distinguish missing, duplicate, unexpected, and unscored records.
    raise NotImplementedError

def summarize_regressions(manifest, baseline, candidate):
    # TODO: compare by stable IDs, separating critical changes from ordinary ones.
    raise NotImplementedError
```

#### Expected behavior

- Equivalent phrasing with the same supported conclusion passes.
- Two answers that agree on the wrong decision fail.
- A valid material change to day 31 must flip the decision in the correct direction.
- A missing or unscored attempt cannot become green, even if a retry later returns.
- A critical invented action must block the synthetic gate even if a different case improves.
- Demonstrate one case where an aggregate number would hide the observed issue.

Submit the case manifest, offline replay results, and a short report about what your test does **not** establish. For example, this harness does not measure actual model accuracy, latency, or generalization to people outside the fixture set.

### Quiz

**1. Two paraphrases keep all facts unchanged. What should the test expect?**
- A. Identical sentence
- B. Same business decision and evidence requirement
- C. Different result each time
- D. No assertion

**2. The delivery age changes from day 30 to 31. What is the useful regression expectation?**
- A. No behavior should ever change
- B. Retry until eligible
- C. Flip from eligible to ineligible under this policy
- D. Compare text length

**3. Two answers agree in the same wrong way. What detects this?**
- A. Check each answer against an independent expected label
- B. Check only their equality
- C. Count punctuation
- D. Remove the case

**4. A provider timeout is not an ineligible decision. What is it?**
- A. Proof of an invalid order
- B. A passing result
- C. An expected refusal in all cases
- D. Missing decision evidence that needs an incomplete/fallback policy

**5. Candidate and baseline pass the same number, but a critical case regresses. What should the gate do?**
- A. Proceed
- B. Block or escalate per the predefined critical rule
- C. Delete the case
- D. Require identical prose instead

**6. A report contains the same attempt ID twice. What should you do?**
- A. Count it twice as evidence
- B. Delete the first record silently
- C. Flag the duplicate and reconcile against the manifest
- D. Declare success if one was green

<details>
<summary>Answer key and explanations</summary>

1. **B.** Invariance is about meaning and evidence, not exact phrasing.
2. **C.** This is a real fact change, so the result must change in the correct direction.
3. **A.** Relational equality alone cannot establish correctness.
4. **D.** Record the operational failure separately from business behavior.
5. **B.** A critical gate cannot be replaced by an average.
6. **C.** Manifest alignment is necessary before aggregation.

</details>

### Answer aloud

1. Describe a test pair that should stay invariant and a pair that should change. What would prevent a consistently wrong model from passing?
2. Your evaluation improves in aggregate but certain missing-context cases regress. What would you report and what would you do before approving the change?
3. How would you use attempt IDs to distinguish a timeout, retry, duplicate ingestion, and confirmed result?

### Self-assessment

- [ ] Design both invariant and expected-change pairs with independent correct labels.
- [ ] Separate operational absence from wrong observed decisions.
- [ ] Show a missing case, duplicate, and a critical regression in the replay.
- [ ] Submit the exercise with transparent case-level results and a clear stop condition.
- [ ] Score at least **5/6** and explain all three open questions.

[Back to the workbook](#practice)
