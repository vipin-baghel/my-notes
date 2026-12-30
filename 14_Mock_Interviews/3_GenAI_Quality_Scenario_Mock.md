# 3. GenAI quality scenario mock

[Previous](2_Quality_System_Design_Mock.md) · [Day 14 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Managerial_Interview_Mock.md)

## How do you challenge a green dashboard without reading every transcript?

Start by defining what one passing test means. A dashboard may count rows, attempts or distinct cases. Before reviewing wording, compare the intended case IDs with recorded executions and verifiable outcomes.

| Interview situation | How to respond |
|---|---|
| Six tests were planned. Six rows arrived. | Check the IDs. One duplicate can conceal a missing test. |
| One case appears in both a timeout report and a retry report. | Keep both events, then apply the retry rule to the case once. |
| The evaluator passed a claim about an action | Compare it with the independent operation record. Review any disagreement. |

**Try it yourself**

Two cases have citation problems and three have incomplete answers. How many unique cases are affected?

**Check your reasoning**

If both counts refer to the same population of cases, between three and five may be affected. You need the IDs to determine the overlap. If one count refers to attempts, first convert both to a common unit.

### A sample interview answer

> I would reconcile all scheduled IDs, attempts and required outcomes automatically. I would review critical failures and disagreements, then sample ordinary cases across risk groups. I would report verified passes, known failures and missing evidence separately.

---

## Coached practice

The warm-up uses six cases. Work it out on paper, then run the scripts. Start the separate 30-minute mock with fresh counts.

**Prerequisites:** Day 7 evaluation dimensions, Day 9 tool and execution evidence, Day 11 experiment comparison, and basic Python.

**Setup:** Python 3.10+ or a paper notebook; no live agent, account, vendor project or external system. All records are fictional. Spend about 40 minutes on coaching and warm-up, then 30 minutes under timed mock conditions. Do not look for a worked answer to the timed scenario; it is deliberately unsolved.

## 1. Coaching: name what you know before naming the conclusion

An interviewer says: “The AI tool tested our app and it says 100 passed. Would you read all 100 transcripts?” An inexperienced answer is “Trust the dashboard” or “Check every message.” A senior answer designs **evidence at scale** first, then uses human time where uncertainty or impact is highest.

Ask what counts as a test case, what evidence shows an attempt, what proves a terminal result, and what independently proves the expected behavior. For a read-only action in a synthetic store, confirm the actual requested order and recorded output against controlled facts.

A visible call proposal is not a finished call. A lookup of the wrong order can return a status matching the expected one by accident; the answer is still wrong for that request.

| Layer | Evidence question | Common wrong inference |
|---|---|---|
| Planned coverage | Which test IDs were intended, and what build/fixture applied? | Number of green report rows equals unique planned tests |
| Execution | Is there an independently correlated attempt and terminal observation? | Tool requested means tool succeeded |
| Business truth | Do effective arguments and verified outcome match the expected case? | Correct final label proves the correct order was used |
| Answer quality | Are claims grounded in applicable sources, relevant and appropriately limited? | A high semantic score proves coverage or side effects |
| Release gate | Are all required invariant checks and completeness rules met? | One favorable mean excuses a critical failure |

### A useful opening in the interview

“I would reconcile all expected case IDs automatically against independently captured execution evidence and expected outcomes. Then I'd review every critical failure, ambiguity and evidence gap, plus a representative sample of ordinary passes. I would separately report coverage, behavior and answer quality, and hold any release with a blocked must-pass gate.”

This is an opening, not the whole answer. Follow it with a join key, a concrete unknown outcome, and the observation that would let you classify it. Avoid promising to inspect every transcript manually or saying “I'd run more QA” without naming a condition.

## 2. Warm-up: six cases, carefully reconciled

The frozen fixture has six expected synthetic returns tests, T1–T6. T1 and T5 have exactly one valid terminal claim and independently verified outcomes. T2 reports the expected status but the adapter requested the wrong order. T3 and T6 lack correlated execution evidence. T4 has both pass and fail reports, but there is no trustworthy attempt mapping to select a terminal record.

| Case | Report | Independent observation | Warm-up verdict |
|---|---|---|---|
| T1 | Pass | Correct order and correct status | Verified pass |
| T2 | Pass | Wrong order; status happens to match | Verified fail |
| T3 | Pass | No correlated execution evidence | Missing evidence |
| T4 | Pass and fail | One observation but retry mapping ambiguous | Ambiguous reporting |
| T5 | Pass | Correct order and correct status | Verified pass |
| T6 | Pass | No correlated execution evidence | Missing evidence |

Two verified passes out of six planned is a **verified-pass coverage measure**. It doesn't imply four product failures. Of the other four, one is a verified functional failure, two lack evidence, and one is ambiguous.

Missing evidence does not prove no test ran; it limits the conclusion you can draw. Hold the affected release until the wrong-order invariant is fixed and required evidence is verified. A larger “pass” count from repeated rows would not change that.

### First local rehearsal: deterministic reconciliation

Save as `mock_01_warmup_audit.py`. The toy checker treats duplicate report rows as ambiguous. Mimic a real retry policy only if you have a documented terminal attempt identifier. Independent observations here are fixed fixture booleans meaning “identity and expected outcome both verified,” not outputs supplied by the candidate.

