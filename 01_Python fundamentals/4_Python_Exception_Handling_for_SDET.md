# 4. Exception handling for test automation

[Previous](3_Python_Iterators_and_Generators_for_SDET.md) · [Day 1 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Python_Collections_for_SDET_Revised.md)

## A test caught an error and pytest reported a pass. What went wrong?

An **exception** interrupts the normal flow. If a test catches it, prints a message and returns normally, the runner may see no failure. Decide whether the error is the behavior you expected, a known setup problem or a product defect.

| What you observe | How to interpret it |
|---|---|
| `int("abc")` raises `ValueError` in a negative test | Assert that specific exception around the conversion. Correct rejection should pass. |
| A required field is missing from a supposedly valid fixture | Report the field and preserve the original exception so the error can be diagnosed. |
| A test fails after opening a file or browser | Close the resource using a context manager, fixture teardown or `finally`. Preserve the failure. |

**Try it yourself**

If you take a screenshot inside `except`, what tells pytest that the test still failed?

**Check your reasoning**

Use a bare `raise` inside the handler to propagate the active exception. Keep screenshot failures from replacing the original failure. Avoid returning from `finally`.

### A sample interview answer

> I catch an exception only where I can handle it meaningfully. For an expected rejection I use pytest.raises. For unexpected failures I collect useful diagnostics and re-raise. When translating a low-level exception I use raise from to keep its cause.

---

## Trace the success and error paths

Save as `read_status.py` and run `python read_status.py`.

```python
def read_status(raw):
    try:
        status = int(raw)
    except ValueError as error:
        raise ValueError("Expected a numeric status") from error
    else:
        return status
    finally:
        print("Finished reading", raw)

assert read_status("200") == 200
try:
    read_status("bad")
except ValueError as error:
    assert isinstance(error.__cause__, ValueError)
    print(error)
else:
    raise AssertionError("Invalid input was accepted")
```

Expected output

```text
Finished reading 200
Finished reading bad
Expected a numeric status
```

Follow the order of the last two lines. The inner function runs cleanup before the outer handler prints the error.

## Worked examples

First practice try, except, else and finally with a small conversion. The Selenium and API sections are later applications. Some snippets deliberately raise exceptions or rely on a driver, a file or a test fixture.

## 1. What is an exception?

An exception is an event that occurs during program execution and interrupts the normal flow of a program. If it is not handled, the current execution path terminates and Python reports a traceback.

```python
a = 10
b = 0

result = a / b

print(result)
print("Program completed")
```

This raises `ZeroDivisionError`; the final print is not executed.

Another example:

```python
numbers = [10, 20, 30]
print(numbers[5])
```

This raises `IndexError` because index 5 does not exist.

### Why exception handling matters in automation

Imagine a Selenium test cannot find a login button. An unhandled `NoSuchElementException` may stop the test before browser cleanup occurs. Exception handling helps an automation framework:

- Capture unexpected failures.
- Perform cleanup.
- Produce meaningful diagnostic messages.
- Preserve debugging information.
- Avoid resource leaks.
- Classify failures.
- Keep genuine test failures visible.

**Important:** Exception handling must not hide genuine test failures.

---

## Part 2 – `try`, `except`, `else`, and `finally`

## 2. The `try` and `except` blocks

The `try` block contains code that may raise an exception. The `except` block handles a matching exception.

```python
try:
    a = 10
    b = 0
    result = a / b

except ZeroDivisionError:
    print("Cannot divide by zero")

print("Program completed")
```

Execution flow:

1. Python enters `try`.
2. Division raises `ZeroDivisionError`.
3. Remaining statements in that `try` block are skipped.
4. Python executes the matching `except`.
5. Execution continues after the exception-handling structure.

### Invalid user input

```python
try:
    age = int(input("Enter your age: "))
    print("Your age is:", age)

except ValueError:
    print("Please enter a valid number")
```

### Capture the exception object

Use `as` to access the exception message:

```python
try:
    number = int("hello")

except ValueError as error:
    print("Exception occurred:", error)
```

In automation code, prefer specific exceptions where possible instead of catching every exception.

