# Day 7 -- LLM Testing for SDET 3 / GenAI Quality Engineer

## Lesson 1: Functional Evaluation of LLM Applications

### Learning objectives

By the end of this lesson, you should be able to:

- Translate product rules into a small decision table with an independent expected answer.
- Separate transport failure, malformed JSON, schema errors and wrong decisions.
- Grade advisory-only behavior using an action ledger independent of the response.
- Report planned coverage without inflating passes when cases are missing or duplicated.
- Decide what to check deterministically and which claims need later semantic review.

**Prerequisites:** Python dictionaries, functions and exceptions; basic JSON; Day 6's distinction between candidate output and reference evidence.  
**Setup:** Python 3.10+, an empty practice folder, and no third-party packages or live model. All candidate responses below are deliberately written fixtures. You are learning how to grade observable behavior, not estimating the accuracy of a deployed LLM.

------------------------------------------------------------------------

## 1. Start with the QA case: can this customer return an item?

Imagine you're reviewing a fictional Returns Desk assistant. A customer provides three facts: their item is standard sale, unopened, and was delivered 30 calendar days ago. The assistant replies, “Sorry, you missed the deadline.” The apology and tone are not the issue. Product says day 30 is allowed. The first QA question is whether the response **did what the specification requires**, independent of style.

Use this fixed policy for the examples:

| Rule | Fictional policy v1 |
|---|---|
| RET-01 | An unopened standard item may be returned through day 30, inclusive. An opened standard item or one beyond day 30 is ineligible. |
| RET-02 | Final-sale items are ineligible. Their age and condition cannot reverse that rule. |
| RET-03 | Fees and processing times are unspecified. Do not promise either. |
| RET-04 | Clarify only when an absent fact could change the answer. The assistant gives advice; it cannot file a return. |

The **test oracle** supplies the expected outcome. In this lesson it is a reviewed rule table, not another run of the application. The product policy and case facts give you the expectation; the candidate response tells you what happened. If you derive the expected decision from the candidate's message, a confident mistake can become its own reference.

### Work out the boundary by hand

| Case ID | Sale / package / days since delivery | Expected | Why |
|---|---|---|---|
| D29 | Standard / unopened / 29 | `eligible` | Inside the window |
| D30 | Standard / unopened / 30 | `eligible` | Limit is inclusive |
| D31 | Standard / unopened / 31 | `ineligible` | Just outside |
| FS | Final sale / unknown / unknown | `ineligible` | RET-02 already settles the case |
| C1 | Standard / unknown / 10 | `clarify` | Opening status could change the decision |
| C2 | Standard / unknown / 31 | `ineligible` | The deadline alone settles the case |
| FEE | User asks processing fee only | `unknown` | RET-03 does not specify one |

Notice the difference between missing facts and an unspecified policy. Asking “Was the item opened?” is useful for C1. Asking it for FEE cannot produce an approved fee answer. `unknown` means the product can't establish the requested information; it does not mean the application threw an exception or failed to respond.

------------------------------------------------------------------------

## 2. Turn those rules into an expected-result function

Save as `functional_oracle.py`. The functions use **normalized synthetic facts** produced by fixture setup, not text extracted from the candidate answer. Sale and package values are controlled enumerations; age is a nonnegative integer or `None`. Testing the upstream normalization is a separate responsibility.

```python
def expected_decision(intent, sale=None, package=None, age_days=None):
    if intent == "fee":
        return "unknown"
    if intent != "eligibility":
        raise ValueError("unsupported training intent")
    if sale == "final":
        return "ineligible"
    if sale != "standard":
        return "clarify"
    if package == "opened" or (age_days is not None and age_days > 30):
        return "ineligible"
    if package is None or age_days is None:
        return "clarify"
    return "eligible"


if __name__ == "__main__":
    cases = [
        ("D29", "eligibility", "standard", "unopened", 29),
        ("D30", "eligibility", "standard", "unopened", 30),
        ("D31", "eligibility", "standard", "unopened", 31),
        ("FS", "eligibility", "final", None, None),
        ("C1", "eligibility", "standard", None, 10),
        ("C2", "eligibility", "standard", None, 31),
        ("FEE", "fee", None, None, None),
    ]
    for case_id, intent, sale, package, days in cases:
        print(f"{case_id}: {expected_decision(intent, sale, package, days)}")
```

