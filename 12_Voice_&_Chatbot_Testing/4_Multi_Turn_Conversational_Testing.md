# 4. Multi-turn conversations

[Previous](3_Text_to_Speech_and_Audio_Testing.md) · [Day 12 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](../13_CICD_&_Leadership/1_CI_CD_Integration_for_QA.md)

## The user corrects an order ID. What if the old lookup returns last?

A **turn** is one step in the conversation. The app keeps state such as the active order and pending request. Model a correction as a change of state. A result for an earlier selection cannot replace the active answer just because it arrived later.

| What you observe | How to interpret it |
|---|---|
| The shopper asks for status without an ID | Ask for the missing ID. Do not invent one. |
| They enter O-104 and then correct it to O-105 | Mark O-105 as current. Associate each request with the selection that started it. |
| The O-104 reply arrives after O-105 | Discard it from the active response. In voice, also check that old audio stops playing. |

**Try it yourself**

The screen shows O-105 but the caller still hears O-104. Which check caught it?

**Check your reasoning**

The state check passed. The playback check failed. Match played frames to the current reply and inspect cancellation timing.

### A sample interview answer

> I write the expected state after each turn and deliberately deliver responses out of order. I check corrections, resets, interruptions and isolated sessions. For voice I verify both the active state and what actually played.

---

## Worked examples

Draw two lines, one for input and one for output. Mark when the final selection changes and when the previous reply is cancelled. Then match each event in the Python replay to one of those lines.

**Prerequisites:** Day 12 IVR, speech-to-text, and text-to-speech; Day 9 workflow verification.

**Tools:** Python 3.10+. All utterances, order labels, times and outputs are synthetic. The labs don't connect to a voice platform, call a person, or record audio.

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

Every accepted order assignment increments a generation counter in this toy. A real system might use separate request and turn IDs rather than a counter. The important part is the same: an asynchronous result belongs to the turn it was triggered by.

Even if the customer changes from O-104 to O-105 and then back to O-104, the **old generation** of O-104 does not necessarily establish the new answer under a freshness policy. Check both identity and causality, not just text content.

### Pause and predict

What happens if each browser tab shares one global dialogue state? A correction in one tab could change the order visible in another. Start two independent synthetic sessions, complete a correction in session B, and show that session A retains its original state.

Testing one session in isolation cannot detect that leakage. If your product deliberately synchronizes channels, assert the authorized sharing rule instead of assuming either complete isolation or unlimited memory.

## 3. Voice introduces two timelines: input and playback

A provisional transcript can change as the speaker continues. A text revision can also occur before a final ASR event; spoken output may already have started.

Treat the partial input, final input, queued response, playback start, user interruption, playback cancellation, and completed playback as distinct observations. Exact API semantics differ across providers; the following is an explicit toy product contract:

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

Run `python dialogue_02_voice.py`.

Expected output

```text
('O-105', ['reply-2'])
```

"Barge-in" here means the user starts talking while output is playing and the application stops or supersedes the older response. A real voice design may need an explicit stop acknowledgement, delay metrics, and event correlation. Some products intentionally act on early partial input under a bounded design; if your product does, test its cancellation policy. The toy chooses final-only commit to make the expectation visible and reproducible.

### Pause and predict

If the late `play_completed` event used the current reply's ID but came from a different session, would a per-session fixture prevent misuse? Yes, if the key is scoped to session and playback identity and the right routing is tested. The toy receives one session at a time, not proof that a gateway always routes events correctly.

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

Save as `dialogue_03_outcomes.py` and run `python dialogue_03_outcomes.py`.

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

Expected output

```text
pass
mismatch: order
mismatch: completed_action
```

The first and second outputs have identical words. Only the first matches the intended order. The last audio or text would also need a grounded review: labels provided by the app can disagree with what users saw or heard. Use this fixture to verify stable keys, then separately verify the semantic content and actual delivery event when the integration can supply them.

### Debugging notes for interview or on-call

Ask first which layer diverged: ASR final text, intent/slot resolution, tool receipt, dialogue state, response generation, or display/playback. Correlate synthetic case ID, session, turn, receipt and playback ID.

Capture relative timestamps where they answer a question, such as how long a canceled reply remained active. Do not publicly log speech content or transcripts from real people. Where necessary use redacted evidence and approved retention.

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

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_Text_to_Speech_and_Audio_Testing.md) · [Day 12 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](../13_CICD_&_Leadership/1_CI_CD_Integration_for_QA.md)
