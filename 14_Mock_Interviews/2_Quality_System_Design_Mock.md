# 2. Quality system design mock

[Previous](1_Python_Coding_Mock.md) · [Day 14 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_GenAI_Quality_Scenario_Mock.md)

## How would you begin “Design testing for an AI support assistant”?

Begin by asking what the assistant may do and which mistakes would hurt a customer. For a read-only chat assistant, giving the wrong person's order status is more serious than choosing an awkward greeting. Draw one request path and attach a check to each point.

| Interview situation | How to respond |
|---|---|
| The scope is unclear | Ask whether it can change orders, which channels are supported and how success is recorded. |
| The interviewer asks where to automate | Check deterministic mappings in unit tests, contracts at interfaces and a few critical customer journeys end to end. |
| There is time for only one failure demo | Use two orders with identical status. Verify which ID was requested and displayed. |

**Try it yourself**

The chatbot says “I connected you to an agent.” What should you draw next?

**Check your reasoning**

Add a link to the handoff service. A request to join a queue and an agent connection are different events. Match a connection record to the active attempt.

### A sample interview answer

> I would clarify supported actions, draw one user journey and rank the failure modes. For each critical risk I would name the expected result, an independent observation and the lowest-cost reliable check. I would close with release criteria and what remains untested.

---

## Coached practice

Use the chat example as a rehearsal. In the 35-minute workbook round, draw the diagram from scratch and explain each arrow before listing tools.

**Prerequisites:** Day 3 test architecture, Days 6–11 GenAI evaluation and traces, and Days 12–13 conversational QA and release planning.

**Setup:** A timer, a plain-text editor or paper, and Python 3.10+ for one optional offline simulation. No real service, identity, model or integration is used.

## 1. How a design interview is scored

A useful design gives the interviewer a way to challenge a decision. For example, explain which defect would escape an API-only suite and how a customer journey test could catch it.

Try opening with “I’d clarify what the customer should see when the service succeeds or fails. Then I’d draw the workflow and show which failures should stop the release.”

Let the interviewer redirect you toward time, scale or an incident. For a question about your experience, explain the API, SQL, Python or agent checks you personally performed. Keep the fictional design separate.

| Phase | Time | Deliverable |
|---|---:|---|
| Review how to scope | 10 min | Four strong questions |
| Worked chat design | 20 min | Diagram, oracles and gate |
| Blind voice design | 35 min | Independent design and incident response |
| Score and revise | 15 min | Evidence gap, decision weakness and a tighter redo |

## 2. Build the design in five moves

### 2.1 Ask questions that change the design

Ask who uses the product, what action or information it promises, and which state is authoritative. Ask what happens when required evidence is missing or a user changes their mind mid-turn. Ask which latency and release constraints are real. Do not spend ten minutes interviewing the interviewer about harmless presentation details. Write down the assumptions you will make if answers aren't available.

Examples: “Can a status query start before a correction is finalized?” “Does handoff mean a request was sent, or a queue accepted it?” “Are chat and voice independently deployable?” These answers change oracles and gate scope. “What dashboard framework do you prefer?” may matter later, but won't clarify correctness.

### 2.2 Draw a small map with observable state

The shortest useful diagram connects input to outcome and marks where evidence comes from. Label the authoritative sources, not only the components.

For a status read, separate user-facing transcripts from an independent record of adapter arguments and actual returned status. For a policy answer, preserve the exact reference version and passage the test expects, plus the material actually provided to the system.

### 2.3 Pick failures by severity and evidence

For each top risk, answer: what would be wrong for a person, what must be true to prove it, what controlled case reveals it, and which owner can fix it? A wrong order status has a different impact from a harmless wording variation. “The AI answered confidently” does not prove a fact or operation.

### 2.4 Assign a test layer, cadence and fixture boundary

Use deterministic component checks for state and transforms, contract/integration checks for wiring and side effects, and selected end-to-end flows to prove what reaches a user. Calibrated quality evaluation can score semantically valid phrasing, but it cannot replace an identity or state oracle.

Make run identifiers and data isolation explicit. Put fast necessary evidence on PR, approved integrations on staging or a pinned environment, and sufficiently broad stochastic evaluation on an appropriate pre-release cadence.

### 2.5 State a release rule with an owner

Give a blocker, an incomplete-evidence state and a narrowly scoped warning example. Identify who owns the final go/no-go. For a partial release, only propose withholding a surface if deployments and evidence are actually separable.

Outline an observable rollback trigger and the last known-good scope. “Everything is green” is less useful than “the critical ID and completion checks passed for these two cohorts with complete evidence.”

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

**Status after correction:** The user first selects O1 then corrects to O2. The active turn and expected ID are fixed by the test. The recorder captures both referenced order IDs plus the result's turn.

An older response must not overwrite the new status. A lucky match, where O1 and O2 both say settled, cannot prove the right order was read. Use an equal-status wrong-ID control so the test fails for that reason.

| Risk | Synthetic control | Evidence to require | First useful layer |
|---|---|---|---|
| Old order survives correction | O1 response arrives after active O2 | Event turn, actual requested ID, final rendered ID | State-machine check and selected UI journey |
| Correct lookup but wrong status shown | Stub returns pending, message says settled | Recorder result paired to the transcript | Local integration |
| Wrong returns window | New reference changes deadline | Approved reference, retrieved revision, factual assessment | Deterministic policy fixture and evaluated phrasing |
| Missing result claimed complete | Lookup returns unknown/time limit | Observer records no verified outcome, reply stays honest | Adapter contract and end-to-end exception path |
| Locale omitted from required suite | Dataset has only first locale | Required-case manifest and observed coverage | Evaluation aggregation |

### Guided diagnosis

If a stale order status appears, determine the active turn first; align it with the lookup arguments; then inspect which response was used by rendering. Don't label it a failed retrieval if the recorder proves that O2 was correctly read and an old rendering callback replaced the result.

If you lack records, classify the outcome as unverified and ask for the missing boundary evidence. Retain fixtures and sanitized correlation IDs, not private transcripts.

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

The rule checks recorder existence before making claims, compares the active turn to the observed result, and then compares the requested identity to both independent and user-facing evidence.

A name like “verified” applies to this small scenario only. There could still be an untested display formatting, accessibility, or data freshness defect. A reviewer should ask which contract a passing outcome actually covers.

### Pause and predict

Would moving all of these checks to the browser add certainty? Not automatically. A browser can confirm the visible result, but may not observe enough to distinguish a stale input, an older asynchronous response and a display defect. Pin a small number of high-value full journeys; keep failure explanations close to the responsible boundary.

[Open the timed mock and quiz](Practice.md#lesson-2)

[Previous](1_Python_Coding_Mock.md) · [Day 14 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_GenAI_Quality_Scenario_Mock.md)
