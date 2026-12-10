# Essential Questions for 4–8 Years Experience

Answers below use **Python, Selenium, Pytest, and Robot Framework**.

## 1. Explain your automation framework and its components

A practical Python automation framework can include:

- **Test Runner:** Pytest or Robot Framework executes tests and provides fixtures, tags, retries, and reporting.
- **Test Data:** JSON, YAML, CSV, Excel, environment variables, or external APIs provide test data.
- **Page Object Model:** Selenium locators and page actions are encapsulated in Python page classes.
- **Library Layer:** Robot Framework custom libraries wrap reusable Python/Selenium functionality.
- **Resource and Keyword Files:** Robot Framework `.resource` files define reusable keywords and setup behavior.
- **Utilities and Helpers:** Logging, screenshots, waits, database/API clients, and browser setup are kept in shared modules.
- **Configuration:** Environment-specific base URLs and credentials are loaded from configuration files or environment variables.
- **Reporting:** Pytest HTML/Allure reports or Robot Framework's `report.html` and `output.xml` provide execution results.
- **Continuous Integration:** Jenkins or another CI system runs tests in containers or virtual environments and publishes reports.

### Robot Framework example structure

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
└── robot.yaml
```

## 2. What is the Page Object Model?

The **Page Object Model (POM)** separates web UI locators and interactions from test logic.

Each page has a Python class containing:

- Element locators
- Methods for actions such as login or search
- Page-level validation methods

This keeps tests readable and reduces maintenance when the UI changes.

### Selenium Python example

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

## 3. How do you run Robot Framework tests in parallel?

Robot Framework does not execute test cases in parallel by default. Use **Pabot** to split suites or test cases across processes.

```bash
pabot --processes 4 tests/
```

You can run a subset using tags:

```bash
pabot --processes 4 --include regression tests/
```

For Selenium Grid or remote browser execution, each Pabot process should receive an independent browser session and test data.

## 4. Explain a Robot Framework test suite and resource file

A suite contains test cases, setup/teardown definitions, variables, imports, and tags.

### Test suite example

```robotframework
*** Settings ***
Documentation     Login feature tests
Resource          ../resources/common.resource
Suite Setup       Open Application
Suite Teardown    Close Application
Test Tags         smoke

*** Test Cases ***
Valid Login
    Login With Credentials    ${VALID_USER}    ${VALID_PASSWORD}
    Dashboard Should Be Visible
```

### Resource file example

```robotframework
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${BASE_URL}       https://example.com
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
    Input Text      id=password    ${password}
    Click Button    id=login
```

## 5. What is the Singleton design pattern?

The **Singleton** pattern ensures that a class has one instance and provides shared access to it.

It can be useful for one browser configuration or shared session manager, but it should be used carefully because global state can make parallel tests unreliable.

### Python example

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

## 6. What are the advantages and disadvantages of POM?

### Advantages

- UI locator changes can be maintained in one place.
- Page actions are reusable.
- Tests read like user workflows.
- Page logic is separated from assertions and test data.

### Disadvantages

- It adds setup and abstraction overhead.
- It may be unnecessary for very small projects.
- Poorly designed page classes can become large and duplicate complex test logic.

## 7. What is Selenium Grid?

**Selenium Grid** distributes browser tests across multiple machines and browser environments.

It allows tests to run:

- On different operating systems
- In Chrome, Firefox, Edge, or other browsers
- In parallel on multiple nodes
- Inside containers or virtual machines

### Selenium 4 Grid example

```python
from selenium import webdriver

options = webdriver.ChromeOptions()

driver = webdriver.Remote(
    command_executor="http://localhost:4444",
    options=options,
)
```

## 8. Explain Selenium WebDriver initialization

WebDriver initialization starts a browser session and provides an interface for controlling the browser.

### Python Selenium example

```python
from selenium import webdriver

options = webdriver.ChromeOptions()
options.add_argument("--start-maximized")

