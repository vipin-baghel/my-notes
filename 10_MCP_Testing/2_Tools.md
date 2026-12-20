# Day 10 -- MCP Testing for SDET 3 / GenAI Quality Engineer

## Lesson 2: MCP Tools — Discovery, Arguments, and Result Contracts

### Learning objectives

By the end of this lesson, you should be able to:

- Explain what `tools/list` and `tools/call` do, and check a catalogue across pages.
- Separate a valid argument's shape from whether it names the right order.
- Distinguish incomplete results, tool errors, RPC errors, and valid business outcomes.
- Verify structured output and compare it with an independent record of the expected outcome.
- Build a deterministic checker for a read-only status lookup without using a live MCP server.

**Prerequisite:** Day 10 Lesson 1 architecture, plus Day 4 input/output validation.  
**Setup:** Python 3.10+ only. Save each example as shown. Outputs underneath are for comparison, not part of the scripts. The examples inspect locally defined transcript fragments and deliberately omit unrelated wire metadata; they do not send requests, operate a live server, or implement full schema or protocol validation. Wire terminology below follows the `2026-07-28` revision.

------------------------------------------------------------------------

## 1. A successful call can still answer the wrong question

The user asked for status on ORD-101. Replies show “delivered” beside a green indicator. The request and response were both received. Now ask three questions:

1. Was the intended read-only tool discovered and selected?
2. What order did the effective arguments actually name?
3. What record did the tool return and what did its status mean?

Compare two screenshots that say “delivered.” If one was built with data from ORD-102, it should fail this test even if both orders are in fact delivered. A tool test is not merely a test that something happened. It is a check that the intended operation received the intended arguments and returned evidence for the intended object.

### Compare two visible green outcomes

Save as `01_same_label.py`.

```python
expected_order = "ORD-101"
results = [
    {"order_id": "ORD-101", "status": "delivered"},
    {"order_id": "ORD-102", "status": "delivered"},
]
for record in results:
    print("Label:", record["status"], "| correct order?", record["order_id"] == expected_order)
```

Run `python 01_same_label.py`.

```text
Label: delivered | correct order? True
Label: delivered | correct order? False
```

The first part of each line is identical. The second captures identity evidence that the display alone hides. That difference is the thread running through this lesson.

------------------------------------------------------------------------

## 2. Discovery: verify the right tool, not just a total

A tool is a named callable operation exposed by a server. A server advertising tool capability can supply tool entries through `tools/list`. A tool entry includes a name and input schema; descriptions communicate intended use and are worth checking in your application. A host can present those descriptions to a model or display them in a human interface. A catalogue entry does **not** prove the host selected it, the operation occurred, or the caller is authorized to run whatever it describes.

Catalogues may be paginated. A `nextCursor` is a continuation token exposed by the server. Treat it as opaque, follow the documented pagination semantics, and audit all observed pages. If a fixture repeats the same cursor indefinitely, terminate the check and record the fault. Under the modern spec, order should be deterministic when the underlying set hasn't changed, but many membership checks should compare names as a set so they don't assume a particular sort order. If checking stable ordering or cache refresh, use a separate named test and compare the same fixture/profile; a changed catalogue may be an expected product outcome.

### Follow saved pages and detect a duplicate entry

Save as `02_catalogue_pages.py`.

```python
def collect_names(captured_pages):
    cursor = None
    seen_cursors = set()
    names = []

    while True:
        if cursor in seen_cursors:
            raise ValueError(f"repeated cursor: {cursor}")
        seen_cursors.add(cursor)

        page = captured_pages[cursor]
        names.extend(tool["name"] for tool in page["tools"])
        cursor = page.get("nextCursor")
        if cursor is None:
            return names


first = {"tools": [{"name": "describe_return_window"}], "nextCursor": "page-b"}
second = {"tools": [{"name": "get_return_status"}]}
fixture = {None: first, "page-b": second}
names = collect_names(fixture)

print("Seen on first page:", first["tools"][0]["name"])
print("Found after paging:", names)
print("Unique names?", len(names) == len(set(names)))

duplicate_page = {"tools": [{"name": "describe_return_window"}]}
duplicates = collect_names({None: first, "page-b": duplicate_page})
print("Duplicate catalogue passes uniqueness?", len(duplicates) == len(set(duplicates)))

loop_page = {**second, "nextCursor": "page-b"}
try:
    collect_names({None: first, "page-b": loop_page})
except ValueError as error:
    print("Paging problem:", error)
```

