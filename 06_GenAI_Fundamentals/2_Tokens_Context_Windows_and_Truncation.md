# 2. Tokens, context windows and truncation

[Previous](1_Large_Language_Model_Fundamentals.md) · **Day 6 / 2 of 5** · [Next](3_Temperature_and_Nondeterminism.md)

**Why does the chatbot get a return right in a short chat and wrong in a long one?**

In both chats, a shopper asks, “Can I return my final-sale item?” The rule says final-sale items cannot be returned. The short chat gets a correct denial. The long chat gets “Yes, within 30 days.”

Before changing the prompt, compare the two requests **as sent to the model**. Suppose the long request contains pages of old messages but has lost the final-sale rule. You have found a testable difference. Now replay with the rule restored and check the answer again.

## 1. What actually takes up space?

A **token** is a unit the model processes. The **tokenizer** converts text into these units. Think about testing an API that limits request size in bytes. Counting words cannot tell you whether the payload fits. For a language model, you need the token count for the model and request format you use.

| Term | In this example | What to verify |
|---|---|---|
| Input | Instructions, policy passages, previous messages, current question and request formatting | What reached the model? |
| Output | What the model generates | Did the full reply arrive? |
| Context window | The amount the model can work with in one request | How does this model count input and generation? |
| Truncation | Some content gets cut off | Which content went missing, and when? |

A chat application can store an entire conversation while sending only its last few turns. A **turn** here means one exchange between the shopper and the assistant. A stored message may be absent from the current model input.

### Why counting words fails

`Return window` and `Return window!` each have two whitespace-separated words. Adding punctuation may change tokenization. Even the same phrase can have different counts under different tokenizers. You cannot work out the exact count from the number of words.

