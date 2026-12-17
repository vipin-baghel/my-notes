# Day 14 -- Mock Interviews for SDET 3 / GenAI Quality Engineer

## Lesson 3: GenAI Quality Scenario Mock

### Learning objectives

By the end of this lesson, you should be able to:

- Answer “How do you know the agent really executed these tests?” with independent evidence.
- Reconcile execution claims against a planned manifest without mixing row counts, case counts and verification.
- Separate an app regression from missing telemetry, stale retrieval or judge drift.
- Propose a defensible release decision, review priorities and evidence required to change your mind.
- Deliver a concise senior-level interview answer, then attempt a separate unseen case.

**Prerequisites:** Day 7 evaluation dimensions, Day 9 tool and execution evidence, Day 11 experiment comparison, and basic Python.  
**Setup:** Python 3.10+ or a paper notebook; no live agent, account, vendor project or external system. All records are fictional. Spend about 40 minutes on coaching and warm-up, then 30 minutes under timed mock conditions. Do not look for a worked answer to the timed scenario; it is deliberately unsolved.

------------------------------------------------------------------------

## 1. Coaching: name what you know before naming the conclusion

An interviewer says: “The AI tool tested our app and it says 100 passed. Would you read all 100 transcripts?” An inexperienced answer is “Trust the dashboard” or “Check every message.” A senior answer designs **evidence at scale** first, then uses human time where uncertainty or impact is highest.

Ask what counts as a test case, what evidence shows an attempt, what proves a terminal result, and what independently proves the expected behavior. For a read-only action in a synthetic store, confirm the actual requested order and recorded output against controlled facts. A visible call proposal is not a finished call. A lookup of the wrong order can return a status matching the expected one by accident; the answer is still wrong for that request.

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

------------------------------------------------------------------------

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

Two verified passes out of six planned is a **verified-pass coverage measure**. It doesn't imply four product failures. Of the other four, one is a verified functional failure, two lack evidence, and one is ambiguous. Missing evidence does not prove no test ran; it limits the conclusion you can draw. Hold the affected release until the wrong-order invariant is fixed and required evidence is verified. A larger “pass” count from repeated rows would not change that.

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

A production-grade version should validate expected and observed IDs, require one authorized run/build and exact case/attempt, find duplicate recorder keys before indexing, and verify that outcome events truly mean completion. It would consider retry alternatives under a documented policy and report all issue flags as well as a terminal category. Here duplicate reports are deliberately classified before other checks. That avoids reasoning from whichever duplicate happened to look green, but does not prove either attempt failed.

**Pause and predict:** Could the verified evidence for T5 be reused for T6 if they had the same expected answer? No. Same result does not mean same execution. Join on the planned test identity and attempt within the intended run.

------------------------------------------------------------------------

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

A response can faithfully repeat an obsolete policy. It can be relevant but hallucinate a fee. It can have the right label and wrong input. Keep each dimension because it points to a different fix. Repeat matched cases under controlled configurations rather than changing model, retrieval index and judge simultaneously. Where practical, audit representative slices and high-impact exceptions; a manually inspected subset cannot certify every ordinary case.

### Guided rehearsal questions

1. **Only the narrator says all six passed.** What data would make a result verifiable? **Coaching:** tie case and attempt to a trusted execution event and independent expected outcome for the same inputs.
2. **A human disagrees with a high judge score.** **Coaching:** find the exact disputed claim, the applicable evidence, and rubric anchor. A confirmed identity issue belongs to deterministic checking, not style grading.
3. **A recorder was late for T3.** **Coaching:** note the bounded observation window and what is still missing. A later verified observation can change the verdict, but do not declare success before it arrives.


------------------------------------------------------------------------

## 4. Unseen timed mock: the “100 passed” release claim

**Set a 30-minute timer. Do not reuse the warm-up counts.** You're the SDET reviewer for a fictional advisory-only returns assistant. The nightly report claims all 100 planned tests passed. A separate recorder has execution evidence for 95 distinct expected case IDs. Ingestion warns that four IDs occur repeatedly. Twelve **claimed-pass records** lack usable tool evidence, but a dashboard only shows a count, not the attempt-to-case mapping. The issue categories may overlap. A language-quality score is above its threshold. The run includes final-sale and wrong-order checks which are designated must-pass, but the dashboards don't show complete critical-case evidence. No contextual customer data is available for sharing.

A reviewer also points out one new answer saying “45 days.” The transcript shows the generator received an excerpt that says 45, but the approved synthetic policy v1 says 30. Management asks whether to adjust the judge's threshold and release now.

### What to deliver under interview conditions

1. **Facts versus inferences:** State what the counts establish at their stated grain, and what you cannot infer. Explain which identifiers you need before calculating a unique impacted count. Say whether a recorder event proves a product pass.
2. **Audit design:** Give a one-page pseudocode plan or working synthetic implementation. Use the planned manifest, run/build, case and attempt IDs, effective arguments, final observation and independent business check. Decide how to treat conflicting/retried attempts and missing evidence without changing the facts.
3. **Review triage:** Name what you automate across all 100, which cases humans check first, and how you choose a sample of ordinary passes. Give one observation that would let you reclassify an unresolved case.
4. **Decision and diagnosis:** Make an explicit release recommendation with reasons and exit criteria. For the 45-day answer, distinguish faithfulness to retrieved context from approved-policy correctness and say which evidence you would compare before touching the judge.

