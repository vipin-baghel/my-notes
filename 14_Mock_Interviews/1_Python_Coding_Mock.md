# 1. Python coding mock

[Previous](../13_CICD_&_Leadership/4_Mentoring_and_Quality_Leadership.md) · [Day 14 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Quality_System_Design_Mock.md)

## How do you show an interviewer that your code handles more than the happy path?

Before coding, choose a tiny example that breaks an obvious shortcut. Suppose a test runner expects A, B and B. It records A and B. The two lists have the same distinct IDs. Did every required execution occur?

| Interview situation | How to respond |
|---|---|
| The interviewer says duplicates count | A set would hide the second B. Count occurrences for each ID. |
| The observed list contains an extra C | Check IDs from both inputs. Iterating only over expected IDs misses C. |
| The output must be sorted | Confirm the sort key. Include sorting in the complexity explanation. |

**Try it yourself**

Expected IDs are A, A, B. Actual IDs are B, A, A. What differences should you return?

**Check your reasoning**

An empty list for this exercise. The counts agree. If the requirement included execution order, you would need a different comparison.

### A sample interview answer

> I would clarify whether duplicates and ordering matter, then walk through a case where sets give the wrong answer. I would count both inputs, compare the combined keys and sort the differences. I would test empty lists, repeated IDs, unexpected IDs and unchanged inputs.

---

## Coached practice

Read the warm-up contract out loud. Try a small example before looking at the code. For the timed challenge, open the workbook and start a 30-minute timer.

**Prerequisites:** Day 1 functions, collections, exceptions, and coding problems.

**Setup:** Python 3.10+ and an empty folder. Everything is synthetic, local and standard-library only. Two coached examples are fully worked; the blind mock and its starter intentionally omit the solution.

## 1. How to use this mock

Practice talking while you work. State the assumption, demonstrate its effect with an example, then write the check. Leave time to explain how your code would change if the requirement changed.

| Phase | Time | Output |
|---|---:|---|
| Learn the contract-first approach | 10 min | A list of assumptions and two key test ideas |
| Work through the examples | 20 min | Exact output and one explained wrong shortcut |
| Blind mock | 30 min | Code, tests, complexity, change-request answer |
| Review with rubric | 15 min | Score, strongest evidence and biggest gap |
| Targeted redo | 10 min | A corrected explanation or regression test |

Use the same rhythm for an interview discussion about experience: say what you personally built, verified, or investigated, then describe the evidence. If you refer to Python or Robot Framework utilities, API validation, or agent QA, only claim what you can explain accurately. The examples here illustrate patterns, not achievements you should present as past work.

## 2. Read the contract in four passes

1. **Shape.** “What type enters, and what type should come out?” Ask whether order, indexes, and identity are meaningful. A dictionary keyed by execution ID is not equivalent to a list ordered by arrival.
2. **Domain.** “Are duplicates allowed? What makes two items the same?” Ask whether a retry shares a case ID and how its attempt is distinguished. Make assumptions explicit rather than inventing rules for malformed inputs.
3. **Empty and missing.** “What does an empty input or no match mean?” The helper may return an empty report for empty inputs. The release workflow may reject an empty required manifest. Those contracts sit at different levels.
4. **Evidence.** “Which example would make a plausible shortcut fail?” Test a repeated value, reordered events or missing results, not just an empty list and one clean example.

Start by paraphrasing the prompt aloud: “I will preserve multiplicity and make output deterministic. The caller guarantees strings, so I won't silently redefine invalid values.” If you can't fit all refinements within a time box, keep the required contract correct and explain which extension you would defer. Never claim an unrun example passed.

## 3. Coached warm-up A: count execution differences

**Prompt:** Given the expected and observed execution IDs, return one tuple for each ID with unequal counts. A tuple contains ID, expected count and observed count. Sort by ID. Inputs are lists of nonempty strings and may contain legitimate repeats. Both empty means no differences, and the inputs must stay unchanged.

### Predict before running

Expected is `["A", "B", "B"]` and observed is `["A", "B", "C"]`. There is nothing to say about A: both counts are one. B appears twice in the manifest and once in the recorder, so it produces `("B", 2, 1)`. C occurs only in observed, so it produces `("C", 0, 1)`. Notice why output that says only “different” is weaker for diagnostics.

Converting both inputs to sets would catch missing C in one direction but lose B’s count. A nested loop that calls `list.count` repeatedly can calculate the right answer but rescans the same records. First construct two frequency maps. Then visit every relevant key, and sort only the mismatch keys if deterministic output is required.

Save as `01_execution_deltas.py`.

