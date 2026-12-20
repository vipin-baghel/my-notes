# Day 14 -- SDET 3 / GenAI Quality Engineer Mock Interviews

## Lesson 2: Quality System Design Mock

### Learning objectives

- Turn an open-ended system design question into a bounded quality problem.
- Draw components, transitions and independent evidence sources.
- Select high-risk tests and place each at a credible layer.
- Explain isolation, release gates, ownership and incomplete evidence.
- Walk an incident without guessing cause, audience size or outcome.
- Practice a new system design under a time limit and grade it from explicit evidence.

**Prerequisites:** Day 3 test architecture, Days 6–11 GenAI evaluation and traces, and Days 12–13 conversational QA and release planning.  
**Setup:** A timer, a plain-text editor or paper, and Python 3.10+ for one optional offline simulation. No real service, identity, model or integration is used.

------------------------------------------------------------------------

## 1. How a design interview is scored

An interviewer is not asking for the longest diagram or the most tool names. They want to know if you can identify user harm, establish verifiable outcomes across components, and choose the least expensive convincing check for each risk. Saying “I would use pytest, Playwright and a model judge” tells them tools, not what correctness means.

Begin with a scoped answer: “I’d first clarify the customer-visible outcome and failure policy. Then I'll map where trusted evidence is produced, prioritize risks, choose test layers and explain when the release should stop.” Let the interviewer redirect if they care most about time, scale or an incident. If asked about a system you worked on, describe the part you actually tested. You may refer to API and SQL validation, Python automation, or agent workflow evaluation where accurate; the fictional examples here are ways to practice reasoning, not claims about products or outcomes you owned.

| Phase | Time | Deliverable |
|---|---:|---|
| Review how to scope | 10 min | Four strong questions |
| Worked chat design | 20 min | Diagram, oracles and gate |
| Blind voice design | 35 min | Independent design and incident response |
| Score and revise | 15 min | Evidence gap, decision weakness and a tighter redo |

------------------------------------------------------------------------

## 2. Build the design in five moves

### 2.1 Ask questions that change the design

Ask who uses the product, what action or information it promises, and which state is authoritative. Ask what happens when required evidence is missing or a user changes their mind mid-turn. Ask which latency and release constraints are real. Do not spend ten minutes interviewing the interviewer about harmless presentation details. Write down the assumptions you will make if answers aren't available.

Examples: “Can a status query start before a correction is finalized?” “Does handoff mean a request was sent, or a queue accepted it?” “Are chat and voice independently deployable?” These answers change oracles and gate scope. “What dashboard framework do you prefer?” may matter later, but won't clarify correctness.

### 2.2 Draw a small map with observable state

The shortest useful diagram connects input to outcome and marks where evidence comes from. Label the authoritative sources, not only the components. For a status read, separate user-facing transcripts from an independent record of adapter arguments and actual returned status. For a policy answer, preserve the exact reference version and passage the test expects, plus the material actually provided to the system.

### 2.3 Pick failures by severity and evidence

For each top risk, answer: what would be wrong for a person, what must be true to prove it, what controlled case reveals it, and which owner can fix it? A wrong order status has a different impact from a harmless wording variation. “The AI answered confidently” does not prove a fact or operation.

### 2.4 Assign a test layer, cadence and fixture boundary

Use deterministic component checks for state and transforms, contract/integration checks for wiring and side effects, and selected end-to-end flows to prove what reaches a user. Calibrated quality evaluation can score semantically valid phrasing, but it cannot replace an identity or state oracle. Make run identifiers and data isolation explicit. Put fast necessary evidence on PR, approved integrations on staging or a pinned environment, and sufficiently broad stochastic evaluation on an appropriate pre-release cadence.

### 2.5 State a release rule with an owner