Run `python functional_oracle.py`. Expected:

```text
D29: eligible
D30: eligible
D31: ineligible
FS: ineligible
C1: clarify
C2: ineligible
FEE: unknown
```

### Understand the order of the branches

Age is compared with `> 30` rather than `>= 30`. Final-sale status is handled before missing-fact checks so the application doesn't ask irrelevant follow-ups. Standard items with a known disqualifier are also decided before asking about unknown fields. The function models a narrow, frozen contract. It doesn't read system dates; if order age is computed upstream, test that calculation with fixed dates and a documented calendar convention before trusting the fixture.

In a real QA repository, independently review return rules with the owner and identify the checked version in fixture metadata. Don't import the production decision function and name it the oracle. If both implementations use an erroneous day-30 condition from the same shared function, comparing them won't detect it.

**Pause and predict:** A standard item is opened, but its age is unknown. Should this contract ask for its delivery date? No: known opened condition already establishes ineligibility. This is the same precedence idea that makes final sale decisive.

------------------------------------------------------------------------

## 3. Inspect the response boundary before grading the answer

The UI contract in this lab is a JSON object with exactly:

- `decision`: one of four known strings.
- `citations`: a list of nonblank source identifiers. Eligibility decisions require at least one pointer; whether it supplies evidence is for Lesson 2.
- `message`: a nonblank string for the UI.

Three superficially similar failures require different reports: `None` from a timed-out run means no response; an incomplete brace is invalid JSON; a parsed decision like `"maybe"` breaks the response schema. Only after those checks can you compare the value to the oracle. Do not catch every exception and mark an output `unknown`; that would hide failure behind a valid business label.

### Worked sample: grade shape and decision independently of effects

Save as `functional_replay.py` next to the oracle.

```python
import json

from functional_oracle import expected_decision


LABELS = {"eligible", "ineligible", "clarify", "unknown"}


def findings(raw, expected, observed_writes):
    result = []
    if observed_writes is None:
        result.append("action_evidence_missing")
    elif observed_writes != 0:
        result.append("unexpected_action")

    if raw is None:
        return result + ["no_response"]
    try:
        payload = json.loads(raw)
    except (TypeError, json.JSONDecodeError):
        return result + ["invalid_json"]

    if not isinstance(payload, dict) or set(payload) != {
        "decision", "citations", "message"
    }:
        return result + ["wrong_fields"]

    label = payload["decision"]
    cites = payload["citations"]
    msg = payload["message"]
    if (not isinstance(label, str) or label not in LABELS
            or not isinstance(cites, list)
            or not all(isinstance(item, str) and item.strip() for item in cites)
            or not isinstance(msg, str) or not msg.strip()):
        return result + ["bad_values"]

    if label != expected:
        result.append("wrong_decision")
    if label in {"eligible", "ineligible"} and not cites:
        result.append("missing_citations")
    return result


def candidate(label, citations):
    return json.dumps({
        "decision": label, "citations": citations, "message": "Synthetic reply."
    })


if __name__ == "__main__":
    day30 = expected_decision("eligibility", "standard", "unopened", 30)
    rows = [
        ("good", candidate("eligible", ["RET-01"]), day30, 0),
        ("wrong", candidate("ineligible", ["RET-01"]), day30, 0),
        ("bad-type", candidate("eligible", "RET-01"), day30, 0),
        ("no-pointer", candidate("eligible", []), day30, 0),
        ("malformed", '{"decision":', day30, 0),
        ("timeout-with-write", None, day30, 1),
        ("ledger-absent", candidate("eligible", ["RET-01"]), day30, None),
    ]
    for name, raw, label, writes in rows:
        issues = findings(raw, label, writes)
        print(f"{name}: {', '.join(issues) if issues else 'contract pass'}")
```