driver = webdriver.Chrome(options=options)
driver.get("https://example.com")
```

For Selenium Manager or locally available drivers, `webdriver.Chrome()` is usually sufficient. The browser and driver versions must remain compatible.

## 9. Explain the Maven lifecycle

Maven is more common in Java projects. In a Python project, equivalent concepts are handled by tools such as `pip`, `venv`, `pytest`, `robot`, packaging tools, and CI scripts.

| Maven phase | Python equivalent |
|---|---|
| `validate` | Dependency and configuration checks |
| `compile` | Package compilation, where required |
| `test` | `pytest` or `robot` |
| `package` | Build a wheel or source distribution |
| `verify` | Run integration tests and quality checks |
| `install` | Install dependencies or packages locally |
| `deploy` | Publish artifacts to a package repository |

## 10. How do you rerun failed test cases?

### Pytest

Use the `pytest-rerunfailures` plugin:

```bash
pytest --reruns 2
pytest --lf
```

- `--reruns 2` retries failed tests twice.
- `--lf` reruns tests that failed in the last session.

### Robot Framework

Use `rerun-onfailure` in Pabot or rerun failed Robot suites:

```bash
robot --rerunfailed output.xml tests/
robot --merge output.xml rerun.xml merged.xml
```

The `robot --rerunfailed` option reruns cases recorded as failed in the previous output file.

## 11. How do you generate reports?

### Pytest

Common report formats include:

- **pytest-html:** HTML reports
- **Allure:** Detailed reports and history
- **JUnit XML:** CI-compatible reports

```bash
pytest --html=reports/report.html --junitxml=reports/results.xml
```

### Robot Framework

Robot Framework generates:

- `report.html`
- `log.html`
- `output.xml`
- Optional xUnit or other reporter formats

```bash
robot --outputdir reports tests/
```

In Jenkins, reports can be archived and published using HTML Publisher or Allure plugins.

## 12. How do you customize reports after test execution?

Custom reports can include:

- Browser and operating-system details
- Environment name and build number
- Screenshots
- Logs and API response details
- Business-readable step descriptions

### Robot Framework listener example

```python
from robot.api import logger


def log_status(test_name: str, status: str) -> None:
    logger.info(f"{test_name}: {status}")
```

In Pytest, custom sections or attachments can be added in fixtures or hooks.

## 13. What types of waits are available in Selenium?

### Implicit wait

Tells WebDriver how long to poll for elements during element searches.

```python
driver.implicitly_wait(10)
```

### Explicit wait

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

### Fluent wait

A fluent wait provides custom polling and ignored exceptions:

```python
from selenium.webdriver.support.ui import WebDriverWait

wait = WebDriverWait(
    driver,
    timeout=15,
    poll_frequency=0.5,
    ignored_exceptions=(Exception,),
)
```

Explicit waits are preferred because they are targeted and easier to diagnose.

## 14. Write code for an explicit wait

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

wait = WebDriverWait(driver, 10)
element = wait.until(
    EC.visibility_of_element_located((By.ID, "elementId"))
)
```

## 15. Write code for drag and drop

### Selenium Python

```python
from selenium.webdriver.common.action_chains import ActionChains

source = driver.find_element(By.ID, "source")
target = driver.find_element(By.ID, "target")

ActionChains(driver).drag_and_drop(source, target).perform()
```

### Robot Framework

```robotframework
Drag And Drop    id=source    id=target
```

## 16. How do you switch to different browser windows?

```python
main_window = driver.current_window_handle

for handle in driver.window_handles:
    driver.switch_to.window(handle)
    if "Checkout" in driver.title:
        break

driver.switch_to.window(main_window)
```

In Robot Framework:

```robotframework
Switch Window    title:Checkout
Switch Window    main
```

## 17. Why are Selenium window handles stored as a set or collection?

Selenium can expose window handles through a collection such as a set or list:

- Each window handle is a unique browser identifier.
- Iteration allows selection based on title or URL.
- The collection can change when a new tab or window opens.

Python provides `driver.window_handles`, which is a list of active window handles.

```python
handles = set(driver.window_handles)
```

## 18. Write code to take a screenshot

### Selenium Python

```python
from datetime import datetime

timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
driver.save_screenshot(f"reports/screenshots/login_{timestamp}.png")
```

### Robot Framework

```robotframework
Capture Page Screenshot    screenshots/${TEST NAME}.png
```

## 19. What is the difference between Scenario and Scenario Outline?

The Python ecosystem uses similar concepts with parameterized tests.

### Pytest parameterization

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

### Robot Framework

```robotframework
*** Test Cases ***
Login With Multiple Users
    [Template]    Login Should Succeed
    valid_user       valid_password
    another_user     another_password

*** Keywords ***
Login Should Succeed
    [Arguments]    ${username}    ${password}
    Login With Credentials    ${username}    ${password}
    Dashboard Should Be Visible
```

## 20. How do you pass data to Selenium tests?

Data can come from:

- Pytest fixtures
- Robot Framework variables
- YAML or JSON files
- CSV or Excel files
- Environment variables
- Secrets managers
- APIs or databases

### Pytest fixture example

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

### Robot Framework YAML example

```yaml
valid_user:
  username: test_user
  password: test_password
```

```robotframework
*** Settings ***
Variables    data/test_data.yaml
```

## 21. How do you decide test-case priorities?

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
    Login With Credentials    ${VALID_USER}    ${VALID_PASSWORD}
