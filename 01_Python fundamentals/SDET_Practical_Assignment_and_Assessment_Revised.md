# Day 1 -- Python for SDET 3 / GenAI Quality Engineer

## Practical assignment and final assessment: Build a QA Run Auditor

### Learning objectives

By the end of this assignment, you should be able to:

- Read a test report and explain why a passing row is not the same thing as complete coverage.
- Validate one record, then process a stream of records with a generator.
- Choose different collections for coverage, counts, and grouped evidence.
- Raise a clear custom exception without hiding the original error.
- Write and test a small decorator without changing the wrapped function's result.
- Solve five separate interview problems and explain where OOP helps an automation framework.

**Prerequisite:** Lessons 1–6. **Tools:** Python 3.10+ and pytest for your submission tests. The worked examples run on standard Python. All orders, IDs, statuses, and reports in this assignment are fictional.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

There are three levels: the outer function receives the logging function; `decorate` receives the target function; `wrapper` receives the actual call arguments. `wraps` preserves the target's metadata. The `try/finally` logs on both paths without catching the original exception. In your assignment, replace the event marker with a duration from `time.perf_counter()`. Assume the injected logger itself does not raise. Don't assert an exact duration or introduce sleeps just for testing.

------------------------------------------------------------------------

## 3. Practical exercise: build the QA Run Auditor

### Step 1. Create your files

```text
day_1_practical/
├── qa_utils.py
├── test_qa_utils.py
└── coding_assessment.py
```

### Step 2. Implement the row validator and iterator

A valid row is a dictionary with these required fields:

| Field | Rule | Examples |
|---|---|---|
| `case_id` | A nonblank string; preserve spelling, case, and original text | `"checkout"` valid, `"  "` invalid |
| `status` | Exactly `"pass"`, `"fail"`, or `"blocked"` | `"failed"` is invalid under this contract |
| `duration_ms` | A nonnegative integer, excluding `bool` | `0` valid; `-1`, `True`, and `"45"` invalid |

The iterator should yield new normalized dictionaries with **only** the three fields. Extra input metadata is permitted but not copied to the output. For invalid rows raise `TestDataError` and include the one-based row number and field or row type. If a required key is missing, preserve the original `KeyError` with exception chaining. Use `enumerate(rows, start=1)` to get the row number. Never swallow a malformed row and produce a reassuring summary of incomplete data.

### Step 3. Summarize without consuming the input twice

The manifest contains unique expected IDs. Your summary returns five fields:

1. `status_counts`: all three statuses with integer counts, including zero values; count every valid row.
2. `missing_ids`: sorted expected IDs never observed.
3. `unexpected_ids`: sorted observed IDs outside the manifest.
4. `duplicate_ids`: each ID seen at least twice mapped to its count, including unexpected IDs.
5. `nonpasses_by_status`: both `fail` and `blocked` keys mapped to case-ID lists in encounter order. Keep duplicate IDs in these lists if they occur.

Write the row-by-row updates on paper before coding. Keep advancing after a valid failed result; only malformed data is an exception. If a second pass over the same generator appears in your code, rethink the design. The auditor must accept a one-shot iterator and must not change the inputs.

### Step 4. Add the timing decorator

Implement `timed(log)`. Preserve the wrapped function's name and result. Log once per call in normal and failing paths, then let the original exception propagate. Use `perf_counter()` to calculate elapsed time. Test with an in-memory list and assert the event name and that an event was recorded, not the wall-clock result. If you time the **creation** of a generator instead of its consumption, you are timing the wrong part of the audit. Apply it to a summary function only if you want to measure the actual report processing.

### Starter template

Paste this into `qa_utils.py` and replace the TODOs. It is intentionally incomplete.

```python
class TestDataError(ValueError):
    __test__ = False  # don't collect this exception as a test class


def validate_run(row, row_number):
    # TODO: validate row type, required keys, case ID, status, and duration.
    # TODO: chain KeyError if a required field is missing.
    # TODO: return a new dictionary with only the required fields.
    raise NotImplementedError


def iter_valid_runs(rows):
    for row_number, row in enumerate(rows, start=1):
        # Complete validate_run before testing this generator.
        yield validate_run(row, row_number)


def summarize_runs(expected_ids, rows):
    # TODO: choose collections for IDs, counts, and lists of failures.
    # TODO: consume iter_valid_runs(rows) once.
    # TODO: return the five named summary fields.
    raise NotImplementedError


def timed(log):
    # TODO: return a decorator that logs elapsed time without masking errors.
    raise NotImplementedError
```

