# 4. MCP prompts

[Previous](3_Resources.md) · [Day 10 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Protocol_Compatibility_and_Testing.md)

## What does a successful prompt request actually return?

An MCP **prompt** is a reusable template for conversation messages. Picture a form with a language field. The host lists the form, submits values and receives prepared messages. A later step may send them to a model.

| What you observe | How to interpret it |
|---|---|
| `prompts/list` shows a required locale | Check the programmatic name and advertised arguments. |
| `prompts/get` receives hi-IN and returns messages | Verify the locale, roles, text and order. Test the default when an optional style is omitted. |
| The host asks a model to answer | Evaluate that answer separately. A correct template can still produce a bad response. |

**Try it yourself**

A response asks for additional input under a revision that supports it. Is the prompt ready to display as complete?

**Check your reasoning**

No. Keep the request in a waiting state. The host still needs the missing information before it can use a complete result.

### A sample interview answer

> I compare the published prompt arguments with the values the host sends. I check the resolved messages and their order, including defaults and missing fields. I use a separate end-to-end test for the generated answer.

---

## Worked examples

Read the list record as a form definition. Read the resolved messages as the filled form. The final example separates waiting for input from completion.

**Prerequisites:** Day 10 Lessons 1–3 and Day 1 dictionaries and exceptions.

**Setup:** Python 3.10+. All fixtures are offline dictionaries about a fictional Returns Desk. No AI model, live service, account, external file or tool call is needed. The unfinished starter is in the workbook.

## 1. What is a prompt in MCP?

The example host offers an “Explain return policy” form. The shopper supplies a locale. Verify which language and style appear in the messages returned by the server.

A resource supplies data such as written policy. A prompt supplies messages for a known interaction. A tool exposes a callable operation. A prompt can include or reference resource content depending on its returned message content types, but those roles remain distinct.

Selecting a prompt does not change an order or grant permission to take an action. Test discovery, template resolution, and how the host ultimately uses the material as separate steps. For this lab we stop at deterministic prompt retrieval and an optional display decision in the local harness.

| Observation | What you can assert | What you can't infer |
|---|---|---|
| Prompt listed | Name and advertised arguments are discoverable | Template rendered correctly |
| Prompt retrieved | Message sequence and content match the expected contract | Model used it or the policy response is correct |
| Resolved prompt displayed in UI | Right visible description/message preview | Any tool ran or a return was completed |
| Model answer observed separately | Evaluation of the final answer can begin | Built-in assurance that it is faithful or correct |

The examples inspect decoded application-level fixtures, not a live JSON-RPC implementation. The current 2026-07-28 formal spec includes request metadata and shows completed responses with `resultType: "complete"`. We include this result marker in the examples and leave request lifecycle and wire compatibility to Lesson 5.

## 2. Discover the prompt and inspect the published form

A prompt definition has a stable `name`; optional `title` and `description` can help people decide which prompt to use. The definition may advertise an array of arguments and indicate whether a field is required.

A required argument and a supported value are separate checks: locale can be present while the app doesn't support the chosen locale. Use stable name for invocation and friendly title for display.

Save as `01_prompt_discovery.py`.

```python
pages = {
    None: {"resultType": "complete", "nextCursor": "second-batch",
           "prompts": [{
               "name": "explain_return_policy",
               "title": "Explain return policy",
               "arguments": [{"name": "locale", "required": True},
                             {"name": "style", "required": False}],
           }]},
    "second-batch": {"resultType": "complete",
                     "prompts": [{"name": "describe_return_steps"}]},
}

def discover(fetch):
    cursor = None
    used_tokens = set()
    by_name = {}
    while True:
        assert cursor not in used_tokens, "repeated cursor"
        used_tokens.add(cursor)
        page = fetch(cursor)
        assert page["resultType"] == "complete"
        for prompt in page["prompts"]:
            name = prompt["name"]
            assert name not in by_name, f"duplicate name: {name}"
            by_name[name] = prompt
        if "nextCursor" not in page:
            return by_name
        cursor = page["nextCursor"]

found = discover(pages.__getitem__)
assert set(found) == {"explain_return_policy", "describe_return_steps"}
schema = found["explain_return_policy"]["arguments"]
assert schema == [
    {"name": "locale", "required": True},
    {"name": "style", "required": False},
]
print("two prompts discovered; locale is required for explain_return_policy")
```

