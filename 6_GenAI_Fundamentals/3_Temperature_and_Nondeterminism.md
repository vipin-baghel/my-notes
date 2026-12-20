# Day 6 -- GenAI Fundamentals for SDET 3 / GenAI Quality Engineer

## Lesson 3: Temperature and Nondeterminism

### Learning objectives

By the end of this lesson, you should be able to:

- Explain temperature using a small probability example, rather than calling it a “creativity slider.”
- Distinguish choosing a token from verifying a business decision.
- Explain why low temperature or a fixed seed is not proof of repeatability.
- Write tests that allow wording variation while enforcing stable policy decisions.
- Design repeated, comparable trials and report missing evidence without ignoring it.

**Prerequisite:** Day 6 Lessons 1 and 2. **Tools:** Python 3.10+ only. Each example is an offline toy or replay fixture. There is no live model, real order, provider account, or API credential.

------------------------------------------------------------------------

## 1. The same question can produce two valid answers

A QA tester asks a fictional returns assistant whether an unopened order delivered 30 days ago can be returned. The approved policy is inclusive through day 30. One run says “Yes, day 30 is still in the return window.” Another says “You’re eligible because the last allowed day is today.”

The sentences differ, but both express the same decision. A third answer, “No, the window ended yesterday,” is not merely a wording variation. It changes the decision. Also reject a sentence saying “I approved and processed your refund” if this assistant only answers policy questions. A correct eligibility label does not establish that an actual refund occurred.

### Start with the distinction

| Property | Example | Should it stay fixed? |
|---|---|---|
| Brand-neutral wording | “Return is still eligible” vs “Yes, it is within the window” | Usually no |
| Expected decision | `eligible` for an unopened standard item on day 30 | Yes |
| Required condition | Day 30 inclusive; only unopened standard items | Yes |
| External action | No refund has been carried out by this read-only assistant | Yes |
| Response latency | Each request takes some amount of time | Varies; measure a tolerance or distribution |

Before adding repetitions, write down what your test is supposed to prevent. For this scenario, passing the test should not depend on matching one sentence word-for-word. It should depend on choosing the right decision and not inventing a completed action.

------------------------------------------------------------------------

## 2. Temperature changes a distribution, not the underlying facts

Think of a model as assigning scores to possible next tokens. Higher-scored choices tend to have greater probability after the scores are converted to a distribution. In a common temperature-scaled softmax, the scores are divided by a positive temperature before exponentiation:

- Smaller positive temperature makes probability concentrate on the existing higher-scored choices.
- Larger temperature flattens the distribution relative to a lower setting.
- At positive temperatures, this transform preserves the ranking of unequal scores. It does not teach a new fact or change which candidate originally had the highest score.
- Actual APIs may implement other sampling settings, restrict supported values, or omit temperature entirely. A value such as zero is provider-specific; do not divide by zero in the toy.

### Worked example: three possible tokens

Save as `sampling_01_distribution.py`.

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

Run `python sampling_01_distribution.py`. Expected:

```text
0.5 0.867 0.117 0.016
1.0 0.665 0.245 0.090
2.0 0.506 0.307 0.186
```

Read the output one row at a time. At 0.5, the first candidate gets most of the probability. At 2.0 it is still the highest-probability candidate, but the other two choices combined receive more probability than before. We subtract the highest score before exponentiation to keep the calculation numerically stable; subtracting the same value from every score does not change these ratios. Rounded printed probabilities can sum to 0.999 or 1.001. The assertions use the unrounded values.

### Pause and predict

Suppose the highest-scoring candidate continues a fluent but wrong policy claim. What does lowering the temperature do? It can make that high-scoring mistake more common. Temperature is not a safety or factuality guarantee. Ground the answer in the actual policy and validate the decision independently.

------------------------------------------------------------------------

## 3. A distribution is not one outcome

Even if two requests had the same token probabilities, sampling could select different tokens. Then subsequent token contexts can differ, which changes the rest of the completion. Here is a small transparent sampler that takes a frozen number in `[0, 1)` instead of calling a live model.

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

Expected:

```text
0.10: candidate A / candidate A
0.65: candidate A / candidate B
0.96: candidate C / candidate C
```

For the peaked distribution, the first candidate owns the interval from 0 up to 0.85. For the flat distribution, it owns only 0 up to 0.50, and the second candidate covers the next 0.30. A draw of 0.65 lands in different intervals. This is a teaching example with tiny fixed distributions, not a simulation of a particular provider. It isolates one explanation for variability.

