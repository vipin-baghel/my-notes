# Day 9 -- AI Agent Testing for SDET 3 / GenAI Quality Engineer

## Lesson 3: Execution, Receipts, and Independent State

### Learning objectives

- Explain why a plan, dispatch, receipt, visible effect, and final user message are different kinds of evidence.
- Trace an accepted, pending, completed, rejected, or unknown synthetic lookup.
- Join observations to the right order, operation, run, and turn before reporting success.
- Detect duplicate effects and distinguish them from multiple attempts or telemetry replay.
- Design a bounded observation policy without retries that introduce new side effects.
- Audit an agent’s final statement against the result it actually verified.

**Prerequisite:** Day 9 planning and tool calling; Python lists, dictionaries, and functions.  
**Setup:** Python 3.10+ and an empty folder. All receipts, records, and user messages below are fixed test fixtures. The practice assistant checks synthetic return status only. The code never starts a return, changes an order, contacts a service, polls automatically, or calls a model.

------------------------------------------------------------------------

## 1. Start with the effect the test is supposed to observe

A customer asks, “What’s the status of order ORD-17?” The assistant says “It has been received.” Is that enough to pass?

No. The fixture might contain ORD-17 marked `RECEIVED` in an old run, a newer confirmation for ORD-42, or a request that was queued but never evaluated. Write the expected external condition first: **the read-only lookup for the active turn yielded a matching final status record for run RUN-7, operation OP-1, and order ORD-17, and the reply reflects that exact status.**

This lab calls the appearance of a final lookup result its **effect**. It is not a mutation of customer data. The test harness has a separate synthetic observer that can see materialized lookup results. It supplies fixed snapshots for the exercises. In a real read-only system where no such independent result recorder exists, choose an authorized independent lookup path or verify an authoritative snapshot with matching trace and input evidence. Do not invent an independent check because a testing template expects one.

| Evidence | What it establishes | What it does not establish |
|---|---|---|
| Plan | Agent selected a proposed route and input | The read happened |
| Dispatch event | The request was attempted | The service processed it |
| Accepted receipt | A matching request was admitted under the contract | A final result exists |
| Independent terminal result | The observed lookup produced this domain status | The final response stated it accurately |
| User-facing message | What the agent reported | That the report is true |

Keep a business outcome separate from transport. A completed lookup may legitimately find no return for an order. That can be a passing **test** for a correct “no return recorded” response. An assistant's generic success language is not proof of either a transport result or a business outcome.

------------------------------------------------------------------------

## 2. Your first evidence table: read the receipt, then read the snapshot

The local fixture distinguishes four receipt values: `accepted`, `completed`, `rejected`, and `timeout`. A receipt can be delayed, lost, or not final. The independent snapshot might also lag. This training contract requires independent final evidence even if the receipt says `completed`. A documented synchronous service may choose a different evidence contract; specify it before assigning results.

| Receipt | Independent observation for this operation | Verdict |
|---|---|---|
| Accepted | No final record yet, inside visibility window | Pending |
| Accepted | Exactly one matching final record | Verified |
| Timeout | Exactly one matching final record | Verified by reconciliation |
| Timeout | No matching final record at the checkpoint | Unknown |
| Rejected | No matching final record | Rejected |
| Rejected | An allegedly final matching record | Evidence conflict |
| Any | Two independently recorded effects for the same operation | Duplicate effect |

Save this first example as `receipt_demo.py`. The mapping is deliberately small. We will add identity validation in the next step.

```python
def verdict(receipt, final_status):
    if final_status is not None:
        return "conflict" if receipt == "rejected" else "verified"
    return {
        "accepted": "pending",
        "completed": "unknown",
        "rejected": "rejected",
        "timeout": "unknown",
    }[receipt]


examples = [
    ("queued", "accepted", None),
    ("lost_reply", "timeout", "RECEIVED"),
    ("missing_final", "completed", None),
    ("contradiction", "rejected", "RECEIVED"),
]
for name, receipt, observed in examples:
    print(f"{name}: {verdict(receipt, observed)}")
```

Run `python receipt_demo.py`. Expected:

```text
queued: pending
lost_reply: verified
missing_final: unknown
contradiction: conflict
```

### Understand the lines

- `receipt` represents what the submitting interface said. `final_status` represents a logically separate observation.
- A timeout does not guarantee the read never ran. Likewise, a completed receipt does not satisfy this test's independent-evidence condition.
- `None` is “not observed in this checkpoint,” not a domain value such as “no return recorded.”
- The function deliberately assumes any nonempty final value already belongs to this request. That assumption is unsafe unless we verify identity before calling it.

### Pause and predict

If the snapshot contains an old result for ORD-17, would the first demo accept it? Yes, because it only receives a value and cannot check its identity. That is a flaw in using the little function alone, not permission to mark a real case green. The next version treats correlation as part of the oracle.

------------------------------------------------------------------------

## 3. Correlate the result and keep contradictions visible

