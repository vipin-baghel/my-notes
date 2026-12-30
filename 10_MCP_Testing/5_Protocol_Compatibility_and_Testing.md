# 5. MCP protocol compatibility

[Previous](4_Prompts.md) · [Day 10 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../11_LangSmith/1_LangSmith_Tracing.md)

## One trace starts with initialization and another starts with an ordinary request. Which is valid?

First identify the **protocol revision**, the dated set of rules used by both sides. A test written for one revision can report a false failure on another. These exercises compare two specific published revisions.

| What you observe | How to interpret it |
|---|---|
| `2025-11-25` trace | Check the initialization request, server response and initialized notification before ordinary use. |
| `2026-07-28` trace | Check version and client metadata on the request. For HTTP also check the applicable version header. |
| A response carries a different request ID | Investigate the mismatch before using its result, whichever revision is being tested. |

**Try it yourself**

A server rejects an unsupported version. Should a negative test fail?

**Check your reasoning**

The test can pass if the rejection matches the revision's documented error contract. Keep the rejected operation separate from the verdict of your test.

### A sample interview answer

> I keep fixtures for each supported revision and apply its own lifecycle and metadata rules. I also check response IDs, distinguish protocol errors from tool failures and confirm the result is complete before validating the business data.

---

## Worked examples

An envelope is the outer JSON-RPC message containing fields such as the ID and result or error. Inspect that wrapper before interpreting the data inside it.

**Prerequisites:** Day 10 architecture, tools, resources, prompts, plus Day 4 JSON Schema.

**Setup:** Python 3.10+. All fixtures are saved read-only transcripts for a fictional returns assistant. The exercises do not initiate any MCP connections or access real server state.

## 1. Begin with two traces that both look reasonable

Imagine reusing a test that always waits for `initialize`. The second trace below starts with a request that supplies its own version metadata. A universal handshake assertion would reject it before checking the revision.

The problem is the test's oracle. Protocol revisions describe different behavior:

| Question | Legacy fixture: `2025-11-25` | Modern fixture: `2026-07-28` |
|---|---|---|
| Where is the version declared? | In the initialization exchange, with additional transport rules | Per request in namespaced `_meta`, also in the applicable HTTP version header |
| Does ordinary operation depend on an initialization handshake? | Yes, test the normal initialize → initialized lifecycle | No required initialization handshake; assess each request independently |
| How can the client learn supported versions? | Initialization exchange under legacy rules | Optional client call to `server/discover`, or handle an unsupported version response |
| Is the result type explicitly marked? | Later `resultType` field is not mandatory in legacy data | Modern server results include `resultType`; compatibility clients account for older payloads |

Use the actual specified pair: revision plus transport. Do not rely on a product package version as a proxy for its negotiated protocol version. A modern implementation might also support older peers; that is a specific interoperability feature, not permission to apply arbitrary fallback. Keep compatibility tests declarative, based on the officially supported pairs.

References: [2025-11-25 lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) and [2026-07-28 versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning).

## 2. Read the envelope before interpreting the result

JSON-RPC distinguishes requests, responses, and notifications. In these fixtures, a request ID correlates an operation with its response. A notification is a one-way message and does not have a request ID. Do not wait for a response to a notification. For a normal, well-formed request, the ID in the response should match the original ID.

### Worked lab: see why correlation matters

Save as `check_envelope.py` and run `python check_envelope.py`.

```python
def compare_reply(request_id, response):
    if response.get("jsonrpc") != "2.0":
        return "wrong envelope version"
    if type(response.get("id")) is not type(request_id) or response["id"] != request_id:
        return "wrong request ID"
    has_result = "result" in response
    has_error = "error" in response
    if has_result == has_error:
        return "expected one result or error"
    return "result envelope" if has_result else "error envelope"

base = {"jsonrpc": "2.0", "id": 17}
print(compare_reply(17, {**base, "result": {"resultType": "complete"}}))
print(compare_reply(18, {**base, "result": {"resultType": "complete"}}))
print(compare_reply("17", {**base, "result": {"resultType": "complete"}}))
print(compare_reply(17, {**base, "result": {}, "error": {"code": -32602}}))
```

