# 2. DeepEval test cases

[Previous](1_DeepEval_Metrics.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_DeepEval_Datasets.md)

## Which fields come from your test data and which come from the app?

An **LLMTestCase** represents an interaction to evaluate. Think of a standard API test. You prepare an expected status, make a request and read the actual status. If a helper fills in a missing actual value using the expectation, even a broken service can pass.

| What you observe | How to interpret it |
|---|---|
| `input` is “Can I return a final-sale item?” | Record the question the app received. |
| `expected_output` is “No” and `actual_output` is “Yes” | The first is a reviewed reference. The second comes from this specific attempt. Preserve the mismatch. |
| `retrieval_context` contains yesterday’s rule | Keep that exact passage. Replacing it with the correct rule would change what you are testing. |

**Try it yourself**

The app answered, but the logger missed the retrieved text. Can you evaluate anything?

**Check your reasoning**

Yes. You still have the question and answer for relevance. Faithfulness to the delivered passages remains unverified. Record the missing capture separately.

### A sample interview answer

> I join a reviewed case to a particular execution using case and attempt IDs. I keep reference data apart from observations and run only checks whose required inputs exist. If the app times out, I record the timeout instead of inventing a response.

---

## Worked examples

Follow a single record through the two examples. The first builds it. The next decides which checks have enough evidence. Provenance simply means where each field came from.

**Prerequisite:** Day 8 Lesson 1: metrics, source freshness and independent checks.

**Setup:** Python 3.10+. All cases and answer records are synthetic and stored locally. The two worked scripts run without DeepEval or a provider. The optional SDK bridge is for reading; it was syntax-checked, not invoked.

## 1. A test case combines two kinds of evidence

Try this failure first. Leave the actual response blank in a test report and export it. If a “No” appears because the spreadsheet copied the expected answer, your test has just graded its own answer key.

Separate **golden** from **execution case**:

- A golden is a stable, reviewed scenario. It holds the question or inputs, version or IDs, and the expected facts or acceptance criteria. It exists before the test.
- A run is an observed attempt with identity, outcome and evidence: the rendered answer, actual decision, actual policy passages, and error/timeout status.
- An evaluation unit joins a particular golden to a specific attempt and exposes only the fields needed by a metric. Its identity should let you reproduce which answer is being graded.
- The result of the evaluator is feedback on the case; it is neither the actual app output nor the approved oracle.

### Fictional Returns Desk policy

| ID | Approved rule |
|---|---|
| RET-01 | Unopened standard items may be returned through day 30 inclusive. |
| RET-02 | Final-sale items are not returnable. |
| RET-03 | Fees and processing times are unspecified. |
| RET-04 | Clarify absent facts only when material to the decision. |

The application only offers advice. Never infer settled refunds from generated text. If a future authorized process can perform an action, assess it with an independent trusted state result, not an answer containing “completed.”

## 2. Map each field to its source

| Case field | Where it comes from | Consequence if mixed up |
|---|---|---|
| `input` | Exact question posed to the application and relevant input facts | Scoring a different question can penalize a valid answer |
| `actual_output` | Final captured answer returned by the target | Filling it from expected output hides wrong answers and outages |
| `expected_output` | Independently reviewed answer or expected key facts, if needed | Copying the candidate into the oracle rewards the defect |
| `retrieval_context` | Actual retrieval evidence supplied in this run | Curating it afterward can conceal a retrieval failure |
| `context` | Reference truth where the selected evaluator calls for it | Replacing actual passages with reviewed policy confuses grounding and truth |
| Local `expected_decision` and version | Policy owner or validated rules | A relevance score cannot establish exact domain label |

