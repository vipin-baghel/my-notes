# 3. MCP resources

[Previous](2_Tools.md) · [Day 10 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Prompts.md)

## The policy appears in the resource list. Does that mean the model read it?

An MCP **resource** is data the host can request by an identifier called a URI. Think of a directory listing and a file read. A listing can show the correct filename while the file itself is outdated or the app never opens it.

| What you observe | How to interpret it |
|---|---|
| `resources/list` includes the expected policy URI | The entry is discoverable. Inspect all required pages. |
| `resources/read` returns policy text for the wrong locale | The read returned data but the selected content is incorrect. |
| The correct text comes back but the model request omits it | Investigate the host's context assembly. |

**Try it yourself**

A change notification arrived. Can you assert that the screen now shows the new policy?

**Check your reasoning**

Read the resource again and compare the revision and content. Then check what the host displayed. A notification alone establishes neither step.

### A sample interview answer

> I test catalog coverage, URI selection, content type, locale and the actual policy clause. For changes I check that the client refreshes according to the supported revision and that the host uses the refreshed content.

---

## Worked examples

Treat en-IN and hi-IN as separate cases. A cursor is a pointer to another page. A URI template describes how to form a resource address when its values are known.

**Prerequisites:** Day 10 Lessons 1 and 2; Python dictionaries, collections and assertions.

**Setup:** Python 3.10+ and an empty practice directory. There are no models, servers, network requests, real files exposed by MCP or real account data. All URIs are synthetic identifiers stored in memory. Save each code block in its own file as shown.

## 1. What is a resource?

Use the fictional URI `returns://policies/en-IN` for the English policy in India. The read should return policy data and leave the order untouched.

MCP identifies resources by URI. The host application decides how resource context becomes available to a model or to someone using its UI. That decision is a separate layer from retrieving the bytes. Someone can see a listed resource without the host automatically inserting it into the next model request. Similarly, a URI displayed in a UI is not evidence that the appropriate resource was read.

| Stage | Typical MCP method | What to verify |
|---|---|---|
| Discover known instances | `resources/list` | Expected URIs and useful metadata; pagination exhausted |
| Discover a pattern | `resources/templates/list` | Correct URI template and its documented variables |
| Retrieve specific information | `resources/read` | Requested identity, expected representation and domain facts |
| React to change | Revision-specific notifications/subscriptions | Correct event scope, then observe current content independently |

The samples below are **decoded application-level fixtures**, not JSON-RPC envelopes or an MCP implementation. For the 2026-07-28 spec, a completed example result has `resultType: "complete"` and requests carry required metadata. Our fixtures deliberately skip request metadata and transport so you can learn which records and values are worth checking first. The lifecycle belongs in Lesson 5.

## 2. First discovery check: exhaust pages and prove coverage

Save as `01_resource_discovery.py`. The toy catalog has two pages and a cursor that looks like neither an index nor a URI. Treat it as a token to pass back unchanged. The catalog in this lab promises each listed URI once. Detect a repeat before turning the output into a set, since a set alone would hide duplicates.

```python
pages = {
    None: {
        "resultType": "complete",
        "resources": [{"uri": "returns://policies/en-IN", "name": "policy-en"}],
        "nextCursor": "page-snow",
    },
    "page-snow": {
        "resultType": "complete",
        "resources": [{"uri": "returns://policies/hi-IN", "name": "policy-hi"}],
    },
}

def collect_catalog(fetch):
    cursor = None
    used = set()
    seen = set()
    while True:
        assert cursor not in used, "repeated cursor in fixture"
        used.add(cursor)
        page = fetch(cursor)
        assert page["resultType"] == "complete"
        for entry in page["resources"]:
            uri = entry["uri"]
            assert uri not in seen, f"duplicate resource: {uri}"
            seen.add(uri)
        if "nextCursor" not in page:
            return seen
        cursor = page["nextCursor"]

assert collect_catalog(pages.__getitem__) == {
    "returns://policies/en-IN",
    "returns://policies/hi-IN",
}
print("catalog: both policy URIs present exactly once")

looping = {**pages, "page-snow": {**pages["page-snow"], "nextCursor": "page-snow"}}
try:
    collect_catalog(looping.__getitem__)
except AssertionError as error:
    assert str(error) == "repeated cursor in fixture"
    print(error)
else:
    raise AssertionError("looping fixture must not pass")
```

Run `python 01_resource_discovery.py`. Expected:

```text
catalog: both policy URIs present exactly once
repeated cursor in fixture
```

### Understand each line

- `None` is only the first-page key in this in-memory fake; a real first list request can omit the cursor parameter. The variable stores each subsequent token verbatim.
- `page["resources"]` contains the entries, not their actual text values. Names and URIs are distinct. Compare the identity promised to consumers, here the URI.
- The independently written expected set catches a catalog with the right number and wrong URI. The in-loop membership check catches duplicates that a set comparison could conceal.
- The repeated-cursor guard is a harness choice for this fixture so bad test data cannot loop forever. A real compatibility or performance check also needs a total request/time budget and the deployed catalog's snapshot rules.

### Pause and predict

If page two contains a different valid locale than the manifest, will checking only two entries catch the mistake? No. A shape/count check can pass for the wrong listing. Name the expected locale URIs in the fixture and check that each is present exactly once. Don't require an arbitrary order; if the product specifically promises order, test it separately.

## 3. Read a resource: check URI, media type and meaning

A read response contains `contents`. An MCP read can return more than one content item; don't write a generic rule that all reads contain exactly one. Our one-policy demo intentionally specifies one item so an accidental extra attachment is detectable.

Text content has `text`; binary content uses `blob` with base64-encoded data. MIME type is optional in the generic protocol. A stricter app contract may require it, as this one does for its policy JSON.

