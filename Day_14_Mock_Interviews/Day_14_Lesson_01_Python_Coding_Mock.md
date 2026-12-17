# Day 14 -- SDET 3 / GenAI Quality Engineer Mock Interviews

## Lesson 1: Python Coding Mock

### Learning objectives

By the end of this lesson, you should be able to:

- Clarify a coding contract before writing a loop.
- Trace a dictionary or set across a realistic automation example.
- Choose tests that expose a plausible but wrong implementation.
- Explain time and space use without overclaiming hash-table guarantees.
- Present a runnable solution under time pressure, then handle one change request.
- Score your own evidence rather than deciding that a correct-looking result is enough.

**Prerequisites:** Day 1 functions, collections, exceptions, and coding problems.  
**Setup:** Python 3.10+ and an empty folder. Everything is synthetic, local and standard-library only. Two coached examples are fully worked; the blind mock and its starter intentionally omit the solution.

------------------------------------------------------------------------

## 1. How to use this mock

A strong coding interview is a conversation about **correct behavior**, not a sprint to write the shortest function. A recruiter or engineer can see a result and still not know whether you handled duplicates, input order or missing data. Make those decisions observable. In a QA-oriented coding round, the way you test your own code is often as useful as the final algorithm.

| Phase | Time | Output |
|---|---:|---|
| Learn the contract-first approach | 10 min | A list of assumptions and two key test ideas |
| Work through the examples | 20 min | Exact output and one explained wrong shortcut |
| Blind mock | 30 min | Code, tests, complexity, change-request answer |
| Review with rubric | 15 min | Score, strongest evidence and biggest gap |
| Targeted redo | 10 min | A corrected explanation or regression test |

Use the same rhythm for an interview discussion about experience: say what you personally built, verified, or investigated, then describe the evidence. If you refer to Python or Robot Framework utilities, API validation, or agent QA, only claim what you can explain accurately. The examples here illustrate patterns, not achievements you should present as past work.

------------------------------------------------------------------------

## 2. Read the contract in four passes

1. **Shape.** “What type enters, and what type should come out?” Ask whether order, indexes, and identity are meaningful. A dictionary keyed by execution ID is not equivalent to a list ordered by arrival.
2. **Domain.** “Are duplicates allowed? What makes two items the same?” Ask whether a retry shares a case ID and how its attempt is distinguished. Make assumptions explicit rather than inventing rules for malformed inputs.
3. **Empty and missing.** “What does an empty input or no match mean?” The helper may return an empty report for empty inputs. The release workflow may reject an empty required manifest. Those contracts sit at different levels.
4. **Evidence.** “Which example would make a plausible shortcut fail?” Test a repeated value, reordered events or missing results, not just an empty list and one clean example.

Start by paraphrasing the prompt aloud: “I will preserve multiplicity and make output deterministic. The caller guarantees strings, so I won't silently redefine invalid values.” If you can't fit all refinements within a time box, keep the required contract correct and explain which extension you would defer. Never claim an unrun example passed.

------------------------------------------------------------------------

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

With N total items, K distinct IDs and D changed IDs, expected time is O(N + K + D log D), and auxiliary memory is O(K) including temporary key sets. Hashing is average-case for these ordinary inputs. A streaming variant still needs a map of tracked IDs unless stronger constraints make a smaller representation possible. If the interviewer changes required output ordering to arrival order, clarify **which** arrival list supplies it rather than preserving accidental dictionary order.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 5. Blind coding mock: choose the latest terminal outcome

Set a **30-minute timer**. A case runner records events as `(case_id, sequence, status)` tuples. Sequence numbers are integers and unique within each case in the original prompt. Arrival order is arbitrary. Terminal values are `pass`, `fail` and `blocked`. Ignore other statuses. Return a new dictionary of case ID to its latest terminal status, defined by highest sequence. Omit cases without any terminal event. Return an empty dictionary for an empty input. Do not mutate the caller's input. No ordering of output keys is required.

**Public example:** `[("A",2,"fail"),("A",1,"pass"),("B",1,"running"),("C",4,"blocked")]` becomes `{"A":"fail","C":"blocked"}`.

### Starter template

```python
def latest_terminal_status(events):
    # TODO: honor the terminal outcome and sequence rules.
    # TODO: return a new dictionary without changing events.
    raise NotImplementedError


# TODO: write a public example and small tests for each acceptance category.
```

### Acceptance evidence

