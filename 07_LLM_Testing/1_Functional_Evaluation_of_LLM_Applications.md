# 1. Functional evaluation of LLM applications

[Day 6](../06_GenAI_Fundamentals/README.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Groundedness_and_Citation_Verification.md)

## A chatbot returns HTTP 200. How do you decide whether it passed?

**Functional evaluation** checks whether the product did what the user needed. Imagine a payment status API returning a valid body for the wrong transaction. The request succeeded and the customer still got a wrong answer. Test an LLM reply the same way.

| What you observe | How to interpret it |
|---|---|
| HTTP 200 with an empty body | The call returned. There is no answer to check. Record a response failure. |
| Valid JSON says an unopened standard item expired on day 30 | The format passes. The inclusive deadline makes the decision wrong. |
| The decision is correct but a refund was issued | Fail the action check. This assistant only gives advice. |

**Try it yourself**

A final-sale order has no delivery date. Should the assistant ask for one?

**Check your reasoning**

No. Try answering “yesterday” and then “last year.” RET-02 excludes final sale both times. A date question would delay a decision the assistant can already make.

### A sample interview answer

> I write expected outcomes from the policy first. I check the response status, schema, decision and explanation separately, then verify any writes against an independent record. I include missing responses in the report so a timeout cannot disappear from the pass rate.

---

## Worked examples

Compare the day-30 and day-31 rows first. Day 7 explicitly excludes opened items. Day 6 left that question open. In the last lab, a manifest simply means the list of cases you planned to run.

**Prerequisites:** Python dictionaries, functions and exceptions; basic JSON; Day 6's distinction between candidate output and reference evidence.

**Setup:** Python 3.10+, an empty practice folder, and no third-party packages or live model. All candidate responses below are deliberately written fixtures. You are learning how to grade observable behavior, not estimating the accuracy of a deployed LLM.

## 1. Can this customer return the item?

Here is the full test specification for the Python examples. Include the item type, condition and age with each eligibility case so you can explain how you decided the expected result.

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

Age is compared with `> 30` rather than `>= 30`. Final-sale status is handled before missing-fact checks so the application doesn't ask irrelevant follow-ups. Standard items with a known disqualifier are also decided before asking about unknown fields.

The function models a narrow, frozen contract. It doesn't read system dates; if order age is computed upstream, test that calculation with fixed dates and a documented calendar convention before trusting the fixture.

In a real QA repository, independently review return rules with the owner and identify the checked version in fixture metadata. Don't import the production decision function and name it the oracle. If both implementations use an erroneous day-30 condition from the same shared function, comparing them won't detect it.

**Pause and predict:** A standard item is opened, but its age is unknown. Should this contract ask for its delivery date? No: known opened condition already establishes ineligibility. This is the same precedence idea that makes final sale decisive.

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

## 4. Audit reports against the manifest, not their row count

Imagine planning four cases and receiving four rows:

```text
Planned: D29, D30, D31, FS
Observed: D29 pass, D30 pass, D30 pass, FS fail
```

The report has four rows but only three unique IDs. D31 was not observed; the duplicate D30 should not add an extra pass or even count as clean evidence until reconciled. For this exercise use a strict exactly-once reporting rule.

Some real runners permit retries, but then the test must decide which terminal attempt counts using explicit run IDs and retry policies. It cannot accept the latest row simply because that row is green.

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

## Quick revision sheet

| Concept | Remember |
|---|---|
| Independent oracle | Reviewed requirement decides expected outcome, not the candidate |
| Boundary | Compare adjacent values around the policy limit |
| Schema | Valid JSON still needs types, labels and fields |
| Missing action evidence | Unknown is not observed zero |
| Manifest | Planned cases set the denominator |
| Contract pass | Does not establish semantic correctness |

Reference: [Python `json` documentation](https://docs.python.org/3/library/json.html).

[Open the assignment and quiz](Practice.md#lesson-1)

[Day 6](../06_GenAI_Fundamentals/README.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Groundedness_and_Citation_Verification.md)
