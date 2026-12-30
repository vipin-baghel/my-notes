# 2. Functions, closures and decorators

[Previous](1_Python_OOP_for_SDET.md) · [Day 1 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Python_Iterators_and_Generators_for_SDET.md)

## How can you log every test call without copying the same lines into every test?

A **function** packages reusable behavior. Python lets you pass a function into another function. A **decorator** uses that ability to add behavior around a call. A **closure** is how the new function can remember which original function to call.

| What you observe | How to interpret it |
|---|---|
| `check` | The function itself. You can pass it to a logger. |
| `check(200)` | Run the function now and use its result. |
| `logged = log_call(check)` | Create a wrapper. Calling `logged(200)` runs the extra logging and forwards 200 to the original check. |

**Try it yourself**

The wrapper prints PASS, but the test receives `None`. What would you inspect?

**Check your reasoning**

Look for `return func(*args, **kwargs)` or an equivalent return statement. Calling the original function without returning its result loses the value the test needs.

### A sample interview answer

> I use a wrapper for behavior shared across tests, such as timing. I forward arguments, return the original result, keep exceptions visible and use functools.wraps to preserve the function name and metadata. I test both a successful call and one that raises.

---

## 1. Trace one decorated call

Save as `one_call.py` and run `python one_call.py`.

```python
from functools import wraps

def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print("Calling", func.__name__)
        return func(*args, **kwargs)
    return wrapper

def check(status):
    return status == 200

logged = log_call(check)
assert logged(200) is True
assert logged(status=404) is False
```

Expected output

```text
Calling check
Calling check
```

The assignment to `logged` builds the wrapper once. Each assertion runs it. The second assertion passes because the checker correctly rejects 404. Putting `@log_call` above the definition of `check` would rebind the name `check` to the wrapper.

## Worked examples

Study in three passes. First follow arguments and return values. Next trace the closure and wrapper. Finally try logging, timing and retries. A retry is appropriate only when the failure is transient and repeating the operation is safe.

## 2. What is a function?

A function is a reusable block of code designed to perform a particular
task. Define it once and call it whenever needed.

```python
def greet():
    print("Hello, Tester!")

greet()
```

Output:

```text
Hello, Tester!
```

### Function with parameters

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Vipin")
```

-   `name` is a parameter.
-   `"Vipin"` is an argument.

### Function with a return value

```python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)  # 30
```

### `print()` versus `return`

| `print(value)` | `return value` |
|---|---|
| Displays text. The call returns `None`. | Ends the call and gives the value to the caller. |
| Useful for a demonstration. | Useful for an assertion or another function. |

For automation frameworks, prefer `return` when creating reusable
functions.

```python
def get_status_code():
    return 200

status = get_status_code()
assert status == 200
```

## 3. Types of function arguments

### Positional arguments

Arguments are assigned based on their position.

```python
def login(username, password):
    print("Username:", username)
    print("Password:", password)

login("admin", "admin123")
```

### Keyword arguments

Arguments are passed using parameter names.

```python
def login(username, password):
    print("Username:", username)
    print("Password:", password)

login(password="admin123", username="admin")
```

### Default arguments

```python
def make_request(url, method="GET", timeout=10):
    print(url, method, timeout)

make_request("/users")
make_request("/users", "POST", 30)
```

Output:

```text
/users GET 10
/users POST 30
```

### Mutable default argument pitfall

Avoid using lists or dictionaries directly as default arguments.

Incorrect:

```python
def add_result(value, results=[]):
    results.append(value)
    return results

print(add_result(10))
print(add_result(20))
```

The same list is reused across calls.

Correct:

```python
def add_result(value, results=None):
    if results is None:
        results = []

    results.append(value)
    return results

print(add_result(10))
print(add_result(20))
```

## Part 2: `*args` and `**kwargs`

## 4. What is `*args`?

`*args` allows a function to accept any number of positional arguments.
Python collects them into a **tuple**.

```python
def calculate_total(*numbers):
    print(numbers)
    print(type(numbers))

calculate_total(10, 20, 30, 40)
```

Output:

```text
(10, 20, 30, 40)
<class 'tuple'>
```

Example:

```python
def calculate_total(*numbers):
    return sum(numbers)

