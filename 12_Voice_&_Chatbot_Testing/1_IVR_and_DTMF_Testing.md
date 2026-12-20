# Day 12 · Lesson 01 — IVR, DTMF and Voice Routing

**Study block:** 60–75 minutes · **Level:** beginner to intermediate  
**Prerequisites:** basic test-case design and deterministic state assertions. Use synthetic events; this lab does not dial a phone number or contact a provider.

### Learning objectives

- Draw a small interactive voice response (IVR) call flow and identify its testable state transitions.
- Test keypad input (DTMF), silence, unknown input, configurable barge-in, queue transfer and disconnect.
- Distinguish an offered transfer from an attempted or connected transfer.
- Build a synthetic replay whose assertions check the route and outcomes, not only wording.

------------------------------------------------------------------------

### Before you start: read a call receipt like a tester

Open an empty folder and use Python 3.10+ for both examples. The returns desk, order numbers and callback events are fictional. A caller pressing a keypad key is represented by a tuple in Python, not by an actual tone, phone number or voice recording. These labs do not establish carrier compatibility or playback behavior on a real handset.

Imagine someone taps “Check a return” on a screen. You can observe which page the click opens. An IVR menu is similar: a speech intent or key becomes a route choice, but the caller cannot see the intermediate states. You need the transition trace. For example, `transfer_requested` says the flow asked for a queue; `transfer_connected` requires an acknowledgment from that queue. The user-facing wording does not establish either event.

Take a moment to sketch the stages before reading the code:

1. A menu prompt is active.
2. The verified input belongs to that prompt.
3. The router selects one branch.
4. If a transfer is needed, it requests a queue using an attempt ID.
5. The external acknowledgment updates only that active attempt.
6. The caller may hang up before any of these steps finish.

A unit test can check deterministic branches quickly. A channel integration test would separately check that the actual carrier or simulator delivers input events and that the caller hears the correct prompt. Do not report the offline unit test as proof of voice quality or accessibility.
------------------------------------------------------------------------

## 1. Separate the layers

IVR is the flow that accepts a caller’s input and routes the call. DTMF, or dual-tone multifrequency, is the signal for a keypad input. A speech-capable IVR may accept both speech and key events, but they can have different configuration, retry and barge-in behavior. An IVR route can fail even when speech recognition and the language model work correctly. The opposite is also possible: a correct route may deliver the caller to an assistant that cannot understand the order number.

For the fictional returns line, “1” or the recognized intent `RETURN_STATUS` opens the return status flow; “0” or `HUMAN` requests an agent. This exercise separates routing from status lookup, so none of the IVR examples issue a call to a backend returns service. The web-chat equivalent may have buttons for the same destinations but has no DTMF or telephone playback layer.

```text
Welcome → Menu → Returns queue
               → Transfer requested → Connected / Unavailable
               → Reprompt → Transfer offered
Any active state → Disconnected
```

## 2. Write contracts before writing scripts

| Event or condition | Expected destination | Independent proof |
|---|---|---|
| Key “1” | Returns option | Exactly one route event, category `returns` |
| Known speech `RETURN_STATUS` | Same returns option | The finalized speech event binds to the one selected route |
| Unknown key or unmapped intent | Reprompt once under this lab policy | Invalid-input reason recorded, no route |
| Two consecutive no-input or invalid events | Offer transfer, not automatic connection | Two attempts with reasons and a single offer |
| Key “0” | Transfer pending | Transfer attempt ID; no success before acknowledgment |
| Transfer unavailable | Fallback wording / state | Explicit unavailable acknowledgment and no success event |
| Hangup | End | No subsequent playback or transfer claimed |

Product requirements may allow three tries or separate counters for silence and invalid selection; do not memorize the example values. Use a boundary pair, such as retry count just below the limit and exactly at the limit. Also verify that a valid choice made before the retry limit routes normally. Test the language variants only after writing how words map to routing intents.

## 3. Verify event ordering, interruption and races

If the caller presses 1 while the prompt is playing, the desired result depends on the configuration. On an interruptible prompt, verify playback stops, one route is selected, and subsequent audio is for that route. On a protected prompt, check whether the input must be ignored or buffered; ask the product owner if this is unspecified. Check speech and DTMF independently. For concurrent valid key and speech outputs, define a tie policy: first **accepted** selection wins, then all further menu inputs for that generation are ignored. Interruption and menu-selection events are distinct; seeing one does not prove the other.

Make traces reproducible: capture session ID, prompt generation, event source, timestamp, selected branch and terminal disposition. A transfer result should refer to the active transfer attempt, so a late callback after hangup cannot announce connection. Use fake monotonic times if timing matters; do not put sleeps into a deterministic replay.

## 4. Hands-on: replay a simplified state machine

Save as `ivr_replay.py` and run `python ivr_replay.py`. In this fixture, all events belong to one session and ordered event delivery is assumed. In production, also correlate provider callbacks to the active attempt ID.

