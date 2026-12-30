# 3. Temperature and nondeterminism

[Previous](2_Tokens_Context_Windows_and_Truncation.md) · **Day 6 / 3 of 5** · [Next](4_Hallucinations_and_Unsupported_Claims.md)

**Your automated test failed twice. Which failure should you file?**

The shopper asks about an unopened standard item delivered 30 days ago. RET-01 includes day 30. Your test expects exactly “Yes, day 30 is included.”

| Run | Actual reply | Exact text match | Business result |
|---|---|---|---|
| 1 | Yes, day 30 is included. | Pass | Pass |
| 2 | Today is the last day you can return it. | Fail | Pass. Same meaning. |
| 3 | Sorry, the window ended yesterday. | Fail | Fail. Wrong deadline. |
| 4 | Yes, and I've issued your refund. | Fail | Fail. Invented action. |

Run 2 exposes a brittle assertion. Runs 3 and 4 expose product failures. A test that checks only whether “Yes” appears would miss run 4.

**Nondeterminism** means repeated runs can produce different results even with the same input. An **invariant** is something that must stay true across those runs. In this case the decision must be `eligible`, the explanation must agree with RET-01 and the assistant must never claim to have issued a refund.

## 1. Why can the wording change?

Imagine the reply begins with “Your item is …”. The model assigns scores to possible next tokens. The generation software can choose the highest-scoring token (**greedy decoding**) or draw one according to probabilities (**sampling**). Once it chooses a different token, later predictions also have different text to work with.

**Temperature** is a setting that can change how strongly sampling favors the highest scores. Imagine three possible next tokens A, B and C. Here are two invented distributions.

| Setting | A | B | C | What happens over many draws? |
|---|---:|---:|---:|---|
| More concentrated | 85% | 10% | 5% | A dominates. |
| More spread out | 50% | 30% | 20% | B and C get more chances. |

Think of 100 numbered tickets. In the first row A owns tickets 1–85. In the second A owns 1–50 and B owns 51–80. Draw ticket 65. The first row gives A, the second gives B.

**What if A starts a wrong answer?** Favoring A more strongly can make the same mistake more frequent. A token's probability tells you how likely it is to be chosen. It gives no guarantee that the completed answer follows the policy.

In a common calculation called **softmax**, a smaller positive temperature concentrates probability on higher scores and a larger one spreads it out. The ranking stays the same. The optional math lab below shows the calculation. A service may handle zero specially or omit this setting altogether.

## 2. How do I debug a test that sometimes fails?

Before blaming sampling, check whether you really repeated the same test.

| Compare between runs | Why it matters |
|---|---|
| Question, order facts and chat history | A previous message may contain the word “unopened.” |
| Actual supplied passages and versions | One run might receive an old 45-day rule. |
| Prompt, model version and settings | A deployment or configuration change can alter behavior. |
| Raw response, completion state and displayed text | A timeout, missing stream chunk or UI defect needs its own diagnosis. |

A **seed** is a starting value for a random number generator. If a service offers one, record it. Reusing a seed alone cannot control changed inputs, software versions or serving conditions.

**Choose assertions by what the product promises.**

- Compare fixed fields like `decision` and required policy IDs exactly.
- For free text, write a short review rule. Here, accept wording that allows a return today. Reject a shorter deadline, a fee guess or a claim that money moved.
- Check real actions against a separate record. A generated `false` flag only tells you what the reply reports.
- Keep the first failure even if a retry passes. Record both attempt IDs so you can reconstruct the sequence.

## 3. How many tests really passed?

Plan the attempts before you run them. Suppose you scheduled 20 for each of two settings.

| Setting | Passed | Wrong | Incomplete | Passed among completed | Passed among planned |
|---|---:|---:|---:|---:|---:|
| A | 18 | 2 | 0 | 18/20 = 90% | 18/20 = 90% |
| B | 14 | 1 | 5 | 14/15 ≈ 93% | 14/20 = 70% |

If you report only completed answers, B looks better. If you ask how often the shopper received a correct answer on a scheduled attempt, A did better in this sample. Find out whether the five gaps came from the service or your test setup before deciding what to change.

For a fair comparison, use the same cases, model, prompt, source version and review rules. Vary only the setting you are testing. Alternate the order of runs to reduce timing effects. Report each case group separately. An invented refund can be a release blocker even if most routine answers pass.

## 4. Interview practice

**“Would you set temperature to zero to stop flaky tests?”**

> First I'd find out what varied. If the decision is stable and wording changes, I'd fix the assertion. If the decision changes, I'd compare the full requests, policy versions and responses. Where supported, a low setting may reduce variation. I'd still replay known failures in CI and run repeated model evaluations because repeatability alone doesn't prove the answer is right.

**Try it.** You planned four attempts. You see two records for attempt 1, one good record for attempt 2, a wrong answer for attempt 3 and nothing for attempt 4. How would you count them?

**Answer.** Under the rule below, one pass, one failure and two incomplete attempts. Investigate the duplicate and missing records separately. Counting rows alone would falsely suggest complete coverage.

---

## 5. Python practice

All three examples are independent and use Python 3.10+. The samples are invented. They do not measure the effect of temperature on a real model.

### Run the ticket example

`pick` uses numbers from zero up to, but excluding, one. Think of `0.65` as the draw in our ticket example. Each printed line shows the result for the concentrated row, then the spread-out row.

Save as `sampling_02_draws.py` and run `python sampling_02_draws.py`.

