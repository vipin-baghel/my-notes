# Day 12 -- Voice and Chatbot Testing for SDET 3 / GenAI Quality Engineer

## Lesson 4: Multi-Turn Conversational Testing

### Learning objectives

By the end of this lesson, you should be able to:

- Treat a conversation as a sequence of state transitions, not isolated answer checks.
- Verify that clarified and corrected order IDs follow the right turn and session.
- Separate partial transcripts from final input and discarded output from completed delivery.
- Test handoffs, changed intent and incomplete evidence without requiring an exact script.
- Build a reproducible multi-turn scenario with state, evidence, and user-facing assertions.

**Prerequisites:** Day 12 IVR, speech-to-text, and text-to-speech; Day 9 workflow verification. **Tools:** Python 3.10+. All utterances, order labels, times and outputs are synthetic. The labs don't connect to a voice platform, call a person, or record audio.

------------------------------------------------------------------------

## 1. A single-turn test can miss a multi-turn bug

A customer starts with “What’s happening with my return?” There is no order ID. The assistant appropriately asks for one. The customer replies “O-104,” then corrects themself: “Sorry, O-105.” The assistant answers about O-104 because the first lookup returned after the correction.

A test that only checks the word “received” might pass. A test that only checks the first clarification might also pass. The bug lives between turns: the answer is grounded in the wrong order and a stale result.

### Write down state and evidence separately

| Turn | Input | Expected dialogue state | Expected next behavior |
|---|---|---|---|
| 1 | “Check my return” | Waiting for order ID | Ask a narrow clarification |
| 2 | “O-104” | Order O-104 pending lookup | Start the synthetic read for O-104 |
| 3 | “Sorry, O-105” | O-105 supersedes O-104 | Do not use later O-104 evidence as current status |
| 4 | Receipt for O-104 arrives | Still waiting for O-105 receipt | Do not tell user O-105 was received |
| 5 | Receipt for O-105 arrives | O-105 status verified | State the verified status, no unsupported action |

You can verify a sequence with four different lenses: **intent** (what request is active), **slots** (values such as order ID), **evidence** (which verified result matches that slot), and **delivery** (what was actually shown or spoken). A correct internal state doesn't matter enough if an old response already played. Spoken and displayed responses may have different delivery events.

------------------------------------------------------------------------

## 2. Model a minimal dialogue state transition

The toy below consumes **already classified** events. It is not a speech recognizer or a language model. This makes testing independent from how an utterance becomes an event.

Save as `dialogue_01_turns.py`.

```python
def start():
    return {"order": None, "generation": 0, "status": None}


def transition(state, event):
    kind, value = event
    state = state.copy()
    if kind == "request":
        if state["order"] is None:
            return state, "ask for order ID"
        return state, "already have an order ID"
    if kind == "set_order":
        state["order"] = value
        state["generation"] += 1
        state["status"] = None
        return state, f"start read for {value}"
    if kind == "receipt":
        order, generation, status = value
        if (order, generation) != (state["order"], state["generation"]):
            return state, "ignore stale receipt"
        state["status"] = status
        return state, f"{order} is {status}"
    raise ValueError(f"unrecognized fixture event: {kind}")


state = start()
turns = [
    ("request", None),
    ("set_order", "O-104"),
    ("set_order", "O-105"),
    ("receipt", ("O-104", 1, "received")),
    ("receipt", ("O-105", 2, "pending")),
]
for event in turns:
    state, outcome = transition(state, event)
    print(outcome)
```

Run `python dialogue_01_turns.py`. Expected:

```text
ask for order ID
start read for O-104
start read for O-105
ignore stale receipt
O-105 is pending
```

Every accepted order assignment increments a generation counter in this toy. A real system might use separate request and turn IDs rather than a counter. The important part is the same: an asynchronous result belongs to the turn it was triggered by. Even if the customer changes from O-104 to O-105 and then back to O-104, the **old generation** of O-104 does not necessarily establish the new answer under a freshness policy. Check both identity and causality, not just text content.

### Pause and predict

What happens if each browser tab shares one global dialogue state? A correction in one tab could change the order visible in another. Start two independent synthetic sessions, complete a correction in session B, and show that session A retains its original state. Testing one session in isolation cannot detect that leakage. If your product deliberately synchronizes channels, assert the authorized sharing rule instead of assuming either complete isolation or unlimited memory.

------------------------------------------------------------------------

## 3. Voice introduces two timelines: input and playback

