# Day 2 -- Advanced Pytest for SDET 3 / GenAI Quality Engineer

## Lesson 6: conftest.py and Pytest Project Design

### Learning objectives

By the end of this lesson, you should be able to:

- Predict which fixtures a test can see and explain why a sibling fixture is invisible.
- Recognize the different jobs of `conftest.py`, pytest configuration, and ordinary Python modules.
- Use a scoped fixture override without mutating a shared parent object.
- Design a project where fast and integration suites can be run and diagnosed separately.
- Demonstrate full-run, smoke-subset, intentional-red, and fixture-setup outcomes.

**Prerequisite:** Day 2 fixtures, parametrization, hooks, markers, and plugins.  
**Setup:** Python 3.10+ and pytest; examples verified with pytest 8.4.2. The fictional returns app is local Python. No services or credentials are needed.

Run `python -m pytest --version` to see your version; install with `python -m pip install pytest` if needed. Use an empty practice folder for each project below. Run commands from that example's root, not inside its `tests` folder.

------------------------------------------------------------------------

## 1. What goes where?

Imagine two unit files and three policy integration files all need order data. Each has its own order fixture. One changes the field to `age_days`, another uses `days`, and neither says whether the resource connects to an external service. You want a common source of test data without pulling in unrelated dependencies.

A `conftest.py` file is discovered by pytest and can share fixtures and local hooks with relevant tests. You do not need to import it in a test. The runner config file sets choices such as registered markers and default collection paths. A regular application or helper module contains Python logic that runs independently of pytest.

| Job | Example location | Reason |
|---|---|---|
| Calculate a return verdict | `returns_rules.py` or an installed package | Works outside the test runner |
| Create fresh input shared by nearby tests | Nearest common `conftest.py` | Discovered in that branch of the tree |
| Register markers and default flags | `pytest.ini` or project config | Consistent in the documented project |
| Share pytest-specific reporting across repos | Deliberately loaded plugin | Versioned lifecycle extension |
| Check day 31 is denied | Test module | Expected outcome remains visible |

**Rule of thumb:** Place a fixture in the nearest directory containing all its consumers, not as high as possible. A large root conftest with many automatically started resources slows pure unit tests and makes failures harder to explain. Higher visibility is not better unless tests truly share that resource.

------------------------------------------------------------------------

## 2. Predict the fixture search

Create this practice tree in `01_visibility/`. There is no runner config yet.

```text
01_visibility/
└── tests/
    ├── conftest.py
    ├── unit/
    │   └── test_unit.py
    └── integration/
        ├── conftest.py
        └── test_client.py
```

```python
# file: tests/conftest.py
import pytest


@pytest.fixture
def order():
    print("SETUP: shared order")
    return {"id": "O-101", "status": "delivered", "age_days": 14}
```

```python
# file: tests/unit/test_unit.py
def test_order_has_id(order):
    print("TEST: unit id")
    assert order["id"] == "O-101"
```

```python
# file: tests/integration/conftest.py
import pytest


@pytest.fixture
def simulated_client():
    print("SETUP: simulated client")
    return {"channel": "integration", "network": False}
```

```python
# file: tests/integration/test_client.py
def test_client_is_local(order, simulated_client):
    print("TEST: local integration")
    assert order["status"] == "delivered"
    assert simulated_client["network"] is False
```

Run each lane independently:

```bash
python -m pytest -s -q tests/unit
python -m pytest -s -q tests/integration
```

Ignore dots and duration. The unit test prints the shared order setup and `TEST: unit id`, with **1 passed**. The integration test prints both setup lines and `TEST: local integration`, with **1 passed**. Both fixtures in the second test are independently function-scoped. Both run before the test. If one setup must precede another, declare a dependency instead of depending on their argument names or order.

### Pause and predict: the invisible sibling

Temporarily append this deliberately failing setup example to `tests/unit/test_unit.py`. Remove it after the diagnosis.

```python
# append file: tests/unit/test_unit.py
def test_wrong_lane(simulated_client):
    print("This body cannot run")
    assert simulated_client["network"] is False
```

Run `python -m pytest -q tests/unit/test_unit.py::test_wrong_lane`. Expect `fixture 'simulated_client' not found`, one **setup error**, and no test-body log. Pytest searches through visible definitions. It does not go up into `tests` and then back down into another child to discover a sibling’s fixture.