## 3. The `else` block

`else` executes only if the `try` block completes without raising an exception.

```python
try:
    number = int("100")

except ValueError:
    print("Invalid number")

else:
    print("Conversion successful")
    print("Number:", number)
```

Use `else` to separate risky operations from logic that should run only after successful completion.

Example:

```python
def validate_response_status(status_code):
    try:
        status = int(status_code)

    except ValueError:
        print("Invalid HTTP status code")

    else:
        if status == 200:
            print("API request successful")
        else:
            print("Unexpected status code")
```

A successfully converted status code is not necessarily a successful API response; exception handling and business validation are different things.

## 4. The `finally` block

`finally` executes during normal Python control flow whether the `try` block succeeds or raises an exception. It is commonly used for cleanup.

```python
try:
    result = 10 / 0

except ZeroDivisionError:
    print("Division error occurred")

finally:
    print("Cleanup executed")
```

Selenium example:

```python
from selenium import webdriver

driver = webdriver.Chrome()

try:
    driver.get("https://example.com")
    print("Page title:", driver.title)

except Exception as error:
    print("Test execution failed:", error)

finally:
    driver.quit()
    print("Browser closed")
```

For maintainable frameworks, browser cleanup is often better managed by a PyTest fixture. `finally` is not an absolute guarantee under abrupt process termination or certain system-level failures.

### `else` versus `finally`

| Feature | `else` | `finally` |
|---|---|---|
| Runs when try succeeds | Yes | Yes |
| Runs when try raises | No | Yes, during normal control flow |
| Main purpose | Successful execution logic | Cleanup |
| Typical use | Post-operation validation | Closing browser or files |

Memory aid:

- `try` = attempt.
- `except` = handle failure.
- `else` = successful path.
- `finally` = cleanup.

---

## Part 3 – Handling multiple exceptions

## 5. Multiple exception handlers

Different operations can raise different exceptions:

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except ValueError:
    print("Please enter a valid integer")

except ZeroDivisionError:
    print("Number cannot be zero")
```

Use separate handlers when different errors require different responses.

## 5.1 One handler for multiple exception types

When the handling logic is identical, use a tuple:

```python
try:
    number = int("abc")
    result = 100 / number

except (ValueError, ZeroDivisionError) as error:
    print("Operation failed:", error)
```

## 5.2 Exception ordering

Python checks handlers from top to bottom. Specific handlers should precede general handlers.

Incorrect:

```python
try:
    number = int("abc")

except Exception:
    print("General exception")

except ValueError:
    print("Invalid value")
```

The `ValueError` handler is unreachable because `Exception` already catches it.

Correct:

```python
try:
    number = int("abc")

except ValueError:
    print("Invalid value")

except Exception:
    print("Unexpected application exception")
```

## 5.3 Avoid bare `except`

Avoid:

```python
try:
    result = 10 / 0

except:
    print("Something went wrong")
```

A bare `except` can catch exceptions such as `KeyboardInterrupt` and `SystemExit`, which are not ordinary application failures.

Prefer:

```python
try:
    result = 10 / 0

except ZeroDivisionError as error:
    print(f"Division failed: {error}")
```

For a deliberate fallback for unexpected ordinary application exceptions, use `except Exception as error`, but do not use it instead of understanding likely failure types.

---

## Part 4 – Exception hierarchy and built-in exceptions

## 6. Python's exception hierarchy

The root of Python's exception hierarchy is `BaseException`. Most application-level exceptions inherit from `Exception`.

Simplified view:

```text
BaseException
├── SystemExit
├── KeyboardInterrupt
└── Exception
    ├── ArithmeticError
    │   └── ZeroDivisionError
    ├── LookupError
    │   ├── IndexError
    │   └── KeyError
    ├── OSError
    │   ├── FileNotFoundError
    │   └── PermissionError
    ├── ValueError
    ├── TypeError
    ├── RuntimeError
    └── AssertionError
