# Day 1 -- Lesson 2: Python Functions, Closures & Decorators for SDET

**Target role:** SDET 3 -- GenAI Quality Engineer\
**Level:** Beginner to Intermediate\
**Suggested study time:** 2--3 hours

## 1. Learning objectives

By the end of this lesson, you should be able to:

1.  Understand Python functions and first-class functions.
2.  Work with positional and keyword arguments.
3.  Understand `*args` and `**kwargs`.
4.  Create nested functions and closures.
5.  Understand decorators and the `@` syntax.
6.  Use `functools.wraps`.
7.  Build decorators for logging, execution-time measurement, retries,
    and test reporting.
8.  Understand `@property`, getters, and setters.
9.  Apply these concepts to real SDET scenarios.

These concepts are useful in Python automation frameworks, PyTest
fixtures, logging, test reporting, retries, and reusable test utilities.

------------------------------------------------------------------------

# Part 1: Python Functions

## 2. What is a function?

A function is a reusable block of code designed to perform a particular
task. Define it once and call it whenever needed.

``` python
def greet():
    print("Hello, Tester!")

greet()
```

Output:

``` text
Hello, Tester!
```

### Function with parameters

``` python
def greet(name):
    print(f"Hello, {name}!")

greet("Vipin")
```

-   `name` is a parameter.
-   `"Vipin"` is an argument.

### Function with a return value

``` python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)  # 30
```

### `print()` versus `return`

  -----------------------------------------------------------------------
  `print()`                           `return`
  ----------------------------------- -----------------------------------
  Displays output on the screen       Sends a value back to the caller

  Mainly used to display information  Used to reuse results

  Does not automatically provide a    Can be assigned to a variable
  result to the caller                
  -----------------------------------------------------------------------

For automation frameworks, prefer `return` when creating reusable
functions.

``` python
def get_status_code():
    return 200

status = get_status_code()
assert status == 200
```

## 3. Types of function arguments

### Positional arguments

Arguments are assigned based on their position.

``` python
def login(username, password):
    print("Username:", username)
    print("Password:", password)

login("admin", "admin123")
```

### Keyword arguments

Arguments are passed using parameter names.

``` python
def login(username, password):
    print("Username:", username)
    print("Password:", password)

login(password="admin123", username="admin")
```

### Default arguments

``` python
def make_request(url, method="GET", timeout=10):
    print(url, method, timeout)

make_request("/users")
make_request("/users", "POST", 30)
```

Output:

``` text
/users GET 10
/users POST 30
```

### Mutable default argument pitfall

Avoid using lists or dictionaries directly as default arguments.

Incorrect:

``` python
def add_result(value, results=[]):
    results.append(value)
    return results

print(add_result(10))
print(add_result(20))
```

The same list is reused across calls.

Correct:

``` python
def add_result(value, results=None):
    if results is None:
        results = []

    results.append(value)
    return results

print(add_result(10))
print(add_result(20))
```

------------------------------------------------------------------------

# Part 2: `*args` and `**kwargs`

## 4. What is `*args`?

`*args` allows a function to accept any number of positional arguments.
Python collects them into a **tuple**.

``` python
def calculate_total(*numbers):
    print(numbers)
    print(type(numbers))

calculate_total(10, 20, 30, 40)
```

Output:

``` text
(10, 20, 30, 40)
<class 'tuple'>
```

Example:

``` python
def calculate_total(*numbers):
    return sum(numbers)

print(calculate_total(10, 20))          # 30
print(calculate_total(10, 20, 30, 40))  # 100
```

### SDET example: validating acceptable status codes

``` python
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

``` python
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

``` python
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

``` python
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

  Feature     `*args`                         `**kwargs`
  ----------- ------------------------------- ----------------------------
  Purpose     Variable positional arguments   Variable keyword arguments
  Data type   Tuple                           Dictionary
  Example     `func(10, 20)`                  `func(name="Vipin")`

`args` and `kwargs` are conventional names. The important parts are `*`
and `**`.

------------------------------------------------------------------------

# Part 3: First-Class Functions

## 7. What are first-class functions?

Python treats functions as first-class objects. A function can be:

1.  Assigned to a variable.
2.  Passed as an argument to another function.
3.  Returned from another function.
4.  Stored inside a list or dictionary.

### Assigning a function to a variable

``` python
def greet():
    return "Hello!"

message = greet
print(message())
```

There are no parentheses in `message = greet` because we assign the
function itself, rather than executing it.

### Passing a function as an argument

``` python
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

------------------------------------------------------------------------

# Part 4: Nested Functions and Closures

## 8. What is a nested function?

A nested function is a function defined inside another function.

``` python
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

