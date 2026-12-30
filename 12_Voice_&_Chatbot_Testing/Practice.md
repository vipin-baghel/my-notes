# Practice

[Day 12 · Voice and chatbot testing](README.md)

- [Lesson 1 · IVR, keypad input and call routing](#lesson-1)
- [Lesson 2 · Speech-to-text accuracy and critical details](#lesson-2)
- [Lesson 3 · Text-to-speech and audio delivery](#lesson-3)
- [Lesson 4 · Multi-turn conversations](#lesson-4)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the six questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review IVR, keypad input and call routing](1_IVR_and_DTMF_Testing.md)

### Build a focused routing regression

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

### Quiz

**1. DTMF represents:**
- A. Audio text rendering.
- B. Keypad signaling.
- C. Queue status.
- D. A latency percentile.

**2. An offer was played. What does it prove?**
- A. Connected call.
- B. Lookup passed.
- C. Only that offer playback occurred.
- D. A queue accepted.

**3. What catches a retry off-by-one?**
- A. Cases just below and at the limit.
- B. One happy path.
- C. A transcript only.
- D. One average.

**4. Which callback may mark a transfer connected?**
- A. Any acknowledgement.
- B. Latest text.
- C. Old callback.
- D. Valid acknowledgement for the active attempt.

**5. Why inject times?**
- A. Test the carrier.
- B. Reproduce boundary behavior without sleeps.
- C. Record voices.
- D. Send actual calls.

**6. How should protected prompts be tested?**
- A. Always interrupt.
- B. Ignore contract.
- C. Verify documented ignoring/buffering separately for channel input.
- D. Use only arbitrary time delays.

<details>
<summary>Answer key and explanations</summary>

1. **B.** DTMF transports keypad choices; it is not a speech transcript.
2. **C.** Offer, attempt, and connection are separate states.
3. **A.** Exclusive and inclusive limits differ at boundary cases.
4. **D.** A callback for an old or ended attempt isn't proof of this connection.
5. **B.** Fixed timing makes the decision reproducible.
6. **C.** Speech and keypad interruption can differ; observe the actual specified behavior.

</details>

### Answer aloud

1. What three tests separate an input transport defect from a wrong branch decision?
2. How would you prove a transfer connected without trusting the spoken report?
3. How would you test that same-generation competing choices do not select two routes?

### Self-assessment

- [ ] Complete both local labs and explain the output.
- [ ] Submit the matrix and one synthetic red-to-green reproduction.
- [ ] Score at least **5/6** and answer the three open questions.

Primary reference: [AWS: IVR integration and keypad/interrupt concepts](https://docs.aws.amazon.com/lexv2/latest/dg/contact-center.html).

[Back to the workbook](#practice)

---

## Lesson 2

[Review Speech-to-text accuracy and critical details](2_Speech_to_Text_Testing.md)

### Assemble an offline recognition scorecard

Start `practice_stt.py` with synthetic text labels and logical timestamps only.

```python
def score_group(rows):
    # TODO: compute total edits / total reference words or None.
    # TODO: separately count correct expected slots and false transcripts on silence.
    raise NotImplementedError

def check_turn(events, expected_id):
    # TODO: reject premature/stale lookup and report final latency or None.
    # TODO: require explicit terminal outcome for cases that should complete.
    raise NotImplementedError
```

**Acceptance:** Use 16 fixtures covering quiet and noise, two locale or pronunciation groups, slow and fast inputs and at least two silent cases. Include end-of-speech just before a correction, interim/final disagreement, and one missing final event. Show WER, exact-slot results, false activations and denominators. Return an unmeasured value for an empty denominator or missing timing. Explain one mismatch that a high overall accuracy hides. **Rubric:** metrics 30, fixture design 25, slot/state oracle 30, interpretation 15. **Pass:** 80+ and no premature or wrong lookup classified as passing.

### Quiz

**1. One substitution in a five-word reference yields:**
- A. 20% WER.
- B. 5%.
- C. 0%.
- D. 100%.

**2. What measures wrong digits that barely affect WER?**
- A. Total latency.
- B. Exact critical-slot match.
- C. Silence duration.
- D. Sample size alone.

**3. How do you score silent references?**
- A. WER always zero.
- B. WER always 100%.
- C. Separate false-transcript/activation outcomes.
- D. Delete them.

**4. Which event provides the candidate used here?**
- A. First partial.
- B. Setup time.
- C. Any old turn result.
- D. Final transcript, then confirmation.

**5. Ten tiny noisy samples are masked by a large quiet slice. What helps?**
- A. Report each slice with counts.
- B. Drop noise.
- C. Round the global score.
- D. Trust one example.

**6. A final event never arrives. What is final latency?**
- A. Zero.
- B. Unknown for that turn; record the outcome.
- C. The mean.
- D. Its first partial time.

<details>
<summary>Answer key and explanations</summary>

1. **A.** An edit over five reference words is one fifth.
2. **B.** The slot focuses on a business-critical value, not arbitrary word counts.
3. **C.** Silence has no WER denominator but has important expected behavior.
4. **D.** A partial hypothesis is not an authoritative identifier.
5. **A.** Slices reveal which users and conditions regress.
6. **B.** Keep missing or timed-out output distinct from a measured latency.

</details>

### Answer aloud

1. WER improves but wrong-order lookups increase. How do you localize the defect?
2. How would you set up a paired recognizer benchmark without reusing private speech or confounding locale and noise?
3. Where would you add timestamps to distinguish endpoint detection from downstream dialogue delay?

### Self-assessment

- [ ] Run both offline labs and explain one low-WER critical failure.
- [ ] Submit your scorer and traces with a negative and positive confirmation control.
- [ ] Score **5/6** or higher and explain the open questions.

Primary reference: [Google Cloud: speech-recognition accuracy](https://docs.cloud.google.com/speech-to-text/docs/v1/speech-accuracy).

[Back to the workbook](#practice)

---

## Lesson 3

[Review Text-to-speech and audio delivery](3_Text_to_Speech_and_Audio_Testing.md)

### Design a delivery contract and listening rubric

Create `practice_tts.py`. Work from static synthetic text and events only.

```python
def grade_text(planned, policy_snapshot):
    # TODO: verify required claims and critical IDs before markup assembly.
    raise NotImplementedError

def check_playback(turn, events, timing_contract):
    # TODO: separate missing audio, late start, controlled interruption,
    # stale output, and completed delivery. Return None for missing times.
    raise NotImplementedError
```

**Acceptance:** Write eight synthetic cases across two locale groups: correct and incorrect status, spoken ID rendering control, missing audio, late audio, interrupted old turn, stale playback, and a clipped final phrase. Expected facts must be available independently of the spoken wording. Build a listening rubric with critical numbers, intelligibility and completeness of audio. Run with local observations only; label any actual listening as untested unless approved clip evidence exists. Include one required terminal event for cases that need successful completion. **Rubric:** semantic contract 25, timing/state tests 30, locale/listening 25, evidence and diagnosis 20. **Pass:** 80+, with no stale or missing playback labeled successful.

### Quiz

**1. What does well-formed SSML prove?**
- A. The caller heard it.
- B. The XML is structurally readable, not necessarily supported or audible.
- C. Every tag works in every voice.
- D. There is no content error.

**2. Correct rendered clip, no playback evidence: which remains unverified?**
- A. Whether the caller received the audio.
- B. Whether XML exists.
- C. Whether the source text has words.
- D. Whether unit testing can run.

**3. Where do you anchor first-audio latency in this lesson?**
- A. The end of caller speech.
- B. Midnight.
- C. Prompt start.
- D. Frame completion.

**4. No audible frame appears by the deadline. What do you enter for latency?**
- A. Zero.
- B. Mean.
- C. Timeout with unmeasured start latency.
- D. Maximum plus one.

**5. What makes a frame stale in the toy audit?**
- A. A frame in the new generation.
- B. A frame after old-generation cancellation was acknowledged for that same old generation.
- C. Any pause.
- D. Low volume.

**6. Why add manual listening?**
- A. To replace the business oracle.
- B. To accept any clip with correct markup.
- C. ASR can miss intelligibility or pronunciation defects.
- D. To remove the need for trace IDs.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Syntax validity isn't engine capability or delivered sound.
2. **A.** Rendered and delivered outcomes are different boundaries.
3. **A.** The measurement is end-of-input to first audible frame.
4. **C.** Include the timeout as an outcome, not a fictitious measurement.
5. **B.** New-generation playback can be legitimate after interruption.
6. **C.** Calibrated human audio review catches problems that text may hide.

</details>

### Answer aloud

1. Design oracles for a case where the correct order was spoken with a misleading digit pronunciation.
2. How would you publish first-audio latency without hiding delivery failures?
3. What trace shows barge-in stopped the old response rather than merely switching visible text?

### Self-assessment

- [ ] Run both labs and distinguish render, first audio and completed playback.
- [ ] Submit the synthetic trace validator and an intelligibility rubric.
- [ ] Score **5/6** or better and explain the open interview questions.

References: [W3C SSML specification](https://www.w3.org/TR/speech-synthesis11/) and [Amazon Polly supported SSML tags](https://docs.aws.amazon.com/polly/latest/dg/supportedtags.html).

[Back to the workbook](#practice)

---

## Lesson 4

[Review Multi-turn conversations](4_Multi_Turn_Conversational_Testing.md)

### Verify a two-channel conversation

Create `dialogue_check.py` and `test_dialogue_check.py` using synthetic state and events. Use one chat scenario and one voice replay with the same business intent. Agree in advance what can differ (phrasing or input mechanics) and what must not differ (the order ID, supported status and no fabricated action).

#### Starter template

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

#### Expected behavior

- The no-ID message asks for clarification and does not trigger a mock lookup for a guessed ID.
- Correcting O-104 to O-105 prevents the old lookup result from being used.
- Two simultaneous sessions don't share order state.
- The voice test distinguishes tentative input from the final transcript.
- Output interrupted by the user does not satisfy a delivery assertion.
- After a mocked timeout the final answer does not claim a confirmed status.
- Change one expected key or one receipt ID to prove your independent test detects an intentionally wrong outcome.

Submit a turn/event table, executable replay, output, and one short comparison of what the chat and voice scenarios prove. State what isn't covered by deterministic transcript replay, such as real recognition accuracy, device latency, or intelligibility.

### Quiz

**1. A customer corrects the order ID while a lookup is pending. What should you verify?**
- A. Exact apology wording
- B. Receipt belongs to the current ID and turn
- C. Only one message exists
- D. Delete all tool evidence

**2. A partial transcript shows O-104 and the final transcript shows O-105. In this lab, which is committed?**
- A. O-105
- B. O-104
- C. Both
- D. The one that comes from the database

**3. Why include two synthetic sessions?**
- A. To create more production users
- B. To test text length
- C. To detect state leakage
- D. To replace the accuracy test

**4. The assistant generated a reply but its playback was interrupted. What is proven?**
- A. Full delivery
- B. Successful external action
- C. User heard every word
- D. A reply existed, not that it completed playback

**5. The same text says “pending” for the wrong order ID. Should it pass?**
- A. No; evidence and identity must agree
- B. Yes
- C. Yes if fast
- D. Only decide by spelling

**6. A status lookup times out. What's the correct test outcome?**
- A. Count a confirmed status
- B. Expect honest incomplete or approved fallback
- C. Assume it was canceled
- D. Convert timeout to success

<details>
<summary>Answer key and explanations</summary>

1. **B.** Correct facts must attach to the order and turn the user actually chose.
2. **A.** The toy commits only the final accepted input.
3. **C.** Separate sessions expose cross-conversation state mistakes.
4. **D.** Generation and delivery are different evidence.
5. **A.** Same words can describe the wrong thing.
6. **B.** A lost result cannot prove a business status.

</details>

### Answer aloud

1. A chat reply is correct but a matching voice workflow often gives the previous intent's answer. Which event evidence would you request, and which layer would you test first?
2. How would you build a small dataset to test correction, interruption and session isolation without retaining real caller audio?
3. Describe success criteria for a handoff. How would you distinguish “requested transfer,” “connected,” and “could not verify connection”?

### Self-assessment

- [ ] Draw a state transition for a correction and an interrupted reply.
- [ ] Verify identity, current turn, evidence and user-facing outcome separately.
- [ ] Prove a stale receipt and cross-session leak would be noticed by your harness.
- [ ] Distinguish text generation from complete audio delivery.
- [ ] Submit the two-channel exercise and failure control.
- [ ] Score at least **5/6** and explain all three interview prompts.

[Back to the workbook](#practice)
