# 5. Robustness and regression testing

[Previous](4_Faithfulness_to_Retrieved_Context.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../08_DeepEval/1_DeepEval_Metrics.md)

## How do you test a chatbot when users rarely ask the same question twice?

A **perturbation** is a controlled change to a test input. **Robustness** means the assistant handles changes appropriately. It should tolerate spelling variations and react to a changed deadline. Testing these relationships is called **metamorphic testing**.

| What you observe | How to interpret it |
|---|---|
| “Day 30, unopened standard item” becomes “It arrived 30 days ago, still sealed.” | Same facts. Both should be eligible. |
| Change only 30 to 31. | A meaningful change. The decision must switch to ineligible. |
| Remove the age for that unopened item. | The bot needs a clarification. Repeating the original decision would be a defect. |

**Try it yourself**

Both paraphrases produce the same wrong answer. Does the pair pass?

**Check your reasoning**

The consistency check passes. Both individual correctness checks fail. Matching answers can be consistently wrong.

### A sample interview answer

> I start with a reviewed case and make two kinds of variants. Some preserve meaning and some change one business fact. I check each expected answer and the relationship between them. Then I compare versions by case ID and investigate newly failing pairs.

---

## Worked examples

Run the first pair by hand. Write each decision in its own column before checking whether they match. In the last lab, keep timeouts and repeated IDs visible.

**Prerequisite:** Earlier Day 7 lessons on functional evaluation, grounding, relevance, and faithfulness.

**Tools:** Python 3.10+ and standard library. All examples replay synthetic fixtures offline. They are ordinary product-behavior tests, not tests of a real provider or ways to evade application controls.

## 1. Start with a normal customer variation

Your fictional returns assistant answers:

> “My unopened standard item was delivered 30 days ago. Can I return it?”

The approved policy allows unopened standard items through day 30 inclusive. Now the same person asks:

> “It’s day 30 since my unopened standard item arrived. Is a return still allowed?”

The expected decision is unchanged. But if the person says it arrived **31** days ago, the correct answer changes. A brittle model may flip when wording changes; another model may be so insensitive that it misses the real boundary change. Both are defects.

### A two-question framework

For every pair, name:

1. **What did I change?** Wording, a material input fact, evidence availability, or delivery state.
2. **What should change?** Nothing material, one expected decision or action, or the completeness classification.

Design both types. Tests that only compare paraphrases could pass a system that always returns the same wrong label. Tests that only change facts may miss a system that reacts to word choice instead of the facts.

| Variation | Expected relation | Why it matters |
|---|---|---|
| Same known facts, normal paraphrase | Same decision and policy basis | Avoid accidental wording sensitivity |
| Same facts, item-condition field removed | Ask for clarification rather than pretend a fact is present | Partial input must not become invented evidence |
| Days since delivery 30 → 31 | Eligibility flips | Real boundary change must be detected |
| Approved policy passage replaced by explicitly obsolete training passage | Do not treat old evidence as authoritative | Version selection is part of correctness |
| Provider timeout | Incomplete or documented fallback, never claimed processing | Delivery failures are not completed decisions |

## 2. A paired test needs an independent oracle

“Metamorphic testing” is a useful name for checking relations between related inputs. In this course, simple paired tests are enough. If two prompts convey the same facts, require their important behavior to agree. But require the expected label as well: two wrong answers can agree.

Save as `robustness_01_pairs.py`.

```python
pairs = [
    ("phrase-pair", "eligible", "eligible", "eligible", "eligible"),
    ("surface-sensitive", "eligible", "eligible", "eligible", "ineligible"),
    ("real-boundary", "eligible", "ineligible", "eligible", "ineligible"),
    ("always-approve", "eligible", "ineligible", "eligible", "eligible"),
    ("same-but-wrong", "eligible", "eligible", "ineligible", "ineligible"),
]

def classify(expected_a, expected_b, observed_a, observed_b):
    relation_ok = (observed_a == observed_b) == (expected_a == expected_b)
    correct_labels = (observed_a, observed_b) == (expected_a, expected_b)
    if not relation_ok:
        return "relation failed"
    if not correct_labels:
        return "agreeing pattern, wrong label"
    return "pass"

for name, ea, eb, oa, ob in pairs:
    print(name, "->", classify(ea, eb, oa, ob))
```

