# 1. Fixtures and cleanup

[Previous](../01_Python%20fundamentals/SDET_Practical_Assignment_and_Assessment_Revised.md) · [Day 2 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Pytest_Parametrization.md)

## Why does pytest pass an order into a function nobody called directly?

A **fixture** prepares something a test needs. Pytest reads the parameter names of the test, finds matching fixtures and supplies their values. Think of a test that changes an order from delivered to cancelled. The next test needs its own starting state.

| What you observe | How to interpret it |
|---|---|
| `def test_cancel(order)` | The parameter requests a fixture named order. Pytest runs the setup before entering the test. |
| Two fixtures need the same order during this test | Under the usual function scope they receive the same cached object for that test. |
| The test fails after a fixture yields a client | Pytest still runs the registered cleanup for that fixture. Check that the client closes. |

**Try it yourself**

One test changes a shared dictionary and another fails only when run second. How would you investigate?

**Check your reasoning**

Run them separately and together. Check the fixture scope and where the dictionary is created. Returning the same global dictionary from a function-scoped fixture still shares mutable data.

### A sample interview answer

> I use fixtures for setup and cleanup, and choose the narrowest scope that meets the test’s needs. I create fresh mutable data per test. When a fixture acquires a resource, I put cleanup near acquisition and test what happens on failure.

---

## Worked examples

Follow the print statements around yield. Setup runs before the test. Code after yield runs during teardown. If setup fails before reaching yield, that part cannot run, so protect partially acquired resources as well.

**Prerequisites** — Day 1 functions, dictionaries, and exception handling.

**Setup** — Python 3.10+ and pytest. The examples use a fictional returns application and do not need a browser, database server, or API key.

Open a terminal in an empty practice folder. If pytest is not installed in your Python environment, run:

```bash
python -m pip install pytest
python -m pytest --version
```

Run each example in its own file using the command shown. Don't copy the transcript beneath a code block into the Python file.

## 1. What is a fixture?

A **fixture** prepares something a test needs. That might be a dictionary representing an order, a browser page, or a database connection. It can also clean up after the test. The test requests the fixture by name and focuses on the behavior it is trying to prove.

Think of it as a QA lab station. Before each tester arrives, someone sets up the test data. The tester performs the check. Afterward, the station is reset so the next tester does not inherit the previous tester's changes.

### QA example: two tests with repeated setup

Here are two cases for a fictional policy: delivered orders can be returned from day 0 through day 30, inclusive. Cancelled orders are not returnable.

Save as `test_01_without_fixtures.py`.

```python
def is_returnable(order):
    return order["status"] == "delivered" and 0 <= order["age_days"] <= 30

def test_delivered_order_is_returnable():
    order = {"order_id": "O-101", "status": "delivered", "age_days": 12}
    assert is_returnable(order) is True

def test_cancelled_order_is_not_returnable():
    order = {"order_id": "O-101", "status": "delivered", "age_days": 12}
    order["status"] = "cancelled"
    assert is_returnable(order) is False
```

Run `python -m pytest -q test_01_without_fixtures.py`. Expected: **2 passed**.

This is fine at two tests. With 50 cases, however, every copy of that default record is a place to update when the application adds a required field. The common **setup** belongs in a fixture. The change that makes the second test different, `order["status"] = "cancelled"`, belongs in the test where the reader can see why it should fail the eligibility rule.

## 2. Your first fixture: definition, request, and execution

Save as `test_02_first_fixture.py`.

```python
import pytest

def is_returnable(order):
    return order["status"] == "delivered" and 0 <= order["age_days"] <= 30

@pytest.fixture
def order():
    print("SETUP: create a new order")
    return {"order_id": "O-101", "status": "delivered", "age_days": 12}

def test_cancelled_order_is_not_returnable(order):
    print("TEST: cancel this order")
    order["status"] = "cancelled"
    assert is_returnable(order) is False

def test_delivered_order_is_returnable(order):
    print("TEST: check an unchanged order")
    assert order["status"] == "delivered"
    assert is_returnable(order) is True
```