print(calculate_total(10, 20))          # 30
print(calculate_total(10, 20, 30, 40))  # 100
```

### SDET example: validating acceptable status codes

```python
def validate_status(actual_status, *expected_statuses):
    assert actual_status in expected_statuses, (
        f"Expected one of {expected_statuses}, got {actual_status}"
    )

validate_status(200, 200, 201, 202)
```

`actual_status` is a normal parameter. `expected_statuses` contains the
additional positional arguments.

## 5. What is `**kwargs`?

`**kwargs` allows a function to accept any number of keyword arguments.
Python collects them into a **dictionary**.

```python
def create_config(**kwargs):
    print(kwargs)
    print(type(kwargs))

create_config(
    browser="chrome",
    environment="staging",
    timeout=30
)
```

### SDET example: flexible API request options

```python
def api_request(endpoint, **request_options):
    print("Endpoint:", endpoint)
    print("Request options:", request_options)

api_request(
    "/users",
    method="POST",
    timeout=20,
    verify_ssl=True
)
```

## 6. Using both `*args` and `**kwargs`

```python
def execute_test(test_name, *steps, **metadata):
    print("Test:", test_name)

    for step in steps:
        print("Step:", step)

    print("Metadata:", metadata)

execute_test(
    "test_login",
    "Open application",
    "Enter username",
    "Enter password",
    "Verify dashboard",
    priority="high",
    browser="chrome"
)
```

Remember:

| Feature | `*args` | `**kwargs` |
|---|---|---|
| Purpose | Variable positional arguments | Variable keyword arguments |
| Data type | Tuple | Dictionary |
| Example | `func(10, 20)` | `func(name="Vipin")` |

`args` and `kwargs` are conventional names. The important parts are `*`
and `**`.

## Part 3: First-Class Functions

## 7. What are first-class functions?

Python treats functions as first-class objects. A function can be:

1.  Assigned to a variable.
2.  Passed as an argument to another function.
3.  Returned from another function.
4.  Stored inside a list or dictionary.

### Assigning a function to a variable

```python
def greet():
    return "Hello!"

message = greet
print(message())
```

There are no parentheses in `message = greet` because we assign the
function itself, rather than executing it.

### Passing a function as an argument

```python
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b

def execute_operation(operation, a, b):
    return operation(a, b)

print(execute_operation(add, 10, 20))       # 30
print(execute_operation(multiply, 10, 20))  # 200
```

`execute_operation()` accepts another function as an argument. This
concept is the foundation of decorators.

## Part 4: Nested Functions and Closures

## 8. What is a nested function?

A nested function is a function defined inside another function.

```python
def outer():
    print("Outer function")

    def inner():
        print("Inner function")

    inner()

outer()
```

## 9. What is a closure?

A closure is created when an inner function remembers variables from its
enclosing function, even after the outer function has finished
executing.

```python
def outer():
    message = "Hello from outer function"

    def inner():
        print(message)

    return inner

my_function = outer()
my_function()
```

Output:

```text
Hello from outer function
```

Execution:

1.  `outer()` is called.
2.  Python creates `message` and the inner function.
3.  `outer()` returns the inner function.
4.  The outer function finishes.
5.  The returned function still remembers `message`.

That retained access is the closure.

## 10. Build a closure for a multiplier

```python
def make_multiplier(factor):
    def multiply(number):
        return number * factor

    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)

print(double(10))  # 20
print(triple(10))  # 30
```

### SDET example: configurable validation

```python
def minimum_length_validator(minimum):
    def validate(value):
        return len(value) >= minimum

    return validate

validate_username = minimum_length_validator(5)

print(validate_username("Vipin"))  # True
print(validate_username("QA"))    # False
```

## 11. What is `nonlocal`?

`nonlocal` allows an inner function to modify a variable belonging to
its enclosing function.

```python
def counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment

my_counter = counter()

