# 1. Object-oriented programming in Python

[Day 1 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Python_Functions_Closures_Decorators_for_SDET.md)

## Why create two page objects if the website is the same?

An **object** combines data with operations that use it. Think of two runs of the same test, one in Chrome and one in Firefox. The **class** defines how a run works. Each instance stores which browser belongs to that run.

| What you observe | How to interpret it |
|---|---|
| `chrome = Run("Chrome")` | Python creates an instance and calls its initializer. `self.browser` stores Chrome on this particular instance. |
| `firefox = Run("Firefox")` | The same code initializes another object with its own browser. |
| `chrome.start()` | Python passes the Chrome object to the method as `self`. The Firefox instance stays unchanged. |

**Try it yourself**

What happens if you set `chrome.browser = "Edge"` before calling `firefox.start()`?

**Check your reasoning**

Firefox still starts in this example. The two objects have separate instance attributes. A shared mutable class attribute, such as one list of results, would need special care.

### A sample interview answer

> I use classes when data and behavior belong together. A page object holds the browser reference and exposes actions such as checking an order. The test supplies the expected outcome. This lets me reuse the page interaction without hiding the business assertion.

---

## Try two objects in one script

Save as `runs.py` and run `python runs.py`. This prints browser names without opening browsers.

```python
class Run:
    def __init__(self, browser):
        self.browser = browser

    def start(self):
        return self.browser

chrome = Run("Chrome")
firefox = Run("Firefox")
assert chrome.start() == "Chrome"
chrome.browser = "Edge"
assert firefox.start() == "Firefox"
print(chrome.start(), firefox.start())
```

Expected output

```text
Edge Firefox
```

## Worked examples

Read the short example below first. A method is a function defined on a class. Each time you see self, substitute the name of the object that called it.

## 1. What is OOP?

Object-Oriented Programming (OOP) is a programming approach that
organizes code around **classes** and **objects**.

Core terms:

-   **Class:** A blueprint that defines data and behavior.
-   **Object:** An instance created from a class.
-   **Attribute:** Data associated with a class or object.
-   **Method:** A function defined inside a class.

### QA example

A Selenium framework may contain a `LoginPage` class. It can store
page-related data and provide methods such as `login()`.

```python
class LoginPage:

    def __init__(self, username):
        self.username = username

    def login(self):
        print("Username:", self.username)
        print("Login button clicked")

login1 = LoginPage("demo_user")
login1.login()
```

`LoginPage` is the class. `login1` is an object created from it.

> In production frameworks, avoid printing or logging real passwords.
> Use secure configuration or a secrets manager.

## 2. Classes, objects, `self`, and `__init__`

```python
class Employee:

    def __init__(self, name, role):
        self.name = name
        self.role = role

    def show_details(self):
        print(self.name, self.role)

emp1 = Employee("Vipin", "SDET")
emp2 = Employee("Rahul", "QA")

emp1.show_details()
emp2.show_details()
```

Output:

```text
Vipin SDET
Rahul QA
```

### `self`

`self` refers to the current object. It is the conventional first
parameter of an instance method; it is not a reserved Python keyword.

When this is called:

```python
emp1.show_details()
```

Python effectively passes `emp1` as the first argument:

```python
Employee.show_details(emp1)
```

### `__init__`

`__init__` is an initializer. Python calls it automatically after a new
object has been created, allowing the object's initial state to be set.

Remember:

-   `self.name` is an instance attribute.
-   Different objects can hold different instance attribute values.
-   `__init__` initializes an object; it is not technically the method
    that creates the object.

## 3. The four pillars of OOP

### 3.1 Encapsulation

Encapsulation groups data and methods together and provides controlled
access to an object's internal state.

```python
class LoginPage:

    def __init__(self, username, attempt):
        self.username = username
        self.__attempt = attempt

    def get_attempt(self):
        return self.__attempt

login = LoginPage("demo_user", 1)

print(login.username)
print(login.get_attempt())
```

-   `username` is public.
-   `__attempt` uses name mangling.
-   `get_attempt()` provides access through a method.

**Python nuance:** Double-underscore name mangling helps avoid
accidental access and naming conflicts. It does not provide strict
private access or encryption. Do not expose secrets through getters or
logs in real automation code.

**SDET applications:**

-   Encapsulating page locators and page actions.
-   Controlling access to test configuration.
-   Keeping framework state behind methods.
-   Avoiding direct modification of internal test data.

### 3.2 Inheritance

Inheritance allows a child class to reuse and extend functionality from
a parent class.

```python
class BasePage:

    def __init__(self, driver):
        self.driver = driver

    def open_url(self, url):
        self.driver.get(url)

class LoginPage(BasePage):

    def login(self, username, password):
        print("Logging in:", username)

class DashboardPage(BasePage):

    def verify_dashboard(self):
        print("Dashboard verified")
```

-   `BasePage` is the parent class.
-   `LoginPage` and `DashboardPage` are child classes.
-   Both child classes inherit `driver` and `open_url()`.

**SDET application:** Put genuinely shared browser or page behavior in a
base class so that page classes can reuse it.

### 3.3 Polymorphism

Polymorphism allows different objects to respond to the same method or
interface in different ways.

```python
class APIValidator:

    def validate(self):
        print("Validating API response")

class UIValidator:

    def validate(self):
        print("Validating UI elements")

class AIValidator:

    def validate(self):
        print("Validating AI output")

validators = [
    APIValidator(),
    UIValidator(),
    AIValidator()
]

for validator in validators:
    validator.validate()
```

Output:

```text
Validating API response
Validating UI elements
Validating AI output
```

Each object implements `validate()` differently.

**SDET application:** A test runner can call a common validation method
while API, UI, and AI validators implement their own validation
behavior.

### 3.4 Abstraction

Abstraction exposes essential behavior while hiding implementation
details. Python supports abstract base classes through the `abc` module.

```python
from abc import ABC, abstractmethod

class BaseValidator(ABC):

    @abstractmethod
    def validate(self, response):
        pass

class APIValidator(BaseValidator):

    def validate(self, response):
        return response.status_code == 200

class AIValidator(BaseValidator):

    def validate(self, response):
        return len(response) > 0
```

-   `BaseValidator` defines a contract.
-   Concrete child classes implement `validate()`.
-   A class with unimplemented abstract methods cannot be instantiated.

**SDET application:** Define a common contract for different validator
types while allowing each validator to implement its own logic.

## 4. Instance methods, class methods, and static methods

```python
class TestConfig:

    framework_name = "PyTest Framework"

    def __init__(self, browser):
        self.browser = browser

    # Instance method
    def get_browser(self):
        return self.browser

    # Class method
    @classmethod
    def get_framework_name(cls):
        return cls.framework_name

    # Static method
    @staticmethod
    def validate_url(url):
        return url.startswith("https://")

config = TestConfig("Chrome")

print(config.get_browser())
print(TestConfig.get_framework_name())
print(TestConfig.validate_url("https://example.com"))
```

| Method | Python passes | Typical use |
|---|---|---|
| Instance | `self` | Read the browser on this object |
| Class | `cls` | Read a shared framework name |
| Static | Neither | Validate a status code |

Important points:

-   An instance method receives the instance as `self`.
-   A class method receives the class as `cls`.
-   A static method receives neither automatically.
-   `@classmethod` and `@staticmethod` are decorators.

## Quick revision sheet

Create two instances. Compare instance attributes with a shared class attribute. Explain why a status check might need neither one.

[Open the assignment and quiz](Practice.md#lesson-1)

[Day 1 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Python_Functions_Closures_Decorators_for_SDET.md)