Point at the concrete path: `tests/unit/test_unit.py` can see fixtures in its own module and `tests/conftest.py`. `tests/integration` is not an ancestor. Running the full suite can collect both folders, but collecting both does not make their local fixtures shared.

**Better fix:** If the test genuinely exercises integration, move it to that lane. If it tests pure logic, remove the client requirement or use a clearly named local fake. Don't import a conftest, copy the sibling's resource, or move an expensive fixture to root just to silence an error.

------------------------------------------------------------------------

## 3. Build a project with a deliberate override

In a different folder `02_returns_project/`, build this tree. The standard practice policy allows delivered orders through day 30 inclusive. The regional policy allows through day 14 inclusive. Cancelled orders are never eligible. These are synthetic limits.

```text
02_returns_project/
├── pytest.ini
├── returns_rules.py
└── tests/
    ├── conftest.py
    ├── regional/
    │   ├── conftest.py
    │   └── test_regional.py
    └── unit/
        └── test_standard.py
```

```ini
# file: pytest.ini
[pytest]
testpaths = tests
addopts = --strict-markers
markers =
    contract: documented policy invariant
    smoke: smallest high-signal suite
```

```python
# file: returns_rules.py
def eligible(order, *, window):
    return order["status"] == "delivered" and 0 <= order["age_days"] <= window
```

```python
# file: tests/conftest.py
from types import MappingProxyType

import pytest


@pytest.fixture(scope="session")
def policy():
    print("SETUP: standard policy")
    return MappingProxyType({"name": "standard", "window": 30})


@pytest.fixture
def make_order():
    def build(age_days, *, status="delivered"):
        return {"status": status, "age_days": age_days}

    return build
```

```python
# file: tests/regional/conftest.py
from types import MappingProxyType

import pytest


@pytest.fixture(scope="session")
def policy(policy):
    print("SETUP: regional policy")
    return MappingProxyType({**policy, "name": "regional", "window": 14})
```

```python
# file: tests/regional/test_regional.py
import pytest

from returns_rules import eligible


@pytest.mark.contract
@pytest.mark.smoke
def test_regional_boundary(policy, make_order):
    assert policy["name"] == "regional"
    assert policy["window"] == 14
    assert eligible(make_order(14), window=policy["window"]) is True
    assert eligible(make_order(15), window=policy["window"]) is False
```

```python
# file: tests/unit/test_standard.py
import pytest

from returns_rules import eligible


@pytest.mark.contract
@pytest.mark.parametrize(
    ("age_days", "status", "expected"),
    [
        pytest.param(30, "delivered", True, id="day-30", marks=pytest.mark.smoke),
        pytest.param(31, "delivered", False, id="day-31"),
        pytest.param(14, "cancelled", False, id="cancelled"),
    ],
)
def test_standard_rules(policy, make_order, age_days, status, expected):
    assert policy["name"] == "standard"
    assert policy["window"] == 30
    order = make_order(age_days, status=status)
    assert eligible(order, window=policy["window"]) is expected
```


From `02_returns_project/`, run:

```bash
python -m pytest --collect-only -q
python -m pytest -s -q
python -m pytest -q -m smoke
python -m pytest -q 'tests/unit/test_standard.py::test_standard_rules[day-31]'
```

| Command | Expected evidence |
|---|---|
| Collection only | Four node IDs, including independent `[day-30]` and `[day-31]` rows; no fixture printouts |
| Full run | 4 passed; setup logs show one base preparation and one regional copy in this process |
| Smoke | 2 passed, 2 deselected; regional boundary and standard day 30 are selected |
| One node ID | 1 passed, and no regional override |

### Step-by-step: why this works

