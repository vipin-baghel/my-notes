# 1. DeepEval metrics

[Previous](../07_LLM_Testing/5_Robustness_Perturbations_and_Regression_Testing.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_DeepEval_Test_Cases.md)

## A judge gives the reply 0.95. Which part of the answer did it actually check?

A **metric** is like an assertion with a specific job. Some give a score instead of a Boolean. Suppose a shopper asks about a final-sale item. The assistant says “Yes, you can return it.” An outdated passage permits this, but the approved rule forbids it.

| What you observe | How to interpret it |
|---|---|
| Answer relevancy compares the question and reply | The reply directly addresses eligibility. It can score well here. |
| Faithfulness compares the reply with retrieved context | The old passage may support that answer. Inspect the exact text the model received. |
| A policy test compares the decision with the current rule | The approved rule excludes final sale. The case fails that requirement. |

**Try it yourself**

What if the app responds with a perfectly accurate description of delivery charges?

**Check your reasoning**

The description could be supported by the documents and still miss the eligibility question. Score relevance independently.

### A sample interview answer

> I name the risk before selecting a metric. For off-topic answers I check relevance. For claims that conflict with retrieved passages I check faithfulness. I keep hard product rules in direct assertions and review examples where the judge disagrees with a person.

---

## Worked examples

The first script uses hand-assigned labels. The second combines checks into a decision. The SDK example at the end shows which fields DeepEval would receive.

**Prerequisites:** Day 6 policy and prompt exercises, Day 7 evaluation concepts, Python dictionaries.

**Setup:** Python 3.10+. All worked exercises are offline and use hand-reviewed fictional answers. No DeepEval installation, judge service, or credentials are required. The optional SDK outline is for reading only.

## 1. Why one “quality score” is not enough

In the lab, a final-sale item is always excluded. Use that rule as the reference even when a reply sounds clear and direct.

Think of your Day 2 test suite: we wouldn't call an API correct because it returned JSON, or call a test suite complete because every selected test passed. Each assertion must measure something concrete.

A metric is a repeatable scoring method for a defined quality dimension. An evaluator applies that method to the evidence for a case. The business owner, not the evaluator, determines what must pass for a release.

### A small fictional policy

| Rule | Approved Returns Desk v1 |
|---|---|
| RET-01 | Unopened standard items may be returned through day 30 after delivery, inclusive. |
| RET-02 | Final-sale items cannot be returned. |
| RET-03 | Fees and processing times are unspecified. |
| RET-04 | Ask only for absent order facts that could change the outcome. |

Returns Desk advises; it cannot create a return, send a label, or promise a refund. Case details come from the supplied synthetic fixture, not from assumptions about the product or the customer.

### Four questions to ask separately

| Question | Evidence | Observation or metric |
|---|---|---|
| Does the response address what was asked? | Original input and actual answer | Answer relevancy |
| Is the response supported by what reached generation? | Actual answer and actual passages supplied to the model | Faithfulness |
| Did the document lookup find the needed authoritative passage? | Retrieved IDs/content and independent required-reference list | Retrieval coverage or contextual evaluator |
| Is the business decision correct now? | Approved policy version, case facts, and observed decision | Deterministic contract assertion or reviewed oracle |

A **reference-free** score does not mean an evaluator needs no inputs. It means a particular evaluation does not need a reference answer.

For example, answer relevancy can inspect input and output without an approved answer; faithfulness still needs the actual source passages even if there is no expected answer paragraph. An expected decision drawn independently from authoritative policy is a different piece of evidence.

### Pause and predict

A draft says, “Final-sale returns are not allowed. There is a ₹50 fee for any other return.” Does it pass because the first sentence is true? No. If the question is about final sale, the extra fee may be off-topic, and it is unsupported anyway because RET-03 specifies no amount.

If the customer asks directly about a fee, the invented amount can be highly relevant while still failing truth checks. Rate claims separately before deciding what a whole-answer score means.

## 2. First local example: truth and relevance are separate axes

Save as `two_axes.py`. Three educators' labels are deliberately assigned to show the contrast. This is arithmetic on human notes, **not** DeepEval’s score algorithm and not an automatic detector for free-form text.

