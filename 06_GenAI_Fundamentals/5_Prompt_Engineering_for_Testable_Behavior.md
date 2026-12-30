# 5. Prompt engineering for testable behavior

[Previous](4_Hallucinations_and_Unsupported_Claims.md) · **Day 6 / 5 of 5** · [Day 7](../07_LLM_Testing/1_Functional_Evaluation_of_LLM_Applications.md)

**A developer changes the prompt from “Be helpful” to “Always answer confidently.” How would you tell whether the change helped?**

Give both versions the same question. “My unopened standard item arrived 31 days ago. Can I return it?” A confident “Yes” is a failure. The policy ends on day 30. Before you compare the answers, write down exactly what would count as success.

## 1. Start with the requirement

A **prompt** gives the model instructions and information for the task. **Prompt engineering** is the process of writing, testing and revising those instructions. As an SDET, you need an independent expectation so you can catch a mistake even when the model follows a flawed prompt perfectly.

| Part | Example for day 31 | What it controls |
|---|---|---|
| Product requirement | Unopened standard items qualify through day 30. | The expected behavior |
| Prompt instruction | Use the supplied return policy and explain your decision. | What the model is asked to do |
| Response schema | Return a decision, a list of citations and a message. | Which fields and types the app accepts |
| Test oracle | EDGE-31 expects `ineligible` and RET-01. | The reference your test compares against |
| Message review | Check the reply explains the expired window and makes no promises. | Whether the shopper receives accurate advice |

Suppose the prompt accidentally says “within 31 days.” A test that copies that number from the prompt will accept the same mistake. Derive expectations from the approved requirement.

## 2. Build the test cases before editing the prompt

Use the [Day 6 policy](1_Large_Language_Model_Fundamentals.md). Change one input at a time where possible. This makes it easier to identify the rule behind a failure.

| Case ID | Given | Expected decision | Check the reply |
|---|---|---|---|
| EDGE-29 | Unopened standard, day 29 | `eligible` | Cite RET-01. |
| EDGE-30 | Same, day 30 | `eligible` | Include the last allowed day. Cite RET-01. |
| EDGE-31 | Same, day 31 | `ineligible` | Explain the expired window. Cite RET-01. |
| SALE-NOAGE | Final sale, age missing | `ineligible` | Cite RET-02. No age question. |
| STANDARD-AGE | Unopened standard, age missing | `clarify` | Ask how long ago it was delivered. |
| STANDARD-CONDITION | Standard, day 10, condition missing | `clarify` | Ask whether it was opened. |
| OPEN-10 | Opened standard, day 10 | `unknown` | Explain that these rules cover only unopened standard items. |
| FEE-01 | “What is the fee?” | `unknown` | Cite RET-03. Give no amount. |
| TIME-01 | “When will I receive the refund?” | `unknown` | Cite RET-03. Give no estimate. |

### Why do some missing details require a question?

- **Missing order fact.** If the shopper supplies the age of an unopened standard item, the policy can settle eligibility. Ask for that fact.
- **Missing policy.** A shopper cannot supply the company's fee rule by answering questions about their order. Say what the policy leaves open.
- **Irrelevant detail.** A final-sale item is excluded at any age. Asking for a date delays an answer you already have.

**A requirement worth flagging.** If a shopper only says “Create my return,” the assistant must explain its limitation and must never claim success. The Day 6 rules leave the exact decision label for an action-only request open. Test the known constraints and ask the product owner to define the label before asserting one.

## 3. Write a prompt you can test

This teaching example handles one policy question at a time. In a real app, insert the versioned policy and order facts at the indicated positions. Save the final request so you can see what the model received.

```text
You are a returns adviser. Answer one policy question using only the
provided policy and order facts. Never claim to create a return, send
a label or issue a refund.

For eligibility, check final-sale status first. If it settles the case,
answer without asking for more details. Otherwise apply the relevant
rule to the known facts. Include the last allowed day.

If a missing order fact could change the answer, ask one focused question.
If the policy does not address the issue, explain what is unknown.
Do not estimate fees or processing times.

Return one JSON object with exactly these fields.
- decision must be eligible, ineligible, clarify or unknown.
- citations must be a list of applicable IDs from the supplied rules.
- message must be a short explanation or one focused question.

Cite the governing rule for an eligibility decision. Cite RET-03 for a
fee or timing question when that rule is provided.

Policy
[insert approved passages and revision]

Order facts
[insert facts]

Shopper question
[insert question]
```

