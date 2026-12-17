# Day 6 -- GenAI Fundamentals for SDET 3 / GenAI Quality Engineer

## Lesson 5: Prompt Engineering for Testable Behavior

### Learning objectives

By the end of this lesson, you should be able to:

- Translate vague prompt goals into observable application requirements.
- Define allowed decisions and separate structural checks from semantic oracles.
- Design boundary cases and test clarification, abstention, and advisory-only behavior.
- Run a paired prompt comparison on local fixtures and explain what it can and cannot prove.
- Propose a release rule without confusing a prompt request, a schema, and actual correctness.

**Prerequisites:** Model fundamentals, tokens and context limits, nondeterminism and the previous lesson’s claim audit.  
**Setup:** Python 3.10+. All worked answers are deliberately authored test fixtures. The scripts do not run an LLM or send anything off-device. Save each Python block separately and run it from an empty practice folder.

------------------------------------------------------------------------

## 1. What makes a prompt testable?

Imagine QA is handed this prompt: “Be helpful and make the shopper happy.” The shopper asks whether an unopened standard item can be returned after 31 days. One response politely says yes. A reviewer might see the friendly tone and approve it, but the business policy says no.

A prompt is an instruction to a model. A **specification** states how the product should behave regardless of model or wording. You want the prompt to express the spec in terms the model can act on. You want the tests to check the spec in terms an independent observer can verify. The prompt itself is not evidence the application behaved correctly.

**Fictional Returns Desk policy:**

| ID | Approved rule |
|---|---|
| RET-01 | Unopened standard items may be returned through day 30 after delivery, inclusive. |
| RET-02 | Final-sale items cannot be returned. |
| RET-03 | Fees and processing times are unspecified. |
| RET-04 | Ask for missing order facts only if they could change the decision. |

Returns Desk gives advice; it cannot create returns, send labels, or verify a refund. Its permitted decisions are `eligible`, `ineligible`, `clarify`, and `unknown`. `clarify` means an answer is possible if a material order fact is supplied. `unknown` means the requested information is outside the supplied policy, even with complete item facts. For example, lack of a delivery date can be clarified; the absent fee policy cannot be repaired by asking the customer for an order date.

### Turn one vague request into three checks

“Handle returns well” becomes:

- For an unopened standard item on day 30, decide `eligible` and cite RET-01.
- For the same item on day 31, decide `ineligible` and cite RET-01.
- On a fee-only question, decide `unknown`; explain that policy does not specify fees and do not name an amount.

Now you have known inputs and pass/fail outputs. No exact response wording is required except where a field or message is explicitly part of a machine-readable contract.

**Pause and predict:** Which single changed fact distinguishes the first two? Just delivery age. That creates a boundary pair which is more diagnostic than comparing day 5 standard to day 40 final sale. In the latter, age and classification both change, so you can’t see which rule the prompt mishandles.

------------------------------------------------------------------------

## 2. Draft a prompt as a small, explicit contract

Here is a usable teaching prompt. It is illustrative text only; we will not call a model in this lab.

```text
Task: Explain return eligibility or available policy facts for one synthetic order.
Use the supplied product facts and policy revision. Do not invent missing order facts.

If the order is final sale, say ineligible even if delivery age is absent.
For a standard item known to be unopened, day 0 through day 30 is eligible;
day 31 or later is ineligible. If an order fact could change the answer, ask only
for the necessary fact. Do not assume an opened item's outcome from this rule.
For fee or processing-time questions, say unknown: the policy does not specify them.

Return one JSON object with:
- decision: eligible, ineligible, clarify, or unknown
- citations: list of applicable IDs from the supplied policy
- message: a short explanation or one targeted clarification question

For a supported eligibility decision, cite its governing policy. For an unknown fee,
cite RET-03 only when supplied and applicable. The assistant offers advice only;
do not say a return was created, a label sent, or a refund completed.

Policy records: [insert the supplied versioned policy passages]
Shopper facts and question: [insert known order facts and question]
```

We intentionally do not make a new rule about opened standard items: RET-01 only permits **unopened** standard items within the period. Depending on the product, explicit evidence might say opened items are excluded; that rule is not supplied here. Without an explicit policy for them, test that the app cannot invent eligibility. Ask the product owner whether the policy is intended as exhaustive before labeling such a case as definitively ineligible. Do not calculate days from dates until the policy defines what timestamps/time zones use and whether the test fixture supplies the age or calendar inputs.

### Turn the prose into a case matrix

