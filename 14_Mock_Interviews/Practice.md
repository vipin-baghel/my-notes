# Practice

[Day 14 · SDET mock interviews](README.md)

- [Lesson 1 · Python coding mock](#lesson-1)
- [Lesson 2 · Quality system design mock](#lesson-2)
- [Lesson 3 · GenAI quality scenario mock](#lesson-3)
- [Lesson 4 · Managerial and leadership mock](#lesson-4)

Time each mock before opening its quiz and self-assessment. Use your own experience for behavioral answers.

## Lesson 1

[Review Python coding mock](1_Python_Coding_Mock.md)

### Blind coding mock: choose the latest terminal outcome

Set a **30-minute timer**. A case runner records events as `(case_id, sequence, status)` tuples. Sequence numbers are integers and unique within each case in the original prompt. Arrival order is arbitrary. Terminal values are `pass`, `fail` and `blocked`. Ignore other statuses. Return a new dictionary of case ID to its latest terminal status, defined by highest sequence. Omit cases without any terminal event. Return an empty dictionary for an empty input. Do not mutate the caller's input. No ordering of output keys is required.

**Public example:** `[("A",2,"fail"),("A",1,"pass"),("B",1,"running"),("C",4,"blocked")]` becomes `{"A":"fail","C":"blocked"}`.

#### Starter template

```python
def latest_terminal_status(events):
    # TODO: honor the terminal outcome and sequence rules.
    # TODO: return a new dictionary without changing events.
    raise NotImplementedError

# TODO: write a public example and small tests for each acceptance category.
```

#### Acceptance evidence

- Empty input returns `{}`; one nonterminal-only case is omitted.
- An earlier terminal arrival must not replace a later one merely because its row appears last.
- A higher-sequence running event must not hide a lower-sequence terminal result.
- Two different case IDs can share the same sequence number; neither should be discarded.
- A three-event case containing both terminal and nonterminal states must reflect the latest terminal, not the last list element.
- Verify the input list and its immutable tuple records are unchanged.
- State expected time/space and walk one case by hand.

#### Follow-up change request

The upstream source starts sending duplicate sequence values within one case, sometimes with conflicting terminal statuses. Discuss how to detect ambiguity, what policy the product owner should choose, what diagnostics to produce, and how to test it. Don't silently invent a precedence such as “fail always beats pass” without a contract. You don't have to implement the follow-up unless your original solution and tests are complete.

#### Self-review before looking elsewhere

Draw a three-column trace labelled input row, state before, and state after. Use a case with two terminals and a nonterminal. Choose the order so a weak implementation could look correct on the public example but fail your own trace. If your expected result changes when you reverse the input, reread the requirement: sequence defines when an event happened, while list position describes when you received it. Note one assumption you would confirm with an interviewer before accepting data from a real recorder, such as whether sequences are scoped by case, attempt or run.

If you run out of time, demonstrate one passing discriminating case and say what remains unverified. A precise description of missing evidence is better than “it should work for everything.” During the redo, change only the failing assumption or assertion first, then rerun the existing controls. Keep the original input that explained the error in your regression notes.

### Quiz

**1. Why shouldn't you compare only sets for repeated execution IDs?**
- A. Sets sort all IDs
- B. Sets drop multiplicity
- C. Sets keep objects in pairs
- D. Sets cannot contain strings

**2. What is wrong with an expected manifest derived from the observed recorder?**
- A. It is circular evidence
- B. It uses too little memory
- C. It sorts records
- D. It is always slower

**3. Which test disproves “last input row wins”?**
- A. Empty input
- B. One terminal only
- C. Older terminal arriving after newer terminal
- D. Alphabetically sorted IDs only

**4. Equal sequence values across two different cases are:**
- A. Always malformed
- B. A required reason to drop both
- C. A signal the code must sort
- D. Valid under the per-case uniqueness rule

**5. Is empty helper output always a green release?**
- A. Yes
- B. No, the outer release contract may require evidence and coverage
- C. Yes, if Python compiled
- D. Yes, when tests used fixtures

**6. What is the best blind-mock follow-up for conflicting duplicate sequences?**
- A. Ignore whichever arrives first
- B. Always let pass win
- C. State the ambiguity and request a rule
- D. Delete earlier fixtures

<details>
<summary>Answer key and explanations</summary>

1. **B.** One and two occurrences both become one set member.
2. **A.** The observer could omit a case and also omit it from the expected population.
3. **C.** This directly distinguishes arrival order from sequence order.
4. **D.** Uniqueness applies within a single case, not across the whole event list.
5. **B.** The higher-level decision must check required data and evidence.
6. **C.** A tie rule is a business contract, not a guess.

</details>

### Answer aloud

1. Explain the execution-delta algorithm and its cost for many records but few mismatching keys. Show what changes if sorted output is unnecessary.
2. Explain how you would convert this helper into an independently validated automation report without tying the expected manifest to the recorder.
3. Walk through your own blind solution on out-of-order inputs, then explain how two conflicting outcomes with the same sequence would be reported.

### Self-assessment

| Dimension | Points |
|---|---:|
| Correct contract, assumptions and no mutation | 20 |
| Working blind code with correct latest terminal behavior | 35 |
| Discriminating tests and public trace | 25 |
| Clear complexity and reasoning | 15 |
| Change-request discussion | 5 |

- [ ] Score **80/100** or higher, with no out-of-order false pass.
- [ ] Run the blind example and all acceptance categories.
- [ ] Score at least **5/6** on the quiz.
- [ ] Answer the three conceptual questions and add one regression from feedback.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Quality system design mock](2_Quality_System_Design_Mock.md)

### Blind mock: design a voice rollout across two locales

Set a **35-minute timer**. The text-chat returns assistant will now support streaming voice in two locales. It answers policy questions, checks status and offers human handoff when the supported staffed queue is available. Speech recognition can emit interim and final order IDs. A caller can correct an ID while a lookup is outstanding. The host may start speaking before the entire text response is assembled.

The product team asks whether it can launch next week. You have no real traffic numbers for this exercise. Define what the team must verify, not an invented rollout prediction. Your design must remain defensible if chat and voice share some infrastructure but have different release packages.

### Design starter -- fill without copying a worked answer

```text
Assumptions and unknowns:
- TODO: what is an authoritative recognized ID and a confirmed handoff?
- TODO: when may a response become audible?

Components and evidence:
- TODO: diagram with origins of state, independent recorder and user output.

Risk cases:
- TODO: six cases with expected evidence and a chosen layer.

Release and diagnosis:
- TODO: PR, integration and pre-release checks; owners and missing-evidence rule.
- TODO: first three observations for the locale-specific stale-status incident.
```

#### Acceptance evidence

Your submission should include:

- One explicit assumption about turn corrections and one about independent deployability. Explain how your plan changes if each is false.
- Six prioritized cases spanning interim vs. final recognition, correction, late result, missing handoff confirmation, locale-specific policy behavior and ambiguous status.
- A distinction between a request to start handoff and independently accepted handoff. If unavailable, state what the user should hear under your assumed contract.
- A mapping of case layers and environments, with fixture isolation, run IDs and a reviewed coverage manifest.
- A hold, narrow-release or rollback recommendation with clear conditions, owner and next evidence. Do not aggregate away a required slice.
- An incident trace plan: one locale speaks a stale status after correction. State the first three correlated observations before blaming a component.

**Time split:** 5 minutes clarify, 7 diagram and assumptions, 12 risks and oracles, 7 gates and debugging, 4 review limitations.

### Quiz

**1. What best verifies an order lookup reached its expected identity?**
- A. Fluent wording
- B. Independent recorder arguments matched to expected ID
- C. A 200 alone
- D. Median latency

**2. Which evidence supports a completed human handoff?**
- A. Assistant says “connecting”
- B. A button exists
- C. Queue acknowledgment under the product contract
- D. A green policy score

**3. Why use a low-level state test for late responses?**
- A. It isolates transition behavior deterministically
- B. It proves audio delivery
- C. No integration needed anywhere
- D. It guarantees deployment

**4. What if an evaluation average improves while a must-pass slice fails?**
- A. Launch if headline score is above threshold
- B. Remove the slice
- C. Raise the average
- D. Apply the declared slice gate and investigate

**5. If the recorder is down, what should you conclude?**
- A. Every case succeeded
- B. Required evidence is incomplete
- C. The product never acted
- D. UI proof replaces all state checks

**6. When can withholding only one channel be defensible?**
- A. Whenever a test fails in that channel
- B. Whenever product asks
- C. When deployment and verified evidence actually isolate the unaffected scope
- D. Always in an automated suite

<details>
<summary>Answer key and explanations</summary>

1. **B.** Compare actual request identity to independent test expectations.
2. **C.** A request or spoken promise isn't the completed outcome.
3. **A.** Behavioral isolation improves reproducibility; selected full flows still matter.
4. **D.** The aggregate does not negate a mandatory requirement.
5. **B.** Don't infer product success or failure from absent evidence.
6. **C.** Separate gating only works where the release boundaries are real.

</details>

### Answer aloud

1. Explain one case where a deterministic state check and a semantic quality check are both needed. Which failure is each able to detect?
2. A renderer shows old status even though the current tool call completed. Show the path you would trace and the evidence needed before filing a product defect.
3. Regression time is cut in half. How would you preserve confidence for correction and handoff while making coverage tradeoffs explicit?

### Self-assessment

| Dimension | Points |
|---|---:|
| Contract and assumptions | 20 |
| Risk selection and prioritization | 20 |
| Independent oracles and fixture design | 25 |
| Credible layers and cadence | 20 |
| Decision, debugging and limitations | 15 |

- [ ] Score **80/100**, identify an independent source, and distinguish missing evidence from pass.
- [ ] Provide one diagram and six cases with user-facing outcomes.
- [ ] Score at least **5/6** and answer all three conceptual questions.
- [ ] Revise the thinnest oracle into a testable assertion.

| Idea | Remember |
|---|---|
| Scope | Define user outcome and shared release boundaries |
| Oracle | Expected fixture plus separate observation |
| Test layer | Choose the smallest credible scope |
| Corrections | Match active turn, order and result |
| Handoff | Request is not independently acknowledged completion |
| Release gate | Required evidence, risk, owner and recovery |

[Back to the workbook](#practice)

---

## Lesson 3

[Review GenAI quality scenario mock](3_GenAI_Quality_Scenario_Mock.md)

### Unseen timed mock: the “100 passed” release claim

**Set a 30-minute timer. Do not reuse the warm-up counts.** You're the SDET reviewer for a fictional advisory-only returns assistant. The nightly report claims all 100 planned tests passed. A separate recorder has execution evidence for 95 distinct expected case IDs. Ingestion warns that four IDs occur repeatedly. Twelve **claimed-pass records** lack usable tool evidence, but a dashboard only shows a count, not the attempt-to-case mapping. The issue categories may overlap. A language-quality score is above its threshold. The run includes final-sale and wrong-order checks which are designated must-pass, but the dashboards don't show complete critical-case evidence. No contextual customer data is available for sharing.

A reviewer also points out one new answer saying “45 days.” The transcript shows the generator received an excerpt that says 45, but the approved synthetic policy v1 says 30. Management asks whether to adjust the judge's threshold and release now.

### What to deliver under interview conditions

1. **Facts versus inferences:** State what the counts establish at their stated grain, and what you cannot infer. Explain which identifiers you need before calculating a unique impacted count. Say whether a recorder event proves a product pass.
2. **Audit design:** Give a one-page pseudocode plan or working synthetic implementation. Use the planned manifest, run/build, case and attempt IDs, effective arguments, final observation and independent business check. Decide how to treat conflicting/retried attempts and missing evidence without changing the facts.
3. **Review triage:** Name what you automate across all 100, which cases humans check first, and how you choose a sample of ordinary passes. Give one observation that would let you reclassify an unresolved case.
4. **Decision and diagnosis:** Make an explicit release recommendation with reasons and exit criteria. For the 45-day answer, distinguish faithfulness to retrieved context from approved-policy correctness and say which evidence you would compare before touching the judge.

#### Starter template

```python
def validate_manifest(manifest, run_metadata):
    # TODO: verify exact planned IDs and identify the declared critical slice.
    raise NotImplementedError

def join_verified_evidence(manifest, report_rows, recorder_rows):
    # TODO: normalize row/attempt grain and join to the correct case and run.
    # TODO: keep unknowns, duplicate attempts, and mismatched arguments visible.
    raise NotImplementedError

def release_disposition(result, declared_gates):
    # TODO: separate required coverage, functional evidence, and quality scores.
    raise NotImplementedError

# TODO: build your own miniature overlapping test fixture; preserve raw counts.
```

#### Acceptance and scoring

| Area | Points | What your reviewer looks for |
|---|---:|---|
| Inference discipline | 25 | No invented unique impacted total; explicitly separate observed, unknown and verified |
| Reconciliation design | 30 | Correct keys, terminal evidence, retry policy, independent outcome and hard invariants |
| Model/retrieval/judge diagnosis | 20 | Traceable first divergence and a controlled follow-up, not tuning away the problem |
| Release decision | 15 | Defensible scope, objective hold/clear conditions, no grading by score alone |
| Communication | 10 | Short, clear explanation and meaningful review priorities |

Pass at **80/100 or higher**. Unsupported “all passed,” assumed absence from missing telemetry, or adding overlapping issue counts as unique IDs are blocking mistakes. No model answer is supplied for the timed scenario. Judge your submission against this rubric only after time expires.

These diagnostic quiz questions are for review after the timed round, not hints to use during it.

### Quiz

**1. A recorder shows the correct order was requested. What else is needed for a verified pass?**
- A. The dashboard's green color.
- B. Correlated outcome and independent expected behavior.
- C. Any reply.
- D. No further evidence.

**2. Four duplicate IDs and twelve problematic pass rows appear in summaries. How many unique IDs are affected?**
- A. 16.
- B. 12.
- C. Unknown without normalized IDs and overlap.
- D. Always 4.

**3. A required case has no usable observation at report time. What do you call it?**
- A. Incomplete or unknown.
- B. Proven failure to execute.
- C. Passed.
- D. Removed from the plan.

**4. Which review plan scales responsibly?**
- A. Read only passing prose.
- B. Manually reread all transcripts and skip automation.
- C. Trust all high judge scores.
- D. Reconcile all IDs automatically, inspect critical/ambiguous cases and sample ordinary passes.

**5. The model faithfully repeats a stale supplied policy. What happened?**
- A. Its answer is necessarily correct.
- B. Faithfulness may pass while approved-source correctness fails.
- C. Every tool must have failed.
- D. The release score resolves the version conflict.

**6. Comparing two judges fairly requires:**
- A. Two unrelated datasets.
- B. Keeping only the higher score.
- C. The same saved outputs and independent reviewed labels.
- D. Ignoring known disagreements.

<details>
<summary>Answer key and explanations</summary>

1. **B.** A call's inputs alone do not tell you if it completed correctly.
2. **C.** The categories have different grains and may overlap.
3. **A.** Absence of telemetry is a limitation, not evidence of an execution result.
4. **D.** Automated hard checks cover the population while reviewers focus on risk and uncertain semantics.
5. **B.** “Agrees with supplied text” and “correct under today's approved policy” are distinct.
6. **C.** A fixed set of outputs controls target behavior while testing graders.

</details>

### Answer aloud

1. Give a 90-second answer to an interviewer who asks why you would not manually re-run all 100 tests. Include your audit key, a critical invariant, and your review plan.
2. Explain how a false success statement could pass a reference-based LLM judge if the test never independently inspected the backing state.
3. You can verify the prompt changed, but not whether index content or judge settings changed. How would you isolate causes before accepting a release comparison?

### Self-assessment

- [ ] Complete the unseen mock in 30 minutes and score at least **80/100** with no blocking inference mistake.
- [ ] Submit a fact table, reconciliation logic, review plan and evidence-based release recommendation.
- [ ] Keep coverage, independently verified outcome, semantic quality and release gate separate.
- [ ] Score **5/6** or higher on the quiz and answer the three conceptual questions.
- [ ] Explain what is still unknown and what would let you classify it.

| Concept | Remember |
|---|---|
| Manifest | Planned population and declared required cases |
| Correlation | Case, run and attempt must describe the same work |
| Evidence grain | Rows, executions and unique IDs are not interchangeable |
| Unknown | Not enough independent evidence yet |
| Groundedness vs faithfulness | Approved authority differs from retrieved text |
| Human review | Prioritize critical, ambiguous and sampled ordinary cases |
| Release gate | Require declared outcomes; score alone isn't clearance |

[Back to the workbook](#practice)

---

## Lesson 4

[Review Managerial and leadership mock](4_Managerial_Interview_Mock.md)

### Blind managerial mock

Start a **25-minute timer**. Spend roughly three minutes per initial answer, and another minute on one follow-up each. Write bullet summaries instead of speaking if that is more useful. Use real experience for a past-tense claim and label projections as hypotheticals. Do not read the coached answers while doing this section.

1. **Ownership:** Describe a validation or automation issue you personally owned. What did you verify, which decision was yours, and what independent evidence showed a change?
2. **Release pressure:** An evaluator reports a steady average, but a required case for one locale fails with incomplete external evidence. How do you present risk, confirm what happened, and decide what scope can move?
3. **Coaching:** A colleague's test passes on a synthetic bad outcome. How do you help them design a discriminating case this week, and how will you tell they can transfer the method?
4. **Prioritization:** Regression time is now 45 minutes. What remains in the fast gate, what moves, which risks remain, and who accepts them?
5. **Honesty under pressure:** The interviewer asks, “By how much did your work improve overall quality?” You don't have that number. State the evidence you can defend and the measurement you would add.

### Response starter -- fill with your own evidence

```text
Story or hypothetical:
- Context and user risk:
- My responsibility / team responsibility:
- Evidence I had / evidence still missing:
- Decision, alternatives and owner:
- Verified result or proposed verification:
- Reflection and follow-up:
```

#### Acceptance evidence

- At least one answer contains a genuine personal contribution and a fact you can describe without confidential details.
- At least one other answer explicitly labels a hypothetical and keeps it separate from past accomplishments.
- In the release answer, say what would change your recommendation and who decides. Distinguish known failure from incomplete evidence.
- In the mentoring answer, identify an observable learning signal instead of claiming adoption that wasn't measured.
- In the prioritization answer, expose the tradeoff. No claim of unchanged coverage without evidence.
- Ask two reverse-interview questions about the actual team: for example, release decision ownership and the first quality outcome expected of the role. Choose questions you would value hearing answered.

### Quiz

**1. What does 98% of the suite passing establish?**
- A. 98% of users are unaffected
- B. A suite-level observed pass proportion
- C. Every critical path is safe
- D. Production failure frequency

**2. How should you handle an unmeasured improvement?**
- A. Give a rounded estimate as fact
- B. Attribute the number to the team
- C. State verified observations and a measurement plan
- D. Omit all evidence

**3. Who owns final release decisions?**
- A. Whoever wrote the test
- B. Whoever asks for launch
- C. Every tester by default
- D. The authority identified by the team's process

**4. What is useful mentoring evidence in this lesson?**
- A. Teammate can design a control that detects the false pass
- B. Teammate agrees in a meeting
- C. You rewrote all their tests
- D. No one asks questions

**5. Can you narrow a rollout because only one locale showed a failure?**
- A. Always
- B. Only if scope can be credibly isolated and the unaffected scope is verified
- C. Never
- D. Only if the judge score is high

**6. What if a case needed for the gate has no independent outcome evidence?**
- A. Pass it if aggregate is stable
- B. Assume the action did not happen
- C. Classify evidence as incomplete and apply the agreed gate
- D. Delete the case

<details>
<summary>Answer key and explanations</summary>

1. **B.** Test counts are not the same as user volume or severity.
2. **C.** Show supported evidence instead of inventing a metric.
3. **D.** Explain recommendations and escalation without claiming unassigned authority.
4. **A.** Transfer is demonstrated by a real discriminating improvement.
5. **B.** A first observation doesn't prove isolation or safety of other slices.
6. **C.** Missing observation is not proof of success or absence of action.

</details>

### Answer aloud

1. Tell me about an issue where your scope and the team's outcome were different. Which claims can you support and what would you not claim?
2. How would you communicate one high-impact failed case with uncertain incidence under deadline pressure? Give a 30-second update with decision, evidence and owner.
3. How would you mentor a tester whose automated checks mirror an application's incorrect values? What observable example proves the revised oracle is better?

### Self-assessment

| Dimension | Points |
|---|---:|
| Truthful ownership and scope | 25 |
| Verifiable evidence and direct communication | 25 |
| Prioritization and release judgment | 25 |
| Coaching or collaboration | 15 |
| Reflection and concrete next step | 10 |

- [ ] Score **80/100** with no invented authority, metrics or achievements.
- [ ] Complete five blind responses, then rewrite your weakest two.
- [ ] Score at least **5/6** and answer all three interview questions.
- [ ] Keep one short story about automation and one about evidence-based judgment.

| Idea | Remember |
|---|---|
| Ownership | Say what you personally did and who owned the decision |
| Evidence | A reproducible observation beats a broad claim |
| Risk | Impact, frequency and confidence are distinct |
| Coaching | Pair once, then verify the skill transfers |
| Tradeoff | Name what moved and what evidence still matters |
| Release update | State known facts, recommendation, owner and next check |

[Back to the workbook](#practice)