Run `python -m pytest -s -q test_02_first_fixture.py`. The `-s` option lets you see the print statements. Ignoring pytest’s progress dots and timing, the sequence is:

```text
SETUP: create a new order
TEST: cancel this order
SETUP: create a new order
TEST: check an unchanged order
2 passed
```

### Understand each line

- `@pytest.fixture` registers the function as a fixture. It is not a test case.
- `def test_...(order):` asks pytest for the fixture named `order`.
- Pytest calls the fixture and supplies its returned dictionary to the test's `order` parameter.
- The default scope is **function**, so the second test gets a new dictionary. The first test's cancellation does not carry over.

Compare this to Day 1: Pytest is not finding a dictionary by magic. It is calling a named function and passing its returned object as an argument on your behalf.

### Pause and predict

What happens if both tests request `order` but you spell it `orders` in one test signature? That test reports a missing-fixture **setup error**, not an ordinary failed assertion. Its test body never receives the order and never runs. Rename the parameter back to `order`; do not call `order()` from inside the test to work around fixture discovery.

## 3. The four fixture concepts you will use most

### 3.1 Dependencies: one fixture can request another

Save as `test_03_fixture_dependencies.py`.

```python
import pytest

@pytest.fixture
def order():
    print("SETUP: order")
    return {"order_id": "O-101", "age_days": 30}

@pytest.fixture
def checkout_request(order):
    print("SETUP: checkout request")
    return {"order": order, "channel": "web"}

def test_checkout_uses_the_original_order(order, checkout_request):
    print("TEST: check the request")
    assert checkout_request["order"] is order
    assert checkout_request["order"]["age_days"] == 30
```

Run `python -m pytest -s -q test_03_fixture_dependencies.py`.

```text
SETUP: order
SETUP: checkout request
TEST: check the request
1 passed
```

The nested dependency and the test both requested `order`. It ran **once for that test**, and both received the same object. The `is` assertion tests identity, a distinction you used when learning objects in Day 1. The key distinction: a default fixture is fresh **between tests**, not recreated for every reference **inside** one test.

Visualize the dependency:

```text
order → checkout_request
  └──────────┴────────→ test
```

### 3.2 Scope: decide how long a fixture value can be reused

| Scope | Typical lifetime | Example |
|---|---|---|
| `function` | One test invocation, including one parameterized case | A mutable order or a browser page |
| `class` | Tests in a class for an applicable fixture instance | An expensive class-specific read-only resource |
| `module` | Tests in one Python file | A read-only snapshot used by one module |
| `package` | Tests in an applicable package | A package-level service fixture |
| `session` | A test-run session in the current worker process | Flat, immutable run configuration |

A session fixture can save setup time, but it does not make its data immutable. Suppose you changed the `order` fixture in Section 2 to `@pytest.fixture(scope="session")` and ran those two examples in the shown order. The second test could see the first test's cancellation and fail. Reverse the order and the same pair may pass. **That is test pollution.** Prefer a narrow scope unless there's a measured reason to share setup.

**Practical design:** Give a test run one read-only base URL if appropriate, but create fresh mutable order records per test. If several pytest workers run in separate processes, do not assume a session fixture is a single global instance across workers. Also, a broad fixture cannot depend on a shorter-lived one: a session fixture cannot request a function-scoped `order`.

### 3.3 return vs. yield: setup, test, teardown

Save as `test_04_fixture_cleanup.py`.

```python
import pytest

class FakeOrderClient:
    def __init__(self):
        self.closed = False

    def get_order(self):
        return {"status": "delivered"}

    def close(self):
        self.closed = True
        print("TEARDOWN: close order client")

@pytest.fixture
def client():
    print("SETUP: open order client")
    connection = FakeOrderClient()
    try:
        yield connection
    finally:
        connection.close()

def test_client_reads_order(client):
    print("TEST: read order")
    assert client.get_order()["status"] == "delivered"
```

Run `python -m pytest -s -q test_04_fixture_cleanup.py`. You should see:

```text
SETUP: open order client
TEST: read order
TEARDOWN: close order client
1 passed
```