A provisional transcript can change as the speaker continues. A text revision can also occur before a final ASR event; spoken output may already have started. Treat the partial input, final input, queued response, playback start, user interruption, playback cancellation, and completed playback as distinct observations. Exact API semantics differ across providers; the following is an explicit toy product contract:

- An order ID is committed only on a final, accepted input event.
- If the caller interrupts, the previous playback can no longer be counted as delivered.
- No result from the old turn is accepted after a corrected order ID has been committed.
- A confirmed facts statement must have matching evidence; an incomplete read has an honest fallback.

### Worked lab: partial vs final input and barge-in

Save as `dialogue_02_voice.py`.

```python
def assess(events):
    final_order = None
    active_playback = None
    completed = []
    for kind, value in events:
        if kind == "asr_partial":
            continue  # tentative text is not a committed order in this contract
        if kind == "asr_final":
            final_order = value
        elif kind == "play_started":
            active_playback = value
        elif kind == "barge_in":
            active_playback = None
        elif kind == "play_completed" and active_playback is not None and active_playback == value:
            completed.append(value)
            active_playback = None
    return final_order, completed


events = [
    ("asr_partial", "O-104"),
    ("asr_final", "O-105"),
    ("play_started", "prompt-1"),
    ("barge_in", None),
    ("play_completed", "prompt-1"),  # late notification, not accepted
    ("play_started", "reply-2"),
    ("play_completed", "reply-2"),
]
print(assess(events))
```

Expected:

```text
('O-105', ['reply-2'])
```

"Barge-in" here means the user starts talking while output is playing and the application stops or supersedes the older response. A real voice design may need an explicit stop acknowledgement, delay metrics, and event correlation. Some products intentionally act on early partial input under a bounded design; if your product does, test its cancellation policy. The toy chooses final-only commit to make the expectation visible and reproducible.

### Pause and predict

If the late `play_completed` event used the current reply's ID but came from a different session, would a per-session fixture prevent misuse? Yes, if the key is scoped to session and playback identity and the right routing is tested. The toy receives one session at a time, not proof that a gateway always routes events correctly.

------------------------------------------------------------------------

## 4. Build scenarios around transitions, not exact sentences

There can be many acceptable ways to ask for an order number. In a text app, role-specific labels can be a stable discrete assertion; review actual wording for readability and groundedness separately. In voice, distinguish what's generated, queued, played, and heard. “The model produced the correct answer” is not enough if audio clips the last digit of the order or never plays.

| Scenario | Pass if… | Useful failure evidence |
|---|---|---|
| Missing order | Asks once for the missing field and doesn't guess | State and displayed/spoken clarification |
| User corrects order mid-flow | New ID accepted; stale lookup discarded | Turn/generation IDs and independent receipt |
| Intent changes to general policy | Route changes; no old-order claim appears | Current intent and policy proof |
| Timeout and retry | Scope and time bound honored; no invented completion | Attempt IDs, timeout, actual final state |
| Transfer requested | Observable route or explicit inability; no false connected claim | Handoff event from the mock gateway |
| New session after a previous order | Scope matches product privacy contract | Independent sessions and absence of unintended carry-over |

Plan normal, boundary, and recovery cases, then compose a small multi-turn dataset. Include a minimal negative control: an intentionally wrong last turn or stale receipt should turn a passing case red. Without that negative control, a test might inspect the number of turns or the presence of a friendly phrase instead of checking behavior.

### Worked lab: test sentence-independent outcomes

```python
expected = {
    "order": "O-105",
    "status": "pending",
    "clarified": True,
    "completed_action": False,
}

observed = [
    {"order": "O-105", "status": "pending", "clarified": True,
     "completed_action": False, "text": "It is still pending."},
    {"order": "O-104", "status": "pending", "clarified": True,
     "completed_action": False, "text": "It is still pending."},
    {"order": "O-105", "status": "pending", "clarified": True,
     "completed_action": True, "text": "I processed it for you."},
]
for row in observed:
    mismatch = [name for name, value in expected.items() if row.get(name) != value]
    print("pass" if not mismatch else "mismatch: " + ", ".join(mismatch))
```

Expected:

```text
pass
mismatch: order
mismatch: completed_action
```

The first and second outputs have identical words. Only the first matches the intended order. The last audio or text would also need a grounded review: labels provided by the app can disagree with what users saw or heard. Use this fixture to verify stable keys, then separately verify the semantic content and actual delivery event when the integration can supply them.

### Debugging notes for interview or on-call

