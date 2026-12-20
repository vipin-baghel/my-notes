# Day 2 -- Advanced Pytest for SDET 3 / GenAI Quality Engineer

## Lesson 5: Pytest Plugins

### Learning objectives

By the end of this lesson, you should be able to:

- Decide whether a QA capability belongs in a plain helper, a local conftest, or a plugin.
- Write a small plugin that exposes a fixture and load it explicitly.
- Register a CLI option and marker; trace the configuration from command line to test.
- Read plugin loading evidence and isolate a plugin conflict without hiding failures.
- Test the plugin using an independent consumer and a deliberately failing test.

**Prerequisite:** Fixtures, parametrization, hooks, and markers from Lessons 1–4.  
**Setup:** Python 3.10+ and pytest; examples verified with pytest 8.4.2. Use separate empty folders for the three examples. All data is a fictional returns policy. No server, account, or credentials are used.

Check your version with `python -m pytest --version`. If pytest is not present in your learning environment, install it with `python -m pip install pytest`. Run the examples from the indicated example folder. Do not copy expected terminal output into the Python files.

------------------------------------------------------------------------

## 1. What problem does a plugin solve?

Imagine your Returns UI tests and Returns API tests are in different repositories. Both need the same training policy configuration and diagnostic labels. Duplicating the slightly different code means one suite might switch to a 14-day policy while another still uses 30. A plugin lets both suites deliberately opt into the same **pytest-facing** interface.

A **plugin** is a module or object that pytest registers. It can supply hooks and expose fixtures. You have already used a local plugin: pytest loads applicable `conftest.py` files for the tests in a directory hierarchy. Here, we will build a separate module that can be loaded explicitly. It will have no effect just because the file sits next to a test.

| What you need | Smallest reasonable tool |
|---|---|
| Calculate return eligibility in ordinary Python | A Python function |
| Provide fresh order data to one test folder | A fixture in that folder's conftest |
| Offer the same documented flag and fixtures to multiple suites | An explicit or packaged plugin |
| Produce detailed reports across workers | A versioned, tested plugin or an approved existing one |

**Think before adding a plugin:** What capability should consumers see? Which tests require it? What should happen when it is not loaded? Can we test a failure without losing pytest’s normal failure signal? Today the public interface is a named fixture, one prefixed option, and one explicit marker. We will not introduce network requests, change test selection, rewrite outcomes, or create resources during import.

------------------------------------------------------------------------

## 2. Hello, plugin: definition versus registration

Start in `01_first_plugin/`. Save both files here.

```python
# file: returns_hello_plugin.py
import pytest


@pytest.fixture
def lab_label():
    print("FIXTURE: lab_label")
    return "returns-lab"
```

```python
# file: test_hello_plugin.py
def test_label(lab_label):
    print("TEST: label received")
    assert lab_label == "returns-lab"
```

### Pause and predict

Will `python -m pytest -q test_hello_plugin.py` find the fixture merely because the plugin file is next to the test? No. It reports `fixture 'lab_label' not found`, one **setup error**, and a nonzero exit. The test body does not print anything. An ordinary module is not a registration instruction.

Run again with an explicit plugin:

```bash
python -m pytest -s -q -p returns_hello_plugin test_hello_plugin.py
```

Expected, ignoring the progress dot and timing:

```text
FIXTURE: lab_label
TEST: label received
1 passed
```

### Read the lifecycle

1. `python -m pytest` starts pytest with the example folder available as an import location.
2. `-p returns_hello_plugin` asks pytest to import and register that module. Omit the `.py` suffix.
3. During test setup pytest resolves the name `lab_label`. Registering the module exposed that fixture; it did not call it at import time.
4. The fixture executes, returns the label, and the test receives that result. This is the same injection you studied in Lesson 1.

If the error is `Error importing plugin`, check module name and importability. If pytest collected the test but reports a missing fixture, inspect whether the plugin loaded and whether the name matches. They are separate failure classes; renaming a fixture cannot fix a module import error.

### Controlled rollback

After the passing run, remove `-p` and confirm the setup error returns. This negative control proves the suite depended on registration, not an unrelated fixture already configured in your environment. In a company suite do this in a disposable reproduction, not by disabling a required plugin in release CI.

