# 4. Mentoring, triage and quality leadership

[Previous](3_Risk_Based_Test_Strategy.md) · [Day 13 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](../14_Mock_Interviews/1_Python_Coding_Mock.md)

## How would you coach a teammate whose test passed for the wrong reason?

A test checks whether the screen contains “received.” Two orders both have that status. The assistant displays the wrong order, yet the test passes. Use a small counterexample to help the author see which assertion is missing.

| What you observe | How to interpret it |
|---|---|
| Ask the teammate to predict the result when both orders share a status | You can tell whether the weakness is in the expected behavior or its implementation. |
| Pair on an assertion for the requested ID and returned record | Demonstrate a failing test before showing the correction. Verify the valid case still passes. |
| Ask them to handle a late result for an older request independently | Review their test and reasoning. This checks whether the idea transfers to another defect. |

**Try it yourself**

What would you say in triage while the cause is still under investigation?

**Check your reasoning**

“The response names the previous order after a correction. We reproduced it with two synthetic orders. I recommend holding this path while we compare the lookup and display records. We will retest both after the fix.”

### A sample interview answer

> I would start with a reproducible example, explain the customer impact and ask the author to predict the result. We would improve the assertion together. Then I would review a related case they wrote independently and give feedback on the reasoning.

---

## Worked examples

The worked code compares a word check with a check that follows the actual order. In the assignment, apply the same reasoning to a handoff that was requested but never confirmed.

**Prerequisite:** Day 13 Lesson 3 on traceable risks and release decisions.

**Setup:** Python 3.10+ standard library. The team, records, traces, and proposed discussion are fictional. Practice dialogue is for local role-play; no one is contacted and no production data is needed.

Save each example as the named file and run the command below it. Copy only Python code into the files.

## 1. Start with the work, not the person's title

The examples below use the same false pass for two purposes. First, decide what the release team needs to know. Then decide what would help the test author catch a similar failure independently.

**Quality leadership** is helping the team make reliable decisions from evidence. It can happen without a formal title: clarify intended behavior, expose a misleading test result, preserve a reproducible failure, and align the right owners. **Mentoring** means building another person's ability, not simply getting the task finished faster yourself. **Triage** means organizing facts, impact, urgency, and next actions; it is not an automatic root-cause determination.

A **false green** occurs when a test passes while the behavior it was meant to guard is wrong. In Returns Desk, an assistant may produce a natural sentence such as “Your return was received” for the wrong order.

Matching that sentence does not verify the order identity. A strong test compares the confirmed requested order, the independent trace from the lookup boundary, and the structured answer claim. Check rendered meaning separately if the phrasing must agree with metadata.

### A specific coaching note

| Part | Example |
|---|---|
| Observation | “The test currently searches the displayed sentence for ‘received’.” |
| Impact | “A response for a different order can still contain that word and pass.” |
| Next action | “Add one fixture with mismatched IDs; compare the confirmed order and independent lookup record with the displayed ID and status.” |

This wording addresses the observable assertion, not the teammate's motives or ability. It also leaves a measurable acceptance criterion. A remark such as “add more tests” doesn't tell the learner what change would improve the evidence.

## 2. Teach through model, pair, own, and review

| Stage | Mentor contributes | Learner contributes | Evidence of completion |
|---|---|---|---|
| Model | Demonstrates one narrowly scoped false green | Explains exactly what the weak assertion misses | Names missing evidence and impact without prompting |
| Pair | Asks guiding questions; lets learner drive the keyboard | Writes a focused bad fixture and improves the assertion | Known bad case rejected, correct case accepted |
| Own | Sets a bounded adjacent scenario and review time | Implements and documents it independently | Runnable regression with interpretable failure |
| Review | Gives precise feedback and measures transfer | Revises and demonstrates reasoning | Can repeat approach on a new boundary |

### Worked coaching dialogue

**Mentor:** “What does the sentence assertion prove even if we don't know the requested order?”
**Tester:** “It proves only that the reply contains the word.”
**Mentor:** “Right. If the source lookup and the current order disagree, which observation would you trust first?”
**Tester:** “I'd start with the confirmed requested order and the independent lookup record for this attempt, then compare against the claim.”
**Mentor:** “Run your old test on a known mismatched fixture. Then drive while we write the smallest better assertion.”
**Tester:** “The bad reply passed before. With matching order and attempt checks, it fails.”
**Mentor:** “Great. You own one adjacent stale-attempt case. Bring the exact output and explain what it guards at review.”

The mentor asks a diagnostic question before prescribing the answer, and the learner owns the next case. In the review, don't insist on your implementation if the alternative observes the same boundary independently, isolates input state, and is maintainable.

### Worked lab: compare a word check with independent evidence

Save as `01_coach_false_green.py`.

```python
def weak_check(display):
    return "received" in display["sentence"].casefold()

def evidence_check(expected, lookup, display):
    return (
        expected["attempt"] == lookup["attempt"] == display["attempt"]
        and expected["order_id"] == lookup["order_id"] == display["order_id"]
        and lookup["status"] == display["status"]
    )

expected = {"attempt": "try-2", "order_id": "R-421"}
mismatch_lookup = {"attempt": "try-2", "order_id": "R-412", "status": "RECEIVED"}
mismatch_display = dict(mismatch_lookup, sentence="Your return was received.")
correct_lookup = {"attempt": "try-2", "order_id": "R-421", "status": "IN_TRANSIT"}
correct_display = dict(correct_lookup, sentence="Your return is in transit.")
old_lookup = dict(correct_lookup, attempt="try-1")
old_display = dict(old_lookup, sentence="Your return is in transit.")

cases = [
    ("wrong-order", mismatch_lookup, mismatch_display, True, False),
    ("right-order", correct_lookup, correct_display, False, True),
    ("old-attempt", old_lookup, old_display, False, False),
]
for name, lookup, display, expect_weak, expect_strong in cases:
    weak = weak_check(display)
    strong = evidence_check(expected, lookup, display)
    assert (weak, strong) == (expect_weak, expect_strong), name
    print(f"{name}: word-check={weak}; evidence-check={strong}")
```

