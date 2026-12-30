# 2. Speech-to-text accuracy and critical details

[Previous](1_IVR_and_DTMF_Testing.md) · [Day 12 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Text_to_Speech_and_Audio_Testing.md)

## Two transcripts each contain one wrong word. Do they have the same business impact?

**Speech to text (STT)** converts spoken input to written words. A **slot** is a value the app needs, such as an order number. Compare the four-word reference “please check order 104” with two recognizer outputs. Here each number counts as one word.

| What you observe | How to interpret it |
|---|---|
| “Kindly check order 104” | One substitution out of four words. The order ID is correct. |
| “Please check order 105” | Also one substitution out of four. This time the lookup would target a different order. |
| The intermediate text says 104 and the final text says 105 | Check that only the committed ID reaches the lookup under this product's rule. |

**Try it yourself**

The final transcript says 104, but the outgoing lookup uses 105. Which component should you investigate first?

**Check your reasoning**

Compare the extracted ID with the transcript and then the request. The recognizer got this number right. The parser or request mapping may have changed it later.

### A sample interview answer

> I measure word error rate alongside exact matches for important values and task completion. I test noise, speaking speed and corrections. Then I compare the transcript, parsed fields and outgoing request to localize errors.

---

## Worked examples

Word error rate is substitutions plus deletions plus insertions, divided by reference words. Both substitutions above give 1/4, or 25%. Apply the same normalization to both texts. For silence, count false transcripts separately.

**Prerequisites:** Python functions and assertions. The example uses synthetic transcripts only; no audio recording or cloud STT account is required.

### Open the lab: separate a text error from a task error

Use Python 3.10+ in an empty folder. No example records or processes anyone's actual speech. A recognizer's output is represented by invented text events; therefore you can test metric arithmetic, endpoint interpretation and the confirmation contract, not infer real recognizer accuracy.

### Manual baseline: draw a turn timeline

Suppose speech begins at 100 ms, ends at 750 ms, and final text arrives at 1,100 ms. End-of-speech to final transcript is 350 ms. That interval can include endpoint detection, recognition, buffering and event delivery; it isn't the recognizer's isolated processing latency unless measured at its boundary.

If the customer corrected their order before final text, confirm the final ID rather than trusting the faster interim one. A missing final event has no latency measurement; report its frequency separately.

## 1. Understand the STT boundary

An automated speech recognizer (STT/ASR) converts audio to text. Streaming systems may emit provisional text before the user finishes; the final transcript can differ. Endpoint detection decides when an utterance ended.

A conversational system should not treat interim text as a confirmed order ID unless its documented design explicitly supports reversible speculation. The fictional returns app waits for the finalized transcript and asks the caller to confirm the ID before using it.

Signals to capture: fixture ID, noise profile, locale, recording or simulation conditions, final transcript, normalized reference, timestamps, extracted slot, confidence when available and dialogue decision. Confidence can be useful but is not proof of correctness or necessarily comparable across models or languages. A precise expected ID from a fixture is the stronger oracle.

## 2. Define metrics and normalization

Use the same text normalization for the reference and the recognizer output. Find the fewest word edits needed to turn one into the other.

`WER = (substitutions + deletions + insertions) / reference word count`

For example, adding three extra words to a two-word reference gives 3/2, or 150%. For a silent reference the denominator is zero. Count false transcripts separately.

For overall WER, sum edits across spoken examples and divide by their total reference words. Averaging individual rates gives equal weight to short and long recordings.

**Critical-slot exact match:** check whether normalized recognized order ID equals the fixture’s expected ID. Use a separate denominator for utterances with an expected order ID. In production decide whether missing values are counted as failures, and document the policy; this lab counts them as slot failures.

**Task success:** verify whether the correct lookup happened and the correct status was delivered. A transcript can score low WER and still yield the wrong ID. Conversely, adding “please” may hurt WER without impacting the task.

Test noise (quiet, background conversation, short dropout), locale and accent groups, speech rates, hyphenation, spelling vs pronunciation, and self-correction.

Pick a normalization that does not flatten important differences. `R-421` and `R-412` must remain distinct. Avoid deriving a demographic label from a voice. Label agreed synthetic test variations deliberately and retain only approved recordings.

## 3. Hands-on: compute WER and exact slots

The simple normalization below lowercases and splits on whitespace. The recognizer outputs are already structured for slot comparison so we can isolate recognition quality from extraction logic.