### Reference input and expected output

```python
expected_ids = ["login", "checkout", "refund"]
rows = [
    {"case_id": "login", "status": "pass", "duration_ms": 0},
    {"case_id": "checkout", "status": "fail", "duration_ms": 70},
    {"case_id": "checkout", "status": "pass", "duration_ms": 45},
    {"case_id": "search", "status": "blocked", "duration_ms": 50},
]

expected_summary = {
    "status_counts": {"pass": 2, "fail": 1, "blocked": 1},
    "missing_ids": ["refund"],
    "unexpected_ids": ["search"],
    "duplicate_ids": {"checkout": 2},
    "nonpasses_by_status": {"fail": ["checkout"], "blocked": ["search"]},
}
```

### Step 5. Turn the contract into tests

Start with one test for the smallest error that can mislead a reader: treating an absent run as passed.

```python
from qa_utils import summarize_runs


def test_no_report_rows_do_not_count_as_pass():
    actual = summarize_runs(["refund"], iter([]))
    assert actual == {
        "status_counts": {"pass": 0, "fail": 0, "blocked": 0},
        "missing_ids": ["refund"],
        "unexpected_ids": [],
        "duplicate_ids": {},
        "nonpasses_by_status": {"fail": [], "blocked": []},
    }
```

Complete these additional scenarios:

| Test | Expected evidence |
|---|---|
| Reference input with a one-shot iterator | Exact reference summary; original input records unchanged |
| Unexpected case appears twice | It is both unexpected and duplicated |
| Valid row followed by invalid row | First `next()` returns the valid row, second raises with row number 2 |
| Missing required key | Custom error names the field; `__cause__` is `KeyError` |
| Bad duration and unknown status | `True`, `-1`, and `"pending"` are rejected |
| Extra input key | Present on original, omitted from normalized row |
| Decorated function succeeds, then raises | Result and `__name__` preserved; original error propagates; two log entries |

Run `python -m pytest -q` once you've implemented the utility. If a test is red, first ask **which contract it exercises**: valid row, data problem, execution coverage, or wrapper behavior. A failed pytest assertion means your implementation and test expectation disagree; it isn't one of the report's fictional fail rows.

------------------------------------------------------------------------

## 4. Day-end coding assessment: five problems to solve independently

Don't copy the solutions from Lesson 6. These variants have their own contracts. For each, give a short trace, type hints, expected time and space, and at least three tests (normal, edge, and one case that catches a common mistake). Your test cases below are examples, not a complete answer set.

### 4.1 Character frequency without Counter

Implement `count_letters(text)`. Count only ASCII letters `A–Z` and `a–z`, case-insensitively. Ignore spaces, digits, punctuation, and non-ASCII letters.

- `"Aa-1 bB!"` → `{"a": 2, "b": 2}`
- `"7!é"` → `{}`
- Pitfall to test: `isalpha()` is broader than ASCII.

### 4.2 First unique character **index**

Implement `first_unique_index(text)`. Return the earliest zero-based index whose character occurs exactly once, or `-1`. Spaces count.

- `"aabbcd"` → `4`
- `"zaabb"` → `0`
- `"aabb"` → `-1`
- Pitfall to test: zero is a valid index, though it's falsy.

### 4.3 Repeated test cases in first-appearance order

Implement `repeated_cases(ids)`. Return `(case_id, count)` pairs for repeated IDs, ordered by each ID's **first** appearance.

- `["B", "A", "A", "C", "B", "A"]` → `[("B", 2), ("A", 3)]`
- `[]` → `[]`
- Pitfall to test: A repeats earlier, but B first appeared earlier. These are different ordering rules.

### 4.4 Anagrams with a strict normalization contract