- Empty input returns `{}`; one nonterminal-only case is omitted.
- An earlier terminal arrival must not replace a later one merely because its row appears last.
- A higher-sequence running event must not hide a lower-sequence terminal result.
- Two different case IDs can share the same sequence number; neither should be discarded.
- A three-event case containing both terminal and nonterminal states must reflect the latest terminal, not the last list element.
- Verify the input list and its immutable tuple records are unchanged.
- State expected time/space and walk one case by hand.

### Follow-up change request

The upstream source starts sending duplicate sequence values within one case, sometimes with conflicting terminal statuses. Discuss how to detect ambiguity, what policy the product owner should choose, what diagnostics to produce, and how to test it. Don't silently invent a precedence such as “fail always beats pass” without a contract. You don't have to implement the follow-up unless your original solution and tests are complete.

------------------------------------------------------------------------

### Self-review before looking elsewhere

Draw a three-column trace labelled input row, state before, and state after. Use a case with two terminals and a nonterminal. Choose the order so a weak implementation could look correct on the public example but fail your own trace. If your expected result changes when you reverse the input, reread the requirement: sequence defines when an event happened, while list position describes when you received it. Note one assumption you would confirm with an interviewer before accepting data from a real recorder, such as whether sequences are scoped by case, attempt or run.

If you run out of time, demonstrate one passing discriminating case and say what remains unverified. A precise description of missing evidence is better than “it should work for everything.” During the redo, change only the failing assumption or assertion first, then rerun the existing controls. Keep the original input that explained the error in your regression notes.

## 6. Interview assessment

### Multiple-choice questions

**Q1. Why shouldn't you compare only sets for repeated execution IDs?**  
A. Sets sort all IDs  B. Sets drop multiplicity  C. Sets keep objects in pairs  D. Sets cannot contain strings

**Q2. What is wrong with an expected manifest derived from the observed recorder?**  
A. It is circular evidence  B. It uses too little memory  C. It sorts records  D. It is always slower

**Q3. Which test disproves “last input row wins”?**  
A. Empty input  B. One terminal only  C. Older terminal arriving after newer terminal  D. Alphabetically sorted IDs only

**Q4. Equal sequence values across two different cases are:**  
A. Always malformed  B. A required reason to drop both  C. A signal the code must sort  D. Valid under the per-case uniqueness rule

**Q5. Is empty helper output always a green release?**  
A. Yes  B. No, the outer release contract may require evidence and coverage  C. Yes, if Python compiled  D. Yes, when tests used fixtures

**Q6. What is the best blind-mock follow-up for conflicting duplicate sequences?**  
A. Ignore whichever arrives first  B. Always let pass win  C. State the ambiguity and request a rule  D. Delete earlier fixtures

### Answer key

1. **B.** One and two occurrences both become one set member.
2. **A.** The observer could omit a case and also omit it from the expected population.
3. **C.** This directly distinguishes arrival order from sequence order.
4. **D.** Uniqueness applies within a single case, not across the whole event list.
5. **B.** The higher-level decision must check required data and evidence.
6. **C.** A tie rule is a business contract, not a guess.

### Conceptual interview questions

1. Explain the execution-delta algorithm and its cost for many records but few mismatching keys. Show what changes if sorted output is unnecessary.
2. Explain how you would convert this helper into an independently validated automation report without tying the expected manifest to the recorder.
3. Walk through your own blind solution on out-of-order inputs, then explain how two conflicting outcomes with the same sequence would be reported.

------------------------------------------------------------------------

## 7. Pass criteria and score

| Dimension | Points |
|---|---:|
| Correct contract, assumptions and no mutation | 20 |
| Working blind code with correct latest terminal behavior | 35 |
| Discriminating tests and public trace | 25 |
| Clear complexity and reasoning | 15 |
| Change-request discussion | 5 |

- [ ] Score **80/100** or higher, with no out-of-order false pass.
- [ ] Run the blind example and all acceptance categories.
- [ ] Score at least **5/6** on the quiz.
- [ ] Answer the three conceptual questions and add one regression from feedback.

## Quick revision sheet

| Idea | Remember |
|---|---|
| Contract first | Order, duplicates, types, no match, mutation |
| Counter | Match multiplicity, not just membership |
| Group by identity | One case can have several observations |
| Sequence | Recency only when the contract says so |
| Discriminating test | Find an input that separates right from plausible wrong |
| Release evidence | An algorithm's output is only one component |

**End of Lesson 1 -- Python Coding Mock.**

