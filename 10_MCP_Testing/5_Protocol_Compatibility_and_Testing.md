# Day 10 -- Model Context Protocol Testing for SDET 3 / GenAI Quality Engineer

## Lesson 5: Protocol Compatibility and Testing

### Learning objectives

By the end of this lesson, you should be able to:

- Distinguish the legacy `2025-11-25` lifecycle from the modern `2026-07-28` request model.
- Write a compatibility matrix without assuming one handshake fits every revision.
- Separate transport/SDK failure, protocol error, tool result error, and an incomplete request.
- Verify request identity, required metadata, and completed result shape using offline fixtures.
- Report a compatibility problem with the agreed version, transport, and exact observed divergence.

**Prerequisites:** Day 10 architecture, tools, resources, prompts, plus Day 4 JSON Schema. **Setup:** Python 3.10+. All fixtures are saved read-only transcripts for a fictional returns assistant. The exercises do not initiate any MCP connections or access real server state.

------------------------------------------------------------------------

## 1. Begin with two traces that both look reasonable

A legacy fixture starts with `initialize`, receives the server's chosen version and capabilities, sends `notifications/initialized`, then makes an ordinary request. A modern fixture makes an ordinary request carrying version and capability metadata. A test assumes every server must go through initialize and falsely reports the modern fixture as broken.

The problem is the test's oracle. Protocol revisions describe different behavior:

| Question | Legacy fixture: `2025-11-25` | Modern fixture: `2026-07-28` |
|---|---|---|
| Where is the version declared? | In the initialization exchange, with additional transport rules | Per request in namespaced `_meta`, also in the applicable HTTP version header |
| Does ordinary operation depend on an initialization handshake? | Yes, test the normal initialize → initialized lifecycle | No required initialization handshake; assess each request independently |
| How can the client learn supported versions? | Initialization exchange under legacy rules | Optional client call to `server/discover`, or handle an unsupported version response |
| Is the result type explicitly marked? | Later `resultType` field is not mandatory in legacy data | Modern server results include `resultType`; compatibility clients account for older payloads |

Use the actual specified pair: revision plus transport. Do not rely on a product package version as a proxy for its negotiated protocol version. A modern implementation might also support older peers; that is a specific interoperability feature, not permission to apply arbitrary fallback. Keep compatibility tests declarative, based on the officially supported pairs.

References: [2025-11-25 lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) and [2026-07-28 versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning).

------------------------------------------------------------------------

## 2. Read the envelope before interpreting the result

JSON-RPC distinguishes requests, responses, and notifications. In these fixtures, a request ID correlates an operation with its response. A notification is a one-way message and does not have a request ID. Do not wait for a response to a notification. For a normal, well-formed request, the ID in the response should match the original ID.

### Worked lab: see why correlation matters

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

Expected:

```text
result envelope
wrong request ID
wrong request ID
expected one result or error
```

This is a small normal-request fixture classifier. It is **not** a full protocol validator, and official error-handling can omit an ID when the peer was unable to read the request ID. What matters here is that two valid outstanding request IDs are not interchangeable. A correlated envelope still does not prove that the tool read the correct order. Correlation at the protocol layer and validating an expected business identity are separate checks.

------------------------------------------------------------------------

## 3. Test each revision on its own assumptions

### 3.1 Legacy: observe the handshake before declaring readiness

For a normal legacy fixture, write down the request, response, readiness notification, and following operation in order. Check that the agreed version is supported before moving on. If initialization fails, don't treat an unrelated subsequent result as success.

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

Expected:

```text
ready and operation observed
not ready
not ready
```

These are **normalized training event labels**, not raw JSON-RPC packets. The checker intentionally models the normal sequence, not every allowed control message or exception. In your project, compare a captured synthetic manifest to the complete specification and your library's negotiated version rather than assuming all traces have exactly four events.

### 3.2 Modern: check metadata on each applicable request