Run `python 01_prompt_discovery.py`. Expected:

```text
two prompts discovered; locale is required for explain_return_policy
```

### Understand each line

- The dictionary acts as two pages of a local catalog. `None` is the fake's first-page key, not a demand to send a null cursor.
- The next token is opaque. Keep the exact token and fail this harness on a repeated token rather than spinning.
- Index by prompt name, but detect duplicate names before dictionary assignment can overwrite evidence. Comparing a set only after discarding duplicates could give a false pass.
- Compare the required arguments using a known local contract. Merely checking that an `arguments` field exists would miss a mistakenly optional locale.
- The other prompt omits `arguments` because this toy app doesn't require any. A consumer shouldn't assume every prompt must advertise arguments.

### Pause and predict

An editor changes the title from “Explain return policy” to “Read about returns.” What should fail? A display-copy test may fail if wording is part of its contract. A resolver using the unchanged `explain_return_policy` name should keep working. The desired behavior reveals whether your consumer coupled invocation to presentation.

## 3. Get a prompt and verify the actual messages

`prompts/get` identifies the prompt by name and can include arguments. A successful resolution returns ordered `messages`. An MCP prompt message role can be `user` or `assistant`. Don't invent a generic “system” role for these returned messages.

Content can be more than text in the general spec; our Returns Desk template specifically promises only text. Compare the message order when it matters: swapping a user's request and a prepared assistant acknowledgment may produce a different conversation even if the words are all present.

Save as `02_prompt_resolution.py`. This resolver is not a protocol server. It enforces the toy product's localized variants, and it uses normal Python exceptions as local failure signals.

```python
def resolve(name, arguments):
    if name != "explain_return_policy":
        raise KeyError("unknown prompt")
    if "locale" not in arguments:
        raise ValueError("locale required")
    locale = arguments["locale"]
    if locale not in {"en-IN", "hi-IN"}:
        raise ValueError("unsupported locale")
    style = arguments.get("style", "brief")
    if style not in {"brief", "steps"}:
        raise ValueError("unsupported style")
    return {
        "resultType": "complete",
        "messages": [
            {"role": "user", "content": {"type": "text",
             "text": f"Explain the fictional returns policy for {locale}; style={style}."}},
            {"role": "assistant", "content": {"type": "text",
             "text": "I will use the approved policy revision r3."}},
        ],
    }

result = resolve("explain_return_policy", {"locale": "hi-IN"})
assert result["resultType"] == "complete"
messages = result["messages"]
assert [m["role"] for m in messages] == ["user", "assistant"]
assert [m["content"]["type"] for m in messages] == ["text", "text"]
assert messages[0]["content"]["text"] == (
    "Explain the fictional returns policy for hi-IN; style=brief."
)
assert messages[1]["content"]["text"] == "I will use the approved policy revision r3."
print("hi-IN: user then assistant; default style=brief")

steps = resolve("explain_return_policy", {"locale": "en-IN", "style": "steps"})
assert steps["messages"][0]["content"]["text"].endswith("style=steps.")
print("en-IN: override style=steps")

try:
    resolve("explain_return_policy", {})
except ValueError as error:
    assert str(error) == "locale required"
    print(error)
else:
    raise AssertionError("missing locale must fail")
```

Run `python 02_prompt_resolution.py`. Expected:

```text
hi-IN: user then assistant; default style=brief
en-IN: override style=steps
locale required
```