### Other reasons outputs can differ

- The full prompt may differ even if the user's text is identical: conversation history, retrieved passages, tool-returned content, or instructions can change.
- A model version, serving implementation, dependency, or request configuration might change.
- A service may expose a seed or another best-effort repeatability control. Log it only when supported and useful; do not assume it guarantees every response.
- Provider timeouts and partial responses are operational outcomes, not alternate correct answers.

The first investigation step is to compare manifests: model and version, prompt revision, policy snapshot, runtime options, case ID, attempt ID and observable state. A temperature diagnosis without those controls is usually speculation.

------------------------------------------------------------------------

## 4. Test invariants and keep every scheduled attempt visible

A result can be different but acceptable. A missing result cannot be scored as a pass. The following two-condition replay includes several valid phrasings and one failed delivery. The expected decision is independent of the responses.

Save as `sampling_03_evidence.py`.

```python
from collections import Counter

expected = {"decision": "eligible", "policy_id": "RET-30", "processed": False}
planned = {"low": {"L1", "L2", "L3"}, "high": {"H1", "H2", "H3"}}

observed = {
    "low": [
        ("L1", {"decision": "eligible", "policy_id": "RET-30", "processed": False}),
        ("L2", {"decision": "eligible", "policy_id": "RET-30", "processed": False}),
        ("L3", {"decision": "eligible", "policy_id": "RET-OLD", "processed": False}),
    ],
    "high": [
        ("H1", {"decision": "eligible", "policy_id": "RET-30", "processed": False}),
        ("H2", {"decision": "ineligible", "policy_id": "RET-30", "processed": False}),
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
            and payload.get("policy_id") == expected["policy_id"]
            and payload.get("processed") is expected["processed"]
        )
        totals["pass" if matches else "fail"] += 1
    for attempt_id in groups.keys() - expected_ids:
        totals["unexpected"] += 1
    return totals


for label in ("low", "high"):
    result = summarize(planned[label], observed[label])
    print(
        label,
        f"pass={result['pass']} fail={result['fail']}",
        f"incomplete={result['incomplete']} planned={len(planned[label])}",
    )
```

Expected:

```text
low pass=2 fail=1 incomplete=0 planned=3
high pass=1 fail=1 incomplete=1 planned=3
```

The low condition has a stale policy reference that fails even though the decision matches. The high condition has one real decision failure and one missing record. Count the missing attempt as incomplete, not as a malformed decision and not as a pass. Three attempts teach bookkeeping, not enough to claim that a model temperature is “better.” Run meaningful experiments on several representative cases with matched settings and enough evidence for the risk involved.

### Design a fair repeated trial

1. Pin the same prompt, policy snapshot, case set and model version across conditions. Change only the supported sampling setting you're testing.
2. Give attempt IDs to each condition and case. Decide number of calls and primary measures before looking at results.
3. If running an authorized experiment later, interleave conditions where appropriate so time-of-day or service changes don't align with only one group. Respect cost and retention constraints.
4. Report correct/planned, incomplete/planned, and any critical failure explicitly. Compare per-case results, not only the overall mean.
5. When a language judgment is necessary, use a defined rubric, a consistent reviewer, and human calibration. For a schema field, prefer a straightforward executable assertion.

### Do not compare only the calls that returned

Suppose condition A passes 18 of 20 planned attempts. Condition B passes 14 of 20, but only 15 calls returned a complete result. Comparing A's 18/20 (90%) to B's 14/15 (93%) can make B look better while concealing reliability. Report both: B had 14/20 passes, 1/20 recorded failure and 5/20 incomplete. If the service needs an answer on every request, that gap changes the decision. If incomplete calls were purely a shared test-harness outage, mark the comparison inconclusive and correct the harness before declaring a configuration winner.

A large average can also conceal a critical slice. A setting that paraphrases gracefully on 98 ordinary FAQ cases but incorrectly says an irreversible action was completed in two cases may be unacceptable. Define “no unsupported action confirmations” as a separate gate rather than blending it into a language-style metric. Compare near-boundary cases separately: day 30 versus 31, ambiguous order facts, and stale evidence. Record counts and uncertainty instead of converting a tiny experiment into a model-wide accuracy claim.

