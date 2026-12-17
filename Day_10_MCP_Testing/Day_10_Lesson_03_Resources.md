# Day 10 -- MCP Testing for SDET 3 / GenAI Quality Engineer

## Lesson 3: MCP Resources

### Learning objectives

- Explain what an MCP resource is and distinguish discovery metadata from resource content.
- Trace a paginated resource listing and compare it with a known fixture manifest.
- Check a read result's URI, representation and body without depending on a model.
- Test a resource template separately from the concrete resource it identifies.
- Recognize when change evidence requires a re-read, and when stale data cannot count as a pass.
- Explain which assertions are protocol expectations, app-specific expectations, or limitations of an offline fake.

**Prerequisites:** Day 10 Lessons 1 and 2; Python dictionaries, collections and assertions.  
**Setup:** Python 3.10+ and an empty practice directory. There are no models, servers, network requests, real files exposed by MCP or real account data. All URIs are synthetic identifiers stored in memory. Save each code block in its own file as shown.

------------------------------------------------------------------------

## 1. What is a resource?

Imagine the fictional Returns Desk showing a written rule about return windows. The policy is **information**. It can be exposed as a resource with an identifier such as `returns://policies/en-IN`. Reading it should return its content, not open a refund or modify order state. A tool might instead perform a query or a documented action. A prompt might supply reusable conversation messages. Resources give an application something to read, not a reason to execute an operation.

MCP identifies resources by URI. The host application decides how resource context becomes available to a model or to someone using its UI. That decision is a separate layer from retrieving the bytes. Someone can see a listed resource without the host automatically inserting it into the next model request. Similarly, a URI displayed in a UI is not evidence that the appropriate resource was read.

| Stage | Typical MCP method | What to verify |
|---|---|---|
| Discover known instances | `resources/list` | Expected URIs and useful metadata; pagination exhausted |
| Discover a pattern | `resources/templates/list` | Correct URI template and its documented variables |
| Retrieve specific information | `resources/read` | Requested identity, expected representation and domain facts |
| React to change | Revision-specific notifications/subscriptions | Correct event scope, then observe current content independently |

The samples below are **decoded application-level fixtures**, not JSON-RPC envelopes or an MCP implementation. For the 2026-07-28 spec, a completed example result has `resultType: "complete"` and requests carry required metadata. Our fixtures deliberately skip request metadata and transport so you can learn which records and values are worth checking first. The lifecycle belongs in Lesson 5.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 3. Read a resource: check URI, media type and meaning

A read response contains `contents`. An MCP read can return more than one content item; don't write a generic rule that all reads contain exactly one. Our one-policy demo intentionally specifies one item so an accidental extra attachment is detectable. Text content has `text`; binary content uses `blob` with base64-encoded data. MIME type is optional in the generic protocol. A stricter app contract may require it, as this one does for its policy JSON.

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

------------------------------------------------------------------------

## 4. Templates and change evidence

A resource template advertises a pattern such as `returns://policies/{locale}`. A consumer uses documented arguments to map a pattern to a concrete URI and then reads that URI. Listing a template does not prove any given concrete instance exists. Our fake supports exactly en-IN and hi-IN. The lab uses a simple approved mapping of two values; it is not a general URI-template engine.

Modern 2026-07-28 list and read examples support caching hints, and numbered spec snapshots matter. A client may see `ttlMs` and `cacheScope` under the modern caching contract. If a test requires evidence of fresh current content, check the cache behavior for the actual spec/release in use instead of claiming that every read bypasses cache. A list-changed notification signals that available definitions may have changed. An update notification points toward a resource that should be checked under the host’s documented refresh policy; it is not newly read contents.

For 2026-07-28, the applicable list-change and resource update paths use `subscriptions/listen`, with the revision-specific listener options. The 2025-11-25 resource spec uses its own notification and `resources/subscribe` mechanisms for supported resource subscriptions. Don't combine payload expectations across revisions. Use synthetic event records when exercising your consumer, not a live subscription.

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