1. `pytest.ini` directs broad collection to `tests`. It also makes unknown markers errors. Because both marker names are declared, selection vocabulary is visible and test typos cannot silently look like new markers.
2. The shared `tests/conftest.py` gives both branches access to `make_order`. The builder makes a fresh dict each time it is called. Factory behavior and fixture caching are separate: when a test calls the cached builder twice, it still gets two order objects.
3. When a regional test asks for `policy`, the closest matching definition is regional. Its same-named fixture dependency is a supported override pattern: pytest resolves it to the next applicable fixture with that name, here the parent. It is not a direct Python call and it does not recurse into itself.
4. The regional fixture builds a **new** mapping using `{**policy,...}`. The standard tests still see the base mapping with window 30. If the structure contained nested lists, shallow copying would not isolate their mutation. Read-only mapping wrappers do not freeze nested values.
5. In a standard test, the regional definition is invisible. Pytest uses the shared fixture directly. A dedicated `regional_policy` name can be clearer when both policies are needed in one test or the distinction should not depend on placement.
6. Discrete node IDs make individual CI rows reproducible. Quote bracketed node IDs to avoid shell globbing. A green smoke subset supports only the scope it executed.

### Predict a counterexample

Flip the day-31 parameter's expected value to `True`. Because the policy is inclusive through day 30, this should produce one **assertion failure**. In this disposable project, make the edit, run only the day-31 node, confirm **1 failed**, and restore the expectation. If you still see green, check the selected ID, watched files and actual command output before interpreting it as a test weakness. Do not commit the inverted expected value.

### Follow the setup trace instead of guessing

Use `python -m pytest --setup-show -q tests/regional/test_regional.py::test_regional_boundary`. Expect the setup report to list the session fixture twice as `policy` (parent and override) and a separate function-fixture setup for `make_order`. The logs from `-s` in the full run give those two policy setups human-readable names; the fixture list below identifies their source locations. The base session fixture can serve regional and standard tests in this single process, but don't assume a single shared object across separate pytest invocations or worker processes.

Use `python -m pytest --fixtures tests/regional -v` and inspect entries for `policy`. Compare `python -m pytest --fixtures tests/unit -v`. The former can show parent and regional definitions; the latter should not expose the regional override. Both commands may show unrelated built-ins and installed plugin fixtures.

------------------------------------------------------------------------

## 4. Diagnose organization mistakes in order

When a suite changes even though no individual test file changed:

1. **Verify selection.** Use `--collect-only -q` with the exact paths and marker expression. Compare the expected versus observed node IDs. `testpaths` guides default collection, but it is not a ban on explicitly supplied paths.
2. **Check visibility and lifetime separately.** `--fixtures` tells you what definitions are available in a location. `--setup-show` with a specific node ID reveals what pytest prepared and tore down. A directory-local session fixture has a broad lifetime but not a broad visibility.
3. **Separate imports from pytest discovery.** `rootdir` identifies configuration and anchors node IDs. It is not a promise that your application package is importable. `python -m pytest` from this lab's root makes the simple adjacent module work. For a real `src/` project, follow its documented package installation and import mode instead of inserting ad hoc `sys.path` changes in test code.
4. **Inspect configuration and plugins.** Startup output can name the config file; `--trace-config` shows registration evidence. Record exact command and locked Python/package versions in a CI investigation. Prefer explicit lane commands to hidden default filters.
5. **Minimize and replay.** Run a failing node alone and next to its neighbors. If it only fails together, inspect shared mutable state, cleanup, and order assumptions. Try a local fixture before touching a real service or shared dataset.

### A quick project design interview sketch

For a production-sized test suite, sketch an importable application/package and a separate `tests` tree. Under tests, define pure business rules, contract cases, and authorized integration tests with their resource setup near the consuming lane. Keep immutable settings shared only where they are truly identical. Keep temporary orders function-local or create them explicitly through a builder. A root fixture can provide a common case ID generator while the browser-specific fixture stays in its own lane. Document the full suite, smoke suite, and one-node reproduction commands. The purpose of separation is not just tidiness: it lets a new engineer know which setup is required and what passed in CI.

------------------------------------------------------------------------

## 5. Guided exercises with worked answers

1. **Two test folders need fresh order data but only integration needs a simulated client.** Keep `make_order` in the nearest common parent; keep `simulated_client` under integration. This gives reuse without creating an implicit dependency for unit tests.
2. **A regional case uses standard policy after being moved to the unit folder.** The override follows visibility, not the case name. Move it back or use an explicitly named imported fixture module or parent-level eligible resource; don’t assume a different child’s local conftest is accessible.
3. **CI says 2 passed, 2 deselected but the release expects 4 checks.** Inspect marker filters in the exact invocation and config. Count deselections as not run, execute the intended release lane, and note which subset may qualify as evidence. Do not add a marker to unrelated tests solely to raise the count.
4. **A helper in conftest is now needed by a script outside pytest.** Put the pure calculation in an ordinary Python module. Let the fixture import it, not the other way around.