```

This is a simplified diagram, not the complete inheritance tree.

### Common built-in exceptions for SDETs

| Exception | Meaning | Automation example |
|---|---|---|
| `ValueError` | Invalid value | Invalid integer conversion |
| `TypeError` | Inappropriate type | Passing a string where a number is required |
| `KeyError` | Dictionary key missing | Missing API response field |
| `IndexError` | Sequence index out of range | Accessing unavailable test data |
| `AttributeError` | Attribute does not exist | Calling an invalid object attribute |
| `NameError` | Undefined variable | Misspelled variable |
| `ZeroDivisionError` | Division by zero | Invalid calculation |
| `FileNotFoundError` | File missing | Missing test-data file |
| `ImportError` | Import failure | Import or module problem |
| `AssertionError` | Assertion failed | Failed test assertion |
| `TimeoutError` | Operation timed out | Network or I/O timeout |
| `ConnectionError` | Connection problem | API service unavailable |
| `RuntimeError` | Runtime operation problem | Invalid runtime state |

### API example: `KeyError`

```python
response = {"id": 101, "name": "John"}

try:
    email = response["email"]

except KeyError as error:
    print(f"Missing response field: {error}")
```

### Test-data example: `FileNotFoundError`

```python
try:
    with open("testdata.json", "r") as file:
        data = file.read()

except FileNotFoundError as error:
    print("Test data file not found:", error)
```

### Inspect inheritance

```python
print(issubclass(ValueError, Exception))
print(issubclass(ZeroDivisionError, ArithmeticError))
print(issubclass(KeyError, LookupError))
```

All three expressions print `True`.

`except Exception` catches `ValueError` because `ValueError` is a subclass of `Exception`.

---

## Part 5 – Raising exceptions

## 7. The `raise` keyword

Use `raise` to intentionally generate an exception when a condition is invalid.

```python
raise ExceptionType("Meaningful error message")
```

### Validate age

```python
def validate_age(age):
    if age < 18:
        raise ValueError("Age must be 18 or above")

    print("Age validation successful")

validate_age(15)
```

### Validate API status

```python
def validate_status_code(status_code):
    if status_code != 200:
        raise AssertionError(
            f"Expected status code 200, got {status_code}"
        )

    print("API status validation passed")
```

### Validate test data

```python
def validate_test_data(data):
    if not data:
        raise ValueError("Test data cannot be empty")

    if "username" not in data:
        raise ValueError("Username is mandatory")

    return True
```

## 7.1 Re-raising an exception

Use bare `raise` inside an exception handler to re-raise the same exception:

```python
try:
    number = int("abc")

except ValueError as error:
    print("Logging error:", error)
    raise
```

Logging does not mean the operation succeeded. Propagate the failure unless there is an intentional recovery strategy.

---

## Part 6 – Custom exceptions

## 8. Creating custom exception classes

A custom exception is a user-defined class representing a meaningful application or framework failure. Most custom exceptions should inherit from `Exception`.

```python
class InvalidTestDataError(Exception):
    pass
```

Raise and handle it:

```python
class InvalidTestDataError(Exception):
    pass

def validate_username(username):
    if not username:
        raise InvalidTestDataError("Username cannot be empty")

    return True

try:
    validate_username("")

except InvalidTestDataError as error:
    print("Test data validation failed:", error)
```

## 8.1 A framework exception hierarchy

```python
class AutomationFrameworkError(Exception):
    """Base exception for automation framework."""

class TestDataError(AutomationFrameworkError):
    """Test-data related error."""

class APIError(AutomationFrameworkError):
    """API-related error."""

class UIAutomationError(AutomationFrameworkError):
    """UI automation error."""

class ConfigurationError(AutomationFrameworkError):
    """Configuration-related error."""
```

Catch all framework errors through the common parent:

```python
try:
    raise APIError("API returned an unexpected response")

except AutomationFrameworkError as error:
    print("Framework error:", error)
```

Or catch one category:

```python
try:
    raise APIError("API request failed")

except APIError as error:
    print("API-specific handling:", error)
```

## 8.2 Custom exceptions with attributes

```python
class APIResponseError(Exception):
    def __init__(self, status_code, message):
        self.status_code = status_code
        self.message = message

        super().__init__(
            f"API Error {status_code}: {message}"
        )

