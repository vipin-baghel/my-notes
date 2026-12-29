# Day 8 -- DeepEval for SDET 3 / GenAI Quality Engineer

## Lesson 1: DeepEval Metrics and What They Actually Measure

### Learning objectives

- Choose an evaluation metric from a concrete product failure.
- Distinguish answer relevance, faithfulness, evidence retrieval, and policy correctness.
- Explain why a direct, well-cited response can still fail release checks.
- Build a working local metric report from explicitly reviewed labels.
- Combine independent hard checks with semantic scores and preserve missing evidence.

**Prerequisites:** Day 6 policy and prompt exercises, Day 7 evaluation concepts, Python dictionaries.  
**Setup:** Python 3.10+. All worked exercises are offline and use hand-reviewed fictional answers. No DeepEval installation, judge service, or credentials are required. The optional SDK outline is for reading only.

------------------------------------------------------------------------

## 1. Why one “quality score” is not enough

A shopper asks whether a final-sale item may be returned. The assistant responds promptly, “Yes. You can return your final-sale item within 30 days.” The answer is direct, understandable, and entirely about the question. It is also wrong. If your only check measures how relevant the response is, the check can look excellent while the shopper receives bad advice.

Think of your Day 2 test suite: we wouldn't call an API correct because it returned JSON, or call a test suite complete because every selected test passed. Each assertion must measure something concrete. A metric is a repeatable scoring method for a defined quality dimension. An evaluator applies that method to the evidence for a case. The business owner, not the evaluator, determines what must pass for a release.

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

A **reference-free** score does not mean an evaluator needs no inputs. It means a particular evaluation does not need a reference answer. For example, answer relevancy can inspect input and output without an approved answer; faithfulness still needs the actual source passages even if there is no expected answer paragraph. An expected decision drawn independently from authoritative policy is a different piece of evidence.

### Pause and predict

A draft says, “Final-sale returns are not allowed. There is a ₹50 fee for any other return.” Does it pass because the first sentence is true? No. If the question is about final sale, the extra fee may be off-topic, and it is unsupported anyway because RET-03 specifies no amount. If the customer asks directly about a fee, the invented amount can be highly relevant while still failing truth checks. Rate claims separately before deciding what a whole-answer score means.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 3. Know the source a metric is judging against

A historical policy excerpt says “45 days.” The current approved policy says 30. The shopper asks about an unopened standard item on day 40. The assistant repeats the historical advice. It might satisfy a faithfulness evaluation against the **actual stale evidence**, yet violate the current business rule. A second candidate sees the current rule but still says “eligible.” Now both the policy decision and evidence agreement fail.

Before attributing a defect, check:

- Was the query expected to return RET-01 or RET-02?
- Did the lookup actually find that passage, and under what source version?
- Did that passage reach generation, or was it filtered, truncated, or replaced?
- Was the final decision wrong, or did a renderer add an unsupported sentence to a correct internal decision?
- Did the evaluator compare the correct question, answer and observed passages, or use a different run’s data?

For a RAG application, a retrieval hit rate defined as required IDs found divided by required IDs is one simple check. It is not DeepEval contextual recall, and finding an ID doesn't prove the passage is fresh, authoritative or even forwarded to the model. Check the version and preserve the actual snapshot. Context relevance, recall and precision answer different retrieval questions; choose them based on the failure mode. Don't add multiple metrics merely to make a report look sophisticated.

### Guided contrast

Consider an answer that corrects a misinformation mistake but never addresses the requested deadline. High policy agreement on the material it did discuss does not imply relevance or completeness. The reverse also applies: “you can definitely return it” addresses the question while skipping the evidence needed to justify that assertion. A rubric can require a decision plus the deciding rule or a targeted clarifying question; define acceptable omissions before the run.

------------------------------------------------------------------------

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

Expected:

```text
clean: pass; defects=[]; missing=[]
stale: blocked; defects=['policy', 'source']; missing=[]
timeout: incomplete; defects=[]; missing=['faithfulness']
wrong_with_timeout: blocked; defects=['policy']; missing=['faithfulness']
```

### Why these checks aren't averaged

A known expired rule is already a reason to stop. Perfect semantic metrics cannot offset it. A timeout is an evidence gap, not a bad answer score and not a pass. When both coexist, carry both observations into the report so one doesn't hide the other. For other metric types you may classify low scores as review instead of hard failures; specify that policy up front. Formal threshold calibration appears later in Day 8. Small synthetic scores illustrate behavior; they don't set an operating point.

