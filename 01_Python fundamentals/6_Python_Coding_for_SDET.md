# Coding practice — extra problems

[Day 1 guide](README.md) · [Main lesson](6_Python_Coding_for_SDET_Revised.md) · [Workbook](Practice.md#lesson-6)

Try each problem from its title first. Write an example, decide how repeated values should behave, then compare your solution with the worked code.

**Level:** Beginner to intermediate · **Study time:** 90–120 minutes
**Prerequisite:** Lesson 5 collections. This file is a worked practice guide; the Day 1 assessment has separate questions to solve without these answers.

## How to approach a coding interview

Before writing code, state the contract: input types, duplicate behavior, ordering, normalization, and what to return when no match exists. Then pick a collection, trace one example, code, and test an edge case. Use `n` for input size and `k` for distinct values. Hash-based costs below are average-case. Space counts auxiliary structures unless an output is called out separately.

## 1. Character frequency: count with a dictionary

**Contract:** Given a string, count every character as written, including spaces and case. Return a dictionary. The empty string returns `{}`.

```python
from collections import Counter

def character_frequency(text: str) -> dict[str, int]:
    counts = {}
    for char in text:
        counts[char] = counts.get(char, 0) + 1
    return counts

def character_frequency_counter(text: str) -> dict[str, int]:
    return dict(Counter(text))

assert character_frequency("aBa ") == {"a": 2, "B": 1, " ": 1}
assert character_frequency("") == {}
assert character_frequency_counter("abb") == character_frequency("abb")
```

Trace `"abb"`: read `a` → `{"a": 1}`; first `b` → `{"a": 1, "b": 1}`; second `b` → `{"a": 1, "b": 2}`. Time O(n), space O(k). The same pattern counts response codes or failure labels. Avoid calling `text.count(char)` inside a loop over every character; it repeatedly scans the string.

## 2. First unique character: count, then scan original order

**Contract:** Return the earliest character with total count 1, or `None` if absent. Do not return an index unless asked.

```python
from collections import Counter

def first_unique(text: str) -> str | None:
    counts = Counter(text)
    for char in text:
        if counts[char] == 1:
            return char
    return None

assert first_unique("swiss") == "w"
assert first_unique("aabb") is None
assert first_unique("") is None
assert first_unique("abac") == "b"
```

For `"swiss"`, `s` has count 3, so skip it; `w` is the first count-1 character. A set alone loses counts. Time O(n), space O(k). SDET analogy: find the earliest error signature that appeared only once in a run. Don't confuse “first distinct value” with “first value appearing exactly once.”

## 3. Find duplicates: track seen and already reported

**Contract:** For a list of string IDs, return each duplicate once, ordered by the point at which its **second** occurrence appears. For `["A","B","B","A"]` that means `["B","A"]`, not `["A","B"]`.

```python
def duplicate_ids(ids: list[str]) -> list[str]:
    seen = set()
    reported = set()
    result = []
    for case_id in ids:
        if case_id in seen and case_id not in reported:
            result.append(case_id)
            reported.add(case_id)
        seen.add(case_id)
    return result

assert duplicate_ids(["A", "B", "B", "A", "A"]) == ["B", "A"]
assert duplicate_ids(["A", "B"]) == []
assert duplicate_ids([]) == []
```

Trace: first `A` and `B` enter `seen`; second `B` is reported; second `A` is reported; third `A` is skipped. Time O(n), space O(k); the output is at most O(k). If the interviewer instead wants duplicates in first-occurrence order, build a `Counter` and filter its keys with count > 1. Don't convert a whole API result list to a set before counting duplicates.

## 4. Anagrams: compare counts after explicit normalization

**Contract:** Ignore whitespace and case; keep punctuation and digits. Repeated characters must have matching counts. The example uses `casefold()` for caseless matching but does not normalize canonically equivalent Unicode spellings. Add a normalization rule only if required.

```python
from collections import Counter

def normalized(text: str) -> str:
    return "".join(char for char in text.casefold() if not char.isspace())

def are_anagrams(left: str, right: str) -> bool:
    return Counter(normalized(left)) == Counter(normalized(right))

assert are_anagrams("Dormitory", "Dirty room")
assert not are_anagrams("aab", "abb")
assert not are_anagrams("a!", "a")
assert are_anagrams("", "  ")
```

Average time O(n + m), where n and m are the two input sizes. This implementation uses O(n + m) auxiliary space for the normalized strings and counts. Sorting normalized strings is another correct approach, but costs O(n log n + m log m) in the worst case for ordinary comparison sorting. SDET analogy: compare tokens independent of order while still detecting a missing repeated token. Don't use this for an ordered response contract.

## 5. Two Sum: look up the complement

**Contract:** Return two distinct zero-based indices `(i, j)`, `i < j`, where the integers sum to the target. If multiple solutions exist, return the first pair found by scanning right endpoints left to right and choosing the earliest matching left index. If none exists, return `None`.

```python
def two_sum(nums: list[int], target: int) -> tuple[int, int] | None:
    earliest_index = {}
    for j, value in enumerate(nums):
        needed = target - value
        if needed in earliest_index:
            return earliest_index[needed], j
        earliest_index.setdefault(value, j)
    return None

assert two_sum([2, 7, 11, 15], 9) == (0, 1)
assert two_sum([3, 3], 6) == (0, 1)
assert two_sum([-1, 4, 0], 3) == (0, 1)
assert two_sum([1, 1, 5], 6) == (0, 2)
assert two_sum([3], 6) is None
assert two_sum([], 0) is None
```

At index 0 of `[3,3]`, 3 is not in the map yet. Store it. At index 1, the needed 3 is at index 0. Checking before insertion is what prevents reusing the current item. `setdefault` preserves the earliest index for ties, and membership handles a stored index of 0 correctly. Average time O(n), space O(k); testing every pair takes O(n²) time and can use O(1) auxiliary space. For payments, represent amounts as integer minor units or use the exact decimal representation required by the contract; don't use floating point for exact sums.

## 6. Turn examples into regression tests

This example uses pytest parametrization (one test body, multiple inputs). It assumes you save the Two Sum implementation in `lesson6.py` beside `test_lesson6.py`.

```python
import pytest
from lesson6 import two_sum

@pytest.mark.parametrize(
    "nums,target,expected",
    [
        ([3, 3], 6, (0, 1)),
        ([3], 6, None),
        ([0, 4], 4, (0, 1)),
        ([-4, 7, 2], 3, (0, 1)),
        ([1, 1, 5], 6, (0, 2)),
        ([1, 2, 3, 4], 5, (1, 2)),
    ],
)
def test_two_sum(nums, target, expected):
    assert two_sum(nums, target) == expected
```

The last case tests the tie-break: `(1, 2)` is found before `(0, 3)` because its right index is smaller. Run `python -m pytest -q` in an environment with pytest installed. The earlier examples only require Python 3.10+.

## 7. Short interview Q&A

1. **Can a set replace a frequency map?** No. It answers membership, not how many times a value occurred.
2. **Why scan the source again for the first unique character?** The frequency table says which values qualify; scanning the source expresses the ordering requirement directly.
3. **Why not use `if earliest_index.get(needed)`?** An existing index can be 0, which is falsy. Use membership or compare to a distinct sentinel.
4. **Why define normalization before anagram coding?** Case, punctuation, spacing, and Unicode decisions change expected results; otherwise your tests encode guesses.
5. **How do you make coding tests useful for QA?** Cover empty input, no match, repeats, edge ordering, and normal use. Verify the output contract, including type and ordering, rather than a vaguely equivalent result.

## 8. Knowledge check

1. What does `first_unique("aabcc")` return?
2. Under the duplicate contract, what is the result for `["a","b","b","a","a"]`?
3. Why do equal sets of characters not prove two strings are anagrams?
4. What prevents Two Sum from returning `(0, 0)` for `[3]` with target 6?
5. In Two Sum, why use `setdefault` rather than assign every occurrence?
6. What case catches a bug that treats a stored index of 0 as missing?

**Answer key:** 1. `"b"`. 2. `["b", "a"]`. 3. Sets lose multiplicity; `"aab"` and `"abb"` have the same set. 4. Search before storing the current index. 5. It preserves the first index for the stated tie-break. 6. For example, `two_sum([0, 4], 4) == (0, 1)`.

## 9. Independent practice before the capstone

Reimplement the five functions without copying. Give each a docstring stating its contract and write at least three tests per function, including one edge case. Then adapt two of them to QA data: count final HTTP status codes and report duplicate test execution IDs. For integer codes, keep them as integers rather than stringify them, and specify whether retries count as separate records.

**Ready for the Day 1 assessment when:** you can implement all five with the stated behavior, answer at least 5/6 knowledge questions, and explain why a hash map makes Two Sum faster on typical inputs.