```python
def replay(events):
    state = "menu"
    invalid_or_silent = 0
    audit = []
    for kind, value in events:
        if state == "ended":
            break
        if kind == "hangup":
            state = "ended"
            audit.append("call_ended")
        elif state == "menu":
            if (kind, value) in {("dtmf", "1"), ("speech", "RETURN_STATUS")}:
                state = "returns"
                audit.append("route_returns")
            elif (kind, value) in {("dtmf", "0"), ("speech", "HUMAN")}:
                state = "transfer_pending"
                audit.append("transfer_requested")
            elif kind in {"dtmf", "speech", "no_input"}:
                invalid_or_silent += 1
                if invalid_or_silent == 2:
                    state = "handoff_offered"
                    audit.append("offer_handoff")
                else:
                    audit.append("reprompt")
        elif state == "transfer_pending" and kind == "transfer_result":
            if value == "connected":
                state = "connected"
                audit.append("transfer_connected")
            elif value == "unavailable":
                state = "fallback"
                audit.append("transfer_unavailable")
    return state, audit

assert replay([("no_input", None), ("dtmf", "8")]) == (
    "handoff_offered", ["reprompt", "offer_handoff"])
assert replay([("dtmf", "0")]) == ("transfer_pending", ["transfer_requested"])
assert replay([("dtmf", "1"), ("speech", "RETURN_STATUS")]) == (
    "returns", ["route_returns"])
assert replay([("dtmf", "0"), ("hangup", None), ("transfer_result", "connected")]) == (
    "ended", ["transfer_requested", "call_ended"])
```

**Expected:** all assertions pass with no output. Change the state condition to process menu events after routing and see the duplicate-input check detect the regression. The two-no-input test targets the transition; a separate integration test should independently verify the actual queue if the call is transferred.

## 5. Deeper replay: protect a pending transfer from stale acknowledgments

In the first lab, events all belong to one session and a pending transfer doesn't carry an explicit attempt ID. What happens when the queue answers an old attempt after the caller has already requested another? The names of the events alone cannot tell. Add an attempt ID and a logical clock.

In this fixture, the queue will acknowledge by the deadline (inclusive). Once a newer attempt becomes active, a callback for the older ID cannot change the new attempt. A closed call stays closed. These are the training requirements, not generic guarantees of any particular phone provider.

Save as `handoff_deadline.py`:

```python
def audit(events, budget_ms):
    active = None
    deadline = None
    terminal = None
    notes = []
    for now, kind, attempt in events:
        if terminal is not None:
            if kind == "ack":
                notes.append(f"ignore ack {attempt}: {terminal}")
            continue
        if kind == "hangup":
            terminal = "ended"
        elif kind == "request":
            active, deadline = attempt, now + budget_ms
        elif kind == "ack" and attempt != active:
            notes.append(f"ignore ack {attempt}: wrong_attempt")
        elif kind in {"ack", "tick"} and active is not None:
            if now > deadline:
                terminal = "unavailable"
            elif kind == "ack":
                terminal = "connected"
    return terminal or "pending", notes


cases = (
    ("boundary", [(100, "request", "A1"), (400, "ack", "A1")]),
    ("late", [(100, "request", "A1"), (401, "ack", "A1")]),
    ("retry", [(100, "request", "A1"), (200, "request", "A2"),
               (250, "ack", "A1"), (300, "ack", "A2")]),
    ("hangup", [(100, "request", "A1"), (110, "hangup", None),
                (120, "ack", "A1")]),
)
for case_id, observations in cases:
    status, notes = audit(observations, 300)
    print(f"{case_id}: {status}; {notes}")
```

Run `python handoff_deadline.py`. Expected:

```text
boundary: connected; []
late: unavailable; []
retry: connected; ['ignore ack A1: wrong_attempt']
hangup: ended; ['ignore ack A1: ended']
```

### Read each branch

- Times are integer fixture offsets in milliseconds. The program does not wait 300 ms. `now > deadline` allows acknowledgment exactly at the stated deadline. Some products choose exclusive deadlines; encode that choice deliberately.
- A new request changes the expected attempt ID and the deadline in the toy observer. It does not send or retry a real transfer.
- The wrong-attempt branch runs before an acknowledgment can affect the pending state. A real implementation also needs trustworthy call/session identification and explicit worker ordering rules.
- The `terminal` guard preserves an already ended call. Evidence for a late event is retained without reviving the state.
- No acknowledgment means pending unless an explicit logical time event or late acknowledgment advances observation beyond the deadline. The absence of evidence is not a permanent timeout until the observer has a timestamp justifying it.

### Pause and predict

Change the boundary acknowledgment from 400 to 401. Which state changes? Only the boundary case changes to unavailable. Now restore it and remove the second request in the retry fixture. The first acknowledgment is no longer stale, so `A1` can connect. That's a different test scenario, not proof that an existing late callback was safe.

### Reproduce an ambiguous report without replaying actual calls

A bug report says “caller pressed 1, then got sent to a person.” Write two competing hypotheses: the key wasn't accepted and the retry fallback offered handoff, or a previous transfer attempt acknowledged after the return route had been selected. Make the expected outcomes observable with stored synthetic events, not by looking for the word “agent” in a transcript. Capture prompt generation, event reason, selected route, and transfer acknowledgment separately. A transcript can say a handoff was offered even though no request or actual connection happened.
------------------------------------------------------------------------

