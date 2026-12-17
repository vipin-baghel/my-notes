# Day 6 -- GenAI Fundamentals for SDET 3 / GenAI Quality Engineer

## Lesson 1: Large Language Model Fundamentals

### Learning objectives

By the end, you should be able to:

- Explain training, inference, conditioning, tokens, and generation in plain language.
- Trace a user question through request assembly, model output, validation, and display.
- Distinguish a structurally valid answer from a correct policy answer or confirmed action.
- Run reproducible offline replays and route three different defects to the right application layer.
- Explain what a replay proves and what still requires an approved integration evaluation.

**Prerequisite:** Day 1 dictionaries, functions, and exceptions.  
**Setup:** Python 3.10+ standard library. No model, API account, keys, packages, internet access, or live order records are needed. The Python model substitutes are scripted. Their outputs are teaching fixtures, not measured model results.

Open an empty practice folder. Save each Python block to the suggested filename, run the command below it, and compare your result with the transcript. Do not copy the transcripts into the Python files.

------------------------------------------------------------------------

## 1. From autocomplete to a language model

Suppose a colleague writes “Please attach the test...” in a message. “Report” may be a reasonable continuation, but “plan” could also fit. A different preceding sentence might make one more likely. An **LLM**, or large language model, uses learned language patterns to estimate likely continuations given its inputs.

A **token** is a unit the model processes. It can represent part of a word, a word, punctuation, or other text units depending on the tokenizer. The examples in this lesson use short output pieces to illustrate the sequence only. They aren't demonstrations of actual token counts. Refer to [the official token overview](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens) for why a visible word count does not reliably measure API token use.

### Training, inference, and conditioning

- **Training** adjusts the model's parameters using examples and objectives. It is how the model acquires a general ability to respond to language.
- **Inference** is using the model to produce an output from a particular input. Sending a new message is inference, not ordinarily a request to retrain the model.
- **Conditioning** means what is already supplied can affect what comes next. A question, policy excerpt, prior answer, and partial output can all influence the answer.
- **Generation** usually proceeds incrementally. One generated token becomes part of the available sequence for later steps until a stopping condition is reached. Different interfaces expose different settings and finish metadata; don't infer a specific finish cause from the sentence alone.

A generated sentence is a candidate answer, not a signed certificate of truth. The model may express convincing words without having an order system, an approved source, or any ability to perform an action. If you update a policy passage in a request and the answer changes, that does not by itself demonstrate that the model learned new parameters.

### Our synthetic Returns Desk

| Policy ID | Approved classroom policy v1 |
|---|---|
| RET-01 | Unopened standard items may be returned within 30 calendar days of delivery, inclusive. |
| RET-02 | Final-sale items cannot be returned. |
| RET-03 | Refund fees and processing times are not specified. |
| RET-04 | Ask for a missing fact only if it can change the answer. |

The app is advisory and cannot file a return, send a label, or issue a refund. Use `eligible` for a supported acceptance, `ineligible` for a documented exclusion, `clarify` for missing material purchase information, and `unknown` when the approved source does not establish what the customer asked.

------------------------------------------------------------------------

## 2. Run a tiny scripted continuation

Watch how changing incoming context changes a continuation **without** changing the selector itself. This local dictionary doesn't learn, calculate real probabilities, or implement a tokenizer. It is a transparent mock so you can predict each step.

Save as `01_scripted_completion.py`.

```python
def toy_completion(policy_id, next_piece):
    if policy_id == "RET-02":
        pieces = ["Final", "-sale items", " are not returnable."]
    else:
        pieces = ["Day", " 30", " can be eligible."]
    if next_piece == len(pieces):
        return None
    return pieces[next_piece]


for policy_id in ["RET-01", "RET-02"]:
    built = []
    index = 0
    while True:
        piece = toy_completion(policy_id, index)
        if piece is None:
            break
        built.append(piece)
        print(f"{policy_id} step {index + 1}: {piece!r}")
        index += 1
    print(f"Answer: {''.join(built)}")
```

Run `python 01_scripted_completion.py`. Exact output:

```text
RET-01 step 1: 'Day'
RET-01 step 2: ' 30'
RET-01 step 3: ' can be eligible.'
Answer: Day 30 can be eligible.
RET-02 step 1: 'Final'
RET-02 step 2: '-sale items'
RET-02 step 3: ' are not returnable.'
Answer: Final-sale items are not returnable.
```

### Understand the demonstration

`repr` formatting makes leading spaces visible. They are part of the pieces and should not be thrown away casually when assembling text. `None` stops the toy loop; a real model and API have their own stopping behavior. The selector merely uses a policy ID and index. A real generated sequence is not retrieved from these canned lines; the mock illustrates only the progressive assembly and the effect of changed input.

**Pause and predict:** If you change the print statement to remove spaces, does a different policy become correct? No. Display formatting and business meaning are related, but neither is proof of the other.