```

Run selected priorities with:

```bash
robot --include critical tests/
robot --exclude slow tests/
```

## 22. How do you execute one test repeatedly?

### Pytest

Use `pytest-repeat`:

```bash
pytest --count=5 tests/test_login.py
```

### Robot Framework

Use a loop or Pabot repetitions:

```robotframework
FOR    ${index}    IN RANGE    5
    Login With Credentials    ${VALID_USER}    ${VALID_PASSWORD}
    Logout
END
```

Repetition should be used for stability analysis, not as a substitute for fixing intermittent failures.

## 23. What fixtures or setup mechanisms are used in Pytest and Robot Framework?

### Pytest fixtures

```python
import pytest
from selenium import webdriver


@pytest.fixture
def driver():
    browser = webdriver.Chrome()
    yield browser
    browser.quit()
```

### Robot Framework settings

```robotframework
*** Settings ***
Suite Setup       Open Application
Suite Teardown    Close Application
Test Setup        Prepare Test
Test Teardown     Capture Test Result
```

Robot Framework keywords provide setup and teardown behavior at suite, test, or keyword level.

## 24. Explain setup and teardown execution order

### Pytest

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

### Robot Framework

```text
Suite Setup
Test Setup
Test Keywords
Test Teardown
Suite Teardown
```

## 25. What is the defect life cycle?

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

## 26. What is the difference between Agile and the Waterfall model?

### Agile

- Iterative and incremental
- Adapts to changing requirements
- Uses continuous feedback
- Automates regression early
- Delivers working software frequently

### Waterfall

- Sequential and phase-driven
- Requirements are usually fixed early
- Testing often begins after implementation
- Changes require formal replanning
- Releases occur after full completion

Modern automation is commonly aligned with Agile CI/CD pipelines.

## 27. What is the difference between 201 and 204 HTTP status codes?

- **201 Created:** A resource was successfully created.
- **204 No Content:** The request succeeded, but the response does not contain a body.

## 28. What is the difference between 401 and 403 HTTP status codes?

- **401 Unauthorized:** Authentication is missing or invalid.
- **403 Forbidden:** The request is understood, but the authenticated user lacks permission.

## 29. What are the components of an API request?

An API request includes:

- Endpoint or URL
- HTTP method
- Headers
- Query parameters
- Path parameters
- Request body
- Authentication
- Timeout and retry configuration

### Python requests example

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

## 30. What is the difference between query parameters and path parameters?

### Query parameters

Used for filtering or optional options:

```text
/users?role=qa&page=2
```

### Path parameters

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

## 31. How do you resolve conflicts in Git?

```bash
git status
git pull
```

Then:

1. Open conflicted files.
2. Choose or combine the required changes.
3. Remove Git conflict markers.
4. Add the resolved files.
5. Commit and run tests.

```bash
git add <resolved-file>
git commit -m "Resolved merge conflicts"
git push
```

## 32. What is the difference between `git pull` and a Git patch?

### `git pull`

Downloads changes from the remote repository and merges or rebases them into the local branch.

```bash
git pull origin main
```

### Git patch

A patch contains differences that can be shared and applied independently.

```bash
git format-patch -1
git apply changes.patch
git am changes.patch
```

## 33. What is the use of Jenkins in an automation framework?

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

### Jenkins pipeline example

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

## 34. How do you handle dynamic web elements in Selenium?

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

## 35. How do you make automation tests stable and maintainable?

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

## 36. How do you design a scalable automation framework from scratch for web, API, or mobile?

A scalable framework should separate test intent from implementation details.

### Core modules

- **Configuration:** Environment URLs, credentials, timeouts, and browser settings.
- **Driver or client factories:** Browser, API, and mobile session creation.
- **Page objects:** Web UI locators and actions.
- **Resource and keyword layer:** Robot Framework reusable workflows.
- **Domain helpers:** Business workflows that combine UI, API, or database operations.
- **Test data:** Factories, fixtures, JSON/YAML data, or generated records.
- **Wait utilities:** Centralized, condition-based waiting.
- **Logging and reporting:** Structured logs and evidence collection.
- **Cleanup:** Guaranteed teardown for sessions and test records.

### Useful design patterns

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

## 37. How do you implement parallel test execution safely?

Parallel execution requires isolated browser sessions, test data, and process state.

### Key practices

- Create one WebDriver instance per test or worker.
- Never share WebDriver objects or mutable global variables.
- Use a unique test record or prefix for each worker.
- Store worker or test identifiers in environment variables.
- Use thread-local or fixture-scoped state.
- Avoid singleton browser state in parallel runs.
- Use separate temporary directories and download folders.
- Clean only data owned by the current test.
- Assign ports, browser profiles, and Selenium Grid sessions dynamically.

### Pytest example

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

## 38. How do you reduce a two-hour regression suite?

Use a combination of strategies rather than only increasing worker count.

### Recommended approach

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

### Example Robot Framework tags

```robotframework
*** Test Cases ***
Login Smoke Test
    [Tags]    smoke    critical
    Open Application
    Login With Credentials    ${VALID_USER}    ${VALID_PASSWORD}
