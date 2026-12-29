# Day 4 -- API Automation for SDET 3 / GenAI Quality Engineer

## Lesson 1: REST APIs and HTTP Contracts

### Learning objectives

By the end of this lesson, you should be able to:

- Describe a request and response using the terms method, target, headers, status and body.
- Turn a route's written contract into expectations for success and ordinary negative cases.
- Separate HTTP success, valid representation and correct business behavior.
- Explain why safe and idempotent describe intended effects, not identical responses.
- Distinguish an accepted operation from a completed one.
- Read independent evidence to detect a well-formed but wrong return result.

**Prerequisite:** Day 1 dictionaries and assertions.  
**Setup:** Python 3.10+ and an empty practice folder. All examples use synthetic orders and run locally without API keys, live systems or third-party libraries. Example 4 opens a temporary HTTP server on your own computer; Examples 1–3 do not use sockets.

Save each Python block in the file named below it. Don't copy the output transcript into the program.

------------------------------------------------------------------------

## 1. What does an API contract tell you?

A **resource** is the thing exposed: an order, refund or operation record. The **request target** names what to operate on. The **HTTP method** expresses the requested interaction. The **representation** describes a resource at a point in time; in these examples it is JSON. HTTP is the interaction protocol, and REST-style design uses resources and HTTP semantics. An API using HTTP is not necessarily designed around resources.

Read a request from left to right:

```text
GET /orders/ORD-101
Accept: application/json
```

- `GET` is the method: the client asks to read.
- `/orders/ORD-101` identifies this specific order.
- `Accept` states which response media type the client can consume.
- The request does not need a JSON body for this toy lookup.

Read a response in a different order:

```text
200 OK
Content-Type: application/json

{"order_id": "ORD-101", "status": "delivered", "age_days": 12}
```

Status gives the broad protocol outcome. `Content-Type` describes what the body actually contains, unlike `Accept` in the request. The JSON body gives domain fields. A consumer contract may also require headers like `Location` or a continuation link. Verify only what the API specifies, not incidental header ordering, whitespace or JSON property order.

### QA example: machine-readable error vs. prose

The fictional API promises a documented error code for missing orders. The server could say “Order not found” today and “No order matches that ID” tomorrow. If prose is not a contractual requirement, assert `ORDER_NOT_FOUND`, not the literal text. For a UX localization check, test user-facing wording separately.

------------------------------------------------------------------------

## 2. Your first contract check: status, shape and identity

The route `GET /orders/{id}` has these specified outcomes:

| Scenario | Protocol | JSON meaning |
|---|---|---|
| Known order `ORD-101` | 200, application/json | Identifies ORD-101; delivered; 12 days old |
| Unknown order `ORD-404` | 404, application/json | Machine-readable order-not-found error |
| A successful response accidentally returns a different order | Still 200, still JSON | Must fail identity checking |

A status assertion tells you whether the response followed protocol; it cannot establish returned identity or age. A shape assertion tells you the relevant fields exist; it cannot establish that their values are correct.

Save as `01_order_contract.py`.

```python
def get_order(order_id):
    orders = {
        "ORD-101": {"order_id": "ORD-101", "status": "delivered", "age_days": 12},
    }
    if order_id not in orders:
        return 404, "application/json", {"error": {"code": "ORDER_NOT_FOUND"}}
    return 200, "application/json", dict(orders[order_id])


requested_id = "ORD-101"
status, media_type, body = get_order(requested_id)
assert status == 200
assert media_type == "application/json"
assert body["order_id"] == requested_id
assert body["status"] == "delivered"
assert type(body["age_days"]) is int
assert body["age_days"] == 12
print(f"{status}: {body['order_id']} is {body['status']}")

status, media_type, body = get_order("ORD-404")
assert status == 404
assert media_type == "application/json"
assert body["error"]["code"] == "ORDER_NOT_FOUND"
print(f"{status}: {body['error']['code']}")
```

Run `python 01_order_contract.py`. Expected:

```text
200: ORD-101 is delivered
404: ORDER_NOT_FOUND
```

### Understand each line

- The function returns three independent values: status, media type and a Python mapping representing decoded JSON. It is a stub, not an HTTP implementation.
- Test code chooses the requested ID; it does not take the expected ID from the response.
- The successful branch checks the returned ID and expected state, then verifies that `age_days` is a true integer. Python's `bool` is a subtype of `int`, so an exact type check is deliberate.
- The error branch checks a distinct error shape. It would be wrong to require an order object on a documented 404.