```python
from collections import Counter

def execution_deltas(expected, observed):
    wanted = Counter(expected)
    seen = Counter(observed)
    all_ids = wanted.keys() | seen.keys()
    changed = [case_id for case_id in all_ids if wanted[case_id] != seen[case_id]]
    return [(case_id, wanted[case_id], seen[case_id]) for case_id in sorted(changed)]

expected = ["A", "B", "B"]
observed = ["A", "B", "C"]
assert execution_deltas(expected, observed) == [("B", 2, 1), ("C", 0, 1)]
assert expected == ["A", "B", "B"] and observed == ["A", "B", "C"]
assert execution_deltas(["X", "X"], ["X"]) == [("X", 2, 1)]
assert execution_deltas(["X", "X"], ["X", "X"]) == []
assert execution_deltas([], []) == []
print(execution_deltas(expected, observed))
print("multiplicity and empty input checked")
```

Run `python 01_execution_deltas.py`. Expected:

```text
[('B', 2, 1), ('C', 0, 1)]
multiplicity and empty input checked
```

### Understand each line

- Each counter is built independently. Mixing both lists before counting loses the ability to compare the sources.
- The union includes expected-only and observed-only IDs. Iterating just the first dictionary would silently drop C.
- `Counter` supplies zero for an absent key, so the comparison works uniformly across both populations.
- Sorting the changed IDs produces a stable diagnostic order. Equality and membership do not depend on dictionary iteration here.
- The smallest regression against a set-only shortcut is two X values versus one, not a case where the sets are different anyway.

With N total items, K distinct IDs and D changed IDs, expected time is O(N + K + D log D), and auxiliary memory is O(K) including temporary key sets. Hashing is average-case for these ordinary inputs.

A streaming variant still needs a map of tracked IDs unless stronger constraints make a smaller representation possible. If the interviewer changes required output ordering to arrival order, clarify **which** arrival list supplies it rather than preserving accidental dictionary order.

## 4. Coached warm-up B: reconcile declared checks without counting duplicates as success

**Prompt:** Given an expected list of unique IDs and record dictionaries, return expected IDs with exactly one recorded result equal to pass. Preserve expected list order. An unexpected record is outside this function's output scope; a repeated expected ID is deliberately unverified, even if both outcomes report pass.

The task asks for **qualified case IDs**, not every pass row. Start by grouping outcomes keyed by case ID. For each expected case, compare the collected outcomes to a single allowed sequence. A learner might simply filter `status == "pass"`. That would blindly accept two distinct recorder rows asserting passed for one case, and would ignore whether the case was expected.

Save as `02_verified_cases.py`.

```python
from collections import defaultdict

def verified_cases(expected_ids, records):
    statuses = defaultdict(list)
    for row in records:
        statuses[row["case_id"]].append(row["status"])
    return [case_id for case_id in expected_ids if statuses.get(case_id) == ["pass"]]

records = [
    {"case_id": "R2", "status": "pass"},
    {"case_id": "R1", "status": "pass"},
    {"case_id": "R2", "status": "pass"},
    {"case_id": "other", "status": "pass"},
]
assert verified_cases(["R1", "R2", "R3"], records) == ["R1"]
assert verified_cases(["R2", "R1"], records[:2]) == ["R2", "R1"]
assert verified_cases(["R3"], []) == []
assert verified_cases(["R2"], [{"case_id": "R2", "status": "fail"}]) == []
print("verified:", verified_cases(["R1", "R2", "R3"], records))
```

Run `python 02_verified_cases.py`. Expected:

```text
verified: ['R1']
```

### Trace the decision

| Case | Evidence collected | Result |
|---|---|---|
| R1 | one pass | qualifies |
| R2 | two passes | not verified by this contract |
| R3 | no observation | not verified |
| other | one pass, but outside manifest | excluded from this helper's output |

The test does not prove missing cases were never executed; it means they cannot be verified from supplied records. In an actual release report, also retain missed, duplicated and unexpected cases as separate evidence. This function produces a narrow list, not a release decision.

### Guided changes

- **Use less memory.** If only “exactly one pass” matters, an outcome count plus the first status per ID is sufficient. Retain lists when incident diagnosis needs the individual ordered observations.
- **Protect the original inputs.** Sorting `expected_ids` in place or deleting a recorder row changes the caller's objects. These examples derive new structures and keep inputs stable.
- **Make a passing control.** Include `["R2", "R1"]` against one pass each so a program that returns only R1 cannot pass just one fixture.

## Quick revision sheet

| Idea | Remember |
|---|---|
| Contract first | Order, duplicates, types, no match, mutation |
| Counter | Match multiplicity, not just membership |
| Group by identity | One case can have several observations |
| Sequence | Recency only when the contract says so |
| Discriminating test | Find an input that separates right from plausible wrong |
| Release evidence | An algorithm's output is only one component |

[Open the timed mock and quiz](Practice.md#lesson-1)

[Previous](../13_CICD_&_Leadership/4_Mentoring_and_Quality_Leadership.md) · [Day 14 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Quality_System_Design_Mock.md)
