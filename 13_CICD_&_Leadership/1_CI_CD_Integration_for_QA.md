# 1. CI/CD integration for QA

[Previous](../12_Voice_&_Chatbot_Testing/4_Multi_Turn_Conversational_Testing.md) · [Day 13 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Release_Gates_and_Rollback.md)

## Your tests pass locally. How do you prove CI ran the same tests?

A CI job runs a command in a particular environment. Its exit code tells you how the command ended. A test report tells you which cases actually ran. Compare both with the cases you intended to run.

| What you observe | How to interpret it |
|---|---|
| The command exits successfully but the correction test was skipped | The job completed without a test failure. Required behavior remains unverified. |
| A report file exists but contains a failed test | The report was created successfully. The failing test still matters. |
| The local and CI test lists differ | Compare selection paths, markers, dependencies and working directories before debugging product behavior. |

**Try it yourself**

Should a failed test prevent the job from saving the report?

**Check your reasoning**

No. Preserve the failure status and still collect the report so someone can diagnose it. A later upload step must not conceal the original result.

### A sample interview answer

> I use a repeatable command and record the runtime, dependencies and selected case IDs. I compare the process exit code with the test report and flag missing or skipped mandatory checks. I keep pull request checks fast and run broader suites according to risk.

---

## Worked examples

JUnit XML is a structured test report. In the examples, first read what the process returned, then read what the XML says about each test. The YAML is an example to inspect locally.

**Prerequisite:** Day 2 pytest fixtures, markers, and reports; basic branches and pull requests.

**Setup:** Python 3.10+ for the local scripts. An existing pytest environment is optional for one extension. The GitHub Actions example is provided for reading only; do not publish or run it against an account for this exercise. The scripts use only synthetic, local data. Save each Python block under its shown name and compare the exact output.

## 1. Three green checks, three different questions

The example change replaces “I couldn't verify the status” with “Your return has been received.” A demo using only known orders misses that change. Include a missing-order case in the fast suite.

**Continuous integration (CI)** means integrating changes frequently and getting quick feedback from automated checks. **Continuous delivery** means keeping a verified candidate ready to release; shipping can still require a separate decision.

**Continuous deployment** means candidates that meet the team's policy are released automatically. The terms share a pipeline, but their evidence isn't interchangeable. A build can be valid, the tests can run, and the release gate can still withhold the candidate because coverage is incomplete or a critical check failed.

| Question | Typical place to ask it | Example evidence |
|---|---|---|
| Does this small change preserve critical contracts? | Local or PR check | Synthetic test results with exact case IDs |
| Do longer and variable checks hold across inputs? | Scheduled/regression lane | Browser/audio/evaluation slices mapped to approved fixtures |
| Is this particular candidate ready? | Release decision | Matched candidate/baseline and all must-pass evidence |
| Did the approved rollout actually succeed? | Deployment monitoring | Version, independently observed state, expected signals |

Nobody has to deploy anything to learn the distinction. This lesson stops at selection, execution, and reporting.

### Write an offline invariant

Save as `01_returns_smoke.py`.

```python
def say_return_status(order_id, records):
    messages = {
        "IN_TRANSIT": "Your return is in transit.",
        "RECEIVED": "Your return has been received.",
    }
    return messages.get(records.get(order_id), "I couldn't verify your return status.")

def test_known_return():
    assert say_return_status("R-421", {"R-421": "IN_TRANSIT"}) == "Your return is in transit."

def test_missing_return():
    actual = say_return_status("R-999", {"R-421": "IN_TRANSIT"})
    assert actual == "I couldn't verify your return status."

if __name__ == "__main__":
    test_known_return()
    print("known return: passed")
    test_missing_return()
    print("missing return: passed")
```

Run `python 01_returns_smoke.py`.

```text
known return: passed
missing return: passed
```

Both tests get a fresh dictionary and don't depend on order. The second checks the precise fallback, not just a nonempty string.