### Pause and predict

Change the stub response's `order_id` to `"ORD-102"` while keeping the dictionary key `"ORD-101"`. Which check fails? The identity assertion. In a scratch copy try it, then restore the stub. Status and representation alone would have produced a false pass.

------------------------------------------------------------------------

## 3. Keep path, query and method separate

### 3.1 Path identity vs. query filtering

`/orders/ORD-101` selects an order identity. `/orders?status=delivered` asks for a filtered collection. A collection test should name what records may appear, verify identities and filtering, and enforce sorting or date rules only if promised. For paginated results, determine whether the cursor is opaque, how continuation is signaled, and what can happen if data changes mid-scan. Do not assume a cursor always means a numeric offset.

Example: your synthetic dataset has ORD-101 and ORD-102 delivered, and ORD-103 cancelled. The two-page contract contains a single record on each page. A test that checks one result per page misses ORD-101 appearing on both pages instead of ORD-102 on the second.

Save as `02_collection_evidence.py`.

```python
def validate_delivered_pages(pages, expected_ids):
    seen = set()
    for page in pages:
        for order in page["items"]:
            assert order["status"] == "delivered", "unfiltered order"
            order_id = order["order_id"]
            assert order_id not in seen, f"duplicate order: {order_id}"
            seen.add(order_id)
    assert seen == set(expected_ids), "wrong delivered coverage"
    return sorted(seen)


page_1 = {"items": [{"order_id": "ORD-101", "status": "delivered"}]}
page_2 = {"items": [{"order_id": "ORD-102", "status": "delivered"}]}
assert validate_delivered_pages([page_1, page_2], ["ORD-101", "ORD-102"]) == [
    "ORD-101", "ORD-102"
]
print("coverage: ORD-101, ORD-102")

try:
    validate_delivered_pages([page_1, page_1], ["ORD-101", "ORD-102"])
except AssertionError as error:
    print(error)
else:
    raise AssertionError("a duplicate page must not pass")
```

Run `python 02_collection_evidence.py`. Expected:

```text
coverage: ORD-101, ORD-102
duplicate order: ORD-101
```

### 3.2 Safe and idempotent operations

**Safe** concerns what the caller requests. A read can produce access logs without turning into a caller-requested mutation. **Idempotent** means the intended server effect of identical requests is the same as once; it does not mean the server sends identical status codes, timestamps or bodies.

| Method | Common semantics | Suitable contract assertion |
|---|---|---|
| GET | Read; safe and idempotent | Route identity, documented filters, no requested update |
| POST | Submit/process or create; not inherently idempotent | Creation/acceptance status and independent outcome evidence |
| PUT | Replace target state; idempotent | Same intended state after an identical repeat |
| PATCH | Apply a partial change; idempotency depends on operation semantics | Changed fields, preserved fields and repeat behavior if specified |
| DELETE | Request removal; idempotent | Resource remains absent after a repeated request |

Imagine a test that deletes a synthetic saved return draft twice. First response `204`; second `404`. If the contract allows Not Found on repeat and the draft is absent after both, the final-effect assertion holds. If a second deletion unexpectedly restores a draft or applies an additional charge, the effect would not be idempotent.

### Pause and predict

What if identical `POST /returns` requests create RETURN-81 then RETURN-82? A 201 on both does not show the service failed in general: POST is not inherently idempotent. If its written contract promises deduplication when a particular supported operation identifier is repeated, design a local test for that documented behavior; otherwise don't assume a timed-out POST can be blindly rerun.

------------------------------------------------------------------------

## 4. Status tells you how to interpret the next step

### 4.1 Completion, acceptance and no body

- **200 OK:** The interaction succeeded in the reported sense. Still validate output and business meaning.
- **201 Created:** A resource was created. Where promised, assert its identifier or `Location` and verify readable state.
- **202 Accepted:** The request was accepted for processing; work may or may not succeed later. Verify a documented completion signal. Do not count it as a completed return.
- **204 No Content:** No response body. Assert emptiness, and do not ask a JSON parser to read it.
- **400 / 422:** Ordinary validation outcomes. The documented API contract tells you which status and error shape are expected.
- **404 / 409:** Not found, or a conflict with current state. In a conflict case, verify the original state did not change if the contract promises that.
- **5xx vs. timeout:** With a 5xx response, you observed an HTTP result. A client timeout is a transport observation; don't invent a response code or assume a write never happened.

### 4.2 A small test that refuses to call “pending” a pass