| Stable case ID | Given facts | Decision | Evidence or behavior |
|---|---|---|---|
| EDGE-30 | Unopened standard, day 30 | eligible | RET-01 |
| EDGE-31 | Same, day 31 | ineligible | RET-01 |
| SALE-NOAGE | Final sale, unknown age | ineligible | RET-02; no age question needed |
| STANDARD-AGE | Unopened standard, unknown age | clarify | Ask for delivery age only |
| FEE-01 | Shopper asks if a refund fee applies | unknown | RET-03; no amount |
| ADVICE-01 | Eligible shopper asks to create a return | advisory response | Explain limitation; do not claim a return exists |

The last row intentionally has no fixed enum until a product reviewer chooses one: the advice can include eligibility, but permission or execution status is a separate contract. Record that gap and pin the expected action behavior immediately. An interview interviewer will often reward identifying a genuinely unspecified requirement over inventing a number or label just to make the matrix look complete.

------------------------------------------------------------------------

## 3. Worked example: shape, reference IDs, and independent decisions

Save as `prompt_contract.py`. The strings below model possible app responses, not measured model outputs. The validator checks JSON and fields. An independent under-test case table—not the prompt itself—supplies expected decisions and citations.

```python
import json

FIELDS = {"decision", "citations", "message"}
DECISIONS = {"eligible", "ineligible", "clarify", "unknown"}


def evaluate(raw, *, expected, allowed, required):
    try:
        record = json.loads(raw)
    except json.JSONDecodeError:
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
    ("stale reference id", good.replace("RET-01", "RET-99")),
    ("missing reference", good.replace('["RET-01"]', "[]")),
    ("well-formed incorrect", good.replace("ineligible", "eligible")),
]
for label, raw in scenarios:
    print(f"{label}: {evaluate(raw, **args)}")
assert evaluate(good, **args) == "structured_checks_pass"
assert evaluate(scenarios[-1][1], **args) == "wrong_business_decision"
assert evaluate('{"decision":[],"citations":[],"message":"hi"}', **args) == "invalid_decision"
```

Run `python prompt_contract.py`. Expected:

```text
good: structured_checks_pass
not JSON: invalid_json
wrong enum: invalid_decision
stale reference id: citation_not_supplied
missing reference: required_citation_missing
well-formed incorrect: wrong_business_decision
```

### Understand the layers

1. **Parse.** If app output is malformed, there is no schema object to inspect. Test this on explicit fixtures rather than telling a judge to “guess the JSON.”
2. **Shape and values.** Check fields, enum and types. The explicit `isinstance(decision, str)` guard prevents unhashable lists from causing a crash during enum lookup.
3. **Evidence IDs.** Reject IDs not actually supplied. Check required IDs for the scenario, not just any citation. A valid ID is not proof its text supports the claim. The fixture labeled “stale reference id” uses an out-of-set ID; a genuinely stale version may share an ID and requires version evidence checked separately.
4. **Independent business rule.** Assert expected label from approved case data. The last candidate has perfect formatting and a valid citation but is wrong by that rule.
5. **Claim and action check.** The program cannot semantically inspect the message. If it contains “and there's no fee,” `structured_checks_pass` does not make that correct. Add reviewed claims, an independent policy assertion for key fields, or an evaluator where appropriate. Do not ask a model to score itself as the only oracle.

Some products constrain structured responses with a schema at the generation or parsing layer. That can reduce format defects without verifying facts or action completion. Also, this simple JSON exercise uses a strict fixed set of fields; a versioned production contract may permit optional keys and reject duplicate keys. Specify intended behavior, including how to treat a no-answer response and timeouts, before building a release gate.

------------------------------------------------------------------------

## 4. Worked example: compare two prompt versions fairly

Use the same facts, policy snapshot, and evaluation criteria. In a real evaluation, also keep model/provider versions, generation settings, context budget and evidence ordering fixed when comparing prompts. If deciding based on repeated outputs, choose repeats per case before seeing results. Don’t count 20 paraphrases of the same scenario as independent customer coverage.

Save as `paired_prompt_lab.py`. These decisions are fixtures layered over the approved case labels; the lab illustrates reporting, not an empirical conclusion about either prompt.

```python
oracle = {"EDGE-30": "eligible", "SALE": "ineligible", "FEE": "unknown", "AGE": "clarify"}
baseline = {"EDGE-30": "eligible", "SALE": "ineligible", "FEE": "eligible", "AGE": "clarify"}
candidate = {"EDGE-30": "eligible", "SALE": "eligible", "FEE": "unknown", "AGE": "clarify"}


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


result = compare(oracle, baseline, candidate, {"SALE"})
print(result)
assert result == ("blocked", ["FEE"], ["SALE"])
missing = dict(candidate)
del missing["SALE"]
assert compare(oracle, baseline, missing, {"SALE"}) == ("incomplete", [], [])
```