### Understand each line

1. Check stable prompt name before using arguments. Unknown prompt handling is distinct from invalid values for a prompt that does exist.
2. `locale` must be present and belong to the fictional app's supported set. A present empty string is not equivalent to a supported locale. The optional style defaults only when omitted.
3. The shape verification checks count implicitly through the full role/type lists. It detects a missing message, extra message or swapped roles.
4. The returned assistant text is a prepared message, not evidence a model read r3 or that any policy facts were checked. Verifying model use of r3 belongs in a different test.
5. Message values are checked against literals originating from the specification of the fixture. An assertion that rebuilds the same output with the same production formatter can mirror the same bug.

When you test discovery and retrieval together, make the metadata agree with the resolver. The optional style argument in Example 1 is exercised with its default and an explicit override here. If metadata marked it required, a well-behaved UI might block a valid request; if the resolver ignored it, the UI might offer a setting that the result never respects.

## 4. Distinguish complete results from “needs more information”

In 2026-07-28, a server may return an input-required result for `prompts/get` rather than resolved messages. Do not treat “needs more information” as successful retrieval, blank template output, or an absent prompt.

The client should follow the documented multi-round contract where applicable and verify a completed result only after input is provided. This lesson tests a scoped status classification using only decoded synthetic fixture statuses. It does not simulate a real requester, transport continuation or elicitation.

Save as `03_prompt_result_states.py`.

```python
def preview_state(result):
    kind = result.get("resultType")
    if kind == "input_required":
        return "waiting-for-input"
    if kind != "complete":
        return "unverified-result"
    messages = result.get("messages", [])
    if not messages:
        return "missing-messages"  # this particular template promises a preview
    return "ready-to-preview"

samples = [
    {"resultType": "input_required"},
    {"resultType": "complete", "messages": []},
    {"resultType": "complete", "messages": [
        {"role": "user", "content": {"type": "text", "text": "Describe a return."}}
    ]},
    {},
]
observed = [preview_state(item) for item in samples]
assert observed == [
    "waiting-for-input", "missing-messages", "ready-to-preview", "unverified-result",
]
for state in observed:
    print(state)
```

Run `python 03_prompt_result_states.py`. Expected:

```text
waiting-for-input
missing-messages
ready-to-preview
unverified-result
```

### Why these states matter

The first sample is intentionally abbreviated: a full spec-valid input-required envelope has other fields and is not reproduced here. The classification confirms it should never show “ready.” The second sample is a failed preview of this particular nonempty template; it does not establish a universal lower bound on message count.

The third sample is ready for inspection by this harness, not “a customer has received the correct answer.” The final unmarked object is rejected by this strict modern fixture check; legacy compatibility belongs in a version-aware parser, not inferred from this small branch.

### What about list changes and caching?

The `2026-07-28` revision supports pagination and caching for `prompts/list`. When supported and subscribed, list changes arrive through `subscriptions/listen`. The `2025-11-25` revision has its own notification rules.

After a change event, check two things. Did the host refresh the catalog? Did it display the newly resolved messages? Either step can leave old text on screen.

### Pause and predict

The UI catalogs the new prompt name after refresh, but resolving it returns the old locale. Which layer needs attention? Discovery passed; inspect arguments, cache behavior, and resolved messages separately. Don't edit the presenter simply because the visible copy is wrong.

## Quick revision sheet

| Concept | Remember |
|---|---|
| List | Stable names and advertised argument metadata |
| Get | Resolve a named template with normalized, valid inputs |
| PromptMessage | Ordered user/assistant roles with documented content types |
| Required value | Present is not necessarily valid |
| Input required | A pending prerequisite, not a complete preview |
| List changed | Verify fresh catalog evidence under the actual revision |

References: [Prompts, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) · [Prompts, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/prompts).

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_Resources.md) · [Day 10 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Protocol_Compatibility_and_Testing.md)
