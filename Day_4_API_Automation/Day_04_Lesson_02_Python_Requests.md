# Day 4 -- API Automation for SDET 3 / GenAI Quality Engineer

## Lesson 2: Python Requests

### Learning objectives

By the end of this lesson, you should be able to:

- Prepare a GET request with query parameters and a POST request with a JSON body.
- Explain what a Session keeps, and give it a clear test lifecycle.
- Inspect the status, headers and JSON body without losing a documented error response.
- Distinguish timeouts, connection problems and malformed JSON from HTTP error responses.
- Add explicit connect and read timeouts and explain why they are not a whole-workflow deadline.
- Write a small testable returns client with a transport stub and exact output assertions.

**Prerequisite:** Day 4 Lesson 1 HTTP contracts; Day 1 dictionaries and exceptions.  
**Setup:** Python 3.10+ with Requests installed in your practice environment. None of the exercises uses an account, credentials or external API. The second example opens a temporary server on loopback; the first and third do not open any connection.

```bash
python -m pip install requests
python -c "import requests; print(requests.__version__)"
```

Save each example in the named file. Don't copy the output transcript into the source.

------------------------------------------------------------------------

## 1. What does a Requests client do?

A narrow client knows how to construct and send a request, and a test knows what the result is supposed to mean. For example, `lookup_order("ORD-101")` can assemble method, route, query and timeout. A test then checks that a 200 describes ORD-101 and a documented 404 includes a machine error code. Don't make the client silently turn a 404 into an empty dictionary or force all documented errors through a single assertion.

Requests separates three inputs:

| Keyword | Meaning | Typical use |
|---|---|---|
| `params=...` | Parameters encoded into the URL query | List filters or a lookup identifier if specified |
| `json=...` | JSON body encoded from a Python object | A reason for a synthetic create-return request |
| `data=...` | Other request content, often form fields or raw bytes | A form or custom body required by a contract |

A path segment and a query parameter are not interchangeable. Always follow route design: `/orders/ORD-101` and `/orders?id=ORD-101` can be entirely different endpoints. Avoid building query text by concatenating values; quotes, punctuation and spaces may change the encoded URL. Use `params` and assert what a parsed query means. Use `json` for a declared JSON request body rather than manually claiming that form data is JSON.

------------------------------------------------------------------------

## 2. Prepare your first request without sending it

Save as `01_prepare_requests.py`. The fake domain and ordinary request values never leave your process: `prepare_request` builds a prepared request, and the program never sends it.

```python
import json
from urllib.parse import parse_qs, urlsplit

import requests


with requests.Session() as session:
    session.headers["Accept"] = "application/json"
    get_request = requests.Request(
        "GET", "https://returns.invalid/orders", params={"status": "awaiting review"}
    )
    ready = session.prepare_request(get_request)
    query = parse_qs(urlsplit(ready.url).query)
    assert ready.method == "GET"
    assert query == {"status": ["awaiting review"]}
    assert ready.headers["Accept"] == "application/json"
    print(f"GET filter: {query['status'][0]}")

    post_request = requests.Request(
        "POST", "https://returns.invalid/returns",
        json={"order_id": "ORD-101", "reason": "wrong size"},
    )
    ready = session.prepare_request(post_request)
    assert ready.method == "POST"
    assert ready.headers["Content-Type"] == "application/json"
    payload = json.loads(ready.body)
    assert payload == {"order_id": "ORD-101", "reason": "wrong size"}
    print(f"POST {ready.headers['Content-Type']}: {payload['order_id']}")
```

Run `python 01_prepare_requests.py`. Expected:

```text
GET filter: awaiting review
POST application/json: ORD-101
```

### Understand each line

- `with requests.Session()` owns a reusable session and closes it on exit. A session can carry headers and cookies and reuse connections. A prepared request is not evidence that a server saw a request.
- Setting `Accept` on the session supplies a default for the requests prepared through it. It doesn't serialize a JSON body or prove what the server sends.
- `params` encodes each query value. `parse_qs` decodes the query into key-to-list mappings because the same key can occur more than once.
- `json=...` serializes the supplied dictionary and sets `Content-Type` if it was not already specified. These assertions compare decoded shape rather than incidental serialization details.
- Calling `session.prepare_request` applies the session's state to the request. Constructing the request object by itself doesn't make a connection.

### Pause and predict

If you replace `json={"reason": "wrong size"}` with `data={"reason": "wrong size"}`, will the outgoing body still be JSON? No: the dict is treated as form data. Check the prepared request's media type and shape before blaming a server for rejecting the input.

------------------------------------------------------------------------

## 3. Use a Session to inspect responses, not just submit requests