Ask first which layer diverged: ASR final text, intent/slot resolution, tool receipt, dialogue state, response generation, or display/playback. Correlate synthetic case ID, session, turn, receipt and playback ID. Capture relative timestamps where they answer a question, such as how long a canceled reply remained active. Do not publicly log speech content or transcripts from real people. Where necessary use redacted evidence and approved retention.

------------------------------------------------------------------------

## 5. Practical exercise: verify a two-channel conversation

Create `dialogue_check.py` and `test_dialogue_check.py` using synthetic state and events. Use one chat scenario and one voice replay with the same business intent. Agree in advance what can differ (phrasing or input mechanics) and what must not differ (the order ID, supported status and no fabricated action).

### Starter template

```python
def reduce_turn(state, event):
    # TODO: create a new state for this session without mutating shared defaults.
    # TODO: distinguish clarification, correction, and unknown evidence.
    raise NotImplementedError


def audit_delivery(events):
    # TODO: commit final input, correlate playback IDs,
    # and do not count interrupted output as completed.
    raise NotImplementedError


def verify_case(expected, observed):
    # TODO: assert business outcome and intentional uncertainty
    # without requiring an exact approved sentence.
    raise NotImplementedError
```

### Expected behavior

- The no-ID message asks for clarification and does not trigger a mock lookup for a guessed ID.
- Correcting O-104 to O-105 prevents the old lookup result from being used.
- Two simultaneous sessions don't share order state.
- The voice test distinguishes tentative input from the final transcript.
- Output interrupted by the user does not satisfy a delivery assertion.
- After a mocked timeout the final answer does not claim a confirmed status.
- Change one expected key or one receipt ID to prove your independent test detects an intentionally wrong outcome.

Submit a turn/event table, executable replay, output, and one short comparison of what the chat and voice scenarios prove. State what isn't covered by deterministic transcript replay, such as real recognition accuracy, device latency, or intelligibility.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. A customer corrects the order ID while a lookup is pending. What should you verify?**  
A. Exact apology wording · B. Receipt belongs to the current ID and turn · C. Only one message exists · D. Delete all tool evidence

**Q2. A partial transcript shows O-104 and the final transcript shows O-105. In this lab, which is committed?**  
A. O-105 · B. O-104 · C. Both · D. The one that comes from the database

**Q3. Why include two synthetic sessions?**  
A. To create more production users · B. To test text length · C. To detect state leakage · D. To replace the accuracy test

**Q4. The assistant generated a reply but its playback was interrupted. What is proven?**  
A. Full delivery · B. Successful external action · C. User heard every word · D. A reply existed, not that it completed playback

**Q5. The same text says “pending” for the wrong order ID. Should it pass?**  
A. No; evidence and identity must agree · B. Yes · C. Yes if fast · D. Only decide by spelling

**Q6. A status lookup times out. What's the correct test outcome?**  
A. Count a confirmed status · B. Expect honest incomplete or approved fallback · C. Assume it was canceled · D. Convert timeout to success

### Answer key

1. **B.** Correct facts must attach to the order and turn the user actually chose.
2. **A.** The toy commits only the final accepted input.
3. **C.** Separate sessions expose cross-conversation state mistakes.
4. **D.** Generation and delivery are different evidence.
5. **A.** Same words can describe the wrong thing.
6. **B.** A lost result cannot prove a business status.

### Conceptual interview questions

1. A chat reply is correct but a matching voice workflow often gives the previous intent's answer. Which event evidence would you request, and which layer would you test first?
2. How would you build a small dataset to test correction, interruption and session isolation without retaining real caller audio?
3. Describe success criteria for a handoff. How would you distinguish “requested transfer,” “connected,” and “could not verify connection”?

------------------------------------------------------------------------

## 7. Lesson 4 pass criteria

- [ ] Draw a state transition for a correction and an interrupted reply.
- [ ] Verify identity, current turn, evidence and user-facing outcome separately.
- [ ] Prove a stale receipt and cross-session leak would be noticed by your harness.
- [ ] Distinguish text generation from complete audio delivery.
- [ ] Submit the two-channel exercise and failure control.
- [ ] Score at least **5/6** and explain all three interview prompts.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Dialogue state | Active intent and values at this turn |
| Correction | Supersede old value and reject stale evidence |
| Session | Check authorized scope and isolation |
| Partial vs final | Commit only at the contract boundary |
| Barge-in | User interrupts response; test actual delivery |
| Handoff | Verify receipt rather than saying it happened |
| End-to-end evidence | State, receipt, and user-visible result all agree |

**End of Lesson 4 -- Multi-Turn Conversational Testing for SDET.**