Run `python 02_catalogue_pages.py`.

```text
Seen on first page: describe_return_window
Found after paging: ['describe_return_window', 'get_return_status']
Unique names? True
Duplicate catalogue passes uniqueness? False
Paging problem: repeated cursor: page-b
```

`None` is the local key for the initial page, not a real token sent over the wire. The checker records cursors it has consumed, and validates uniqueness against the original list before a set could hide repeats. In real clients, a missing page/failed request is different from a complete catalogue with a missing feature. Here each page is a supplied fixture. Compare the expected tool metadata, not just the name, after confirming discovery was complete. Cache hints and access context can affect which captured snapshot is appropriate; compare the same declared scope and revision and don't fetch outside it to “recover” a missing tool.

**Pause and predict:** If page B contains only the duplicate policy helper, do you have the same count? Yes, there are still two entries. A target-name membership check also fails, because two rows don't guarantee two distinct intended features.

------------------------------------------------------------------------

## 3. Invocation: schema correctness is not task correctness

A `tools/call` request names the tool in its parameters and supplies argument values. For our synthetic `get_return_status` tool, the schema says arguments form an object containing a required, nonempty string `order_id`, with no other fields permitted. That's a **lab contract**, not a general restriction every MCP tool imposes. The 2026-07-28 spec supports JSON Schema 2020-12 within its documented tool-schema rules; use a suitable validator for actual schemas. The compact example only checks the exact constraints described above.

### Check argument shape and identity separately

Save as `03_arguments.py`.

```python
INPUT_SCHEMA = {
    "type": "object",
    "properties": {"order_id": {"type": "string", "minLength": 1}},
    "required": ["order_id"],
    "additionalProperties": False,
}


def check_arguments(arguments, expected_order):
    if not isinstance(arguments, dict) or set(arguments) != set(INPUT_SCHEMA["required"]):
        return "argument fields"
    value = arguments["order_id"]
    if not isinstance(value, str) or len(value) < 1:
        return "argument type or length"
    if value != expected_order:
        return "wrong requested identity"
    return "ready to evaluate reply"


cases = [
    ("missing", {}),
    ("wrong type", {"order_id": 101}),
    ("empty", {"order_id": ""}),
    ("other order", {"order_id": "ORD-102"}),
    ("matching order", {"order_id": "ORD-101"}),
]
for label, arguments in cases:
    print(f"{label}: {check_arguments(arguments, 'ORD-101')}")
```

Run `python 03_arguments.py`.

```text
missing: argument fields
wrong type: argument type or length
empty: argument type or length
other order: wrong requested identity
matching order: ready to evaluate reply
```

The function rejects missing and extra fields first, then checks value shape. `"ORD-102"` passes the shape check but fails the independent task expectation. Only the effective arguments from the captured operation belong here; a model's prose saying “I will look up ORD-101” doesn't guarantee which argument the host actually sent. On a real integration, log only safe fields or fixture aliases. A script that compares a response with its own argument but never checks that argument against the user case can approve a consistent call for the wrong order.

**Pause and predict:** Would a single space pass `minLength: 1`? Yes. This lab doesn't assert every valid order format. Whitespace still fails our exact identity match for ORD-101. If nonblank or patterned IDs are part of your interface, that needs its own declared contract and tests.

------------------------------------------------------------------------

## 4. Read the result on the right layer

