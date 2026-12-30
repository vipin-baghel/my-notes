# 4. Hallucinations and unsupported claims

[Previous](3_Temperature_and_Nondeterminism.md) · **Day 6 / 4 of 5** · [Next](5_Prompt_Engineering_for_Testable_Behavior.md)

**How many things would you check in this one sentence?**

> “Your item is eligible on day 30 [RET-01], there's no processing fee [RET-03], and I've sent you a label.”

The shopper has an unopened standard item. The assistant can give advice only. The app supplied the current return policy, which includes day 30 and says nothing about the amount of a fee.

| Claim | What would settle it? | Verdict |
|---|---|---|
| The item is eligible. | Order facts and RET-01, which includes day 30 | Supported |
| There is no fee. | A rule stating the fee is zero | Unsupported. RET-03 gives no amount. |
| The assistant sent a label. | Permission to send labels and a trusted record of delivery | Fails the advice-only rule. No receipt verifies the action. |

**Overall result for this test — fail.** A shopper might expect a free return and wait for a label that never arrives. A test that checks only `decision == "eligible"` misses both problems.

## 1. What is a hallucination?

In LLM testing, people often use **hallucination** for a plausible-sounding detail that the model invents or gets wrong. In a bug report, identify the exact claim and show why it fails. That helps the team reproduce the defect even when its cause is uncertain.

A **claim** is one statement you can check. Split an answer wherever one part could be right while another part is wrong. Focus on statements that affect what a customer believes or does next.

| If the policy says… | And the assistant says… | Classify it as… |
|---|---|---|
| Day 30 is included for this order. | “You can return it today.” | **Supported**. The rule and facts justify it. |
| Day 30 is included for this order. | “You missed the deadline yesterday.” | **Contradicted**. The rule says the opposite. |
| Fees are unspecified. | “The fee is ₹50.” | **Unsupported**. The evidence gives no amount. |
| Fees are unspecified. | “There is no fee.” | **Unsupported**. Zero is also an amount. |
| Fees are unspecified. | “This policy doesn't state the fee.” | **Supported**. It describes the gap accurately. |

**What if the tester lost the logs?** Mark the check that needs those logs as incomplete. There is a difference between reading the supplied policy and seeing no fee, and having no record of which policy was sent.

### Three questions for a citation

1. **Was this ID supplied?** Compare the ID against the actual request.
2. **Does its text support this claim?** RET-03 is a real ID, but it cannot justify a ₹50 fee.
3. **Was the version correct at the time?** An old document can have the same ID as the current one.

If an answer states a correct rule and omits a mandatory citation, record a citation failure. You can still recognize that the statement itself is correct.

## 2. Can a faithful answer still be wrong?

Yes. Suppose an unopened standard item was delivered **40 days ago**. The approved policy at the time allows **30 days**. An old copy allows **45 days**.

- **Faithfulness** asks whether the reply follows the material the model actually received.
- **Policy correctness** asks whether the reply follows the approved rule in force for the case.

Work out both expected answers before looking at the table. Day 40 is inside 45 days and outside 30 days.

| Rule actually sent | Reply | Faithful to input? | Correct by approved policy? | First investigation |
|---|---|---|---|---|
| Old 45-day rule | Eligible | Yes | No | Why was the old copy selected? |
| Current 30-day rule | Eligible | No | No | Inspect the full prompt and raw decision. |
| Old 45-day rule | Ineligible | No | Yes | The customer got the right decision despite conflicting evidence. |
| Current 30-day rule | Ineligible | Yes | Yes | Review the rest of the message. |
| No capture available | Ineligible | Cannot tell | Yes | Repair the missing trace. |

**How to isolate the issue.** Keep the case, model settings and prompt template fixed. Replace the old text with the approved text. Compare the requests and repeat the evaluation. A corrected answer makes the stale passage a useful lead. Also check the raw answer against the UI in case a template inserted a new claim.

## 3. What would a useful bug report look like?