## 6. Guided exercises and solutions

1. **Invalid input followed by valid input.** Add `[("dtmf","9"),("dtmf","1")]`.  
   **Solution:** `("returns", ["reprompt","route_returns"])`; one rejection must not terminate the flow or cause an early transfer.
2. **Transfer callback responds unavailable.** Use `[("dtmf","0"),("transfer_result","unavailable")]`.  
   **Solution:** expect `("fallback", ["transfer_requested","transfer_unavailable"])`; reject any equivalent of “you’re connected.”
3. **Audio continues after a valid key.** Where should you debug?  
   **Solution:** if the route log is correct, inspect prompt-generation/cancel and playback acknowledgments before blaming speech recognition or routing.
4. **Unrecognized vs silence.** Both currently share a retry counter; how can you still observe them?  
   **Solution:** retain separate reason labels even if the state transitions share logic; quantify each outcome independently.

## 7. Interview questions and model answers

- **How would you cover all IVR routes efficiently?** Build a transition table, generate a small contract test for every valid/invalid branch, then reserve phone or simulator smoke checks for carrier, audio and transfer behavior the state machine cannot prove.
- **Would you assert exact prompt wording?** Only if wording itself is a requirement. Usually assert intent, supported content and delivery; exact matching for paraphrasable help prompts creates false failures.
- **The bot said “transferring.” Is the test done?** No. Verify request/acknowledgment correlation and the final queue result. Keep pending, unavailable and connected distinct.

------------------------------------------------------------------------

## 8. Practical exercise: build a focused routing regression

Create `practice_ivr.py`. Use fixed arrays of synthetic menu events and timestamps. Don't call a vendor or run a real call.

```python
def observe_call(events, policy):
    # TODO: validate each event belongs to the active call generation.
    # TODO: distinguish silence, invalid key, valid speech, valid keypad,
    # offer, transfer request, acknowledged connection and disconnect.
    # TODO: bound pending transfer observations and retain ignored callbacks.
    raise NotImplementedError
```

**Acceptance:** Include at least ten cases: key and speech equivalent routing, invalid-key recovery, below/at retry limit, concurrent choices, protected vs interruptible prompts, attempt conflict, and hangup during a pending transfer. Include a real red test against an intentionally defective local reducer; then restore the reducer and show it passes. Report transfer offer/request/connected counts separately. The name of the selected route must agree with the independently recorded routing event. **Pass:** 80/100 using coverage 30, independent evidence 30, ordering/deadline behavior 25, clarity and reproducibility 15; no false connected transfer or post-disconnect output.

## 9. Interview assessment

### Multiple-choice questions

**Q1. DTMF represents:** A. Audio text rendering. B. Keypad signaling. C. Queue status. D. A latency percentile.  
**Q2. An offer was played. What does it prove?** A. Connected call. B. Lookup passed. C. Only that offer playback occurred. D. A queue accepted.  
**Q3. What catches a retry off-by-one?** A. Cases just below and at the limit. B. One happy path. C. A transcript only. D. One average.  
**Q4. Which callback may mark a transfer connected?** A. Any acknowledgement. B. Latest text. C. Old callback. D. Valid acknowledgement for the active attempt.  
**Q5. Why inject times?** A. Test the carrier. B. Reproduce boundary behavior without sleeps. C. Record voices. D. Send actual calls.  
**Q6. How should protected prompts be tested?** A. Always interrupt. B. Ignore contract. C. Verify documented ignoring/buffering separately for channel input. D. Use only arbitrary time delays.

### Answer key

1. **B.** DTMF transports keypad choices; it is not a speech transcript.
2. **C.** Offer, attempt, and connection are separate states.
3. **A.** Exclusive and inclusive limits differ at boundary cases.
4. **D.** A callback for an old or ended attempt isn't proof of this connection.
5. **B.** Fixed timing makes the decision reproducible.
6. **C.** Speech and keypad interruption can differ; observe the actual specified behavior.

### Conceptual interview questions

1. What three tests separate an input transport defect from a wrong branch decision?
2. How would you prove a transfer connected without trusting the spoken report?
3. How would you test that same-generation competing choices do not select two routes?

## Quick revision sheet and pass checklist

| Concept | Remember |
|---|---|
| DTMF | Keypad input, separate from speech |
| Generation | Binds input to a prompt or turn |
| Handoff | Offer, request and actual connection are different |
| Barge-in | An interruption is not proof of accepted routing |
| Deadline | Inject time and test equality |
| Disconnect | Terminal state; ignore late callbacks |

- [ ] Complete both local labs and explain the output.
- [ ] Submit the matrix and one synthetic red-to-green reproduction.
- [ ] Score at least **5/6** and answer the three open questions.

Primary reference: [AWS: IVR integration and keypad/interrupt concepts](https://docs.aws.amazon.com/lexv2/latest/dg/contact-center.html).

**End of Lesson 1 -- IVR and DTMF.**
