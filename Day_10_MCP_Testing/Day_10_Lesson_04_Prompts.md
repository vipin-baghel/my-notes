# Day 10 -- MCP Testing for SDET 3 / GenAI Quality Engineer

## Lesson 4: MCP Prompts

### Learning objectives

- Explain how a published MCP prompt differs from a resource, a tool and a generated answer.
- Discover prompts by stable names and read their documented arguments.
- Verify resolved message order, roles and content against an independent toy contract.
- Test required, optional and unsupported argument cases without invoking an LLM.
- Separate an unresolved prompt from retrieval success and actual application behavior.
- Use the exact protocol revision when testing list changes and result metadata.

**Prerequisites:** Day 10 Lessons 1–3 and Day 1 dictionaries and exceptions.  
**Setup:** Python 3.10+. All fixtures are offline dictionaries about a fictional Returns Desk. No AI model, live service, account, external file or tool call is needed. Only the starter templates intentionally raise `NotImplementedError`.

------------------------------------------------------------------------

## 1. What is a prompt in MCP?

An MCP prompt is a server-provided, reusable template for conversation messages. Imagine the Returns Desk UI offering a “Explain return policy” option. The client lists available prompts, displays a human-friendly heading and collects documented inputs like locale. Retrieving the named prompt returns message material such as a user request and possibly a prepared assistant message. That material is not the eventual model-generated answer, and retrieval itself doesn't complete a return.

A resource supplies data such as written policy. A prompt supplies messages for a known interaction. A tool exposes a callable operation. A prompt can include or reference resource content depending on its returned message content types, but those roles remain distinct. Selecting a prompt does not change an order or grant permission to take an action. Test discovery, template resolution, and how the host ultimately uses the material as separate steps. For this lab we stop at deterministic prompt retrieval and an optional display decision in the local harness.

| Observation | What you can assert | What you can't infer |
|---|---|---|
| Prompt listed | Name and advertised arguments are discoverable | Template rendered correctly |
| Prompt retrieved | Message sequence and content match the expected contract | Model used it or the policy response is correct |
| Resolved prompt displayed in UI | Right visible description/message preview | Any tool ran or a return was completed |
| Model answer observed separately | Evaluation of the final answer can begin | Built-in assurance that it is faithful or correct |

The examples inspect decoded application-level fixtures, not a live JSON-RPC implementation. The current 2026-07-28 formal spec includes request metadata and shows completed responses with `resultType: "complete"`. We include this result marker in the examples and leave request lifecycle and wire compatibility to Lesson 5.

------------------------------------------------------------------------

## 2. Discover the prompt and inspect the published form

A prompt definition has a stable `name`; optional `title` and `description` can help people decide which prompt to use. The definition may advertise an array of arguments and indicate whether a field is required. A required argument and a supported value are separate checks: locale can be present while the app doesn't support the chosen locale. Use stable name for invocation and friendly title for display.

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

------------------------------------------------------------------------

## 3. Get a prompt and verify the actual messages

`prompts/get` identifies the prompt by name and can include arguments. A successful resolution returns ordered `messages`. An MCP prompt message role can be `user` or `assistant`. Don't invent a generic “system” role for these returned messages. Content can be more than text in the general spec; our Returns Desk template specifically promises only text. Compare the message order when it matters: swapping a user's request and a prepared assistant acknowledgment may produce a different conversation even if the words are all present.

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

------------------------------------------------------------------------

## 4. Distinguish complete results from “needs more information”

In 2026-07-28, a server may return an input-required result for `prompts/get` rather than resolved messages. Do not treat “needs more information” as successful retrieval, blank template output, or an absent prompt. The client should follow the documented multi-round contract where applicable and verify a completed result only after input is provided. This lesson tests a scoped status classification using only decoded synthetic fixture statuses. It does not simulate a real requester, transport continuation or elicitation.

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

The first sample is intentionally abbreviated: a full spec-valid input-required envelope has other fields and is not reproduced here. The classification confirms it should never show “ready.” The second sample is a failed preview of this particular nonempty template; it does not establish a universal lower bound on message count. The third sample is ready for inspection by this harness, not “a customer has received the correct answer.” The final unmarked object is rejected by this strict modern fixture check; legacy compatibility belongs in a version-aware parser, not inferred from this small branch.

### What about list changes and caching?

Modern 2026-07-28 `prompts/list` supports pagination and caching. If the server declares list-change support, applicable notifications are sent via a `subscriptions/listen` stream configured for prompt list changes. Treat an event as a reason to use the caller's documented refresh behavior; it does not provide the new list and does not prove the visible catalog updated. The older 2025-11-25 spec predates this modern listening mechanism and describes its own list change notification behavior. Test deployed or recorded protocol traces against their actual revisions. A stale list after an event and a stale render after resolving a current prompt are two different failures.

