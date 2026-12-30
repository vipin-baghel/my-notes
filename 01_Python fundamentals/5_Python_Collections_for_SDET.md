# Collections practice — extra examples

[Day 1 guide](README.md) · [Main lesson](5_Python_Collections_for_SDET_Revised.md) · [Workbook](Practice.md#lesson-5)

Use this as a second pass. Trace one case ID through a list, a set and a counter. Explain which facts each collection keeps or discards.

**Level:** Beginner to intermediate · **Study time:** 60–90 minutes
**Prerequisite:** Loops, functions, and exception handling.

## What you’ll learn

Choose collections based on order, duplicates, lookup, and whether values may change. Use those choices to validate API records, summarize test outcomes, and organize evaluation results without masking data problems.

## 1. Pick the collection by the question

| Collection | Order and duplicates | Best SDET use |
|---|---|---|
| `list` | Ordered, duplicates allowed; mutable | Test steps, response rows, failure history |
| `tuple` | Ordered, duplicates allowed; immutable container | Fixed locator pair or composite case key |
| `set` | No ordering guarantee; unique hashable values | Compare coverage or check whether an ID was seen |
| `dict` | Insertion order; unique hashable keys; mutable | Look up a record by ID or validate named fields |
| `Counter` | Mapping from values to counts | Count statuses, error codes, or repeated items |
| `defaultdict` | Dictionary that creates a value when an absent key is indexed | Build groups, such as failures by endpoint |

“Hashable” means the object can be used reliably as a dictionary key or set member. Strings and integers are hashable. A tuple is hashable only if each of its elements is hashable. Lists, dictionaries, and ordinary sets are not hashable. On typical inputs, membership is O(n) for lists and tuples, and average O(1) for sets and dictionary keys. Use the clearest collection that preserves the facts your test needs.

## 2. Lists: keep sequence and repetitions

```python
steps = ["open cart", "add item", "add item", "checkout"]
assert steps[0] == "open cart"
assert steps.count("add item") == 2
assert steps[-2:] == ["add item", "checkout"]

rows = [{"id": "T1", "status": "pass"}, {"id": "T2", "status": "fail"}]
failed_ids = [row["id"] for row in rows if row["status"] == "fail"]
assert failed_ids == ["T2"]
```

Use `append(x)` to add one item and `extend(items)` to add the items from an iterable. Both modify the list. `sorted(rows, key=...)` returns a new list; `rows.sort(key=...)` modifies the original and returns `None`. Sorting makes sense only when order isn't part of the behavior being tested.

A slice or `list.copy()` is a shallow copy. If you change a nested object, both lists may see the change. For a test fixture, use a factory that builds fresh nested data or use `copy.deepcopy` when copying truly independent test data is the intent.

```python
original = [{"status": "pending"}]
shallow = original.copy()
shallow[0]["status"] = "pass"
assert original[0]["status"] == "pass"
```

## 3. Tuples: fixed bundles

```python
login_locator = ("id", "login-button")
strategy, selector = login_locator
assert (strategy, selector) == ("id", "login-button")

results = {("checkout", "chrome"): "pass", ("checkout", "firefox"): "fail"}
assert results[("checkout", "firefox")] == "fail"

one_browser = ("chrome",)  # the comma makes this a one-element tuple
```

In Selenium, a locator tuple such as `(By.ID, "login-button")` works with `driver.find_element(*locator)`. A tuple prevents replacing its elements; it does not freeze mutable objects inside it.

## 4. Sets: compare coverage, not frequency

```python
expected = {"T1", "T2", "T3"}
observed_ids = ["T1", "T3", "T3", "T4"]
observed = set(observed_ids)

assert expected - observed == {"T2"}       # missing
assert observed - expected == {"T4"}       # unexpected
assert expected & observed == {"T1", "T3"} # shared
assert expected | observed == {"T1", "T2", "T3", "T4"}
```

Converting to a set hid the second `T3`. When counts matter, use `Counter`. When stable order matters, don't iterate the set as if it preserves input order; sort for a readable report if its values are comparable. An empty set is `set()`; `{}` is an empty dictionary.

## 5. Dictionaries: map names to values

```python
response = {"id": "T1", "status": "pass", "duration_ms": 0}
assert response["status"] == "pass"     # required: missing key is an error
assert response.get("trace_id") is None # optional: missing key is okay
assert "duration_ms" in response        # 0 is present, despite being falsy

for key, value in response.items():
    print(key, value)
```

`row["key"]` raises `KeyError` when absent. `row.get("key")` returns `None` both for a missing key and a present key mapped to `None` unless you supply a distinct sentinel or check membership. For required API fields, validate presence and type explicitly. Building a dictionary with `{row["id"]: row for row in rows}` keeps the last value for duplicate IDs. Detect duplicates before indexing if repeats should fail the test.

## 6. Counter: compare records without losing repeats

```python
from collections import Counter

expected = Counter(["T1", "T2", "T2"])
actual = Counter(["T1", "T2", "T3"])

assert dict(expected - actual) == {"T2": 1}
assert dict(actual - expected) == {"T3": 1}
assert actual["T9"] == 0
assert actual != expected
```

Subtraction returns positive count differences only. Check **both** directions for a complete report. `most_common(3)` helps summarize frequent errors, not decide whether a test passed. If order matters, compare lists instead.

## 7. defaultdict: group values without setup boilerplate

```python
from collections import defaultdict

failures = [
    ("checkout", "timeout"),
    ("search", "bad response"),
    ("checkout", "total mismatch"),
]
by_endpoint = defaultdict(list)
for endpoint, reason in failures:
    by_endpoint[endpoint].append(reason)
assert by_endpoint["checkout"] == ["timeout", "total mismatch"]
assert by_endpoint.get("login") is None
assert "login" not in by_endpoint
```

`defaultdict(list)` calls `list()` the first time you index a missing key, so groups don't share a list. `get()` does not call the factory. Avoid indexing a missing key just to check whether a group exists because that creates an empty group.

## 8. Applied example: audit an AI-generated test report

Don't trust the summary count alone. Compare case IDs against your manifest, spot duplicates, and keep non-passing results visible. This checks report consistency, not whether a reported test actually ran: for that, independently check execution evidence.

```python
from collections import Counter, defaultdict

manifest = ["login", "checkout", "refund"]
report = [
    {"case_id": "login", "status": "pass"},
    {"case_id": "checkout", "status": "fail"},
    {"case_id": "checkout", "status": "pass"},
    {"case_id": "search", "status": "blocked"},
]
counts = Counter(row["case_id"] for row in report)
expected = set(manifest)
nonpasses = defaultdict(list)
for row in report:
    if row["status"] != "pass":
        nonpasses[row["status"]].append(row["case_id"])

assert sorted(expected - counts.keys()) == ["refund"]
assert sorted(counts.keys() - expected) == ["search"]
assert {case: n for case, n in counts.items() if n > 1} == {"checkout": 2}
assert dict(nonpasses) == {"fail": ["checkout"], "blocked": ["search"]}
```

## 9. Guided coding exercises and worked solutions

**A. API database comparison.** Compare API IDs `["A", "C", "C"]` and database IDs `["A", "B", "C"]`. Report how many occurrences are missing and extra without assuming order.

```python
from collections import Counter

api = Counter(["A", "C", "C"])
db = Counter(["A", "B", "C"])
assert dict(db - api) == {"B": 1}
assert dict(api - db) == {"C": 1}
```

**B. Group failed browser runs.** Preserve the input order within each browser; skip passed runs.

```python
from collections import defaultdict

runs = [("chrome", "login", True), ("firefox", "cart", False),
        ("firefox", "receipt", False)]
groups = defaultdict(list)
for browser, case, passed in runs:
    if not passed:
        groups[browser].append(case)
assert dict(groups) == {"firefox": ["cart", "receipt"]}
```

**C. Retain the first occurrence.** Deduplicate IDs while maintaining order.

```python
case_ids = ["T3", "T1", "T3", "T2", "T1"]
assert list(dict.fromkeys(case_ids)) == ["T3", "T1", "T2"]
```

## 10. Interview questions and answers

1. **List vs. tuple?** Both are ordered sequences. Lists are mutable; tuples are fixed bundles. I'd use a list for ordered test steps and a tuple for a locator or a hashable composite case ID.
2. **Set vs. Counter?** Use a set for coverage, a Counter for coverage and multiplicity. A set could hide a retried test that was accidentally counted twice.
3. **What is the risk of indexing API results by ID?** Duplicate IDs can overwrite earlier rows, causing a false pass. Validate uniqueness and required keys before constructing the index.
4. **How do you avoid a mutable fixture leaking across tests?** Construct fresh data per case or deep-copy nested fixtures where appropriate, and don't mutate a shared parameter in place.
5. **When use defaultdict instead of dict?** When grouping values and missing keys should create new containers. For contract assertions, use a normal dict or membership checks so missing data remains visible.

## 11. Knowledge check

1. What does `Counter(["x"])["y"]` return?
2. Does `defaultdict(list).get("missing")` create a key?
3. What does `set(["A", "A", "B"])` lose?
4. Can `("A", [])` be a dictionary key? Why?
5. Which should you use to validate ordered checkout steps with repeats?
6. How do you tell an absent response key from a present zero?

**Answer key:** 1. `0`. 2. No. 3. Multiplicity and a reliable input order. 4. No, the list is unhashable. 5. A list comparison. 6. Check `key in response` before reading the value.

## 12. Independent practical and final assessment

Implement `audit_runs(expected_ids, rows)`. Inputs: unique expected string IDs and rows with valid `case_id` and `status` fields. Return a dict containing sorted `missing` and `unexpected` ID lists, `duplicates` as a mapping from repeated IDs to counts, and `nonpasses_by_status` as a mapping to ID lists in encounter order. Treat any status other than `"pass"` as non-passing. Do not change the inputs or assume IDs are unique in the report.

**Acceptance cases:**
- Expected `["A", "B"]`, rows `[("A","fail"), ("A","pass"), ("C","blocked")]` (convert tuples to dicts): missing `["B"]`, unexpected `["C"]`, duplicates `{"A": 2}`, nonpasses `{"fail":["A"], "blocked":["C"]}`.
- Expected one ID, no rows: that ID is missing, all other outputs empty.
- Both inputs empty: all four fields are present and empty.
- One clean passing row for each expected ID: all four outputs empty.

**Explain aloud:** Which checks would a set-only audit miss? Why doesn't a reported pass prove a test executed?

**Pass target:** All acceptance cases, at least 5/6 knowledge checks correct, and a clear explanation of both questions. Keep the independent implementation separate from the worked examples.