A session is useful for benign defaults and connection reuse. It is not the same thing as isolation. A session may retain a response cookie, and tests mutating shared headers or response state can affect one another. Prefer a fresh session per test or per identity when sharing would change the result. For immutable defaults, set them when creating the session. Use a context manager or a fixture with cleanup. On an approved real HTTPS service you'd keep certificate verification enabled; using plain HTTP here is local-only.

### 3.1 Choose assertions in order

1. **Status:** Did the expected protocol path occur? Assert 200 if 200 is the contract; a generic success property can permit other outcomes.
2. **Representation:** Does `Content-Type` describe acceptable JSON? The contract may allow a charset parameter, but don't blindly allow other media types.
3. **Business fields:** Does the body match expected identity and state? For errors, assert the documented machine reason rather than incidental text.
4. **No-content:** For a documented `204`, check the empty body; don't call `response.json()`.

### 3.2 Try a small loopback interaction

Save as `02_session_lookup.py`. The local test fixture serves one order, a no-content probe, and the ordinary missing-order response. It binds only to the loopback interface and shuts down after the test.

```python
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from threading import Thread
from urllib.parse import parse_qs, urlsplit

import requests


class OrdersHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        parsed = urlsplit(self.path)
        if parsed.path == "/empty":
            self.send_response(204)
            self.end_headers()
            return
        ids = parse_qs(parsed.query).get("id", [])
        if parsed.path == "/orders" and ids == ["ORD-101"]:
            status = 200
            payload = {"order_id": "ORD-101", "status": "delivered"}
        else:
            status = 404
            payload = {"error": {"code": "ORDER_NOT_FOUND"}}
        wire = json.dumps(payload).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(wire)))
        self.end_headers()
        self.wfile.write(wire)

    def log_message(self, *_args):
        pass


with ThreadingHTTPServer(("127.0.0.1", 0), OrdersHandler) as server:
    worker = Thread(target=server.serve_forever, daemon=True)
    worker.start()
    try:
        base = f"http://127.0.0.1:{server.server_port}"
        with requests.Session() as session:
            session.trust_env = False  # keep this loopback exercise independent of proxies
            session.headers["Accept"] = "application/json"
            found = session.get(base + "/orders", params={"id": "ORD-101"}, timeout=(1, 2))
            assert found.status_code == 200
            media = found.headers["Content-Type"].split(";", 1)[0].strip().lower()
            assert media == "application/json"
            assert found.json() == {"order_id": "ORD-101", "status": "delivered"}
            print("200 delivered ORD-101")

            missing = session.get(base + "/orders", params={"id": "ORD-404"}, timeout=(1, 2))
            assert missing.status_code == 404
            assert missing.json()["error"]["code"] == "ORDER_NOT_FOUND"
            print("404 ORDER_NOT_FOUND")

            empty = session.get(base + "/empty", timeout=(1, 2))
            assert empty.status_code == 204
            assert empty.content == b""
            print("204: empty body")
    finally:
        server.shutdown()
        worker.join()
```

Run `python 02_session_lookup.py`. Expected:

```text
200 delivered ORD-101
404 ORDER_NOT_FOUND
204: empty body
```

### Understand each line

- The fake server decodes path and query separately and echoes only fixed synthetic data. Port zero asks the operating system for an available port.
- `timeout=(1, 2)` supplies separate connect and read limits. It is not a stopwatch for the entire interaction, redirects, or multi-request workflow.
- The client inspects status before interpretation, and normalizes only the media type's optional parameter form. It checks exact identity in the decoded JSON.
- The expected 404 is a usable HTTP response. Calling `raise_for_status()` before its test assertions would interrupt that ordinary negative branch.
- A 204 intentionally has no content. Parsing it as JSON would raise a JSON decode error, not reveal a fake server regression.
- `finally` shuts down the fixture even if a test assertion fails. Each session is closed when its block exits.

### Pause and predict

What if you replace the first `assert found.status_code == 200` with just `found.json()`? A JSON-formatted error or wrong record might decode successfully. Parsing is evidence of syntax, not status or correctness.

------------------------------------------------------------------------


## 4. Separate HTTP responses from transport failures

Requests normally returns a response object for HTTP statuses, including 4xx and 5xx. In a success-only operation, a deliberately placed `raise_for_status()` can turn a 4xx or 5xx into an `HTTPError`. It does not enforce an exact status code or verify application state. A test for an ordinary documented error often needs the original response to assert its business code. Don't discard its body or merge transport and HTTP in the same exception report.