print(my_counter())  # 1
print(my_counter())  # 2
print(my_counter())  # 3
```

Without `nonlocal`, assigning to `count` inside `increment()` would make
it a local variable.

## Part 5: Python Decorators

## 12. What is a decorator?

A decorator is a callable that takes another function, adds or modifies
its behavior, and returns a callable.

In simple words, a decorator lets us add functionality to an existing
function without modifying its original code.

Common applications:

-   Logging
-   Execution-time measurement
-   Retry mechanisms
-   Authentication
-   Test reporting
-   Performance monitoring
-   Access control

## 13. Build a decorator step by step

First, a normal function:

```python
def test_login():
    print("Executing login test")

test_login()
```

### Step 1: create a decorator

```python
def my_decorator(func):
    def wrapper():
        print("Before function execution")
        func()
        print("After function execution")

    return wrapper
```

### Step 2: apply it manually

```python
def test_login():
    print("Executing login test")

test_login = my_decorator(test_login)
test_login()
```

Output:

```text
Before function execution
Executing login test
After function execution
```

Execution flow:

1.  `test_login` initially refers to the original function.
2.  `my_decorator(test_login)` passes the original function to the
    decorator.
3.  The decorator creates and returns `wrapper`.
4.  The name `test_login` now refers to `wrapper`.
5.  Calling `test_login()` executes the wrapper.
6.  The wrapper calls the original function through `func()`.

## 14. What is the `@` symbol?

Python provides shorter syntax for applying decorators.

```python
@my_decorator
def test_login():
    print("Executing login test")

test_login()
```

This is equivalent to:

```python
def test_login():
    print("Executing login test")

test_login = my_decorator(test_login)
```

The `@` symbol is decorator syntax. The decorator is applied when the
function is defined, replacing the function name with the callable
returned by the decorator.

## Part 6: Decorators with Function Arguments

## 15. Why use `*args` and `**kwargs` in decorators?

A wrapper that accepts no arguments works only for functions that
require no arguments. It fails when the decorated function expects
parameters.

Incorrect for a parameterized function:

```python
def my_decorator(func):
    def wrapper():
        print("Before execution")
        func()
        print("After execution")

    return wrapper
```

### Correct implementation

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("Before execution")

        result = func(*args, **kwargs)

        print("After execution")
        return result

    return wrapper

@my_decorator
def add(a, b):
    return a + b

print(add(10, 20))
```

Output:

```text
Before execution
After execution
30
```

-   `*args` accepts positional arguments.
-   `**kwargs` accepts keyword arguments.
-   `func(*args, **kwargs)` forwards them to the original function.
-   `return result` preserves the original return value.

A reusable decorator should generally support arbitrary arguments and
return values.

## Part 7: `functools.wraps`

## 16. What is `functools.wraps`?

When a decorator wraps a function, the decorated function can lose
metadata such as its function name and docstring.

Without `wraps`:

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)

    return wrapper

@my_decorator
def test_login():
    """Login test case"""
    pass

print(test_login.__name__)  # wrapper
print(test_login.__doc__)   # None
```

This is undesirable in automation frameworks because test names and
documentation are useful for reporting and debugging.

### Solution: use `@wraps`

```python
from functools import wraps

def my_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)

    return wrapper

@my_decorator
def test_login():
    """Login test case"""
    pass

print(test_login.__name__)  # test_login
print(test_login.__doc__)   # Login test case
```

**Interview answer:** `functools.wraps` preserves metadata from the
original function when implementing a decorator. It helps maintain the
original function's name, docstring, and other attributes.

Use `@wraps(func)` in custom decorators.

## Part 8: Practical Decorators for SDET

## 17. Logging decorator

A logging decorator can record when a test starts, passes, or fails.

```python
from functools import wraps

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

@log_execution
def test_api_status():
    status_code = 200
    assert status_code == 200
    return status_code

test_api_status()
```

Output:

```text
[START] test_api_status
[PASS] test_api_status
[END] test_api_status
```

`raise` re-raises the original exception. We log the failure but do not
hide it.

## 18. Execution-time decorator

```python
from functools import wraps
from time import perf_counter