The same file can be collected with `python -m pytest -q 01_returns_smoke.py` in an existing pytest environment; pytest will call the named tests without running the script's `__main__` block. If you want directory discovery later, choose a filename like `test_returns_status.py` that matches normal pytest conventions.

**Pause and predict:** Change the fallback in a scratch copy to claim the return was received. The first line still prints, then the second assertion fails. CI needs to catch the precise behavior that the happy path misses.

## 2. Run the same command with the same assumptions

A reproducible check has a known runtime, pinned test dependency inputs, working directory, invocation, and data version. A CI run can differ from a laptop because of locale, timezone, browser mode, a different dependency, or a different test selection.

Begin by comparing those before changing product code or rerunning blindly. For reproducibility, pin versions at a level your team reviews and record the resolved dependency set. Pinning a top-level package alone does not guarantee identical transitive dependencies.

In a small practice job, a test command might be:

```bash
python -m pytest -q tests/offline --junitxml=reports/offline.xml
```

`python -m pytest` selects pytest from the invoked Python environment. `tests/offline` is a collection target rather than “look anywhere.” `--junitxml` writes a report that other programs can inspect. The console, exit status, and XML are related but distinct: even a generated XML may describe failures or no tests.

### Inspect real process exit statuses locally

Save as `02_exit_codes.py`. These child commands are fixed Python strings kept inside the lab. The code uses no shell and executes only the explicit synthetic cases.

```python
import subprocess
import sys

cases = {
    "green check": "print('assertion passed')",
    "red check": "import sys; print('assertion failed'); sys.exit(1)",
    "empty selection": "import sys; print('nothing selected'); sys.exit(5)",
}
for label, command in cases.items():
    run = subprocess.run(
        [sys.executable, "-c", command], capture_output=True, text=True, check=False
    )
    print(f"{label}: exit {run.returncode} | {run.stdout.strip()}")
```

Run `python 02_exit_codes.py`.

```text
green check: exit 0 | assertion passed
red check: exit 1 | assertion failed
empty selection: exit 5 | nothing selected
```

The commands model relevant pytest meanings: 0 success, 1 tests ran but some failed, 5 no tests collected. They are not a fake pytest implementation; the local subprocess demonstration shows how a CI executor sees return codes.

