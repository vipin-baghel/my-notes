# Day 12 · Lesson 02 — Speech-to-Text Quality and Critical Slots

**Study block:** 65–85 minutes · **Level:** beginner to intermediate  
**Prerequisites:** Python functions and assertions. The example uses synthetic transcripts only; no audio recording or cloud STT account is required.

### Learning objectives

- Explain interim vs final transcripts, endpoint detection, and the difference between text accuracy and task accuracy.
- Compute word error rate (WER), interpret substitutions/deletions/insertions, and report meaningful denominators.
- Test critical order ID slots independently and propose a fail-safe rule for uncertainty.
- Create slices that make recognition regressions visible rather than hiding them in an average.

------------------------------------------------------------------------

### Open the lab: separate a text error from a task error

Use Python 3.10+ in an empty folder. No example records or processes anyone's actual speech. A recognizer's output is represented by invented text events; therefore you can test metric arithmetic, endpoint interpretation and the confirmation contract, not infer real recognizer accuracy.

Think about dictating a return number to a colleague. If they write “kindly” instead of “please,” there is one text error with no consequence for the lookup. If they swap a single digit at the end, there is also one text error, but the lookup may query the wrong order. Testing only transcription quality would count the same number of word edits for both. Start by identifying the exact user outcome you are protecting, which ID tokens must match, and when the workflow may proceed.

### Manual baseline: draw a turn timeline

Suppose speech begins at 100 ms, ends at 750 ms, and final text arrives at 1,100 ms. End-of-speech to final transcript is 350 ms. That interval can include endpoint detection, recognition, buffering and event delivery; it isn't the recognizer's isolated processing latency unless measured at its boundary. If the customer corrected their order before final text, confirm the final ID rather than trusting the faster interim one. A missing final event has no latency measurement; report its frequency separately.
------------------------------------------------------------------------

## 1. Understand the STT boundary

An automated speech recognizer (STT/ASR) converts audio to text. Streaming systems may emit provisional text before the user finishes; the final transcript can differ. Endpoint detection decides when an utterance ended. A conversational system should not treat interim text as a confirmed order ID unless its documented design explicitly supports reversible speculation. The fictional returns app waits for the finalized transcript and asks the caller to confirm the ID before using it.

Signals to capture: fixture ID, noise profile, locale, recording or simulation conditions, final transcript, normalized reference, timestamps, extracted slot, confidence when available and dialogue decision. Confidence can be useful but is not proof of correctness or necessarily comparable across models or languages. A precise expected ID from a fixture is the stronger oracle.

## 2. Define metrics and normalization

**Word error rate** compares a hypothesis against a reference after applying a documented normalization: `WER = (substitutions + deletions + insertions) / reference word count`. Errors come from an optimal alignment, not simply comparing characters at matching indices. WER can exceed 100% when insertion count is large. A silent fixture’s reference has zero words, so measure false transcripts or false route triggers separately. For overall WER across utterances, sum edit counts and divide by total reference words. A simple average of per-utterance WERs gives each utterance equal weight and may answer a different question.

**Critical-slot exact match:** check whether normalized recognized order ID equals the fixture’s expected ID. Use a separate denominator for utterances with an expected order ID. In production decide whether missing values are counted as failures, and document the policy; this lab counts them as slot failures. **Task success:** verify whether the correct lookup happened and the correct status was delivered. A transcript can score low WER and still yield the wrong ID. Conversely, adding “please” may hurt WER without impacting the task.

Test noise (quiet, background conversation, short dropout), locale and accent groups, speech rates, hyphenation, spelling vs pronunciation, and self-correction. Pick a normalization that does not flatten important differences. `R-421` and `R-412` must remain distinct. Avoid deriving a demographic label from a voice. Label agreed synthetic test variations deliberately and retain only approved recordings.

## 3. Hands-on: compute WER and exact slots

The simple normalization below lowercases and splits on whitespace. The recognizer outputs are already structured for slot comparison so we can isolate recognition quality from extraction logic. Save and run this file with Python 3.10+.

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

A quiet slice might have 8 errors over 1,000 reference words and a noisy slice 10 errors over 50. The combined micro-WER is 18/1,050, roughly 1.7%, which conceals the noisy slice's 20%. The unweighted mean of those slice rates is 10.4% and answers a different question; report the two slices as well as the aggregate. Likewise, exact-slot accuracy shouldn't drop missing expected slots from the denominator. Distinguish a valid “no identifier was expected” fixture from a failed recognition event on a case that required an identifier.
------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 8. Practical exercise: assemble an offline recognition scorecard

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

## 9. Interview assessment

### Multiple-choice questions

**Q1. One substitution in a five-word reference yields:** A. 20% WER. B. 5%. C. 0%. D. 100%.  
**Q2. What measures wrong digits that barely affect WER?** A. Total latency. B. Exact critical-slot match. C. Silence duration. D. Sample size alone.  
**Q3. How do you score silent references?** A. WER always zero. B. WER always 100%. C. Separate false-transcript/activation outcomes. D. Delete them.  
**Q4. Which event provides the candidate used here?** A. First partial. B. Setup time. C. Any old turn result. D. Final transcript, then confirmation.  
**Q5. Ten tiny noisy samples are masked by a large quiet slice. What helps?** A. Report each slice with counts. B. Drop noise. C. Round the global score. D. Trust one example.  
**Q6. A final event never arrives. What is final latency?** A. Zero. B. Unknown for that turn; record the outcome. C. The mean. D. Its first partial time.

### Answer key

1. **A.** An edit over five reference words is one fifth.
2. **B.** The slot focuses on a business-critical value, not arbitrary word counts.
3. **C.** Silence has no WER denominator but has important expected behavior.
4. **D.** A partial hypothesis is not an authoritative identifier.
5. **A.** Slices reveal which users and conditions regress.
6. **B.** Keep missing or timed-out output distinct from a measured latency.

### Conceptual interview questions

1. WER improves but wrong-order lookups increase. How do you localize the defect?
2. How would you set up a paired recognizer benchmark without reusing private speech or confounding locale and noise?
3. Where would you add timestamps to distinguish endpoint detection from downstream dialogue delay?

## Quick revision sheet and pass checklist

| Concept | Remember |
|---|---|
| WER | Optimal edits over reference word count |
| Slot accuracy | Exact expected ID over labeled slot cases |
| Silence | Separate false transcript/activation measure |
| Interim vs final | Candidate may change; do not look up prematurely |
| Timing | End of utterance to final, not absolute wall clock |
| Slices | Noise, locale and input type need denominators |

- [ ] Run both offline labs and explain one low-WER critical failure.
- [ ] Submit your scorer and traces with a negative and positive confirmation control.
- [ ] Score **5/6** or higher and explain the open questions.

Primary reference: [Google Cloud: speech-recognition accuracy](https://docs.cloud.google.com/speech-to-text/docs/v1/speech-accuracy).

**End of Lesson 2 -- Speech-to-Text.**