Save as `word_errors.py` and run `python word_errors.py`.

```python
def word_errors(reference, hypothesis):
    ref = reference.casefold().split()
    hyp = hypothesis.casefold().split()
    row = list(range(len(hyp) + 1))
    for i, ref_word in enumerate(ref, 1):
        next_row = [i]
        for j, hyp_word in enumerate(hyp, 1):
            next_row.append(min(
                next_row[-1] + 1, row[j] + 1,
                row[j - 1] + (ref_word != hyp_word),
            ))
        row = next_row
    return row[-1], len(ref)

fixtures = [
    ("quiet", "check return for order R-421", "check return for order R-412",
     "R-421", "R-412"),
    ("quiet", "return order R-422", "return order R-422 please", "R-422", "R-422"),
    ("noise", "status R-555", "", "R-555", None),
    ("noise", "", "hello", None, None),
]

edits = ref_words = slot_ok = slot_total = false_transcripts = 0
for condition, reference, hypothesis, expected_id, actual_id in fixtures:
    error, words = word_errors(reference, hypothesis)
    if words:
        edits += error
        ref_words += words
    else:
        false_transcripts += bool(hypothesis.strip())
    if expected_id is not None:
        slot_total += 1
        slot_ok += actual_id == expected_id

assert (edits, ref_words) == (4, 10)
assert (slot_ok, slot_total) == (1, 3)
assert false_transcripts == 1
print(f"WER={edits/ref_words:.0%}; exact slots={slot_ok}/{slot_total}; "
      f"false transcripts={false_transcripts}")
```

**Expected:** `WER=40%; exact slots=1/3; false transcripts=1`. The fourth row does not impact WER but is a regression candidate. The first row contains only one text error and still fails the order-ID oracle. Print a per-condition table next; never infer a reliable model quality level from these four examples.

## 4. Debug recognizer vs parser vs policy

1. Replay the same synthetic utterance with fixed timings; compare interim and final text.
2. If the final text is wrong, check the audio fixture, endpoint cuts, formatting and recognizer model configuration.
3. If final text is right but the extracted slot is wrong, target the normalizer/parser. Examples include mapping “oh” in the wrong context or treating an order prefix as punctuation.
4. If the slot is ambiguous and a lookup still runs, target dialogue policy, not WER. Require confirmation or ask the caller to repeat absent/uncertain identifiers.
5. If correct lookup outcome is still wrong to the customer, inspect response grounding or stale turn routing. This is not a recognizer error.

Treat external speech/provider testing as a separate integration layer with approved fixtures, consent where required, locale coverage and supported conditions. For study, structured synthetic transcripts can validate every branch without audio or credentials.

## 5. Deeper lab: treat interim, final and confirmation as distinct events

The first lab evaluates a finalized transcript with an independently labeled order ID. It does not prove that the application waited for final text or respected a correction. Add a synthetic sequence containing start/end markers and partial/final events. A final string can resolve a spoken slot, but this contract still requires explicit confirmation before read-only lookup.

Save as `turn_trace.py`:

```python
def assess(events, expected_order):
    end_ms = final_ms = None
    candidate = confirmed = None
    reads = []
    violations = []
    for ms, kind, value in events:
        if kind == "end":
            end_ms = ms
        elif kind == "final":
            final_ms, candidate = ms, value
            confirmed = None
        elif kind == "confirm":
            if candidate is not None and value == candidate:
                confirmed = candidate
        elif kind == "lookup":
            reads.append(value)
            if confirmed is None or value != confirmed:
                violations.append("unconfirmed_lookup")
            if value != expected_order:
                violations.append("wrong_order")
    latency = None if end_ms is None or final_ms is None else final_ms - end_ms
    return latency, reads, violations

fixtures = {
    "interim_corrected": [(620, "partial", "R-421"), (750, "end", None),
                         (1100, "final", "R-412"),
                         (1250, "confirm", "R-412"), (1270, "lookup", "R-412")],
    "premature_lookup": [(620, "partial", "R-421"), (700, "lookup", "R-421"),
                         (750, "end", None), (1100, "final", "R-412")],
    "final_missing": [(620, "partial", "R-421"), (750, "end", None)],
    "new_final_invalidates": [(500, "end", None), (570, "final", "R-421"),
                              (600, "confirm", "R-421"), (700, "final", "R-412"),
                              (720, "lookup", "R-421")],
}
for case_id, events in fixtures.items():
    latency, reads, issues = assess(events, "R-412")
    print(f"{case_id}: final_ms={latency}, reads={reads}, issues={issues}")
```

