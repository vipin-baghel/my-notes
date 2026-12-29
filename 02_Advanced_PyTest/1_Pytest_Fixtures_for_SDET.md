# Day 2 -- Advanced Pytest for SDET 3 / GenAI Quality Engineer

## Lesson 1: Pytest Fixtures

### Learning objectives

By the end of this lesson, you should be able to:

- Explain what a fixture is and why an automation suite needs one.
- Write a first fixture and predict exactly when pytest calls it.
- Trace a test that uses more than one fixture.
- Choose a fixture scope without sharing mutable test data accidentally.
- Use `yield` and `try/finally` to release resources safely.
- Build a small returns-test setup and explain it in an SDET interview.

**Prerequisite:** Day 1 functions, dictionaries, and exception handling.  
**Setup:** Python 3.10+ and pytest. The examples use a fictional returns application and do not need a browser, database server, or API key.

Open a terminal in an empty practice folder. If pytest is not installed in your Python environment, run:

```bash
python -m pip install pytest
python -m pytest --version
```

Run each example in its own file using the command shown. Don't copy the transcript beneath a code block into the Python file.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 5. Practical exercise: Build a mini returns-test project

Write your own implementation in `test_returns_practice.py`. Use no live services. The policy includes day 30, excludes day 31, and rejects cancelled orders even at day 12. You're testing the fixtures as well as the business rule.

### Starter template

```python
import pytest


def is_returnable(order, window):
    # TODO: implement the synthetic returns rule
    raise NotImplementedError


@pytest.fixture(scope="session")
def return_window():
    # TODO: provide an integer so the shared policy value is immutable
    raise NotImplementedError


@pytest.fixture
def make_order():
    # TODO: return a factory creating a new dict on every call
    raise NotImplementedError


@pytest.fixture
def receipt_writer(tmp_path):
    # TODO: open a receipt file inside tmp_path, yield the handle,
    # and guarantee that the handle is closed.
    raise NotImplementedError


def test_last_allowed_day(make_order, return_window):
    # TODO: confirm that a delivered order at day 30 is returnable
    raise NotImplementedError


# TODO: add tests for day 31 and a cancelled order on day 12.
# TODO: add a test that mutates one record without changing another.
# TODO: add a receipt test that writes a line using receipt_writer.
```

### Expected behavior

- The five completed tests pass when run together.
- The 30/31 boundary cases differ for the stated reason, not due to unrelated fields.
- Two objects created by the factory are independent, even within one test.
- The receipt file is created only in that test's temporary directory and its handle is closed after use.
- Make a **scratch copy** of the receipt test with a deliberately failing assertion. Show teardown evidence (for example, a synthetic print of `handle.closed` after closing it), then remove the deliberate failure from your submission.

Try it yourself before checking the earlier worked labs for hints.

------------------------------------------------------------------------

## 6. Interview assessment

Try the quiz and explain your answers before checking the key.

### Multiple-choice questions

**Q1. What does `def test_example(order):` mean when `order` is a fixture?**

A. The test must call `order()` itself.  
B. Pytest provides the value from the fixture named `order`.  
C. Python creates an empty dictionary named `order`.  
D. `order` is only a type annotation.

**Q2. What is the default scope of a pytest fixture?**

A. Function  
B. Class  
C. Module  
D. Session

**Q3. One test and one dependency both request the same default fixture. How many times does pytest run that fixture for this test?**

A. Zero  
B. Once  
C. Twice  
D. Once per assertion

**Q4. A test fails an assertion after a yield fixture successfully provided its client. What normally happens?**

A. The fixture's teardown is skipped.  
B. The test automatically retries.  
C. Pytest resumes the fixture's teardown.  
D. The test is counted as skipped.

**Q5. What is wrong with a session-scoped dictionary that tests freely mutate?**

A. Dictionaries cannot be used as fixture values.  
B. It always creates a new dictionary.  
C. Changes may leak between tests that share that fixture instance.  
D. Session scope automatically freezes the dictionary.

**Q6. Which built-in fixture provides a test-specific temporary directory?**

A. `self`  
B. `tmp_path`  
C. `order_factory`  
D. `yield`

### Answer key

1. **B.** Pytest resolves fixture arguments by name and supplies their values.
2. **A.** The default is function scope.
3. **B.** The fixture value is cached for the current applicable test invocation.
4. **C.** A failed assertion does not prevent teardown of a fixture that already yielded.
5. **C.** Scope controls reuse, not mutability or isolation.
6. **B.** `tmp_path` provides a test-specific `Path` object.

### Conceptual interview questions

Answer in your own words:

1. Walk through how pytest runs a test that requests a fixture which itself requests another fixture. Where does the setup happen, and what do the functions receive?
2. In a Selenium suite, why might you share read-only configuration across a session but create a fresh page per test? What evidence would reveal leaking state?
3. Your API client is opened, but additional setup fails before `yield`. How do you keep the original setup error and still close the client?

------------------------------------------------------------------------

## 7. Lesson 1 pass criteria

- [ ] Explain the difference between a fixture definition and a fixture request.
- [ ] Predict setup order and explain caching within one test.
- [ ] Choose a scope for a mutable order, immutable configuration, and a page object.
- [ ] Explain teardown after a failed assertion versus after setup fails before yield.
- [ ] Complete the practical exercise with five passing tests and visible cleanup evidence.
- [ ] Score at least **5 out of 6** in the MCQ assessment.
- [ ] Answer the three conceptual interview questions clearly.

**Submit:** the completed Python file, the successful pytest output, one short excerpt from the intentional cleanup failure, and your three interview answers. Review those before moving to Lesson 2: Parametrization.

------------------------------------------------------------------------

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

**End of Lesson 1 -- Pytest Fixtures for SDET.**

Reference: [Official pytest fixture guide](https://docs.pytest.org/en/stable/how-to/fixtures.html).