try:
    raise APIResponseError(500, "Internal server error")

except APIResponseError as error:
    print(error)
    print("Status:", error.status_code)
    print("Message:", error.message)
```

Custom exceptions improve debugging, reporting, failure classification, and maintainability. Avoid creating many exception classes that add no meaningful distinction.

---

## Part 7 – Exception chaining

## 9. What is exception chaining?

Exception chaining connects a higher-level exception to the lower-level exception that caused it.

Use:

```python
raise NewException("Higher-level context") from original_error
```

Example:

```python
def load_test_data():
    try:
        with open("testdata.json", "r") as file:
            return file.read()

    except FileNotFoundError as error:
        raise RuntimeError(
            "Unable to load automation test data"
        ) from error
```

The resulting traceback communicates both the framework-level problem and the original cause.

## 9.1 Suppressing displayed exception context

```python
try:
    int("abc")

except ValueError:
    raise RuntimeError(
        "Unable to process the supplied data"
    ) from None
```

`from None` suppresses the display of the automatically chained context. Use it carefully because it hides diagnostic information.

### `raise` versus `raise ... from`

| Feature | `raise` | `raise NewError from error` |
|---|---|---|
| Purpose | Re-raise current exception | Raise a new exception |
| Original error | Preserved | Preserved as explicit cause |
| New exception created | No | Yes |
| Common use | Log and propagate | Add higher-level context |

---

## Part 8 – Exception handling in automation frameworks

## 10. Selenium exception handling

Common Selenium exceptions:

| Selenium exception | Meaning |
|---|---|
| `NoSuchElementException` | Element could not be located |
| `TimeoutException` | Expected condition was not satisfied in time |
| `ElementClickInterceptedException` | Another element blocked the click |
| `StaleElementReferenceException` | Element reference is no longer valid |
| `InvalidSelectorException` | Invalid locator syntax |
| `ElementNotInteractableException` | Element cannot currently be interacted with |
| `WebDriverException` | General WebDriver-related problem |

### Handle `NoSuchElementException`

```python
from selenium import webdriver
from selenium.common.exceptions import NoSuchElementException

driver = webdriver.Chrome()

try:
    driver.get("https://example.com")
    element = driver.find_element("id", "login")
    element.click()

except NoSuchElementException as error:
    print(f"Login element not found: {error}")

finally:
    driver.quit()
```

### Handle `TimeoutException`

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.common.exceptions import TimeoutException

try:
    wait = WebDriverWait(driver, 10)

    login_button = wait.until(
        EC.element_to_be_clickable((By.ID, "login"))
    )

    login_button.click()

except TimeoutException as error:
    print(f"Login button was not clickable: {error}")
```

### Wrap Selenium errors in a framework exception

```python
from selenium.webdriver.common.by import By
from selenium.common.exceptions import NoSuchElementException

class ElementNotFoundError(Exception):
    pass

def find_element(driver, locator_type, locator_value):
    try:
        return driver.find_element(locator_type, locator_value)

    except NoSuchElementException as error:
        raise ElementNotFoundError(
            f"Element not found: {locator_value}"
        ) from error

try:
    element = find_element(driver, By.ID, "username")

except ElementNotFoundError as error:
    print(error)
```

Selenium best practices:

- Prefer specific Selenium exceptions.
- Use explicit waits instead of arbitrary sleeps.
- Do not silently ignore missing elements.
- Capture useful logs and screenshots when appropriate.
- Manage browser cleanup.
- Preserve original exceptions when wrapping them.
- Do not retry every Selenium exception indiscriminately.

## 11. API exception handling

Example using the `requests` library:

```python
import requests

try:
    response = requests.get(
        "https://jsonplaceholder.typicode.com/users/1",
        timeout=10
    )

    response.raise_for_status()
    data = response.json()
    print(data)

except requests.exceptions.Timeout:
    print("API request timed out")

except requests.exceptions.ConnectionError:
    print("Unable to connect to API")

except requests.exceptions.HTTPError as error:
    print("HTTP error:", error)

except requests.exceptions.RequestException as error:
    print("Request failed:", error)
```

Important operations:

- `requests.get()` sends the request.
- `timeout=10` limits how long the client waits.
- `raise_for_status()` raises an HTTP-related exception for unsuccessful HTTP status codes.
- `response.json()` parses JSON and can raise a JSON decoding error for invalid JSON.

### API failure versus test failure

A 404 response is not automatically a test failure. If the test expects 404, the API may be behaving correctly. If the test expects 200, the test should fail.

```python
def validate_status_code(response, expected_status):
    actual_status = response.status_code

    assert actual_status == expected_status, (
        f"Expected {expected_status}, but received {actual_status}"
    )
```

Exception handling handles technical failures. Assertions validate expected application behavior.

## 12. PyTest exception handling

PyTest provides `pytest.raises()` to verify that an operation raises an expected exception.

### Verify `ValueError`

```python
import pytest

def validate_age(age):
    if age < 18:
        raise ValueError("Age must be 18 or above")

def test_invalid_age():
    with pytest.raises(ValueError):
        validate_age(15)
```

### Verify the message

```python
def validate_username(username):
    if not username:
        raise ValueError("Username cannot be empty")

def test_empty_username():
    with pytest.raises(
        ValueError,
        match="Username cannot be empty"
    ):
        validate_username("")
```

### Inspect exception information

```python
def divide(a, b):
    if b == 0:
        raise ValueError("Denominator cannot be zero")

    return a / b

def test_division_by_zero():
    with pytest.raises(ValueError) as error:
        divide(10, 0)

    assert "Denominator cannot be zero" in str(error.value)
```

### Fixture teardown

```python
import pytest
from selenium import webdriver

@pytest.fixture
def browser():
    driver = webdriver.Chrome()
    yield driver
    driver.quit()
```

PyTest executes fixture teardown as part of normal fixture cleanup even when a test fails after `yield`. This is generally preferable to wrapping every test in a broad `try/except`.

Do not catch exceptions merely to print an error and allow the test to pass. Unexpected exceptions should fail the test.

## 13. Test-data utility exception handling

Example JSON file:

```json
{
    "username": "admin",
    "password": "admin123",
    "expected_status": 200
}
```

Basic implementation:

```python
import json

def load_test_data(file_path):
    try:
        with open(file_path, "r") as file:
            data = json.load(file)

        return data

    except FileNotFoundError as error:
        raise RuntimeError(
            f"Test data file not found: {file_path}"
        ) from error

    except json.JSONDecodeError as error:
        raise RuntimeError(
            f"Invalid JSON in file: {file_path}"
        ) from error
```

Improved implementation:

```python
import json

class TestDataError(Exception):
    pass

class TestDataFileNotFoundError(TestDataError):
    pass

class InvalidTestDataFormatError(TestDataError):
    pass

def load_test_data(file_path):
    try:
        with open(file_path, "r") as file:
            return json.load(file)

    except FileNotFoundError as error:
        raise TestDataFileNotFoundError(
            f"File does not exist: {file_path}"
        ) from error

    except json.JSONDecodeError as error:
        raise InvalidTestDataFormatError(
            f"Invalid JSON format: {file_path}"
        ) from error
```

---

## Part 9 – Best practices for SDET frameworks

## 14. Ten best practices

1. **Catch specific exceptions.** Prefer `NoSuchElementException` or `TimeoutException` over a broad catch when those are the expected failures.
2. **Never silently swallow exceptions.** Avoid `except Exception: pass`.
3. **Preserve the original exception.** Use `raise FrameworkError("Operation failed") from error`.
4. **Keep cleanup reliable.** Use `finally`, context managers, and framework fixtures.
5. **Do not confuse assertions with exception handling.** Assertions validate expected behavior; handlers manage exceptional execution.
6. **Avoid unnecessary nested handlers.** Keep control flow readable.
7. **Log useful context.** Include test name, step, locator or endpoint, and traceback where appropriate.
8. **Retry only appropriate failures.** A transient network timeout may be retryable; an invalid locator generally is not.
9. **Create custom exceptions for meaningful categories.** Examples include API, UI, configuration, and test-data errors.
10. **Keep failed tests failed.** Never turn a genuine test failure into a pass by catching and ignoring it.