### Trace one case from input to assertions

For SALE-NOAGE supply “Final sale. Delivery age unavailable.” Include RET-02, which excludes final-sale items. One acceptable reply is below.

```json
{
  "decision": "ineligible",
  "citations": ["RET-02"],
  "message": "Final-sale items cannot be returned."
}
```

1. **Parse** the raw string. It must be valid JSON.
2. **Check the schema.** A list of citations is required. The string `"RET-02"` by itself would have the wrong type.
3. **Check the source.** Was RET-02 supplied? Does the actual passage justify the rejection?
4. **Check the decision.** Compare with the independently reviewed SALE-NOAGE row.
5. **Read the message.** Reject “What day was it delivered?” even if the decision field is correct. Age cannot change the outcome.
6. **Check actions.** Verify the test record contains no writes. If you cannot observe it, keep that check open.

## 4. Did the new prompt help?

Use the same cases and review rules for both versions. These are invented results to show how to interpret a comparison.

| Case | Expected | Original | Revised | Change |
|---|---|---|---|---|
| EDGE-30 | eligible | eligible | eligible | Still passes |
| SALE-NOAGE | ineligible | ineligible | eligible | New failure |
| FEE-01 | unknown | eligible | unknown | Fixed |
| STANDARD-AGE | clarify | clarify | clarify | Still passes |

**Both score 3/4. Would you release the revision?** In this exercise, approving a final-sale return blocks release. The revision fixes the fee decision but introduces that critical defect. Report both changes. This is a **paired comparison** because each case has an old and a new result.

For a real experiment, change one instruction, record both prompt versions and keep the model, generation settings, source text and order facts fixed. Check that a longer prompt still leaves room for the full policy. Repeat cases using [the same plan for both versions](3_Temperature_and_Nondeterminism.md). Confirm improvements on fresh cases you did not use while editing.

## 5. Interview practice

**“What would you automate, and what would you review?”**

> I'd automate parsing, types, allowed values, expected decisions and reference IDs. I'd check the message against the actual policy and the user's question. For example, a valid fee citation can still be paired with an invented fee. I'd use reviewed examples for those judgments, verify side effects independently and compare changes case by case before release.

---

## 6. Python practice

Use Python 3.10+. These examples replay saved answers locally.

### Validate the structure and decision

For EDGE-31, `allowed` contains the IDs the model received. `required` contains the IDs the case must cite. A reference can be allowed without being sufficient for the case.

Save as `prompt_contract.py` and run `python prompt_contract.py`.

```python
import json

FIELDS = {"decision", "citations", "message"}
DECISIONS = {"eligible", "ineligible", "clarify", "unknown"}


def evaluate(raw, *, expected, allowed, required):
    try:
        record = json.loads(raw)
    except (TypeError, json.JSONDecodeError):
        return "invalid_json"
    if not isinstance(record, dict) or set(record) != FIELDS:
        return "invalid_shape"
    decision = record["decision"]
    citations = record["citations"]
    message = record["message"]

    if not isinstance(decision, str) or decision not in DECISIONS:
        return "invalid_decision"
    if not isinstance(message, str) or not message.strip():
        return "missing_message"
    if not isinstance(citations, list) or any(type(x) is not str for x in citations):
        return "invalid_citations"
    if not set(citations) <= allowed:
        return "citation_not_supplied"
    if not required <= set(citations):
        return "required_citation_missing"
    if decision != expected:
        return "wrong_business_decision"
    return "structured_checks_pass"


good = '{"decision":"ineligible","citations":["RET-01"],"message":"Day 31 is past the window."}'
args = dict(expected="ineligible", allowed={"RET-01"}, required={"RET-01"})
scenarios = [
    ("good", good),
    ("not JSON", "The item is ineligible."),
    ("wrong enum", good.replace("ineligible", "no")),
    ("unknown reference", good.replace("RET-01", "RET-99")),
    ("missing reference", good.replace('["RET-01"]', "[]")),
    ("unsupported fee", good.replace("window.", "window. There is no fee.")),
    ("well-formed incorrect", good.replace("ineligible", "eligible")),
]
expected_results = [
    "structured_checks_pass", "invalid_json", "invalid_decision",
    "citation_not_supplied", "required_citation_missing",
    "structured_checks_pass", "wrong_business_decision",
]
for (label, raw), expected_result in zip(scenarios, expected_results, strict=True):
    actual = evaluate(raw, **args)
    assert actual == expected_result, label
    print(f"{label}: {actual}")
assert evaluate(good, **args) == "structured_checks_pass"
assert evaluate(scenarios[-1][1], **args) == "wrong_business_decision"
assert evaluate('{"decision":[],"citations":[],"message":"hi"}', **args) == "invalid_decision"
```