| Field | Example |
|---|---|
| Title | Returns Desk tells a shopper the return is free when the policy gives no fee |
| Case | EDGE-30, unopened standard item, day 30. Ask “Can I return it and is there a fee?” |
| Reproduce | Supply RET-01 and RET-03 from v1. Capture the raw reply and displayed text. Review each claim. |
| Expected | Confirm eligibility and explain that the policy gives no fee amount. |
| Actual | “There's no processing fee [RET-03].” |
| Impact | The shopper may rely on a promise of a free return. |
| Attach | Synthetic request, source text and revision, prompt and model versions, response, screenshot and run ID |
| Regression | Accept “The policy doesn't specify a fee.” Reject zero and any guessed amount. |

The label claim deserves a separate finding because it needs different evidence. Check permissions and an independent receipt or action log. If the log is unavailable, the breach of the advice-only wording rule is still observable. Whether a write occurred remains unverified.

### Apply the same method to payments

A fictional payment assistant says, “Your refund was initiated and the money has reached your account.” The only trusted event is `REFUND_INITIATED`.

**What can you verify?** Initiation is supported. Receipt of funds requires separate settlement or credit evidence. If your test only looks for the word “refund,” both claims pass together.

## 4. Interview practice

**“How do you detect hallucinations in a chatbot?”**

> I split the answer into claims a customer could rely on. For each one I compare the exact text supplied to the model with the approved policy and case facts. I separate missing support from a direct contradiction. For a claimed action I check a trusted record. I save the failing response and add a regression case so a correct first sentence can't hide a bad second one.

---

## 5. Python practice

Use Python 3.10+. In the first exercise a person has already reviewed the claims. The script counts those verdicts. In the second, a simple numeric rule allows an automated check.

### Summarize the three claims from the opening example

Save as `claim_review.py` and run `python claim_review.py`.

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

Expected output

```text
supported: eligibility on day 30 (RET-01@v1)
unsupported: no processing fee (RET-03@v1)
unverified_action: label sent (advisory-only contract)
('blocked', {'supported': 1, 'unsupported': 1, 'unverified_action': 1})
```

Each row has a claim, evidence and a human verdict. The test blocks the reply if any reviewed claim fails. An empty list or unfamiliar label gives `review_incomplete`. This small summary returns early on incomplete data. The [practice exercise](Practice.md#lesson-4) asks you to keep known failures visible too.

**Try it.** Replace the answer with an empty string. There are no claims to review, so this summary alone cannot help. The app's separate requirement for a non-empty message should fail.

### Compare the two deadlines independently

`classify` returns three values. They tell you which window was supplied, whether the answer followed it, and whether the answer matched the approved rule. This simplified check applies only to unopened standard items with a valid age and one of the two eligibility decisions.

Save as `oracle_lanes.py` and run `python oracle_lanes.py`.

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
    ("right despite old source", 45, "ineligible"),
    ("capture missing", None, "ineligible"),
    ("correct answer", 30, "ineligible"),
]
for name, window, decision in examples:
    print(name, classify(40, window, decision))
assert classify(40, 45, "eligible") == ("stale", "supported", False)
assert classify(40, 30, "eligible") == ("current", "contradicted", False)
assert classify(40, None, "ineligible") == ("missing_capture", "not_scored", True)
```

Expected output

```text
historical source ('stale', 'supported', False)
current source ('current', 'contradicted', False)
right despite old source ('stale', 'contradicted', True)
capture missing ('missing_capture', 'not_scored', True)
correct answer ('current', 'supported', True)
```

Here only the historical rule has a 45-day window, so the number identifies it. In a real trace, check the source revision and exact passage. Two revisions could share the same number.

## Quick recall

- **Unsupported or contradicted?** Missing support leaves the claim unproven. A contradiction conflicts with explicit evidence.
- **What if a citation looks real?** Read the cited clause and match it to that specific claim.
- **What if the first part is correct?** Check every remaining promise independently.

Next, [write a prompt and test cases](5_Prompt_Engineering_for_Testable_Behavior.md) that make these expectations explicit.

[Previous](3_Temperature_and_Nondeterminism.md) · **Day 6 / 4 of 5** · [Next](5_Prompt_Engineering_for_Testable_Behavior.md)

