# Day 6 -- GenAI Fundamentals for SDET 3 / GenAI Quality Engineer

## Lesson 2: Tokens, Context Windows, and Truncation

### Learning objectives

By the end of this lesson, you should be able to:

- Explain why words, characters, and provider tokens are different units.
- Separate input allowance, combined context allowance, and generated-output limits.
- Calculate a toy budget, preserve mandatory passages, and verify exact-fit behavior.
- Recognize input trimming and output incompleteness as separate risks.
- Write an offline planner test and an offline completion-state test with independent expected results.

**Prerequisite:** Day 6 Lesson 1, Python dictionaries and functions.  
**Setup:** Python 3.10+ standard library. The examples use artificial counts and simulated responses. They do not implement a tokenizer, call an API, or measure a deployed model.

Save each example in a separate file in an empty practice folder. Run the command shown, then compare your result with the transcript.

------------------------------------------------------------------------

## 1. Tokens are units of the model, not units of English

Think of a luggage allowance: your bag, its contents, and the scale reading are different things. Words are the content you can read; the tokenizer is a way of representing that content; the number of tokens is the counting unit used by a model. Counting words or characters may be useful for planning a human-friendly response, but cannot establish an exact token count.

A **tokenizer** maps input into model-supported units. A visible word can occupy more than one token; text fragments, punctuation, and spaces can matter. Identical-looking sentences in different languages, different encodings, or different models need not produce the same token count. Request wrappers, message structure, tool definitions, and other material can affect processed input beyond the plain message. Some interfaces also include non-visible generated tokens in reported output usage. Check the supported counting method for the interface under test. [Understanding and counting tokens](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens) · [OpenAI API token-counting guide](https://developers.openai.com/api/docs/guides/token-counting)

### QA example: a word count is only a word count

Save as `01_not_a_tokenizer.py`.

```python
samples = ["Return window", "Return window!", "रिटर्न समय"]

for text in samples:
    words_by_spaces = len(text.split())
    chars_by_python = len(text)
    print(f"{text!r}: space-words={words_by_spaces}, code-points={chars_by_python}")
```

Run `python 01_not_a_tokenizer.py`. Exact output:

```text
'Return window': space-words=2, code-points=13
'Return window!': space-words=2, code-points=14
'रिटर्न समय': space-words=2, code-points=10
```

This is **not** tokenization. `split()` counts whitespace-separated fragments and `len()` counts Python string code points. Those counts can disagree with what a reader perceives as a character and tell you nothing exact about model tokens. The contrast deliberately uses a short Hindi phrase so you can see why fixed English conversion rules don't cover actual inputs. In a real approved test, the model's supported tokenizer or request usage is the oracle for model counts. Use deterministic placeholder counts for the unit tests in this lesson.

------------------------------------------------------------------------

## 2. Separate three different limits

For this classroom planner, assume the application has:

- An **input limit** of 1,000 toy units. This is the most input the application allows in the request fixture.
- A **combined planning allowance** of 1,200 toy units for input and a planned output reservation.
- A **planned output reservation** of 180 toy units. The app leaves this space so output isn't crowded out by extra history.

The effective input ceiling under this contract is the smaller of 1,000 and `1,200 − 180 = 1,020`, so **1,000**. If the reservation rises to 250, the combined constraint gives `1,200 − 250 = 950`, so **950**. Output reservation in this planner is not a claim about a deployed model's supported settings. In a real service, a configured maximum output may be a separate generation cap, and accounting semantics can depend on the chosen model and endpoint. Review [the conversation-state guide](https://developers.openai.com/api/docs/guides/conversation-state) for an example of how input, output, and reasoning usage can share a context window.

### Build the budget with evidence first

Our fictional Returns Desk applies the following v1 policy:

| ID | Approved passage summary |
|---|---|
| RET-01 | Unopened standard item: within 30 calendar days of delivery, inclusive. |
| RET-02 | Final sale cannot be returned. |
| RET-03 | Fees and processing time are unspecified. |
| RET-04 | Ask for missing facts only when they can change the answer. |

For a training request that requires RET-01 and RET-02, reserve room for request overhead (80), instructions (160), the active question (70), and complete passages (190 + 110). Mandatory input is `610`. Under a 1,000 effective input ceiling, 390 remain. If recent optional turns cost 220, 160, and 100, retain the first two and leave 10 unused. The newest-first rule stops at the first turn that will not fit; it deliberately keeps a contiguous recent history rather than skipping that turn in order to fit older material.

A runnable planner should report **what was kept**, not just the arithmetic total. A request that fits but loses the phrase “inclusive” could still misapply the business deadline. Retain whole approved passages with stable IDs. If the required evidence cannot fit, surface an overflow or approved fallback rather than quietly sending an incomplete policy.

------------------------------------------------------------------------

## 3. Worked lab: verify exact fit, one-over, and mandatory evidence

Save as `02_toy_budget.py`.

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
    ("one-under-required", 609, 180, ("mandatory_overflow", 609, [], None)),
    ("combined-cap", 1000, 250, ("ready", 950, base + ["msg-9"], 120)),
]
for label, input_cap, reserve, expected in cases:
    result = plan(input_cap, 1200, reserve, required, history)
    assert result == expected, label
    state, ceiling, ids, remaining = result
    print(f"{label}: {state}; cap={ceiling}; keep={','.join(ids) or '-'}; left={remaining}")
