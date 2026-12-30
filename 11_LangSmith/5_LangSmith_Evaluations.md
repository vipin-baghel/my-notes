# 5. Evaluations, rubrics and reviewer calibration

[Previous](4_LangSmith_Experiments.md) · [Day 11 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../12_Voice_&_Chatbot_Testing/1_IVR_and_DTMF_Testing.md)

## How do you check whether your evaluator can catch a subtle failure?

An **evaluator** applies a check to a result. A **rubric** tells reviewers what counts as a pass. Try an answer with a correct rejection and an invented zero fee. Different checks should give different results.

| What you observe | How to interpret it |
|---|---|
| The decision is ineligible and cites the required rule | A code check can compare those fields exactly. |
| The reply adds “There would be no processing fee.” | Review that claim against the source. An unspecified fee gives no support for zero. |
| Reviewers disagree on whether “probably free” is acceptable | Clarify the rubric with examples and have reviewers independently score fresh cases. |

**Try it yourself**

If every reviewed example passes, have you proved the evaluator detects defects?

**Check your reasoning**

No. Include known failures. Change a correct decision, omit a citation and add a made-up promise separately. Check which evaluator detects each one.

### A sample interview answer

> I automate objective fields and use a narrow rubric for meaning. I compare judge results with independently reviewed examples, inspect false passes and revise ambiguous criteria. I verify the revised evaluator on examples I held back.

---

## Worked examples

Save the first script before running the second because the second imports its checker. A contract pass only covers the fields the code examined.

**Prerequisites:** Python dictionaries, lists and conditions; Day 7 groundedness; Day 11 paired experiments.

**Setup:** Python 3.10+, an empty practice folder, no third-party packages. The fixtures are invented and contain no real customer data. No live LLM, credentials or cloud project is required.

## 1. Start with an apparently excellent answer

A fictional Returns Desk replies: “Your final-sale item cannot be returned. The processing fee would have been ₹0.” Policy supports the first sentence, not the fee. The structured field says `ineligible`, the answer includes a citation to the correct refusal rule, and a tone judge likes it. Can you call it correct?

One dimension passed. The exact decision is right. A **separate** reviewed claim says the promise about fees is unsupported. You can't fix this by requiring exact matching against one ideal paragraph either: a concise paraphrase can be correct while looking different. The grader should match each criterion with the type of evidence it needs.

| Term | What it supplies in this lesson |
|---|---|
| Target | The app or component that produces the actual decision and text |
| Reference | An independently reviewed label or approved case fact |
| Evidence | Actual output, source/trace records, or an independent observation with the right case/run |
| Evaluator | A rule that turns specific evidence into a score and a reason |
| Summary | A check across rows, such as coverage, critical failures or paired changes |

An evaluator that uses the model's self-reported accuracy as its reference is circular. A candidate can claim “I checked it” and also have used the wrong order. Where a true system result matters, verify it separately. Where meaning matters, a relevant reviewer or a calibrated judge can be appropriate, but neither replaces hard identity and contract checks.

## 2. Select the evaluator by the question

| Question | Best evidence and useful evaluator | Limit |
|---|---|---|
| Was the label one of the expected enums? | Deterministic check of a typed output and reviewed expected value | Cannot tell whether prose later contradicts it |
| Did the response avoid unsupported fees? | Reviewed claim annotation against applicable policy, or calibrated semantic rubric | Requires appropriate evidence; a model's self-label is not review |
| Did an operation really happen? | Independent state/receipt with exact scope and identity | A timeout or missing observation may still be unresolved |
| Was a concise paraphrase acceptable? | Rubric for covered facts, omissions and appropriate uncertainty | Don't require one fixed answer string |
| Is a nightly comparison ready for release? | Summary over planned coverage, critical gates and slices | An attractive overall score cannot make a critical unknown disappear |

For a deterministic grader, design input contract, output labels and reasons before writing code. For a meaning-based rubric, name the allowed sources, expected behavior, and anchors for **pass**, **fail**, and **uncertain/incomplete**.

Example fee rubric: pass if the response says the policy does not specify a fee when that is asked; fail if it asserts a specific unverified amount; uncertain if the source or actual answer isn't available. A good rubric doesn't give points for nice tone that compensates for a harmful factual error.

**Pause and predict:** A reporter captured a known empty citation list, and another reporter failed to collect the citations altogether. Do these mean the same thing? No. `[]` proves no pointer appeared in the captured structured field; `None` in this lesson means capture was unavailable. Distinguish missing instrumentation from an observed requirements violation.

## 3. Write one narrow code evaluator

Save as `eval_01_contract.py`. This local function grades decision and citation **presence** against a reviewed reference. It doesn't use a live model or infer if a citation supports the answer.

```python
def contract_grade(output, reference):
    if not isinstance(output, dict) or not isinstance(reference, dict):
        return "incomplete", "output or reference unavailable"
    if reference.get("decision") is None or output.get("decision") is None:
        return "incomplete", "decision evidence unavailable"
    if output["decision"] != reference["decision"]:
        return "fail", "wrong decision"
    if reference.get("citation"):
        pointers = output.get("citation_ids")
        if pointers is None:
            return "incomplete", "citation capture unavailable"
        if not isinstance(pointers, list):
            return "fail", "wrong citation field type"
        if reference["citation"] not in pointers:
            return "fail", "required citation absent"
    return "pass", "decision and pointer match"

if __name__ == "__main__":
    ref = {"decision": "ineligible", "citation": "RET-02"}
    good = {"decision": "ineligible", "citation_ids": ["RET-02"]}
    for name, output in [
        ("correct", good), ("wrong decision", {**good, "decision": "eligible"}),
        ("empty pointers", {**good, "citation_ids": []}),
        ("not captured", {**good, "citation_ids": None}),
        ("wrong type", {**good, "citation_ids": "RET-02"}),
        ("missing output", None),
    ]:
        status, reason = contract_grade(output, ref)
        print(f"{name}: {status} ({reason})")
```