### Logging exceptions

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

try:
    result = 10 / 0

except ZeroDivisionError:
    logging.exception("Calculation failed")
```

`logging.exception()` includes traceback information and should be called from an exception handler.

---

## Part 10 – Guided coding exercises with solutions

Try each exercise yourself before reading the solution.

## Exercise 1 – Safe division

**Problem:** Create a function that divides two numbers, handles division by zero, and returns `None` when division fails.

```python
def safe_divide(a, b):
    try:
        return a / b

    except ZeroDivisionError:
        print("Cannot divide by zero")
        return None

print(safe_divide(10, 2))
print(safe_divide(10, 0))
```

Expected output:

```text
5.0
Cannot divide by zero
None
```

## Exercise 2 – Integer conversion

**Problem:** Convert a string into an integer and handle invalid input.

```python
def convert_to_integer(value):
    try:
        return int(value)

    except ValueError as error:
        print(f"Invalid input: {error}")
        return None

print(convert_to_integer("100"))
print(convert_to_integer("abc"))
```

## Exercise 3 – Dictionary validation

**Problem:** Retrieve a username and handle a missing key.

```python
def get_username(data):
    try:
        return data["username"]

    except KeyError as error:
        print(f"Missing key: {error}")
        return None

user = {"password": "admin123"}
print(get_username(user))
```

## Exercise 4 – Custom exception

**Problem:** Raise `InvalidAgeError` when age is less than 18.

```python
class InvalidAgeError(Exception):
    pass

def validate_age(age):
    if age < 18:
        raise InvalidAgeError("Age must be at least 18")

    return True

try:
    validate_age(16)

except InvalidAgeError as error:
    print(error)
```

## Exercise 5 – File handling

**Problem:** Read a file and handle a missing-file error.

```python
def read_file(file_path):
    try:
        with open(file_path, "r") as file:
            return file.read()

    except FileNotFoundError as error:
        print(f"File not found: {error}")
        return None

content = read_file("testdata.txt")
```

## Exercise 6 – Selenium cleanup

**Problem:** Navigate to a URL, handle a WebDriver exception, and always attempt browser cleanup.

```python
from selenium import webdriver
from selenium.common.exceptions import WebDriverException

driver = webdriver.Chrome()

try:
    driver.get("https://example.com")
    print(driver.title)

except WebDriverException as error:
    print(f"Browser operation failed: {error}")

finally:
    driver.quit()
    print("Browser closed")
```

## Exercise 7 – PyTest exception validation

**Problem:** Verify that an empty username raises a custom exception.

```python
import pytest

class InvalidTestDataError(Exception):
    pass

def validate_username(username):
    if not username:
        raise InvalidTestDataError("Username is required")

def test_empty_username():
    with pytest.raises(
        InvalidTestDataError,
        match="Username is required"
    ):
        validate_username("")
```

---

## Part 12 – Interview questions and answers

## Basic questions

**Q1. What is an exception in Python?**
An exception is an event during execution that interrupts normal program flow. Python provides mechanisms to handle exceptional conditions.

**Q2. What is the difference between an error and an exception?**
Error is a broad term. An exception is a Python object representing an exceptional condition that can potentially be handled. Syntax errors are detected during parsing, while many other exceptions occur at runtime.

**Q3. Explain try and except.**
`try` contains code that may raise an exception. `except` handles a matching exception.

**Q4. What is the purpose of else?**
It executes only when the `try` block completes without an exception.

**Q5. What is the purpose of finally?**
It executes during normal exception-handling flow regardless of whether the `try` block succeeds or raises an exception. It is commonly used for cleanup.

**Q6. Can we use try without except?**
Yes. A `try` statement can use `finally` without an `except` block.

```python
try:
    print("Executing")
finally:
    print("Cleanup")
