# 5. Choosing Python collections

[Previous](4_Python_Exception_Handling_for_SDET.md) · [Day 1 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](6_Python_Coding_for_SDET_Revised.md)

## A report has three rows for three planned tests. How could coverage still be incomplete?

Choose a collection by the question you need to answer. Suppose the plan contains login, checkout and refund. The result rows are login, checkout and checkout. Start with the raw rows so you can investigate both missing and repeated executions.

| What you observe | How to interpret it |
|---|---|
| A list stores all three rows in order | You can reconstruct what happened first and see both checkout entries. |
| A set of planned IDs minus a set of observed IDs | The difference contains refund. Sets track membership and discard repeats. |
| A Counter of observed IDs | Checkout has count 2. You can now explain why the row count looked correct. |

**Try it yourself**

What goes wrong if you immediately store one status per case ID in a dictionary?

**Check your reasoning**

A second entry for checkout replaces the first. If the first failed and the second passed, you would lose the failure. Group events per ID or keep an attempt number as part of the key.

### A sample interview answer

> I use a list for an ordered history, a set for membership, a dictionary for lookup and Counter for frequency. For a run report I check missing and duplicate IDs separately and keep the original attempts for diagnosis.

---

[Extra practice with the original lesson](5_Python_Collections_for_SDET.md)

## Worked examples

Write the planned and observed IDs on two lines. Predict both the set difference and the counts. In the later exercises, distinguish a missing field from a legitimate value of zero.

**Prerequisites** — Python loops, functions, and exception handling from earlier Day 1 lessons.

**Setup** — Python 3.10+. Everything runs locally with the standard library and synthetic test data. Save each example in its own file using the name shown, then run that file. Keep the expected output outside your Python file.

## 1. The problem: three planned tests, three reported rows

An AI test runner was asked to run `login`, `checkout`, and `refund`. It reports three rows. Is that enough to say it covered the plan?

Save as `01_count_is_not_coverage.py`.

```python
expected = ["login", "checkout", "refund"]
reported = ["login", "checkout", "checkout"]

print("Planned:", len(expected))
print("Reported:", len(reported))
print("Was refund reported?", "refund" in reported)
```

Run `python 01_count_is_not_coverage.py`.

```text
Planned: 3
Reported: 3
Was refund reported? False
```

- `len(expected)` and `len(reported)` count rows, including repeats.
- `"refund" in reported` asks a different question: is this ID anywhere in the list?
- The same total hid both a missing test and an extra report of another test.

Keep three questions separate as you work through this lesson: **In what order did it happen? Which values appeared? How many times did each appear?** If you choose a collection that forgets the answer you need, a bad report can look good.

## 2. Lists and tuples: keep sequence when sequence matters

### 2.1 Lists: ordered steps that can change

A list keeps items in sequence, allows repeats, and can be changed in place. Use it for recorded steps or the rows in a raw report.

Save as `02_list_steps.py`.

```python
steps = ["open cart", "add item"]
steps.append("add item")
steps.extend(["verify total", "checkout"])

print("First:", steps[0])
print("Last:", steps[-1])
print("Last two:", steps[-2:])
print("Add count:", steps.count("add item"))
```

Run `python 02_list_steps.py`.

```text
First: open cart
Last: checkout
Last two: ['verify total', 'checkout']
Add count: 2
```

- `append` adds one item. The second `"add item"` isn't discarded.
- `extend` adds each item from its input. It adds two separate steps, not one nested list.
- Index `0` selects the first item. Index `-1` selects the last.
- Slicing with `[-2:]` makes a new outer list containing the last two items. `count` scans for equal values.

**Pause and predict:** What would `append(["verify total", "checkout"])` put at the end? One list containing both strings. Then `steps[-1]` would be that list, not the string `"checkout"`. Use `extend` when you mean “add these as separate steps.”

For an ordered UI contract, compare lists directly. Sorting or replacing them with sets can hide a sequence regression. If you only need a sorted report, `sorted(steps)` returns a new list. `steps.sort()` changes the original and returns `None`.

### 2.2 A new outer list does not mean new records

Save as `03_shallow_copy.py`.

```python
original = [{"case_id": "checkout", "status": "pending"}]
copy_of_runs = original.copy()
copy_of_runs[0]["status"] = "pass"

print("Same outer list?", original is copy_of_runs)
print("Same row?", original[0] is copy_of_runs[0])
print("Original status:", original[0]["status"])
```