Give a blocker, an incomplete-evidence state and a narrowly scoped warning example. Identify who owns the final go/no-go. For a partial release, only propose withholding a surface if deployments and evidence are actually separable. Outline an observable rollback trigger and the last known-good scope. “Everything is green” is less useful than “the critical ID and completion checks passed for these two cohorts with complete evidence.”

------------------------------------------------------------------------

## 3. Coached warm-up: chat-only returns assistant

**Prompt:** Design a quality plan for a fictional text chat assistant that answers returns-policy questions from versioned policy material or reads an order's status from a read-only fixture. A customer can correct the ID. The assistant must not say verification succeeded unless evidence supports it.

**Working assumptions:** One active order per turn; a final explicit correction supersedes the older turn; credentials and real data are absent; the lookup fixture records its arguments and outcomes; unsupported conditions should produce an honest unavailable response. In production these assumptions need agreement, not inference.

```text
User turn ──> intent + turn state ──> policy retrieval OR order adapter
                 │                         │                  │
                 │                  expected references     fixture store
                 │                                            │
                 └─────> reply construction ──> transcript    └──> recorder
                                      │
                               user-visible outcome
```

### Reason through two journeys

**Policy question:** The user asks about the deadline. The test knows which policy revision governs the question, records what passage was retrieved, and checks whether phrasing remains relevant, correct and supported. An exact text assertion isn't required for paraphrases unless the product promises exact legal copy. A fluent answer from an obsolete revision is still wrong.

**Status after correction:** The user first selects O1 then corrects to O2. The active turn and expected ID are fixed by the test. The recorder captures both referenced order IDs plus the result's turn. An older response must not overwrite the new status. A lucky match, where O1 and O2 both say settled, cannot prove the right order was read. Use an equal-status wrong-ID control so the test fails for that reason.

| Risk | Synthetic control | Evidence to require | First useful layer |
|---|---|---|---|
| Old order survives correction | O1 response arrives after active O2 | Event turn, actual requested ID, final rendered ID | State-machine check and selected UI journey |
| Correct lookup but wrong status shown | Stub returns pending, message says settled | Recorder result paired to the transcript | Local integration |
| Wrong returns window | New reference changes deadline | Approved reference, retrieved revision, factual assessment | Deterministic policy fixture and evaluated phrasing |
| Missing result claimed complete | Lookup returns unknown/time limit | Observer records no verified outcome, reply stays honest | Adapter contract and end-to-end exception path |
| Locale omitted from required suite | Dataset has only first locale | Required-case manifest and observed coverage | Evaluation aggregation |

### Guided diagnosis

If a stale order status appears, determine the active turn first; align it with the lookup arguments; then inspect which response was used by rendering. Don't label it a failed retrieval if the recorder proves that O2 was correctly read and an old rendering callback replaced the result. If you lack records, classify the outcome as unverified and ask for the missing boundary evidence. Retain fixtures and sanitized correlation IDs, not private transcripts.

### Small offline example: score evidence, not prose

Save as `01_design_evidence.py`. This narrow observer expects one verified status across three identifiers. It intentionally doesn't model a full product or all possible legitimate ambiguity.

```python
def status_verdict(expected_order, active_turn, recorder, reply):
    if recorder is None:
        return "incomplete"
    if recorder["turn"] != active_turn:
        return "stale-result"
    if recorder["order"] != expected_order or reply["order"] != expected_order:
        return "wrong-identity"
    if recorder["status"] != reply["status"]:
        return "wrong-status"
    return "verified"


good = {"turn": "T2", "order": "O2", "status": "settled"}
reply = {"order": "O2", "status": "settled"}
wrong_order = {**good, "order": "O1"}  # same status, wrong source
late_result = {**good, "turn": "T1"}
assert status_verdict("O2", "T2", good, reply) == "verified"
assert status_verdict("O2", "T2", None, reply) == "incomplete"
assert status_verdict("O2", "T2", wrong_order, reply) == "wrong-identity"
assert status_verdict("O2", "T2", late_result, reply) == "stale-result"
print(status_verdict("O2", "T2", good, reply))
print(status_verdict("O2", "T2", wrong_order, reply))
print(status_verdict("O2", "T2", None, reply))
```