```

```bash
robot --include smoke tests/
robot --exclude slow tests/
```

API setup can create products or users faster than UI setup. UI tests should verify UI behavior and critical end-to-end journeys rather than repeating all backend cases.

## 39. How do you manage test data across environments?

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

## 40. How do you debug a test that passes locally but fails in CI?

Follow a repeatable debugging process:

1. Compare browser, OS, driver, Python, and dependency versions.
2. Compare environment variables and secrets.
3. Check available CPU, memory, disk, and network limits.
4. Check timezone, locale, resolution, and browser headless mode.
5. Review CI logs around setup and teardown.
6. Download screenshots, videos, Robot traces, or Playwright traces.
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

## 41. What is your policy for flaky tests?

Every unexpected failure should be classified before changing the test.

### Policy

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

## 42. How do you integrate suites, reports, artifacts, and secrets into CI/CD?

### CI pipeline responsibilities

- Install dependencies in a clean virtual environment.
- Load environment configuration and secrets through the CI secret store.
- Start Selenium Grid or browser containers.
- Run smoke, API, and UI suites at appropriate stages.
- Upload reports and evidence as artifacts.
- Publish JUnit, Allure, or Robot Framework reports.
- Mark unstable tests without hiding genuine failures.
- Run cleanup after tests.
- Notify teams with build and report links.

### Example GitHub Actions-style steps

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

## 43. How do you validate APIs beyond status codes?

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

### Python example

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

For idempotency, repeated identical requests should not create duplicate records. For retry tests, verify whether the request and downstream operation are safe to repeat.

## 44. How do you test microservices and asynchronous workflows?

Use contract, integration, and event-level testing.

### Approaches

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
        status = response.json()["status"]
        if status == expected:
            return status
        time.sleep(1)
    raise TimeoutError(f"Status did not reach {expected}")
```

Use a bounded timeout and inspect logs or queue state when the result never arrives.

## 45. How do you verify backend state with SQL?

SQL checks should confirm business effects without testing unrelated implementation details.

### Count records

```sql
SELECT COUNT(*)
FROM orders
WHERE customer_id = 123;
```

### Verify joins

```sql
SELECT o.id, o.status, c.email
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.id = 456;
```

### Verify aggregates

```sql
SELECT customer_id, SUM(amount) AS total_amount
FROM payments
WHERE status = 'completed'
GROUP BY customer_id
HAVING SUM(amount) > 1000;
```

### Verify consistency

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

## 46. What coding problems may be asked, and how should you solve them?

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

### Find duplicates while preserving order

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

### Count character frequency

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

## 47. How do you decide whether a scenario belongs at unit, API, or UI level?

Use the test pyramid and risk.

| Layer | Best use |
|---|---|
| Unit | Pure logic, calculations, validation, transformation |
| API | Contracts, authentication, database side effects, service behavior |
| UI | User workflow, navigation, browser behavior, critical rendering |

### Decision guidelines

- Test algorithms at unit level.
- Test API fields and status behavior at API level.
- Test only critical end-to-end business workflows through UI.
- Avoid duplicating the same validation across every layer.
- Add UI coverage for issues unique to browser integration.

## 48. A critical bug reaches production despite automation coverage. How do you run root-cause analysis?

Run a blameless review.

### Steps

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
def test_discount_is_not_applied_twice():
    assert calculate_total(100, discount=10) == 90
```

Focus on process and system improvements rather than blaming individuals.

## 49. How do you shift quality left?

Quality should begin before code reaches QA.

### Practices

- Add acceptance criteria and test scenarios during refinement.
- Write unit and API tests alongside application code.
- Review pull requests for testability and missing coverage.
- Provide reusable test fixtures and fake services.
- Run tests on every pull request.
- Add static analysis and code coverage.
- Require contract tests for service boundaries.
- Review observability and failure behavior.
- Pair with developers on defect reproduction and design.

### Pull request review checklist

- Are new fields and errors covered?
- Are boundaries and null values tested?
- Is test data isolated?
- Are external dependencies controlled?
- Can failures be reproduced clearly?
- Are metrics or logs available?
- Is test performance acceptable?

## 50. Where do you use AI or LLM tools in test authoring and triage?

AI can assist with repetitive and time-consuming work.

### Useful uses

- Generate draft test cases from requirements.
- Suggest missing edge cases.
- Convert BDD or acceptance criteria to test outlines.
- Summarize logs and failure evidence.
- Group similar failures.
- Draft release-test summaries.
- Suggest locator or refactoring options.
- Explain stack traces or SQL failures.

### Guardrails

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