Run `python 01_coach_false_green.py`. Exact output:

```text
wrong-order: word-check=True; evidence-check=False
right-order: word-check=False; evidence-check=True
old-attempt: word-check=False; evidence-check=False
```

### Explain the three outcomes

1. **Wrong order:** The weak assertion gives a false green. Adding independent order evidence rejects it even if lookup and display agree with each other on the wrong order.
2. **Right order:** The old test rejects a correct status because it expected one word. A well-designed oracle tolerates valid wording and follows the known status result.
3. **Old attempt:** An old trace and answer can match each other perfectly. Correlation with the active attempt still matters, so compare all snapshots with the expected attempt.

These teaching fixtures show structural evidence. The strong check does not read the displayed sentence's semantic meaning. For example, a display could carry a correct `IN_TRANSIT` field and a misleading “refunded” sentence.

That mismatch needs an independent semantic verification or a documented renderer contract. Good mentoring includes explaining that limitation, not presenting one improved function as a universal fix.

## 3. Run a fact-first triage discussion

A useful triage note distinguishes **facts**, **hypotheses**, and **unknowns**. Facts are observations you can tie to evidence; hypotheses are explanations to test; unknowns are unanswered questions that matter for the decision.

Never write “the model is broken” merely because the wrong words reached the speaker. A stale callback, response-shaping error, delayed playback queue, or test fixture could each produce a similar symptom.

### Worked triage artifact

| Field | Fictional observation |
|---|---|
| Run and case | Nightly voice fixture `voice-47`, corrected-order scenario |
| Expected | Caller confirms R-412 after correcting R-421; only R-412 status may be spoken |
| First observed result | Playback asserted R-421's status after the R-412 confirmation |
| Independent evidence | Ordered fixture trace links the spoken result to the older lookup |
| User impact | Caller could act on a status belonging to a different order |
| Hypothesis | Late callback may not be filtered, or playback fixture may order events incorrectly |
| Unknown | Whether controlled replay reproduces it; broader slice frequency |
| Action | Channel owner replays sequence; service owner verifies returned IDs; QA preserves first failure and adds regression |
| Exit condition | Fixed candidate passes the recorded correction fixture and adjacent timeout/correction tests with no stale output |

**Severity** is impact if the failure occurs. **Frequency** is how often it occurs under observed conditions. A single confirmed wrong-order status is still serious even if other fixtures pass. State the observed case count and context; don't extrapolate one fixture to all calls. Conversely, a green rerun does not erase the original observed failure.

### A practical triage sequence

1. Capture the run ID, fixture, versions, expected result, first failure, and independent observations.
2. Preserve first attempt and reruns as different observations. Use a controlled replay, not “repeat until green.”
3. Assign who verifies the suspected boundary, who implements remediation if confirmed, and who decides release scope. These may be different people.
4. Name the next check-in condition and explicit exit evidence. Ask about adjacent failure modes rather than stopping at the one easiest replay.
5. If a test is temporarily quarantined, record reason, compensating coverage, owner, and expiry. For a critical required signal, missing evidence remains a release problem.

## 4. Communicate the decision and coach for transfer

A short escalation leads with the decision or recommendation, why it matters, what is independently verified, who acts, and when the decision can change.

> **Recommendation:** Hold the voice expansion pending replay and fix verification. One synthetic correction case announced a previous order's status after the caller confirmed the new order. The trace identifies the older lookup associated with the spoken result. It does not yet establish why playback accepted it. The channel owner will reproduce the event sequence; QA will verify the corrected candidate on the required correction and timeout fixtures. The release owner can reconsider when those artifacts are available.

This does not imply that a coaching mentor owns the rollout decision. It also doesn't frame a single fixture as proof that every voice call is affected. If the rest of the candidate can ship to a separately supported scope, present that option with assumptions and rollback evidence; don't relabel the untested scope as ready.

### What improved mentoring looks like

Give the learner a fresh pair of cases. Can they reject a known bad result, accept a correct one and explain how they knew which was which?

For a later review, count how many of five new tests use independent evidence. Only report what you observed. One pairing session cannot establish a team-wide productivity gain.

### Guided exercises and solutions

1. **A teammate reruns an intermittent case until the panel is green.**
   **Solution:** Preserve the first failure. Pair on one controlled reproduction. Make retries observable and distinguish fixture, service, and app hypotheses. Have the learner own preservation and one repeatable case rather than taking over the whole suite.
2. **A reviewer says “test all edge cases.”**
   **Solution:** Ask for a concrete user risk. For example: add a late callback after an order correction and verify the active order, result correlation, and absence of stale playback.
3. **A developer proposes moving an expensive UI check to a deterministic replay.**
   **Solution:** Compare observed boundaries and what evidence is lost. Move state permutations down if the replay has an independent oracle; retain a small UI/voice smoke for rendering or playback behavior.
4. **An interview asks whether you led an organization-wide change, but you only paired on one suite.**
   **Solution:** Describe the actual scope. Say what you observed, what you did, and the result you verified. Distinguish team work and avoid a metric you cannot substantiate.

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_Risk_Based_Test_Strategy.md) · [Day 13 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](../14_Mock_Interviews/1_Python_Coding_Mock.md)