Run `python 03_shallow_copy.py`.

```text
Same outer list? False
Same row? True
Original status: pass
```

`copy()` makes a new list. Both lists still point to the same dictionaries. That is why changing the first row changes what both tests see.

For flat dictionaries, try `[dict(row) for row in original]`. If a row contains a list, that inner list is still shared. Create fresh nested data with a factory, or use `copy.deepcopy` when you need an independent copy.

### 2.3 Tuples: a fixed bundle

A tuple also keeps sequence and allows repeats. Unlike a list, a tuple doesn't let you replace one of its elements. Use a tuple for data that belongs together, such as a locator strategy and value, or a case ID and browser name.

Save as `04_tuple_keys.py`.

```python
locator = ("id", "checkout-button")
strategy, value = locator

results = {("checkout", "chrome"): "pass", ("checkout", "firefox"): "fail"}
one_browser = ("chrome",)

print("Locator:", strategy, value)
print("Firefox:", results[("checkout", "firefox")])
print("One-item tuple:", one_browser)
```

Run `python 04_tuple_keys.py`.

```text
Locator: id checkout-button
Firefox: fail
One-item tuple: ('chrome',)
```

`strategy, value = locator` unpacks two positions into two names. The tuple `("checkout", "firefox")` serves as one dictionary key, so Firefox's result doesn't overwrite Chrome's. The comma makes `("chrome",)` a tuple. `("chrome")` is just a string.

A key or set member needs to be **hashable**. Strings and integers work. A tuple works as a key only when every element is hashable. For example, `("checkout", ["chrome"])` is not a valid key because it contains a list. A tuple prevents replacing its elements; it doesn't freeze a list stored inside it.

## 3. Sets and dictionaries: membership and lookup

### 3.1 Sets: compare which IDs appeared

A set keeps one copy of each distinct value. That makes it useful for coverage questions. Don't use its iteration order as the order in which tests ran.

Save as `05_set_coverage.py`.

```python
expected = {"login", "checkout", "refund"}
observed_rows = ["login", "checkout", "checkout", "search"]
observed = set(observed_rows)

print("Missing:", sorted(expected - observed))
print("Unexpected:", sorted(observed - expected))
print("Shared:", sorted(expected & observed))
print("Rows:", len(observed_rows), "| distinct:", len(observed))
```

Run `python 05_set_coverage.py`.

```text
Missing: ['refund']
Unexpected: ['search']
Shared: ['checkout', 'login']
Rows: 4 | distinct: 3
```

- `expected - observed` starts with the plan and removes IDs you saw. Reverse the operands to find unplanned IDs.
- `&` gives the intersection: values in both. `|` would give the union: values appearing in either.
- `sorted(...)` makes these string IDs print consistently; it isn't recovering the original order.
- `set(observed_rows)` discards the second `"checkout"`, so the set can't say which ID repeated. Keep the original rows.

**Pause and predict:** If two runs use `["login", "checkout"]` and `["checkout", "login"]`, do their sets match? Yes. Do their lists match? No. Use a set for coverage, a list for a required order. Make an empty set with `set()`; `{}` is an empty dictionary.

### 3.2 Dictionaries: view a record through named fields

A dictionary maps unique keys to values. Python preserves their insertion order, but each key can have only one associated value. Use `row["status"]` when the field must exist. Use membership and `get` deliberately for optional data.

Save as `06_dict_fields.py`.

```python
row = {"case_id": "login", "status": "pass", "duration_ms": 0, "note": None}

print("Status:", row["status"])
print("Has duration?", "duration_ms" in row)
print("Bool of duration:", bool(row["duration_ms"]))
print("Note:", "note" in row, row.get("note"))
print("Trace:", "trace_id" in row, row.get("trace_id"))

try:
    row["run_id"]
except KeyError as error:
    print("Missing required field:", error.args[0])
```

Run `python 06_dict_fields.py`.

```text
Status: pass
Has duration? True
Bool of duration: False
Note: True None
Trace: False None
Missing required field: run_id
```

`key in row` checks whether a key exists. `bool(row["duration_ms"])` checks truthiness, so an existing zero looks false. `get` returns `None` in both the absent-trace and the present-null-note cases. If those cases matter, check membership before deciding what the value means. The `try/except` is a practice demonstration from Lesson 4; a real required field should produce an explicit validation failure, not quietly disappear.