Think of `yield` as **pause and hand the resource to the test**. When the test finishes, pytest resumes the fixture so it can clean up. To prove cleanup is not tied to a pass, temporarily change the expected status to `"cancelled"`. The run should fail, and you should **still** see the teardown line. Restore the real assertion after trying it.

### 3.4 What if setup itself fails?

There is an important difference between a failing **test** and failing **setup**. If a fixture raises before reaching `yield`, pytest does not enter an ordinary teardown section written after that yield. Python's `finally` still runs when an error occurs **inside its own try block**. Put protection around the additional setup as soon as you acquire the resource:

```python
@pytest.fixture
def ready_client():
    connection = FakeOrderClient()
    try:
        # Put additional setup that may fail in this protected block.
        if connection.get_order()["status"] != "delivered":
            raise RuntimeError("training fixture did not start correctly")
        yield connection
    finally:
        connection.close()
```

Add this example to the cleanup file if you want to use it. It reuses `pytest` and `FakeOrderClient` from that file. A failure inside the guard is reported as a setup error; the test body is not reached, and the client is still closed. Don't catch an exception simply to let a broken test proceed. Use Day 1 exception handling to release resources and preserve the original error.

## 4. Two practical patterns: temporary files and fixture factories

### 4.1 Use a built-in fixture before writing your own

Save as `test_05_temporary_receipt.py`.

```python
def test_write_receipt(tmp_path):
    file = tmp_path / "receipt.txt"
    file.write_text("O-101: refund received\n", encoding="utf-8")

    assert file.read_text(encoding="utf-8") == "O-101: refund received\n"
```

Run `python -m pytest -q test_05_temporary_receipt.py`. Expected: **1 passed**. Pytest supplies `tmp_path` as a `pathlib.Path` for a test-specific temporary directory. That's better than both tests writing `receipt.txt` to a shared working directory. The operating cleanup schedule for temporary directories is separate; this fixture gives you isolation, not a promise that every file disappears the instant the test ends.

### 4.2 Use a factory when one test needs several independent records

Save as `test_06_order_factory.py`.

```python
import pytest

@pytest.fixture
def make_order():
    def build(order_id, *, age_days=12, status="delivered"):
        return {"order_id": order_id, "age_days": age_days, "status": status}

    return build

def test_factory_makes_separate_records(make_order):
    last_day = make_order("O-101", age_days=30)
    next_day = make_order("O-102", age_days=31)

    last_day["status"] = "cancelled"
    assert next_day["status"] == "delivered"
    assert last_day["age_days"] == 30
    assert next_day["age_days"] == 31
```

Run `python -m pytest -q test_06_order_factory.py`. Expected: **1 passed**. Pytest injects the function returned by `make_order`; the test then calls that **factory function** twice. This is not the same as calling the fixture itself by hand. The values that define the example stay visible at the call sites.

**SDET applications:** A Selenium fixture can create and later close a browser or page; an API client fixture can create a scoped session and close it; a GenAI evaluation test can receive a frozen policy snapshot and a fresh result buffer. In real suites, avoid writing to shared or production resources from a fixture just because it is available.

## Quick revision sheet

| Concept | Remember |
|---|---|
| `@pytest.fixture` | Registers reusable test setup |
| `def test_x(order):` | Requests the fixture named `order` |
| Fixture dependency | A fixture can request another fixture by name |
| Default scope | Fresh value for each test invocation |
| Caching | Requests for the same fixture within one test normally share one value |
| `return` | Supply a prepared value |
| `yield` | Supply a value, then resume for teardown |
| `try/finally` | Protect an acquired resource even if later setup fails |
| `tmp_path` | Per-test temporary directory for file scenarios |
| Fixture factory | Build fresh records on demand inside one test |

Reference: [Official pytest fixture guide](https://docs.pytest.org/en/stable/how-to/fixtures.html).

[Open the assignment and quiz](Practice.md#lesson-1)

[Previous](../01_Python%20fundamentals/SDET_Practical_Assignment_and_Assessment_Revised.md) · [Day 2 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Pytest_Parametrization.md)