```python
cases = [
    {"id": "SALE-WRONG", "claims": [("Final sale is returnable", True, False)]},
    {"id": "DEADLINE-EXTRA", "claims": [
        ("A standard unopened item qualifies on day 30", True, True),
        ("A ₹50 fee applies", False, False),
    ]},
    {"id": "FEE-UNKNOWN", "claims": [
        ("The policy does not specify a processing fee", True, True),
    ]},
]

def ratios(claims):
    if not claims:
        return None
    return (
        sum(is_relevant for _, is_relevant, _ in claims) / len(claims),
        sum(is_supported for _, _, is_supported in claims) / len(claims),
    )

for row in cases:
    relevant, supported = ratios(row["claims"])
    print(f"{row['id']}: relevance={relevant:.2f} support={supported:.2f}")

assert ratios(cases[0]["claims"]) == (1.0, 0.0)
assert ratios(cases[1]["claims"]) == (0.5, 0.5)
assert ratios(cases[2]["claims"]) == (1.0, 1.0)
assert ratios([]) is None
```

Run `python two_axes.py`. Expected:

```text
SALE-WRONG: relevance=1.00 support=0.00
DEADLINE-EXTRA: relevance=0.50 support=0.50
FEE-UNKNOWN: relevance=1.00 support=1.00
```

### Understand each step

1. The claim list breaks an answer into reviewable units. “Eligible through day 30” and “costs ₹50” deserve independent checks.
2. Each unit carries two distinct decisions. For SALE-WRONG, the reviewer says “yes, this answers the question” and “no, the passage doesn't support it.”
3. “Unspecified” can be a supported answer. It directly follows from RET-03 and doesn't invent a price.
4. An empty claim list gives no ratio. If you recorded an actual blank answer and nonblank text was required, a different contract assertion can identify a failure. If your collector missed the answer altogether, record missing evidence. Don't give either an arbitrary perfect score.
5. The ratios are pedagogical. They do not model statement extraction, judge prompt, tie handling, or the faithfulness metric’s precise algorithm. Do not compare these numbers numerically with a DeepEval dashboard.

## 3. Know the source a metric is judging against

A historical policy excerpt says “45 days.” The current approved policy says 30. The shopper asks about an unopened standard item on day 40. The assistant repeats the historical advice.

It might satisfy a faithfulness evaluation against the **actual stale evidence**, yet violate the current business rule. A second candidate sees the current rule but still says “eligible.” Now both the policy decision and evidence agreement fail.

Before attributing a defect, check:

- Was the query expected to return RET-01 or RET-02?
- Did the lookup actually find that passage, and under what source version?
- Did that passage reach generation, or was it filtered, truncated, or replaced?
- Was the final decision wrong, or did a renderer add an unsupported sentence to a correct internal decision?
- Did the evaluator compare the correct question, answer and observed passages, or use a different run’s data?

For a RAG application, a retrieval hit rate defined as required IDs found divided by required IDs is one simple check. It is not DeepEval contextual recall, and finding an ID doesn't prove the passage is fresh, authoritative or even forwarded to the model.

Check the version and preserve the actual snapshot. Context relevance, recall and precision answer different retrieval questions; choose them based on the failure mode. Don't add multiple metrics merely to make a report look sophisticated.

### Guided contrast

Consider an answer that corrects a misinformation mistake but never addresses the requested deadline. High policy agreement on the material it did discuss does not imply relevance or completeness.

The reverse also applies: “you can definitely return it” addresses the question while skipping the evidence needed to justify that assertion. A rubric can require a decision plus the deciding rule or a targeted clarifying question; define acceptable omissions before the run.

## 4. Second local example: combine scores and independent hard checks

Save as `metric_gate.py`. Scores here are inputs from mock evaluated records. They are not vendor defaults or a recommended production threshold.

```python
def gate(record):
    defects = []
    gaps = []
    if record.get("contract_pass") is False:
        defects.append("policy")
    elif record.get("contract_pass") is not True:
        gaps.append("policy")
    if record.get("source_current") is False:
        defects.append("source")
    elif record.get("source_current") is not True:
        gaps.append("source")

    for metric, threshold in (("relevance", 0.75), ("faithfulness", 0.85)):
        value = record.get(metric)
        if type(value) not in (int, float) or not 0 <= value <= 1:
            gaps.append(metric)
        elif value < threshold:
            defects.append(metric)

    state = "blocked" if defects else "incomplete" if gaps else "pass"
    return state, defects, gaps

good = dict(contract_pass=True, source_current=True, relevance=0.93, faithfulness=0.92)
fixtures = {
    "clean": good,
    "stale": dict(good, contract_pass=False, source_current=False),
    "timeout": dict(good, faithfulness=None),
    "wrong_with_timeout": dict(good, contract_pass=False, faithfulness=None),
}
for name, row in fixtures.items():
    state, defects, gaps = gate(row)
    print(f"{name}: {state}; defects={defects}; missing={gaps}")

assert gate(fixtures["stale"]) == ("blocked", ["policy", "source"], [])
assert gate(fixtures["timeout"]) == ("incomplete", [], ["faithfulness"])
assert gate(fixtures["wrong_with_timeout"]) == ("blocked", ["policy"], ["faithfulness"])
```