```

Run `python 02_toy_budget.py`. Exact output:

```text
normal: ready; cap=1000; keep=overhead,instructions,active_question,RET-01,RET-02,msg-8,msg-9; left=10
exact: ready; cap=610; keep=overhead,instructions,active_question,RET-01,RET-02; left=0
one-under-required: mandatory_overflow; cap=609; keep=-; left=None
combined-cap: ready; cap=950; keep=overhead,instructions,active_question,RET-01,RET-02,msg-9; left=120
```

### Understand each result

1. In the normal case, the input limit wins. Two turns fit, but the returned list displays them in chronological order after mandatory IDs.
2. In the exact-fit case, a comparison using `>=` instead of `>` would reject a valid request. This boundary is deliberate.
3. With 609 units, required data is already too large. Dropping an optional turn cannot help. The planner reports overflow with no assembled request.
4. At reservation 250, the combined allowance sets a 950 input ceiling. The newest turn fits, but the next one doesn't. The third turn at 100 would fit by itself, yet is not retained under the chosen contiguous history rule.
5. Boolean values are rejected even though Python treats booleans as integers in some contexts. This example requires actual counts.

The example returns IDs, not the serialized text. For an evidence-preservation integration check, compare the exact delivered passage content or a verified versioned representation to the expected source. Identical IDs alone would not detect a truncated clause with its original label intact.

------------------------------------------------------------------------

## 4. Input trimming and output incompleteness are different events

**Input trimming** changes what the generator could consider, possibly before generation ever starts. A window-length policy or request assembler might drop a long history entry or even a required rule. **Output incompleteness** means the consumer didn't obtain a complete deliverable: for example, a JSON object was cut off. You can observe valid-looking text and still have incomplete metadata. Conversely, a malformed object with completed metadata is a contract failure, not proof that its generation budget was reached.

On some current interfaces, including OpenAI Responses as described for reasoning models, an output budget or context limit can yield an `incomplete` status and accompanying details. Map the endpoint's documented indicators in your adapter instead of hard-coding a universal status vocabulary. [Reasoning model guide](https://developers.openai.com/api/docs/guides/reasoning)

### Worked example: never release a partial result

The `state` values below are normalized **classroom states** created by our fictional adapter. Code does not connect to or imitate the full behavior of a live provider.

Save as `03_completion_gate.py`.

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

Run `python 03_completion_gate.py`. Exact output:

```text
complete: ready_for_policy_review
partial-valid-looking: incomplete
partial-object: incomplete
malformed-finished: invalid_json
unclear: unverified
```

The parser does not run in the unverified or partial branches. This separation prevents a plausible fragment from quietly becoming a finished answer. `ready_for_policy_review` still does not mean “the answer is correct.” Check the approved policy, evidence, and follow-up behavior separately.

------------------------------------------------------------------------

## 5. Guided exercises with solutions

1. **Overhead and output arithmetic.** Combined 900, input cap 800, output reserve 180, mandatory input 520; optional newest-first turns cost 120 and 90.  
   **Solution:** Effective input ceiling is 720, leaving 200. Keep the 120-unit turn; 80 remain, so stop before the 90-unit turn.
2. **An instruction was kept but a rule was cut.** The sent passage shows “final-sale items” but omits “cannot be returned.”  
   **Solution:** Arithmetic passed, evidence preservation failed. Diagnose before changing generation parameters. Verify exact delivered content and reject a request where governing evidence cannot fit unbroken.
3. **The reply looks correct but state is partial.**  
   **Solution:** Classify it as incomplete before publication. A parsable prefix is not evidence that every required field or policy qualifier arrived.
4. **An English note and Hindi note each have two whitespace pieces.**  
   **Solution:** Nothing follows about their exact provider token counts. Use the supported tokenizer or full processed request accounting in the approved environment, and never claim that the toy script measured model tokens.

------------------------------------------------------------------------

## 6. Practical assignment: protect policy under a tighter budget

Use a new fictional planner with separate input and combined limits. Keep all required rules. Write independent expected IDs and classification for multiple cases; do not derive your expectations by calling the production candidate twice.

### Starter template

Save as `04_practice_budget.py`.

```python
REQUIRED = {"instructions": 90, "active_question": 60, "RET-01": 150}
HISTORY = [("recent", 130), ("earlier", 70)]