```

**Q7. Can we use multiple except blocks?**
Yes. Use multiple handlers for different exception types.

**Q8. What happens if no exception is raised?**
The `except` blocks are skipped. `else` executes if present, followed by `finally` if present.

**Q9. Difference between raise and assert?**
`raise` explicitly raises an exception. `assert` checks a condition and raises `AssertionError` if false. Assertions can be disabled with Python optimization, so they should not replace production input validation.

**Q10. What is a custom exception?**
A user-defined exception class, normally inheriting from `Exception`, representing a specific application or framework error.

## Intermediate questions

**Q11. Why avoid bare except?**
It can catch system-level exceptions such as `KeyboardInterrupt` and `SystemExit`, interfering with interruption and termination.

**Q12. What is exception chaining?**
It connects a new exception to the original using `raise NewException from original_error`, preserving the cause for debugging.

**Q13. Difference between Exception and BaseException?**
`BaseException` is the root of Python's exception hierarchy. `Exception` is the parent of most ordinary application exceptions. Most application handlers should catch `Exception` or narrower types, not `BaseException`.

**Q14. Difference between KeyError and IndexError?**
`KeyError` occurs when a dictionary key is missing. `IndexError` occurs when a sequence index is out of range.

**Q15. Difference between ValueError and TypeError?**
`ValueError` means the type is acceptable but the value is inappropriate. `TypeError` means an operation or function received an inappropriate type.

**Q16. How do you handle multiple exceptions in one block?**

`int("bad")` raises `ValueError`. Passing `None` instead raises `TypeError`. Here both take the same path because we are demonstrating invalid input.

```python
try:
    int("bad")
except (ValueError, TypeError) as error:
    print(type(error).__name__)
```

**Q17. What happens if an exception occurs inside an except block?**
Unless handled by another suitable handler, the new exception propagates to an outer handler or terminates the current execution path. It may retain exception context.

**Q18. What is pytest.raises()?**
A PyTest context manager used to verify that an operation raises an expected exception.

## SDET-specific questions

**Q19. How do you handle NoSuchElementException in Selenium?**
Catch the specific Selenium exception, log locator and test-step information, and report or propagate the failure. Ensure browser cleanup through a fixture or appropriate cleanup mechanism.

**Q20. How do you handle API timeout exceptions?**
Set a request timeout and catch the appropriate timeout exception. Depending on requirements, log the failure and possibly retry transient failures under a controlled retry policy.

**Q21. How do you handle exceptions in PyTest fixtures?**
Use setup and teardown patterns, particularly `yield` fixtures, so cleanup happens even if the test fails during execution.

**Q22. Should we catch AssertionError in automation tests?**
Generally, allow unexpected assertion failures to fail the test. Catching them and continuing can hide product defects. Any special aggregation/reporting mechanism must preserve the failed outcome.

**Q23. Why use custom exceptions in automation frameworks?**
They classify failures such as test-data, API, and UI automation errors, improving logging, debugging, and maintenance.

**Q24. What happens if driver.quit() is not executed?**
The browser or driver process may remain active and consume resources. Fixture teardown or appropriate cleanup helps avoid this.

**Q25. How would you design exception handling for an API automation framework?**
Separate connection and timeout failures, HTTP failures, response parsing errors, test-data errors, and assertion failures. Use structured logging and custom exceptions where valuable, while keeping genuine test failures visible.

---

## Quick revision sheet

| Concept | Remember |
|---|---|
| `try` | Code that may fail |
| `except` | Handles matching exceptions |
| `else` | Executes when try succeeds |
| `finally` | Cleanup logic |
| `raise` | Explicitly raises an exception |
| `Exception` | Parent of most application exceptions |
| `BaseException` | Root exception class |
| Custom exception | User-defined exception class |
| `raise ... from` | Explicit exception chaining |
| `pytest.raises()` | Verifies expected exceptions |
| `logging.exception()` | Logs message and traceback |
| `with open()` | Automatically manages file closure |

### Five concepts to explain without notes

1. Difference between `else` and `finally`.
2. Difference between `raise` and `raise ... from`.
3. Difference between `ValueError` and `TypeError`.
4. Why custom exceptions are useful in automation frameworks.
5. How exception handling should work in Selenium and PyTest.

---

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_Python_Iterators_and_Generators_for_SDET.md) · [Day 1 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Python_Collections_for_SDET_Revised.md)