------------------------------------------------------------------------

## 3. Make the option flow visible

Switch to an independent folder `02_policy_plugin/`. For this training lab, `STANDARD` is a delivered, unopened standard order. Region `standard` has an inclusive 30-day window; region `pilot` has an inclusive 14-day window. The flags are fictional training settings and do not select a real environment.

```python
# file: returns_policy_plugin.py
from types import MappingProxyType

import pytest


def pytest_addoption(parser):
    group = parser.getgroup("returns lab")
    group.addoption(
        "--returns-lab-region",
        choices=("standard", "pilot"),
        default="standard",
        help="Select the synthetic standard (30) or pilot (14) policy.",
    )


def pytest_configure(config):
    config.addinivalue_line(
        "markers", "returns_lab_contract: deterministic returns policy check"
    )


@pytest.fixture(scope="session")
def returns_lab_policy(pytestconfig):
    region = pytestconfig.getoption("returns_lab_region")
    window = {"standard": 30, "pilot": 14}[region]
    print(f"FIXTURE: {region} window={window}")
    return MappingProxyType({"region": region, "window": window})
```

```python
# file: returns_rules.py
def eligible(age_days, *, window, status):
    return status == "delivered" and 0 <= age_days <= window
```

```python
# file: test_policy_plugin.py
import pytest

from returns_rules import eligible


@pytest.mark.returns_lab_contract
def test_day_14_is_allowed(returns_lab_policy):
    print("TEST: day 14")
    assert eligible(14, window=returns_lab_policy["window"], status="delivered")


@pytest.mark.returns_lab_contract
def test_day_15_depends_on_region(returns_lab_policy):
    print("TEST: day 15")
    expected = {"standard": True, "pilot": False}[returns_lab_policy["region"]]
    result = eligible(15, window=returns_lab_policy["window"], status="delivered")
    assert result is expected


def test_cancelled_order_is_denied(returns_lab_policy):
    assert not eligible(1, window=returns_lab_policy["window"], status="cancelled")
```

Run:

```bash
python -m pytest -s -q -p returns_policy_plugin --strict-markers -m returns_lab_contract
python -m pytest -s -q -p returns_policy_plugin --strict-markers -m returns_lab_contract --returns-lab-region=pilot
python -m pytest -q -p returns_policy_plugin --returns-lab-region=typo
```

Expected:

| Invocation | What happens | Status |
|---|---|---|
| First | `FIXTURE: standard window=30` once; day-14 and day-15 logs; `2 passed, 1 deselected` | Exit 0 |
| Second | `FIXTURE: pilot window=14` once; same selected tests; `2 passed, 1 deselected` | Exit 0 |
| Third | Command-line choice error; no fixtures or test bodies run | Exit 4 |

### Follow a request all the way through

1. **Registration:** pytest imports `returns_policy_plugin`, identifies its hook implementations and fixture, and calls `pytest_addoption` as part of early option setup. Explicit `-p` activation is available early enough to register the CLI option before the full parse.
2. **Parsing:** pytest accepts `--returns-lab-region=pilot` because the value appears in `choices`. The destination defaults to the long option name without leading hyphens and with internal hyphens normalized to underscores.
3. **Configuration:** `pytest_configure` registers the marker. With `--strict-markers`, a forgotten registration becomes an error instead of remaining just a warning.
4. **Collection and selection:** `-m returns_lab_contract` selects the two marked tests; the cancelled-order test is deselected. The flag changed no selection on its own.
5. **Execution:** the two selected tests request `returns_lab_policy`. The session-scoped fixture runs once in this single local pytest process, reads its settings from `pytestconfig`, and supplies one read-only mapping.

The test oracle is explicit by region, not hidden behind the same formula being tested. If the plugin accidentally reports the wrong window for pilot, day 15 disagrees with the expected table. Day 14 checks a boundary that is allowed under both configurations. For full coverage, add tests for day 30 and day 31, and make a separate assertion about the plugin’s window values. The mapping is shallowly read-only. That's enough here because its values are immutable strings and integers. Nested mutable data would need separate initialization or a deeper immutable representation.

------------------------------------------------------------------------

## 4. How plugins load and coexist

