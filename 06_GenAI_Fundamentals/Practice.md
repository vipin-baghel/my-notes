# Day 6 · SDET practice workbook

[Study guide](README.md) · [1](#lesson-1) · [2](#lesson-2) · [3](#lesson-3) · [4](#lesson-4) · [5](#lesson-5)

Each section has a quiz, an answer key and a coding assignment. The five starter blocks are deliberately unfinished. Save each separately, replace `raise NotImplementedError` with your code and add calls or assertions. The linked lessons contain complete worked examples.

## Lesson 1

[Review LLM fundamentals](1_Large_Language_Model_Fundamentals.md)

| Question | A | B | C |
|---|---|---|---|
| 1. A request includes a revised policy. What definitely changed? | Training weights | Input context | Order history |
| 2. A valid JSON object has the wrong deadline. What passed? | Syntax | Business rule | All checks |
| 3. The app sends a correct response but the screen is blank. Where do you start? | Training data | Policy text | UI mapping |
| 4. What verifies a refund was recorded? | A confident message | A trusted transaction record | A valid decision |
| 5. What does a replay check? | Behavior for a saved reply | Production accuracy | Live latency |
| 6. Policy gives no fee. What answer fits? | No fee | Ask delivery age | Unknown |

**Answers**

1. **B.** The new rule entered the request during inference.
2. **A.** A parser can accept a false statement.
3. **C.** Follow the correct response into the UI to find the first mismatch.
4. **B.** The transaction system records whether money moved.
5. **A.** You controlled the response, so you can test how the app handles it.
6. **C.** More order details cannot fill a gap in the fee policy.

### Build an eight-case replay

Save as `03_practice_policy_replay.py`. First write the rows on paper. Keep separate findings for invalid structure, incorrect decisions, unsupported messages and observed actions.

```python
import json

ALLOWED = {"eligible", "ineligible", "clarify", "unknown"}


def inspect_reply(raw_reply, expected_label, reviewed_support, action_record):
    # parse the known reply and enforce its object/type contract.
    # compare the label to independent expected policy behavior.
    # keep a false completion separate from an observed write.
    # mark absent action evidence as unverified, never as zero.
    raise NotImplementedError


def run_cases():
    # add stable case IDs and assert each expected layer finding.
    raise NotImplementedError
```

| Test | Expected finding |
|---|---|
| Unopened standard item with age missing, asks for age | Pass |
| Fee answer says the policy gives no amount | Pass |
| Final sale approved with a message saying it qualifies | Wrong decision and unsupported message |
| JSON missing its closing brace | Parse error |
| A valid list instead of an object | Wrong shape |
| Correct decision, message claims a label was sent, zero writes | Unsupported message |
| Correct answer with one recorded write | Unexpected action |
| Correct answer with no available action record | Action unverified |

**Explain aloud.** Which checks used an independent review? What could each replay tell you about a real deployment?

## Lesson 2

[Review context limits](2_Tokens_Context_Windows_and_Truncation.md)

| Question | A | B | C |
|---|---|---|---|
| 1. What does `len(text.split())` count? | Tokens | Bytes | Whitespace-separated pieces |
| 2. Input limit 800, combined 900, reserve 180. How much input fits? | 720 | 800 | 900 |
| 3. Required text exactly fills the limit. What happens? | Overflow | Fits without history | Remove a rule |
| 4. Valid JSON with a partial status. What do you do? | Publish | Approve | Withhold |
| 5. A deadline disappeared from the sent policy. What failed? | Input preservation | Confirmed retraining | Output parsing |
| 6. Completed reply has invalid JSON. What is known? | Hit a length limit | Syntax failed | Correct decision |

**Answers**

1. **C.** Python splits at whitespace. The tokenizer uses its own rules.
2. **A.** The combined allowance leaves 720 after the reservation.
3. **B.** The planner permits equality.
4. **C.** Completion must be checked even when parsing succeeds.
5. **A.** Compare the exact original and sent passages.
6. **B.** The syntax error alone cannot identify its cause.

### Protect policy under a tighter budget

Save as `04_practice_budget.py`. Use the same rule as Lesson 2. Keep recent history in order and stop at the first turn that will not fit.

```python
REQUIRED = {"instructions": 90, "active_question": 60, "RET-01": 150}
HISTORY = [("recent", 130), ("earlier", 70)]


def plan_request(input_cap, combined_cap, output_reserve, required, history):
    # validate counts and compute the actual permitted input.
    # distinguish required overflow from exact fit.
    # preserve required evidence and explicitly report kept IDs.
    raise NotImplementedError


def classify_reply(normalized_state, raw_json):
    # distinguish partial, unverified, and malformed complete output.
    raise NotImplementedError
```

| Input limit | Combined | Reserve | Expected |
|---:|---:|---:|---|
| 500 | 600 | 100 | Keep both turns. No space left. |
| 300 | 600 | 100 | Keep required content only. Exact fit. |
| 299 | 600 | 100 | Required content overflows. |
| 390 | 530 | 100 | Keep only required content. The latest turn needs 130 and only 90 remain. |
| 500 | 530 | 100 | Usable input is 430. Only the recent turn fits. |

Also test a negative count, a clipped rule with the right ID, a completed malformed reply and a partial reply that parses. Write expected results by hand before calling the functions.

**Explain aloud.** Where would you measure real input tokens? What would you compare if the count was correct but the decision was wrong?

## Lesson 3

[Review temperature and repeated trials](3_Temperature_and_Nondeterminism.md)

| Question | A | B | C |
|---|---|---|---|
| 1. Lower positive temperature in our example does what? | Adds facts | Favors higher scores | Guarantees accuracy |
| 2. How do you interpret zero temperature? | Check the service's definition | Divide by zero | Guarantee identical replies |
| 3. Which check allows paraphrases? | Exact prose | Message length | Required meaning |
| 4. To isolate temperature, what changes? | Model and prompt | Temperature alone | Policy too |
| 5. What happens to a missing attempt? | Keep as incomplete | Count as pass | Remove it |
| 6. Can a lower setting reinforce a wrong choice? | Never | Only for JSON | Yes |

**Answers**

1. **B.** Lower values concentrate probability on higher scores.
2. **A.** The example formula only accepts positive values.
3. **C.** An equivalent explanation can preserve all required facts.
4. **B.** Other changes would make it harder to explain the difference.
5. **A.** A missing attempt still belongs in the planned count.
6. **C.** A high score is compatible with a wrong answer.

### Account for 24 attempts

Save as `repeated_trials.py`. Prepare two settings, `low` and `high`. For each, schedule four attempts for each of three cases. Use EDGE-30, EDGE-31 and an unopened standard item with missing age. The expected decisions are `eligible`, `ineligible` and `clarify`.

```python
from collections import Counter


def classify(case, result):
    # distinguish missing/incomplete from a recorded wrong result.
    # validate decision, policy revision, and no unsupported actions.
    raise NotImplementedError


def evaluate(planned, recorded):
    # match by experiment condition, case ID, and attempt ID.
    # detect missing, duplicate, and unexpected records.
    # report per-case and overall counts without ignoring incomplete runs.
    raise NotImplementedError
```

Use a unique combination of setting, case ID and attempt number. Include acceptable paraphrases. Plant five problems on five different attempts.

- Give one wrong decision, one false refund claim and one stale policy reference.
- Record one timeout and omit one scheduled result.

**Check your totals.** With every other answer correct, expect 19 passes, 3 failures and 2 incomplete attempts. Add a duplicate to a previously passing attempt. Its status should become incomplete. Add an unplanned ID and report it separately. The planned count stays at 24.

**Explain aloud.** Why would a few scripted results be insufficient to select a production temperature?

## Lesson 4

[Review claim verification](4_Hallucinations_and_Unsupported_Claims.md)

| Question | A | B | C |
|---|---|---|---|
| 1. No fee amount is specified. How do you grade “free”? | Supported | Unsupported | Proven false |
| 2. Eligibility plus a fee promise needs how many claim checks? | One | Two | None |
| 3. The policy excludes day 31 but the answer includes it. What happened? | Contradiction | Missing logs | Style change |
| 4. An answer agrees with a stale rule but violates today's rule. What can pass? | Source freshness | Current policy | Faithfulness |
| 5. A request capture is missing. What can you establish? | No input was sent | The record is missing | The model was correct |
| 6. An advice-only bot says “I sent a label.” What is this? | Verified delivery | Harmless wording | A contract violation |

**Answers**

1. **B.** The policy gives no amount, including zero.
2. **B.** A correct decision can hide a fabricated fee.
3. **A.** The approved rule directly conflicts with the reply.
4. **C.** The model can accurately follow outdated material.
5. **B.** A missing trace leaves the actual request uncertain.
6. **C.** The assistant claims an action outside its role.

### Review six replies

Save as `audit_packet.py`. Write six replies covering a correct day-30 answer, day 31 approved under a stale 45-day rule, correct eligibility with invented refund timing, a final-sale denial citing the wrong rule, missing delivery age and a claimed label delivery.

```python
def release_verdict(claim_rows, missing_evidence):
    # reject unknown labels and distinguish blockers from incomplete review.
    # preserve both a known blocker and missing evidence in diagnostics.
    raise NotImplementedError
```

For each reply, quote each material claim, record the supplied text and the approved version, then give your verdict and reason. Write tests for these outcomes.

- A supported claim followed by an unsupported promise must fail.
- A missing review must stay incomplete.
- A known failure plus missing evidence must preserve both findings.
- An unknown verdict label must never produce a pass.

**Explain aloud.** Which one change would you make to reproduce a suspected stale-source problem? What would you keep fixed?

## Lesson 5

[Review prompt testing](5_Prompt_Engineering_for_Testable_Behavior.md)

| Question | A | B | C |
|---|---|---|---|
| 1. Which instruction is easiest to test? | Be helpful | Apply the approved deadline | Sound human |
| 2. Valid JSON and an allowed decision prove what? | Those checks passed | All facts are true | Refund completed |
| 3. The policy gives no processing time. What should the bot do? | Estimate | Ask for age | Explain the gap |
| 4. Final sale with no delivery date. Ask for age? | Always | No | Only for JSON |
| 5. An unchanged score hides a new critical failure. What should you do under our rule? | Ship | Ignore it | Block |
| 6. Which inputs stay fixed in a prompt comparison? | Cases, model and policy | Prompt wording | Actual responses |

**Answers**

1. **B.** The deadline gives you a boundary and expected decisions.
2. **A.** The label can be allowed yet wrong for this case.
3. **C.** Order details cannot supply a processing-time policy.
4. **B.** RET-02 settles final-sale eligibility.
5. **C.** The new failure violates an explicit release condition.
6. **A.** Change the prompt while controlling the other inputs.

### Compare two prompt versions

Save as `case_checks.py`. Write a short prompt. Revise one instruction to clarify a specific behavior, such as when to ask about delivery age.

```python
def required_checks(case, observed):
    # return separate shape, reference, semantic, and action-check outcomes.
    # preserve incomplete evidence instead of treating it as a passed check.
    raise NotImplementedError
```

Build at least eight cases. Include days 30 and 31, a missing condition, final sale without an age, unknown processing time, a real citation used for a false claim, an invented completed action and a valid paraphrase.

1. Assign a case ID, expected decision and review criteria before writing sample responses.
2. Write responses for both prompts. Mark which checks are automatic and which require a reviewer.
3. Compare each pair and flag improvements and regressions. Define one critical rule that blocks release.
4. Remove one result to verify that the comparison reports incomplete coverage. Preserve any critical failure already found.

**Explain aloud.** If the new prompt gets more decisions right but introduces a false refund confirmation, how would you report the result?

[Back to the study guide](README.md)