## 6. Interview questions and model answers

- **Why not import `conftest.py`?** Pytest discovers its fixtures and hooks by scope and registration. Import domain functions from a regular module so non-pytest callers can use them and imports do not depend on fixture discovery.
- **What’s the difference between fixture visibility and scope?** Visibility is who can request a fixture definition; scope is when the result is created, cached and torn down. A local session fixture can remain invisible to a sibling directory.
- **How design a large suite?** Separate fast checks from heavyweight integration through tree and clear markers. Localize expensive resources, avoid hidden state, and verify run manifests rather than trusting aggregate pass percentages.
- **A lane accidentally uses a fake client called the same thing as the real one. What now?** Clarify names and boundaries. Inspect source fixture definitions for the failing lane and assert which resource was actually obtained. Labels alone cannot prove what your test exercised.

------------------------------------------------------------------------

## 7. Knowledge check: six questions

1. Can sibling A automatically use a fixture defined only in sibling B’s conftest?
   - A. Always. B. No. C. Only with `-q`.
2. Where should a return calculation that is used by ordinary Python live?
   - A. A regular module. B. Only in conftest. C. In a hook.
3. What does the regional definition `policy(policy)` request?
   - A. A fixture from a sibling. B. An infinite direct call. C. The next visible parent fixture.
4. Does `rootdir` guarantee application importability?
   - A. Yes. B. No. C. Only on Linux.
5. What does `2 passed, 2 deselected` claim?
   - A. Four passed. B. Two selected cases passed; two did not run. C. Two failed.
6. Why create a fresh config instead of mutating the parent?
   - A. To isolate standard and regional behavior. B. To unregister markers. C. To change the command syntax.

**Answer key:** 1 B; 2 A; 3 C; 4 B; 5 B; 6 A.

## 8. Independent Day 2 capstone

Build a new local suite for two fictional policies: ordinary accepts through day 21, partner through day 7. Put general and partner tests in separate branches. Use project config, appropriate fixture scopes, a five-row parameterized matrix in the general lane, and a small clearly scoped diagnostic hook or explicit plugin. Do not copy the previous complete test functions unchanged.

```python
# starter: tests/conftest.py
import pytest


@pytest.fixture(scope="session")
def returns_config():
    # TODO: create and return immutable ordinary policy.
    raise NotImplementedError


@pytest.fixture
def order_factory():
    # TODO: return a callable that creates a fresh order on every call.
    raise NotImplementedError
```

Provide a short README and evidence that:

- Both lanes see ordinary order fixtures. A partner-only fake is invisible to general tests.
- Partner days 7 and 8 produce different verdicts. Ordinary days 21 and 22 produce different verdicts.
- Full suite and smoke subset report different exact node counts. Both `smoke` and `contract` are registered under strict markers.
- An intentional bad assertion exits nonzero, and a missing-fixture negative control reports setup error. Keep both out of the passing default run.
- An opt-in diagnostic neither alters outcomes nor prints raw customer inputs.

**Open interview questions:** How would you investigate a fixture missing in just one branch? When does deliberately naming a different fixture beat an override? How would you prove release CI ran the full intended regression set?

**Pass checklist:** Answer at least 5/6 MCQs correctly and reach 80/100: tree, visibility and isolation 30; boundary and parametrization 25; strict markers and run evidence 20; useful, noninterfering diagnostic 15; documentation and reasoning 10. No pass if a supposed general test silently uses partner settings or a diagnostic hides failure.

## Quick revision sheet

- `conftest.py` shares fixtures in a directory hierarchy; normal modules contain ordinary logic.
- Visibility and lifetime are separate.
- A lower definition can override a parent; don't mutate shared state.
- Use `--collect-only`, `--fixtures`, `--setup-show`, and exact node IDs to diagnose.
- A scoped marker run is not the whole suite. Inspect the result manifest.

**Official references:** [How to use fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) · [Configuration and root directory](https://docs.pytest.org/en/stable/reference/customize.html) · [Good integration practices](https://docs.pytest.org/en/stable/explanation/goodpractices.html).