### Starter template

```python
def validate_manifest(manifest, run_metadata):
    # TODO: verify exact planned IDs and identify the declared critical slice.
    raise NotImplementedError


def join_verified_evidence(manifest, report_rows, recorder_rows):
    # TODO: normalize row/attempt grain and join to the correct case and run.
    # TODO: keep unknowns, duplicate attempts, and mismatched arguments visible.
    raise NotImplementedError


def release_disposition(result, declared_gates):
    # TODO: separate required coverage, functional evidence, and quality scores.
    raise NotImplementedError


# TODO: build your own miniature overlapping test fixture; preserve raw counts.
```

### Acceptance and scoring

| Area | Points | What your reviewer looks for |
|---|---:|---|
| Inference discipline | 25 | No invented unique impacted total; explicitly separate observed, unknown and verified |
| Reconciliation design | 30 | Correct keys, terminal evidence, retry policy, independent outcome and hard invariants |
| Model/retrieval/judge diagnosis | 20 | Traceable first divergence and a controlled follow-up, not tuning away the problem |
| Release decision | 15 | Defensible scope, objective hold/clear conditions, no grading by score alone |
| Communication | 10 | Short, clear explanation and meaningful review priorities |

Pass at **80/100 or higher**. Unsupported “all passed,” assumed absence from missing telemetry, or adding overlapping issue counts as unique IDs are blocking mistakes. No model answer is supplied for the timed scenario. Judge your submission against this rubric only after time expires.

------------------------------------------------------------------------

## 5. Interview assessment

These diagnostic quiz questions are for review after the timed round, not hints to use during it.

### Multiple-choice questions

**Q1. A recorder shows the correct order was requested. What else is needed for a verified pass?**  
A. The dashboard's green color. B. Correlated outcome and independent expected behavior. C. Any reply. D. No further evidence.

**Q2. Four duplicate IDs and twelve problematic pass rows appear in summaries. How many unique IDs are affected?**  
A. 16. B. 12. C. Unknown without normalized IDs and overlap. D. Always 4.

**Q3. A required case has no usable observation at report time. What do you call it?**  
A. Incomplete or unknown. B. Proven failure to execute. C. Passed. D. Removed from the plan.

**Q4. Which review plan scales responsibly?**  
A. Read only passing prose. B. Manually reread all transcripts and skip automation. C. Trust all high judge scores. D. Reconcile all IDs automatically, inspect critical/ambiguous cases and sample ordinary passes.

**Q5. The model faithfully repeats a stale supplied policy. What happened?**  
A. Its answer is necessarily correct. B. Faithfulness may pass while approved-source correctness fails. C. Every tool must have failed. D. The release score resolves the version conflict.

**Q6. Comparing two judges fairly requires:**  
A. Two unrelated datasets. B. Keeping only the higher score. C. The same saved outputs and independent reviewed labels. D. Ignoring known disagreements.

### Answer key

1. **B.** A call's inputs alone do not tell you if it completed correctly.
2. **C.** The categories have different grains and may overlap.
3. **A.** Absence of telemetry is a limitation, not evidence of an execution result.
4. **D.** Automated hard checks cover the population while reviewers focus on risk and uncertain semantics.
5. **B.** “Agrees with supplied text” and “correct under today's approved policy” are distinct.
6. **C.** A fixed set of outputs controls target behavior while testing graders.

### Conceptual interview questions

1. Give a 90-second answer to an interviewer who asks why you would not manually re-run all 100 tests. Include your audit key, a critical invariant, and your review plan.
2. Explain how a false success statement could pass a reference-based LLM judge if the test never independently inspected the backing state.
3. You can verify the prompt changed, but not whether index content or judge settings changed. How would you isolate causes before accepting a release comparison?

------------------------------------------------------------------------

## 6. Lesson 3 pass criteria and quick revision

- [ ] Complete the unseen mock in 30 minutes and score at least **80/100** with no blocking inference mistake.
- [ ] Submit a fact table, reconciliation logic, review plan and evidence-based release recommendation.
- [ ] Keep coverage, independently verified outcome, semantic quality and release gate separate.
- [ ] Score **5/6** or higher on the quiz and answer the three conceptual questions.
- [ ] Explain what is still unknown and what would let you classify it.

| Concept | Remember |
|---|---|
| Manifest | Planned population and declared required cases |
| Correlation | Case, run and attempt must describe the same work |
| Evidence grain | Rows, executions and unique IDs are not interchangeable |
| Unknown | Not enough independent evidence yet |
| Groundedness vs faithfulness | Approved authority differs from retrieved text |
| Human review | Prioritize critical, ambiguous and sampled ordinary cases |
| Release gate | Require declared outcomes; score alone isn't clearance |

**End of Lesson 3 -- GenAI Quality Scenario Mock.**

