# Alternative Day 1 assignment

[Day 1 guide](README.md) · [Main assignment](SDET_Practical_Assignment_and_Assessment_Revised.md) · [Workbook](Practice.md#lesson-7)

This assignment has its own input rules and scoring. Use a separate folder so the files from the main auditor exercise stay intact.

**Complete after Lessons 5 and 6.** This is an independent submission, not a walkthrough. No solutions are included. Use Python 3.10+ and aim for clear contracts, small functions, and tests that would catch a false pass.

## Part A. Practical assignment: build a small QA utility module

### Scenario

You have a manifest of test case IDs and a stream of JSON-like records from API/UI automation. A report claiming “all checks passed” is not sufficient. Your utility will validate the records, compute status totals, and show missing, unexpected, or duplicated executions. A passing result in this report is still a claim unless corroborated by separate execution evidence.

### Deliverable

```text
day1_sdet/
├── qa_utils.py
└── test_qa_utils.py
```

### Required interfaces

1. `class TestDataError(ValueError): ...`. Set `__test__ = False` on the exception, or import it under a different name in your test module, so pytest does not mistake it for a test class. Use it for malformed report rows, not for actual test failures.
2. `iter_valid_runs(rows)` takes any iterable of dictionaries and lazily yields a **new** dictionary containing only `case_id`, `status`, and `duration_ms` for each valid row. Require a nonblank string `case_id` (case-sensitive; retain the original string), a `status` of `"pass"`, `"fail"`, or `"blocked"`, and a nonnegative integer `duration_ms` (reject `bool`). Reject non-dict rows. On invalid input, raise `TestDataError` with the one-based row number and offending field or row type. For a missing required key, preserve the original `KeyError` using exception chaining. Do not catch broad exceptions or silently drop malformed rows.
3. `summarize_runs(expected_ids, rows)` takes a collection of unique expected IDs and any iterable of report rows. Consume the rows once via `iter_valid_runs`; don't mutate either input. Return a dict with:
   - `status_counts`: all three statuses as keys, with zero for absent statuses. Count **every valid row**, including duplicate executions.
   - `missing_ids` and `unexpected_ids`: sorted lists of strings.
   - `duplicate_ids`: mapping of IDs to counts greater than one; include unexpected duplicates too.
   - `nonpasses_by_status`: dict with `fail` and `blocked` keys, each mapped to an ID list in row order, retaining repeats.
4. Add a small timing decorator, `timed(log)`, where `log` is a callable accepting one string. Wrap a function, preserve its metadata with `functools.wraps`, return its result, and let its original exception propagate. Use `try/finally` to log completion time for both success and failure with `time.perf_counter()`; assume the injected logger does not raise. Test using an in-memory logger, not delays or exact timing assertions. **Optional integration:** wrap a one-shot report summary, not the creation of a generator; timing generator creation doesn't measure iteration.

### Reference data and expected output

```python
expected = ["login", "checkout", "refund"]
rows = [
    {"case_id": "login", "status": "pass", "duration_ms": 0},
    {"case_id": "checkout", "status": "fail", "duration_ms": 70},
    {"case_id": "checkout", "status": "pass", "duration_ms": 45},
    {"case_id": "search", "status": "blocked", "duration_ms": 50},
]
summary = {
    "status_counts": {"pass": 2, "fail": 1, "blocked": 1},
    "missing_ids": ["refund"],
    "unexpected_ids": ["search"],
    "duplicate_ids": {"checkout": 2},
    "nonpasses_by_status": {"fail": ["checkout"], "blocked": ["search"]},
}
```

### Minimum test checklist

- Reference data produces exactly the expected summary; inputs remain unchanged.
- Empty rows with nonempty expectations report missing IDs and zero counts.
- A generator input works; consume it only once. A source whose second row is invalid yields the first row before raising on the second.
- Zero duration passes, while `True` and negative duration fail.
- Missing required key chains the original `KeyError`; invalid status and non-dict row raise `TestDataError`.
- Extra fields remain on the input but are absent from the normalized output.
- The decorator preserves `__name__` and return values, logs once per call, and does not swallow an exception.

Run `python -m pytest -q` from the directory containing both modules. If pytest is unavailable, you can still run plain assertions for normal cases and use `try/except` for error cases, but include the expected results.

## Part B. Five independent coding problems

Aim for average O(n) time per problem (O(n + m) when there are two inputs). Use type hints and a docstring. Unless noted, input strings and IDs are case-sensitive. Write at least three meaningful tests per solution, including the edge case in the specification and one of your own. Explain time and space for each.

1. **Character frequency without Counter.** Implement `count_letters(text)` to count only ASCII letters `A–Z` and `a–z`, folded to lowercase. Ignore all other characters. Example: `"Aa-1 bB!" → {"a": 2, "b": 2}`; `"7!" → {}`. Test that a non-ASCII letter is ignored.
2. **First unique index.** Implement `first_unique_index(text)`. Return the first zero-based index whose character occurs exactly once; return `-1` if none. All characters, including spaces, count. Examples: `"aabbcd" → 4`, `"aabb" → -1`. Test a match at index 0.
3. **Repeated test cases with counts.** Implement `repeated_cases(ids)`. Return a list of `(case_id, count)` pairs only for IDs occurring more than once, ordered by first appearance. Example: `["B","A","A","C","B","A"] → [("B",2),("A",3)]`. Test the empty list and don't sort the output.
4. **Anagrams with strict normalization.** Implement `same_letters(a, b)`. Ignore ASCII case, spaces, and hyphens. Digits and punctuation other than hyphens must match. Inputs are ASCII. Example: `"a-b 2!"` and `"B!2 A"` match; `"aab"` and `"abb"` do not. Test what happens when one input has unmatched punctuation.
5. **Two Sum with stable indices.** Implement `find_pair(nums, target)`. Return distinct indices `(i, j)` with `i < j`; minimize `j` first, then `i`. Return `None` if no pair. Examples: `[4,1,5,2]` with target 6 gives `(1,2)`; `[3,3]` with target 6 gives `(0,1)`. Test a singleton and a tie involving two eligible left indices.

## Part C. OOP interview assessment

Explain each answer in your own words with a concrete test example. Aim for three to five sentences per prompt, or include short code.

1. **Classes and objects:** Sketch a `LoginPage` class used by two different tests. Which state belongs on each instance, and why is a shared mutable class attribute risky?
2. **Inheritance vs. composition:** Explain when a `BasePage` superclass is useful and when you'd inject an `ApiClient` or a screenshot helper instead. Give an example of a bad inheritance decision.
3. **Polymorphism and abstraction:** Design a common `run(case)` interface for a UI runner and API runner. What does a caller need to know, and what remains hidden?
4. **Encapsulation:** Show how you'd protect a runner’s timeout setting from invalid inputs while still making it configurable in tests. What does a leading underscore communicate in Python?
5. **Testing judgment:** A generator-backed runner reports all tests passed, but a case is missing and another was reported twice. Which collections would expose each issue? What evidence would you check independently to confirm the tests actually ran?

## Scoring and progression

| Component | Points | What earns them |
|---|---:|---|
| QA utility module | 35 | Data validation and exception behavior (12); correct summary and ordering (10); lazy, single-pass processing and no mutation (6); decorator and tests (7) |
| Five coding problems | 40 | 8 each: contract/correctness (4), tests and edge cases (2), complexity and reasoning (2) |
| OOP and testing explanation | 25 | 5 each: accurate concept (2), practical example (2), clear reasoning (1) |

**Pass target:** At least 80/100, at least 6/8 on four of the five coding problems, and no utility behavior that silently hides malformed rows, missing tests, or duplicate executions. If any requirement is missed, revise those pieces before Day 2.

**Submit:** Paste or attach `qa_utils.py`, `test_qa_utils.py`, your five solutions and tests, the pytest output if available, and your five short OOP/testing answers. Bring the first failing example and the traceback if you get stuck.