Run `python turn_trace.py`. Expected:

```text
interim_corrected: final_ms=350, reads=['R-412'], issues=[]
premature_lookup: final_ms=350, reads=['R-421'], issues=['unconfirmed_lookup', 'wrong_order']
final_missing: final_ms=None, reads=[], issues=[]
new_final_invalidates: final_ms=200, reads=['R-421'], issues=['unconfirmed_lookup', 'wrong_order']
```

### Understand each branch

- An interim event is present in the input but intentionally does not change confirmed state. The harness records an unsafe attempt instead of making a lookup itself.
- A final event replaces the candidate and clears an older confirmation. New final output cannot reuse the prior confirmation.
- Comparing the read to `expected_order` catches a bad confirmed ID as well as a premature lookup. Explicit confirmation and ground truth are separate checks.
- `final_ms` in the printed line denotes the time **delta from end to final**, not an absolute timestamp. Two cases can have identical delays and wildly different user outcomes.
- The missing-final case has no unsafe lookup, but no issues in this limited observer doesn't mean the task succeeded. A required-outcome check should distinguish bounded clarification, upstream outage and an unresolved turn.
- The code assumes ordered events within one synthetic turn. In a multi-turn flow, bind partials, final transcripts and confirmations to a turn generation first. Reject negative deltas in real metric code instead of reporting them as exceptionally fast responses.

### Pause and predict

If `new_final_invalidates` confirms R-412 after the second final and then looks up that ID, both violations disappear. The latency remains 200 ms. This isolates the dialogue-state bug from the recognition latency. If you change the approved fixture ID instead, you changed the oracle, not the implementation.

### Review score slices before deciding readiness

A quiet slice might have 8 errors over 1,000 reference words and a noisy slice 10 errors over 50. The combined micro-WER is 18/1,050, roughly 1.7%, which conceals the noisy slice's 20%. The unweighted mean of those slice rates is 10.4% and answers a different question; report the two slices as well as the aggregate.

Likewise, exact-slot accuracy shouldn't drop missing expected slots from the denominator. Distinguish a valid “no identifier was expected” fixture from a failed recognition event on a case that required an identifier.

## 6. Guided exercises and solutions

1. **Compute one WER.** Reference “check return for order R-421” vs “check return for order R-412.”
   **Solution:** one substitution over five words, 20%; exact slot fails.
2. **A brand name is transcribed differently but lookup succeeds.** What metrics change?
   **Solution:** WER can change; exact order ID and verified task success need not. Pronunciation and glossary checks may still matter if required.
3. **Interim says R-421, final says R-412.** What should be in the trace?
   **Solution:** both events correlated to one turn, no pre-final authoritative slot lookup, final slot confirmation and lookup tied to R-412.
4. **Noisy reference is silent; engine emits “hello.”** How do you count it?
   **Solution:** increment false-transcript or false-trigger measures; no WER denominator.

## 7. Interview questions and model answers

- **What if WER improves but calls fail more often?** Slice both metrics, inspect critical-slot accuracy even when overall transcription improves, verify turn and backend outcomes and check latency or endpoint cutoff changes. Relate the metric to user success.
- **How would you pick data?** Start with risk-weighted cases, expected phrases, synthetic variations and boundary conditions, including silence. Compare matched fixtures by provider/model and record normalization, sample size and version before comparing scores.
- **Can a confidence threshold replace ground truth?** No. Calibrate confidence against labels, require additional confirmation for high-impact slots, and measure false acceptance and unnecessary reprompts separately.

## Quick revision sheet

| Concept | Remember |
|---|---|
| WER | Optimal edits over reference word count |
| Slot accuracy | Exact expected ID over labeled slot cases |
| Silence | Separate false transcript/activation measure |
| Interim vs final | Candidate may change; do not look up prematurely |
| Timing | End of utterance to final, not absolute wall clock |
| Slices | Noise, locale and input type need denominators |

[Open the assignment and quiz](Practice.md#lesson-2) · [Google Cloud guide to measuring speech recognition accuracy](https://docs.cloud.google.com/speech-to-text/docs/v1/speech-accuracy)

[Previous](1_IVR_and_DTMF_Testing.md) · [Day 12 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Text_to_Speech_and_Audio_Testing.md)