Save as `02_read_policy.py`.

```python
import base64
import json

uri = "returns://policies/en-IN"
fixture = {
    "resultType": "complete",
    "contents": [{
        "uri": uri,
        "mimeType": "application/json",
        "text": '{"revision":"r3","locale":"en-IN","return_days":30}',
    }],
}

def read_policy(result, expected_uri):
    assert result["resultType"] == "complete", "read not complete"
    assert len(result["contents"]) == 1, "toy policy expects one item"
    item = result["contents"][0]
    assert item["uri"] == expected_uri, "wrong policy URI"
    assert item["mimeType"] == "application/json", "wrong media type"
    assert "text" in item and "blob" not in item, "wrong policy representation"
    data = json.loads(item["text"])
    assert data["locale"] == "en-IN" and data["revision"] == "r3"
    assert type(data["return_days"]) is int and data["return_days"] == 30
    return data

policy = read_policy(fixture, uri)
print(f'{policy["locale"]} {policy["revision"]}: {policy["return_days"]} days')
try:
    read_policy(fixture, "returns://policies/hi-IN")
except AssertionError as error:
    assert str(error) == "wrong policy URI"
    print(error)
else:
    raise AssertionError("different resource identity must not pass")

binary = {"uri": "returns://fixtures/record",
          "mimeType": "application/octet-stream", "blob": "T0s="}
assert base64.b64decode(binary["blob"], validate=True) == b"OK"
print("binary fixture: two verified bytes")
```

Run `python 02_read_policy.py`. Expected:

```text
en-IN r3: 30 days
wrong policy URI
binary fixture: two verified bytes
```

### Understand each line

The result is checked before inspecting contents. An input-required response, where supported, is not a read that completed; it can't supply confirmed policy evidence yet. Check the expected URI before assuming that well-formed JSON belongs to the requested locale. Match the record's revision and business facts to independent fixture values; parsing JSON is only a syntax check.

The binary example does not write anything. It verifies two expected bytes after base64 decoding. Text and blob are different transport representations; a correct decode still does not prove the attachment belonged to the requested identifier or contained the intended content.

### Pause and predict

If the read returns en-IN r2 with 30 days where the expected revision is r3, did the test pass? No. Some observed facts may agree accidentally. The correct revision matters if r3 has a differently worded exceptions policy. Preserve identity and revision in QA evidence, and don't report “latest” without proof.

## 4. Templates and change evidence

A resource template advertises a pattern such as `returns://policies/{locale}`. A consumer uses documented arguments to map a pattern to a concrete URI and then reads that URI. Listing a template does not prove any given concrete instance exists. Our fake supports exactly en-IN and hi-IN. The lab uses a simple approved mapping of two values; it is not a general URI-template engine.

Modern 2026-07-28 list and read examples support caching hints, and numbered spec snapshots matter. A client may see `ttlMs` and `cacheScope` under the modern caching contract. If a test requires evidence of fresh current content, check the cache behavior for the actual spec/release in use instead of claiming that every read bypasses cache.

A list-changed notification signals that available definitions may have changed. An update notification points toward a resource that should be checked under the host’s documented refresh policy; it is not newly read contents.

For 2026-07-28, the applicable list-change and resource update paths use `subscriptions/listen`, with the revision-specific listener options.

The 2025-11-25 resource spec uses its own notification and `resources/subscribe` mechanisms for supported resource subscriptions. Don't combine payload expectations across revisions. Use synthetic event records when exercising your consumer, not a live subscription.

Save as `03_resource_refresh.py`. A local event triggers a fresh fake read; this is a consumer policy test, not protocol emulation.

```python
catalog = {
    "en-IN": "returns://policies/en-IN",
    "hi-IN": "returns://policies/hi-IN",
}
store = {catalog["en-IN"]: {"revision": "r2", "days": 21}}

def select_policy(locale):
    return catalog[locale]

def refresh_if_relevant(event, uri, cache, supports_updates):
    if supports_updates and event["uri"] == uri:
        cache[uri] = dict(store[uri])
    return cache[uri]

uri = select_policy("en-IN")
assert uri == "returns://policies/en-IN"
cache = {uri: dict(store[uri])}
store[uri] = {"revision": "r3", "days": 30}
unrelated = {"uri": select_policy("hi-IN")}
matching = {"uri": uri}
assert refresh_if_relevant(unrelated, uri, cache, True)["revision"] == "r2"
assert refresh_if_relevant(matching, uri, cache, False)["revision"] == "r2"
assert refresh_if_relevant(matching, uri, cache, True) == {"revision": "r3", "days": 30}
print("matching supported event: by re-reading, verified r3")
```

Run `python 03_resource_refresh.py`. Expected:

```text
matching supported event: by re-reading, verified r3
```

The fake keeps unrelated events separate. A matching event isn't treated as proof of the content until the store is checked. “Unsupported updates” here means this specific event-driven hook is not used, not a license to retain stale information forever. The app needs a documented non-subscription freshness strategy.

### Review one combined failure

Two successful reads of en-IN leave hi-IN unverified. This remains true even when both locales have the same return window.

Compare the set of expected URIs with the read records. Check each document's content, then record which cache version and update event applied to that URI.

## Quick revision sheet

| Concept | Remember |
|---|---|
| URI | Resource identity, separate from display name or dialogue |
| List | Discover metadata; follow opaque pages |
| Read | Validate actual contents; test version and expected facts |
| Template | A pattern, not proof each instance exists |
| Text/blob | Separate representations with different decoding |
| Change event | Signal to evaluate freshness, not a resource body |

References: [Resources, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) · [Resources, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/resources).

[Open the assignment and quiz](Practice.md#lesson-3)

[Previous](2_Tools.md) · [Day 10 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Prompts.md)
