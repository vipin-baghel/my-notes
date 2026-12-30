# 7. Day 1 capstone — audit a QA run

[Previous](6_Python_Coding_for_SDET_Revised.md) · [Day 1 guide](README.md) · [Practice](Practice.md#lesson-7) · [Next](../02_Advanced_PyTest/1_Pytest_Fixtures_for_SDET.md)

## How would you design a report that distinguishes a failed test from a broken report?

A run auditor receives planned IDs and actual observations. It must check both the validity of each record and what the test results mean. Start with one example of each kind of problem.

| What you observe | How to interpret it |
|---|---|
| A row has a recognized status of fail | Keep it in the report. The test failed but the row is usable. |
| A row lacks the status field | Report invalid input. Guessing a status would corrupt the summary. |
| An expected ID has no row | Report it as missing even when other tests produced enough rows to match the plan size. |

**Try it yourself**

Should a retried test that passes erase its earlier failed attempt?

**Check your reasoning**

Keep both records. Report attempt counts separately from any final verdict. Follow the stated rule for repeated case IDs.

### A sample interview answer

> I validate raw rows first and preserve useful error details. I compare planned IDs with observed counts, group actual outcomes and test the summary using independent examples. I include one malformed record and one genuine failed test to prove the tool distinguishes them.

---

[Extra practice with the original assignment](SDET_Practical_Assignment_and_Assessment.md)

## Worked examples

Run the warm-ups individually. The workbook combines those skills into one auditor and five coding questions. The earlier assignment uses a different contract, so keep its files separate.

**Prerequisites** — Lessons 1–6. **Tools:** Python 3.10+ and pytest for your submission tests. The worked examples run on standard Python. All orders, IDs, statuses, and reports in this assignment are fictional.

## 1. What problem are we actually solving?

Suppose a test runner plans to run `login`, `checkout`, and `refund`. Its summary says “2 passed.” Can you conclude the release is ready?

No. One test could be missing. Another could have run twice and counted twice. The runner could have recorded an unexpected test. Or an application bug could have produced a red result even though your report parser worked correctly.

Here is the run we will use in the assignment:

| Row | Case ID | Reported status | Duration |
|---|---|---|---:|
| 1 | login | pass | 0 ms |
| 2 | checkout | fail | 70 ms |
| 3 | checkout | pass | 45 ms |
| 4 | search | blocked | 50 ms |

Walk through it:

1. `login` ran once and reported a pass. A zero duration is allowed by this synthetic report format.
2. `checkout` has **two** executions. Keep both in the counts. A later pass does not erase the earlier failure.
3. `search` was not in the manifest. It is unexpected, even though it may genuinely have run.
4. `refund` was in the manifest but never reported. It is missing, not passed and not failed. You have no report row for it.

Your job is to generate an auditable summary, not decide that a release can ship. In a real automation or GenAI workflow, even a well-formed report can be wrong. Corroborate important cases with independent execution records or traces.

### Pause and predict

If you change the second `checkout` status from `pass` to `blocked`, which outputs change? The status counts and blocked-ID group change. The duplicate, missing, and unexpected ID results do not. This is why one collection or a single pass rate cannot represent the whole run.

## 2. Warm-up: practice each building block separately

The following examples are smaller than the final assignment. Run them first, read the output, then return to the starter code. They do not implement the auditor for you.

### 2.1 Use the right collection for the question

Save as `warmup_collections.py`. These are browser observations, not the final run report.

```python
from collections import Counter, defaultdict

expected_browsers = {"chrome", "firefox"}
observations = [
    ("chrome", "search"),
    ("chrome", "cart"),
    ("webkit", "receipt"),
]

counts = Counter(browser for browser, _ in observations)
observed_browsers = set(counts)

screens_by_browser = defaultdict(list)
for browser, screen in observations:
    screens_by_browser[browser].append(screen)

print("Missing:", sorted(expected_browsers - observed_browsers))
print("Unexpected:", sorted(observed_browsers - expected_browsers))
print("Chrome observations:", counts["chrome"])
print("Chrome screens:", screens_by_browser["chrome"])
```

Expected output:

```text
Missing: ['firefox']
Unexpected: ['webkit']
Chrome observations: 2
Chrome screens: ['search', 'cart']
```

What each part does:

- The `set` answers whether a browser appeared at least once. It cannot tell you that Chrome appeared twice.
- The `Counter` tracks how many observations each browser has.
- The `defaultdict(list)` holds a list per browser and preserves the encounter order **inside each group**.
- The tuples keep the related values together; the outer list preserves the observation order.

Try replacing the counter with `set(browser for browser, _ in observations)`. You still know Chrome appeared, but you have no count. Try replacing the grouped lists with sets. You lose the original order and would collapse repeated screen names.

### 2.2 Validate one record before you validate a stream

Save as `warmup_validation.py`. This example reads an unrelated fixture field called `browser`. Use the same reasoning for your auditor's three report fields.

```python
class InputRowError(ValueError):
    pass

def read_browser(row):
    try:
        browser = row["browser"]
    except KeyError as error:
        raise InputRowError("Browser name is missing") from error

    if not isinstance(browser, str) or not browser.strip():
        raise InputRowError("Browser name must be nonblank text")

    return browser

print(read_browser({"browser": "firefox"}))
try:
    read_browser({"duration": 10})
except InputRowError as error:
    print(str(error))
    print("Original error:", type(error.__cause__).__name__)
```

Expected output:

```text
firefox
Browser name is missing
Original error: KeyError
```

The `try` covers only the dictionary lookup expected to raise `KeyError`. The custom exception improves the message without throwing away the cause. Missing data and invalid data are different checks. Neither is the same as a valid record with `status="fail"`. In the assignment, also verify that the input is a dictionary before indexing it.

### 2.3 Trace a generator and a failure on the second row

Save as `warmup_generator.py`.

```python
def parse_counts(raw_rows):
    for position, raw in enumerate(raw_rows, start=1):
        if not raw.isdecimal():
            raise ValueError(f"Row {position} is not a nonnegative count")
        yield int(raw)

counts = parse_counts(iter(["7", "not-a-count", "9"]))
print("Generator created")
print("First count:", next(counts))

try:
    next(counts)
except ValueError as error:
    print(error)
```

Expected output:

```text
Generator created
First count: 7
Row 2 is not a nonnegative count
```

Creating the generator does not validate all rows. The first `next()` resumes it through the first `yield`. The second resumes it and finds the invalid row. Don't replace the generator with `list(...)` in the auditor just to make the data easy to examine. That changes when validation happens and can load a large report into memory.

### 2.4 Wrap a function without changing its behavior

Save as `warmup_decorator.py`. This uses a simple event marker rather than a timer.

```python
from functools import wraps

def record_completion(write):
    def decorate(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            try:
                return func(*args, **kwargs)
            finally:
                write(func.__name__ + " finished")
        return wrapper
    return decorate

events = []

@record_completion(events.append)
def read_count(value):
    return int(value)

print("Result:", read_count("5"))
try:
    read_count("invalid")
except ValueError:
    print("ValueError reached caller")

print("Name:", read_count.__name__)
print("Events:", events)
```

Expected output:

```text
Result: 5
ValueError reached caller
Name: read_count
Events: ['read_count finished', 'read_count finished']
```

Follow the decorator one call at a time.

1. The outer function receives the logger.
2. `decorate` receives the function under test.
3. `wrapper` receives the arguments for a particular call.

`wraps` keeps the function’s metadata. The `finally` block logs whether the call returns or raises. This example assumes logging itself succeeds.

For the assignment, use `time.perf_counter()` to measure elapsed time. Check that the duration is recorded without depending on an exact value or adding a sleep.

## Quick revision sheet

| If you're trying to… | Use or check… |
|---|---|
| Keep records in their original order | A list or a generator yielding in order |
| Find missing or unexpected IDs | Set differences in both directions |
| Detect duplicate executions | A Counter or dictionary of counts |
| Retain nonpass events by status | A dictionary with per-status lists |
| Report invalid input clearly | A custom exception; chain the original lookup failure |
| Process a long stream | Validate lazily with `yield` and consume once |
| Add timing without masking failures | A decorator with `wraps` and `try/finally` |
| Decide whether output is trustworthy | Compare against the manifest and independent execution evidence |

**End of Day 1 -- practical assignment and final assessment.**

[Open the assignment and quiz](Practice.md#lesson-7)

[Previous](6_Python_Coding_for_SDET_Revised.md) · [Day 1 guide](README.md) · [Practice](Practice.md#lesson-7) · [Next](../02_Advanced_PyTest/1_Pytest_Fixtures_for_SDET.md)