Save as `03_accepted_is_not_done.py`. This simulates a bounded sequence of operation reads. It uses no waiting or live services.

```python
def observe_completion(receipt, observations):
    assert receipt["status"] == 202
    operation_id = receipt["operation_id"]
    for state in observations:
        assert state["operation_id"] == operation_id
        if state["state"] == "completed":
            return state["return_id"]
        if state["state"] == "failed":
            raise AssertionError("accepted return later failed")
        assert state["state"] == "pending"
    raise AssertionError("no completed return observed")


receipt = {"status": 202, "operation_id": "JOB-7"}
pending = {"operation_id": "JOB-7", "state": "pending"}
done = {"operation_id": "JOB-7", "state": "completed", "return_id": "RET-9"}
assert observe_completion(receipt, [pending, done]) == "RET-9"
print("completed: RET-9")

try:
    observe_completion(receipt, [pending])
except AssertionError as error:
    print(error)
else:
    raise AssertionError("acceptance cannot establish completion")
```

Run `python 03_accepted_is_not_done.py`. Expected:

```text
completed: RET-9
no completed return observed
```

**Read the decision:** The receipt establishes accepted operation identity only. Every later state carries that same identity. Only `completed` returns a confirmed result; explicit failure and missing evidence remain non-passing. An actual eventual-consistency test chooses a finite deadline based on the product's contract, records the last observation, and polls a supported read operation rather than resending a mutation.

------------------------------------------------------------------------


## 5. Join the contract to real local HTTP

Save as `04_local_http.py`. The server binds to `127.0.0.1` and uses an automatically allocated port. It serves one fake record. No external connection is made.

```python
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from threading import Thread
from urllib.error import HTTPError
from urllib.request import Request, urlopen


class OrdersHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/orders/ORD-101":
            status, payload = 200, {"order_id": "ORD-101", "status": "delivered"}
        else:
            status, payload = 404, {"error": {"code": "ORDER_NOT_FOUND"}}
        body = json.dumps(payload).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *_args):
        pass


def read_json(url):
    request = Request(url, headers={"Accept": "application/json"})
    try:
        response = urlopen(request, timeout=2)
    except HTTPError as received:
        response = received
    with response:
        return response.status, response.headers.get_content_type(), json.load(response)


with ThreadingHTTPServer(("127.0.0.1", 0), OrdersHandler) as server:
    worker = Thread(target=server.serve_forever, daemon=True)
    worker.start()
    try:
        base = f"http://127.0.0.1:{server.server_port}"
        ok, media, order = read_json(base + "/orders/ORD-101")
        assert (ok, media, order["order_id"]) == (200, "application/json", "ORD-101")
        missing, media, error = read_json(base + "/orders/ORD-404")
        assert (missing, media) == (404, "application/json")
        assert error["error"]["code"] == "ORDER_NOT_FOUND"
        print("200 ORD-101")
        print("404 ORDER_NOT_FOUND")
    finally:
        server.shutdown()
        worker.join()
```

Run `python 04_local_http.py`. Expected:

```text
200 ORD-101
404 ORDER_NOT_FOUND
```

### Understand each boundary

1. `do_GET` runs for local incoming GET requests. It selects a documented status and serializes a body before setting the byte length.
2. `Request` supplies an `Accept` header. Receiving JSON still requires the server to say what it sent; the client checks the response media type separately.
3. `urlopen` raises `HTTPError` for the documented 404. This error object still carries the HTTP response, so the code checks the actual status and its JSON error code. A failed connection would be different and is not converted into 404.
4. `finally` shuts down the worker even if a check fails. The context manager closes the listening socket. The handler and worker are test fixtures, not a production server pattern.

------------------------------------------------------------------------

## 6. Practical exercise: write a returns contract test matrix

Work in `returns_contract_practice.py` using synthetic data. The collection has delivered ORD-101 and ORD-102 and cancelled ORD-103. Get known/unknown order responses from the fake API. Also validate two receipt scenarios for RET-7: completed and still pending. Use pure functions or small in-memory responses; the local HTTP fixture is optional.

### Starter template

```python
def get_order_fixture(order_id):
    # TODO: return (status, media_type, body) for known and missing order IDs.
    raise NotImplementedError


def assert_lookup(result, order_id, expected_status):
    # TODO: verify exact HTTP and media type, then select the right shape.
    # Success: assert requested identity. Missing: assert the machine error code.
    raise NotImplementedError


def verify_return_observation(receipt, observed):
    # TODO: prove matching operation identity and a terminal completed state.
    # Never treat a passing 202 or pending result as completion.
    raise NotImplementedError


# TODO: known ORD-101 succeeds; unknown ORD-404 has the documented error.
# TODO: introduce a 200 with a valid-looking wrong ID; assert it is rejected.
# TODO: check completed and pending result paths independently.
```