def measure_time(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()

        try:
            return func(*args, **kwargs)

        finally:
            end = perf_counter()
            execution_time = end - start

            print(
                f"{func.__name__} took "
                f"{execution_time:.4f} seconds"
            )

    return wrapper

@measure_time
def sample_test():
    total = sum(range(1000000))
    return total

sample_test()
```

`perf_counter()` provides a high-resolution timer. The difference
between the ending and starting values is the elapsed duration.

**SDET use case:** Measure slow test utilities, setup operations, API
request execution, or data-processing functions.

## 19. Retry decorator

A retry decorator can be useful when dealing with transient failures,
such as temporary network timeouts.

```python
from functools import wraps
from time import sleep

def retry(attempts=3, delay=1):
    if attempts < 1:
        raise ValueError("Attempts must be at least 1")

    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, attempts + 1):
                try:
                    return func(*args, **kwargs)

                except (TimeoutError, ConnectionError):
                    if attempt == attempts:
                        raise

                    print(
                        f"Attempt {attempt} failed. Retrying..."
                    )
                    sleep(delay)

        return wrapper

    return decorator

@retry(attempts=3, delay=2)
def call_api():
    print("Calling API")
    raise TimeoutError("API timeout")

# Uncomment to execute:
# call_api()
```

How it works:

-   `retry(attempts=3, delay=2)` configures the decorator.
-   The function is attempted up to three times.
-   Only `TimeoutError` and `ConnectionError` are retried.
-   If the final attempt fails, the original exception is raised.

### Real-world retry considerations

Do not retry every exception.

Retries should be:

-   Limited to a fixed number of attempts.
-   Applied only to transient failures.
-   Logged and observable.
-   Used carefully with non-idempotent operations.

For example, retrying a read-only GET request may be reasonable. Blindly
retrying a payment POST request could create duplicate transactions.

## Part 9: Decorators with Parameters

## 20. Understanding three nested functions

```python
from functools import wraps

def tag_test(category):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            print("Test category:", category)
            return func(*args, **kwargs)

        return wrapper

    return decorator

@tag_test("API")
def test_create_user():
    print("Creating user")

test_create_user()
```

Output:

```text
Test category: API
Creating user
```

There are three functions:

| Function | Responsibility |
|---|---|
| `tag_test()` | Accepts decorator configuration |
| `decorator()` | Accepts the original function |
| `wrapper()` | Executes additional behavior around the function |

This is called a **decorator factory**.

Execution flow:

1.  `tag_test("API")` receives decorator configuration.
2.  It returns `decorator`.
3.  `decorator(test_create_user)` receives the original function.
4.  It returns `wrapper`.
5.  Calling `test_create_user()` executes the wrapper.

## Part 10: `@property`, Getters and Setters

## 21. What is `@property`?

`@property` allows us to access a method like an attribute. It is useful
when we want to control how an object's data is accessed or modified.

### Without property

```python
class TestConfig:
    def __init__(self, timeout):
        self._timeout = timeout

    def get_timeout(self):
        return self._timeout

config = TestConfig(10)
print(config.get_timeout())
```

### With property

```python
class TestConfig:
    def __init__(self, timeout):
        self._timeout = timeout

    @property
    def timeout(self):
        return self._timeout

config = TestConfig(10)
print(config.timeout)
```

Access it without parentheses:

```python
config.timeout
```

Instead of:

```python
config.timeout()
```

## 22. What is a setter?

A setter allows us to control and validate a value when it is assigned.

```python
class TestConfig:
    def __init__(self, timeout):
        self.timeout = timeout

    @property
    def timeout(self):
        return self._timeout

    @timeout.setter
    def timeout(self, value):
        if not isinstance(value, (int, float)):
            raise TypeError("Timeout must be a number")

        if value <= 0:
            raise ValueError("Timeout must be positive")

        self._timeout = value

config = TestConfig(10)
print(config.timeout)

config.timeout = 30
print(config.timeout)
```

Output:

```text
10
30
```

If you assign `config.timeout = -5`, Python raises `ValueError`.

### SDET practical use

An automation framework configuration object may store:

-   Browser
-   Base URL
-   Environment
-   Timeout
-   Retry count

Properties and setters can validate configuration values before tests
execute.

## Part 11: Combining Decorators

## 23. Multiple decorators on one function

```python
@log_execution
@measure_time
def run_test():
    print("Running regression test")