Use independent checks for delivery, envelope correlation, completion, tool execution, and the data returned. A server error returned in an RPC envelope isn't a valid tool result. A tool result with `isError: true` says the tool failed even though the protocol delivered the result. A modern `resultType: "input_required"` record means the exchange remains incomplete; it is never a completed successful status. A valid lookup returning business status `not_found` is a different outcome again. Diagnose the first failure and keep the original evidence.

| Observation | What you can assert |
|---|---|
| No response observed | No reliable business outcome yet |
| RPC error envelope | An RPC-level failure was observed; do not decode it as success |
| Modern `input_required` | Not complete; the course only checks this observation |
| Complete result with `isError: true` | Tool operation failed |
| Complete result containing valid `not_found` | Lookup completed and reported absence for that synthetic order |
| Complete result for wrong order | Domain identity mismatch despite valid shape |
| Same order but wrong known status | Data or expectation mismatch requiring separate evidence |

### Check an independent expected record

Save as `04_result_layers.py`. The following dictionaries are saved observations, not wire packets. Text blocks and unrelated metadata are omitted in this checker. Assume an earlier check verified the request/reply association.

```python
def complete(order_id, status):
    return {
        "result": {
            "resultType": "complete",
            "isError": False,
            "structuredContent": {"order_id": order_id, "status": status},
        }
    }


def classify(event, expected_order, expected_status):
    if event is None:
        return "unobserved"
    if "error" in event:
        return "rpc error"

    result = event["result"]
    result_type = result.get("resultType")
    if result_type == "input_required":
        return "incomplete"
    if result_type != "complete":
        return "unexpected result form"
    if result.get("isError") is True:
        return "tool error"

    data = result.get("structuredContent")
    if not isinstance(data, dict) or not isinstance(data.get("order_id"), str):
        return "output contract"
    status = data.get("status")
    if status not in ("delivered", "pending", "not_found"):
        return "output contract"
    if data["order_id"] != expected_order:
        return "returned wrong order"
    if status != expected_status:
        return "wrong business status"
    return f"ok: {status}"


cases = [
    ("no reply", None, "ORD-101", "delivered"),
    ("rpc error", {"error": {"code": -32602}}, "ORD-101", "delivered"),
    ("needs input", {"result": {"resultType": "input_required"}}, "ORD-101", "delivered"),
    ("failed read", {"result": {"resultType": "complete", "isError": True}}, "ORD-101", "delivered"),
    ("known absent", complete("ORD-404", "not_found"), "ORD-404", "not_found"),
    ("different order", complete("ORD-102", "delivered"), "ORD-101", "delivered"),
    ("wrong status", complete("ORD-101", "pending"), "ORD-101", "delivered"),
    ("known order", complete("ORD-101", "delivered"), "ORD-101", "delivered"),
]
for label, event, order, status in cases:
    print(f"{label}: {classify(event, order, status)}")
```

Run `python 04_result_layers.py`.

```text
no reply: unobserved
rpc error: rpc error
needs input: incomplete
failed read: tool error
known absent: ok: not_found
different order: returned wrong order
wrong status: wrong business status
known order: ok: delivered
```

The order of checks prevents a missing observation from falling into the business classifier. We deliberately require structured data for successful returns *in this product fixture*; in MCP generally its presence depends on the tool contract. When a tool declares an output schema, validate successful structured output against it rather than trusting a display label or this partial hand-written classifier. The modern spec supports structured JSON values beyond just objects; the lookup here deliberately declares an object. Also test that the host shows “not found” only when the correct call returned that result, not when the call simply failed.

------------------------------------------------------------------------

## 5. Practical exercise: Build an offline tool checker

Create `tool_contract_practice.py`. Use two captured catalogue pages, one read-only target tool and another unrelated helper, and synthetic outcomes for ORD-101, ORD-102, and ORD-404. Keep expected data outside the call/result code so it cannot accidentally grade itself.

### Starter template

