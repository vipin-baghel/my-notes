# Robot Framework interview guide for a five-year SDET

Questions are grouped by topic and retain their original numbers. Examples target Robot Framework 7.5.1. Start with Q1 and Q74 for your framework walkthrough. Practise Q60, Q62 and Q66 locally. Browser and API examples require application-specific fixtures.

- [Framework architecture and test design](#framework-architecture-and-test-design)
- [Variables, keywords and control flow](#variables-keywords-and-control-flow)
- [Fixtures and failure handling](#fixtures-and-failure-handling)
- [Python libraries and reporting](#python-libraries-and-reporting)
- [Browser automation](#browser-automation)
- [API, asynchronous workflows and database testing](#api-asynchronous-workflows-and-database-testing)
- [Execution, parallelism and CI](#execution-parallelism-and-ci)
- [Reliability and maintenance](#reliability-and-maintenance)
- [Engineering and interview practice](#engineering-and-interview-practice)

## Framework architecture and test design

### 1. Explain your automation framework and its components

A practical Python automation framework can include:

- **Test Runner:** Pytest or Robot Framework executes tests and reports results. Robot uses setups, teardowns and tags. Configure retries separately.
- **Test Data:** JSON, YAML, CSV, Excel, environment variables, or external APIs provide test data.
- **Page Object Model:** Selenium locators and page actions are encapsulated in Python page classes.
- **Library Layer:** Robot Framework custom libraries wrap reusable Python/Selenium functionality.
- **Resource and Keyword Files:** Robot Framework `.resource` files define reusable keywords and setup behavior.
- **Utilities and Helpers:** Logging, screenshots, waits, database/API clients, and browser setup are kept in shared modules.
- **Configuration:** Environment-specific base URLs and credentials are loaded from configuration files or environment variables.
- **Reporting:** Pytest HTML/Allure reports or Robot Framework's `report.html` and `output.xml` provide execution results.
- **Continuous Integration:** Jenkins or another CI system runs tests in containers or virtual environments and publishes reports.

#### Robot Framework example structure

```text
project/
├── resources/
│   ├── common.resource
│   └── locators.resource
├── tests/
│   ├── login.robot
│   └── checkout.robot
├── libraries/
│   ├── BrowserLibrary.py
│   └── DatabaseLibrary.py
├── data/
│   └── test_data.yaml
├── requirements.txt
└── robot.yaml  (optional tooling configuration)
```

### 74. What does a strong framework walkthrough sound like?

“I would keep checkout scenarios in Robot, reusable user actions in resources and service clients in Python. Each test creates its own cart through an API. The UI submits once and exposes an order reference. A bounded read verifies the same order reached the expected state. Teardown removes only owned data. CI retains the first failure and a correlation ID so we can separate product failures from environment issues.”

Adapt this to a real project. Name one decision you owned, a constraint, a failure you diagnosed and a measured outcome. Distinguish personal contributions from team work.

### 51. What happens when you run a .robot file?

Robot builds a suite model, selects tests, resolves imports and variables as execution scopes open, runs fixtures and keywords, and records results. A library implements operations such as HTTP calls. The runner controls their order and reports their outcomes.

- A directory can be a parent suite. Its `__init__.robot` can coordinate suite setup and teardown. Keywords and variables defined there do not automatically become available in child files. Import a shared resource where needed.
- A `.resource` file holds reusable keywords, variables and imports. It has no executable test cases. A variable file supplies data. A Python library supplies executable keywords.
- Settings configure the suite. Variables declare data. Test Cases describe outcomes. Keywords define reusable steps. Comments hold ignored text. Tasks is the alternative section for process automation. Keep tests and tasks separate.
- Separate cells with two or more spaces or a tab. One space stays inside the name or value. Start a continuation row with `...`. Use `${EMPTY}` for an empty string, `${SPACE}` for a space and `${None}` for Python None. Quotes normally become part of the value.

### 4. Explain a Robot Framework test suite and resource file

A suite contains test cases, setup/teardown definitions, variables, imports, and tags.

#### Test suite example

```robotframework
*** Settings ***
Documentation     Login feature tests
Resource          ../resources/common.resource
Test Setup        Open Application
Test Teardown     Close Application
Test Tags         smoke

*** Test Cases ***
Valid Login
    Login With Credentials    ${VALID_USER}    %{VALID_PASSWORD}
    Dashboard Should Be Visible    ${VALID_USER}
```

#### Resource file example

```robotframework
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${BASE_URL}       %{BASE_URL}
${VALID_USER}     %{VALID_USER}
${BROWSER}        Chrome

*** Keywords ***
Open Application
    Open Browser    ${BASE_URL}    ${BROWSER}
    Maximize Browser Window

Close Application
    Close Browser

Login With Credentials
    [Arguments]    ${username}    ${password}
    Input Text      id=username    ${username}
    Input Password    id=password    ${password}
    Click Button    id=login

Dashboard Should Be Visible
    [Arguments]    ${expected_user}
    Wait Until Element Is Visible    css=[data-testid="dashboard"]    10 s
    Element Text Should Be    id=current-user    ${expected_user}
```

Set BASE_URL, VALID_USER and VALID_PASSWORD in the environment. Adapt the locators to your application. Each test opens a fresh browser. Verifying the identity catches a stale session that a dashboard visibility check alone would miss. See Q70 for log protection.

### 2. What is the Page Object Model?

The **Page Object Model (POM)** separates web UI locators and interactions from test logic.

Each page has a Python class containing:

- Element locators
- Methods for actions such as login or search
- Page-level validation methods

This keeps tests readable and reduces maintenance when the UI changes.

#### Selenium Python example

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC


class LoginPage:
    def __init__(self, driver):
        self.driver = driver
        self.username = (By.ID, "username")
        self.password = (By.ID, "password")
        self.login_button = (By.ID, "login")

    def login(self, username: str, password: str) -> None:
        wait = WebDriverWait(self.driver, 10)
        wait.until(EC.visibility_of_element_located(self.username)).send_keys(username)
        wait.until(EC.visibility_of_element_located(self.password)).send_keys(password)
        wait.until(EC.element_to_be_clickable(self.login_button)).click()
```

A page object can check that its page loaded. Keep business expectations in the test so a reader can see what the scenario proves.

### 6. What are the advantages and disadvantages of POM?

#### Advantages

- UI locator changes can be maintained in one place.
- Page actions are reusable.
- Tests read like user workflows.
- Page logic is separated from assertions and test data.

#### Disadvantages

- It adds setup and abstraction overhead.
- It may be unnecessary for very small projects.
- Poorly designed page classes can become large and duplicate complex test logic.

### 5. What is the Singleton design pattern?

The **Singleton** pattern ensures that a class has one instance and provides shared access to it.

It can be useful for one browser configuration or shared session manager, but it should be used carefully because global state can make parallel tests unreliable.

#### Python example

```python
class Singleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance


first = Singleton()
second = Singleton()

assert first is second
```

This implementation is process-local and lacks thread synchronization. Each Pabot process can create a separate instance.

### 36. How do you design a scalable automation framework from scratch for web, API, or mobile?

A scalable framework should separate test intent from implementation details.

#### Core modules

- **Configuration:** Environment URLs, credentials, timeouts, and browser settings.
- **Driver or client factories:** Browser, API, and mobile session creation.
- **Page objects:** Web UI locators and actions.
- **Resource and keyword layer:** Robot Framework reusable workflows.
- **Domain helpers:** Business workflows that combine UI, API, or database operations.
- **Test data:** Factories, fixtures, JSON/YAML data, or generated records.
- **Wait utilities:** Centralized, condition-based waiting.
- **Logging and reporting:** Structured logs and evidence collection.
- **Cleanup:** Close sessions and remove owned records in teardown. Use expiry or a scheduled cleanup for abandoned data if a worker is killed.

#### Useful design patterns

- Page Object Model
- Factory pattern for drivers and API clients
- Strategy pattern for environment or browser behavior
- Builder pattern for test data
- Dependency injection for clean fixtures
- Facade pattern for complex service workflows
- Repository pattern for database and API setup

Example factory for Selenium:

```python
from selenium import webdriver


def create_driver(browser: str, headless: bool = True):
    if browser == "chrome":
        options = webdriver.ChromeOptions()
        if headless:
            options.add_argument("--headless=new")
        return webdriver.Chrome(options=options)

    if browser == "firefox":
        options = webdriver.FirefoxOptions()
        if headless:
            options.add_argument("--headless")
        return webdriver.Firefox(options=options)

    raise ValueError(f"Unsupported browser: {browser}")
```

The framework should be modular so web, API, and mobile tests share configuration, reporting, data, and CI behavior.

## Variables, keywords and control flow

### 52. Why does a keyword receive three arguments when you passed one list?

| Syntax | Meaning |
|---|---|
| `${items}` | Pass the entire object as one argument. |
| `@{items}` | Expand its elements into positional arguments. |
| `&{options}` | Expand a mapping into named arguments. Keys must suit the receiving keyword. |
| `${orders}[0][id]` | Read the first order's ID. |
| `%{TEST_ENV=qa}` | Read an environment variable, defaulting to qa. |

Plain `42` is normally text unless argument conversion applies. `${42}` is an integer. `Should Be Equal As Integers` accepts numeric strings, so it can conceal an API type regression. For an integer contract, check `type($value) is int` in an expression before checking its value.

### 53. Which variable wins when CI and a resource both define it?

For initial values, an individual `--variable` overrides command-line variable files. Those override the suite file's Variables section, which overrides imported resource and variable files. Among equal-priority imported definitions the first import wins. A local assignment during execution can shadow the initial value.

- `VAR    ${id}    A1` defaults to local scope. In a user keyword it disappears on return. Prefer RETURN when the caller needs it.
- `VAR    ${id}    A1    scope=TEST` makes it available to later keywords in the same test. SUITE shares within that suite. GLOBAL spans that Robot execution, with no cross-process synchronization.
- `Set Variable` returns a value for assignment. `Set Test Variable` changes visibility. Neither copies a mutable dictionary. Make a deep copy when nested values must be isolated.
- `${CURDIR}` follows the file containing the reference. `${EXECDIR}` follows the launch directory. `${OUTPUT DIR}` follows the results directory. This distinction often explains CI file failures.

### 20. How do you pass data to Selenium tests?

Data can come from:

- Pytest fixtures
- Robot Framework variables
- YAML or JSON files
- CSV or Excel files
- Environment variables
- Secrets managers
- APIs or databases

#### Pytest fixture example

```python
import pytest


@pytest.fixture
def login_data():
    return {
        "username": "test_user",
        "password": "test_password",
    }


def test_login(login_data):
    assert login(login_data["username"], login_data["password"])
```

#### Robot Framework YAML example

```yaml
login_data:
  username: test_user
  password: test_password
```

```robotframework
*** Settings ***
Variables    ../data/test_data.yaml
```

Install PyYAML. From tests/login.robot the relative path above follows Q1. Read `${login_data}[username]` from the mapping. Robot ignores case in variable names, so login_data avoids a collision with Q4's VALID_USER scalar. Keep real passwords outside YAML.

### 54. How do you design a reusable keyword interface?

`[Arguments]    ${sku}    ${qty}=1    @{extras}    ${currency}=INR    &{options}` accepts a required SKU, optional quantity, extra positional values, a named-only currency and remaining named options. Prefer a short explicit signature for business actions. Use flexible arguments in adapters that forward options.

Use `RETURN    ${id}    ${total}` and assign to two cells in the caller. For embedded arguments such as `Order ${id} Should Be Paid`, keep patterns distinct. Robot ignores case, spaces and underscores in ordinary keyword matching. A local user keyword takes priority over resource keywords, then external libraries, then standard libraries. Resolve collisions explicitly with `Payments.Get Status` or import a library `WITH NAME` alias (modern syntax `AS`).

Given, When, Then, And and But prefixes can be stripped during keyword lookup if the full name has no match. They improve readability but do not enforce step order or create assertions.

### 59. How do IF, FOR and WHILE differ?

Use IF for a decision, FOR for a known collection and WHILE for a changing condition. Use `IN ENUMERATE` for indexes and `IN ZIP` for paired inputs. Check lengths first if unmatched entries must fail. Set an explicit WHILE limit. BREAK exits the loop and CONTINUE skips to its next iteration.

In expressions, `$name` supplies the actual object. `${name}` substitutes its representation before evaluation, which can break on quotes or newlines. Compare actual Booleans or convert input explicitly. The string False is nonempty.

### 66. How would you organize standard libraries?

BuiltIn is available automatically. Import Collections for list and dictionary operations, String for parsing, DateTime for timestamps and durations, OperatingSystem for files and Process for child processes. Check the process result's rc, stdout and stderr as appropriate. A launched command can complete with a nonzero exit code.

```robotframework
*** Settings ***
Library    Collections

*** Test Cases ***
Find Duplicate Order References
    @{ids}=    Create List    A7    B2    A7    C9    B2
    @{seen}=    Create List
    @{duplicates}=    Create List
    FOR    ${id}    IN    @{ids}
        IF    $id in $seen
            IF    $id not in $duplicates
                Append To List    ${duplicates}    ${id}
            END
            CONTINUE
        END
        Append To List    ${seen}    ${id}
    END
    @{expected}=    Create List    A7    B2
    Lists Should Be Equal    ${duplicates}    ${expected}
```

This version demonstrates list mutation and expansion. Repeated list membership can take quadratic time. For large inputs expose the set-based helper from Q46 through Python.

### 19. What is the difference between Scenario and Scenario Outline?

A Gherkin Scenario describes one example. A Scenario Outline creates a separate scenario for every Examples row. Pytest parameterization also produces separate cases.

#### Pytest parameterization

```python
import pytest


@pytest.mark.parametrize(
    "username, password",
    [
        ("valid_user", "valid_password"),
        ("another_user", "another_password"),
    ],
)
def test_login(username, password):
    assert login(username, password)
```

#### Robot Framework

```robotframework
*** Test Cases ***
First User Signs In
    [Template]    Login Should Succeed
    %{FIRST_USER}    %{FIRST_PASSWORD}

Second User Signs In
    [Template]    Login Should Succeed
    %{SECOND_USER}    %{SECOND_PASSWORD}

*** Keywords ***
Login Should Succeed
    [Arguments]    ${username}    ${password}
    Login With Credentials    ${username}    ${password}
    Dashboard Should Be Visible    ${username}
```

Use Q4's resource and per-test fixtures. Set the four example environment variables. Each named test now starts signed out and has its own result. Combining both rows under one test would share a session and a result. See Q55.

### 55. When would you use templates, loops or DataDriver?

Use a loop to check multiple details of one outcome. Use a template to apply the same rule to multiple input sets. Robot normally attempts later template rows after an ordinary row failure. One failed row fails its enclosing test. Setup and teardown run once per test.

For independent reporting and reruns, give each example a test name under `Test Template` as in Q60. For hundreds of spreadsheet cases, the separate DataDriver library can generate tests. Validate headers, stable unique names, missing cells and leading zeros before execution. Avoid hiding business logic in spreadsheets.

### 60. Live coding exercise — calculate shipping and check a rejection

Save as `shipping.robot` and run `python -m robot shipping.robot`. The rule grants free shipping from 500 inclusive. Explain why a boundary error would identify a specific test.

```robotframework
*** Settings ***
Test Template    Shipping Should Cost

*** Test Cases ***
Below Threshold    499    50
At Threshold       500    0
Above Threshold    501    0

Negative Amount Is Invalid
    [Template]    NONE
    Run Keyword And Expect Error    EQUALS:Negative amount    Shipping Fee    -1

*** Keywords ***
Shipping Should Cost
    [Arguments]    ${amount}    ${expected}
    ${fee}=    Shipping Fee    ${amount}
    Should Be Equal As Integers    ${fee}    ${expected}

Shipping Fee
    [Arguments]    ${amount}
    ${value}=    Convert To Integer    ${amount}
    IF    $value < 0
        Fail    Negative amount
    ELSE IF    $value >= 500
        RETURN    ${0}
    END
    RETURN    ${50}
```

This exercise implements the rule locally. In an application test, call the real pricing component and retain independently derived expected values.

## Fixtures and failure handling

### 23. What fixtures or setup mechanisms are used in Pytest and Robot Framework?

#### Pytest fixtures

```python
import pytest
from selenium import webdriver


@pytest.fixture
def driver():
    browser = webdriver.Chrome()
    yield browser
    browser.quit()
```

#### Robot Framework settings

```robotframework
*** Settings ***
Suite Setup       Open Application
Suite Teardown    Close Application
Test Setup        Prepare Test
Test Teardown     Capture Test Result
```

Robot Framework keywords provide setup and teardown behavior at suite, test, or keyword level.

### 24. Explain setup and teardown execution order

#### Pytest

Setup and teardown follow fixture scope:

```text
Session fixtures
Module fixtures
Class fixtures
Function fixtures
Function fixture teardown
Class fixture teardown
Module fixture teardown
Session fixture teardown
```

#### Robot Framework

```text
Suite Setup
Test Setup
Test Keywords
Test Teardown
Suite Teardown
```

This is the successful path. Test setup and teardown repeat for each test. See Q56 for the failure paths.

### 56. What runs after a setup failure?

| Failure | Expected result |
|---|---|
| Suite setup | Affected tests fail without running their bodies or test fixtures. That suite's teardown still runs. |
| Test setup | Body is skipped, test fails and test teardown runs. Other independent tests can run. |
| Test body | Normal execution stops on unhandled failure. Test teardown runs. |
| Test teardown | A passing test becomes failed. Teardown normally continues remaining cleanup steps after ordinary failures. |
| Suite teardown | All tests in that suite can end up failed, including previously passing tests. |

Use one named orchestration keyword per fixture setting. A test's `[Setup]` overrides the default Test Setup. `[Setup]    NONE` disables it. A user keyword can own its own `[Teardown]`. Capture evidence before closing sessions. Check `${TEST STATUS}` and `${TEST MESSAGE}` in test teardown. Register created IDs immediately so cleanup tolerates partial setup.

### 57. How do you handle expected and unexpected failures?

| Intent | Technique | Common mistake |
|---|---|---|
| Assert a known rejection | `Run Keyword And Expect Error` with a precise pattern | A wildcard accepts an unrelated connection failure. |
| Recover from a specific condition | TRY / EXCEPT with a matching message, ELSE on success, FINALLY for cleanup | Robot matches error text, not Python exception classes. Bare EXCEPT can hide defects. |
| Branch on a probe | `Run Keyword And Return Status` returns a Boolean | Ignoring False turns a required check into a false pass. |
| Inspect a failure | `Run Keyword And Ignore Error` returns PASS/FAIL plus value or message | A nonempty FAIL string is truthy. Compare explicitly. |
| Collect independent mismatches | `Run Keyword And Continue On Failure` | The test still fails. Avoid dependent actions after a bad prerequisite. |

Use `Fail` for a violated requirement, `Skip` for a documented unmet precondition and `Fatal Error` only when execution cannot safely proceed across the run. Ordinary error handlers cannot reliably catch syntax errors, Robot timeouts or fatal errors.

### 22. How do you execute one test repeatedly?

#### Pytest

Use `pytest-repeat`:

```bash
pytest --count=5 tests/test_login.py
```

#### Robot Framework

Inside a test, a loop repeats steps under one result and normally stops at the first failure. Logout must restore the initial state.

```robotframework
FOR    ${index}    IN RANGE    5
    Login With Credentials    ${VALID_USER}    %{VALID_PASSWORD}
    Logout
END
```

Repetition should be used for stability analysis, not as a substitute for fixing intermittent failures.

For independent measurements, invoke Robot once per attempt with distinct output directories.

### 58. How do you poll without creating duplicate transactions?

Submit once, save the returned ID and retry a read-only assertion such as `Wait Until Keyword Succeeds    30 s    2 s    Order Should Be Paid    ${id}`. The inner keyword must fail while pending. Simply returning False counts as a successful call.

Use `3x` for at most three attempts including the first. A normal interval follows each failed attempt. Bound each HTTP call separately. If FAILED is terminal, use a bounded WHILE loop with explicit branches so a rejection fails immediately. Include the last observed state and correlation ID in the failure.

## Python libraries and reporting

### 62. How do you expose a Python library and control its state?

Save as `Cart.py` beside `cart.robot`. The decorator limits the public keyword surface. Type hints let Robot convert literal numeric arguments. An exception fails the keyword.

```python
from robot.api.deco import keyword, library

@library(scope="TEST")
class Cart:
    def __init__(self):
        self.units = 0

    @keyword("Add Units")
    def add_units(self, count: int) -> int:
        if count <= 0:
            raise ValueError("Count must be positive")
        self.units += count
        return self.units
```

```robotframework
*** Settings ***
Library    Cart.py

*** Test Cases ***
Accumulate Within A Test
    Add Units    2
    ${total}=    Add Units    3
    Should Be Equal    ${total}    ${5}

Start With A Fresh Cart
    ${total}=    Add Units    1
    Should Be Equal    ${total}    ${1}
```

Run `python -m robot cart.robot`. Change TEST to SUITE as a debugging exercise. In the displayed order the second test then sees six units. TEST gives each test a fresh class instance, SUITE shares within a suite and GLOBAL shares across the execution. Module libraries are global. A suite setup using a TEST-scoped library has a separate instance from the tests.

A static library exposes methods. A dynamic library advertises names via `get_keyword_names` and dispatches via `run_keyword`. A hybrid advertises names but implements normal methods. Use the static API unless runtime discovery solves a concrete problem. Generate documentation with `python -m robot.libdoc Cart.py Cart.html`.

### 11. How do you generate reports?

#### Pytest

Common report formats include:

- **pytest-html:** HTML reports
- **Allure:** Detailed reports and history
- **JUnit XML:** CI-compatible reports

```bash
pytest --html=reports/report.html --junitxml=reports/results.xml
```

#### Robot Framework

Robot Framework generates:

- `report.html`
- `log.html`
- `output.xml`
- Optional xUnit or other reporter formats

```bash
robot --outputdir reports tests/
```

In Jenkins, reports can be archived and published using HTML Publisher or Allure plugins.

### 12. How do you customize reports after test execution?

Custom reports can include:

- Browser and operating-system details
- Environment name and build number
- Screenshots
- Logs and API response details
- Business-readable step descriptions

#### Robot Framework post-processing

```bash
python -m robot.rebot --name "Checkout regression" --reporttitle "Checkout results" -d published reports/output.xml
```

Rebot regenerates HTML from saved results without re-executing tests. For custom metrics, traverse the saved model with a ResultVisitor. For live events, register a listener as in Q63. A call to logger.info alone only writes a message.

In Pytest, custom sections or attachments can be added in fixtures or hooks.

### 63. Listener, pre-run modifier or Rebot?

Save as `audit.py` and run `python -m robot --listener audit.py cart.robot`. Expect two console lines starting with AUDIT.

```python
from robot.api import logger

ROBOT_LISTENER_API_VERSION = 3

def end_test(data, result):
    logger.console(f"AUDIT {result.longname} {result.status}")
```

An API v3 listener receives live model objects. The end_test status is observed before suite teardown can change outcomes. For final metrics read the completed output with `robot.api.ExecutionResult` and a `ResultVisitor`. A pre-run modifier changes the suite model before execution, for example to partition tests by historical duration. Record the selected names so a missing test is visible.

### 10. How do you rerun failed test cases?

#### Pytest

The first command requires `pytest-rerunfailures`. The second uses the built-in pytest cache.

```bash
pytest --reruns 2
pytest --lf
```

- `--reruns 2` retries failed tests twice.
- `--lf` reruns tests that failed in the last session. By default it runs all selected tests if no failures are cached.

#### Robot Framework

Use `--rerunfailed` for failed cases or `--rerunfailedsuites` for entire failed suites. Save each attempt separately and merge results with Rebot. Q61 shows the complete command sequence.

### 61. How do you rerun failed tests and preserve evidence?

Use the first command for the initial run. Run the next two only when the first output contains failed tests. Keep the same suite hierarchy, names, build and data definitions.

```bash
python -m robot -d first tests/
python -m robot -d retry --rerunfailed first/output.xml tests/
python -m robot.rebot --merge -d final --xunit junit.xml first/output.xml retry/output.xml
```

- `--rerunfailed` selects failed tests. `--rerunfailedsuites` reruns whole failed suites.
- Rebot processes results offline. Merge replaces matching results with later ones. Without merge, combining independent runs preserves them as separate suites. Merging different browsers can erase useful distinctions.
- Keep first and retry artifacts. A failure followed by a pass signals instability worth investigating. Capture the initial exit code before CI stops on failure. Codes 1–249 count failed tests, 250 means at least 250, and 252 indicates invalid data or options. Diagnose runner errors separately. Do not blindly suppress status codes.
- `report.html` summarizes outcomes, `log.html` shows keyword detail and `output.xml` feeds downstream processing. Verify linked screenshots survive publishing. A merged report alone cannot establish first-pass reliability.

## Browser automation

### 68. SeleniumLibrary or Browser library?

SeleniumLibrary drives WebDriver and fits an existing Grid investment. Browser uses Playwright and offers isolated contexts and actionability checks. Budget for its runtime and browser installation. Evaluate both on the same difficult flow, measuring first-pass reliability, runtime, evidence and maintenance.

Use Q4 as the comparison flow. Measure whether both implementations wait for the correct signed-in identity after navigation.

### 8. Explain Selenium WebDriver initialization

WebDriver initialization starts a browser session and provides an interface for controlling the browser.

#### Python Selenium example

```python
from selenium import webdriver

options = webdriver.ChromeOptions()
options.add_argument("--start-maximized")

driver = webdriver.Chrome(options=options)
try:
    driver.get("https://example.com")
finally:
    driver.quit()
```

For Selenium Manager or locally available drivers, `webdriver.Chrome()` is usually sufficient. The browser and driver versions must remain compatible.

### 13. What types of waits are available in Selenium?

#### Implicit wait

Tells WebDriver how long to poll for elements during element searches.

```python
driver.implicitly_wait(10)
```

#### Explicit wait

Waits for a specific condition:

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.by import By

wait = WebDriverWait(driver, 10)
element = wait.until(
    EC.visibility_of_element_located((By.ID, "submit"))
)
```

#### Fluent wait

A fluent wait provides custom polling and ignored exceptions:

```python
from selenium.webdriver.support.ui import WebDriverWait

from selenium.common.exceptions import StaleElementReferenceException

wait = WebDriverWait(
    driver,
    timeout=15,
    poll_frequency=0.5,
    ignored_exceptions=(StaleElementReferenceException,),
)
```

Explicit waits are preferred because they are targeted and easier to diagnose.

Avoid combining implicit and explicit waits. Ignore only expected transient errors and re-locate stale elements on each poll. A visible, enabled button can still be covered by an overlay. Wait for that overlay to disappear.

### 14. Write code for an explicit wait

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

wait = WebDriverWait(driver, 10)
element = wait.until(
    EC.visibility_of_element_located((By.ID, "elementId"))
)
```

### 34. How do you handle dynamic web elements in Selenium?

Use stable locators and explicit waits:

```python
from selenium.webdriver.common.by import By

submit_button = (
    By.XPATH,
    "//button[contains(normalize-space(), 'Submit')]",
)

wait.until(EC.element_to_be_clickable(submit_button)).click()
```

Prefer `id`, `name`, stable data attributes, or accessible roles. Avoid brittle indexes and generated XPath values.

### 15. Write code for drag and drop

#### Selenium Python

```python
from selenium.webdriver.common.action_chains import ActionChains

source = driver.find_element(By.ID, "source")
target = driver.find_element(By.ID, "target")

ActionChains(driver).drag_and_drop(source, target).perform()
```

#### Robot Framework

```robotframework
Drag And Drop    id=source    id=target
```

### 16. How do you switch to different browser windows?

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

main_window = driver.current_window_handle
before = set(driver.window_handles)
driver.find_element(By.ID, "open-checkout").click()
wait = WebDriverWait(driver, 10)
opened = wait.until(lambda d: set(d.window_handles) - before)
assert len(opened) == 1
try:
    driver.switch_to.window(opened.pop())
    wait.until(EC.title_contains("Checkout"))
finally:
    driver.switch_to.window(main_window)
```

With SeleniumLibrary, save the previous handle returned by Switch Window.

```robotframework
${original}=    Switch Window    title:Checkout    timeout=10 s
TRY
    Title Should Be    Checkout
FINALLY
    Switch Window    ${original}
END
```

### 17. Why are Selenium window handles stored as a set or collection?

Selenium can expose window handles through a collection such as a set or list:

- Each window handle is a unique browser identifier.
- Iteration allows selection based on title or URL.
- The collection can change when a new tab or window opens.

Python provides `driver.window_handles`, which is a list of active window handles.

```python
handles = set(driver.window_handles)
```

Handle order is unspecified. Use the set difference in Q16 when the action should open one new window.

### 18. Write code to take a screenshot

#### Selenium Python

```python
from pathlib import Path
from uuid import uuid4

folder = Path("reports/screenshots")
folder.mkdir(parents=True, exist_ok=True)
assert driver.save_screenshot(str(folder / f"login_{uuid4().hex}.png"))
```

#### Robot Framework

```robotframework
Capture Page Screenshot    login-{index}.png
```

Use a separate output directory per worker and attempt to avoid overwriting evidence.

### 69. A click passes but the order never appears. What do you investigate?

Confirm the correct window, frame and user. For an iframe use Select Frame and restore with Unselect Frame. Re-locate elements after a re-render. Wait for application readiness, click once and assert the resulting order ID. Correlate the browser request with backend logs. No request suggests a UI issue. A successful response with stale UI suggests a rendering or synchronization issue. Avoid a second click until the first outcome is known.

## API, asynchronous workflows and database testing

### 27. What is the difference between 201 and 204 HTTP status codes?

- **201 Created:** A resource was successfully created.
- **204 No Content:** The request succeeded, but the response does not contain a body.

### 28. What is the difference between 401 and 403 HTTP status codes?

- **401 Unauthorized:** The request lacks valid authentication credentials. The response must include a WWW-Authenticate challenge.
- **403 Forbidden:** The server understood the request and refuses it. This alone does not prove the caller was authenticated.

### 29. What are the components of an API request?

An API request includes:

- Endpoint or URL
- HTTP method
- Headers
- Query parameters
- Path parameters
- Request body
- Authentication

Timeouts and retry policies configure the client. They are separate from the HTTP message.

#### Python requests example

```python
import requests

response = requests.post(
    "https://api.example.com/users",
    json={"name": "Vipin"},
    headers={"Authorization": "Bearer token"},
    timeout=10,
)

assert response.status_code == 201
```

### 30. What is the difference between query parameters and path parameters?

#### Query parameters

Used for filtering or optional parameters:

```text
/users?role=qa&page=2
```

#### Path parameters

Used to identify a specific resource:

```text
/users/123
```

```python
response = requests.get(
    "https://api.example.com/users/123",
    params={"role": "qa"},
)
```

### 67. How do you test a negative API response in Robot?

This RequestsLibrary example assumes a controlled fixture with an absent ID and a documented error code. Supply API_BASE through your environment.

```robotframework
*** Settings ***
Library           RequestsLibrary
Suite Setup       Create Session    orders    %{API_BASE}    verify=${True}    max_retries=0
Suite Teardown    Delete All Sessions

*** Test Cases ***
Unknown Order Returns Domain Error
    ${response}=    GET On Session    orders    /orders/missing-123    expected_status=404    timeout=5
    ${body}=    Set Variable    ${response.json()}
    Should Be Equal    ${body}[code]    ORDER_NOT_FOUND
```

An explicit expected status lets the negative case reach the payload assertion. A gateway's generic 404 should not pass. Use a session for shared headers or cookies, isolate identities, and avoid leaking authentication between tests. For a create flow, verify the returned ID with a separate read and clean up only the created record.

### 43. How do you validate APIs beyond status codes?

Validation should cover:

- Response schema
- Required fields and data types
- Contract and unknown-field behavior
- Authentication and authorization
- Token expiry and refresh
- Idempotency
- Retry behavior
- Caching headers
- Pagination
- Error payload consistency
- Response time and SLA
- Service state after the request

#### Python example

```python
import requests
from jsonschema import validate

SCHEMA = {
    "type": "object",
    "required": ["id", "name"],
    "properties": {
        "id": {"type": "integer"},
        "name": {"type": "string"},
    },
}

response = requests.post(
    "https://api.example.com/users",
    json={"name": "Vipin"},
    headers={"Authorization": "Bearer test-token"},
    timeout=5,
)

assert response.status_code == 201
assert response.elapsed.total_seconds() < 1.0
validate(instance=response.json(), schema=SCHEMA)
```

Requests elapsed measures time through response headers. Measure full body consumption separately for end-to-end timing. Idempotency means repeated identical requests have the same intended effect as one. Retry a POST only with an explicit contract such as a supported idempotency key. For retry tests, verify whether the request and downstream operation are safe to repeat.

### 44. How do you test microservices and asynchronous workflows?

Use contract, integration, and event-level testing.

#### Approaches

- Contract tests for producer-consumer boundaries.
- API tests for synchronous interactions.
- Message queue tests for event delivery.
- Polling or event listeners for eventual consistency.
- Correlation IDs for tracing requests across services.
- Schema registry or compatible contract changes.
- Dead-letter queue checks for failed events.
- Retries and duplicate-event handling.
- Circuit breaker and timeout simulations.
- Third-party mocks or controlled test doubles.

Example polling pattern:

```python
import time
import requests


def wait_for_status(url: str, expected: str, timeout: int = 30) -> str:
    deadline = time.monotonic() + timeout
    while time.monotonic() < deadline:
        response = requests.get(url, timeout=5)
        response.raise_for_status()
        status = response.json()["status"]
        if status == expected:
            return status
        time.sleep(1)
    raise TimeoutError(f"Status did not reach {expected}")
```

Use a bounded timeout and inspect logs or queue state when the result never arrives.

The deadline limits when a poll starts. An in-flight request or sleep can overshoot it. Account for remaining time when setting per-call limits.

### 45. How do you verify backend state with SQL?

SQL checks should confirm business effects without testing unrelated implementation details.

#### Count records

```sql
SELECT COUNT(*)
FROM orders
WHERE customer_id = 123;
```

#### Verify joins

```sql
SELECT o.id, o.status, c.email
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.id = 456;
```

#### Verify aggregates

```sql
SELECT customer_id, SUM(amount) AS total_amount
FROM payments
WHERE status = 'completed'
GROUP BY customer_id
HAVING SUM(amount) > 1000;
```

#### Verify consistency

```sql
SELECT COUNT(*) AS inconsistent_records
FROM orders o
LEFT JOIN payments p ON p.order_id = o.id
WHERE o.status = 'paid'
  AND p.id IS NULL;
```

Python database verification should parameterize values and close connections.

```python
cursor.execute(
    "SELECT status FROM orders WHERE id = %s",
    (order_id,),
)
status = cursor.fetchone()
assert status == ("paid",)
```

The left join catches missing payments. A failed payment still matches the join. For settlement checks, sum successful payments per order and currency and compare with the amount due. Adapt the placeholder syntax to the database driver.

## Execution, parallelism and CI

### 21. How do you decide test-case priorities?

Prioritize tests based on:

- Business-critical workflows
- Frequently used features
- Financial or security impact
- Areas changing frequently
- Known defect locations
- Time required for feedback
- Smoke and sanity coverage
- End-to-end versus unit-level coverage

Robot Framework can use tags:

```robotframework
*** Test Cases ***
Valid Login
    [Tags]    smoke    critical
    Login With Credentials    ${VALID_USER}    %{VALID_PASSWORD}
```

Run selected priorities with:

```bash
robot --include critical tests/
robot --exclude slow tests/
```

The critical tag selects a group. It does not change order or enforce a release gate. Configure the gate in CI.

### 64. Which commands should you be able to explain at a whiteboard?

```bash
python -m robot --version
python -m robot --dryrun tests/
python -m robot --include "smokeANDapi" --exclude quarantine tests/
python -m robot --include smoke --include contract tests/
python -m robot --skip maintenance --variable ENV:qa tests/
python -m robot --test "At Threshold" shipping.robot
python -m robot --randomize tests:42 tests/
python -m robot --argumentfile ci.args tests/
```

AND requires both tags. Repeated includes select either. Exclusion removes matching tests, whereas skip retains a visible skipped result. A passed run can still have skipped coverage. Check expected test counts. Reuse a random seed to reproduce order dependence. An argument file centralizes repeatable CLI options. Keep secrets out of it.

Dry run catches many import, keyword and argument errors. It cannot prove locator correctness, service availability or runtime data validity. Library imports can still execute Python initialization. Use Robocop for static checks and run a real smoke test after linting.

### 3. How do you run Robot Framework tests in parallel?

Robot Framework does not execute test cases in parallel by default. Use **Pabot** to split suites or test cases across processes.

```bash
pabot --processes 4 tests/
```

You can run a subset using tags:

```bash
pabot --processes 4 --include regression tests/
```

For Selenium Grid or remote browser execution, each Pabot process should receive an independent browser session and test data.

Pabot schedules suites by default. Grid allocates browser sessions. See Q65 for the cost of splitting individual tests.

### 7. What is Selenium Grid?

**Selenium Grid** distributes browser tests across multiple machines and browser environments.

It allows tests to run:

- On different operating systems
- In Chrome, Firefox, Edge, or other browsers
- In parallel on multiple nodes
- Inside containers or virtual machines

#### Selenium 4 Grid example

```python
from selenium import webdriver

options = webdriver.ChromeOptions()

driver = webdriver.Remote(
    command_executor="http://localhost:4444",
    options=options,
)
```

Release the remote session with driver.quit() in a finally block as in Q8. Otherwise a failed test can occupy a Grid slot.

### 37. How do you implement parallel test execution safely?

Parallel execution requires isolated browser sessions, test data, and process state.

#### Key practices

- Create one WebDriver instance per test or worker.
- Never share WebDriver objects or mutable global variables.
- Use a unique test record or prefix for each worker.
- Store worker or test identifiers in environment variables.
- Use thread-local or fixture-scoped state.
- Avoid singleton browser state in parallel runs.
- Use separate temporary directories and download folders.
- Clean only data owned by the current test.
- Assign ports, browser profiles, and Selenium Grid sessions dynamically.

#### Pytest example

```python
import pytest
from selenium import webdriver


@pytest.fixture
def driver():
    browser = webdriver.Chrome()
    yield browser
    browser.quit()
```

```bash
pytest -n 4
pabot --processes 4 tests/
```

For Robot Framework, Pabot can isolate suites across processes, but shared resources such as databases or external systems still need unique test data.

Install pytest-xdist for pytest -n. Pabot is a separate package named robotframework-pabot.

### 65. Why do eight Pabot workers give little speedup?

Compare `pabot --processes 4 tests/` with `pabot --processes 4 --testlevelsplit tests/`. One long suite can dominate suite-level scheduling. Test-level splitting can repeat expensive suite setup and teardown. Measure setup time, Grid queue time, API throttling and worker idle time.

If four Grid slots serve eight single-browser workers, at most four such sessions run concurrently. Use a run ID plus a test-specific ID for data. Lease scarce accounts through PabotLib resource sets and release them during cleanup. Lock only the shared operation. A global lock around every test serializes the suite.

### 38. How do you reduce a two-hour regression suite?

Use a combination of strategies rather than only increasing worker count.

#### Recommended approach

1. Measure each suite, test, and setup step.
2. Run independent tests in parallel.
3. Shard suites across CI runners.
4. Separate smoke, sanity, regression, and full suites.
5. Move data-only and algorithm checks to unit or API tests.
6. Use API calls for setup and cleanup.
7. Remove fixed sleeps and unnecessary navigation.
8. Cache safe setup artifacts.
9. Run targeted tests using tags or change detection.
10. Split large end-to-end flows into smaller focused tests.

#### Example Robot Framework tags

```robotframework
*** Test Cases ***
Login Smoke Test
    [Tags]    smoke    critical
    Open Application
    Login With Credentials    ${VALID_USER}    %{VALID_PASSWORD}
```

```bash
robot --include smoke tests/
robot --exclude slow tests/
```

API setup can create products or users faster than UI setup. UI tests should verify UI behavior and critical end-to-end journeys rather than repeating all backend cases.

Include the dashboard identity assertion from Q4 and close the browser in teardown. Timing a login click alone misses failures after submission.

### 39. How do you manage test data across environments?

Use environment-specific configuration plus isolated test data.

```python
from dataclasses import dataclass
import os


@dataclass(frozen=True)
class EnvironmentConfig:
    base_url: str
    api_url: str


def load_config() -> EnvironmentConfig:
    environment = os.getenv("TEST_ENV", "qa")
    if environment == "qa":
        return EnvironmentConfig(
            base_url="https://qa.example.com",
            api_url="https://api-qa.example.com",
        )
    if environment == "staging":
        return EnvironmentConfig(
            base_url="https://staging.example.com",
            api_url="https://api-staging.example.com",
        )
    raise ValueError(f"Unsupported test environment: {environment}")
```

For isolation:

- Generate a unique ID per test run.
- Create required data through APIs or fixtures.
- Store created IDs and clean them in teardown.
- Use database transactions for non-production integration tests.
- Avoid shared mutable accounts.
- Reset or seed known data only through controlled tooling.
- Never use real user or production secret data.

### 33. What is the use of Jenkins in an automation framework?

Jenkins automates build and test execution.

It can:

- Start builds on Git commits or pull requests
- Create clean virtual environments
- Install dependencies
- Run Pytest or Robot Framework suites
- Execute tests on Selenium Grid
- Publish reports and screenshots
- Notify teams of failures
- Archive artifacts
- Gate deployments

#### Jenkins pipeline example

```groovy
pipeline {
    agent any

    stages {
        stage('Install') {
            steps {
                sh 'python -m pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                sh 'pytest --junitxml=reports/results.xml'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/**/*',
                             allowEmptyArchive: true
        }
    }
}
```

Add the Jenkins step `junit 'reports/results.xml'` in post/always for test trends. Archiving files alone only stores artifacts.

### 42. How do you integrate suites, reports, artifacts, and secrets into CI/CD?

#### CI pipeline responsibilities

- Install dependencies in a clean virtual environment.
- Load environment configuration and secrets through the CI secret store.
- Start Selenium Grid or browser containers.
- Run smoke, API, and UI suites at appropriate stages.
- Upload reports and evidence as artifacts.
- Publish JUnit, Allure, or Robot Framework reports.
- Mark unstable tests without hiding genuine failures.
- Run cleanup after tests.
- Notify teams with build and report links.

#### Example GitHub Actions-style steps

```yaml
- name: Install dependencies
  run: python -m pip install -r requirements.txt

- name: Run Robot Framework smoke tests
  env:
    TEST_ENV: qa
    API_TOKEN: ${{ secrets.API_TOKEN }}
  run: |
    robot --include smoke --outputdir reports tests/

- name: Upload artifacts
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: robot-reports
    path: reports/
```

Secrets should:

- Be stored in Jenkins credentials, GitHub secrets, or a vault.
- Never appear in source control or reports.
- Use short-lived credentials where possible.
- Be masked in logs.
- Be scoped to the environment and pipeline.

### 70. How do you keep secrets out of Robot reports?

Inspect the entire path from CI injection to keyword arguments, return values, HTTP logs, screenshots and archived files. Environment injection alone does not redact resolved values. Use Input Password for SeleniumLibrary password fields and inspect enclosing user keywords too. Keep sensitive operations inside a small library that returns safe metadata. Test redaction using a synthetic marker in a disposable run before publishing artifacts.

## Reliability and maintenance

### 35. How do you make automation tests stable and maintainable?

- Use explicit waits instead of fixed sleeps.
- Close browsers in teardown steps.
- Keep independent test data for parallel execution.
- Use POM or Robot resource/custom-library layers.
- Assert only relevant behavior.
- Keep tests independent and retryable.
- Capture screenshots and logs on failure.
- Clean test data after execution.
- Isolate secrets and environment configuration.
- Run smoke tests first and full regression in CI.

### 40. How do you debug a test that passes locally but fails in CI?

Follow a repeatable debugging process:

1. Compare browser, OS, driver, Python, and dependency versions.
2. Compare environment variables and secrets.
3. Check available CPU, memory, disk, and network limits.
4. Check timezone, locale, resolution, and browser headless mode.
5. Review CI logs around setup and teardown.
6. Download screenshots, videos, Robot keyword logs, or Playwright traces.
7. Reproduce with CI-like configuration or container.
8. Re-run the test multiple times in CI.
9. Check for timing, shared test data, stale sessions, or external dependencies.
10. Add targeted diagnostics only where they help, not noisy logs everywhere.

Useful CI diagnostics include:

- Browser console logs
- Selenium server logs
- Network or API logs
- Test worker and Pabot process IDs
- Start and end timestamps
- Build and commit identifiers

Robot TRACE adds detailed keyword information. Browser traces can show page snapshots and network events when configured. Review both for sensitive data before sharing.

### 71. Why does a test pass alone and fail in a suite?

Run the failing test alone, then with its predecessor, then in reverse order. Inspect shared cookies, module globals, mutated dictionaries, cached sessions and stale database rows. Reproduce with a fixed seed. Replace the hidden dependency with explicit setup. Verify both orders and parallel execution after the fix.

### 41. What is your policy for flaky tests?

Every unexpected failure should be classified before changing the test.

#### Policy

| State | Action |
|---|---|
| Reproduce | Confirm the failure locally or in CI |
| Diagnose | Identify timing, isolation, environment, or product issues |
| Fix | Repair test synchronization or the application defect |
| Quarantine | Temporarily exclude a proven infrastructure/flaky test |
| Track | Record owner, failure count, run count, and Jira or issue ID |
| Remove | Delete tests that no longer provide useful coverage |

Do not automatically retry every failure because retries can hide real defects. Retries may be limited to infrastructure failures or known asynchronous behavior.

Track:

- Pass and fail rate
- Failure clusters
- Flakiness count
- Test age and ownership
- Rerun count
- Production escapes

A dashboard can combine Pytest JUnit XML or Robot `output.xml` data with build metadata.

### 73. How would you prove a framework change helped?

Compare equivalent runs with the same selection, environment and worker count. Track median and p95 duration, first-attempt failures, retry recoveries, skips and time to diagnose. If 20 of 500 tests fail initially and 15 recover, first-pass success is 96% and recovery among initial failures is 75%, assuming no skips. Investigate those 15 before classifying them as flaky.

### 72. How do you upgrade an older Robot suite?

Inventory Python, Robot, library, runner and report consumer versions. RF 4 introduced native IF, RF 5 added TRY/EXCEPT, WHILE and RETURN, and RF 7 added VAR and user keyword setup. Prefer RETURN over legacy [Return]. Upgrade a representative subset first. Compare discovered test names, skip counts, failure messages and downstream XML ingestion. RF 7 changed the output XML format. Use `--legacyoutput` temporarily for an older consumer when needed.

## Engineering and interview practice

### 9. Explain the Maven lifecycle

Maven is more common in Java projects. In a Python project, equivalent concepts are handled by tools such as `pip`, `venv`, `pytest`, `robot`, packaging tools, and CI scripts.

| Maven phase | Approximate Python counterpart |
|---|---|
| `validate` | Dependency and configuration checks |
| `compile` | Package compilation, where required |
| `test` | `pytest` or `robot` |
| `package` | Build a wheel or source distribution |
| `verify` | Run integration tests and quality checks |
| `install` | Install the built project locally. Maven stores its artifact in the local repository. |
| `deploy` | Publish artifacts to a package repository |

### 31. How do you resolve conflicts in Git?

Run `git status` first. If a merge or rebase is in progress, resolve each conflicted file, remove conflict markers, stage the resolutions with `git add <file>` and review `git diff --cached`. Run relevant tests. Use `git merge --continue` for a merge or `git rebase --continue` for a rebase. Repeat if later commits conflict. Verify the final branch before pushing.

### 32. What is the difference between `git pull` and a Git patch?

#### `git pull`

Downloads changes from the remote repository and merges or rebases them into the local branch.

```bash
git pull origin main
```

#### Git patch

A patch contains differences that can be shared and applied independently.

```bash
git format-patch -1 --stdout > changes.patch
```

On the receiving branch choose one method. Use `git apply changes.patch` for working tree changes or `git am changes.patch` to recreate a commit with its author and message.

### 25. What is the defect life cycle?

A defect commonly progresses through:

1. **New:** The defect is reported.
2. **Assigned:** It is assigned to a developer or team.
3. **In Progress:** The root cause and fix are investigated.
4. **Fixed:** The implementation is completed.
5. **Retest:** QA reruns the test and related scenarios.
6. **Verified/Closed:** The defect is closed after successful verification.
7. **Reopened:** It is reopened if the fix is incomplete or causes a regression.
8. **Deferred:** It is scheduled for a later release.

Automation evidence should include logs, screenshots, output files, and environment details.

### 26. What is the difference between Agile and the Waterfall model?

#### Agile

- Iterative and incremental
- Adapts to changing requirements
- Uses continuous feedback
- Automates regression early
- Delivers working software frequently

#### Waterfall

- Sequential and phase-driven
- Requirements are usually fixed early
- Testing often begins after implementation
- Changes require formal replanning
- Releases occur after full completion

Modern automation is commonly aligned with Agile CI/CD pipelines.

### 47. How do you decide whether a scenario belongs at unit, API, or UI level?

Use the test pyramid and risk.

| Layer | Best use |
|---|---|
| Unit | Pure logic, calculations, validation, transformation |
| API | Contracts, authentication, database side effects, service behavior |
| UI | User workflow, navigation, browser behavior, critical rendering |

#### Decision guidelines

- Test algorithms at unit level.
- Test API fields and status behavior at API level.
- Test only critical end-to-end business workflows through UI.
- Avoid duplicating the same validation across every layer.
- Add UI coverage for issues unique to browser integration.

### 48. A critical bug reaches production despite automation coverage. How do you run root-cause analysis?

Run a blameless review.

#### Steps

1. Reproduce and contain the issue.
2. Preserve logs, traces, tickets, deployments, and build data.
3. Identify the missed requirement or behavior.
4. Determine whether unit, API, UI, or exploratory testing should catch it.
5. Examine test scope, tags, environment differences, and false positives.
6. Find whether CI skipped or misconfigured the test.
7. Write a regression test at the lowest effective layer.
8. Add missing observability or monitoring.
9. Assign owners and deadlines.
10. Share lessons across teams.

Example regression test:

```python
def test_single_discount_calculation():
    assert calculate_total(100, discount=10) == 90
```

Focus on process and system improvements rather than blaming individuals.

This unit assertion covers one calculation. For duplicate submission, replay the same trigger against the same order and verify the persisted total and exactly one discount entry.

### 49. How do you shift quality left?

Quality should begin before code reaches QA.

#### Practices

- Add acceptance criteria and test scenarios during refinement.
- Write unit and API tests alongside application code.
- Review pull requests for testability and missing coverage.
- Provide reusable test fixtures and fake services.
- Run tests on every pull request.
- Add static analysis and code coverage.
- Require contract tests for service boundaries.
- Review observability and failure behavior.
- Pair with developers on defect reproduction and design.

#### Pull request review checklist

- Are new fields and errors covered?
- Are boundaries and null values tested?
- Is test data isolated?
- Are external dependencies controlled?
- Can failures be reproduced clearly?
- Are metrics or logs available?
- Is test performance acceptable?

### 50. Where do you use AI or LLM tools in test authoring and triage?

AI can assist with repetitive and time-consuming work.

#### Useful uses

- Generate draft test cases from requirements.
- Suggest missing edge cases.
- Convert BDD or acceptance criteria to test outlines.
- Summarize logs and failure evidence.
- Group similar failures.
- Draft release-test summaries.
- Suggest locator or refactoring options.
- Explain stack traces or SQL failures.

#### Guardrails

- Review every generated test before merging.
- Verify selectors against the real application.
- Use trusted source requirements and repository context.
- Never send secrets or personal data to external tools.
- Run deterministic assertions rather than AI-generated judgments.
- Verify API payloads and schemas.
- Require human approval for production-impact decisions.
- Track AI-assisted changes through normal code review.

Example AI-generated test should still be grounded in an assertion:

```python
def test_login_rejects_invalid_password():
    response = login("valid_user", "invalid_password")
    assert response.status_code == 401
```

### 46. What coding problems may be asked, and how should you solve them?

Common problems include:

- Reverse or palindromically compare strings
- Count character or word frequency
- Find duplicates
- Merge or filter lists
- Group records by key
- Find the first or second largest value
- Implement sorting or binary search
- Check valid pairs or balanced structures
- Build small utility helpers

Use clear input validation, descriptive names, and unit tests.

#### Find duplicates while preserving order

```python
def find_duplicates(items: list) -> list:
    seen = set()
    duplicates = set()
    result = []

    for item in items:
        if item in seen and item not in duplicates:
            result.append(item)
            duplicates.add(item)
        seen.add(item)

    return result
```

Time complexity is O(n) on average, and space complexity is O(n).

#### Count character frequency

```python
from collections import Counter


def character_frequency(text: str) -> dict[str, int]:
    return dict(Counter(text.lower()))
```

Always explain:

- Time and space complexity
- Duplicate handling
- Case sensitivity
- Null or empty input
- Unhashable values
- Large or streaming input
- Stable ordering

The duplicate finder assumes hashable elements and preserves the order of second occurrences. For B, A, A, B it returns A, B.

### 75. What should you practise without notes?

1. Write Q60 from scratch. Break the threshold deliberately, rerun the failed test and merge the results. Explain why the first artifact matters.
2. Predict both cart totals under TEST and SUITE. Add a zero-quantity case that checks the exact failure message.
3. Design a parallel checkout run with six workers, three accounts and two Grid slots. Explain where workers wait and how a crashed worker's data is recovered.
4. Diagnose a green build with missing coverage. Compare selected names, exclusions, skipped tests, suppressed failures and the report consumed by CI.

## Reference material

Use the [Robot Framework User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html) for execution rules, [BuiltIn](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html) for failure handling and [Collections](https://robotframework.org/robotframework/latest/libraries/Collections.html) for mutable data. Check the installed library versions against [Pabot](https://github.com/mkorpela/pabot), [SeleniumLibrary](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html), [Browser](https://robotframework-browser.org/) and [RequestsLibrary](https://marketsquare.github.io/robotframework-requests/doc/RequestsLibrary.html).