``` python
def outer():
    message = "Hello from outer function"

    def inner():
        print(message)

    return inner


my_function = outer()
my_function()
```

Output:

``` text
Hello from outer function
```

Execution:

1.  `outer()` is called.
2.  Python creates `message` and the inner function.
3.  `outer()` returns the inner function.
4.  The outer function finishes.
5.  The returned function still remembers `message`.

That retained access is the closure.

## 10. Practical closure: multiplier

``` python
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

``` python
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

``` python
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

------------------------------------------------------------------------

# Part 5: Python Decorators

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

``` python
def test_login():
    print("Executing login test")

test_login()
```

### Step 1: create a decorator

``` python
def my_decorator(func):
    def wrapper():
        print("Before function execution")
        func()
        print("After function execution")

    return wrapper
```

### Step 2: apply it manually

``` python
def test_login():
    print("Executing login test")

test_login = my_decorator(test_login)
test_login()
```

Output:

``` text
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

``` python
@my_decorator
def test_login():
    print("Executing login test")

test_login()
```

This is equivalent to:

``` python
def test_login():
    print("Executing login test")

test_login = my_decorator(test_login)
```

The `@` symbol is decorator syntax. The decorator is applied when the
function is defined, replacing the function name with the callable
returned by the decorator.

------------------------------------------------------------------------

# Part 6: Decorators with Function Arguments

## 15. Why use `*args` and `**kwargs` in decorators?

A wrapper that accepts no arguments works only for functions that
require no arguments. It fails when the decorated function expects
parameters.

Incorrect for a parameterized function:

``` python
def my_decorator(func):
    def wrapper():
        print("Before execution")
        func()
        print("After execution")

    return wrapper
```

### Correct implementation

``` python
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

``` text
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

------------------------------------------------------------------------

# Part 7: `functools.wraps`

## 16. What is `functools.wraps`?

When a decorator wraps a function, the decorated function can lose
metadata such as its function name and docstring.

Without `wraps`:

``` python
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

``` python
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

------------------------------------------------------------------------

# Part 8: Practical Decorators for SDET

## 17. Logging decorator

A logging decorator can record when a test starts, passes, or fails.

``` python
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

``` text
[START] test_api_status
[PASS] test_api_status
[END] test_api_status
```

`raise` re-raises the original exception. We log the failure but do not
hide it.

## 18. Execution-time decorator

``` python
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

``` python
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

------------------------------------------------------------------------

# Part 9: Decorators with Parameters

## 20. Understanding three nested functions

``` python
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

``` text
Test category: API
Creating user
```

There are three functions:

  Function        Responsibility
  --------------- --------------------------------------------------
  `tag_test()`    Accepts decorator configuration
  `decorator()`   Accepts the original function
  `wrapper()`     Executes additional behavior around the function

This is called a **decorator factory**.

Execution flow:

1.  `tag_test("API")` receives decorator configuration.
2.  It returns `decorator`.
3.  `decorator(test_create_user)` receives the original function.
4.  It returns `wrapper`.
5.  Calling `test_create_user()` executes the wrapper.

------------------------------------------------------------------------

# Part 10: `@property`, Getters and Setters

## 21. What is `@property`?

`@property` allows us to access a method like an attribute. It is useful
when we want to control how an object's data is accessed or modified.

### Without property

``` python
class TestConfig:
    def __init__(self, timeout):
        self._timeout = timeout

    def get_timeout(self):
        return self._timeout


config = TestConfig(10)
print(config.get_timeout())
```

### With property

``` python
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

``` python
config.timeout
```

Instead of:

``` python
config.timeout()
```

## 22. What is a setter?

A setter allows us to control and validate a value when it is assigned.

``` python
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

``` text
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

------------------------------------------------------------------------

# Part 11: Combining Decorators

## 23. Multiple decorators on one function

``` python
@log_execution
@measure_time
def run_test():
    print("Running regression test")
```

This is equivalent to:

``` python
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

------------------------------------------------------------------------

# Part 12: Practical SDET Assignment

## 24. Build a reusable decorator module

Create a file named `test_decorators.py`.

Implement `log_execution` and `measure_time`.

Starter code:

``` python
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

``` python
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

``` bash
pytest -v -s test_decorators_usage.py
```

The `-s` option displays print statements in the terminal.

### Additional tasks

1.  Add a retry decorator.
2.  Add a decorator that prints the test category.
3.  Write a test to verify that exceptions are re-raised.
4.  Write a test to verify that return values are preserved.
5.  Explain why `functools.wraps` is useful in a testing framework.

------------------------------------------------------------------------