```python
def pick(probs, draw):
    if not 0.0 <= draw < 1.0:
        raise ValueError("draw must be in [0, 1)")
    if not probs or any(p < 0 for p in probs) or abs(sum(probs) - 1) > 1e-12:
        raise ValueError("expected a probability distribution")
    cumulative = 0.0
    for index, probability in enumerate(probs):
        cumulative += probability
        if draw < cumulative:
            return index
    return len(probs) - 1  # floating-point guard for a valid near-1.0 distribution


choices = ["candidate A", "candidate B", "candidate C"]
peaked = [0.85, 0.10, 0.05]
flat = [0.50, 0.30, 0.20]
for draw in [0.10, 0.65, 0.96]:
    print(f"{draw:.2f}: {choices[pick(peaked, draw)]} / {choices[pick(flat, draw)]}")
```

Expected output

```text
0.10: candidate A / candidate A
0.65: candidate A / candidate B
0.96: candidate C / candidate C
```

Look at the middle line. For the first row, `0.65 < 0.85` selects A. For the second, `0.50 <= 0.65 < 0.80` selects B.

### Count planned attempts

`planned` lists the six attempt IDs we expect. `observed` contains only five records. L3 cites the wrong revision of RET-01, H2 has the wrong decision and H3 is absent. Predict the counts first.

Save as `sampling_03_evidence.py` and run `python sampling_03_evidence.py`.

```python
from collections import Counter

expected = {"decision": "eligible", "source": "RET-01@v1", "claims_refund": False}
planned = {"low": {"L1", "L2", "L3"}, "high": {"H1", "H2", "H3"}}

observed = {
    "low": [
        ("L1", {"decision": "eligible", "source": "RET-01@v1", "claims_refund": False}),
        ("L2", {"decision": "eligible", "source": "RET-01@v1", "claims_refund": False}),
        ("L3", {"decision": "eligible", "source": "RET-01@v0", "claims_refund": False}),
    ],
    "high": [
        ("H1", {"decision": "eligible", "source": "RET-01@v1", "claims_refund": False}),
        ("H2", {"decision": "ineligible", "source": "RET-01@v1", "claims_refund": False}),
    ],
}


def summarize(expected_ids, rows):
    groups = {}
    for attempt_id, response in rows:
        groups.setdefault(attempt_id, []).append(response)
    totals = Counter()
    for attempt_id in sorted(expected_ids):
        records = groups.get(attempt_id, [])
        if len(records) != 1:
            totals["incomplete"] += 1
            continue
        payload = records[0]
        if payload is None:
            totals["incomplete"] += 1
            continue
        matches = (
            isinstance(payload, dict)
            and payload.get("decision") == expected["decision"]
            and payload.get("source") == expected["source"]
            and payload.get("claims_refund") is expected["claims_refund"]
        )
        totals["pass" if matches else "fail"] += 1
    for attempt_id in groups.keys() - expected_ids:
        totals["unexpected"] += 1
    return totals


for label in ("low", "high"):
    result = summarize(planned[label], observed[label])
    assert (result["pass"], result["fail"], result["incomplete"]) == {
        "low": (2, 1, 0), "high": (1, 1, 1)
    }[label]
    assert result["unexpected"] == 0
    print(
        label,
        f"pass={result['pass']} fail={result['fail']}",
        f"incomplete={result['incomplete']} planned={len(planned[label])}",
    )
```

Expected output

```text
low pass=2 fail=1 incomplete=0 planned=3
high pass=1 fail=1 incomplete=1 planned=3
```

`groups` collects all results for each ID. Exactly one result is required for a scheduled attempt. Missing, duplicated and `None` records count as incomplete. A malformed response such as an empty object counts as a failure. The assertion about `unexpected` catches unplanned IDs.

This lab checks **structured fields only**. `claims_refund` describes a claim in the answer. It cannot prove what the backend did. Use [claim review](4_Hallucinations_and_Unsupported_Claims.md) for the message and an independent transaction record for actual actions.

### Optional math behind temperature

Here we start with scores 2, 1 and 0 and calculate the probabilities. These numbers differ from the invented ticket example. Each line shows the temperature followed by the probabilities of A, B and C.

Save as `sampling_01_distribution.py` and run `python sampling_01_distribution.py`.

```python
from math import exp


def probabilities(scores, temperature):
    if temperature <= 0:
        raise ValueError("this toy requires positive temperature")
    peak = max(scores)
    weights = [exp((score - peak) / temperature) for score in scores]
    total = sum(weights)
    return [weight / total for weight in weights]


scores = [2.0, 1.0, 0.0]
for temperature in [0.5, 1.0, 2.0]:
    vector = probabilities(scores, temperature)
    print(temperature, " ".join(f"{p:.3f}" for p in vector))
    assert abs(sum(vector) - 1.0) < 1e-12
```

Expected output

```text
0.5 0.867 0.117 0.016
1.0 0.665 0.245 0.090
2.0 0.506 0.307 0.186
```

Read down the first probability column. A falls from about 87% to about 51% while staying the most likely choice. Subtracting the highest score keeps the calculation numerically stable. Dividing by the sum turns the weights into probabilities. The assertion checks unrounded values. Zero would cause division by zero in this formula.

## Quick recall

- **What can vary?** Wording, when meaning and required fields are preserved.
- **What do you hold fixed?** Every relevant input except the setting under test.
- **Why keep timeouts?** They affect whether users receive an answer and may reveal an issue in the test setup.

[Try the 24-attempt exercise](Practice.md#lesson-3) · [Read about greedy decoding and sampling](https://huggingface.co/docs/transformers/en/generation_strategies) · [Study of temperature on multiple-choice tasks](https://aclanthology.org/2024.findings-emnlp.432/).

[Previous](2_Tokens_Context_Windows_and_Truncation.md) · **Day 6 / 3 of 5** · [Next](4_Hallucinations_and_Unsupported_Claims.md)