def plan_request(input_cap, combined_cap, output_reserve, required, history):
    # TODO: validate counts and compute the actual permitted input.
    # TODO: distinguish required overflow from exact fit.
    # TODO: preserve required evidence and explicitly report kept IDs.
    raise NotImplementedError


def classify_reply(normalized_state, raw_json):
    # TODO: distinguish partial, unverified, and malformed complete output.
    raise NotImplementedError


if __name__ == "__main__":
    print("Starter loaded: complete both TODO functions and add your tests.")
```

### Acceptance criteria

The untouched starter prints the line shown. Add ordinary, exact-fit, one-under, combined-limit, and invalid-count tests. With input cap 390, combined cap 530, and reserve 100, the effective input ceiling is 390; the 300-unit required portion fits but the 130-unit newest history turn does not. Justify whether preserving contiguous recent history is your chosen rule and enforce that choice. Include a clipped evidence fixture, a complete but malformed reply, and a partial yet valid-looking reply. Write a one-paragraph explanation of where a real token-counting check would be added and why your local fixture does not require a provider.

------------------------------------------------------------------------

## 7. Interview assessment

### Multiple-choice questions

1. What does `len(text.split())` tell you?  
   A. Provider tokens. B. Approved request size. C. Whitespace-separated pieces. D. Generated usage.
2. Input cap 800, combined 900, reserve 180. What is the effective limit in this planner?  
   A. 900. B. 800. C. 620. D. 720.
3. Mandatory material exactly fills the input ceiling. What is the verdict?  
   A. Accepted, no optional space. B. Overflow. C. Remove a policy condition. D. Add old history.
4. A correct-looking JSON candidate has a verified partial status. What should happen?  
   A. Publish it. B. Treat as incomplete. C. Treat it as an approved decision. D. Infer cost.
5. A 30-day exception went missing while including old user turns. Which failure is observed?  
   A. Only a word-count error. B. Confirmed model retraining. C. Required evidence retention failed. D. Verified valid policy advice.
6. A completed response is malformed JSON. What do you know?  
   A. The contract failed; the cause still needs investigation. B. It necessarily reached its model limit. C. It is an accepted partial. D. No error.

### Explained answer key

1. **C.** Whitespace segmentation is unrelated to exact model token accounting.
2. **D.** `min(800, 900 − 180)` is 720.
3. **A.** Exact fit preserves mandatory material; not one optional unit remains.
4. **B.** Metadata is part of assessing completeness, even if the prefix could parse.
5. **C.** The planner or serialization path failed the mandatory evidence contract.
6. **A.** A syntax error doesn't identify the underlying stop cause.

### Open interview questions

1. Explain why input count, output reservation, maximum generated output, and window size can all matter in one end-to-end test.
2. How would you prove a required rule survived retrieval, budgeting, and request assembly rather than guessing from the final answer?
3. If a syntactically incomplete response appears in production QA, what distinct evidence would distinguish an input loss, a generation stop, and an adapter problem?

## Pass checklist and quick revision

- [ ] I can calculate and explain all four worked budget outputs.
- [ ] I measured toy counts without labeling them provider tokens.
- [ ] My tests verify mandatory passage retention and classify malformed and incomplete replies separately.
- [ ] I answered at least five MCQs and can discuss the open questions.

| Topic | Remember | Test evidence |
|---|---|---|
| Tokens | Model-dependent processing units | Supported tokenizer or processed usage |
| Budget | Evaluate both input and combined rules | Boundary fixtures and effective ceiling |
| Mandatory evidence | Never remove a controlling clause to retain optional history | Exact delivered passages or trace |
| Trimming | Changes what enters the model | Requested vs. delivered context |
| Incomplete output | Can look syntactically plausible | Verified completion state and structure |