# Part 13: Interview Questions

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

------------------------------------------------------------------------

# Part 14: Knowledge Check

Answer these questions before checking the answer key.

1.  What does `*args` collect?
2.  What does `**kwargs` collect?
3.  What is a closure?
4.  What is the purpose of `functools.wraps`?
5.  What syntax applies a decorator?
6.  Which decorator controls attribute access?
7.  What type of exceptions should a retry decorator ideally catch?
8.  What should a reusable wrapper preserve?

### Answer key

1.  `*args` collects additional positional arguments into a tuple.
2.  `**kwargs` collects additional keyword arguments into a dictionary.
3.  A closure retains access to variables from its enclosing scope.
4.  `wraps` preserves metadata such as the original function name and
    docstring.
5.  The `@decorator` syntax.
6.  `@property`.
7.  Selected transient exceptions, such as timeouts or temporary
    connection failures.
8.  Arguments, return values, and useful function metadata.

------------------------------------------------------------------------

# Part 15: Knowledge Check Quiz

### Question 1: What does `*args` collect?

-   A. Dictionary
-   **B. Tuple**
-   C. List
-   D. Set

### Question 2: What does `**kwargs` collect?

-   A. Tuple
-   B. List
-   **C. Dictionary**
-   D. Set

### Question 3: What is a closure?

-   A. A class method
-   **B. An inner function retaining enclosing-scope values**
-   C. A loop
-   D. An exception

### Question 4: What is the purpose of `functools.wraps`?

-   A. Retry functions
-   **B. Preserve function metadata**
-   C. Create classes
-   D. Handle exceptions

### Question 5: Which syntax applies a decorator?

-   A. `#decorator`
-   B. `$decorator`
-   **C. `@decorator`**
-   D. `&decorator`

### Question 6: Which decorator controls attribute access?

-   A. `@staticmethod`
-   **B. `@property`**
-   C. `@classmethod`
-   D. `@wraps`

### Question 7: What should a retry decorator ideally catch?

-   A. Every exception
-   **B. Only selected transient exceptions**
-   C. Syntax errors
-   D. All assertion failures

### Question 8: What should a reusable wrapper preserve?

-   A. Only the function name
-   B. Only printed output
-   **C. Arguments and return value**
-   D. Only global variables

------------------------------------------------------------------------

# Part 16: Final Practical Assessment

## 26. Coding tasks

Complete these five problems independently.

### Task 1: Closure

Implement `make_multiplier(factor)`. It should return a function that
multiplies a supplied number by `factor`.

``` python
double = make_multiplier(2)
print(double(10))  # 20
```

### Task 2: Logging decorator

Implement:

``` python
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

``` python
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

### Completed solution

``` python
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

## 27. Conceptual assessment

Explain these concepts in your own words:

1.  How does a decorator work internally?
2.  What is the difference between a nested function and a closure?
3.  Why do decorators use `*args` and `**kwargs`?
4.  Why is `functools.wraps` important for test reporting?
5.  Give one suitable and one unsuitable use case for retry decorators.
6.  How can `@property` improve an automation framework?

### Completed answers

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

------------------------------------------------------------------------

## 28. Lesson 2 quick revision sheet

  Concept                Key point
  ---------------------- ----------------------------------------------------
  Function               Reusable block of code
  First-class function   Can be assigned, passed, returned, stored
  `*args`                Positional arguments collected into tuple
  `**kwargs`             Keyword arguments collected into dictionary
  Nested function        Function inside another function
  Closure                Inner function retains enclosing-scope values
  Decorator              Adds behavior to another callable
  Wrapper                Function that surrounds the original function call
  `@` syntax             Applies a decorator
  `@wraps`               Preserves original function metadata
  `@property`            Method accessed like an attribute
  Setter                 Controls and validates assignment
  Retry decorator        Repeats selected transient failures

------------------------------------------------------------------------

# Lesson 2 Completion Criteria

You are ready for Lesson 3 when you can:

-   [x] Explain `*args` and `**kwargs`.
-   [x] Explain closures with a working example.
-   [x] Implement a decorator from scratch.
-   [x] Explain `functools.wraps`.
-   [x] Implement a retry decorator.
-   [x] Create a validated property.
-   [x] Score at least 6/8 in the knowledge check.
-   [x] Complete at least 4 of the 5 coding tasks.

**Lesson completion rule:** Do not move to Lesson 3 until you can
implement and explain a decorator, a closure, and a validated property
independently.

**Recommended next step:** Complete the quiz and coding assessment.
Share your answers or code for evaluation like an SDET technical
interview before moving to Lesson 3: Generators and Iterators.