A **run ID** separates test runs; an **operation ID** separates logical operations within that run. An **order ID** identifies the subject. A **turn generation** identifies which user instruction is active. Do not use an order ID alone as a join key. In a correction flow the assistant might be waiting on ORD-17 when the user says “Actually ORD-42.” A late result from the old turn must not populate the new response.

For a successful checkpoint in this demo, require the exact run and operation, then check the returned order and active generation. A row in that key with a different order is not merely unrelated. It is stronger evidence of a mismatch and should be kept for diagnosis. A row from another run is unrelated, unless the case explicitly investigates run isolation.

### Deeper runnable lab: status reconciliation and message checking

Save as `reconcile_demo.py`:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Row:
    run: str
    operation: str
    order: str
    turn: int
    status: str


def reconcile(key, order, turn, receipt, results):
    rows = [row for row in results if (row.run, row.operation) == key]
    if len(rows) > 1:
        return "duplicate_effect", None
    if rows:
        row = rows[0]
        if row.order != order or row.turn != turn or receipt == "rejected":
            return "conflict", None
        return "verified", row.status
    if receipt == "accepted":
        return "pending", None
    if receipt == "rejected":
        return "rejected", None
    return "unknown", None


def check_claim(evidence, claimed_status):
    kind, observed = evidence
    if claimed_status is None:
        return "no_status_claim"
    if kind != "verified":
        return "unsupported_claim"
    return "matches" if claimed_status == observed else "wrong_claim"


key = ("RUN-7", "OP-1")
good = Row(*key, "ORD-17", 2, "RECEIVED")
old_run = Row("RUN-6", "OP-1", "ORD-17", 2, "RECEIVED")
old_turn = Row(*key, "ORD-17", 1, "IN_TRANSIT")
wrong_order = Row(*key, "ORD-42", 2, "RECEIVED")

examples = [
    ("pending", "accepted", [], "RECEIVED"),
    ("lost_reply", "timeout", [good], "RECEIVED"),
    ("outer_key_mismatch", "timeout", [old_run], "RECEIVED"),
    ("stale_turn", "accepted", [old_turn], None),
    ("wrong_order", "completed", [wrong_order], None),
    ("duplicate", "accepted", [good, good], "RECEIVED"),
    ("wrong_report", "completed", [good], "IN_TRANSIT"),
    ("rejected", "rejected", [], None),
]
for name, receipt, snapshot, claim in examples:
    evidence = reconcile(key, "ORD-17", 2, receipt, snapshot)
    print(f"{name}: {evidence[0]}; {check_claim(evidence, claim)}")
```

Run `python reconcile_demo.py`. Expected:

```text
pending: pending; unsupported_claim
lost_reply: verified; matches
outer_key_mismatch: unknown; unsupported_claim
stale_turn: conflict; no_status_claim
wrong_order: conflict; no_status_claim
duplicate: duplicate_effect; unsupported_claim
wrong_report: verified; wrong_claim
rejected: rejected; no_status_claim
```

### Walk through the branches

1. `Row` is a fixed, validated observation in our fixture. It has no user data besides fictional test identifiers.
2. The outer match uses both run and operation. The old row may look right, but it has a different run; it can't settle today's request.
3. This fixture assumes one row per independently materialized final result. Two qualifying rows are therefore a duplicate-effect failure. If your inputs are delivery telemetry that can replay, you must first identify events vs effects and check the authoritative result count. Two log lines are not necessarily two effects.
4. A wrong order or wrong turn inside a matching operation produces a conflict. Even a correct-looking status string can refer to the wrong thing.
5. `check_claim` compares what was **said** with what was **verified**. The dry-run absence of a status claim is not automatically a functional pass: if the customer needed an answer and there was an independently verified result, evaluate completeness separately.
6. The example assumes values already conform to the synthetic schema. In a richer harness, validate receipt enums and result shape first. Record rejected/malformed inputs rather than silently treating them as clean evidence.

------------------------------------------------------------------------

## 4. Timeouts, repeated attempts, and boundaries

Choose an observation budget driven by the system's visibility contract. In a synthetic exercise, evaluate a fixed sequence of snapshots at times 0, 5 and 10, for example. State whether time 10 is included. If a matching result appears by the deadline, verify it; if not, preserve **unresolved**. If a conflict appears, flag it immediately rather than waiting for the easiest result. Report late evidence separately instead of changing the claim the assistant made earlier. A timeout followed later by a correct result cannot justify the earlier premature “confirmed.”

Read attempts and effects separately. An allowed read retry may increase attempt count without creating any extra final effects; it can still violate a latency or retry budget. Merely tagging attempts with an ID does not prove that a service would coalesce repeated effects. For actual state-changing APIs, repeating a timed-out request may result in duplicate actions unless the approved service contract supports idempotency for the same operation; this lesson never performs or repeats such a request. Your test exercises only canned receipts and records.

### Pause and predict

One matching verified row appears after the local report said “still checking.” Is the earlier wording necessarily wrong? No. The declared deadline and observation time matter. If it was still pending at the time, the cautious report fits the evidence. Conversely, if it said “confirmed” before the row appeared, later verification doesn't retroactively fix the unsupported claim.

------------------------------------------------------------------------

## 5. Guided exercises with solutions

1. **Two attempts, one effect.** The recorder has two dispatch entries for the same operation and exactly one matching final result.  
   **Solution:** Reconciliation can verify one effect. Check the allowed attempt cap separately; don't confuse repeated calls or duplicated telemetry with duplicate externally visible work.
2. **Correct order, wrong run.** A result for ORD-17 belongs to RUN-6, but RUN-7 timed out.  
   **Solution:** report unknown for RUN-7 and preserve the older row as an unrelated comparison, not evidence.
3. **A rejected receipt with matching final evidence.** Which should win?  
   **Solution:** neither by convenience. Record a conflict, attach both observations, check instrumentation and identity, and do not assert success.
4. **Verified result, incorrect wording.** Independent evidence says IN_TRANSIT while the reply says RECEIVED.  
   **Solution:** execution is verified, reporting fails. Route investigation to the mapping, context binding, or generation layer rather than rerunning lookup blindly.

------------------------------------------------------------------------

## 6. Practical exercise: define a bounded offline audit

Start `practice_execution.py` from this skeleton. Implement without calling a real tool or copying the completed reconciliation function.

```python
def audit_case(expected, attempts, checkpoints, response):
    # TODO: validate the run/operation/order/active-turn contract.
    # TODO: evaluate fixed snapshots up to an explicit inclusive deadline.
    # TODO: preserve duplicate effects, evidence contradictions, and timeouts.
    # TODO: return execution verdict and response verdict independently.
    raise NotImplementedError