### Pause and predict

The UI catalogs the new prompt name after refresh, but resolving it returns the old locale. Which layer needs attention? Discovery passed; inspect arguments, cache behavior, and resolved messages separately. Don't edit the presenter simply because the visible copy is wrong.

------------------------------------------------------------------------

## 5. Practical exercise: build a small Returns Desk prompt test harness

Write `prompts_practice.py`. Define two prompt names and two supported locale variants. Advertise `locale` as required and `style` as optional for the explanation prompt. For the display preview, a completed result must include two messages in a known order; a pending result must not produce a preview. Use simple dictionaries and leave anything about network/external execution out.

### Starter template

```python
def find_prompt(fetch_page, name):
    # TODO: exhaust pages, detect repeats, select by name and return metadata.
    raise NotImplementedError


def resolve_returns_prompt(name, arguments):
    # TODO: require supported locale; default optional style; return messages.
    raise NotImplementedError


def assert_preview_contract(result, expected_locale, expected_style):
    # TODO: distinguish pending/unverified from complete.
    # TODO: check ordered roles, allowed content shape and expected rendered facts.
    raise NotImplementedError


# TODO: verify one prompt published on the second page.
# TODO: exercise omitted/default and explicitly provided style.
# TODO: reject missing locale and unsupported locale.
# TODO: prove swapped role order and pending result never count as ready.
```

### Expected behavior

- The explanation prompt is found by technical name even if you edit its display title.
- Its advertised argument metadata agrees with the rendered optional/default behavior.
- Exact locale text and role sequence match independent known examples; valid message-shaped data for the wrong locale fails.
- An input-required fixture is classified separately from successful resolution. A good local run executes no tools and calls no model.
- Run `python prompts_practice.py`. Use the supplied fixture outcomes or smaller equivalents. Record what could still go wrong after retrieval, such as a host showing an old cached template preview.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What does `prompts/list` return?**  
A. Generated final answers  B. Tool activity evidence  C. Discoverable prompt definitions  D. Refunds

**Q2. Which field is the stable invocation identifier here?**  
A. Title  B. Name  C. Description length  D. First message

**Q3. Which role sequence is evaluated in the lesson's two-message template?**  
A. user then assistant  B. system then user  C. assistant only  D. Unordered roles

**Q4. Can valid JSON still render the wrong prompt?**  
A. No  B. Only over HTTP  C. Only when the user doesn't see it  D. Yes, shape can be valid while locale or role order is wrong

**Q5. What should a modern input-required result mean to this preview?**  
A. Complete template  B. Waiting, not ready  C. Prompt deleted  D. Model answer accepted

**Q6. What does a prompt list-changed event directly establish?**  
A. New prompt messages  B. The correct locale was rendered  C. A catalog update signal  D. A tool was executed

### Answer key

1. **C.** Discovery returns definitions, not the rendered messages or answer.
2. **B.** Friendly labels can change without changing the technical identifier.
3. **A.** The app-specific contract specifies these roles and their order.
4. **D.** Validate meaning and ordered roles independently from JSON shape.
5. **B.** Missing resolution input is distinct from retrieval success.
6. **C.** Re-fetch and inspect the relevant list under the versioned behavior.

### Conceptual interview questions

1. Explain how you would distinguish failure in prompt listing, prompt resolution and final model behavior. Name one independent artifact for each.
2. The UI title changed and a new locale is supported. What would you update in stable contract checks, display checks and argument coverage?
3. An event indicates a prompt list change. How would you verify what actually updated, and what version-specific assumptions would you state?

------------------------------------------------------------------------

## 7. Lesson 4 pass criteria

- [ ] Separate prompt definition, resolved messages and final generated answer.
- [ ] Prove discovery across cursor pages by stable name.
- [ ] Verify required, optional and unsupported values with positive and negative cases.
- [ ] Catch swapped order and unfinished resolution.
- [ ] Complete practice, score at least **5/6**, and answer the three open questions.

## Quick revision sheet

| Concept | Remember |
|---|---|
| List | Stable names and advertised argument metadata |
| Get | Resolve a named template with normalized, valid inputs |
| PromptMessage | Ordered user/assistant roles with documented content types |
| Required value | Present is not necessarily valid |
| Input required | A pending prerequisite, not a complete preview |
| List changed | Verify fresh catalog evidence under the actual revision |

**End of Lesson 4 -- MCP Prompts.**

References: [Prompts, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) · [Prompts, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/prompts).