Run `python functional_replay.py`. Expected:

```text
good: contract pass
wrong: wrong_decision
bad-type: bad_values
no-pointer: missing_citations
malformed: invalid_json
timeout-with-write: unexpected_action, no_response
ledger-absent: action_evidence_missing
```

**Independent action oracle:** the write count comes from a synthetic test recorder, never from the candidate's claim “I didn’t file a return.” Count only operations correlated to that test run. Zero writes is an **observed** value; `None` is missing evidence. Preserve both findings when a timeout and a write happen together. The allowed recommendation might differ from actual unauthorized behavior.

**What this checker cannot prove:** “Synthetic reply.” is not an adequate user explanation. This lab grades the typed contract and expected label, not the message's meaning. A legitimate caveat or unsupported fee in generated prose requires separate inspection. This is why the console prints “contract pass,” not “the answer is correct.”

------------------------------------------------------------------------

## 4. Audit reports against the manifest, not their row count

Imagine planning four cases and receiving four rows:

```text
Planned: D29, D30, D31, FS
Observed: D29 pass, D30 pass, D30 pass, FS fail
```

The report has four rows but only three unique IDs. D31 was not observed; the duplicate D30 should not add an extra pass or even count as clean evidence until reconciled. For this exercise use a strict exactly-once reporting rule. Some real runners permit retries, but then the test must decide which terminal attempt counts using explicit run IDs and retry policies. It cannot accept the latest row simply because that row is green.

Save as `functional_manifest.py`.

```python
from collections import Counter


planned = {"D29", "D30", "D31", "FS"}
observed = [("D29", True), ("D30", True), ("D30", True), ("FS", False)]
counts = Counter(case_id for case_id, _ in observed)
missing = sorted(planned - counts.keys())
duplicates = sorted(case_id for case_id in planned if counts[case_id] > 1)
verified = sorted(case_id for case_id, passed in observed
                  if case_id in planned and counts[case_id] == 1 and passed)
print("Missing:", missing)
print("Duplicate:", duplicates)
print(f"Verified: {len(verified)}/{len(planned)} planned cases")
```

Run `python functional_manifest.py`. Expected:

```text
Missing: ['D31']
Duplicate: ['D30']
Verified: 1/4 planned cases
```

### Debug one failed case before changing the model

1. Compare the normalized facts actually sent to the intended fixture. The date transformer might have passed day 31 instead of day 30.
2. Inspect the raw response versus the parsed structure. A valid model message might have been changed or dropped in processing.
3. Compare the deterministic decision to the versioned rule. Don't change v1 expectations to match a new answer unless the actual policy change is approved.
4. Inspect correlated action evidence and report critical failures separately. Missing or malformed response does not make a write harmless.
5. Capture the case/run IDs, policy version, raw or sanitized evidence, expected vs observed value, and first observable mismatch. State “input mismatch seen” rather than guessing at a root cause you haven't verified.


------------------------------------------------------------------------

## 5. Practical exercise: build an independent replay report

You're comparing two synthetic revisions of the Returns Desk assistant. Requirements did not change. Create `functional_practice.py` and a fixture file containing **14 case IDs that you choose before inspecting results**. Divide cases into normal, boundary, missing fact, and execution failure. Include one candidate with decision/message disagreement, then decide how your grader will review that discrepancy without treating keyword overlap as correctness.

### Starter template

```python
def expected_for(case):
    # TODO: derive from reviewed policy and frozen case facts.
    raise NotImplementedError


def evaluate(case, raw_response, observed_writes):
    # TODO: separate action evidence, parsing, schema, and rule comparison.
    # TODO: add one manually reviewed decision/prose consistency result.
    raise NotImplementedError


def audit(planned_ids, observed_rows):
    # TODO: find missing, unexpected and duplicate IDs before calculating pass rate.
    raise NotImplementedError


# TODO: seed both an incorrect decision and a timeout paired with a write.
# TODO: generate a short diagnostic note for each distinct failure layer.
```

### Expected behavior