Implement `same_letters(a, b)` for ASCII inputs. Ignore case, literal spaces, and hyphens. Retain digits and any other punctuation. Multiplicity must match.

- `"a-b 2!"` and `"B!2 A"` → `True`
- `"aab"` and `"abb"` → `False`
- Test punctuation that should **not** be discarded.

### 4.5 Two Sum with stable indices

Implement `find_pair(nums, target)`. Return `(i, j)` with `i < j`. Of all pairs, choose the smallest `j` first, then the smallest `i`. Return `None` if no pair exists.

- `[4, 1, 5, 2]`, target `6` → `(1, 2)`, even though `(0, 3)` also works.
- `[3, 3]`, target `6` → `(0, 1)`.
- `[3]`, target `6` → `None`.
- Add one input with two possible earlier indices for the **same** `j`. Confirm your tie-break is deliberate.

------------------------------------------------------------------------

## 5. Interview assessment

### Multiple-choice questions

**Q1. The same test ID appears twice. Which collection best preserves its frequency?**  
A. set · B. Counter · C. a string · D. an empty tuple

**Q2. A required field is missing from a record. Which approach preserves the original error?**  
A. Return `None` and continue · B. Catch everything · C. Raise a custom exception `from` the original `KeyError` · D. Print and skip

**Q3. When does a generator first run its body?**  
A. When you define the function · B. When you create the generator object · C. On first iteration · D. After it is exhausted

**Q4. The audit has one valid `"fail"` row. What should the parser do?**  
A. Reject the row format · B. Retain it and count the failure · C. Mark it as pass · D. Stop processing all future rows

**Q5. Why use `finally` in the timer?**  
A. It suppresses exceptions · B. It forces a successful return · C. It logs after normal and failing calls while allowing the original error to continue · D. It guarantees the elapsed time is always positive

**Q6. A manifest ID is absent from the report. What can you safely say?**  
A. It passed · B. It failed its assertion · C. The report has no execution evidence for it · D. It was intentionally skipped

### Answer key

1. **B.** A counter records occurrence counts; sets only track presence.
2. **C.** Chaining adds a useful message while retaining the lower-level cause.
3. **C.** Execution begins on iteration and pauses at `yield`.
4. **B.** Valid data can describe an actual failure.
5. **C.** Assuming the logger does not itself raise, `finally` runs on either path without needing to catch the target exception.
6. **C.** Absence isn't proof of any particular test outcome.

### Conceptual and OOP interview questions

Answer in your own words, with a small example where useful.

1. Sketch a `LoginPage` class used by two test objects. What is instance state, and what could go wrong if both share one mutable class attribute?
2. Give one case where a `BasePage` superclass helps, and a different case where injecting an API client or screenshot helper is easier to test than inheriting it.
3. A UI runner and an API runner both expose `run(case)`. What does the caller need to know? What implementation details can remain hidden? Identify the abstraction and polymorphism.
4. Show how you would reject an invalid timeout while leaving the timeout configurable in tests. Explain what a leading underscore does and doesn't guarantee.
5. Your runner claims every test passed. A manifest comparison finds a missing ID and your count finds a duplicate. Describe the evidence you'd inspect before trusting any release decision.

------------------------------------------------------------------------

## 6. Day 1 pass criteria

| Area | Points | What to submit |
|---|---:|---|
| Auditor utility | 35 | Correct row validation, lazy behavior, complete summary, timer, and useful tests |
| Five coding problems | 40 | 8 each for contract correctness, test quality, and complexity reasoning |
| Interview and OOP reasoning | 25 | 5 each for precise, concrete answers |

- [ ] Score at least **80/100** and at least **6/8 on four of the five coding problems**.
- [ ] Answer **at least 5 of 6** knowledge questions correctly.
- [ ] Show the validator doesn't hide bad rows or process a report twice.
- [ ] Show that a missing or duplicated case cannot silently disappear from the summary.
- [ ] Explain how you would independently verify that a reported test really ran.

**Submit:** `qa_utils.py`, `test_qa_utils.py`, `coding_assessment.py` and its tests, pytest output, and your five short interview answers. If stuck, submit the first failing test and the traceback rather than copying a complete solution.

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