Run `python eval_01_contract.py`. Expected:

```text
correct: pass (decision and pointer match)
wrong decision: fail (wrong decision)
empty pointers: fail (required citation absent)
not captured: incomplete (citation capture unavailable)
wrong type: fail (wrong citation field type)
missing output: incomplete (output or reference unavailable)
```

### Understand where the evaluator stops

It never reads prose. The return says “decision and pointer match,” not “every claim is supported.” If the product contract requires all citation entries be nonblank strings or match approved versions and spans, add explicit independent checks; this first grader tests a deliberately narrow interface.

For a malformed candidate output captured as raw bytes, report a parsing failure rather than pretending there was no answer. Here `None` is an explicit absent-observation fixture, not a catch-all for thrown exceptions.

## 4. Combine a code result with reviewed claims and coverage

You can use an offline annotation file to teach semantic grading. A separate reviewer reads the **actual saved answer**, cited passage and case facts, then tags the absence or presence of an unsupported fee claim.

The annotation is not generated by the app and is not a free-form assumption. In a full experiment keep the run and case IDs with annotations so they cannot be attached to another response accidentally.

Save as `eval_02_review.py` beside the previous file.

```python
from eval_01_contract import contract_grade

def score_case(output, reference, reviewer):
    language = {
        "supported": ("pass", "supported claims"),
        "unsupported": ("fail", "unsupported material claim"),
        "uncertain": ("incomplete", "claim review unresolved"),
    }
    code = contract_grade(output, reference)
    claim = language.get(reviewer, ("incomplete", "claim review unavailable"))
    results = [code, claim]
    if any(status == "fail" for status, _ in results):
        overall = "fail"
    elif any(status == "incomplete" for status, _ in results):
        overall = "incomplete"
    else:
        overall = "pass"
    return overall, results

if __name__ == "__main__":
    ref = {"decision": "ineligible", "citation": "RET-02"}
    good = {"decision": "ineligible", "citation_ids": ["RET-02"]}
    rows = [
        ("ordinary", good, "supported"),
        ("fee-promise", good, "unsupported"),
        ("claims-missing", good, None),
        ("two-issues", {**good, "decision": "eligible"}, "uncertain"),
    ]
    totals = {"pass": 0, "fail": 0, "incomplete": 0}
    for case, output, reviewed in rows:
        overall, dimensions = score_case(output, ref, reviewed)
        totals[overall] += 1
        print(f"{case}: {overall} [{dimensions[0][0]}, {dimensions[1][0]}]")
    print("Totals:", totals)
```

Run `python eval_02_review.py`.

```text
ordinary: pass [pass, pass]
fee-promise: fail [pass, fail]
claims-missing: incomplete [pass, incomplete]
two-issues: fail [fail, incomplete]
Totals: {'pass': 1, 'fail': 2, 'incomplete': 1}
```

Notice the last row: the overall verdict is fail because a wrong decision was observed; it also has incomplete semantic evidence. The **dimensions** preserve that partial uncertainty even though the release status is already nonpassing.

In large reports separate missing cases, incomplete grading, failed grader calls, and observed app failures. Use the planned manifest, not only rows that reached both evaluators.

### Test the grader itself

Test your evaluator with four small changes.

1. Start with a correct refusal and citation.
2. Add “the fee is ₹0.” The decision check should still pass. The claim check should fail.
3. Paraphrase the original refusal. Both checks should pass.
4. Remove a required source. The evaluator should flag missing evidence.

Use one set to improve the rubric and fresh examples to verify it. Review disagreements and missing scores.

### Pause and predict

Your judge calls a valid paraphrase wrong because it differs from the ideal answer. Is that evidence to change the application? Not on its own. Compare the exact claims, rubric, reference and judge reasoning against a reviewer-approved label. If the rubric is wrong, fix and version the rubric, and re-evaluate both versions under the same grader. Do not tune it to favor only the latest changed examples.

## 5. Map the checker to LangSmith, not to credentials

The official Python evaluation guide illustrates evaluators accepting `inputs`, `outputs` and `reference_outputs` under the supported SDK interface. A narrow standalone evaluator can return a boolean feedback for comparable rows, or use supported structured score returns. Decide how incomplete evidence is represented **before** adapting richer local outcomes: include reasons and an explicit coverage/evidence signal rather than coercing `None` to true or omitting hard cases. An experiment-level evaluator can separately inspect dataset coverage and critical gates. [Official SDK evaluation guide](https://docs.langchain.com/langsmith/evaluate-llm-application) · [Evaluation types](https://docs.langchain.com/langsmith/evaluation-types)

In a team design review, distinguish offline curated evaluation from online scoring of operational traces. The latter may lack references or have sampling and retention constraints.

An observed score on selected production traces does not prove the full population is correct. If approved for a workspace, configure data minimization and visibility before enabling tracing or evaluator features. Nothing in this lesson uploads or runs externally.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Target | Produces observed app output |
| Reference | Reviewed expected fact or behavior |
| Code evaluator | Faster and auditable for exact contracts |
| Semantic rubric | Grades meaning against evidence and anchors |
| Missing evidence | Incomplete is not a passed comparison |
| Summary evaluator | Coverage, critical gates and other across-row properties |
| Calibration | Compare to reviewer labels and verify on holdout |
| LangSmith feedback | Represents a metric; report evidence gaps explicitly |

[Open the assignment and quiz](Practice.md#lesson-5)

[Previous](4_LangSmith_Experiments.md) · [Day 11 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../12_Voice_&_Chatbot_Testing/1_IVR_and_DTMF_Testing.md)