Expected output

```text
result envelope
wrong request ID
wrong request ID
expected one result or error
```

This is a small normal-request fixture classifier. It is **not** a full protocol validator, and official error-handling can omit an ID when the peer was unable to read the request ID.

What matters here is that two valid outstanding request IDs are not interchangeable. A correlated envelope still does not prove that the tool read the correct order. Correlation at the protocol layer and validating an expected business identity are separate checks.

## 3. Test each revision on its own assumptions

### 3.1 Legacy: observe the handshake before declaring readiness

For a normal legacy fixture, write down the request, response, readiness notification, and following operation in order. Check that the agreed version is supported before moving on. If initialization fails, don't treat an unrelated subsequent result as success.

Save as `legacy_handshake.py` and run `python legacy_handshake.py`.

```python
def summarize_legacy(events):
    necessary = ["initialize request", "initialize accepted", "initialized notification"]
    if events[:3] != necessary:
        return "not ready"
    return "ready and operation observed" if "normal request" in events[3:] else "ready only"

for trace in [
    ["initialize request", "initialize accepted", "initialized notification", "normal request"],
    ["initialize request", "initialize accepted", "normal request"],
    ["initialize request", "initialize rejected"],
]:
    print(summarize_legacy(trace))
```

Expected output

```text
ready and operation observed
not ready
not ready
```

These are **normalized training event labels**, not raw JSON-RPC packets. The checker intentionally models the normal sequence, not every allowed control message or exception. In your project, compare a captured synthetic manifest to the complete specification and your library's negotiated version rather than assuming all traces have exactly four events.

### 3.2 Modern: check metadata on each applicable request

For modern ordinary requests, examine `params._meta`. The specification uses `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities`; `clientInfo` is also documented as client-provided information. On the HTTP case, verify that the protocol-version header agrees with the request.

In a stateless model, a preceding successful call does **not** supply missing metadata for the next one. If a feature needs longer-lived application state, pass the appropriate explicit identifier in the toy trace rather than inferring it from a reused connection.

Save as `request_metadata.py` and run `python request_metadata.py`.

```python
VERSION = "io.modelcontextprotocol/protocolVersion"
CAPS = "io.modelcontextprotocol/clientCapabilities"

def inspect_modern(meta, transport, version_header=None):
    if not isinstance(meta.get(VERSION), str):
        return "version missing"
    if not isinstance(meta.get(CAPS), dict):
        return "capabilities missing"
    if transport == "http" and meta[VERSION] != version_header:
        return "header mismatch"
    return "metadata present"

valid = {VERSION: "2026-07-28", CAPS: {}}
print(inspect_modern(valid, "stdio"))
print(inspect_modern(valid, "http", "2026-07-28"))
print(inspect_modern(valid, "http", "2025-11-25"))
print(inspect_modern({VERSION: "2026-07-28"}, "stdio"))
```

Expected output

```text
metadata present
metadata present
header mismatch
capabilities missing
```

This classifier sees pre-parsed request metadata. It doesn't implement a server, an HTTP client, version negotiation or actual authorization. It verifies a few fixed points in a benign offline fixture.

In a dual-era case, check the explicit supported versions and expected compatibility behavior; an unsupported requested version does not prove any other version is supported. Read the official interoperability rules for your chosen transport. Never infer permission from self-reported client identity or advertised capability.

### Pause and predict

A modern request succeeds on connection X. The next request on X has no client capabilities metadata. Should the test accept it based on the previous success? Not under this ordinary modern fixture: there is no assumed connection-level inheritance of those values. Contrast this with testing an initialized legacy session.

## 4. Separate errors, incomplete input, and completed content