**The overwrite trap:** Save as `07_dict_repeated_key.py`.

```python
events = [("checkout", "fail"), ("checkout", "pass")]
by_case = dict(events)
print("Reported rows:", len(events))
print("Indexed statuses:", by_case)
```

Run `python 07_dict_repeated_key.py`.

```text
Reported rows: 2
Indexed statuses: {'checkout': 'pass'}
```

The second pair assigns a new value under the same key and hides the original failure in the index. Keep the raw records, then check uniqueness or group rows before building a single-value index. Hash-based membership for string IDs is generally fast on average, but speed is not a reason to discard evidence your test needs.

## 4. Counter and defaultdict: keep the evidence you need

### 4.1 Counter: how many times?

Save as `08_counter_runs.py`.

```python
from collections import Counter

planned = Counter(["login", "checkout", "refund"])
seen = Counter(["login", "checkout", "checkout", "search"])

print("Checkout rows:", seen["checkout"])
print("Refund rows:", seen["refund"])
print("Is refund a stored key?", "refund" in seen)
print("Missing occurrences:", dict(planned - seen))
print("Extra occurrences:", dict(seen - planned))
print("Most repeated:", seen.most_common(1))
```

Run `python 08_counter_runs.py`.

```text
Checkout rows: 2
Refund rows: 0
Is refund a stored key? False
Missing occurrences: {'refund': 1}
Extra occurrences: {'checkout': 1, 'search': 1}
Most repeated: [('checkout', 2)]
```

`Counter` increments the count each time it sees a value. Reading a missing count returns `0` without inserting the key. Subtraction keeps only positive differences, so compare **both directions**. Checkout had **two observed rows**, but only **one extra occurrence** relative to the plan. Count and difference answer different questions. A counter doesn't preserve the complete original sequence; go back to the list to reconstruct it.

### 4.2 defaultdict: which items belong together?

Save as `09_group_nonpasses.py`.

```python
from collections import defaultdict

events = [("checkout", "fail"), ("login", "pass"), ("search", "blocked")]
by_status = defaultdict(list)

for case_id, status in events:
    if status != "pass":
        by_status[status].append(case_id)

print("Groups:", dict(by_status))
print("Get skipped:", by_status.get("skipped"))
print("Stored after get?", "skipped" in by_status)
print("Index skipped:", by_status["skipped"])
print("Stored after indexing?", "skipped" in by_status)
```

Run `python 09_group_nonpasses.py`.

```text
Groups: {'fail': ['checkout'], 'blocked': ['search']}
Get skipped: None
Stored after get? False
Index skipped: []
Stored after indexing? True
```

The factory is `list`, not `list()`. When the loop first indexes `by_status["fail"]`, the factory makes an empty list and stores it under that status; `append` then puts the ID into it. The blocked status gets a different list. `get` and membership only inspect the dictionary. **Pause and predict:** If checkout fails again after search, the fail group becomes `["checkout", "checkout"]`. A repeated result stays visible. In a QA report, that distinction matters.

The opening incident now has three views. Sets show **refund is missing**; a counter shows **checkout was recorded twice**; grouped rows reveal whether one checkout attempt failed. None of those proves an execution really happened. For that, compare to independent evidence such as a test-run manifest and trusted results tied to the same run and case IDs.

## Quick revision sheet

| Collection or operation | Remember |
|---|---|
| `list` | Ordered, mutable, keeps repeats |
| `tuple` | Ordered fixed slots; nested objects can still be mutable |
| `set` | Distinct membership; plan minus observed gives missing IDs |
| `dict` | Unique keys; assigning the same key replaces its value |
| `key in row` | Checks for a key, even when its value is zero or null |
| `Counter` | Counts occurrences; subtraction keeps positive differences |
| `defaultdict(list)` | Creates independent groups on missing-key indexing |
| `list.copy()` | New outer list, shared nested objects |

References: [Python data structures](https://docs.python.org/3/tutorial/datastructures.html), [collections](https://docs.python.org/3/library/collections.html), and [copying objects](https://docs.python.org/3/library/copy.html).

[Open the assignment and quiz](Practice.md#lesson-5)

[Previous](4_Python_Exception_Handling_for_SDET.md) · [Day 1 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](6_Python_Coding_for_SDET_Revised.md)

