# Day 1 -- Python for SDET 3 / GenAI Quality Engineer

## Lesson 1: Object-Oriented Programming (OOP)

### Learning objectives

By the end of this lesson, you should be able to:

-   Explain classes, objects, attributes, and methods.
-   Understand `self` and `__init__`.
-   Apply the four pillars of OOP: encapsulation, inheritance,
    polymorphism, and abstraction.
-   Distinguish instance methods, class methods, and static methods.
-   Apply OOP concepts to a Python test automation framework.

------------------------------------------------------------------------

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

``` python
class LoginPage:

    def __init__(self, username, password):
        self.username = username
        self.password = password

    def login(self):
        print("Username:", self.username)
        print("Password:", self.password)
        print("Login button clicked")


login1 = LoginPage("admin", "admin123")
login1.login()
```

`LoginPage` is the class. `login1` is an object created from it.

> In production frameworks, avoid printing or logging real passwords.
> Use secure configuration or a secrets manager.

------------------------------------------------------------------------

## 2. Classes, objects, `self`, and `__init__`

``` python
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

``` text
Vipin SDET
Rahul QA
```

### `self`

`self` refers to the current object. It is the conventional first
parameter of an instance method; it is not a reserved Python keyword.

When this is called:

``` python
emp1.show_details()
```

Python effectively passes `emp1` as the first argument:

``` python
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

------------------------------------------------------------------------

## 3. The four pillars of OOP

### 3.1 Encapsulation

Encapsulation groups data and methods together and provides controlled
access to an object's internal state.

``` python
class LoginPage:

    def __init__(self, username, password):
        self.username = username
        self.__password = password

    def get_password(self):
        return self.__password


login = LoginPage("admin", "secret123")

print(login.username)
print(login.get_password())
```

-   `username` is public.
-   `__password` uses name mangling.
-   `get_password()` provides access through a method.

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

``` python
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

``` python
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

``` text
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

``` python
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

------------------------------------------------------------------------

## 4. Instance methods, class methods, and static methods

``` python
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

  -----------------------------------------------------------------------
  Method type             First argument          Typical purpose
  ----------------------- ----------------------- -----------------------
  Instance method         `self`                  Uses or changes
                                                  object-specific data

  Class method            `cls`                   Uses or changes
                                                  class-level data; can
                                                  be an alternative
                                                  constructor

  Static method           None automatically      Utility behavior
                                                  related to the class
  -----------------------------------------------------------------------

Important points:

-   An instance method receives the instance as `self`.
-   A class method receives the class as `cls`.
-   A static method receives neither automatically.
-   `@classmethod` and `@staticmethod` are decorators.

------------------------------------------------------------------------

## 5. Practical exercise: Build a mini automation framework class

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

### Starter template

``` python
class BaseTest:
    framework_name = "PyTest Framework"

    def __init__(self, browser):
        # TODO: store browser
        pass

    def start_test(self):
        # TODO: print browser
        pass

    @classmethod
    def get_framework_name(cls):
        # TODO: return framework name
        pass

    @staticmethod
    def validate_status_code(status_code):
        # TODO: return True only for 200
        pass


# TODO: create Chrome and Firefox objects
# TODO: call methods and print results
```

### Expected behavior

Your implementation should demonstrate that:

-   Each object stores its own browser.
-   The class method returns the framework name.
-   The static method validates a status code without needing an object.

Do not look at a solution first. Implement it independently and run it.

------------------------------------------------------------------------

## 6. Interview assessment

Try these questions without searching online.

### Multiple-choice questions

**Q1. What is the difference between a class and an object?**

A. They are exactly the same\
B. A class is a blueprint; an object is its instance\
C. An object is a blueprint; a class is its instance\
D. A class only stores variables

**Q2. What is the purpose of `self` in Python?**

A. It creates a class\
B. It refers to the current object\
C. It is a Python keyword\
D. It initializes the Python interpreter

**Q3. What does `__init__` do?**

A. Destroys an object\
B. Initializes an object's attributes\
C. Creates inheritance\
D. Makes a method private

**Q4. Which OOP pillar allows a child class to reuse parent-class
functionality?**

A. Encapsulation\
B. Polymorphism\
C. Inheritance\
D. Abstraction

**Q5. Which OOP concept allows different classes to implement the same
method differently?**

A. Encapsulation\
B. Polymorphism\
C. Inheritance\
D. Abstraction

**Q6. What does `@staticmethod` do?**

A. Automatically passes `self`\
B. Automatically passes `cls`\
C. Defines a method without automatic `self` or `cls`\
D. Makes a method abstract

### Answer key

Complete the quiz before checking these answers.

```{=html}
<details>
```
```{=html}
<summary>
```
Reveal answers and explanations
```{=html}
</summary>
```
1.  **B** --- A class defines structure and behavior; an object is an
    instance of that class.
2.  **B** --- `self` refers to the instance on which an instance method
    is called.
3.  **B** --- `__init__` initializes an object's state.
4.  **C** --- Inheritance allows a child class to reuse and extend
    parent functionality.
5.  **B** --- Polymorphism allows different implementations through a
    common interface.
6.  **C** --- A static method does not automatically receive an instance
    or class argument.

```{=html}
</details>
```
### Conceptual interview questions

Answer in your own words:

1.  What is the difference between inheritance and polymorphism? Give an
    example from a Selenium automation framework.
2.  Why would you use abstraction in an automation framework?
3.  What is the difference between `self`, `cls`, and a static method?

------------------------------------------------------------------------

## 7. Lesson 1 pass criteria

You should be able to:

-   [ ] Explain classes and objects.
-   [ ] Explain `self` and `__init__`.
-   [ ] Explain all four pillars of OOP with examples.
-   [ ] Distinguish instance, class, and static methods.
-   [ ] Complete the `BaseTest` practical exercise.
-   [ ] Score at least 5 out of 6 in the MCQ assessment.
-   [ ] Answer the three conceptual interview questions clearly.

**Do not move to Lesson 2 (Decorators) until the practical exercise and
assessment have been reviewed.**

------------------------------------------------------------------------

## Quick revision sheet

  -----------------------------------------------------------------------
  Concept                             Remember
  ----------------------------------- -----------------------------------
  Class                               Blueprint

  Object                              Instance of a class

  Attribute                           Data stored on a class or object

  Method                              Function defined inside a class

  `self`                              Current instance

  `__init__`                          Object initializer

  Encapsulation                       Bundle data and behavior; control
                                      access

  Inheritance                         Reuse and extend parent
                                      functionality

  Polymorphism                        Common interface, different
                                      behavior

  Abstraction                         Define essential behavior and hide
                                      implementation details

  `@classmethod`                      Receives `cls`

  `@staticmethod`                     Receives no automatic `self` or
                                      `cls`
  -----------------------------------------------------------------------

**End of Lesson 1 -- Python OOP for SDET.**
