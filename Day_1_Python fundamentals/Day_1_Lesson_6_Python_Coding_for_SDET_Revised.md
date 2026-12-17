# Day 1 -- Python for SDET 3 / GenAI Quality Engineer

## Lesson 6: Python Coding for SDET

### Learning objectives

By the end of this lesson, you should be able to:

- Turn a coding prompt into a clear input/output contract, including empty cases and ties.
- Count character frequencies with an ordinary dictionary and verify them against `Counter`.
- Explain why first unique character requires knowing the total frequency before choosing a result.
- Emit each duplicate once, in the order required by the caller.
- Define the normalization rules for anagrams before writing comparisons.
- Solve Two Sum without reusing an index, and test competing pairs.
- Explain the complexity and point to a test that disproves a plausible wrong solution.

**Prerequisite:** Day 1 Lesson 5 collections: lists, dictionaries, sets and `Counter`.  
**Setup:** Python 3.10+; no packages, browser, accounts or network needed. Work in an empty practice folder. Save each example in the file shown; copy the Python block, not the transcript beneath it.  
**Study time:** 90–120 minutes including independent practice and review.

------------------------------------------------------------------------

## 1. Read a coding prompt like a test requirement

Before writing a loop, say what comes in, what goes out, and which behavior is observable. Ask what empty input means, whether order or case matters, what happens for repeats and ties, and whether the input may be mutated. Don't add validation the interviewer did not request; state the assumptions you rely on instead.

For a synthetic QA example, assume the manifest expects `["A", "B", "B"]` because one case legitimately runs twice. The recorder sees `["A", "B"]`. Both sets contain the same IDs, but evidence for one execution is missing. A set solves membership; a frequency map solves multiplicity. That one distinction will recur across the whole lesson.

| Step | What to say |
|---|---|
| Contract | “These IDs are case-sensitive; duplicates matter.” |
| Trace | “On A, B, B, my map stores A:1 and B:2.” |
| Strategy | “Each dictionary update is average constant time.” |
| Prove | “I’ll test a missing repeat, not only an empty list.” |

Big-O below describes growth, not wall-clock time. Dictionary and set lookup costs are average-case. `n` denotes the input length and `k` the number of distinct observed values, unless a section says otherwise.

------------------------------------------------------------------------

## 2. Character frequency: build the dictionary yourself

**Contract:** Accept one string. Return a dictionary counting every character exactly as written; uppercase and lowercase are distinct, and spaces are counted. Empty input returns `{}`. The first appearance of a character determines its display position in this implementation; counts are the required result. A repeated character updates its existing entry.

**Naïve approach:** For each character, call `text.count(char)`. Each call scans the string, so doing this for all positions takes O(n²) time. Even counting only once per distinct character costs O(nk), which can still be quadratic.

**One-pass approach:** Read each character once. If its count is missing, start from zero. A dictionary records only the information needed for the next update.

Save as `01_frequency.py`.

```python
from collections import Counter


def character_frequency(text):
    counts = {}
    for char in text:
        old_count = counts.get(char, 0)
        counts[char] = old_count + 1
    return counts


assert character_frequency("") == {}
assert character_frequency("abb") == {"a": 1, "b": 2}
assert character_frequency("aBa ") == {"a": 2, "B": 1, " ": 1}
assert character_frequency("abb") == dict(Counter("abb"))
print(character_frequency("aBa "))
```

Run `python 01_frequency.py`. Expected:

```text
{'a': 2, 'B': 1, ' ': 1}
```

### Understand each step

| Character read | Old count (default 0) | New dictionary |
|---|---:|---|
| a | 0 | a: 1 |
| B | 0 | a: 1, B: 1 |
| a | 1 | a: 2, B: 1 |
| space | 0 | a: 2, B: 1, space: 1 |