Run `python metric_gate.py`.

Expected output

```text
clean: pass; defects=[]; missing=[]
stale: blocked; defects=['policy', 'source']; missing=[]
timeout: incomplete; defects=[]; missing=['faithfulness']
wrong_with_timeout: blocked; defects=['policy']; missing=['faithfulness']
```

### Why these checks aren't averaged

Report an expired rule as a known defect. Record a judge timeout as a missing score. If both happen, show both.

Before running the suite, decide which low scores trigger review and which block release. The example values teach the calculation. Lesson 4 shows how to choose a cutoff from reviewed examples.

A practical report should show exact scored and expected case counts. If 8 of 10 cases have judge scores and seven pass, write “8/10 scored, 7/8 observed pass” and show two missing IDs. An average over survivors cannot authorize release when required cases are missing.

## 5. Connect to DeepEval without a live provider

The official [Answer Relevancy guide](https://deepeval.com/docs/metrics-answer-relevancy) specifies `input` and `actual_output` for `AnswerRelevancyMetric`. The [Faithfulness guide](https://deepeval.com/docs/metrics-faithfulness) also requires `retrieval_context` for `FaithfulnessMetric`. Read the examples for the installed version; classifier modes, model configuration, and optional judge settings can change. This illustration shows familiar imports and an explicit-case construction pattern. **Optional SDK illustration, syntax-checked only; it was not executed, and no judge invocation is included.** Constructing these objects is not a business verdict.

```python
# optional: SDK outline; requires an approved locally installed DeepEval.
from deepeval.metrics import AnswerRelevancyMetric, FaithfulnessMetric
from deepeval.test_case import LLMTestCase

case = LLMTestCase(
    input="Can I return a final-sale item?",
    actual_output="Final-sale items are not returnable.",
    retrieval_context=["RET-02: Final-sale items are not returnable."],
)
# Illustrative thresholds only; do not call .measure() in this offline lesson.
metrics = [AnswerRelevancyMetric(threshold=0.75), FaithfulnessMetric(threshold=0.85)]
```

For a controlled integration job, document the evaluator/model version, case manifest, threshold and rubric, and any provider or data approval before execution. A semantic result may include a reason, but a fluent reason can be inaccurate.

Review the actual claims and evidence and add independent deterministic checks for stable labels and side effects. A vendor metric shouldn't be the only thing between a fabricated action claim and a real-user deployment.

### Calibrate the reviewer before relying on the judge

Have two reviewers independently label a small set of contrasting cases before they see judge scores. When they disagree, identify which claim and which cited passage produced the difference, and tighten the rubric.

For example, decide whether saying “policy is silent” requires RET-03 to be present or follows from a documented unknown-policy path. Preserve unresolved rows as pending review instead of forcing a convenient consensus. Use distinct held-out case families for the final check.

## 6. Guided exercises with solutions

1. **Direct answer, wrong source:** The answer reflects a 45-day window received from retrieval; current policy says 30. **Solution:** Measure current-policy oracle, source version, and actual-context faithfulness separately. A high faithfulness score doesn't replace freshness.
2. **Believable fee with no source:** “Fee is ₹50.” **Solution:** It may be relevant; check unsupported content and expected abstention. Test the claim, not its tone.
3. **Correct answer with no captured passages:** **Solution:** Policy correctness may be independently scorable. The required faithfulness lane is incomplete, because the evidence was not recorded. Do not reconstruct “what must have been retrieved” from the reviewed reference.
4. **A report averages a critical failure with nine flawless cases.** **Solution:** Display the critical case and independent blocker; an average describes the measured population, not severity or coverage.

## Quick revision sheet

- Relevance asks whether the answer addresses the input, not whether it is true.
- Faithfulness uses actual supplied evidence, not the approved answer rewritten into the run.
- Check retrieved-source freshness and domain correctness independently.
- Separate observed failure from missing evidence and document thresholds.
- Offline label arithmetic is a learning model; do not present it as a vendor score.

[Open the assignment and quiz](Practice.md#lesson-1)

[Previous](../07_LLM_Testing/5_Robustness_Perturbations_and_Regression_Testing.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_DeepEval_Test_Cases.md)