An HTTP round trip can succeed while the JSON-RPC response describes a protocol error. A tool can also return an error result inside a valid RPC result envelope. A modern request may return `input_required`, not a complete final result. If a synthetic return workflow needs input, keep the user outcome uncertain until valid evidence completes it. No real prompt or action is sent in this exercise.

### Classify normalized outcome examples

Save as `tool_outcomes.py` and run `python tool_outcomes.py`.

```python
def classify_tool_response(message, revision, compatibility=False):
    if "error" in message:
        return "protocol error"
    result = message.get("result")
    if not isinstance(result, dict):
        return "invalid envelope"

    kind = result.get("resultType")
    if kind is None and (revision == "2025-11-25" or compatibility):
        kind = "complete"
    if kind == "input_required":
        return "incomplete"
    if kind != "complete":
        return "invalid result type"
    if result.get("isError") is True:
        return "tool result error"
    return "complete envelope; verify business result"

modern = "2026-07-28"
samples = [
    ({"error": {"code": -32022}}, modern, False),
    ({"result": {"resultType": "input_required"}}, modern, False),
    ({"result": {"resultType": "complete", "isError": True}}, modern, False),
    ({"result": {"resultType": "complete"}}, modern, False),
    ({"result": {}}, modern, False),
    ({"result": {}}, "2025-11-25", True),
]
for message, revision, compatibility in samples:
    print(classify_tool_response(message, revision, compatibility))
```

Expected output

```text
protocol error
incomplete
tool result error
complete envelope; verify business result
invalid result type
complete envelope; verify business result
```

This deliberately simplified classifier uses abbreviated fixtures. It separates a strict modern **server emission** test (requiring the modern field) from a compatibility **client ingestion** test (accepting older results without it). The official modern overview describes backward-compatible interpretation of absent result types for older messages.

A real client would validate the complete JSON-RPC schema, identifier and tool contract, negotiated capability-specific result types, and the exact fields required for the input-required case. A recognized tool error or an incomplete response is not a confirmation of a returned item.

### Diagnose with a compatibility matrix

Record client build, server build, revision, transport, expected capability, captured outcome, and exact evidence. Pair known valid cases with deliberately wrong **synthetic fixture records**, not external probes.

Useful regressions include a version-header mismatch in a saved modern transcript, absent legacy readiness notification, temporary SDK timeout with no protocol reply, a stale response ID, and a complete result with an incorrect synthetic order identity. A local SDK timeout is not necessarily a protocol error returned by the peer. Use different labels for “no response observed” and “received JSON-RPC error.”

If an HTTP trace is accepted at the transport layer but contains `input_required` at the protocol layer, record the workflow as incomplete. If a normal completed envelope contains a valid read of the wrong fictional order, the protocol checks may pass while a QA business check fails. A good matrix explains the earliest check that should detect each mismatch.

### Write one paired compatibility control

Replay the same tool name, order ID and expected status under both revisions. Change only the message wrapper and lifecycle expectations.

- If identical receipts become different order statuses, inspect the adapter that converts the response.
- If a test rejects only the newer trace because initialization is missing, check the revision rule in the test.
- List the revisions and transports you actually covered. Leave other combinations unverified.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Legacy `2025-11-25` | Initialize and send readiness notification for the normal lifecycle |
| Modern `2026-07-28` | Version/capability metadata per ordinary request |
| Notification | One-way, not a request awaiting a matching response |
| Correlation | Match response ID to request in well-formed cases |
| `input_required` | Still incomplete |
| Tool error | Can be inside a successful result envelope |
| Business assertion | Separate approved identity, state, and expectation checks |

References: [Legacy lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle), [modern versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning), and [modern base protocol](https://modelcontextprotocol.io/specification/2026-07-28/basic).

[Open the assignment and quiz](Practice.md#lesson-5)

[Previous](4_Prompts.md) · [Day 10 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../11_LangSmith/1_LangSmith_Tracing.md)