For modern ordinary requests, examine `params._meta`. The specification uses `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities`; `clientInfo` is also documented as client-provided information. On the HTTP case, verify that the protocol-version header agrees with the request. In a stateless model, a preceding successful call does **not** supply missing metadata for the next one. If a feature needs longer-lived application state, pass the appropriate explicit identifier in the toy trace rather than inferring it from a reused connection.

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

Expected:

```text
metadata present
metadata present
header mismatch
capabilities missing
```

This classifier sees pre-parsed request metadata. It doesn't implement a server, an HTTP client, version negotiation or actual authorization. It verifies a few fixed points in a benign offline fixture. In a dual-era case, check the explicit supported versions and expected compatibility behavior; an unsupported requested version does not prove any other version is supported. Read the official interoperability rules for your chosen transport. Never infer permission from self-reported client identity or advertised capability.

### Pause and predict

A modern request succeeds on connection X. The next request on X has no client capabilities metadata. Should the test accept it based on the previous success? Not under this ordinary modern fixture: there is no assumed connection-level inheritance of those values. Contrast this with testing an initialized legacy session.

------------------------------------------------------------------------

## 4. Separate errors, incomplete input, and completed content

An HTTP round trip can succeed while the JSON-RPC response describes a protocol error. A tool can also return an error result inside a valid RPC result envelope. A modern request may return `input_required`, not a complete final result. If a synthetic return workflow needs input, keep the user outcome uncertain until valid evidence completes it. No real prompt or action is sent in this exercise.

### Classify normalized outcome examples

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

Expected:

```text
protocol error
incomplete
tool result error
complete envelope; verify business result
invalid result type
complete envelope; verify business result
```

This deliberately simplified classifier uses abbreviated fixtures. It separates a strict modern **server emission** test (requiring the modern field) from a compatibility **client ingestion** test (accepting older results without it). The official modern overview describes backward-compatible interpretation of absent result types for older messages. A real client would validate the complete JSON-RPC schema, identifier and tool contract, negotiated capability-specific result types, and the exact fields required for the input-required case. A recognized tool error or an incomplete response is not a confirmation of a returned item.

### Diagnose with a compatibility matrix

Record client build, server build, revision, transport, expected capability, captured outcome, and exact evidence. Pair known valid cases with deliberately wrong **synthetic fixture records**, not external probes. Useful regressions include a version-header mismatch in a saved modern transcript, absent legacy readiness notification, temporary SDK timeout with no protocol reply, a stale response ID, and a complete result with an incorrect synthetic order identity. A local SDK timeout is not necessarily a protocol error returned by the peer. Use different labels for “no response observed” and “received JSON-RPC error.”

If an HTTP trace is accepted at the transport layer but contains `input_required` at the protocol layer, record the workflow as incomplete. If a normal completed envelope contains a valid read of the wrong fictional order, the protocol checks may pass while a QA business check fails. A good matrix explains the earliest check that should detect each mismatch.

### Write one paired compatibility control

Take the same benign lookup fixture, record it once under the legacy profile and once under the modern profile, and pin the response's intended business result. Keep the tool name and synthetic order constant; change only the revision-specific envelope and lifecycle expectations. If your app reports different business status for the same recorded receipt, the compatibility adapter may be transforming payloads inconsistently. If the receipt is the same but the test rejects only the modern version for lacking initialization, the test is likely applying the wrong lifecycle. A single green run in one profile doesn't establish support for another. Record the supported profile list in the suite and avoid accidentally labeling an untested transport as passing.

------------------------------------------------------------------------

## 5. Practical exercise: create a read-only compatibility harness

Make `compatibility_fixtures.py` and `test_compatibility.py`. The fixtures store in-memory dictionaries or mock trace labels only. Plan at least seven cases, including legacy readiness, modern stateless metadata on two distinct requests, matching HTTP version headers, response correlation, a tool error, an incomplete result, and a complete business lookup with a wrong order ID.

