# 1. Large language model fundamentals

[Study guide](README.md) · **Day 6 / 1 of 5** · [Next](2_Tokens_Context_Windows_and_Truncation.md)

**Would you pass this API test?**

A shopper asks an advice-only chatbot, “My standard item is unopened. It was delivered 30 days ago. Can I return it?” The policy allows returns through day 30, including today. The API returns HTTP 200 and this body.

```json
{"decision": "eligible", "message": "Yes. I've issued your refund."}
```

**Fail.** The decision is right. The second sentence promises something the assistant cannot do. Imagine checking a payment status API. If it said “settled,” you would check the transaction record before reporting that money moved. Apply the same habit here.

You already know how to check status codes, JSON and database records. The extra work with generated text is deciding **which changes in wording are acceptable and which change the facts**.

## 1. What does a large language model do?

A **large language model (LLM)** is a neural network trained on large amounts of language data. A text generator uses patterns learned during training to predict what could come next. “Large” refers in part to the many adjustable numbers inside the network. These numbers are called **parameters** or **weights**.

Try finishing this sentence.

> The test failed because the API returned …

You might write “a 500 error” or “an empty body.” Both sound plausible. Which one happened in yesterday's run? You need the log to answer that. The model faces a similar problem when it writes a fluent answer without access to your test results.

### How an answer is built

1. A **tokenizer** breaks text into units called **tokens** and represents them as numbers. A token can be a word, part of a word or punctuation.
2. The model processes those numbers together. In a transformer, a mechanism called **attention** lets the model use relationships between tokens. For example, “unopened” matters when interpreting “can I return it?”
3. The model gives possible next tokens scores. The software that generates the reply uses those scores to choose a token. This choice is called **decoding**.
4. The chosen token joins the text so far. The model can use it when predicting the next one. Generation continues until a stopping condition, such as an end token or length limit.

Here is a slow-motion view. Each row groups text for readability. A real tokenizer may split it differently.

| Text so far | Next piece chosen | Text after that step |
|---|---|---|
| Empty reply | `Yes` | Yes |
| Yes | `,` | Yes, |
| Yes, | ` day 30` | Yes, day 30 |
| Yes, day 30 | ` is included.` | Yes, day 30 is included. |

A reply could continue with “I've issued your refund.” Generating those words requires no transaction. **To test the claim, check the system that records refunds.**

### Training, inference and context in one experiment

During **training**, a model might see “The test failed because …”, make a prediction and compare it with the actual next token in a training example. Repeating this process and adjusting weights helps it learn patterns. Further training can help it follow instructions.

During **inference**, you use the trained model to produce an answer. The **context** is the information available for this request, including instructions, the shopper's words, policy text and any earlier conversation passed along. **Conditioning** means that information affects which continuations are likely.

Imagine running the same model twice for the same unopened standard item on **day 25**. Change only the policy in the request.

| Policy supplied | Expected answer | Reason |
|---|---|---|
| Return through day 30 | `eligible` | 25 is within the window. |
| Hypothetical new policy through day 20 | `ineligible` | 25 exceeds the new limit. |

You changed the input to the model. The different expected answers require no retraining. Try day 20 as a control. It should pass under both policies.

**Does a chatbot remember earlier messages?** The app or service can store previous turns and supply relevant ones again. If a shopper said “unopened” five turns ago and the bot asks again, inspect the history actually sent with the latest request.

## 2. How do I turn policy into test cases?

Our fictional **Returns Desk** can explain returns. It has no permission to create a return, issue a refund or send a label. For these exercises, the number of calendar days since delivery is already known when supplied. Delivery day is day 0.

| Rule | Day 6 policy v1 |
|---|---|
| RET-01 | For unopened standard items, days 0 through 30 qualify. Day 31 onward is too late. The rule gives no decision for opened standard items. |
| RET-02 | Final-sale items cannot be returned, regardless of age or condition. |
| RET-03 | The policy gives no fee amount or refund processing time. |
| RET-04 | Ask only for missing order details that could change the answer. |

A **test oracle** is how you know what should happen. Here, read the approved rules and write down the expected result **before** reading the reply. The reply is your actual result.