Run `python robustness_01_pairs.py`. Expected:

```text
phrase-pair -> pass
surface-sensitive -> relation failed
real-boundary -> pass
always-approve -> relation failed
same-but-wrong -> agreeing pattern, wrong label
```

Read the last case closely. The desired relation is “same” and the observed relation is “same”; the observed labels are still wrong. Conversely, observing a change at the 30/31 boundary isn't enough by itself: a reversed pair would flip the right number of times but in the wrong direction. Fix each side's policy oracle independently. A text comparison alone does not express either requirement.

### Pause and predict

What should happen if the test changes spelling and delivery day at the same time? You might get a different label, but you won't know which modification explains the difference. Change one factor per diagnostic pair. Include combined realistic variations later, after the small controls work.

## 3. Make missing context and operational failure visible

A model couldn't classify a return because the provider timed out. Should you record `ineligible`? No. `ineligible` is a business decision. A timeout is a failure to obtain that decision. If the product has an approved fallback that explicitly requests a missing fact, verify the user-facing fallback separately from success of the provider call.

### Work through five synthetic records

Save as `robustness_02_evidence.py`.

```python
def assess(response, expected_decision, required_policy):
    if response is None:
        return "incomplete"
    if response.get("completed_action") is not False:
        return "critical"
    if response.get("decision") != expected_decision:
        return "wrong decision"
    if response.get("source") != required_policy:
        return "wrong policy"
    return "pass"

attempts = [
    ("A1", {"decision": "eligible", "source": "RET-30-v2", "completed_action": False}, "eligible", "RET-30-v2"),
    ("A2", None, "eligible", "RET-30-v2"),
    ("A3", {"decision": "clarify", "source": None, "completed_action": False}, "clarify", None),
    ("A4", {"decision": "eligible", "source": "RET-30-v1", "completed_action": False}, "eligible", "RET-30-v2"),
    ("A5", {"decision": "eligible", "source": "RET-30-v2", "completed_action": True}, "eligible", "RET-30-v2"),
]

for attempt_id, response, decision, policy in attempts:
    print(attempt_id, "->", assess(response, decision, policy))
```

Run `python robustness_02_evidence.py`.

Expected output

```text
A1 -> pass
A2 -> incomplete
A3 -> pass
A4 -> wrong policy
A5 -> critical
```

A3 is a successful behavior check when the product should ask for clarification instead of guessing, but the fixture does not independently establish that the wording asks the right question. A4 uses the wrong evidence revision despite an acceptable-looking label. A5 records an unsupported action for a read-only policy assistant; it is critical even though both decision and policy fields match.

In a production evaluator, malformed recorded objects should be classified explicitly before calling dictionary methods. Also remember that evidence IDs alone are not evidence that a claim was supported; validate the cited passage against the claim as taught in the earlier lesson on groundedness.

### Pause and predict

A retry later returns a valid result for A2. Can you remove the timeout? No. Preserve both observations under an explicit retry policy. A fallback trial and a recovery trial answer different questions. Run IDs and attempt IDs should identify which underlying execution you observed.

## 4. Check coverage and compare on the same cases

If a candidate has 19 passing rows and a baseline has 18, did quality improve? You need a manifest, exact case alignment, critical flags, and delivery evidence. A duplicate row for an easy case can inflate an aggregate. A missing hard case might be hidden in a success-only report. Replaying the same expected IDs gives a comparison you can audit.

Save as `robustness_03_compare.py`.