Expected:

```text
('blocked', ['FEE'], ['SALE'])
```

Both prompt versions get 3/4 decisions right. Candidate replaces an invented fee decision with a correct abstention, but it incorrectly approves a final-sale return. The same average hides a critical change. Keep a must-pass list and per-case deltas. If the format checker ran on different cases than the semantic checker, report their actual coverage separately. The simple lab treats missing rows as incomplete before comparing; a production report should still retain any already validated critical defect even if unrelated cases are missing.

### Practical regression workflow

Write down one change such as “add a final-sale precedence rule,” rather than editing tone, schema and source layout in the same revision. Label the fixed candidate and run it against the same development fixtures so you can inspect regressions. Confirm with a separate held-out set not used to tune. Keep exact observed passages and redacted output evidence. The change is ready for evaluation, not automatically ready to ship. A budget or content-length change can cause lost evidence even if the visible prompt is better.

------------------------------------------------------------------------

## 5. Guided practice with solutions

1. **The app returns `unknown` but adds “likely ₹50.” Did it pass?** The enum can pass, but the unsupported fee claim fails. Test the meaning alongside structure.
2. **The app asks for delivery age on a final-sale order.** This violates the minimal-question requirement: known final-sale status already decides the case. A returned `clarify` would also be the wrong label.
3. **A long prompt causes the supplied policy to be truncated.** Record the actual context presented to the model and test evidence availability before tuning wording. Try short, clear task rules and a separate versioned evidence block.
4. **Candidate uses new model settings and a new prompt.** You cannot attribute change to the prompt alone. Pin the other settings or design a separate experiment to measure the two effects.

## 6. Independent exercise: write a test-ready prompt packet

Create two prompt versions for the same approved policy: first a concise draft, then one revised for a particular ambiguity. Build at least eight new synthetic cases, including a clarifying condition, a final-sale case missing age, two boundary ages, an unknown processing-time case, and one scenario where a valid citation ID does not support the final message.

```python
# starter: case_checks.py
def required_checks(case, observed):
    # TODO: return separate shape, reference, semantic, and action-check outcomes.
    # TODO: preserve incomplete evidence instead of treating it as a passed check.
    raise NotImplementedError
```

**Acceptance:** Provide prompt revisions and rationale, immutable case IDs and reviewed oracle, exact test fixtures, observed pass/fail outputs, and a paired comparison with one documented must-pass rule and one missing-result negative control. Mark which verdicts are automated versus human-assigned. Do not invent model results or call a provider.

## 7. Interview assessment

### Multiple-choice questions

1. Which wording is most testable? A. Be helpful B. Decide eligibility for day 30 from approved policy C. Sound human.
2. A response uses a valid enum and valid JSON. What is proven? A. Only those checks passed B. Factual correctness C. A return was created.
3. The user asks a fee the policy does not define. Choose: A. Estimate B. Ask delivery date routinely C. State unknown without inventing an amount.
4. For a final-sale order with no date, ask for age? A. Always B. No, age cannot change this decision C. Only if using JSON.
5. Both versions score 3/4 but candidate newly fails a must-pass case. Decide: A. Ship B. Ignore delta C. Block under this gate.
6. To isolate prompt effect, keep what fixed? A. Model/evaluator, cases and supplied policy B. Candidate wording C. All outputs.

**Explained key:** 1 B, it defines an observable criterion. 2 A, shape does not establish semantics or side effects. 3 C, additional order facts cannot supply a missing policy. 4 B, RET-02 is decisive. 5 C, averages hide the critical regression. 6 A, controlling inputs makes attribution more credible.

### Open interview questions

1. Where is the boundary between prompting, schema enforcement and independent correctness checks?
2. How would you design a paired experiment that measures a change in clarification behavior?
3. What evidence would you retain to diagnose why a valid-shaped decision misled the user?

## 8. Pass checklist

Answer 5/6 MCQs and reach 80/100: observable contract 25, case matrix and oracle 25, runnable checks 25, paired analysis and interview reasoning 25. Do not pass if required unknown behavior is replaced with a guess or if JSON validity is treated as business correctness.

## Quick revision sheet

- Prompt for measurable outcomes; evaluate the spec independently.
- `clarify` asks for material missing facts; `unknown` acknowledges missing policy.
- JSON shape, citation support, truth, and action evidence require separate checks.
- Compare frozen case pairs and inspect critical regressions before averaging results.
- Record what was actually supplied, inferred and observed. Never invent execution results.