For a real integration, use the supported tokenizer or request counting method. Include message formatting, tool definitions and other inputs. Some services also count generated tokens that never appear on screen. See the [token counting guide](https://developers.openai.com/api/docs/guides/token-counting) and [context window example](https://developers.openai.com/api/docs/guides/conversation-state).

## 2. Work out a budget by hand

Suppose our app has a **combined allowance of 1,200** units for the request and its reply. It also limits input to **1,000**. These are invented numbers for practicing boundary tests. No tokenizer is needed.

The app **reserves** 180 for the answer. This is space we choose to leave free. A separate **maximum output** setting can limit actual generation. Reserving 180 does not force a response to use 180 units.

```text
Combined allowance                       1,200
Less space reserved for the answer        -180
Space left for input                     1,020
App's own input limit                    1,000
Usable input = smaller of the two        1,000
```

Why take the smaller number? A 1,010-unit request would fit the combined allowance with room for the answer. It would still violate the app's input limit.

### Which information would you keep?

The planner protects both required rules. RET-01 covers the 30-day window for unopened standard items. RET-02 excludes final sale. Old messages are optional **in this example**. If an earlier turn contains the only copy of an important order fact, preserve that fact before trimming history.

| Add this to the request | Cost | Space left | Decision |
|---|---:|---:|---|
| Start | 0 | 1,000 | |
| Request formatting | 80 | 920 | Required |
| Instructions | 160 | 760 | Required |
| Current question | 70 | 690 | Required |
| RET-01 | 190 | 500 | Keep the whole rule |
| RET-02 | 110 | 390 | Keep the whole rule |
| Newest turn, msg-9 | 220 | 170 | Keep |
| Next turn, msg-8 | 160 | 10 | Keep |
| Oldest turn, msg-7 | 100 | 10 | Skip because only 10 remain |

The required part costs **610**. Our app selects the most recent turns first and stops at the first turn that will not fit. It then orders the selected turns from oldest to newest so the conversation makes sense. Other products may summarize history or reject oversized requests.

### Turn that calculation into boundary tests

| Input limit | Output reserve | Usable input | Expected result |
|---:|---:|---:|---|
| 609 | 180 | 609 | Reject before sending. Required content is one unit too large. |
| 610 | 180 | 610 | Exact fit. No history. |
| 611 | 180 | 611 | Accept. One unused unit cannot fit a turn. |
| 1,000 | 180 | 1,000 | Keep msg-8 and msg-9. Ten units remain. |
| 1,000 | 250 | 950 | Keep only msg-9. There are 120 units left. |

**Why skip msg-7 in the last row?** It costs only 100, but msg-8 costs 160. Skipping the middle of a conversation could leave an answer without its question. Our chosen rule stops at msg-8.

## 3. Was the input cut or was the reply cut?

| Observation | What you can conclude | Next check |
|---|---|---|
| Search returned RET-02, but the sent text lost “cannot be returned” | Input lost a critical clause | Compare the exact passage before and after assembly. An ID alone can survive clipping. |
| The full rule was sent. Generation reports a length limit and JSON ends at `{"decision":` | The generated answer is incomplete | Inspect the output limit and the reported stop reason. |
| The service reports completion but the raw body is malformed | The output failed the contract | Inspect the raw response and parser before blaming the length limit. |
| The service returned complete JSON but the browser shows half the sentence | Content was lost later | Compare the received stream, app response and UI. |
| A response parses but the service marks it partial | The app cannot rely on a complete answer | Withhold it and use the product's fallback. |

A provider may use its own status names. The code below translates them into simple local states. Check [one example of incomplete responses](https://developers.openai.com/api/docs/guides/reasoning) before mapping a real service.

## 4. Interview practice

**“How would you test a long conversation?”**

> I'd put an important fact near the beginning, then add optional turns until the request crosses the limit. I'd test just below, at and just above that limit. I'd compare the rule and order facts actually sent with the originals. Then I'd check the completion status, parse the reply and verify the business decision. If the rule can't fit, I'd expect the app to follow its defined fallback.

**Try it.** A combined allowance of 900, input limit of 800 and reserve of 180 leave how much room? The required content costs 520. The two newest turns cost 120 and 90.

**Answer.** `min(800, 900 - 180) = 720`. After the required 520, you have 200. The first turn leaves 80. The second needs 90, so stop.

---

## 5. Python practice

The examples run independently with Python 3.10+. Predict each output before running it.

### Test the planner

`mandatory` maps required content to cost. `newest_first` contains pairs of turn ID and cost. The result contains a status, usable limit, kept IDs and unused space.

Save as `02_toy_budget.py` and run `python 02_toy_budget.py`.

```python
def plan(input_limit, combined_limit, output_reserve, mandatory, newest_first):
    counts = [input_limit, combined_limit, output_reserve]
    counts += list(mandatory.values())
    counts += [cost for _, cost in newest_first]
    if any(type(n) is not int or n < 0 for n in counts):
        raise ValueError("counts must be nonnegative integers")
    ceiling = min(input_limit, combined_limit - output_reserve)
    used = sum(mandatory.values())
    if used > ceiling:
        return "mandatory_overflow", ceiling, [], None

    kept = []
    for label, cost in newest_first:
        if used + cost > ceiling:
            break
        kept.append(label)
        used += cost
    return "ready", ceiling, list(mandatory) + list(reversed(kept)), ceiling - used


required = {
    "overhead": 80, "instructions": 160, "active_question": 70,
    "RET-01": 190, "RET-02": 110,
}
history = [("msg-9", 220), ("msg-8", 160), ("msg-7", 100)]
base = ["overhead", "instructions", "active_question", "RET-01", "RET-02"]

cases = [
    ("normal", 1000, 180, ("ready", 1000, base + ["msg-8", "msg-9"], 10)),
    ("exact", 610, 180, ("ready", 610, base, 0)),
    ("one-above", 611, 180, ("ready", 611, base, 1)),
    ("one-under-required", 609, 180, ("mandatory_overflow", 609, [], None)),
    ("combined-cap", 1000, 250, ("ready", 950, base + ["msg-9"], 120)),
]
for label, input_cap, reserve, expected in cases:
    result = plan(input_cap, 1200, reserve, required, history)
    assert result == expected, label
    state, ceiling, ids, remaining = result
    print(f"{label}: {state}; cap={ceiling}; keep={','.join(ids) or '-'}; left={remaining}")
```

Expected output

```text
normal: ready; cap=1000; keep=overhead,instructions,active_question,RET-01,RET-02,msg-8,msg-9; left=10
exact: ready; cap=610; keep=overhead,instructions,active_question,RET-01,RET-02; left=0
one-above: ready; cap=611; keep=overhead,instructions,active_question,RET-01,RET-02; left=1
one-under-required: mandatory_overflow; cap=609; keep=-; left=None
combined-cap: ready; cap=950; keep=overhead,instructions,active_question,RET-01,RET-02,msg-9; left=120
```

**Find the bug yourself.** Change `if used > ceiling` to `if used >= ceiling`. Run again. The `exact` test fails because the new condition rejects a valid fit. Restore `>`. The ID list checks selection. A separate integration test should compare the full text sent for each selected ID.

### Decide whether the reply is ready to check

For this small exercise we check only completion and the `decision` field. The full application also checks the explanation. `done` means the adapter observed completion, `partial` means it observed an incomplete result, and `None` means the information was unavailable.

Save as `03_completion_gate.py` and run `python 03_completion_gate.py`.

```python
import json

DECISIONS = {"eligible", "ineligible", "clarify", "unknown"}


def gate(state, raw):
    if state == "partial":
        return "incomplete"
    if state != "done":
        return "unverified"
    try:
        result = json.loads(raw)
    except (TypeError, json.JSONDecodeError):
        return "invalid_json"
    if not isinstance(result, dict):
        return "wrong_shape"
    decision = result.get("decision")
    if not isinstance(decision, str) or decision not in DECISIONS:
        return "wrong_shape"
    return "ready_for_policy_review"


cases = [
    ("complete", "done", '{"decision":"eligible"}', "ready_for_policy_review"),
    ("partial-valid-looking", "partial", '{"decision":"eligible"}', "incomplete"),
    ("partial-object", "partial", '{"decision":', "incomplete"),
    ("malformed-finished", "done", '{"decision":', "invalid_json"),
    ("unclear", None, '{"decision":"eligible"}', "unverified"),
]
for label, state, raw, expected in cases:
    result = gate(state, raw)
    assert result == expected, label
    print(f"{label}: {result}")
```

Expected output

```text
complete: ready_for_policy_review
partial-valid-looking: incomplete
partial-object: incomplete
malformed-finished: invalid_json
unclear: unverified
```

Compare `partial-object` with `malformed-finished`. The raw text is identical. The completion information changes the diagnosis. A result of `ready_for_policy_review` still needs the business checks from [Lesson 1](1_Large_Language_Model_Fundamentals.md).

### Optional exercise on word counts

Save as `01_not_a_tokenizer.py` and run `python 01_not_a_tokenizer.py`.

```python
samples = ["Return window", "Return window!", "रिटर्न समय"]

for text in samples:
    words_by_spaces = len(text.split())
    chars_by_python = len(text)
    print(f"{text!r}: space-words={words_by_spaces}, code-points={chars_by_python}")
```

Expected output

```text
'Return window': space-words=2, code-points=13
'Return window!': space-words=2, code-points=14
'रिटर्न समय': space-words=2, code-points=10
```

`split()` counts whitespace-separated pieces and `len()` counts Unicode code points. Neither function used a model tokenizer. Use UTF-8 for the Hindi example.

## Quick recall

- **What sets the input limit here?** The smaller of the app limit and combined allowance minus the reserve.
- **Can a request fit and still be wrong?** Yes. The app might have removed a decisive word such as “cannot.”
- **Does malformed JSON prove truncation?** No. Check the completion details and the raw data at each step.

[Try the budget and response exercises](Practice.md#lesson-2).

[Previous](1_Large_Language_Model_Fundamentals.md) · **Day 6 / 2 of 5** · [Next](3_Temperature_and_Nondeterminism.md)