| Observation | What you know | What you cannot conclude automatically |
|---|---|---|
| Response status 503 | A server or intermediary supplied an HTTP error response | Which component failed or whether a mutation applied |
| `Timeout` exception | A relevant transport time limit was exceeded | A status code or whether the server accepted an operation |
| `ConnectionError` exception | A connection-related issue occurred | A valid 500 response or a business rejection |
| JSON decode error | Body failed JSON decoding | Whether JSON was required, e.g. 204 promises no body |

### 4.1 Timeouts are not a total deadline

Use explicit limits. A connect timeout applies while establishing a connection. A read timeout concerns waiting for bytes, not how long all bytes, redirects, attempts and processing collectively take. For a series of requests, define one overall deadline with a monotonic clock and have follow-up actions respect the remaining budget. A suite may also have a test-runner limit; that doesn't replace a clear HTTP client policy.

Do not generate live failures to exercise error handling. Inject a tiny fake session that records arguments and returns a chosen safe fixture or raises a specific Requests exception. You can prove classification immediately without sleeping or a live target.

### 4.2 A narrow client with an injected session

Save as `03_predictable_client.py`.

```python
import requests


class OrderTransportError(RuntimeError):
    pass


class OrdersClient:
    def __init__(self, session, base_url):
        self.session = session
        self.base_url = base_url.rstrip("/")

    def lookup(self, order_id):
        try:
            return self.session.get(
                self.base_url + "/orders",
                params={"id": order_id},
                timeout=(1, 2),
                allow_redirects=False,
            )
        except requests.exceptions.Timeout as cause:
            raise OrderTransportError("order lookup timed out") from cause
        except requests.exceptions.ConnectionError as cause:
            raise OrderTransportError("could not connect to order service") from cause


class StubSession:
    def __init__(self, outcome):
        self.outcome = outcome
        self.calls = []

    def get(self, url, **kwargs):
        self.calls.append((url, kwargs))
        if isinstance(self.outcome, Exception):
            raise self.outcome
        return self.outcome


synthetic_404 = {"status": 404, "error": "ORDER_NOT_FOUND"}
session = StubSession(synthetic_404)
client = OrdersClient(session, "https://returns.invalid/")
assert client.lookup("ORD-404") is synthetic_404
assert session.calls == [(
    "https://returns.invalid/orders",
    {"params": {"id": "ORD-404"}, "timeout": (1, 2), "allow_redirects": False},
)]
print("documented HTTP response retained")

for cause, expected in [
    (requests.exceptions.ReadTimeout("synthetic"), "order lookup timed out"),
    (requests.exceptions.ConnectionError("synthetic"), "could not connect to order service"),
]:
    stub = StubSession(cause)
    client = OrdersClient(stub, "https://returns.invalid")
    try:
        client.lookup("ORD-101")
    except OrderTransportError as error:
        assert error.__cause__ is cause
        assert str(error) == expected
        assert len(stub.calls) == 1
        print(error)
    else:
        raise AssertionError("expected a classified transport exception")
```

Run `python 03_predictable_client.py`. Expected:

```text
documented HTTP response retained
order lookup timed out
could not connect to order service
```

### Understand each line

- The session owner constructs and closes a real session. Injection lets this client use a fake in tests without opening a connection.
- The call passes an exact query and timeout. Disabling redirects lets the test observe the first response rather than accidentally checking a different interaction.
- The documented HTTP outcome is returned unchanged. The stub uses a dict as a distinguishable stand-in; the actual HTTP example provided a real `Response` object.
- An unavailable transport is translated with exception chaining. This preserves the cause while giving the caller a useful failure class. Avoid logging headers, tokens or customer data to explain a timeout.
- The original errors are intentionally raised by `StubSession`. With `Timeout` caught first, a `ConnectTimeout` that also belongs to the connection-error class is labeled consistently. The log proves a timeout didn't cause a hidden second attempt.

### 4.3 Pause and predict: should you retry?

If a read transiently fails, a documented, authorized policy might allow a limited retry. Make attempts, final result and deadline observable. A write that times out might already have succeeded; use an operation-status contract or documented idempotency mechanism when available. When you cannot confirm what happened, report it as unknown instead of resending the same mutation by default. More attempts should not turn missing evidence into “passed.”

------------------------------------------------------------------------

## 5. Practical exercise: write a filtered order-list wrapper

Work in `requests_practice.py`. Use a recording stub like the one above, with requests retained in its calls list. Nothing should contact a real API. The client lists synthetic orders by `status` and `region` and returns the original documented HTTP response. Distinguish transport failures and preserve the original exception. No retry is required.

### Starter template