### Starter template

```python
def assert_legacy_ready(events):
    # TODO: verify the fixture's version decision and readiness before operation.
    raise NotImplementedError


def classify_modern_request(metadata, transport, protocol_header):
    # TODO: verify metadata and applicable header for this local mock transcript.
    raise NotImplementedError


def audit_record(case, observed):
    # TODO: distinguish transport, protocol, tool, incomplete, and business failures.
    # TODO: verify the request ID and expected synthetic business identity separately.
    raise NotImplementedError
```

### Acceptance cases

- A declared supported legacy lifecycle reaches ready; a missing readiness notification does not pass that test.
- Two modern ordinary requests each contain their own metadata; a previous success doesn't fill a missing field in the saved second request.
- A completed result associated with request ID 18 cannot satisfy a fixture expecting ID 17.
- A protocol error, tool error, input-required result, and SDK timeout produce distinct recorded outcomes.
- A successful envelope for a different fictional order fails the business assertion.
- A legacy payload accepted by the compatibility reader is not described as a conformant modern emission.

Submit the offline harness and a short matrix showing actual and expected outcome. Include one release note for an incompatibility that gives the versions, transport, and the earliest layer where behavior differs, without reporting a security issue or an external service probe.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. Which pinned revision uses the older initialization handshake in this lesson?**  
A. `2025-11-25` · B. `2026-07-28` only · C. Both always · D. Neither

**Q2. Where does a normal modern request declare its protocol revision?**  
A. Only in the result · B. Per-request metadata, with an applicable HTTP version header · C. Only in a browser cookie · D. It is inferred from the hostname

**Q3. What does a different reply ID mean in the normal request/reply fixture?**  
A. It's always fine · B. It's a version hint · C. It doesn't corroborate the expected request · D. It proves the tool ran twice

**Q4. A valid envelope says `input_required`. Can you mark the workflow complete?**  
A. Always · B. Only after an HTTP 200 · C. Yes if a tool name appears · D. No, it is not a completed result

**Q5. A successful MCP envelope points to the wrong fictional order. Which layer can catch that?**  
A. The business assertion on expected identity · B. Not possible after success · C. Only a type checker · D. Only the transport

**Q6. Why distinguish old-compatible input from modern server output?**  
A. They have identical requirements · B. A client may accept earlier shapes even when a modern server must emit the newer form · C. It removes need for regression tests · D. It allows missing IDs everywhere

### Answer key

1. **A.** This pinned older lifecycle uses initialization and readiness.
2. **B.** The modern ordinary request carries the protocol information.
3. **C.** Even valid-looking content is not matched to the expected operation.
4. **D.** More interaction or input is required.
5. **A.** An independent order check catches valid structure referring to the wrong record.
6. **B.** Conformant emission and backwards-compatible acceptance are different responsibilities.

### Conceptual interview questions

1. How would you report a compatibility problem without mixing the two lifecycle models?
2. Describe how to separate an SDK timeout, RPC error, valid tool error, and incomplete result in a test report.
3. An MCP call succeeds technically but uses stale or wrong order data. Which independent checks should fail, and why isn't a valid envelope enough?

------------------------------------------------------------------------

## 7. Lesson 5 pass criteria

- [ ] Explain both lifecycle models and the purpose of per-request metadata.
- [ ] Verify mock request/reply correlation and distinguish incomplete outcomes.
- [ ] Demonstrate an intentional mismatch detected at the right layer.
- [ ] Discuss capabilities or version support without inferring permissions.
- [ ] Submit your offline compatibility harness and matrix.
- [ ] Score at least **5/6** and answer the open interview questions.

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

**End of Lesson 5 -- Protocol Compatibility and Testing for SDET.**

References: [Legacy lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle), [modern versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning), and [modern base protocol](https://modelcontextprotocol.io/specification/2026-07-28/basic).

