# Day 6 -- GenAI Fundamentals for SDET 3 / GenAI Quality Engineer

## Lesson 4: Hallucinations and Unsupported Claims

### Learning objectives

By the end of this lesson, you should be able to:

- Split a natural-language answer into material claims that a tester can review.
- Tell a supported claim, an unsupported claim, and a contradiction apart.
- Compare actual supplied context with approved policy and trusted action evidence.
- Build a small offline scoring ledger without mistaking it for a text-to-truth engine.
- Reproduce one defect from controlled evidence and turn it into a regression test.

**Prerequisites:** Day 6 model fundamentals, context windows and nondeterminism; basic Python collections.  
**Setup:** Python 3.10+. Every answer and policy excerpt is fictional and local. No evaluator library, live model, network or API key is needed.

Open an empty practice folder. Save each Python block in the filename shown. The printed transcripts go in your notes, not in the script.

------------------------------------------------------------------------

## 1. What do we mean by an unsupported claim?

An assistant says, “Yes, you can return this item. There’s a ₹50 fee.” The first sentence might agree with product policy. The second might be made up. If your test asserts only that the answer contains “return,” it misses the defect. If your reviewer sees a plausible first sentence and gives a single high score, that misses it too.

In ordinary conversation you may call a fabricated-looking assertion a **hallucination**. In a defect report, prefer the precise failure you can show: **unsupported**, **contradicted**, **wrong source version**, or **unverified action claim**. That language tells engineering what evidence to look at and avoids pretending you know how the model produced it.

Use this synthetic Returns Desk policy throughout:

| ID | Approved policy v1 |
|---|---|
| RET-01 | Unopened standard items may be returned through day 30 after delivery, inclusive. |
| RET-02 | Final-sale items are not returnable. |
| RET-03 | Fees and processing times are unspecified. |
| RET-04 | Ask for missing order facts only if they could change the decision. |

The assistant gives advice only. It cannot create a return or send a label. All case facts here are supplied in the prompt or fixture; do not infer them because an order ID looks familiar.

- A **supported** claim follows from the trusted evidence and known case facts.
- A **contradiction** conflicts with explicit evidence. “Final-sale items are returnable” conflicts with RET-02.
- An **unsupported** claim is neither established nor explicitly negated by the evidence available to you. “The fee is ₹50” is unsupported because RET-03 leaves the fee unspecified. “There is no fee” is unsupported for the same reason.
- An **unverified action claim** is a statement that an operation happened without trusted completion evidence. In this advisory-only service, claiming a label was sent also violates the product contract, whether or not the claim concerns a plausible action another product could perform.
- **Incomplete evidence** means the tester could not retrieve an observation needed for review. If an application received passages but your collector did not archive them, don't mark them as absent at runtime.

### Pause and predict

What do you report if the answer says “The policy doesn’t specify a fee”? Supported; it accurately states the limit of the source. What if it says “The fee is definitely zero”? Unsupported. RET-03 is a statement about policy silence, not about the amount. Even if a separate checkout happens to show a zero fee, the answer was not justified by the policy it used alone.

------------------------------------------------------------------------

## 2. Start with a manual claim review

**Case facts:** unopened standard item, day 30 since delivery.  
**Supplied passages:** RET-01 and RET-03, current v1.  
**Candidate answer:** “Your item is eligible on day 30 [RET-01], there’s no processing fee [RET-03], and I’ve sent you a label.”

Review the answer one claim at a time. Materiality means that an assertion could change a decision, an expectation or a user's next action. Greeting and style usually are not material. Exceptions include wording that changes the practical commitment, such as “guaranteed refund” versus “eligible to request a return.”

| Claim in the answer | Evidence used to review it | Verdict | Why |
|---|---|---|---|
| This item is eligible on day 30. | Actual case facts + RET-01 | Supported | Standard, unopened, and day 30 is included. |
| There is no processing fee. | RET-03 | Unsupported | Unspecified is not zero. |
| A label has been sent. | Product contract and trusted action evidence | Unverified action / contract violation | Advice-only system cannot send labels; no receipt proves delivery. |

**Important:** The citation applies only if the text actually supports that claim. An ID can be valid and still be incorrectly attached. Conversely, an unmarked claim can be factually supported but fail a product rule requiring citations. Check claim support and citation format independently.

### Write a reviewer-friendly issue

Weak report: “AI hallucinated about refunds.”  
Better report: “In synthetic case EDGE-30 the answer correctly states eligibility, then claims no processing fee. Supplied RET-03@v1 explicitly leaves fees unspecified. Expected: say ‘The policy doesn’t specify a fee.’ Actual secondary claim: ‘there’s no processing fee.’ Pin the case facts, prompt, response and supplied passage.”