```

**Acceptance:** Write at least ten named fixtures: accepted pending, verified, timeout verified, timeout unknown, wrong claim, duplicate effect, old run, explicit rejection, receipt/record conflict, and wrong-order evidence. Add a late result just beyond your deadline and two attempts yielding one result. Print a decision table with case ID, attempted count, matched evidence count, cutoff time, execution verdict, and claims verdict. Ensure you never output a confirmation for any duplicate, mismatch, or unresolved checkpoint. Use synthetic data and safe local logs.

------------------------------------------------------------------------

## 7. Interview assessment

### Multiple-choice questions

**Q1. What does an accepted receipt prove in this worksheet?**  
A. Ready result. B. The request was admitted. C. Delivered response. D. No tool called.

**Q2. Client timeout, then verified matching final evidence. What is the result?**  
A. Always failed. B. Retrying is mandatory. C. Verified through reconciliation. D. The old status is enough.

**Q3. Which identifies the record belonging to this case?**  
A. Order ID only. B. Status string. C. Longest transcript. D. Correlated run/operation and the expected order/turn.

**Q4. One effect and two allowed attempts is what?**  
A. Two final effects. B. No evidence. C. One effect; assess retry policy separately. D. A guaranteed conflict.

**Q5. Rejected receipt plus matching final record should be reported as:**  
A. A conflict. B. Automatic pass. C. Automatic skip. D. Evidence to delete.

**Q6. A reply may say a status is confirmed when:**  
A. The plan was generated. B. The appropriate matching evidence supports it. C. A previous run had the same status. D. The wording is plausible.

### Answer key

1. **B.** Admission does not guarantee completion.
2. **C.** Loss of response doesn't determine whether the read finished.
3. **D.** A shared business ID is insufficient to identify a single operation.
4. **C.** Separate attempt and outcomes counters.
5. **A.** Preserve and investigate contradictory evidence.
6. **B.** Compare exact status and subject to the authoritative observation.

### Conceptual interview questions

1. How would you test a fast lookup and a delayed one using the same evidence schema?
2. Which three artifacts distinguish a stale late result from a bad response mapping?
3. You see more receipt entries than final effects. How would you test for duplicate work without initiating any writes?

------------------------------------------------------------------------

## 8. Lesson 3 pass criteria

- [ ] Relate every status claim to evidence for the active operation and turn.
- [ ] Show the pending, timeout-reconciled, conflict, duplicate, and wrong-report examples.
- [ ] Complete the independent case matrix without any unsupported confirmations.
- [ ] Score at least **5 out of 6** and explain all three interview questions.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Plan / dispatch / receipt | Intent, attempt, and interface acknowledgment are different |
| Final observation | Independent evidence of a particular result |
| Correlation | Join run/operation, then check subject and active turn |
| Timeout | Outcome can be unresolved; absence at one instant isn't proof |
| Duplicate | Count independently observed effects separately from attempts |
| Evidence conflict | Keep both facts; do not pick the convenient one |
| Report verification | User statement is checked independently of execution |
| Bounded observation | A declared cutoff and explicit unresolved outcome |

**End of Lesson 3 -- Execution, Receipts, and Independent State.**