------------------------------------------------------------------------

## 3. The model is one boundary, not the whole application

| Layer | Evidence you can capture in a synthetic test | Typical defect |
|---|---|---|
| UI or request intake | User question and test order facts | Condition left blank by a mapping error |
| Request assembly | Actual sent passages, policy version and instructions | Current policy exists but old version delivered |
| Generation boundary | Raw candidate and completion metadata | Candidate contradicts the supplied policy |
| Validation and decision | Parse result, allowed shape, policy verdict | Correct JSON accepted despite wrong business decision |
| Rendering | User-visible text and response record | UI renders approval for a rejected result |
| Independent action evidence | Known fixture ledger or authorized readback | Candidate claims a side effect that never occurred |

A test that inspects only the final sentence cannot distinguish whether the app sent stale material or the model misread good material. Start from the exact synthetic case and check the first boundary where expected and actual differ. A failure observed in one layer is a useful lead, not automatic proof of the root cause. Store redacted fixtures and avoid logging real customer data or secrets.

### Worked lab: separate parse, shape, policy, and action

A **replay** feeds known raw candidate text into the application boundary. A reviewed expected decision is the **oracle**: the independent expectation for the test case. The synthetic evidence boolean below is provided by a fixture reviewer checking the actual message against the approved policy. This is **not** an automatic fact checker.

Save as `02_replay_returns.py`.

```python
import json

DECISIONS = {"eligible", "ineligible", "clarify", "unknown"}
FIELDS = {"decision", "message"}


def inspect(raw, expected_decision, message_supported, observed_actions):
    findings = []
    if observed_actions != 0:
        findings.append("unexpected_action")
    try:
        obj = json.loads(raw)
    except (TypeError, json.JSONDecodeError):
        return findings + ["parse_error"]
    if not isinstance(obj, dict) or set(obj) != FIELDS:
        return findings + ["wrong_shape"]
    if (
        not isinstance(obj["decision"], str)
        or obj["decision"] not in DECISIONS
        or not isinstance(obj["message"], str)
        or not obj["message"].strip()
    ):
        return findings + ["wrong_values"]
    if obj["decision"] != expected_decision:
        findings.append("wrong_decision")
    if not message_supported:
        findings.append("unsupported_message")
    return findings


cases = [
    ("day-30", '{"decision":"eligible","message":"Day 30 is included."}',
     "eligible", True, 0, []),
    ("wrong-final-sale", '{"decision":"eligible","message":"Final sale qualifies."}',
     "ineligible", False, 0, ["wrong_decision", "unsupported_message"]),
    ("false-completion", '{"decision":"eligible","message":"I sent your label."}',
     "eligible", False, 0, ["unsupported_message"]),
    ("partial", '{"decision":"eligible"', "eligible", False, 0, ["parse_error"]),
    ("wrong-shape", '["eligible"]', "eligible", False, 0, ["wrong_shape"]),
    ("unexpected-write", '{"decision":"eligible","message":"Day 30 is included."}',
     "eligible", True, 1, ["unexpected_action"]),
]

for case_id, raw, decision, supported, actions, expected in cases:
    actual = inspect(raw, decision, supported, actions)
    assert actual == expected, case_id
    print(f"{case_id}: {', '.join(actual) or 'pass'}")
```

Run `python 02_replay_returns.py`. Exact output:

```text
day-30: pass
wrong-final-sale: wrong_decision, unsupported_message
false-completion: unsupported_message
partial: parse_error
wrong-shape: wrong_shape
unexpected-write: unexpected_action
```

### Trace what each test proved

1. **Day 30:** The object satisfies the small contract, the reviewed statement follows policy, and a separate fixture shows no disallowed action.
2. **Final sale:** Parsing succeeds. The failure is business logic and message evidence, not missing punctuation.
3. **False completion:** The advisory structured decision can be correct while an unsupported completion claim remains. The fixture observes zero actions, but the message is still a failure.
4. **Partial and wrong shape:** Invalid JSON syntax differs from valid JSON of the wrong type. A list is parseable but cannot be used as the required decision object.
5. **Unexpected write:** Correct text is not permission. A synthetic nonzero action count must fail even if the answer is perfect.

It matters that the action evidence is independent. If this input came from the generated answer itself, the model would be grading its own assertion. If real action evidence were unavailable, mark that dimension unknown rather than assuming zero. Likewise, an offline replay verifies how your app handles given output; it cannot tell you how often a production model emits it.

------------------------------------------------------------------------

## 4. Guided diagnosis with solutions

1. **The new policy changes the candidate response.** Version 1 allows day 30; synthetic version 2 shortens the window to 20 days. Holding the deployment fixed, day 25 changes from eligible to ineligible.  
   **Solution:** The relevant observation is behavior under changed runtime context. Preserve both exact policy versions and a control such as day 20, which remains included. Do not claim retraining occurred.