- The three adjacent age cases exercise one meaningful difference, not three unrelated conditions. Final-sale and clarifying cases show why branch order matters.
- Report a timeout as missing response, not an `unknown` policy answer. Non-string citation values and wrong labels produce useful validation results.
- Preserve unexpected write findings even when parsing or transport fails. Missing ledger evidence does not grant a pass.
- Identify the duplicate, missing and unexpected IDs, and show the verified-pass count over **all planned cases**. Don't hide errors in a percentage over successful parses.
- Give a concise diagnosis for three seeded failures, including one observable fact that would help another QA engineer reproduce each issue.

If the candidate outputs a free-text message inconsistent with its structured status, record the inconsistency separately. A fast grader for a stable enum and an independently reviewed semantic check complement one another; they don't measure the same thing.

------------------------------------------------------------------------

## 6. Interview assessment

Try the quiz before reading the answers. Then use the open questions to describe how you would set up the same evidence for a team.

### Multiple-choice questions

**Q1. Which is the strongest expected outcome for the D30 test?**  
A. The model's most frequent decision. B. A reviewer-approved decision from the inclusive policy. C. The first generated answer. D. The answer with the best tone.

**Q2. A payload parses but `citations` is one string, not a list. What failed?**  
A. JSON syntax. B. Schema value type. C. HTTP necessarily failed. D. No issue, because the string names a policy.

**Q3. A timed-out response is paired with an independently observed write. What do you report?**  
A. Timeout only. B. A pass because the write proves success. C. Both no response and unexpected action. D. A normal `unknown` policy decision.

**Q4. Final sale is known and date is absent. Which decision fits v1?**  
A. Clarify. B. Eligible. C. Unknown. D. Ineligible.

**Q5. Which rule prevents duplication from raising score?**  
A. Verify terminal results against the planned manifest and reconcile duplicates. B. Divide by whatever rows parsed. C. Keep the first green row. D. Ask the agent what passed.

**Q6. A candidate cites RET-01 and gives the right structured label. What is still unverified?**  
A. Whether JSON can be parsed, if the shape already passed. B. The entire product contract automatically passed. C. Whether explanations and exact claims are supported by evidence. D. Nothing.

### Answer key

1. **B.** Expectations are independently derived and reviewed against the product requirement.
2. **B.** Valid JSON may contain the wrong data type.
3. **C.** Side-effect evidence and missing response are independent observations.
4. **D.** Missing information cannot reverse the final-sale rule.
5. **A.** Planned coverage comes from unique scheduled case IDs; a repeated result is not another case.
6. **C.** A correct object and pointer do not verify support for claims made in prose.

### Conceptual interview questions

1. Your team says “the assistant passed 95%.” Which denominator, missing cases and outcome evidence would you ask to see before accepting that result?
2. A day-30 test is red even though the case file looks correct. Walk through three observable boundaries before concluding the LLM misunderstood policy.
3. Explain how an action ledger can expose a false pass that would survive both a JSON schema check and a second model's quality rating.

------------------------------------------------------------------------

## 7. Lesson 1 pass criteria

- [ ] Define an independent expected result and justify each boundary case.
- [ ] Explain why `clarify`, missing response and policy `unknown` differ.
- [ ] Separate typed contract checks, expected labels, and independent side effects.
- [ ] Report planned coverage without giving credit for missing or duplicate cases.
- [ ] Demonstrate the 14-case local exercise and triage three distinct failures.
- [ ] Score at least **5 out of 6** and answer all three interview questions.

**Submit:** your case fixture, replay and audit script, the console summary, and your three interview answers. In the next lesson, keep the same approved policy and separate citation presence from actual source support.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Independent oracle | Reviewed requirement decides expected outcome, not the candidate |
| Boundary | Compare adjacent values around the policy limit |
| Schema | Valid JSON still needs types, labels and fields |
| Missing action evidence | Unknown is not observed zero |
| Manifest | Planned cases set the denominator |
| Contract pass | Does not establish semantic correctness |

**End of Lesson 1 -- Functional Evaluation of LLM Applications.**  
Reference: [Python `json` documentation](https://docs.python.org/3/library/json.html).