A real runner may also report failures before pytest starts (for example, setup couldn't install dependencies) or other pytest exit codes. Don't replace a test's nonzero result with a shell success just to publish output. Preserve the result and collect evidence separately.

### Read the job one line at a time

This illustrative GitHub Actions workflow is not executed in the lesson. A repository using it would first need a reviewed, pinned `requirements-test.txt` and the local tests. The action tags are examples used in [GitHub's Python workflow guide](https://docs.github.com/en/actions/tutorials/build-and-test-code/python); published workflows should follow their organization's reviewed version policy.

```yaml
name: Offline returns QA
on:
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  offline:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v6
        with:
          persist-credentials: false
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install approved test requirements
        run: python -m pip install -r requirements-test.txt
      - name: Test the synthetic returns cases
        run: python -m pytest -q tests/offline --junitxml=reports/offline.xml
      - name: Keep the test report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: offline-junit
          path: reports/offline.xml
          if-no-files-found: warn
          retention-days: 7
```

- The event starts a workflow; the workflow has a job; the job has steps. A job is not itself a single test case.
- The job description requests read access to contents and has no deployment or credential-use step. The checkout example does not persist checkout credentials for subsequent commands. No permission setting is changed by reading this example.
- The runner sets up a chosen Python line, then installs the approved test requirements. Lock and record more specific versions if exact reproduction is needed; a hosted runner label and a Python minor line can move forward over time.
- The test step keeps its exit status. `if: always()` allows the evidence step to be considered even after failure. It does not guarantee upload during runner loss, and an upload's success doesn't erase the failed test.
- The artifact name, path, and retention describe evidence, not a releasing action. A matrix should use distinct names and verify that all required shards reported. Do not upload live customer records, secrets, or unreviewed full traces.

**Pause and predict:** The setup step fails and the report file was never made. The upload step may warn that the file is missing. There is still a failed job; there wasn't a verified product pass or failure.

## 3. Read JUnit data rather than treating a file as proof

CI systems often collect test evidence using a JUnit-style XML report. The exact writer and format can vary. A useful first check in your own QA pipeline is whether the expected tests are represented, irrespective of whether a file or a single total exists.

Save as `03_read_report.py`. This string is an intentionally tiny local XML fixture. The report contains a pass, a recorded failure, and a skipped test. One required case never appears at all.

```python
from xml.etree import ElementTree as ET

xml = """<testsuite>
    <testcase name="known-return"/>
    <testcase name="missing-return"><failure/></testcase>
    <testcase name="corrected-order"><skipped/></testcase>
</testsuite>"""
required = {"known-return", "missing-return", "corrected-order", "handoff-failure"}

outcomes = {}
for node in ET.fromstring(xml).findall("testcase"):
    if node.find("failure") is not None:
        result = "failed"
    elif node.find("error") is not None:
        result = "error"
    elif node.find("skipped") is not None:
        result = "skipped"
    else:
        result = "passed"
    outcomes[node.attrib["name"]] = result

for case in sorted(required):
    print(f"{case}: {outcomes.get(case, 'missing')}")
```

Run `python 03_read_report.py`.

```text
corrected-order: skipped
handoff-failure: missing
known-return: passed
missing-return: failed
```

Read the XML outcomes separately. A failure, an execution error, a skip and a missing test each have different causes. Use `is not None` because a present XML element may have no children.

In this lab each name identifies one case. Real suites can repeat names across modules or parameters. Build a unique case ID and check duplicates **before** creating a dictionary. Keep the first result and the retry so a passing rerun cannot hide instability.

## 4. Choose the lane by risk, speed, and fidelity

Start with an offline PR subset that is quick and proves critical behavior: corrected order identity, known/missing status, and no unsupported success claim.

Keep wider browser/device matrices, slow audio fixtures, and repeated model-quality checks on an approved slower lane when they cannot give timely PR feedback. Define what evidence must still exist before release. An inexpensive fixture cannot replace a real integration check just because it fits the PR time budget.

When CI and local results disagree, record the exact invocation, selected tests, runtime, data version, and case ID before investigating. Then compare shell/path assumptions, locale and timezone, fixture lifetime, cleanup, browser versions/mode, and parallel ownership.

If collection says zero, inspect discovery patterns, the path, and marker expressions before blaming the product. If unrelated cases fail only in parallel, map which mutable fixtures they share. If the same case fails on both sides with the same evidence, follow the product assertion first.

A useful diagnostic names the phase: **setup**, **collection**, **test**, or **artifact**. “CI failed” is not actionable enough. “The requested test suite collected no cases because the path points to a different directory” tells the next developer where to look and prevents an empty report from becoming a green check.

## Quick revision sheet

| Concept | Remember |
|---|---|
| CI | Fast evidence that proposed changes integrate |
| Continuous delivery | Maintain a release-ready candidate |
| Continuous deployment | Automatically release under the approved policy |
| Exit status | Preserve the original command result |
| JUnit artifact | Evidence to inspect, not a pass certificate |
| Collection | Verify intended case IDs were run |
| First failure | Keep it while diagnosing retries and flakes |

References: [GitHub Actions Python tutorial](https://docs.github.com/en/actions/tutorials/build-and-test-code/python), [workflow syntax](https://docs.github.com/en/actions/reference/workflows/workflow-syntax), and [pytest exit codes](https://docs.pytest.org/en/stable/reference/exit-codes.html).

[Open the assignment and quiz](Practice.md#lesson-1)

[Previous](../12_Voice_&_Chatbot_Testing/4_Multi_Turn_Conversational_Testing.md) · [Day 13 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Release_Gates_and_Rollback.md)