There are multiple ways for a plugin to be registered. You don’t need to memorize discovery order for every historical pytest version. Know what **you** requested and how to prove what actually loaded.

- **Explicit module:** `-p module_name` is ideal for the labs and an auditable invocation.
- **Installed entry point:** A packaged distribution can advertise a pytest plugin under the `pytest11` entry-point group.
- **Repository local:** An applicable `conftest.py` can contribute fixtures and hooks. For an ordinary plugin module used by that repository, top-level conftest can name it in `pytest_plugins` if that fits your project’s dependency model.
- **Built-ins:** pytest also loads its built-ins; disabling auto-discovery of installed entry points does not mean no plugins remain.

A minimal **illustrative fragment**, not a complete publishable package:

```toml
[project.entry-points.pytest11]
returns_training = "returns_policy_plugin"
```

The entry-point name is `returns_training`, which can differ from the install package and import module. When blocking a plugin, use its registered name. The local module you explicitly added in the lab can be blocked as `-p no:returns_policy_plugin`; removing your `-p returns_policy_plugin` request is usually clearer for the negative control.

### Predict a real troubleshooting transcript

Run these from `02_policy_plugin/`:

```bash
python -m pytest -p returns_policy_plugin --help
python -m pytest -p returns_policy_plugin --markers
python -m pytest -p returns_policy_plugin --trace-config --collect-only -q
```

Look for `--returns-lab-region` in the first result, `returns_lab_contract` in the second, and `returns_policy_plugin` in the plugin registration lines of the third. The complete inventory changes across environments. Compare actual outputs instead of copying a fixed number of registered plugins. In controlled Unix-like shell diagnostics, `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m pytest -p returns_policy_plugin -q` disables third-party auto-discovery while still loading the explicit module. In PowerShell, set `$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD="1"` before running the command and remove that environment variable afterward. This is a focused diagnosis, not a reason to bypass project controls.

------------------------------------------------------------------------

## 5. Validate from an independent consumer

The previous lab proved configuration wiring. Now challenge the assumptions: does the plugin preserve a legitimate failing outcome? From `02_policy_plugin/`, temporarily add this separate intentional failure file. Do not add it to a real passing regression suite.

```python
# file: test_expected_red.py
import pytest


@pytest.mark.returns_lab_contract
def test_deliberate_red_control(returns_lab_policy):
    assert returns_lab_policy["window"] == -1, "deliberate red control"
```

Run `python -m pytest -q -p returns_policy_plugin --strict-markers test_expected_red.py`. Expect **one failed**, text containing `deliberate red control`, and exit 1. Then compare a valid command, the malformed-region command, and this intentional red run. There are three distinct expected states: success, configuration rejected, and a real test failure. A plugin that catches or rewrites the third outcome into a pass is invalid for this exercise.

In automation, record the command, dependency versions, exit status, and specific collected/selected/passed counts you expect. Using an isolated process catches plugin dependencies from the author’s environment and avoids guessing how several runs interact in the same process. As regression coverage expands, you can use pytest’s optional `pytester` fixture to create temporary projects deliberately; see official documentation before enabling it.

------------------------------------------------------------------------

## 6. Guided practice with worked answers

### Exercise A: fix an invisible option

A developer installs a module but sees `unrecognized arguments: --returns-lab-region`. What do you check first?

**Answer:** Check whether pytest loaded the specific plugin, not merely whether the file or distribution exists. Run `--trace-config` and `--help` with the expected explicit module or entry-point setup. When the explicit activation succeeds, compare the originally used invocation and environment. If two plugins register the same flag, namespace your option and run a fixture project with both to check coexistence.

### Exercise B: move only what is shared

Three tests need a data builder calculating expected totals, and only one repository uses it. A colleague wants a package entry point.

**Answer:** Put the pure builder in a regular module; if tests need automatic fresh setup, add a local fixture requesting the builder. An installed plugin is unnecessary and gives every pytest invocation more behavior to account for. Revisit distribution when a second consumer needs the same pytest-facing extension.

### Exercise C: separate selection and execution

The pilot command says `2 passed, 1 deselected`. Can we say the cancelled-order check passed?