A report claims “both locales refreshed.” It includes two reads, both with the en-IN URI and identical valid JSON. First compare the requested identities from the fixture to the actual read receipts. A pair of matching successful calls for one locale does not cover the other. Then verify the contents for each expected URI independently. Finally record which cache snapshot and event scope were applied. If the host cannot preserve enough evidence to establish one read occurred, mark that locale unverified instead of inferring that two response rows mean two policies. This is useful even when the policy happens to be semantically the same in both locales.

------------------------------------------------------------------------

## 5. Practical exercise: validate a two-locale returns catalog

Write `resources_practice.py`. Use synthetic Python dictionaries only. Set up two list pages and a toy URI template for the two locale fixtures. Fill in the functions; keep test expectations separate from the catalogs under test.

### Starter template

```python
def discover(fetch_page):
    # TODO: follow opaque cursors, detect duplicate URIs, reject repeated cursor.
    raise NotImplementedError


def get_expected_uri(locale):
    # TODO: map only en-IN and hi-IN to the documented synthetic URIs.
    raise NotImplementedError


def assert_current_policy(uri, result, locale, revision, expected_days):
    # TODO: require complete result and the one-item policy app contract.
    # TODO: verify URI/media/text then parse and compare independent facts.
    raise NotImplementedError


# TODO: good cases: both catalog entries and one exact read per locale.
# TODO: wrong URI, wrong revision, and reused cursor are distinct failures.
# TODO: test an event for another resource, then a matching event and verified re-read.
```

### Expected behavior

- Discovery returns exactly the two expected URIs across two pages. A repeat fails instead of silently disappearing.
- Reads prove both the locale and expected revision. The same 30-day value with the wrong URI or stale revision fails.
- A matching event is not treated as content; demonstrate which independently re-read value changes the verdict.
- Complete via `python resources_practice.py` with no network calls and deterministic assertions. In a brief note label which assertions are app-specific, such as “exactly one contents item.”

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What identifies a resource?**  
A. Its table index  B. Its URI  C. The model response  D. The current page token

**Q2. A listed resource implies what?**  
A. The server executed an action  B. Its body was inserted into the model  C. It was discovered in the returned catalog  D. Its contents were verified

**Q3. How do you handle a continuation cursor?**  
A. Increment it  B. Lowercase it  C. Extract a URI from it  D. Use the supplied token unchanged

**Q4. Which representation carries base64-encoded binary content?**  
A. `mimeType` alone  B. `blob`  C. `nextCursor`  D. `title`

**Q5. Is one contents item required for every resource read?**  
A. Yes  B. Only for binary  C. No; it is a constraint in this toy policy app  D. Only if the URI is short

**Q6. What does a matching change event prove by itself?**  
A. The exact new policy text  B. A signal relevant to refreshing the selected resource  C. A new refund  D. Successful parsing of r3

### Answer key

1. **B.** URI identifies the resource; display labels are not identity.
2. **C.** Discovery is not retrieval or model context inclusion.
3. **D.** Treat the pagination token as opaque.
4. **B.** Decode it and separately verify the expected representation and content.
5. **C.** A generic result can contain more than one item.
6. **B.** Check changed contents independently under the app's refresh policy.

### Conceptual interview questions

1. A list shows a policy URI but the assistant gives a stale window. How would you separate discovery, retrieval, cached state and model context?
2. Which tests are necessary for a resource template as opposed to a concrete resource? What evidence distinguishes them?
3. How do you teach a QA team not to mix test expectations from 2025-11-25 and 2026-07-28 when reading a subscription trace?

------------------------------------------------------------------------

## 7. Lesson 3 pass criteria

- [ ] Explain resource discovery, read and application context placement separately.
- [ ] Catch duplicate/missing entries without inventing cursor meaning.
- [ ] Validate resource identity, representation and two domain facts.
- [ ] Show independently refreshed evidence after a synthetic event.
- [ ] Complete the exercise, score at least **5/6** and answer all three interview questions.

## Quick revision sheet

| Concept | Remember |
|---|---|
| URI | Resource identity, separate from display name or dialogue |
| List | Discover metadata; follow opaque pages |
| Read | Validate actual contents; test version and expected facts |
| Template | A pattern, not proof each instance exists |
| Text/blob | Separate representations with different decoding |
| Change event | Signal to evaluate freshness, not a resource body |

**End of Lesson 3 -- MCP Resources.**

References: [Resources, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) · [Resources, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/resources).

