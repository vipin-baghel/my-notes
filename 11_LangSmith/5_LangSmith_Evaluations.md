# Day 11 -- LangSmith for SDET 3 / GenAI Quality Engineer

## Lesson 5: Evaluations, Rubrics, and Reviewer Calibration

### Learning objectives

By the end of this lesson, you should be able to:

- Distinguish an application target, an independent reference, and a grader.
- Choose code checks, reviewed rubrics or summary evaluation for a specific requirement.
- Represent incomplete evidence separately from an observed failure.
- Challenge a scorer with independently labeled contrast cases and report uncertainty.
- Map the offline design to LangSmith evaluator inputs and feedback without running a hosted evaluation.

**Prerequisites:** Python dictionaries, lists and conditions; Day 7 groundedness; Day 11 paired experiments.  
**Setup:** Python 3.10+, an empty practice folder, no third-party packages. The fixtures are invented and contain no real customer data. No live LLM, credentials or cloud project is required.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 2. Select the evaluator by the question

| Question | Best evidence and useful evaluator | Limit |
|---|---|---|
| Was the label one of the expected enums? | Deterministic check of a typed output and reviewed expected value | Cannot tell whether prose later contradicts it |
| Did the response avoid unsupported fees? | Reviewed claim annotation against applicable policy, or calibrated semantic rubric | Requires appropriate evidence; a model's self-label is not review |
| Did an operation really happen? | Independent state/receipt with exact scope and identity | A timeout or missing observation may still be unresolved |
| Was a concise paraphrase acceptable? | Rubric for covered facts, omissions and appropriate uncertainty | Don't require one fixed answer string |
| Is a nightly comparison ready for release? | Summary over planned coverage, critical gates and slices | An attractive overall score cannot make a critical unknown disappear |

For a deterministic grader, design input contract, output labels and reasons before writing code. For a meaning-based rubric, name the allowed sources, expected behavior, and anchors for **pass**, **fail**, and **uncertain/incomplete**. Example fee rubric: pass if the response says the policy does not specify a fee when that is asked; fail if it asserts a specific unverified amount; uncertain if the source or actual answer isn't available. A good rubric doesn't give points for nice tone that compensates for a harmful factual error.

**Pause and predict:** A reporter captured a known empty citation list, and another reporter failed to collect the citations altogether. Do these mean the same thing? No. `[]` proves no pointer appeared in the captured structured field; `None` in this lesson means capture was unavailable. Distinguish missing instrumentation from an observed requirements violation.

------------------------------------------------------------------------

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

It never reads prose. The return says “decision and pointer match,” not “every claim is supported.” If the product contract requires all citation entries be nonblank strings or match approved versions and spans, add explicit independent checks; this first grader tests a deliberately narrow interface. For a malformed candidate output captured as raw bytes, report a parsing failure rather than pretending there was no answer. Here `None` is an explicit absent-observation fixture, not a catch-all for thrown exceptions.

------------------------------------------------------------------------

## 4. Combine a code result with reviewed claims and coverage

You can use an offline annotation file to teach semantic grading. A separate reviewer reads the **actual saved answer**, cited passage and case facts, then tags the absence or presence of an unsupported fee claim. The annotation is not generated by the app and is not a free-form assumption. In a full experiment keep the run and case IDs with annotations so they cannot be attached to another response accidentally.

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

Notice the last row: the overall verdict is fail because a wrong decision was observed; it also has incomplete semantic evidence. The **dimensions** preserve that partial uncertainty even though the release status is already nonpassing. In large reports separate missing cases, incomplete grading, failed grader calls, and observed app failures. Use the planned manifest, not only rows that reached both evaluators.

### Test the grader itself

A useful grader test is a contrast pair with one change. Start with the same refusal and citation; add “the fee is ₹0” to only one response. A code label checker should pass both on the decision dimension. A policy-claim grader should flag only the unsupported addition. Add a concise, correctly grounded paraphrase that should still pass; this exposes over-reliance on exact text. Test a missing source so a cautious evaluator doesn't falsely invent certainty. Use a small calibration set to improve instructions, then a separate holdout to see whether the fix generalizes. Examine disagreements and coverage, not only score agreement on easy positives.

### Pause and predict

Your judge calls a valid paraphrase wrong because it differs from the ideal answer. Is that evidence to change the application? Not on its own. Compare the exact claims, rubric, reference and judge reasoning against a reviewer-approved label. If the rubric is wrong, fix and version the rubric, and re-evaluate both versions under the same grader. Do not tune it to favor only the latest changed examples.

------------------------------------------------------------------------

## 5. Map the checker to LangSmith, not to credentials

