# Practice

[Day 1 · Python fundamentals for SDETs](README.md)

- [Lesson 1 · Object-oriented programming in Python](#lesson-1)
- [Lesson 2 · Functions, closures and decorators](#lesson-2)
- [Lesson 3 · Iterators and generators](#lesson-3)
- [Lesson 4 · Exception handling for test automation](#lesson-4)
- [Lesson 5 · Choosing Python collections](#lesson-5)
- [Lesson 6 · Python coding interview patterns](#lesson-6)
- [Lesson 7 · Day 1 capstone — audit a QA run](#lesson-7)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review Object-oriented programming in Python](1_Python_OOP_for_SDET.md)

### Build a mini automation framework class

Create a Python class named `BaseTest` with these requirements:

1.  A class variable named `framework_name` with the value
    `"PyTest Framework"`.
2.  A constructor that accepts a browser name.
3.  An instance variable named `browser`.
4.  An instance method named `start_test()` that prints the browser
    name.
5.  A class method named `get_framework_name()`.
6.  A static method named `validate_status_code(status_code)` that
    returns `True` for status code `200`, and `False` otherwise.

Create two objects:

-   `test1` using Chrome.
-   `test2` using Firefox.

Call the required methods.

<details>
<summary>Compare with the worked solution</summary>

```python
class BaseTest:
    framework_name = "PyTest Framework"

    def __init__(self, browser):
        self.browser = browser

    def start_test(self):
        print(self.browser)

    @classmethod
    def get_framework_name(cls):
        return cls.framework_name

    @staticmethod
    def validate_status_code(status_code):
        return status_code == 200

test1 = BaseTest("Chrome")
test2 = BaseTest("Firefox")

test1.start_test()
test2.start_test()

print(BaseTest.get_framework_name())
print(BaseTest.validate_status_code(200))
print(BaseTest.validate_status_code(404))
```

</details>

#### Expected behavior

Your implementation should demonstrate that:

-   Each object stores its own browser.
-   The class method returns the framework name.
-   The static method validates a status code without needing an object.

Add checks for both objects and for status 404.

### Quiz

**1. What is the difference between a class and an object?**
- A. They are exactly the same
- B. A class is a blueprint; an object is its instance
- C. An object is a blueprint; a class is its instance
- D. A class only stores variables

**2. What is the purpose of `self` in Python?**
- A. It creates a class
- B. It refers to the current object
- C. It is a Python keyword
- D. It initializes the Python interpreter

**3. What does `__init__` do?**
- A. Destroys an object
- B. Initializes an object's attributes
- C. Creates inheritance
- D. Makes a method private

**4. Which OOP pillar allows a child class to reuse parent-class functionality?**
- A. Encapsulation
- B. Polymorphism
- C. Inheritance
- D. Abstraction

**5. Which OOP concept lets different classes implement the same method differently?**
- A. Encapsulation
- B. Polymorphism
- C. Inheritance
- D. Abstraction

**6. What does `@staticmethod` do?**
- A. Automatically passes `self`
- B. Automatically passes `cls`
- C. Defines a method without automatic `self` or `cls`
- D. Makes a method abstract

<details>
<summary>Answer key and explanations</summary>

1. **B.** Each instance has its own state.
2. **B.** Python supplies the instance to a bound instance method.
3. **B.** The object exists when its initializer runs.
4. **C.** A subclass can reuse behavior from a parent.
5. **B.** Different page objects can respond to the same method call.
6. **C.** A static method receives only the arguments you supply.

</details>

### Answer aloud

Answer in your own words:

1.  What is the difference between inheritance and polymorphism? Give an
    example from a Selenium automation framework.

    **Answer:** Inheritance allows a child class to reuse and extend
    functionality from a parent class. For example, a `LoginPage` or
    `DashboardPage` can inherit common methods such as `open_url()` from
    `BasePage`. Polymorphism allows classes to implement the same method
    differently. For example, `ChromePage` and `FirefoxPage` can both
    provide `open_browser()`, but each implementation starts its own
    browser.

2.  Why would you use abstraction in an automation framework?

    **Answer:** Abstraction exposes only the essential operations and hides
    implementation details. In an automation framework, an abstract
    `BaseValidator` can require every validator to implement `validate()`,
    while API, UI, and AI validators use different internal logic. This
    creates a consistent interface and makes it easier to add or replace
    validator implementations.

3.  What is the difference between `self`, `cls`, and a static method?

    **Answer:** `self` refers to the current instance and is used by
    instance methods to access or change instance data. `cls` refers to the
    class and is used by class methods to access or change class-level data.
    A static method receives neither `self` nor `cls`; it behaves like a
    utility function grouped inside the class and does not depend on instance
    or class state.

### Self-assessment

Explain which data belongs to each object. Show that changing one browser leaves the other unchanged.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Functions, closures and decorators](2_Python_Functions_Closures_Decorators_for_SDET.md)

### Five coding tasks

Complete these five problems independently.

### Task 1: Closure

Implement `make_multiplier(factor)`. It should return a function that
multiplies a supplied number by `factor`.

```python
double = make_multiplier(2)
print(double(10))  # 20
```

### Task 2: Logging decorator

Implement:

```python
@log_execution
def test_login():
    return "PASS"
```

Requirements:

-   Print the function name.
-   Print start and finish messages.
-   Return the original result.
-   Re-raise exceptions.
-   Use `functools.wraps`.

### Task 3: Retry decorator

Implement:

```python
@retry(attempts=3)
def call_api():
    ...
```

Requirements:

-   Retry only `TimeoutError`.
-   Stop after three attempts.
-   Re-raise the final exception.

### Task 4: Property validation

Create a `TestConfig` class.

Requirements:

-   Have a `timeout` property.
-   Accept only positive numbers.
-   Raise `TypeError` for invalid data types.
-   Raise `ValueError` for zero or negative values.

### Task 5: PyTest validation

Write three PyTest test cases to verify:

-   Decorated function returns the correct value.
-   Original function name is preserved.
-   Exceptions are not swallowed.

<details>
<summary>Previously completed solution</summary>

```python
from functools import wraps

import pytest

def make_multiplier(factor):
    def multiply(number):
        return number * factor

    return multiply

def log_execution(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"[START] {func.__name__}")

        try:
            result = func(*args, **kwargs)
            print(f"[PASS] {func.__name__}")
            return result

        except Exception as error:
            print(f"[FAIL] {func.__name__}: {error}")
            raise

        finally:
            print(f"[END] {func.__name__}")

    return wrapper

def retry(attempts=3):
    if isinstance(attempts, bool) or not isinstance(attempts, int):
        raise TypeError("attempts must be an integer")

    if attempts < 1:
        raise ValueError("attempts must be at least 1")

    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, attempts + 1):
                try:
                    return func(*args, **kwargs)
                except TimeoutError:
                    if attempt == attempts:
                        raise

        return wrapper

    return decorator

class TestConfig:
    __test__ = False  # Configuration helper. Pytest should only collect the tests below.

    def __init__(self, timeout):
        self.timeout = timeout

    @property
    def timeout(self):
        return self._timeout

    @timeout.setter
    def timeout(self, value):
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise TypeError("Timeout must be a number")

        if value <= 0:
            raise ValueError("Timeout must be positive")

        self._timeout = value

@log_execution
def decorated_function():
    return "decorated result"

def test_decorated_function_returns_value():
    assert decorated_function() == "decorated result"

def test_original_function_name_is_preserved():
    assert decorated_function.__name__ == "decorated_function"

def test_exceptions_are_not_swallowed():
    @log_execution
    def failing_test():
        raise TimeoutError("temporary failure")

    with pytest.raises(TimeoutError, match="temporary failure"):
        failing_test()
```
</details>

### Quiz

**1. What does `*args` collect?**
- A. Dictionary
- B. Tuple
- C. List
- D. Set

**2. What does `**kwargs` collect?**
- A. Tuple
- B. List
- C. Dictionary
- D. Set

**3. What is a closure?**
- A. A class method
- B. An inner function retaining enclosing-scope values
- C. A loop
- D. An exception

**4. What is the purpose of `functools.wraps`?**
- A. Retry functions
- B. Preserve function metadata
- C. Create classes
- D. Handle exceptions

**5. Which syntax applies a decorator?**
- A. `#decorator`
- B. `$decorator`
- C. `@decorator`
- D. `&decorator`

**6. Which decorator controls attribute access?**
- A. `@staticmethod`
- B. `@property`
- C. `@classmethod`
- D. `@wraps`

**7. What should a retry decorator ideally catch?**
- A. Every exception
- B. Only selected transient exceptions
- C. Syntax errors
- D. All assertion failures

**8. What should a reusable wrapper preserve?**
- A. Only the function name
- B. Only printed output
- C. Arguments and return value
- D. Only global variables

<details>
<summary>Answer key and explanations</summary>

1. **B.** `*args` collects additional positional arguments into a tuple.
2. **C.** `**kwargs` collects additional keyword arguments into a dictionary.
3. **B.** A closure retains access to variables from its enclosing scope.
4. **B.** `wraps` preserves metadata such as the original function name and
    docstring.
5. **C.** The `@decorator` syntax.
6. **B.** `@property`.
7. **B.** Selected transient exceptions, such as timeouts or temporary
    connection failures.
8. **C.** Arguments, return values, and useful function metadata.

</details>

### Answer aloud

Explain these concepts in your own words:

1.  How does a decorator work internally?
2.  What is the difference between a nested function and a closure?
3.  Why do decorators use `*args` and `**kwargs`?
4.  Why is `functools.wraps` important for test reporting?
5.  Give one suitable and one unsuitable use case for retry decorators.
6.  How can `@property` improve an automation framework?

<details>
<summary>Previously completed answers</summary>

1.  **Decorator:** A decorator receives the original callable, defines a
    wrapper that adds behavior, and returns the wrapper. Calling the
    decorated name invokes the wrapper, which forwards arguments to the
    original callable and returns or modifies the result.

2.  **Nested function versus closure:** A nested function is defined inside
    another function. It becomes a closure when it retains access to variables
    from the enclosing scope after the outer function has returned.

3.  **Using `*args` and `**kwargs`:** They let a wrapper accept and forward
    arbitrary positional and keyword arguments, so the decorator works with
    functions that have different signatures.

4.  **Using `functools.wraps`:** It copies metadata such as the original
    function name and docstring onto the wrapper. Test reports and logs can
    then identify the real test function rather than `wrapper`.

5.  **Retry use cases:** Suitable: retry a temporary API `TimeoutError`.
    Unsuitable: retry assertion failures or permanent input-validation errors,
    because those indicate real test or application defects.

6.  **Using `@property`:** It provides attribute-like access while centralizing
    validation and computed logic. This can prevent invalid framework settings,
    such as a timeout that is not positive.

</details>

### Self-assessment

Your previously recorded checklist

-   [x] Explain `*args` and `**kwargs`.
-   [x] Explain closures with a working example.
-   [x] Implement a decorator from scratch.
-   [x] Explain `functools.wraps`.
-   [x] Implement a retry decorator.
-   [x] Create a validated property.
-   [x] Score at least 6/8 in the knowledge check.
-   [x] Complete at least 4 of the 5 coding tasks.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Iterators and generators](3_Python_Iterators_and_Generators_for_SDET.md)

### Reusable test data streaming utility

Create a file named `test_data_stream.py` with these functions:

1.  `generate_test_ids(count)` --- yields IDs such as `TEST-0001`.
2.  `generate_test_users(count)` --- yields user dictionaries.
3.  `filter_failed_results(results)` --- yields only failed results.
4.  `batch_records(records, batch_size)` --- yields batches and
    validates the batch size.
5.  `read_error_lines(file_path)` --- yields lines containing `ERROR`.

Suggested project structure:

```text
day1_lesson3/
    test_data_stream.py
    test_data_stream_test.py
    sample.log
```

Suggested validation tests:

```python
from test_data_stream import (
    generate_test_ids,
    generate_test_users,
    filter_failed_results,
    batch_records,
)

def test_generate_test_ids():
    assert list(generate_test_ids(3)) == [
        "TEST-0001",
        "TEST-0002",
        "TEST-0003",
    ]

def test_generate_test_users():
    users = list(generate_test_users(2))
    assert len(users) == 2
    assert users[0]["user_id"] == 1

def test_filter_failed_results():
    results = [
        {"name": "login", "status": "PASS"},
        {"name": "payment", "status": "FAIL"},
    ]
    assert list(filter_failed_results(results)) == [
        {"name": "payment", "status": "FAIL"}
    ]

def test_batch_records():
    assert list(batch_records([1, 2, 3, 4, 5], 2)) == [
        [1, 2],
        [3, 4],
        [5],
    ]

def test_batch_records_rejects_invalid_size():
    try:
        list(batch_records([1, 2], 0))
        assert False, "Expected ValueError"
    except ValueError:
        pass
```

You can improve the tests by using `pytest.raises(ValueError)` for the
invalid batch-size case.

### Quiz

1. Is a Python list an iterable, an iterator, or both?
2. What does `iter()` return when given a list?
3. Which exception signals that an iterator has no more values?
4. Which two methods form the iterator protocol?
5. What does `yield` do?
6. What is the main memory advantage of a generator?
7. Can an exhausted generator be restarted?
8. What is the difference between `[x for x in data]` and
    `(x for x in data)`?
9. Why might you process a large log file with a generator?
10. What should `batch_records()` do when the batch size is zero?

<details>
<summary>Answer key and explanations</summary>

1.  A list is an iterable, not itself an iterator.
2.  An iterator.
3.  `StopIteration`.
4.  `__iter__()` and `__next__()`.
5.  Produces a value and pauses the generator.
6.  It can produce values on demand without storing the entire sequence.
7.  No; create a new generator by calling the generator function again.
8.  The first creates a list immediately; the second creates a generator
    expression.
9.  To process lines incrementally without loading the entire file into
    memory.
10. Raise `ValueError` (or another clearly documented validation
    exception).

</details>

### Answer aloud

### Part A --- Concepts

Explain in your own words:

1.  Iterable versus iterator.
2.  Iterator protocol.
3.  Generator versus normal function.
4.  `yield` versus `return`.
5.  Lazy evaluation and its value in SDET automation.

### Part B --- Coding

Write these without copying the examples:

1.  A generator that yields IDs from `TEST-0001` to `TEST-0010`.
2.  A generator that yields only failed test results.
3.  A custom iterator that counts down from a given number to 1.
4.  A generator that divides a list of records into batches.
5.  A generator that reads a log file and yields only lines containing
    `ERROR`.

### Part C --- Interview scenario

**Interviewer:** Your automation framework receives one million test
execution records. You need to identify failed tests and send them to a
reporting service in batches of 100. How would you design this
efficiently?

A strong answer should mention:

-   Iterating over the source rather than creating unnecessary copies.
-   Filtering failures lazily with a generator.
-   Batching failures in groups of 100.
-   Sending each batch to the reporting service.
-   Handling API failures and retries separately.
-   Logging progress and ensuring that the final partial batch is sent.

### Self-assessment

You are ready for Lesson 4 when you can:

-   [ ] Explain iterable, iterator, and generator without memorized
    wording.
-   [ ] Demonstrate `iter()`, `next()`, and `StopIteration`.
-   [ ] Explain `__iter__()` and `__next__()`.
-   [ ] Write a custom iterator.
-   [ ] Write a generator using `yield`.
-   [ ] Explain lazy evaluation and generator exhaustion.
-   [ ] Complete at least 4 of the 5 guided coding exercises.
-   [ ] Score at least 8/10 in the knowledge check.
-   [ ] Explain the one-million-record SDET scenario clearly.

[Back to the workbook](#practice)

---

## Lesson 4

[Review Exception handling for test automation](4_Python_Exception_Handling_for_SDET.md)

### Build a reusable Python exception-handling utility module

This assignment simulates a small reusable exception layer for an automation framework.

### Project structure

```text
day1_lesson4/
├── exceptions.py
├── test_data_utils.py
├── main.py
└── test_exceptions.py
```

### Task 1: `exceptions.py`

Create this hierarchy:

```text
AutomationFrameworkError
├── TestDataError
│   ├── TestDataFileNotFoundError
│   └── InvalidTestDataFormatError
├── APIError
└── UIAutomationError
```

All classes must inherit from the correct parent.

### Task 2: `test_data_utils.py`

Implement:

```python
def load_json_data(file_path):
    pass
```

Requirements:

1. Load JSON data from a file.
2. Handle `FileNotFoundError`.
3. Handle `json.JSONDecodeError`.
4. Raise the appropriate custom exception.
5. Preserve the original exception using exception chaining.
6. Return valid JSON data.

### Task 3: `main.py`

1. Load test data.
2. Print the username.
3. Handle custom exceptions.
4. Display a meaningful error.
5. Do not silently swallow exceptions.

### Task 4: `test_exceptions.py`

Write PyTest tests for:

- Valid JSON data.
- Missing JSON file.
- Invalid JSON format.
- Correct custom exception type.
- Correct exception message.
- Original exception preserved as `__cause__`.

**Expected outcome:** Build a reusable exception-handling layer instead of scattering unrelated `try/except` blocks throughout an automation project.

---

### Quiz

1. Which optional block runs only when the try block finishes normally — `except`, `else`, `finally`, or `raise`?
2. Which block is commonly used for resource cleanup?
3. Which exception occurs when a dictionary key is missing?
4. Which keyword raises an exception manually?
5. What is the recommended parent class for most custom exceptions?
6. Which handler should generally appear first: a specific exception or `Exception`?
7. What does `pytest.raises()` verify?
8. What does `raise NewError from error` do?
9. Which exception is commonly raised for invalid integer conversion?
10. Should a Selenium test silently catch every exception and continue?

<details>
<summary>Answer key and explanations</summary>

1. `else` – it runs when the `try` block completes successfully.
2. `finally` – commonly used for cleanup.
3. `KeyError` – raised for a missing dictionary key.
4. `raise` – explicitly raises an exception.
5. `Exception` – the usual parent for custom application exceptions.
6. Specific exception – specific handlers must precede general handlers.
7. It verifies that the enclosed operation raises an expected exception.
8. It raises a new exception while preserving the original as its explicit cause.
9. `ValueError` – for example, `int("abc")`.
10. No – silent catches hide failures; unexpected failures must remain visible.

---

</details>

### Answer aloud

### Section A – Coding assessment (50 marks)

Each problem carries 10 marks.

### Problem 1 – Safe integer conversion

Create:

```python
def safe_int(value):
    pass
```

Requirements:

- Convert the input to an integer.
- Handle `ValueError`.
- Return the converted integer for valid input.
- Do not silently hide invalid input.

### Problem 2 – Custom exception hierarchy

Create:

```text
AutomationError
├── TestDataError
└── APIError
```

Write a function that raises `TestDataError` when test data is empty.

### Problem 3 – JSON test-data loader

Create:

```python
def load_json(file_path):
    pass
```

Requirements:

- Read a JSON file.
- Handle missing files.
- Handle invalid JSON.
- Raise meaningful custom exceptions.
- Preserve original exceptions using chaining.

### Problem 4 – Selenium element utility

Write:

```python
def click_element(driver, locator):
    pass
```

Requirements:

- Use Selenium.
- Wait for the element to become clickable.
- Click the element.
- Handle `TimeoutException`.
- Raise a meaningful custom framework exception.
- Preserve the original exception.

### Problem 5 – Resource cleanup

Write a program that:

1. Opens a file.
2. Reads its content.
3. Handles `FileNotFoundError`.
4. Uses proper resource cleanup.
5. Prints a completion message.

### Section B – Conceptual assessment (50 marks)

Answer these 10 questions in your own words. Each carries 5 marks.

1. Explain the complete execution flow of `try`, `except`, `else`, and `finally`.
2. What is the difference between `ValueError` and `TypeError`?
3. Why should specific exception handlers appear before general handlers?
4. What is the difference between `Exception` and `BaseException`?
5. Explain the purpose of `raise`.
6. How do you create a custom exception?
7. What is exception chaining? Explain `raise ... from`.
8. How would you handle `NoSuchElementException` and `TimeoutException` in Selenium?
9. Why should an automation framework avoid silently swallowing exceptions?
10. Explain the difference between exception handling and assertions in PyTest.

### Self-assessment

| Section | Marks |
|---|---:|
| Coding – 5 problems | 50 |
| Conceptual – 10 questions | 50 |
| **Total** | **100** |

Passing criteria:

- Minimum overall score: **80/100**.
- Coding section: minimum **35/50**.
- Conceptual section: minimum **35/50**.
- No critical misunderstanding of exception handling or test-failure propagation.

Evaluation will consider code correctness, appropriate exception classes, propagation, custom exception design, chaining, cleanup, framework-level design, conceptual clarity, and interview-quality explanations.

If you do not pass, revise the weak areas and repeat the relevant assessment.

---

### Lesson 4 completion checklist

- [ ] Understand `try`, `except`, `else`, and `finally`.
- [ ] Practice handling multiple exceptions.
- [ ] Understand the exception hierarchy.
- [ ] Practice raising exceptions.
- [ ] Create custom exception classes.
- [ ] Understand exception chaining.
- [ ] Practice Selenium exception handling.
- [ ] Practice API exception handling.
- [ ] Practice PyTest `raises` and fixtures.
- [ ] Complete guided coding exercises.
- [ ] Complete the practical assignment.
- [ ] Answer interview questions.
- [ ] Pass the knowledge check.
- [ ] Submit the final coding assessment.
- [ ] Submit the conceptual assessment.

[Back to the workbook](#practice)

---

## Lesson 5

[Review Choosing Python collections](5_Python_Collections_for_SDET_Revised.md)

### Audit a mini QA report

Write your implementation in `audit_runs_practice.py`. Assume unique planned string IDs and a list of dictionaries with valid string `case_id` and `status` fields. Treat only `"pass"` as passing. A retry is not automatically a failure or a success; report the duplicate and don't overwrite its earlier result. Do not mutate any input.

#### Starter template

```python
from collections import Counter, defaultdict

def audit_runs(expected_ids, rows):
    # TODO: count all reported IDs, including repeated rows.
    # TODO: find missing and unexpected IDs; sort these two lists.
    # TODO: keep a mapping of IDs with more than one reported row.
    # TODO: group non-pass IDs by status, in row order within each group.
    # TODO: return a plain dict with the four documented keys.
    raise NotImplementedError

expected = ["login", "checkout", "refund"]
rows = [
    {"case_id": "login", "status": "pass"},
    {"case_id": "checkout", "status": "fail"},
    {"case_id": "checkout", "status": "pass"},
    {"case_id": "search", "status": "blocked"},
]
# TODO: compare the returned dictionary to the expected behavior below.
```

#### Expected behavior

```text
missing = ['refund']
unexpected = ['search']
duplicates = {'checkout': 2}
nonpasses_by_status = {'fail': ['checkout'], 'blocked': ['search']}
```

Also test both inputs empty, one planned ID with no rows, and a clean set of passing results in a different report order. Empty findings must still have all four keys. Add a pair of failed IDs in reverse alphabetical order and confirm they stay in **row order** within their status group. Compare the input to an independent copy after your function runs. Try this before looking back at the smaller examples.

Choose an answer and explain your reasoning before checking the key.

### Quiz

**1. Which collection best verifies the order of browser steps, including repeats?**
- A. A list
- B. A set
- C. A count of all steps
- D. A mapping from step name to one result

**2. Which value can be a dictionary key?**
- A. `["checkout", "chrome"]`
- B. `("checkout", ["chrome"])`
- C. `("checkout", "chrome")`
- D. `{"checkout", "chrome"}`

**3. What does `"duration_ms" in {"duration_ms": 0}` return?**
- A. `False`, because zero is falsy
- B. `True`, because the key exists
- C. `None`
- D. It raises `KeyError`

**4. What does a set of report IDs lose?**
- A. Every test ID
- B. Only IDs beginning with the same letter
- C. Duplicate counts and the original sequence
- D. Nothing important for ordered audit records

**5. A plan expects checkout once and the report shows it three times. What is the extra-occurrence count?**
- A. Zero
- B. One
- C. Two
- D. Three

**6. Which expression creates a missing group in `groups = defaultdict(list)`?**
- A. `"blocked" in groups`
- B. `groups.get("blocked")`
- C. `groups["blocked"]`
- D. `len(groups)`

<details>
<summary>Answer key and explanations</summary>

1. **A.** A list retains both step order and repetitions.
2. **C.** A tuple can be a key when all of its elements are hashable.
3. **B.** Membership tests keys, not the truthiness of their values.
4. **C.** A set is for distinct membership, not run sequence or counts.
5. **C.** Three observed minus one expected is two extra occurrences.
6. **C.** Indexing invokes the factory on a missing key; `get` and membership do not.

</details>

### Answer aloud

Answer in your own words:

1. The number of report rows equals the number of planned cases. Show how to check coverage, duplicates, and non-passing results separately. What still requires independent evidence?
2. Why did a new outer list fail to isolate updated test data? How could a test-data factory make two nested records independent?
3. An API response may omit `duration_ms`, include it as null, or return zero. How would you distinguish the three? When is indexing the right choice for a required field?

### Self-assessment

- [ ] Explain when order, membership, and count answer different questions.
- [ ] Predict a list mutation and explain shallow copying.
- [ ] Choose a tuple key and distinguish a missing dictionary field from zero.
- [ ] Complete the report audit with the provided, empty, clean, and ordering cases.
- [ ] Score at least **5 out of 6** in the MCQ assessment.
- [ ] Answer the three interview questions clearly.

**Submit:** The completed Python file, your case outputs or passing assertions, and your three interview answers. Review those before starting Lesson 6: Python Coding for SDET.

[Back to the workbook](#practice)

---

## Lesson 6

[Review Python coding interview patterns](6_Python_Coding_for_SDET_Revised.md)

### Build a small automation evidence helper

Work independently in `returns_coding_practice.py`. Keep functions pure. Solve with the pattern you learned rather than copying an earlier function mechanically; the contracts below deliberately change small details. The code is a starter template that raises `NotImplementedError` until completed.

#### Starter template

```python
def status_frequency(statuses):
    # TODO: count case-sensitive string statuses into a dictionary.
    raise NotImplementedError

def first_unique_status_index(statuses):
    # TODO: return the first index whose status appears once, else -1.
    raise NotImplementedError

def repeated_run_ids(run_ids):
    # TODO: list repeats once, ordered by second occurrence.
    raise NotImplementedError

def same_tag_tokens(left, right):
    # TODO: inputs are lists of strings; preserve repeated tokens and case.
    # Ignore token order, not whitespace inside a token.
    raise NotImplementedError

def find_adjustment_pair(amounts_minor, target_minor):
    # TODO: use distinct indices, earliest right then earliest left; no match -> None.
    raise NotImplementedError

# TODO: add your acceptance assertions and two of your own.
```

#### Expected behavior

- `status_frequency(["pass", "fail", "pass"])` returns `{"pass": 2, "fail": 1}`, and the empty list gives `{}`.
- `first_unique_status_index(["fail", "retry", "fail", "pass"])` returns `1`, and `["fail", "fail"]` returns `-1`.
- `repeated_run_ids(["R1", "R2", "R2", "R1", "R1"])` returns `["R2", "R1"]`.
- `same_tag_tokens(["api", "smoke", "api"], ["smoke", "api", "api"])` is true. Replacing one `"api"` with `"API"` is false; identical distinct-token sets with different counts don't match.
- `find_adjustment_pair([300, 300, 500], 800)` returns `(0, 2)`, and `([300], 600)` supplies no pair.
- Inputs are unchanged. Add one assertion where an invalid shortcut would look plausible, such as a token count or a competing pair. Run `python returns_coding_practice.py`; completed assertions should finish with no traceback.

Try the quiz and explain each reason before checking the key.

### Quiz

**1. What is the first value of `counts.get("A", 0)` when the key is absent?**
- A. `None`
- B. `0`
- C. An empty dictionary
- D. It raises `KeyError`

**2. Under this lesson's first-unique contract, what is the result for `"swiss"`?**
- A. `"s"`
- B. `"w"`
- C. `"i"`
- D. `1`

**3. Where does B go for duplicates in `["A", "B", "B", "A"]`?**
- A. Nowhere, because each ID must occur exactly twice overall
- B. After A, because A came first
- C. Before A, because B's second occurrence came first
- D. Before A only if the result is sorted

**4. What do `"aab"` and `"abb"` show about comparing character sets?**
- A. Sets remember repeat counts
- B. Equal character sets can hide a different multiplicity
- C. Sorting both is always incorrect
- D. The strings are anagrams

**5. Why check the complement before storing the current index?**
- A. To make the input sorted
- B. To allow one element to match itself
- C. To ensure that a stored partner is a different, earlier position
- D. To remove duplicate values from the list

**6. Why test dictionary membership instead of `if stored.get(needed)` in Two Sum?**
- A. Index 0 is a valid stored value but is falsy
- B. Dictionaries can't store integers
- C. The condition makes time quadratic
- D. `get` always raises on a missing key

<details>
<summary>Answer key and explanations</summary>

1. **B.** The explicit fallback is zero, and calling `get` alone doesn't insert the key.
2. **B.** s repeats; w is the earliest count-one character.
3. **C.** The order is established by second occurrence.
4. **B.** Sets discard multiplicity.
5. **C.** The map contains positions before the current one only.
6. **A.** Truth testing would miss the present zero index.

</details>

### Answer aloud

1. Walk through the dictionary after each character in `"abb"`. Why does first unique then need to inspect the original order again in the taught solution?
2. Your synthetic result list contains repeated retries. Explain how duplicate order could mean first occurrence or second occurrence, and show a test that distinguishes them.
3. Explain why Two Sum preserves the earliest left index. Describe how you would update the brute-force baseline and tests if the requested tie rule changed to earliest **left** endpoint first.

### Self-assessment

- [ ] State each contract in your own words, including ties and no-match cases.
- [ ] Trace the evolving dictionary or sets by hand for three examples.
- [ ] Complete all five helper functions and pass the acceptance assertions.
- [ ] Explain average-case time and space without treating them as physical timings.
- [ ] Score at least **5 out of 6** on the MCQs.
- [ ] Answer the three conceptual interview questions clearly.

**Submit:** your completed file, the command and result, and your three interview answers. Review your mistakes before moving to the Day 1 practical assignment and final assessment.

[Back to the workbook](#practice)

---

## Lesson 7

[Review Day 1 capstone — audit a QA run](SDET_Practical_Assignment_and_Assessment_Revised.md)

### Build the QA Run Auditor

### Step 1. Create your files

```text
day_1_practical/
├── qa_utils.py
├── test_qa_utils.py
└── coding_assessment.py
```

### Step 2. Implement the row validator and iterator

A valid row is a dictionary with these required fields:

| Field | Rule | Examples |
|---|---|---|
| `case_id` | A nonblank string; preserve spelling, case, and original text | `"checkout"` valid, `"  "` invalid |
| `status` | Exactly `"pass"`, `"fail"`, or `"blocked"` | `"failed"` is invalid under this contract |
| `duration_ms` | A nonnegative integer, excluding `bool` | `0` valid; `-1`, `True`, and `"45"` invalid |

The iterator should yield new normalized dictionaries with **only** the three fields. Extra input metadata is permitted but not copied to the output. For invalid rows raise `TestDataError` and include the one-based row number and field or row type. If a required key is missing, preserve the original `KeyError` with exception chaining. Use `enumerate(rows, start=1)` to get the row number. Never swallow a malformed row and produce a reassuring summary of incomplete data.

### Step 3. Summarize without consuming the input twice

The manifest contains unique expected IDs. Your summary returns five fields:

1. `status_counts`: all three statuses with integer counts, including zero values; count every valid row.
2. `missing_ids`: sorted expected IDs never observed.
3. `unexpected_ids`: sorted observed IDs outside the manifest.
4. `duplicate_ids`: each ID seen at least twice mapped to its count, including unexpected IDs.
5. `nonpasses_by_status`: both `fail` and `blocked` keys mapped to case-ID lists in encounter order. Keep duplicate IDs in these lists if they occur.

Write the row-by-row updates on paper before coding. Keep advancing after a valid failed result; only malformed data is an exception. If a second pass over the same generator appears in your code, rethink the design. The auditor must accept a one-shot iterator and must not change the inputs.

### Step 4. Add the timing decorator

Implement `timed(log)`. Preserve the wrapped function's name and result. Log once per call in normal and failing paths, then let the original exception propagate. Use `perf_counter()` to calculate elapsed time. Test with an in-memory list and assert the event name and that an event was recorded, not the wall-clock result. If you time the **creation** of a generator instead of its consumption, you are timing the wrong part of the audit. Apply it to a summary function only if you want to measure the actual report processing.

#### Starter template

Paste this into `qa_utils.py` and replace the TODOs. It is intentionally incomplete.

```python
class TestDataError(ValueError):
    __test__ = False  # don't collect this exception as a test class

def validate_run(row, row_number):
    # TODO: validate row type, required keys, case ID, status, and duration.
    # TODO: chain KeyError if a required field is missing.
    # TODO: return a new dictionary with only the required fields.
    raise NotImplementedError

def iter_valid_runs(rows):
    for row_number, row in enumerate(rows, start=1):
        # Complete validate_run before testing this generator.
        yield validate_run(row, row_number)

def summarize_runs(expected_ids, rows):
    # TODO: choose collections for IDs, counts, and lists of failures.
    # TODO: consume iter_valid_runs(rows) once.
    # TODO: return the five named summary fields.
    raise NotImplementedError

def timed(log):
    # TODO: return a decorator that logs elapsed time without masking errors.
    raise NotImplementedError
```

### Reference input and expected output

```python
expected_ids = ["login", "checkout", "refund"]
rows = [
    {"case_id": "login", "status": "pass", "duration_ms": 0},
    {"case_id": "checkout", "status": "fail", "duration_ms": 70},
    {"case_id": "checkout", "status": "pass", "duration_ms": 45},
    {"case_id": "search", "status": "blocked", "duration_ms": 50},
]

expected_summary = {
    "status_counts": {"pass": 2, "fail": 1, "blocked": 1},
    "missing_ids": ["refund"],
    "unexpected_ids": ["search"],
    "duplicate_ids": {"checkout": 2},
    "nonpasses_by_status": {"fail": ["checkout"], "blocked": ["search"]},
}
```

### Step 5. Turn the contract into tests

Start with one test for the smallest error that can mislead a reader: treating an absent run as passed.

```python
from qa_utils import summarize_runs

def test_no_report_rows_do_not_count_as_pass():
    actual = summarize_runs(["refund"], iter([]))
    assert actual == {
        "status_counts": {"pass": 0, "fail": 0, "blocked": 0},
        "missing_ids": ["refund"],
        "unexpected_ids": [],
        "duplicate_ids": {},
        "nonpasses_by_status": {"fail": [], "blocked": []},
    }
```

Complete these additional scenarios:

| Test | Expected evidence |
|---|---|
| Reference input with a one-shot iterator | Exact reference summary; original input records unchanged |
| Unexpected case appears twice | It is both unexpected and duplicated |
| Valid row followed by invalid row | First `next()` returns the valid row, second raises with row number 2 |
| Missing required key | Custom error names the field; `__cause__` is `KeyError` |
| Bad duration and unknown status | `True`, `-1`, and `"pending"` are rejected |
| Extra input key | Present on original, omitted from normalized row |
| Decorated function succeeds, then raises | Result and `__name__` preserved; original error propagates; two log entries |

Run `python -m pytest -q` once you've implemented the utility. If a test is red, first ask **which contract it exercises**: valid row, data problem, execution coverage, or wrapper behavior. A failed pytest assertion means your implementation and test expectation disagree; it isn't one of the report's fictional fail rows.

### Day-end coding assessment

Don't copy the solutions from Lesson 6. These variants have their own contracts. For each, give a short trace, type hints, expected time and space, and at least three tests (normal, edge, and one case that catches a common mistake). Your test cases below are examples, not a complete answer set.

### 4.1 Character frequency without Counter

Implement `count_letters(text)`. Count only ASCII letters `A–Z` and `a–z`, case-insensitively. Ignore spaces, digits, punctuation, and non-ASCII letters.

- `"Aa-1 bB!"` → `{"a": 2, "b": 2}`
- `"7!é"` → `{}`
- Pitfall to test: `isalpha()` is broader than ASCII.

### 4.2 First unique character **index**

Implement `first_unique_index(text)`. Return the earliest zero-based index whose character occurs exactly once, or `-1`. Spaces count.

- `"aabbcd"` → `4`
- `"zaabb"` → `0`
- `"aabb"` → `-1`
- Pitfall to test: zero is a valid index, though it's falsy.

### 4.3 Repeated test cases in first-appearance order

Implement `repeated_cases(ids)`. Return `(case_id, count)` pairs for repeated IDs, ordered by each ID's **first** appearance.

- `["B", "A", "A", "C", "B", "A"]` → `[("B", 2), ("A", 3)]`
- `[]` → `[]`
- Pitfall to test: A repeats earlier, but B first appeared earlier. These are different ordering rules.

### 4.4 Anagrams with a strict normalization contract

Implement `same_letters(a, b)` for ASCII inputs. Ignore case, literal spaces, and hyphens. Retain digits and any other punctuation. Multiplicity must match.

- `"a-b 2!"` and `"B!2 A"` → `True`
- `"aab"` and `"abb"` → `False`
- Test punctuation that should **not** be discarded.

### 4.5 Two Sum with stable indices

Implement `find_pair(nums, target)`. Return `(i, j)` with `i < j`. Of all pairs, choose the smallest `j` first, then the smallest `i`. Return `None` if no pair exists.

- `[4, 1, 5, 2]`, target `6` → `(1, 2)`, even though `(0, 3)` also works.
- `[3, 3]`, target `6` → `(0, 1)`.
- `[3]`, target `6` → `None`.
- Add one input with two possible earlier indices for the **same** `j`. Confirm your tie-break is deliberate.

### Quiz

**1. The same test ID appears twice. Which collection best preserves its frequency?**
- A. set
- B. Counter
- C. a string
- D. an empty tuple

**2. A required field is missing from a record. Which approach preserves the original error?**
- A. Return `None` and continue
- B. Catch everything
- C. Raise a custom exception `from` the original `KeyError`
- D. Print and skip

**3. When does a generator first run its body?**
- A. When you define the function
- B. When you create the generator object
- C. On first iteration
- D. After it is exhausted

**4. The audit has one valid `"fail"` row. What should the parser do?**
- A. Reject the row format
- B. Retain it and count the failure
- C. Mark it as pass
- D. Stop processing all future rows

**5. Why use `finally` in the timer?**
- A. It suppresses exceptions
- B. It forces a successful return
- C. It logs after normal and failing calls while allowing the original error to continue
- D. It guarantees the elapsed time is always positive

**6. A manifest ID is absent from the report. What can you safely say?**
- A. It passed
- B. It failed its assertion
- C. The report has no execution evidence for it
- D. It was intentionally skipped

<details>
<summary>Answer key and explanations</summary>

1. **B.** A counter records occurrence counts; sets only track presence.
2. **C.** Chaining adds a useful message while retaining the lower-level cause.
3. **C.** Execution begins on iteration and pauses at `yield`.
4. **B.** Valid data can describe an actual failure.
5. **C.** Assuming the logger does not itself raise, `finally` runs on either path without needing to catch the target exception.
6. **C.** Absence isn't proof of any particular test outcome.

</details>

### Answer aloud

Answer in your own words, with a small example where useful.

1. Sketch a `LoginPage` class used by two test objects. What is instance state, and what could go wrong if both share one mutable class attribute?
2. Give one case where a `BasePage` superclass helps, and a different case where injecting an API client or screenshot helper is easier to test than inheriting it.
3. A UI runner and an API runner both expose `run(case)`. What does the caller need to know? What implementation details can remain hidden? Identify the abstraction and polymorphism.
4. Show how you would reject an invalid timeout while leaving the timeout configurable in tests. Explain what a leading underscore does and doesn't guarantee.
5. Your runner claims every test passed. A manifest comparison finds a missing ID and your count finds a duplicate. Describe the evidence you'd inspect before trusting any release decision.

### Self-assessment

| Area | Points | What to submit |
|---|---:|---|
| Auditor utility | 35 | Correct row validation, lazy behavior, complete summary, timer, and useful tests |
| Five coding problems | 40 | 8 each for contract correctness, test quality, and complexity reasoning |
| Interview and OOP reasoning | 25 | 5 each for precise, concrete answers |

- [ ] Score at least **80/100** and at least **6/8 on four of the five coding problems**.
- [ ] Answer **at least 5 of 6** knowledge questions correctly.
- [ ] Show the validator doesn't hide bad rows or process a report twice.
- [ ] Show that a missing or duplicated case cannot silently disappear from the summary.
- [ ] Explain how you would independently verify that a reported test really ran.

**Submit:** `qa_utils.py`, `test_qa_utils.py`, `coding_assessment.py` and its tests, pytest output, and your five short interview answers. If stuck, submit the first failing test and the traceback rather than copying a complete solution.

[Back to the workbook](#practice)
