# Day 12 · Lesson 03 — Text-to-Speech and Audio Delivery Testing

**Study block:** 60–75 minutes · **Level:** intermediate  
**Prerequisites:** IVR and STT boundaries. This lesson uses synthetic text, SSML and playback traces; the code does not synthesize or export actual audio.

### Learning objectives

- Distinguish response content, text-to-speech (TTS) rendering, delivery and audible playback.
- Design checks for pronunciation, clipping, speaking rate, pauses, barge-in and tail latency.
- Validate speech markup without treating well-formed markup as proof of good sound.
- Build an audio playback evidence contract with explicit treatment of missing and interrupted outputs.

------------------------------------------------------------------------

### Open the lab: trace an answer from words to the caller

Use Python 3.10+ and an empty folder. The examples use plain text, local XML strings and fabricated playback events. No file contains a human recording, and the code doesn't synthesize or send audio. A real listening checklist below is a design for approved synthetic clips, not a requirement to use a hosted account.

Think of a QA tester handing a correct script to a reader. The script says R-421 is in transit. The reader might pronounce a digit unclearly. Even a perfectly recorded line won't reach the listener if playback never starts. A passing test at one boundary cannot certify the next. Start with a known expected fact, then verify content selection, pronunciation/render quality, playback delivery, and the destination generation separately.

### First predict the failing boundary

The active order snapshot is IN_TRANSIT. Planned text correctly says “in transit,” a rendered clip exists, but there is no playback-start event before timeout. Which part of the suite should fail? The delivered voice response, not necessarily semantic grounding or synthesis. Report the missing playback distinctly, and don't enter a fake zero-millisecond latency in the percentile. If the rendered clip instead mispronounces an order digit, delivery can be green while intelligibility fails.

In your test plan note what telemetry actually observes. A first buffered frame, audio played at the sink, and voice audible to a caller are different points. Use a declared observation boundary so a chart does not overclaim caller experience.
------------------------------------------------------------------------

## 1. Use a cascade of oracles

A TTS service converts text or supported speech markup to an audio signal; a separate telephony/client layer turns audio frames into what the caller hears. “Synthesis succeeded” is not a caller outcome. For the fictional returns line, first validate the underlying status, then the phrase selected, the rendered acoustic output, and the delivery trace.

| Layer | Required proof for a completed answer |
|---|---|
| Response semantics | Stub returns `IN_TRANSIT` for `R-421`; answer cannot claim `RECEIVED` or invent a date |
| TTS input | Correct localized text; critical identifiers represented in a deliberate reading form; allowed markup |
| TTS render | Listener can identify order number and status; last word audible; no misleading emphasis or clipped digits |
| Playback | Frames for the active generation begin, relevant audio completes or interruption is recorded, no stale audio delivered |
| Platform | End-of-speech → first audible response is within agreed target for required slices |

Passing an automatic speech re-transcription check can help identify large content discrepancies, but a shared recognition/synthesis bias can conceal wrong pronunciation. Have a listener review critical number/date/amount samples and borderline audio. Record who reviewed the synthetic clip and use a shared listening rubric.

## 2. SSML basics without overclaiming support