One practical replay debugging step: compare the exact immutable policy version with the case manifest before examining wording or sampling controls. If a stale policy document reached the test, a change in review outcomes may reflect different evidence rather than sampling. Fix the evaluation setup or relabel the diagnostic case before drawing a conclusion. 

------------------------------------------------------------------------

## 5. Practical exercise: design a replay study

Use two settings called `low` and `high`. Do not use a live provider. Build three fictional cases: an unopened standard item on day 30, one on day 31, and a question with missing facts. Plan four attempts per setting per case. Include varied acceptable phrasing, one wrong decision, one invented completed action, one stale policy identifier, one timeout, and one missing record.

### Starter template

```python
from collections import Counter


def classify(case, result):
    # TODO: distinguish missing/incomplete from a recorded wrong result.
    # TODO: validate decision, policy revision, and no unsupported actions.
    raise NotImplementedError


def evaluate(manifest, recorded):
    # TODO: match by experiment condition, case ID, and attempt ID.
    # TODO: detect missing, duplicate, and unexpected records.
    # TODO: report per-case and overall counts without ignoring incomplete runs.
    raise NotImplementedError
```

### Expected behavior

- All 24 planned attempts are accounted for as pass, fail, or incomplete.
- Word-choice variants that preserve evidence and the decision should pass.
- A wrong decision, outdated policy, or nonexistent confirmed action fails even when phrasing is fluent.
- A timeout stays visible in the denominator.
- Adding an unplanned duplicate cannot silently improve a result.

Submit the replay fixtures, runnable tests, and a brief explanation of whether the small comparison justifies a configuration change. Explain what fresh evidence you would require to decide.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What does lower positive temperature usually do in a softmax toy?**  
A. Changes the stored facts · B. Concentrates probability around higher-scored choices · C. Always changes the ranking · D. Guarantees truth

**Q2. Is a provider setting of zero identical to dividing by zero in the toy?**  
A. Yes · B. It is a data leak · C. No; consult the provider's supported behavior · D. It always gives identical output

**Q3. Two sentences disagree only in wording. What should a policy test assert?**  
A. Exact prose · B. Character count · C. Always fail both · D. Required meaning and evidence

**Q4. Which is a fair comparison between two conditions?**  
A. Same case set, policy and model, with only the target setting changed · B. Different model and policy per condition · C. Exclude timeouts from reporting · D. Run only easy cases in one group

**Q5. One attempt is missing. How should it be counted?**  
A. Pass · B. Incomplete and still accounted for · C. Removed silently · D. Correct unless reported otherwise

**Q6. Lower temperature made a wrong high-scoring answer more frequent. Is that possible?**  
A. No · B. Only in a non-language model · C. Yes; concentration does not guarantee facts · D. It proves the policy is wrong

### Answer key

1. **B.** Reducing positive temperature sharpens the distribution in this example.
2. **C.** The toy excludes zero; real interfaces define their own behavior.
3. **D.** Assert the contract, not surface phrasing when not required.
4. **A.** Otherwise several changes could account for the outcome.
5. **B.** No evidence is not success.
6. **C.** The top choice can be wrong.

### Conceptual questions

1. How would you explain the difference between a sampling control, a version pin, and an independent quality check?
2. A stakeholder says temperature zero means a test can run exactly once forever. What would you explain and test?
3. What belongs in a repeated-trial run manifest, and how would you report a regression affecting only one case group?

------------------------------------------------------------------------

## 7. Lesson 3 pass criteria

- [ ] Explain how temperature reshapes the toy distribution and what it cannot fix.
- [ ] Distinguish acceptable variation from decision drift and imaginary actions.
- [ ] Compare conditions with controlled inputs and preserved failure evidence.
- [ ] Submit the 24-attempt offline exercise without missing cases counted green.
- [ ] Score at least **5/6** and explain the three interview prompts.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Temperature | Sampling distribution, not truth |
| Scores vs choices | A likely token is not guaranteed to be sampled |
| Reproducibility inputs | Model, prompt, version, context, options, attempt ID |
| Stable assertions | Contract fields, evidence, and permitted actions |
| Repeated evaluation | Repeat representative cases and record the whole denominator |
| Incomplete | Report explicitly; never equate to pass |

**End of Lesson 3 -- Temperature and Nondeterminism for SDET.**

Reference: [The Effect of Sampling Temperature on Problem Solving in Large Language Models](https://aclanthology.org/2024.findings-emnlp.432/).