```python
import requests


class ListTransportError(RuntimeError):
    pass


def list_orders(session, base_url, status, region):
    # TODO: GET /orders with query params and timeout=(1, 2).
    # TODO: disable redirects so the first response can be asserted.
    # TODO: translate Timeout and ConnectionError, preserving their causes.
    raise NotImplementedError


class RecordingSession:
    def __init__(self, outcome):
        self.outcome = outcome
        self.calls = []

    def get(self, url, **options):
        # TODO: record the exact call; raise exception or return the outcome.
        raise NotImplementedError


# TODO: prove route/query/timeout/redirect settings.
# TODO: retain a synthetic 404 and separate timeout from connection failure.
# TODO: confirm the timeout records only one attempt.
```

### Expected behavior

- Calling with `"delivered"` and `"North East"` records a GET to `/orders` and the two expected `params` entries. The space stays part of the value.
- The recorded timeout is `(1, 2)` and redirects are disabled.
- Synthetic 200 and 404 are returned unchanged and asserted separately.
- A simulated read timeout raises `ListTransportError` with the original `ReadTimeout` and one recorded request. A different connection error gives a separate explanation and preserves its own cause.
- Run `python requests_practice.py`. Completed assertions end without a traceback and do not contact the fake domain. Print a success line only after all of the above checks.

------------------------------------------------------------------------

## 6. Interview assessment

Attempt these before reading the key.

### Multiple-choice questions

**Q1. Which keyword supplies properly encoded URL query arguments?**

A. `params`  
B. `json`  
C. `headers`  
D. `timeout`

**Q2. What does `Session.prepare_request(...)` do in Example 1?**

A. Sends a live GET  
B. Applies relevant session state to a prepared request without sending it  
C. Waits for the server to issue a cookie  
D. Converts all body formats to JSON

**Q3. When can you assert a negative response's status and error code directly?**

A. Never, because Requests discards 4xx bodies  
B. Only by disabling exceptions globally  
C. When the HTTP response is received and the client preserves it  
D. Any timeout automatically provides the status

**Q4. What does `timeout=(1, 2)` mean?**

A. A one-second connect limit and a two-second read limit  
B. Exactly three seconds from start to finish  
C. One retry followed by two retries  
D. Two seconds to finish all workflow attempts

**Q5. What if a legitimate response is 204 with no bytes?**

A. `.json()` must produce an empty dict  
B. The endpoint is broken if JSON decoding fails  
C. Assert no content; do not decode JSON  
D. The next retry will provide the missing body

**Q6. Why inject a recording stub for the timeout case?**

A. It confirms the actual endpoint was down  
B. It checks arguments and failure handling without real networking  
C. It confirms a request reached the backend  
D. It forces you to wait for a real timeout

### Answer key

1. **A.** Params encodes query arguments; JSON supplies a request body.
2. **B.** Preparation is not transmission.
3. **C.** A documented 404 can be the expected protocol outcome.
4. **A.** Neither limit is the complete end-to-end deadline.
5. **C.** An intentionally empty 204 is not invalid API behavior.
6. **B.** The stub controls observations without a live network.

### Conceptual interview questions

1. Sketch where you would own and close Sessions in a pytest suite with separate identities. Which state can persist, and how would you detect it leaking between tests?
2. Contrast a 503 response, a connection failure, and malformed JSON under a 200. What evidence would you report for each and why?
3. A creation request times out. Explain why a generic retry wrapper is risky, how you would check outcome, and what a recording stub can and cannot verify.

------------------------------------------------------------------------

## 7. Lesson 2 pass criteria

- [ ] Explain `params`, `json`, `data` and Session ownership.
- [ ] Predict the prepared URL or body and check exact shape.
- [ ] Preserve and assert a documented 404; handle 204 separately.
- [ ] Explain connect/read limits and how a workflow deadline differs.
- [ ] Complete the independent wrapper with deterministic transport tests.
- [ ] Score at least **5 out of 6** on the MCQs and answer all three interview questions.

**Submit:** your exercise file, assertion outcomes, and open-question answers. Review before Lesson 3: API Authentication.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| `params` | Encodes URL query values |
| `json` | Serializes an object as JSON; differs from form/byte data |
| Session | Default headers, cookie state, connection reuse and clear ownership |
| Status before decoding | Decide between success, documented errors and no content |
| Timeout tuple | Connect and read limits; not a whole-workflow deadline |
| Exception chaining | Preserve underlying transport evidence |
| Recording stub | Inspect calls and classify failures without real I/O |
| Write retry | A missing response does not prove no effect occurred |

**End of Lesson 2 -- Python Requests for SDET.**

References: [Requests Quickstart](https://requests.readthedocs.io/en/stable/user/quickstart/) · [Requests Advanced Usage](https://requests.readthedocs.io/en/stable/user/advanced/).