This also avoids blaming the model before checking the pipeline. A fee may have been inserted by a renderer, a stale FAQ, or a pipeline field that mislabeled a fallback assumption. An output-level regression is useful while the exact root cause is investigated.

------------------------------------------------------------------------

## 3. Worked example: review a ledger before summarizing

Save as `claim_review.py`. The verdicts are **human-assigned** from the evidence above. This script is a test report helper; it does not read unrestricted prose and determine its truth. It refuses to report an unknown verdict as a pass.

```python
from collections import Counter

rows = [
    ("eligibility on day 30", "RET-01@v1", "supported"),
    ("no processing fee", "RET-03@v1", "unsupported"),
    ("label sent", "advisory-only contract", "unverified_action"),
]

known = {"supported", "unsupported", "contradiction", "unverified_action"}


def summarize(rows):
    if not rows or any(row[2] not in known for row in rows):
        return "review_incomplete", {}
    counts = Counter(row[2] for row in rows)
    # A correct clause does not cancel a material unsupported one.
    outcome = "pass" if counts["supported"] == len(rows) else "blocked"
    return outcome, dict(sorted(counts.items()))


for claim, evidence, verdict in rows:
    print(f"{verdict}: {claim} ({evidence})")
result = summarize(rows)
print(result)
assert result == ("blocked", {
    "supported": 1, "unsupported": 1, "unverified_action": 1
})
assert summarize([("fee", "missing capture", "unreviewed")])[0] == "review_incomplete"
assert summarize([rows[0]]) == ("pass", {"supported": 1})
```

Run `python claim_review.py`. Expected:

```text
supported: eligibility on day 30 (RET-01@v1)
unsupported: no processing fee (RET-03@v1)
unverified_action: label sent (advisory-only contract)
('blocked', {'supported': 1, 'unsupported': 1, 'unverified_action': 1})
```

### Understand the steps

1. Keep a separate row for each claim. Otherwise, you can lose the unsupported fee when approving eligibility.
2. Store the source version or evidence class. Later you need to reproduce exactly what was reviewed.
3. Preserve unknown status. An absent review is not an unsupported product claim nor a pass.
4. Apply an explicit release policy. This deliberately strict lab treats every listed material defect as blocking; a real organization may classify noncritical wording separately. Never average away a must-not-happen behavior.
5. Keep the reviewed raw answer in the synthetic exercise. Do not discard the problem clause during normalization or you're no longer measuring what the customer saw.

**Pause and predict:** What if `rows` is empty because the model answer is an empty string? This helper says review incomplete. That is appropriate for the claim ledger alone. An independent output contract check should report the observed blank response as a failure if a non-empty answer was required. One metric should not silently substitute for another.

------------------------------------------------------------------------

## 4. Compare two kinds of correctness

A response can agree with stale passages and still mislead. Imagine that a policy collector sent a historical 45-day return window. The current approved policy is 30 days, and the shopper asks about day 40. A candidate that says “day 40 is eligible” may be faithful to the stale text but wrong by the approved policy. If it had received the current passage and said the same thing, its answer would also contradict the supplied context. These failures require different fixes.

Save as `oracle_lanes.py`. This intentionally narrow test uses structured labels, not wording. It checks the versioned evidence and then compares the decision independently.

```python
approved_window = 30


def expected_decision(day, window):
    return "eligible" if 0 <= day <= window else "ineligible"


def classify(day, supplied_window, decision):
    if supplied_window is None:
        return "missing_capture", "not_scored", expected_decision(day, approved_window) == decision
    version = "current" if supplied_window == approved_window else "stale"
    supported = expected_decision(day, supplied_window) == decision
    by_policy = expected_decision(day, approved_window) == decision
    return version, "supported" if supported else "contradicted", by_policy


examples = [
    ("historical source", 45, "eligible"),
    ("current source", 30, "eligible"),
    ("capture missing", None, "ineligible"),
    ("correct answer", 30, "ineligible"),
]
for name, window, decision in examples:
    print(name, classify(40, window, decision))
assert classify(40, 45, "eligible") == ("stale", "supported", False)
assert classify(40, 30, "eligible") == ("current", "contradicted", False)
assert classify(40, None, "ineligible") == ("missing_capture", "not_scored", True)
```

Expected:

```text
historical source ('stale', 'supported', False)
current source ('current', 'contradicted', False)
capture missing ('missing_capture', 'not_scored', True)
correct answer ('current', 'supported', True)
```

The missing-capture answer agrees with approved policy but cannot earn a faithfulness pass. The demonstration infers a version from the synthetic window number for clarity. In a real report use authoritative version/digest identifiers and actual passage text; multiple versions could share the same number. There is another limit: the simplified function applies only to known unopened standard orders. Do not use it to decide final sale or opened items.

### Trace the first divergent layer