**Pitfall:** `counts[char] += 1` before seeding a new entry raises `KeyError`. `counts.get(char, 0)` returns a fallback without inserting anything; assignment makes the update. `Counter(text)` is concise in a real suite, but show the underlying logic when asked.

**Complexity:** O(n) average time and O(k) map space. **SDET use:** Count HTTP statuses or synthetic failure categories without dropping repeated evidence. Do not count sensitive payload content when only status labels are needed.

### Pause and predict

What changes if the input is `"Aa"` and someone lowercases it? Under this contract the answer becomes wrong: two independent keys have been combined to one. If the product wants case-insensitive comparison, change the contract and tests first.

------------------------------------------------------------------------

## 3. First unique character: count, then return

**Contract:** Given one string, return the earliest **character** whose total count is one. Count case and whitespace exactly. Break ties by original position. Return `None` if no character qualifies, including empty input. Do not return the index, an empty string, or just any unique value.

A common naïve solution scans the input and calls `count` at each position. It works but is O(n²) in the worst case. A more subtle wrong solution returns whatever first appears unseen during a single pass. At position zero, the first character is unseen in nearly every nonempty string; it may repeat later. Use two passes: build complete counts, then scan original order for the first count of one.

Save as `02_first_unique.py`.

```python
from collections import Counter


def first_unique(text):
    counts = Counter(text)
    for char in text:
        if counts[char] == 1:
            return char
    return None


assert first_unique("swiss") == "w"
assert first_unique("abac") == "b"
assert first_unique("aabb") is None
assert first_unique("") is None
assert first_unique("a a") == " "
print(first_unique("swiss"))
print(first_unique("aabb"))
```

Run `python 02_first_unique.py`. Expected:

```text
w
None
```

### Trace the decision

Counts for `"swiss"` are s:3, w:1 and i:1. On the second pass, reject s, select w and stop before examining i. Sorting unique values would produce i before w, but alphabetical order is not the requirement. For a variation that asks for the index, use `enumerate(text)` on the second pass and return the index; decide whether its no-match value should be `None` or `-1`.

**Pitfall:** A space can be a legitimate selected character. When debugging, use `repr(result)` to make the space visible. Don't trim the input to simplify the test.

**Complexity:** O(n) average time and O(k) space. **SDET use:** Find the earliest error signature that occurs only once in a synthetic run, so a one-off anomaly is not lost among repeated failures. A unique signature doesn't on its own imply highest severity.

------------------------------------------------------------------------

## 4. Duplicates: define which occurrence establishes order

**Contract:** Given a list of case-sensitive string IDs, return each repeated ID once. Order by when the **second occurrence** appears, not by where the first appeared and not alphabetically. Empty or all-distinct input returns `[]`. Do not modify the input.

The distinction matters. For `["A", "B", "B", "A", "A"]`, A appears first, but B becomes known to be a duplicate first. The result is `["B", "A"]`. A set of all values deletes repeat information; a set of duplicates removes their required order. Use a list for output, one set for values already seen, and a second set for values already reported.

Save as `03_duplicates.py`.

```python
def duplicate_ids(ids):
    seen = set()
    reported = set()
    result = []
    for case_id in ids:
        if case_id in seen and case_id not in reported:
            result.append(case_id)
            reported.add(case_id)
        seen.add(case_id)
    return result


events = ["A", "B", "B", "A", "A"]
assert duplicate_ids(events) == ["B", "A"]
assert events == ["A", "B", "B", "A", "A"]
assert duplicate_ids(["A", "B"]) == []
assert duplicate_ids([]) == []
assert duplicate_ids(["b", "B", "b"]) == ["b"]
print(duplicate_ids(events))
```

Run `python 03_duplicates.py`. Expected:

```text
['B', 'A']
```

| Status at this position | Example | Action |
|---|---|---|
| First time seen | index 0, A | Record as seen; emit nothing |
| First time seen | index 1, B | Record as seen; emit nothing |
| Seen but not yet reported | index 2, B | Append B and mark reported |
| Seen but not yet reported | index 3, A | Append A and mark reported |
| Already reported | index 4, A | Do not append again |