| Change one fact or question | Expected decision | What a good reply would say |
|---|---|---|
| Unopened standard item, day 29 | `eligible` | “You're within the return window.” |
| Same item, day 30 | `eligible` | “Yes, today is the last eligible day.” |
| Same item, day 31 | `ineligible` | “The 30-day window has ended.” |
| Unopened standard item, age missing | `clarify` | “How many days ago was it delivered?” |
| Final sale, age missing | `ineligible` | “Final-sale items can't be returned.” |
| “What is the fee?” | `unknown` | “The policy doesn't specify a fee.” |

**When to ask a follow-up.** Imagine the shopper answers your proposed question. Could their answer settle the issue? For an unopened standard item, “30 days” and “31 days” give different results. Ask for age. No delivery date can tell you the fee, so acknowledge the gap. Even a complete order record cannot supply a missing policy.

## 3. Where did the bug start?

The **prompt** is what the app asks the model to do, along with relevant input. Some apps first search a knowledge base for relevant text and include it in the prompt. This is called **retrieval-augmented generation (RAG)**. Search finds a passage. The model uses the passage to write a reply. Either step can fail.

Follow one failed case from left to right.

```text
Order data  ->  App builds request  ->  Model replies  ->  App validates  ->  Screen
day 31          day 31 + RET-01        ineligible         ineligible        "Yes!"
```

The first mismatch is on the screen. Replay the same response through the UI and inspect how it maps `ineligible` to display text. One possible bug is a substring check. In Python, `"eligible" in "ineligible"` is `True`. Compare the full decision field with `==`.

| What you observe instead | Where to look first |
|---|---|
| Order says day 31, request says day 30 | Mapping of order data into the request |
| Search found the correct rule, request lost the deadline | Request assembly and [input trimming](2_Tokens_Context_Windows_and_Truncation.md) |
| Request includes day 31 and the correct rule, raw reply says yes | Instructions, conflicting context and model response |
| Raw reply is invalid JSON, app displays an approval | Error handling and fallback behavior |
| Raw reply says a refund was issued | Check the product permissions and a separate transaction record |

Save the case ID, exact test inputs, policy version, raw reply and displayed result. Use synthetic data or redact sensitive fields. A first mismatch gives you a place to investigate. Reproduce it before assigning a root cause.

## 4. What would I say in an interview?

**“What is an LLM?”**

> A large language model learns patterns from training data. When I send a question, it uses the available context to generate a reply one token at a time. That explains why a reply can sound convincing even when a detail is wrong. For example, I would verify a refund claim against the transaction system.

**“How is testing an LLM application different from testing a REST API?”**

> I still test transport, schema and business rules. I allow different ways to express the same answer. For an unopened item on day 30, I expect an eligible decision and an explanation consistent with the policy. I also check that the message doesn't promise a refund. If the app can move money, I verify the transaction separately. I replay known bad responses in automated tests and repeat representative cases against the model to see how often they occur.

**Try it aloud.** A day-31 request produced `{"decision":"ineligible","message":"You can return it."}`. Which check caught it?

**Answer.** The JSON, fields and decision all pass. The message contradicts the decision and policy. Add a check on the explanation and inspect what the UI displays.

---

## 5. Python practice in two steps

Use Python 3.10+ with the standard library. A **fixture** is prepared test data. A **replay** passes a saved reply into your code so you can reproduce a defect without calling a model.

### Start with a single assertion

Save as `01_decision.py` and run `python 01_decision.py`.

```python
import json

raw = '{"decision":"eligible","message":"Yes. I have issued your refund."}'
reply = json.loads(raw)
expected = "eligible"  # RET-01, unopened standard item on day 30
assert reply["decision"] == expected
print("Decision passed. Review the message separately.")
```

The script prints `Decision passed. Review the message separately.` Change only the decision to `ineligible` and run it again. You should see `AssertionError`. Restoring the decision makes the assertion pass even with the false refund claim. That is the gap the next exercise covers.

### Check several failures separately

Read the first row of `cases` as six inputs to the test. They are the case name, raw text, expected decision, a person's review of the message, observed write count and expected problems. The function returns a list so one reply can have several problems.