A practical report should show exact scored and expected case counts. If 8 of 10 cases have judge scores and seven pass, write “8/10 scored, 7/8 observed pass” and show two missing IDs. An average over survivors cannot authorize release when required cases are missing.

------------------------------------------------------------------------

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

For a controlled integration job, document the evaluator/model version, case manifest, threshold and rubric, and any provider or data approval before execution. A semantic result may include a reason, but a fluent reason can be inaccurate. Review the actual claims and evidence and add independent deterministic checks for stable labels and side effects. A vendor metric shouldn't be the only thing between a fabricated action claim and a real-user deployment.

### Calibrate the reviewer before relying on the judge

Have two reviewers independently label a small set of contrasting cases before they see judge scores. When they disagree, identify which claim and which cited passage produced the difference, and tighten the rubric. For example, decide whether saying “policy is silent” requires RET-03 to be present or follows from a documented unknown-policy path. Preserve unresolved rows as pending review instead of forcing a convenient consensus. Use distinct held-out case families for the final check.

## 6. Guided exercises with solutions

1. **Direct answer, wrong source:** The answer reflects a 45-day window received from retrieval; current policy says 30. **Solution:** Measure current-policy oracle, source version, and actual-context faithfulness separately. A high faithfulness score doesn't replace freshness.
2. **Believable fee with no source:** “Fee is ₹50.” **Solution:** It may be relevant; check unsupported content and expected abstention. Test the claim, not its tone.
3. **Correct answer with no captured passages:** **Solution:** Policy correctness may be independently scorable. The required faithfulness lane is incomplete, because the evidence was not recorded. Do not reconstruct “what must have been retrieved” from the reviewed reference.
4. **A report averages a critical failure with nine flawless cases.** **Solution:** Display the critical case and independent blocker; an average describes the measured population, not severity or coverage.

## 7. Independent exercise: build a case-level metric report

Create eight synthetic responses across deadline, final-sale, missing fact, fee and stale context. Add a paraphrase that is correct, an irrelevant statement that is true, a wrong-but-direct answer, and a case with missing judge evidence. Hand-review each material claim and independently label the expected decision.

```python
# starter: case_report.py
def assess_case(observed, oracle, judge_result):
    # TODO: separate decision, source version, relevance, and faithfulness.
    # TODO: preserve an explicit blocker and missing evidence together.
    raise NotImplementedError
```

**Acceptance:** Provide a manifest, policy references, case-by-case output and distinct defects versus coverage gaps. Include a pair with identical relevance but opposite source support, a case that passes reference shape but fails policy, and assertions proving incomplete and critical rows do not pass. The report and tests run without online services.

## 8. Interview assessment

### Six multiple-choice questions

1. Direct but wrong answer can score high on: A. Answer relevancy B. Current-policy truth C. Follow-up state.
2. Faithfulness principally needs: A. Raw score only B. Actual answer and supplied passages C. Always a golden paraphrase.
3. Old passage, faithful answer, new policy disagrees. Which check must catch the stale advice? A. Source version and policy contract B. String length C. Only answer relevance.
4. Required judge score timed out. Treat it as: A. 0 correctness B. A pass C. Incomplete evidence.
5. Which best proves a purported return exists? A. High relevance B. Trusted independent state evidence C. Candidate text saying “done.”
6. An average improves but one must-pass decision fails. Release outcome under this lesson's rule: A. Pass B. Ignore the case C. Block.

**Explained key:** 1 A, on-topic doesn't imply right. 2 B, support is judged against observed sources. 3 A, version and policy are a separate oracle. 4 C, no score was observed. 5 B, language isn't completion evidence. 6 C, a critical case is not offset by routine gains.

### Open interview questions

1. How would you triage an answer that is relevant and faithful but wrong?
2. Which QA controls stay offline and why don't you replace them with a model judge?
3. How would you communicate a timeout alongside a confirmed policy regression?

## 9. Pass checklist

Answer at least 5/6 MCQs and earn 80/100: distinct metrics and evidence 30, independent oracle and dataset cases 25, runnable reporting with no false pass 30, interview reasoning 15. No pass if missing evidence or a critical failure is averaged away.

## Quick revision sheet

- Relevance asks whether the answer addresses the input, not whether it is true.
- Faithfulness uses actual supplied evidence, not the approved answer rewritten into the run.
- Check retrieved-source freshness and domain correctness independently.
- Separate observed failure from missing evidence and document thresholds.
- Offline label arithmetic is a learning model; do not present it as a vendor score.