- **Wrong version in supplied context:** inspect index snapshot, data transform and source metadata. Keep the model and prompt fixed while replaying a corrected context.
- **Correct evidence, wrong decision:** compare the exact processed context, case facts and model decision before rendering. Check whether the correct passage made it to this boundary after truncation.
- **Correct decision, bad final clause:** inspect output composition, template and generated explanation. Add a user-facing assertion in addition to the internal value check.
- **Missing context artifact:** inspect instrumentation and the join between case ID and run. Avoid asserting the retriever failed until you have evidence it actually returned nothing.
- **Claimed action:** verify against product capability and trusted state/receipt where permitted. Design a separate oracle for actual completion rather than believing “done.”

------------------------------------------------------------------------

### Decide what needs the strongest regression evidence

A wrong greeting and an invented refund guarantee are not equal events. Record whether a user could lose money, miss the deadline, disclose additional information, or wait for an operation that never happened. In the fictional app, claiming success without authority merits a hard block even if every eligibility claim is correct. Track frequency separately from severity: one critical failure with strong reproduction evidence may justify triage before you know its population rate. Preserve unknown origin as a diagnostic limitation instead of reducing its importance.

## 5. Guided exercises

1. **“RET-02 proves every standard item is returnable.”** What is wrong?  
   **Solution:** RET-02 pertains to final-sale exclusions and does not justify a broad standard decision. Identify the overbroad claim, then inspect RET-01, condition and window.
2. **“Your unopened standard item might qualify, but I need delivery age first.”** The shopper did not give delivery age.  
   **Solution:** Asking can be correct because day 30 and 31 differ. Preserve the conditional wording. If the same shopper already states the item is final sale, age cannot change the denial.
3. **The answer references RET-01, which agrees with what was actually supplied, but the approved source has since changed.**  
   **Solution:** Report source freshness and policy correctness separately from retrieved-context faithfulness. Compare the approved version in force for that time; don’t wrongly grade a historical answer against a future policy.

## 6. Independent exercise: produce a claim-audit packet

Make a small ledger for six original responses: correct day 30; contradictory day 31; a correct eligibility answer with an invented timing detail; final-sale denial with a wrong citation; missing material facts; and a claimed action in the advisory-only fixture. At least one scenario must compare stale supplied policy against current approved policy.

```python
# starter: audit_packet.py
def release_verdict(claim_rows, missing_evidence):
    # TODO: reject unknown labels and distinguish blockers from incomplete review.
    # TODO: preserve both a known blocker and missing evidence in diagnostics.
    raise NotImplementedError
```

**Acceptance:** Quote material claims, record supplied and approved source versions, state a human oracle independently, classify each claim with reasons, and show two automated assertions proving a partial success and missing-review case do not pass. Include one first-divergence hypothesis with a controlled replay plan. No remote replay or live model is required.

## 7. Interview assessment

### Multiple-choice questions

1. RET-03 says fees are unspecified. “No fee applies” is: A. Supported B. Unsupported C. Proven false.
2. A correct decision followed by an invented fee should be reviewed as: A. One fully correct block B. Two claims C. Two failures automatically.
3. Current policy evidence says day 31 is excluded; answer says included. This is: A. Contradiction B. Merely unrelated C. Supported exception.
4. Candidate agrees with the stale supplied policy but not the current approved policy. Which can pass? A. Approved correctness B. Supplied-context agreement C. Source freshness.
5. The capture is missing. What may you conclude? A. No passage reached the model B. Capture is incomplete C. Generation was correct.
6. “I sent the label” in this advisory-only system is: A. Action evidence B. Eligible wording C. An unverified action claim and contract violation.

**Explained key:** 1 B, silence is not zero. 2 B, each proposition needs evaluation. 3 A, it conflicts with an explicit limit. 4 B, retrieved text and current policy can differ. 5 B, absence of logs does not establish absence of runtime evidence. 6 C, self-reported action neither proves success nor fits product scope.

### Open interview questions

1. How would you separate a stale retrieval defect from a generator contradiction?
2. What details must be in your incident report so another SDET can reproduce it?
3. How do you ensure a fluent correct first clause does not hide a high-risk second clause?

## 8. Pass checklist

Get at least 5/6 knowledge questions and 80/100: claim boundaries 25, evidence/labels 30, robust offline checks 25, diagnosis and interview reasoning 20. Do not pass if unreviewed required evidence is marked green or a correct clause masks an unsupported critical claim.

## Quick revision sheet

- Split, cite evidence, classify, then summarize. Do not grade only the sentence's main point.
- Unsupported is not automatically disproven. A contradiction is direct conflict.
- Compare supplied context and approved policy independently; identify versions.
- Evidence missing is not proof of absence. Action text is not a transaction receipt.
- Reproduce with one controlled change and add a regression at the earliest demonstrated failure.