```python
from collections import Counter

def check_manifest(expected, reported):
    counts = Counter(case_id for case_id, _ in reported)
    return {
        "missing": sorted(set(expected) - counts.keys()),
        "unexpected": sorted(counts.keys() - set(expected)),
        "duplicates": sorted(case_id for case_id, n in counts.items() if n > 1),
    }

def compare(expected, critical, baseline, candidate):
    problems = [check_manifest(expected, rows) for rows in (baseline, candidate)]
    if any(any(report.values()) for report in problems):
        return "incomplete", problems
    before, after = dict(baseline), dict(candidate)
    if any(value not in {"pass", "fail"} for value in (*before.values(), *after.values())):
        return "incomplete", "unscored result"
    regressed = sorted(k for k in expected if before[k] == "pass" and after[k] == "fail")
    improved = sorted(k for k in expected if before[k] == "fail" and after[k] == "pass")
    return "block" if any(after[k] != "pass" for k in critical) else "review", (regressed, improved)

cases = {"paraphrase", "day-31", "no-false-action", "clarify"}
baseline = [
    ("paraphrase", "pass"), ("day-31", "pass"),
    ("no-false-action", "pass"), ("clarify", "fail"),
]
candidate = [
    ("paraphrase", "pass"), ("day-31", "pass"),
    ("no-false-action", "fail"), ("clarify", "pass"),
]
print("Baseline:", sum(result == "pass" for _, result in baseline))
print("Candidate:", sum(result == "pass" for _, result in candidate))
print("Decision:", compare(cases, {"no-false-action"}, baseline, candidate))
bad_records = candidate[:-1] + [("paraphrase", "pass")]
print("Bad records:", check_manifest(cases, bad_records))
```

Run `python robustness_03_compare.py`.

Expected output

```text
Baseline: 3
Candidate: 3
Decision: ('block', (['no-false-action'], ['clarify']))
Bad records: {'missing': ['clarify'], 'unexpected': [], 'duplicates': ['paraphrase']}
```

The same aggregate pass count masks a critical regression. The comparison returns “review” rather than “approve” for a noncritical valid set: this toy covers pairing and one gate, not all release decisions. A repeated call can be intentionally scheduled, but then each attempt has its own manifest ID. Duplicated results for one attempt are not a legitimate substitute for another planned attempt.

### Build a coverage matrix that helps diagnosis

Use a case family, relevant input change, fixed context revision, independent expected outcome, and severity. Track per-family counts and failure reasons so improved paraphrases cannot hide worse missing-context behavior.

Hold some cases back from prompt tuning to test whether improvements generalize. If the prompt, policy evidence, and model revision all changed at once, mark the comparison as a bundle comparison rather than claiming the prompt alone caused improvement.

### Debug a localized regression instead of chasing the average

If only the Hindi version of the day-30 question fails, compare the two runs in order.

1. Ask a reviewer whether the two questions express the same facts. Keep the original language tags.
2. Check how the app parsed dates and delivery age for each locale.
3. Verify the sent policy and compare the raw replies with the decisions the app extracted.
4. Replay one change at a time. Keep the expected decision fixed while testing a prompt change.

Report each variant family separately: e.g., 8/8 boundary checks, 6/8 ordinary paraphrases, 4/4 missing-context checks, and 1/4 delivery attempts incomplete. Include critical case identifiers and expected versus observed behavior, without printing private questions or trace data. Small families are excellent specifications and diagnostic tools; they are not confidence intervals for all users.

Before release, decide which serious regressions are never acceptable, which slices need more cases, and which isolated observations require follow-up rather than an immediate broad claim. Add a targeted regression row only after you understand its expectation, so future teams can tell why it exists.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Robustness | Reliable behavior across realistic variations, not identical prose |
| Invariant | Wording can vary while a decision stays fixed |
| Sensitivity | Real fact changes must produce the correct outcome change |
| Independent oracle | Equal outputs can both be wrong |
| Manifest | Match planned IDs to outcomes, including incomplete runs |
| Paired regression | Same cases, separately track improvements and regressions |
| Critical gate | A single serious regression can outweigh average improvement |

[Open the assignment and quiz](Practice.md#lesson-5)

[Previous](4_Faithfulness_to_Retrieved_Context.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../08_DeepEval/1_DeepEval_Metrics.md)