**Pitfall:** Appending whenever an ID is seen will append it at second, third and later occurrences. Testing two identical values alone won't catch that. Counting first and looping over dictionary keys in insertion order is valid for a different first-occurrence contract, not this one.

**Complexity:** O(n) average time and O(k) memory (output also at most O(k)). A nested scan for a previous occurrence can take O(n²). **SDET use:** Flag each repeated execution ID only once in a report, preserving the order in which evidence first became ambiguous. If legitimate retries may reuse an ID, a well-defined attempt identity can replace the case ID; don't label every repeat a product defect.


------------------------------------------------------------------------

## 5. Anagrams: normalize only what the rule allows

**Contract:** Given two strings, return `True` if their character counts match after ignoring case and whitespace. Keep punctuation and digits. Character order does not matter. Empty strings, or strings with only whitespace, are mutually equivalent. No culture-specific punctuation rules or Unicode canonical normalization are assumed.

Two equivalent strategies are sorting the normalized character sequences and comparing them, or comparing frequency maps. A set comparison is not equivalent: `"aab"` and `"abb"` contain the same distinct characters but different multiplicities. Use `casefold` for this lesson's caseless matching and `isspace` to detect whitespace, including tabs. Combining marks and precomposed letters can still differ unless the contract explicitly chooses canonical normalization.

Save as `04_anagrams.py`.

```python
from collections import Counter


def normalize(text):
    folded = text.casefold()
    return "".join(char for char in folded if not char.isspace())


def are_anagrams(left, right):
    left_counts = Counter(normalize(left))
    right_counts = Counter(normalize(right))
    return left_counts == right_counts


assert are_anagrams("Dormitory", "Dirty room")
assert are_anagrams("A\t1", "1a")
assert are_anagrams("", "  ")
assert not are_anagrams("aab", "abb")
assert not are_anagrams("a!", "a")
print(are_anagrams("Dormitory", "Dirty room"))
print(are_anagrams("aab", "abb"))
```

Run `python 04_anagrams.py`. Expected:

```text
True
False
```

### Trace the comparison

1. `"Dormitory"` normalizes to `"dormitory"`.
2. `"Dirty room"` normalizes to `"dirtyroom"`.
3. Both contain o:2, r:2 and one each of d, m, i, t, y. Equality ignores order, not counts.
4. For `"aab"` and `"abb"`, the a counts are 2 vs. 1. Return `False`.

**Pitfall:** If you delete punctuation “to help,” `"a!"` and `"a"` become equivalent when they should not. Test a difference in punctuation, an ignored tab and repeated letters separately. Don't compare original lengths as an early decision: whitespace or casefold expansion can change length.

**Complexity:** O(n + m) average time and O(n + m) auxiliary space for normalization strings and maps; n and m are the two input lengths. Sorting normalized sequences of lengths N and M costs up to O(N log N + M log M) time. **SDET use:** Compare unordered tag/token counts when the contract declares order irrelevant. For ordered workflow steps, compare sequence equality instead.

------------------------------------------------------------------------

## 6. Two Sum: look up the partner before storing the current index

**Contract:** Accept a list of integers and an integer target. Return distinct zero-based indices `(i, j)` with `i < j` and `nums[i] + nums[j] == target`. If several pairs are valid, choose the smallest **right** index `j` and then the earliest left index `i` at that right endpoint. Return `None` for no pair, including empty and singleton input. Do not mutate the list.

A nested-loop baseline tests all pairs using O(n²) time and O(1) extra space. To honor this lesson's tie rule, the outer loop must scan right endpoints first; iterating left endpoints first can return a different valid pair. The faster strategy uses a dictionary of values to earliest prior indices. At value `v` the needed partner is exactly `target - v`. Testing membership before inserting `v` makes the current position ineligible as its own partner.