```

This is equivalent to:

```python
run_test = log_execution(
    measure_time(run_test)
)
```

The decorator closest to the function is applied first.

Execution order:

1.  `measure_time` wraps the original function.
2.  `log_execution` wraps the result.
3.  Calling `run_test()` executes the outer logging wrapper, which calls
    the timing wrapper.

Decorator order can change behavior.

## Part 12: Practical SDET Assignment

## 24. Build a reusable decorator module

Create a file named `test_decorators.py`.

Implement `log_execution` and `measure_time`.

Starter code:

```python
from functools import wraps
from time import perf_counter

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

def measure_time(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()

        try:
            return func(*args, **kwargs)

        finally:
            elapsed = perf_counter() - start
            print(f"{func.__name__} took {elapsed:.4f} seconds")

    return wrapper
```

Create another file named `test_decorators_usage.py`.

```python
from test_decorators import log_execution, measure_time

@log_execution
@measure_time
def test_user_api():
    response_status = 200
    assert response_status == 200

def test_return_value():
    @measure_time
    def calculate():
        return 42

    assert calculate() == 42

def test_function_name():
    @log_execution
    def sample_test():
        return True

    assert sample_test.__name__ == "sample_test"
```

Run the tests:

```bash
pytest -v -s test_decorators_usage.py
```

The `-s` option displays print statements in the terminal.

### Additional tasks

1.  Add a retry decorator.
2.  Add a decorator that prints the test category.
3.  Write a test to verify that exceptions are re-raised.
4.  Write a test to verify that return values are preserved.
5.  Explain why `functools.wraps` is useful in a testing framework.

## Part 13: Interview Questions

## 25. Frequently asked questions

### Q1. What is a decorator in Python?

A decorator is a callable that takes another callable, adds additional
functionality, and returns a callable. It helps extend behavior without
modifying the original function.

### Q2. What is the difference between a decorator and a wrapper?

A decorator receives a callable and returns an enhanced callable. The
wrapper is commonly the inner function that adds behavior around the
original function call.

### Q3. Why do we use `*args` and `**kwargs` in decorators?

They allow the wrapper to accept and forward any number of positional
and keyword arguments.

### Q4. What is a closure?

A closure is an inner function that remembers variables from its
enclosing scope even after the outer function has finished executing.

### Q5. What is `functools.wraps`?

It preserves metadata from the original function, including its name and
docstring, when wrapping it with a decorator.

### Q6. What is the difference between `@property` and a normal method?

A normal method is called using parentheses. A property is accessed like
an attribute while still allowing logic to run when reading the value.

### Q7. What is a decorator factory?

A decorator factory is a function that accepts configuration and returns
a decorator. For example, `@retry(attempts=3)`.

### Q8. When should we use a retry decorator in automation?

For known transient failures such as connection timeouts. It should use
bounded retries and should not hide actual application defects or flaky
tests.

### Q9. What happens when multiple decorators are applied?

They are applied from the bottom upward. The decorator closest to the
function is applied first.

### Q10. Can a decorator change the return value of a function?

Yes. A decorator can modify the result before returning it, although a
general-purpose logging or timing decorator should usually preserve the
original return value.

## Quick revision sheet

| Concept | Key point |
|---|---|
| Function | Reusable block of code |
| First-class function | Can be assigned, passed, returned, stored |
| `*args` | Positional arguments collected into tuple |
| `**kwargs` | Keyword arguments collected into dictionary |
| Nested function | Function inside another function |
| Closure | Inner function retains enclosing-scope values |
| Decorator | Adds behavior to another callable |
| Wrapper | Function that surrounds the original function call |
| `@` syntax | Applies a decorator |
| `@wraps` | Preserves original function metadata |
| `@property` | Method accessed like an attribute |
| Setter | Controls and validates assignment |
| Retry decorator | Repeats selected transient failures |

[Open the assignment and quiz](Practice.md#lesson-2)

[Previous](1_Python_OOP_for_SDET.md) · [Day 1 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Python_Iterators_and_Generators_for_SDET.md)