Speech Synthesis Markup Language (SSML) is XML for expressing speech controls, such as breaks, pronunciation and alternate wording. W3C defines the language, but what a given engine, voice and product supports varies. Review the [W3C SSML specification](https://www.w3.org/TR/speech-synthesis11/) for semantics and a vendor’s [supported tags and voice availability](https://docs.aws.amazon.com/polly/latest/dg/supportedtags.html) for implementations.

When an identifier contains letters/digits, do not assume generic number reading says the right values. In this experiment, choose a local service contract that allows `<sub alias="R four two one">R-421</sub>`, and use `<break time="250ms"/>` between clauses. A real voice may require a different pronunciation form. Escaping ampersands and angle brackets prevents invalid XML in normal templating; an allowlist stops unsupported tags from silently producing the wrong experience. Don't let arbitrary user text become markup; insert it as escaped text into a known template.

## 3. Hands-on: local markup and playback assertions

Run this offline with Python 3.10+. Trusted synthetic strings are used to practice output checks. Parsing XML is a unit check, not a TTS or browser integration test.

```python
import xml.etree.ElementTree as ET
from math import ceil

local_fragment = (
    '<speak>Your return for <sub alias="R four two one">R-421</sub>'
    ' is in transit.<break time="250ms"/>No arrival date is available.</speak>'
)
root = ET.fromstring(local_fragment)
assert root.tag == "speak"
assert {node.tag for node in root.iter()} <= {"speak", "sub", "break"}
assert root.find("sub").text == "R-421"
assert root.find("sub").attrib["alias"] == "R four two one"
assert "No arrival date is available." in "".join(root.itertext())

# turn, kind, monotonically increasing milliseconds
trace = [
    (1, "end_of_input", 100), (1, "audio_start", 590),
    (2, "interruption", 650), (1, "audio_stopped", 675),
    (2, "end_of_input", 900), (2, "audio_start", 1500),
    (2, "audio_end", 2010),
]

def timestamp(turn, kind):
    return next(ms for event_turn, event_kind, ms in trace
                if (event_turn, event_kind) == (turn, kind))

starts = sorted(timestamp(turn, "audio_start") - timestamp(turn, "end_of_input")
                for turn in (1, 2))
assert starts == [490, 600]
assert starts[ceil(len(starts) * 0.95) - 1] == 600
assert timestamp(1, "audio_stopped") - timestamp(2, "interruption") == 25
assert not any((turn, kind) == (1, "audio_end") for turn, kind, _ in trace)
assert timestamp(2, "audio_end") >= timestamp(2, "audio_start")
```

**Expected:** all checks pass. The nearest-rank p95 for two samples is 600 ms, but this sample is far too small for a robust service-level claim. Distinguish “first audio” from “complete answer.” The first turn legitimately starts and is interrupted; it counts for first-audio latency but not for complete playback. A canceled turn with no frame should not be assigned a fabricated zero.

## 4. Build a listening checklist and technical debug path

On each test clip, a reviewer should read the intended data separately, then listen at normal volume and playback speed. Record what they actually heard: spelled ID, status, any disputed word, final phrase, unexpected pauses, doubled speech and whether they could understand the fallback. Compare against expected tokens and record a pass or fail for each distinct dimension. For localized output, use a native or appropriately fluent reviewer for pronunciation and date/number meaning. Use multiple reviewers for ambiguous audio and preserve disagreement for adjudication.

If wording is wrong before synthesis, debug the response or template. If markup/wording is correct but pronunciation differs, inspect the voice/locale/engine and rendering capabilities. If a stored clip is correct but the caller receives clipped audio, inspect playback start, codec/buffering, event timestamps and last audible frame. If playback from an old turn resumes after cancellation, add generation-aware assertions and compare delivery traces with the session state. Split no-audio, delayed-audio, and canceled-turn metrics so averages cannot hide missing service.

## 5. Deeper lab: find a stale frame after cancellation

In the first example a turn can start audio and then be interrupted. A late frame arriving after the system acknowledged cancellation is not the same as audio playing between the interruption request and acknowledgment. Use both timestamps and track them by generation. This toy fixture uses explicit conditions: after an acknowledged cancellation, no further audible frame may belong to that generation; no first audio by the deadline is timed out; a deliberately canceled turn is a separate outcome. The 600 ms example limit is invented, not a real telephony standard.

Save as `playback_contract.py`:

```python
from math import ceil


def assess(turn, input_end, events, *, deadline, observed_at):
    first = cancel_request = cancel_ack = completed = None
    stale = 0
    for generation, kind, ms in events:
        if generation != turn:
            continue
        if kind == "cancel_request":
            cancel_request = ms
        elif kind == "cancel_ack":
            cancel_ack = ms
        elif kind == "audible_frame":
            if cancel_ack is not None:
                stale += 1
            elif first is None:
                first = ms
        elif kind == "complete":
            completed = ms
    latency = None if first is None else first - input_end
    cancellation_ms = (None if cancel_request is None or cancel_ack is None
                       else cancel_ack - cancel_request)
    if stale:
        state = "stale_audio"
    elif cancel_ack is not None:
        state = "interrupted"
    elif latency is not None and latency > deadline:
        state = "late_start"
    elif first is None:
        state = "timeout" if observed_at - input_end >= deadline else "pending"
    else:
        state = "complete" if completed is not None else "started"
    return state, latency, cancellation_ms


fixtures = [
    ("healthy", [(2, "audible_frame", 580), (2, "complete", 900)]),
    ("no_audio", [(2, "synthesized", 400)]),
    ("late", [(2, "audible_frame", 830)]),
    ("barge_in", [(2, "audible_frame", 440), (2, "cancel_request", 510),
                 (2, "cancel_ack", 542), (3, "audible_frame", 600)]),
    ("stale", [(2, "audible_frame", 440), (2, "cancel_request", 510),
               (2, "cancel_ack", 542), (2, "audible_frame", 600)]),
]
valid = []
for name, events in fixtures:
    state, first_ms, cancel_ms = assess(
        2, 200, events, deadline=600, observed_at=1000)
    print(f"{name}: {state}, first_ms={first_ms}, cancel_ms={cancel_ms}")
    if first_ms is not None:
        valid.append(first_ms)
valid.sort()
print(f"observed first-frame p95={valid[ceil(0.95 * len(valid)) - 1]} ms; n={len(valid)}")
```

Run `python playback_contract.py`. Expected:

```text
healthy: complete, first_ms=380, cancel_ms=None
no_audio: timeout, first_ms=None, cancel_ms=None
late: late_start, first_ms=630, cancel_ms=None
barge_in: interrupted, first_ms=240, cancel_ms=32
stale: stale_audio, first_ms=240, cancel_ms=32
observed first-frame p95=630 ms; n=4
```

### Understand each branch

- Events include a generation ID. A frame for turn 3 is not stale playback on turn 2; ask whether the old turn kept playing after cancellation, not whether *any* audio exists.
- `cancel_request` → `cancel_ack` takes 32 ms. If a service promises the audio stops at acknowledgment, verify at the audio boundary as well; an event named “ack” alone could be wrong.
- The missing frame is a timeout at the 1,000 ms checkpoint, since end-of-input was 200 ms. It does not contribute a made-up data point.
- In this fixture the report includes all four observed first-frame timings, including the interrupted and stale-audio cases. It separately reports their failures. An SLA may choose a narrower valid population; describe exclusions explicitly, and always report the missing-frame rate alongside a latency distribution.
- The parser trusts synthetic events. An applied QA version should reject duplicate or unordered transition observations, impossible negative durations, or a completion before a start. Equal-time order requires an agreed tie rule; the simple program uses the list's supplied sequence.
- At this sample size, p95 is the maximum by nearest rank; it is not reliable evidence of broad performance.

### Pause and predict

If the stale case's second frame is relabeled turn 3, the old turn is interrupted rather than stale. If `cancel_ack` is missing, the current simple audit won't prove stopping, although a cancellation request was submitted. Add a bounded missing-ack fixture rather than counting the absence as successful cancellation. A timeout and a later confirmed completion can both be true at their own observation times.

### Extend the listening checklist with a small confidence rule

Ask reviewers to write the ID and status they actually heard before revealing the intended text. Also score final-word audibility, pacing, and unwanted overlap. Run two reviews on ambiguous clips, preserve disagreements, and adjudicate against the expected identifiers. Don't average a wrong numeric slot into a high prosody score. For a mock incident, correlate this manual record with exact turn IDs and logs; a good-sounding artifact does not guarantee playback occurred to the intended caller.
------------------------------------------------------------------------

## 6. Guided exercises and solutions

1. **Correct text, wrong digit spoken.**  
   **Solution:** compare SSML or normalized text to the intended ID, then listen to rendered and delivered audio separately. If rendering alone is wrong, fix pronunciation configuration or adopt an explicitly tested reading form.
2. **Provider says render done, caller reports silence.**  
   **Solution:** require first-frame and playback evidence; inspect channel delivery. Do not record a spoken response as successful.
3. **Sorted delays: `[450, 480, 650, 900, 1700]` ms.**  
   **Solution:** nearest-rank p95 is 1700 ms. Report the sample is tiny, the chosen method, and any excluded timeouts.
4. **An interrupt clears text but old sound continues.**  
   **Solution:** trace cancellation across generation IDs and prove old frames stop. Test interruption behavior independently of wording.

## 7. Interview questions and model answers

- **How do you automate TTS verification?** Start with deterministic expected text, markup validation and playback trace contracts. Use automated acoustic indicators for triage and manual calibrated listening for intelligibility, prosody and ambiguous cases.
- **Why not use an ASR transcript as the only oracle?** It can miss pronunciation or clipping, and its errors can correlate with TTS. Use separate reviewer evidence and confirm the intended underlying data.
- **Do you enforce p95 on all voices combined?** Use the overall view and key risk slices, including voice/locale. Keep first frame, completion and timeout states separate.

------------------------------------------------------------------------

## 8. Practical exercise: design a delivery contract and listening rubric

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

## 9. Interview assessment

### Multiple-choice questions

**Q1. What does well-formed SSML prove?** A. The caller heard it. B. The XML is structurally readable, not necessarily supported or audible. C. Every tag works in every voice. D. There is no content error.  
**Q2. Correct rendered clip, no playback evidence: which remains unverified?** A. Whether the caller received the audio. B. Whether XML exists. C. Whether the source text has words. D. Whether unit testing can run.  
**Q3. Where do you anchor first-audio latency in this lesson?** A. The end of caller speech. B. Midnight. C. Prompt start. D. Frame completion.  
**Q4. No audible frame appears by the deadline. What do you enter for latency?** A. Zero. B. Mean. C. Timeout with unmeasured start latency. D. Maximum plus one.  
**Q5. What makes a frame stale in the toy audit?** A. A frame in the new generation. B. A frame after old-generation cancellation was acknowledged for that same old generation. C. Any pause. D. Low volume.  
**Q6. Why add manual listening?** A. To replace the business oracle. B. To accept any clip with correct markup. C. ASR can miss intelligibility or pronunciation defects. D. To remove the need for trace IDs.

### Answer key

1. **B.** Syntax validity isn't engine capability or delivered sound.
2. **A.** Rendered and delivered outcomes are different boundaries.
3. **A.** The measurement is end-of-input to first audible frame.
4. **C.** Include the timeout as an outcome, not a fictitious measurement.
5. **B.** New-generation playback can be legitimate after interruption.
6. **C.** Calibrated human audio review catches problems that text may hide.

### Conceptual interview questions

1. Design oracles for a case where the correct order was spoken with a misleading digit pronunciation.
2. How would you publish first-audio latency without hiding delivery failures?
3. What trace shows barge-in stopped the old response rather than merely switching visible text?

## Quick revision sheet and pass checklist

| Concept | Remember |
|---|---|
| TTS input | Verify business facts and intended wording first |
| SSML | A markup contract; support depends on engine and voice |
| Audio delivery | Independently check playback, not render completion alone |
| First audio | Subtract end-of-input time; don't impute missing starts |
| Barge-in | Check request, acknowledgment and stale-generation behavior |
| Listening | Verify digits, audibility, clipping and pacing independently |

- [ ] Run both labs and distinguish render, first audio and completed playback.
- [ ] Submit the synthetic trace validator and an intelligibility rubric.
- [ ] Score **5/6** or better and explain the open interview questions.

References: [W3C SSML specification](https://www.w3.org/TR/speech-synthesis11/) and [Amazon Polly supported SSML tags](https://docs.aws.amazon.com/polly/latest/dg/supportedtags.html).

**End of Lesson 3 -- Text-to-Speech and Audio Delivery.**