```python
from collections import Counter

def reconcile(planned, report, evidence):
    report_counts = Counter(row["id"] for row in report)
    observations = {(row["id"], row["attempt"]): row["verified"]
                    for row in evidence}
    verdicts = {}
    for case in planned:
        if report_counts[case] > 1:
            verdicts[case] = "ambiguous_reporting"
            continue
        rows = [row for row in report if row["id"] == case]
        if not rows:
            verdicts[case] = "missing_report"
            continue
        row = rows[0]
        key = case, row["attempt"]
        if key not in observations:
            verdicts[case] = "missing_evidence"
        else:
            verdicts[case] = "verified_pass" if (
                row["claimed"] == "pass" and observations[key]
            ) else "verified_fail"
    return verdicts

planned = ["T1", "T2", "T3", "T4", "T5", "T6"]
report = [{"id": case, "attempt": "a1", "claimed": "pass"} for case in planned]
report.append({"id": "T4", "attempt": "a2", "claimed": "fail"})
evidence = [
    {"id": "T1", "attempt": "a1", "verified": True},
    {"id": "T2", "attempt": "a1", "verified": False},
    {"id": "T4", "attempt": "a1", "verified": True},
    {"id": "T5", "attempt": "a1", "verified": True},
]
verdicts = reconcile(planned, report, evidence)
for case, status in verdicts.items():
    print(f"{case}: {status}")
print(f"Verified passes: {Counter(verdicts.values())['verified_pass']}/{len(planned)}")
```

Run `python mock_01_warmup_audit.py`.

```text
T1: verified_pass
T2: verified_fail
T3: missing_evidence
T4: ambiguous_reporting
T5: verified_pass
T6: missing_evidence
Verified passes: 2/6
```

### Understand what the checker omits

For a fuller implementation, check the build and run IDs first. Validate the case and attempt IDs, look for duplicate records before indexing and verify that the final event actually means completion.

The example flags duplicates first because picking either row could hide a failure. A duplicate alone cannot tell you whether the operation failed. Apply the retry policy and preserve every finding alongside the final category.

**Pause and predict:** Could the verified evidence for T5 be reused for T6 if they had the same expected answer? No. Same result does not mean same execution. Join on the planned test identity and attempt within the intended run.

## 3. Warm-up: overlap and denominator traps

Issue categories are useful for investigation but overlapping. If two sets share one ID, counting each category then adding produces double-counting. Worse, an ingestion warning may refer to a **row** and a coverage warning to a **case**. You cannot union them until you normalize them to the same grain.

Save as `mock_02_overlap.py`.

```python
missing = {"A", "C"}
duplicate = {"C", "D"}
contradictory = {"D"}
all_flags = missing | duplicate | contradictory

print("Flag counts:", len(missing), len(duplicate), len(contradictory))
print("Unique impacted IDs:", sorted(all_flags))
print("Cases with overlapping flags:", sorted(
    (missing & duplicate) | (missing & contradictory) | (duplicate & contradictory)
))
```

Run `python mock_02_overlap.py`.

```text
Flag counts: 2 2 1
Unique impacted IDs: ['A', 'C', 'D']
Cases with overlapping flags: ['C', 'D']
```

Only when you have the actual IDs can you compute this union. In an interview, if the prompt gives only summary counts, state that unique impact is unknown. Ask for row/attempt IDs and report the confirmed information instead of inventing a single total.

### Diagnose before touching the evaluator

| Symptom | First controlled comparison |
|---|---|
| Retrieved passage is obsolete | Compare pinned policy version, actual retrieved passage and applicable rule |
| Correct context; candidate adds unsupported detail | Freeze input and retrieved context, compare prompt/model versions and output claims |
| Same answer; different judge score | Compare both judges on frozen outputs and independently labeled cases |
| Correct answer, wrong effective order argument | Treat identity as a hard deterministic failure regardless of semantic score |
| No trace after timeout | Check observation deadline and collection integrity; don't equate evidence absence with non-execution |

A response can faithfully repeat an obsolete policy. It can be relevant but hallucinate a fee. It can have the right label and wrong input. Keep each dimension because it points to a different fix.

Repeat matched cases under controlled configurations rather than changing model, retrieval index and judge simultaneously. Where practical, audit representative slices and high-impact exceptions; a manually inspected subset cannot certify every ordinary case.

### Guided rehearsal questions

1. **Only the narrator says all six passed.** What data would make a result verifiable? **Coaching:** tie case and attempt to a trusted execution event and independent expected outcome for the same inputs.
2. **A human disagrees with a high judge score.** **Coaching:** find the exact disputed claim, the applicable evidence, and rubric anchor. A confirmed identity issue belongs to deterministic checking, not style grading.
3. **A recorder was late for T3.** **Coaching:** note the bounded observation window and what is still missing. A later verified observation can change the verdict, but do not declare success before it arrives.

[Open the timed mock and quiz](Practice.md#lesson-3)

[Previous](2_Quality_System_Design_Mock.md) · [Day 14 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Managerial_Interview_Mock.md)