### Expected behavior

- ORD-101 produces 200, JSON, and identity ORD-101; ORD-404 produces 404 and `ORDER_NOT_FOUND`.
- A well-formed 200 with the wrong ID fails an identity check. A 404 using an undocumented error code also fails.
- A receipt for JOB-7 remains non-passing until a matching completed operation names a return. Pairing JOB-7 with an observed JOB-8 is rejected even if the latter completed.
- Write one extra assertion for a collection page that has the right row count but a duplicate order. Use an exact ID list, set comparison plus duplicate detection, or another equivalent oracle.
- Run `python returns_contract_practice.py`. Completed positive examples must finish without traceback. Exercise deliberate failures using `try/except AssertionError` outside production code or an appropriate test helper; don't catch every error and call it proof.

------------------------------------------------------------------------

## 7. Interview assessment

Try these before reading the key.

### Multiple-choice questions

**Q1. Which field indicates the format of the actual response body?**

A. `Accept` from the request  
B. `Content-Type` from the response  
C. Method alone  
D. The path extension alone

**Q2. Which best checks whether the correct order was returned?**

A. Status is 200  
B. There are three JSON fields  
C. Returned order ID equals the independent requested ID  
D. Time spent is under one second

**Q3. Which demonstrates DELETE idempotency, given the documented route?**

A. The repeated request always returns the same status  
B. First request removes the resource; a repeat leaves it absent  
C. The resource reappears on the second request  
D. Both responses must contain JSON

**Q4. What does a 202 tell you?**

A. The scheduled operation was accepted, not necessarily done  
B. Final state was successfully reached  
C. No body is legal under any contract  
D. The return eventually must succeed

**Q5. Your first two pages both return the expected row count. What else matters?**

A. Nothing  
B. Whether JSON printed pretty  
C. Distinct IDs, coverage and contractually specified order/filters  
D. Every page's HTTP status must differ

**Q6. How should a client handle a legitimate 204 response in this lesson?**

A. Require a JSON error code  
B. Convert it to 202  
C. Call a JSON parser because all routes are HTTP  
D. Check the no-content contract and do not decode JSON

### Answer key

1. **B.** Accept describes what the client accepts, not the actual format.
2. **C.** The status and shape can remain valid for the wrong entity.
3. **B.** Idempotency concerns identical intended effect, not identical responses.
4. **A.** Verify outcome through a separate documented signal.
5. **C.** Expected lengths cannot detect duplicate pages or missing identities.
6. **D.** Empty content is expected, not malformed JSON.

### Conceptual interview questions

1. Walk through a GET request and response for one fictional order. Which four checks would distinguish a wrong order, wrong state, wrong media type and wrong HTTP status?
2. A return POST times out. What can you conclude? Explain what evidence or documented guarantees you would need before considering repeating the operation.
3. Design a test for a report served over two cursor pages. What would you assert if order is promised, and what changes if order is unspecified but all IDs must be present exactly once?

------------------------------------------------------------------------

## 8. Lesson 1 pass criteria

- [ ] Explain method, path/query, representation, status and response headers.
- [ ] Write success and negative contracts with independent domain expectations.
- [ ] Demonstrate a 200 that fails the identity oracle.
- [ ] Explain safe vs. idempotent and a valid repeat with different status.
- [ ] Distinguish 202 and 204 from completed JSON success.
- [ ] Complete the practical exercise and score at least **5 out of 6** on the MCQs.
- [ ] Answer the three open questions with one runnable or traceable example.

**Submit:** your exercise, exact case outcomes and open-question answers. Review before Lesson 2: Python Requests.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Route | Select identity with a path; filter collections using documented queries |
| Accept vs Content-Type | Desired formats vs. actual representation metadata |
| 200 | Check identity and business values as well |
| 201 vs 202 | Created resource vs. work accepted for later processing |
| 204 | Empty response body; no JSON decoding |
| Idempotency | Same intended effect upon identical repetition |
| Coverage oracle | Known expected IDs and multiplicities, not simply counts |
| Pending | No confirmed terminal outcome until separately observed |

**End of Lesson 1 -- REST APIs and HTTP Contracts for SDET.**

Reference: [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html).