Save as `05_two_sum.py`.

```python
def two_sum(nums, target):
    earliest_index = {}
    for j, value in enumerate(nums):
        needed = target - value
        if needed in earliest_index:
            return earliest_index[needed], j
        earliest_index.setdefault(value, j)
    return None


assert two_sum([2, 7, 11, 15], 9) == (0, 1)
assert two_sum([3, 3], 6) == (0, 1)
assert two_sum([3], 6) is None
assert two_sum([0, 4], 4) == (0, 1)
assert two_sum([-4, 7, 2], 3) == (0, 1)
assert two_sum([1, 1, 5], 6) == (0, 2)
assert two_sum([1, 2, 3, 4], 5) == (1, 2)
assert two_sum([], 0) is None
print(two_sum([1, 1, 5], 6))
print(two_sum([1, 2, 3, 4], 5))
print(two_sum([3], 6))
```

Run `python 05_two_sum.py`. Expected:

```text
(0, 2)
(1, 2)
None
```

### Understand each line

| Right index / value | Complement | Previously stored | Action |
|---|---:|---|---|
| 0 / 1 | 5 | empty | Keep 1 → 0 |
| 1 / 1 | 5 | 1 → 0 | Keep the earlier 0 |
| 2 / 5 | 1 | 1 → 0 | Return (0, 2) |

At each iteration, the dictionary stores the earliest occurrence of each value before `j`. When a match exists, membership proves the partner is prior. Because `j` advances left-to-right, no earlier matching right endpoint has been skipped. `setdefault` keeps the earliest left choice. For `[1,2,3,4]` with target 5, `(1,2)` wins over `(0,3)` because the right endpoint is earlier.

**Three common bugs:**

- Insert before looking up: `[3]` and target 6 may wrongly return `(0, 0)`.
- Use `if earliest_index.get(needed)`: the present index zero is falsy. Use membership.
- Overwrite prior indices: `[1, 1, 5]` wrongly returns `(1, 2)` under this contract.

**Complexity:** O(n) average time and O(k) map space. **SDET use:** For controlled reconciliation fixtures, look for two adjustment entries that sum exactly to an expected amount. Use integer minor units or exact decimal arithmetic when required; a matching sum alone does not establish valid business identity.

------------------------------------------------------------------------

## 7. Practical exercise: build a small automation evidence helper

Work independently in `returns_coding_practice.py`. Keep functions pure. Solve with the pattern you learned rather than copying an earlier function mechanically; the contracts below deliberately change small details. The code is a starter template that raises `NotImplementedError` until completed.

### Starter template

```python
def status_frequency(statuses):
    # TODO: count case-sensitive string statuses into a dictionary.
    raise NotImplementedError


def first_unique_status_index(statuses):
    # TODO: return the first index whose status appears once, else -1.
    raise NotImplementedError


def repeated_run_ids(run_ids):
    # TODO: list repeats once, ordered by second occurrence.
    raise NotImplementedError


def same_tag_tokens(left, right):
    # TODO: inputs are lists of strings; preserve repeated tokens and case.
    # Ignore token order, not whitespace inside a token.
    raise NotImplementedError


def find_adjustment_pair(amounts_minor, target_minor):
    # TODO: use distinct indices, earliest right then earliest left; no match -> None.
    raise NotImplementedError


# TODO: add your acceptance assertions and two of your own.
```

### Expected behavior

- `status_frequency(["pass", "fail", "pass"])` returns `{"pass": 2, "fail": 1}`, and the empty list gives `{}`.
- `first_unique_status_index(["fail", "retry", "fail", "pass"])` returns `1`, and `["fail", "fail"]` returns `-1`.
- `repeated_run_ids(["R1", "R2", "R2", "R1", "R1"])` returns `["R2", "R1"]`.
- `same_tag_tokens(["api", "smoke", "api"], ["smoke", "api", "api"])` is true. Replacing one `"api"` with `"API"` is false; identical distinct-token sets with different counts don't match.
- `find_adjustment_pair([300, 300, 500], 800)` returns `(0, 2)`, and `([300], 600)` supplies no pair.
- Inputs are unchanged. Add one assertion where an invalid shortcut would look plausible, such as a token count or a competing pair. Run `python returns_coding_practice.py`; completed assertions should finish with no traceback.