**Answer:** No. It was excluded by `-m`. Run without that filter or execute its node ID and record its actual outcome. A green smoke subset supports only the scope it ran; the plugin may not silently mark the omitted test as covered.

## 7. Interview questions and model answers

1. **How do fixtures and hooks coexist in a plugin?** Fixtures are dependency-injected resources. Hooks attach behavior to named pytest lifecycle events. A plugin can offer both; its consumer interface should say what's automatically applied and what a test requests.
2. **What’s your strategy if a report changes only in CI?** Compare exact commands, pytest config, Python/import setup, plugin trace output and locked versions. Reproduce one node ID in isolation before disabling one disposable copy of a suspected plugin.
3. **Where does the business assertion live?** In the consuming test or named domain assertion helper. The plugin supplies predictable resources and configuration; it should not disguise whether the return was correctly allowed.
4. **Can a session fixture be a singleton across xdist workers?** Do not assume so. Each worker process can initialize its own session fixtures; share externally with explicit design only if appropriate.

------------------------------------------------------------------------

## 8. Knowledge check: six questions

1. A file called `returns_plugin.py` sits next to a test. Will pytest register it automatically?
   - A. Yes, every Python file is a plugin. B. Not without a discovery or registration mechanism. C. Only if `-s` is used.
2. What registers a CLI option?
   - A. `pytest_addoption`. B. `pytest_runtest_call`. C. `@pytest.mark.`
3. What happens when `--returns-lab-region=typo` is supplied to the lab?
   - A. The test silently uses default. B. Test assertion fails. C. CLI parsing rejects it before execution.
4. Which command shows which plugins registered?
   - A. `--trace-config`. B. `--maxfail=1`. C. `--lf`.
5. Why prefix a plugin's CLI options and fixture names?
   - A. To run tests alphabetically. B. To reduce collisions and communicate ownership. C. To avoid registering them.
6. Does disabling installed-plugin auto-discovery disable explicitly loaded modules?
   - A. Yes. B. Only on Windows. C. No.

**Answer key:** 1 B; 2 A; 3 C; 4 A; 5 B; 6 C.

## 9. Independent assignment: build a return-channel plugin

Implement a new local `returns_channel_plugin.py` for a fictional fast lane: `portal` gets a 20-day window, `store` gets a 10-day window. Do not import the lab plugin or copy the solved policy test.

```python
# starter: returns_channel_plugin.py
import pytest


def pytest_addoption(parser):
    # TODO: add prefixed --returns-lab-channel with two valid values.
    pass


def pytest_configure(config):
    # TODO: register returns_channel_contract.
    pass


@pytest.fixture(scope="session")
def returns_channel_policy(pytestconfig):
    # TODO: read the channel and return immutable settings.
    raise NotImplementedError
```

Write a separate consumer test module and a short README with the run commands. Submit evidence that:

- Default and explicit `portal` sessions enforce the specified inclusive boundary.
- `store` rejects day 11 and accepts day 10.
- Invalid `kiosk` causes a usage error before a test executes.
- A strict-marker run with the plugin recognizes `returns_channel_contract`.
- An intentionally false assertion still fails in an isolated red-control file. Show exit statuses for valid, invalid, and deliberately failing runs.

**Open interview questions:** How did you decide this belonged in a plugin? How would you prove your previously missing flag is registered early enough? Which parts of your shared fixture are safe to reuse between tests and which data do you recreate?

**Pass checklist:** Get 5/6 MCQs correct. Score at least 80/100: explicit interface and loading 25; option validation and immutable fixture 25; boundary, marker, and failure evidence 35; concise diagnostics and interview reasoning 15. Do not pass if malformed values slip through or a genuine assertion failure is hidden.

## Quick revision sheet

- A plugin is registered behavior, not any Python file on disk.
- CLI hooks register options; configuration hooks can register markers; fixtures supply named resources at setup.
- Explicit `-p` and `--trace-config` make changes observable.
- Use pure helper code for parts that shouldn't depend on pytest.
- Test green, invalid-configuration, and genuine red controls before trusting a plugin in CI.

**Official references:** [Writing plugins](https://docs.pytest.org/en/stable/how-to/writing_plugins.html) · [Installing and using plugins](https://docs.pytest.org/en/stable/how-to/plugins.html).