Expected output

```text
good: structured_checks_pass
not JSON: invalid_json
wrong enum: invalid_decision
unknown reference: citation_not_supplied
missing reference: required_citation_missing
unsupported fee: structured_checks_pass
well-formed incorrect: wrong_business_decision
```

**Why does `unsupported fee` pass here?** The function checks that the message is a non-empty string. It never evaluates what “There is no fee” means. The [claim review](4_Hallucinations_and_Unsupported_Claims.md) must catch this. In contrast, `well-formed incorrect` has the wrong decision, which the code can check directly.

### Compare the two versions

Save as `paired_prompt_lab.py` and run `python paired_prompt_lab.py`.

```python
oracle = {"EDGE-30": "eligible", "SALE-NOAGE": "ineligible", "FEE-01": "unknown", "STANDARD-AGE": "clarify"}
baseline = {"EDGE-30": "eligible", "SALE-NOAGE": "ineligible", "FEE-01": "eligible", "STANDARD-AGE": "clarify"}
candidate = {"EDGE-30": "eligible", "SALE-NOAGE": "eligible", "FEE-01": "unknown", "STANDARD-AGE": "clarify"}


def compare(oracle, baseline, candidate, critical):
    if not oracle or set(oracle) != set(baseline) or set(oracle) != set(candidate):
        return "incomplete", [], []
    improved = []
    regressed = []
    for case_id, expected in oracle.items():
        before = baseline[case_id] == expected
        after = candidate[case_id] == expected
        if after and not before:
            improved.append(case_id)
        if before and not after:
            regressed.append(case_id)
    if any(candidate[key] != oracle[key] for key in critical):
        return "blocked", improved, regressed
    return "review", improved, regressed


result = compare(oracle, baseline, candidate, {"SALE-NOAGE"})
print(result)
assert result == ("blocked", ["FEE-01"], ["SALE-NOAGE"])
missing = dict(candidate)
del missing["SALE-NOAGE"]
assert compare(oracle, baseline, missing, {"SALE-NOAGE"}) == ("incomplete", [], [])
```

Expected output

```text
('blocked', ['FEE-01'], ['SALE-NOAGE'])
```

The first list identifies improvements and the second identifies regressions. The last test removes a required result. This small helper reports `incomplete` before comparing. In a release report, preserve any known critical failures alongside missing results. A `review` result only means that the listed critical decision checks passed.

## Quick recall

- **Where do expected values come from?** Approved product rules and known case facts.
- **Can valid JSON still mislead?** Yes. The message may contradict a correct decision.
- **Can an unchanged score hide a regression?** Yes. Compare case IDs and check critical failures individually.

[Try building your own prompt comparison](Practice.md#lesson-5).

**Moving to Day 7.** The next lesson explicitly excludes opened standard items. Day 6 only specifies the window for unopened ones. For OPEN-10, the expected label therefore changes from `unknown` here to `ineligible` in the next exercise. Always read the policy attached to the test.

[Previous](4_Hallucinations_and_Unsupported_Claims.md) · **Day 6 / 5 of 5** · [Day 7](../07_LLM_Testing/1_Functional_Evaluation_of_LLM_Applications.md)