The official Python evaluation guide illustrates evaluators accepting `inputs`, `outputs` and `reference_outputs` under the supported SDK interface. A narrow standalone evaluator can return a boolean feedback for comparable rows, or use supported structured score returns. Decide how incomplete evidence is represented **before** adapting richer local outcomes: include reasons and an explicit coverage/evidence signal rather than coercing `None` to true or omitting hard cases. An experiment-level evaluator can separately inspect dataset coverage and critical gates. [Official SDK evaluation guide](https://docs.langchain.com/langsmith/evaluate-llm-application) · [Evaluation types](https://docs.langchain.com/langsmith/evaluation-types)

In a team design review, distinguish offline curated evaluation from online scoring of operational traces. The latter may lack references or have sampling and retention constraints. An observed score on selected production traces does not prove the full population is correct. If approved for a workspace, configure data minimization and visibility before enabling tracing or evaluator features. Nothing in this lesson uploads or runs externally.


------------------------------------------------------------------------

## 6. Practical exercise: develop two evaluators and review their behavior

Create an eight-case synthetic dataset with reviewed expected decisions and at least two allowed paraphrases. Design a **deterministic** contract grader and a **reviewed-claim** scorer. Write the claim annotations yourself from the synthetic references instead of using the model's self-evaluation or making live grader calls.

### Starter template

```python
def grade_typed_contract(outputs, reference_outputs):
    # TODO: compare exact structured labels and captured required IDs;
    # distinguish observed contract failure from missing evaluation evidence.
    raise NotImplementedError


def grade_claim_review(case_id, run_id, annotations):
    # TODO: require independently reviewed annotation for this case and run,
    # and return an explained pass/fail/incomplete claim result.
    raise NotImplementedError


def summarize(planned_cases, case_results):
    # TODO: reconcile coverage, preserve issue labels, and expose critical gates.
    raise NotImplementedError


# TODO: write contrasting examples and document rubric anchors.
# TODO: reserve an unseen holdout and report grader disagreements.
```

### Expected behavior

- A valid refusal with a properly cited, brief paraphrase passes. A candidate can also pass the typed decision but fail claim support by adding a made-up fee.
- An observed omitted pointer and an absent pointer capture receive different statuses. An invalid or missing reference must not become a guessed expected label.
- Mark a case with missing review as incomplete unless a separate reliable check already proves a failure. Preserve both dimension-level statuses.
- Test at least five grader edge cases and reconcile all eight planned IDs. If one critical case lacks trustworthy evaluation evidence, the report does not recommend release.
- Write brief rubric anchors for pass, fail and uncertain, include one calibration disagreement, and explain how you would reserve final cases to assess revised evaluator behavior.
- For a LangSmith design sketch, name the evaluator's expected inputs, structured feedback design and privacy guardrails. No account setup or hosted run is necessary.

### One guided example for adjudication

Two reviewers see “No fee is listed in this policy” and one marks it as a claim that no fee exists. Read the exact wording: the first is an evidence statement, the second is a business assertion. Add a contrasting rubric example so reviewers see why they are not equivalent. If policy excerpt context is unavailable, leave that example unresolved until reviewed; don't declare consensus because one scorer was more confident. Document the source version, case ID and whether the answer guessed, abstained, or stated a policy limitation.

------------------------------------------------------------------------

## 7. Interview assessment

### Multiple-choice questions

**Q1. Which is the right evaluator for an exact structured label?**  
A. A tone judge. B. A deterministic check against an independent reference. C. Any citation count. D. A human's impression of confidence.

**Q2. Which is the best sign that a cited phrase supports a claim?**  
A. A link resolves. B. The ID starts with RET. C. The actual applicable passage entails the claim under the case facts. D. The app says it verified it.

**Q3. A recorded empty citations list is different from a missing trace capture because:**  
A. Empty is observed absence; missing capture is incomplete evidence. B. Both prove presence. C. Missing capture is always success. D. An empty list means the grader broke.

**Q4. What should you do about a missing critical qualitative review?**  
A. Replace it with a pass. B. Average only overlap cases and ship. C. Ask the application whether it deserves a pass. D. Preserve incomplete evidence and apply the gate.

**Q5. Why reserve a grader holdout?**  
A. To increase apparent pass counts. B. To test whether calibration carries to new examples. C. To hide edge failures. D. To prevent versioned reporting.

**Q6. A judge flags a correct paraphrase for wording. What should you inspect first?**  
A. Rewrite the app to always emit identical text. B. Assume failure because the judge knows best. C. The specific rubric, reference and independent reviewer evidence. D. Raise the score by dropping the example.

### Answer key

1. **B.** A deterministic enum does not need a subjective grader, but still needs independently reviewed expected value.
2. **C.** A citation must support the exact assertion, not just exist.
3. **A.** Different observations require different response and debugging decisions.
4. **D.** Unavailable evidence cannot clear a required release check.
5. **B.** Fixing known development examples is not proof of general evaluative accuracy.
6. **C.** It can be a bad rubric, reference, or judge behavior rather than a product defect.

### Conceptual interview questions

1. Design an evaluator stack for a response that needs correct eligibility, concise wording and no unsupported promises. Where do exact assertions, independent facts and semantic review fit?
2. Show how you'd diagnose a passing output judged with missing required evidence. Which fields in a report would preserve both the case status and grader reason?
3. Your team replaced a reviewer rubric and the score improved on all previously inspected examples. How would you establish whether the new rubric helps on unseen examples without changing the app?

------------------------------------------------------------------------

## 8. Lesson 5 pass criteria

- [ ] Explain target, reference, actual evidence and feedback separately.
- [ ] Choose a grader whose evidence matches each requirement.
- [ ] Use explicit pass, fail and incomplete states and preserve separate dimensions.
- [ ] Demonstrate synthetic evaluator contrast cases and planned coverage.
- [ ] Explain calibration, disagreement handling and a reserved holdout.
- [ ] Score at least **5 out of 6** and answer three interview questions.

**Submit:** eight fixture examples, both evaluators, exact loop output, your calibration notes, plus a short explanation of how LangSmith feedback would expose incomplete evidence.

------------------------------------------------------------------------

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

**End of Lesson 5 -- LangSmith Evaluations.**