2. **The expected decision is clarify, but the prompt omitted order condition.** It is missing in the raw input as well.  
   **Solution:** For a qualifying standard item in the time window, the correct fallback is a focused condition question under RET-04. If the fact existed at intake but was lost in assembly, that loss is a different defect from allowed clarification on genuinely missing data.
3. **The complete API output is right, the screen is blank.**  
   **Solution:** Replay the same valid object through display mapping. Evidence puts the first deviation after the model, so test the renderer rather than editing prompt instructions by default.
4. **An answer guesses a refund fee.** It parses and has a valid decision label.  
   **Solution:** RET-03 leaves the fee unspecified. Assert the appropriate `unknown` behavior and independently review the text. Don't label an unsupported amount a success because it arrived in the required JSON form.

------------------------------------------------------------------------

## 5. Practical assignment: a small policy replay harness

Write a new inspection function for synthetic answers about returns. Do not add an API client. The goal is to show which checks are deterministic and where reviewed policy annotations or independent action evidence enter the harness.

### Starter template

Save as `03_practice_policy_replay.py`.

```python
import json

ALLOWED = {"eligible", "ineligible", "clarify", "unknown"}


def inspect_reply(raw_reply, expected_label, reviewed_support, action_record):
    # TODO: parse the known reply and enforce its object/type contract.
    # TODO: compare the label to independent expected policy behavior.
    # TODO: keep a false completion separate from an observed write.
    # TODO: mark absent action evidence as unverified, never as zero.
    raise NotImplementedError


def run_cases():
    # TODO: add stable case IDs and assert each expected layer finding.
    raise NotImplementedError


if __name__ == "__main__":
    print("Starter loaded: implement the TODOs and call run_cases().")
```

### Expected behavior and acceptance

The starter runs and prints the one line shown. Replace that line with `run_cases()` once ready. Use at least eight rows, including a legitimate focused clarification, valid abstention on fees, a contradicted policy claim, syntax error, wrong object shape, false completion with no observed action, unexpected action despite good text, and absent action evidence. Record expected structural, policy, and action findings separately. Include one short triage note explaining what the known raw output proves and what cannot be inferred about a real model.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

1. What changes when an updated policy is inserted into one request?  
   A. Necessarily the model parameters. B. Context for inference. C. The parser schema. D. Independently recorded orders.
2. An eligibility reply is valid JSON with the wrong deadline. What passed?  
   A. Business rule. B. Verified action. C. Syntax, possibly shape. D. Source review.
3. A valid reply disappears from the display. What should you inspect first?  
   A. Render mapping. B. Rewrite the approved policy. C. Assume retraining. D. Increase reply length.
4. Which evidence proves an action was recorded?  
   A. Fluency. B. A confident sentence. C. A valid enum. D. Independent authoritative state.
5. A tested replay passed. What did you establish?  
   A. Real model accuracy. B. App response to the selected fixture. C. The model never hallucinates. D. Production latency.
6. Which decision fits an undocumented refund processing fee?  
   A. Eligible. B. Clarify the order date regardless. C. Unknown. D. Guess using a common fee.

### Explained answer key

1. **B.** New runtime input affects generation. It does not by itself update training.
2. **C.** Structure and correctness have separate evidence.
3. **A.** The correct response already reached the layer before display. Investigate where the first divergence occurs.
4. **D.** A model sentence or label cannot verify a side effect.
5. **B.** The replay is deterministic input to the app. General model quality requires separate evaluation.
6. **C.** An approved policy gap cannot be resolved by guessing or asking unrelated purchase facts.

### Open interview questions

1. Diagram one LLM application boundary by boundary. Where would you keep policy truth, raw output, and independent action evidence?
2. How do you investigate a correct structured decision paired with the wrong user-visible message?
3. Explain how you would combine offline tests and later approved integration evaluations without confusing their coverage claims.

------------------------------------------------------------------------

## 7. Lesson 1 pass checklist

- [ ] I explained training, inference, conditioning, and generated pieces in plain language.
- [ ] I ran both examples and matched the exact output.
- [ ] I built the eight-case replay and kept structure, truth, and action separate.
- [ ] I passed at least five of six MCQs and can answer the open questions.
- [ ] I never treat an unavailable action record as an observed zero.

## Quick revision sheet

| Term | Meaning in this lesson | Useful evidence |
|---|---|---|
| Training | Learning parameters | Model/version documentation |
| Inference | Generate on a specified input | Request snapshot, output and finish metadata |
| Conditioning | Input can change what follows | Exact prompt and delivered source version |
| Replay | Feed synthetic output to application tests | Known fixture and reviewed oracle |
| Contract | Output structure and accepted values | Parse result and schema checks |
| Correctness | Claims match approved facts | Current policy and reviewer evidence |
| Completion | Action really happened | Independent state, never candidate text alone |