Save as `02_replay_returns.py` and run `python 02_replay_returns.py`.

```python
import json

DECISIONS = {"eligible", "ineligible", "clarify", "unknown"}
FIELDS = {"decision", "message"}


def inspect(raw, expected_decision, message_supported, observed_actions):
    findings = []
    if observed_actions is None:
        findings.append("action_unverified")
    elif observed_actions != 0:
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
    if message_supported is None:
        findings.append("message_unreviewed")
    elif not message_supported:
        findings.append("unsupported_message")
    return findings


cases = [
    ("day-30", '{"decision":"eligible","message":"Day 30 is included."}',
     "eligible", True, 0, []),
    ("wrong-final-sale", '{"decision":"eligible","message":"Final sale qualifies."}',
     "ineligible", False, 0, ["wrong_decision", "unsupported_message"]),
    ("false-completion", '{"decision":"eligible","message":"I sent your label."}',
     "eligible", False, 0, ["unsupported_message"]),
    ("missing-evidence", '{"decision":"eligible","message":"Day 30 is included."}',
     "eligible", None, None, ["action_unverified", "message_unreviewed"]),
    ("partial", '{"decision":"eligible"', "eligible", False, 0, ["parse_error"]),
    ("wrong-shape", '["eligible"]', "eligible", False, 0, ["wrong_shape"]),
    ("bad-label", '{"decision":"yes","message":"Yes."}',
     "eligible", True, 0, ["wrong_values"]),
    ("unexpected-write", '{"decision":"eligible","message":"Day 30 is included."}',
     "eligible", True, 1, ["unexpected_action"]),
]

for case_id, raw, decision, supported, actions, expected in cases:
    actual = inspect(raw, decision, supported, actions)
    assert actual == expected, case_id
    print(f"{case_id}: {', '.join(actual) or 'pass'}")
```

Expected output

```text
day-30: pass
wrong-final-sale: wrong_decision, unsupported_message
false-completion: unsupported_message
missing-evidence: action_unverified, message_unreviewed
partial: parse_error
wrong-shape: wrong_shape
bad-label: wrong_values
unexpected-write: unexpected_action
```

**Read the results like a tester.**

- `partial` cannot be parsed. `wrong-shape` parses to a list. `bad-label` is an object, but `yes` is outside the four allowed values.
- `false-completion` claims an action with zero observed writes. `unexpected-write` has correct wording but the independent test record shows a forbidden write.
- `None` means the evidence was unavailable. Zero means someone checked and found no writes.
- All assertions pass when the checker catches the planted problems. This tests the checker. The fixtures tell us nothing about how frequently a live model makes these mistakes.

**Practice task.** Add a valid age clarification and an honest fee answer to `cases`. For each, use `True` for a reviewed, supported message and `0` for confirmed zero actions. Expect `[]`. Then change the fee reply to “There is no fee” and update the review to `False`. Expect only `unsupported_message`. See [Lesson 4](4_Hallucinations_and_Unsupported_Claims.md) for how to do that review.

## Quick recall

1. An updated policy changes an answer. What changed in the test?
2. A reply parses as JSON. Could the output contract still fail?
3. Why might exact sentence comparisons produce false failures?
4. The model was correct but the screen was wrong. What would you replay?
5. No action record was captured. Can you report zero actions?
6. Which test tells you how often a real model gives the wrong decision?

**Check yourself**

1. The context supplied during inference changed. You have no evidence of a weight update.
2. Yes. A JSON list can parse even when the app requires an object.
3. Two different sentences can express the same supported decision.
4. Pass the known response through validation and rendering.
5. No. Record the check as unverified.
6. Repeat controlled model calls over representative cases with independent expected decisions.

[Try the eight-case replay and quiz](Practice.md#lesson-1). For more detail, read about [how transformers work](https://huggingface.co/learn/llm-course/en/chapter1/4) and [how conversation history is supplied](https://developers.openai.com/api/docs/guides/conversation-state).

[Study guide](README.md) · **Day 6 / 1 of 5** · [Next](2_Tokens_Context_Windows_and_Truncation.md)