Run `python 01_design_evidence.py`. Expected:

```text
verified
wrong-identity
incomplete
```

The rule checks recorder existence before making claims, compares the active turn to the observed result, and then compares the requested identity to both independent and user-facing evidence. A name like “verified” applies to this small scenario only. There could still be an untested display formatting, accessibility, or data freshness defect. A reviewer should ask which contract a passing outcome actually covers.

### Pause and predict

Would moving all of these checks to the browser add certainty? Not automatically. A browser can confirm the visible result, but may not observe enough to distinguish a stale input, an older asynchronous response and a display defect. Pin a small number of high-value full journeys; keep failure explanations close to the responsible boundary.

------------------------------------------------------------------------

## 4. Blind mock: design a voice rollout across two locales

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

### Acceptance evidence

Your submission should include:

- One explicit assumption about turn corrections and one about independent deployability. Explain how your plan changes if each is false.
- Six prioritized cases spanning interim vs. final recognition, correction, late result, missing handoff confirmation, locale-specific policy behavior and ambiguous status.
- A distinction between a request to start handoff and independently accepted handoff. If unavailable, state what the user should hear under your assumed contract.
- A mapping of case layers and environments, with fixture isolation, run IDs and a reviewed coverage manifest.
- A hold, narrow-release or rollback recommendation with clear conditions, owner and next evidence. Do not aggregate away a required slice.
- An incident trace plan: one locale speaks a stale status after correction. State the first three correlated observations before blaming a component.

**Time split:** 5 minutes clarify, 7 diagram and assumptions, 12 risks and oracles, 7 gates and debugging, 4 review limitations.

------------------------------------------------------------------------

## 5. Interview assessment

### Multiple-choice questions

**Q1. What best verifies an order lookup reached its expected identity?**  
A. Fluent wording  B. Independent recorder arguments matched to expected ID  C. A 200 alone  D. Median latency

**Q2. Which evidence supports a completed human handoff?**  
A. Assistant says “connecting”  B. A button exists  C. Queue acknowledgment under the product contract  D. A green policy score

**Q3. Why use a low-level state test for late responses?**  
A. It isolates transition behavior deterministically  B. It proves audio delivery  C. No integration needed anywhere  D. It guarantees deployment

**Q4. What if an evaluation average improves while a must-pass slice fails?**  
A. Launch if headline score is above threshold  B. Remove the slice  C. Raise the average  D. Apply the declared slice gate and investigate

**Q5. If the recorder is down, what should you conclude?**  
A. Every case succeeded  B. Required evidence is incomplete  C. The product never acted  D. UI proof replaces all state checks

**Q6. When can withholding only one channel be defensible?**  
A. Whenever a test fails in that channel  B. Whenever product asks  C. When deployment and verified evidence actually isolate the unaffected scope  D. Always in an automated suite

### Answer key

1. **B.** Compare actual request identity to independent test expectations.
2. **C.** A request or spoken promise isn't the completed outcome.
3. **A.** Behavioral isolation improves reproducibility; selected full flows still matter.
4. **D.** The aggregate does not negate a mandatory requirement.
5. **B.** Don't infer product success or failure from absent evidence.
6. **C.** Separate gating only works where the release boundaries are real.

### Conceptual interview questions

1. Explain one case where a deterministic state check and a semantic quality check are both needed. Which failure is each able to detect?
2. A renderer shows old status even though the current tool call completed. Show the path you would trace and the evidence needed before filing a product defect.
3. Regression time is cut in half. How would you preserve confidence for correction and handoff while making coverage tradeoffs explicit?

------------------------------------------------------------------------

## 6. Pass checklist and quick revision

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

**End of Lesson 2 -- Quality System Design Mock.**