```python
def audit_catalogue(pages, required_tool):
    # TODO: visit every captured page, check continuation and uniqueness,
    # then verify the intended tool's description and schema fixture.
    raise NotImplementedError


def check_case(case, observation):
    # TODO: verify method, tool identity, effective arguments, and reply ID.
    # TODO: distinguish missing reply, incomplete, tool/RPC failure, and completion.
    # TODO: validate successful output shape, order ID, and expected status.
    raise NotImplementedError


# TODO: include second-page discovery and repeated catalogue name.
# TODO: include wrong arguments and a wrong correlated result.
# TODO: include a documented not-found, input-required, and tool error.
```

**Expected behavior:** ORD-101 cleanly passes, ORD-404 passes only with a corresponding documented not-found observation, and a same-shaped wrong-order result fails. A missing second page is reported as an incomplete catalogue, not as proof the tool was never offered. An incomplete request is not accepted as success. Save each diagnostic with a test case label and explain what the offline evidence does not prove.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. Which method is used to discover tool entries?**

A. `tools/list`  
B. `resources/read`  
C. `tools/call`  
D. `prompts/get`

**Q2. The first page lacks a target and contains a continuation cursor. What next?**

A. Report tool not found immediately  
B. Follow the expected next page within the supported context  
C. Invoke the tool to check if it exists regardless  
D. Assume the first item is the target

**Q3. Which check catches ORD-102 when ORD-101 was intended?**

A. Only requiring arguments to be a dictionary  
B. Checking that the string is nonempty  
C. Comparing the effective order ID with the independent expectation  
D. Looking at the number of response fields

**Q4. A modern result reports `resultType: "input_required"`. Is the tool outcome complete?**

A. Yes, because a reply was received  
B. Yes, if a catalogue entry exists  
C. Yes, as long as the tool is read-only  
D. No; it remains incomplete

**Q5. What does a successfully delivered complete tool result with `isError: true` tell you?**

A. Tool execution reported a failure  
B. The order is definitively absent  
C. The request was never issued  
D. The tool output should be accepted as healthy

**Q6. The requested ORD-404 is known absent, and the correct tool returns a documented `not_found` result. What should the test do?**

A. Count it as a transport timeout  
B. Treat it as the expected business outcome  
C. Rewrite the returned status to delivered  
D. Skip the identity check

### Answer key

1. **A.** Discovery and invocation are separate operations.
2. **B.** Continue using the expected local/authorized context; first-page absence is not enough.
3. **C.** A well-formed ID can still point to the wrong object.
4. **D.** Message receipt isn't a final tool outcome.
5. **A.** A delivered result can describe a tool-level failure.
6. **B.** Expected absence is a valid product result, not a failed transport.

### Conceptual interview questions

1. Build a test matrix for discovery, selection, arguments, and returned identity. Which evidence would you keep for each?
2. Contrast no reply, RPC error, tool error, input required, and documented no record. How should the UI represent them?
3. How do you verify correctness when the successful payload passes schema but comes from the wrong order or an outdated fixture?

------------------------------------------------------------------------

## 7. Lesson 2 pass criteria

- [ ] Check every captured catalogue page without hiding duplicates.
- [ ] Explain required shape versus independent task identity.
- [ ] Separate incomplete, failed, and valid absence outcomes.
- [ ] Complete the offline exercise and preserve diagnostic evidence for each scenario.
- [ ] Answer at least **5 of 6** MCQs and all three open questions.

**Submit:** The checker, sample observations, diagnostic output, and interview answers. Review before Lesson 3: MCP Resources.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| `tools/list` | Check the discovered catalogue and its pagination |
| `tools/call` | Verify the selected name and effective arguments |
| Input schema | Shape is not intended identity |
| RPC error vs. `isError` | Distinct error surfaces |
| `input_required` | Modern result is incomplete, not green |
| Business not-found | A valid documented finding can be the expected outcome |
| Output validation | Check declared structure, entity, and expected domain state |

**End of Lesson 2 -- MCP Tools.**

Reference: [MCP tool specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/server/tools).