------------------------------------------------------------------------

## 8. Interview assessment

Try the quiz and explain each reason before checking the key.

### Multiple-choice questions

**Q1. What is the first value of `counts.get("A", 0)` when the key is absent?**

A. `None`  
B. `0`  
C. An empty dictionary  
D. It raises `KeyError`

**Q2. Under this lesson's first-unique contract, what is the result for `"swiss"`?**

A. `"s"`  
B. `"w"`  
C. `"i"`  
D. `1`

**Q3. Where does B go for duplicates in `["A", "B", "B", "A"]`?**

A. Nowhere, because each ID must occur exactly twice overall  
B. After A, because A came first  
C. Before A, because B's second occurrence came first  
D. Before A only if the result is sorted

**Q4. What do `"aab"` and `"abb"` show about comparing character sets?**

A. Sets remember repeat counts  
B. Equal character sets can hide a different multiplicity  
C. Sorting both is always incorrect  
D. The strings are anagrams

**Q5. Why check the complement before storing the current index?**

A. To make the input sorted  
B. To allow one element to match itself  
C. To ensure that a stored partner is a different, earlier position  
D. To remove duplicate values from the list

**Q6. Why test dictionary membership instead of `if stored.get(needed)` in Two Sum?**

A. Index 0 is a valid stored value but is falsy  
B. Dictionaries can't store integers  
C. The condition makes time quadratic  
D. `get` always raises on a missing key

### Answer key

1. **B.** The explicit fallback is zero, and calling `get` alone doesn't insert the key.
2. **B.** s repeats; w is the earliest count-one character.
3. **C.** The order is established by second occurrence.
4. **B.** Sets discard multiplicity.
5. **C.** The map contains positions before the current one only.
6. **A.** Truth testing would miss the present zero index.

### Conceptual interview questions

1. Walk through the dictionary after each character in `"abb"`. Why does first unique then need to inspect the original order again in the taught solution?
2. Your synthetic result list contains repeated retries. Explain how duplicate order could mean first occurrence or second occurrence, and show a test that distinguishes them.
3. Explain why Two Sum preserves the earliest left index. Describe how you would update the brute-force baseline and tests if the requested tie rule changed to earliest **left** endpoint first.

------------------------------------------------------------------------

## 9. Lesson 6 pass criteria

- [ ] State each contract in your own words, including ties and no-match cases.
- [ ] Trace the evolving dictionary or sets by hand for three examples.
- [ ] Complete all five helper functions and pass the acceptance assertions.
- [ ] Explain average-case time and space without treating them as physical timings.
- [ ] Score at least **5 out of 6** on the MCQs.
- [ ] Answer the three conceptual interview questions clearly.

**Submit:** your completed file, the command and result, and your three interview answers. Review your mistakes before moving to the Day 1 practical assignment and final assessment.

------------------------------------------------------------------------

## Quick revision sheet

| Pattern | Remember | Typical defect to test |
|---|---|---|
| Frequency | Dictionary counts; empty → `{}` | Missing-key initialization |
| First unique | Count all, then use input order | First encountered is not necessarily unique |
| Duplicates | `seen` detects; `reported` suppresses repeats | Third occurrence, required ordering |
| Anagrams | Define normalization; compare counts | Same keys, different counts |
| Two Sum | Complement lookup before insertion | Index zero, reuse, tie-break |
| QA oracle | Write the expected result independently | A plausible output is not a verified pass |

**End of Lesson 6 -- Python Coding for SDET.**