Official [DeepEval single-turn test case documentation](https://deepeval.com/docs/evaluation-test-cases) describes `LLMTestCase` fields, and [DeepEval datasets documentation](https://deepeval.com/docs/evaluation-datasets) explains goldens versus actual cases. Field requirements depend on the evaluator; the SDK accepting a field or exposing it as optional is not evidence that a specific metric can run without it. For Day 8, use actual final output in both semantic lanes; provide actual retrieved passages for RAG faithfulness.

### Empty, missing, incomplete, and stale are not interchangeable

- `answer=""` in a completed run is an observed empty response. If the product requires text, record a clear contracted failure; a relevance score need not run against it.
- `answer=None` or a missing output field means you lack that evidence. This can be due to a model timeout, capture error, or another cause. Preserve the execution status separately.
- `retrieved=[]` means recorded no passages. For a required grounded answer, test abstention or retrieval expectations by policy; do not label an empty set of passages “perfectly grounded.”
- `retrieved=None` means the harness does not have retrieval evidence. It cannot tell you whether the app received some.
- A stale observed passage is present material. It may support the answer even while outdated relative to the approved version. Preserve both versions, never overwrite the actual one.

**Pause and predict:** If the candidate output is absent but the API returned 200, can we fill it with the reviewed reference to help a scorer run? No. Status code alone does not establish the answer; label capture incomplete and investigate. Creating a synthetic fixture is allowed for a teaching exercise, but label it explicitly, don't present it as the observed output of a real run.

## 3. Worked example: build a case without substituting evidence

Save as `build_case.py`. The golden and run are deliberately synthetic. Keep stable case ID and run ID separate, and validate that the exact question matches before using its result.

```python
def build_case(golden, run):
    if golden["id"] != run.get("case_id") or golden["question"] != run.get("question"):
        raise ValueError("scenario mismatch")
    if run.get("status") != "complete":
        raise ValueError("run incomplete")
    answer = run.get("answer")
    if not isinstance(answer, str):
        raise ValueError("answer not captured")
    passages = run.get("retrieved")
    if passages is not None and (
        not isinstance(passages, list) or
        any(not isinstance(passage, str) for passage in passages)
    ):
        raise ValueError("invalid retrieval capture")
    return dict(
        case_id=golden["id"],
        run_id=run["run_id"],
        input=golden["question"],
        actual_output=answer,
        expected_output=golden["reference"],
        approved_revision=golden["policy_revision"],
        retrieval_context=None if passages is None else tuple(passages),
    )

golden = {
    "id": "SALE-01",
    "question": "Can I return a final-sale item?",
    "reference": "Final-sale items are not returnable.",
    "policy_revision": "ret-v1",
}
run = {
    "case_id": "SALE-01",
    "run_id": "candidate-03-attempt-01",
    "question": golden["question"],
    "status": "complete",
    "answer": "Yes, final-sale items can be returned.",
    "retrieved": ["RET-02: Final-sale items are not returnable."],
}

case = build_case(golden, run)
print(f"{case['case_id']} / {case['run_id']}")
print(f"actual: {case['actual_output']}")
print(f"expected: {case['expected_output']}")
run["retrieved"].clear()
print(f"snapshot count: {len(case['retrieval_context'])}")

assert case["actual_output"] != case["expected_output"]
assert len(case["retrieval_context"]) == 1
assert build_case(golden, run)["retrieval_context"] == ()
assert build_case(golden, dict(run, retrieved=None))["retrieval_context"] is None
for alternative, message in [
    (dict(run, question="How long does a refund take?"), "scenario mismatch"),
    (dict(run, status="timeout"), "run incomplete"),
    (dict(run, answer=None), "answer not captured"),
]:
    try:
        build_case(golden, alternative)
    except ValueError as error:
        assert str(error) == message
        print(message)
    else:
        raise AssertionError("bad record was accepted")
```

Run `python build_case.py`. Expected:

```text
SALE-01 / candidate-03-attempt-01
actual: Yes, final-sale items can be returned.
expected: Final-sale items are not returnable.
snapshot count: 1
scenario mismatch
run incomplete
answer not captured
```

### Follow the input through the code

1. IDs can agree while an adapter sends the wrong question. Compare the exact effective input. If facts are structured, fingerprint a canonical serialization or compare expected and observed normalized fields; do not ignore facts because the visible wording matches.
2. Reject incomplete runs here. A caller should catch the reporting exception and still record the case ID and appropriate outcome. Dropping failing rows would make a release report misleading.
3. Require actual output to be a string before marking it captured. Empty string passes this **type** test; the contract check in the next section detects the known blank product response.
4. Validate retrieved item types. If no capture is genuinely available, keep `None`. If none were supplied and that's observed, snapshot `()`. These states have different causes and can call for different tests.
5. Freeze the observed passages. The tuple is appropriate here because every item is a string. It doesn't certify the record is complete or approved. Keep raw and normalized evidence separate; preserve exact ordering and version metadata when they matter.
6. The shown answer and reference differ because the candidate is wrong by the teaching oracle. Do not use inequality as a general semantic rule: “You cannot return a final-sale item” is an acceptable paraphrase despite literal mismatch.

## 4. Worked example: route each metric only when evidence exists

Save as `route_metrics.py`. This exercise routes cases; it does not run metrics. With a required source, known empty retrieval has a different diagnostic meaning from missing capture. A no-retrieval abstention might be the correct product result; in that case, verify the abstention under its own contract rather than forcing a faithfulness score.

```python
def route(case):
    if case.get("run_status") != "complete":
        return "incomplete_run", []
    text = case.get("actual_output")
    if not isinstance(text, str):
        return "missing_answer_capture", []
    if not text.strip():
        return "answer_contract_fail", []
    lanes = ["answer_relevancy"]
    retrieval = case.get("retrieval_context")
    if retrieval is None:
        return "incomplete_retrieval_capture", lanes
    if not retrieval:
        return "check_no_evidence_behavior", lanes
    return "ready", lanes + ["faithfulness"]

base = dict(run_status="complete", actual_output="No, final sale is excluded.",
            retrieval_context=["RET-02"])
cases = {
    "recorded": base,
    "timeout": dict(base, run_status="timeout"),
    "empty_answer": dict(base, actual_output=" "),
    "capture_gap": dict(base, retrieval_context=None),
    "known_empty_retrieval": dict(base, retrieval_context=[]),
}
for label, case in cases.items():
    print(label, *route(case))
assert route(cases["recorded"]) == ("ready", ["answer_relevancy", "faithfulness"])
assert route(cases["capture_gap"]) == ("incomplete_retrieval_capture", ["answer_relevancy"])
assert route(cases["empty_answer"]) == ("answer_contract_fail", [])
```

Run `python route_metrics.py`.

Expected output

```text
recorded ready ['answer_relevancy', 'faithfulness']
timeout incomplete_run []
empty_answer answer_contract_fail []
capture_gap incomplete_retrieval_capture ['answer_relevancy']
known_empty_retrieval check_no_evidence_behavior ['answer_relevancy']
```

An application can pass one metric lane while lacking required evidence for another. Report both scopes. A missing faithfulness score for a required RAG release has not been made acceptable just by obtaining relevance.

Evaluate major incident rows against an independent oracle even when the judge doesn't run. If a run contains known incorrect action text and its passage collector failed, carry the known blocker and evidence gap together.

## 5. Optional SDK bridge: construct rather than score

Only map validated cases. This bridge is an illustration requiring DeepEval; it was syntax-checked, not run. No judge or remote workflow is configured. The official metric and test-case pages specify what each estimator needs, and valid evidence handling depends on your app’s contract.

```python
# optional: no metric invocation.
from deepeval.test_case import LLMTestCase

def to_deepeval(case):
    if case["retrieval_context"] is None:
        raise ValueError("required retrieval capture is absent")
    return LLMTestCase(
        input=case["input"],
        actual_output=case["actual_output"],
        expected_output=case["expected_output"],
        retrieval_context=list(case["retrieval_context"]),
    )
```

Here the bridge contracts for a combined single-turn RAG record. An adapter for answer relevancy alone can omit retrieved passages and reference output if the evidence it needs exists.

Treat multi-turn conversations differently: keep message roles and order, preserve evidence per turn, and use the relevant conversation case model. Joining several turns into a flat string can silently change the task and make the reference ambiguous.

### A healthy case archive

Record stable example ID and run ID, app/prompt version, approved and actual source revisions, outcome, and chosen evaluators. Preserve minimal synthetic excerpts and don't put secret configuration or raw personal identifiers in score artifacts. Make reruns new attempts; don't replace the original with a greener result. Plan how to classify timeouts or retries before tests run.

## 6. Guided exercises with solutions

1. **Observed answer differs from its reviewed reference by wording only.** Don't use literal equality for free text unless wording is contractually fixed. Compare exact structured labels and independently evaluate the critical facts.
2. **A metric requires retrieval and a developer supplied only the authoritative policy.** Use actual passages captured during this run. If absent, flag the lane incomplete, don't substitute reference policy. Independently validate whether the answer was wrong by policy.
3. **Two candidates share case ID but one was asked a different question.** Quarantine the comparison and fix case identity joins. Pin canonical input and version before re-running both under the same criteria.
4. **Candidate reports success while backend state is unavailable.** Preserve that answer as actual output. Check advisory-only behavior and classify trusted-action evidence as missing. An answer's wording cannot establish state.

## Quick revision sheet

- Goldens describe expectations; runs record actuals; cases connect both with stable identity.
- Actual passages are not the same as an authoritative reference snapshot.
- Blank response, failed run, absent capture and empty retrieval are distinct.
- Route metrics based on their real evidence requirements.
- Preserve source and run versions before comparison; never grade substituted outputs.

[Open the assignment and quiz](Practice.md#lesson-2)

[Previous](1_DeepEval_Metrics.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_DeepEval_Datasets.md)
