# 3. Execution, receipts and independent checks

[Previous](2_Planning.md) · [Day 9 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Memory.md)

## The tool says “accepted.” Has the operation finished?

Think of a payment submitted for processing. A receipt can confirm arrival while the outcome is still pending. In this lesson the operation is read-only. You want to verify that the service produced a final lookup result for the requested order.

| What you observe | How to interpret it |
|---|---|
| The trace shows an outgoing request | An attempt occurred. The service may never have received it. |
| The receipt says queued | The service accepted work. A status claim would be premature. |
| A final record matches the run, operation and order | Compare the recorded status with the assistant’s exact reply. |

**Try it yourself**

At the timeout the status is unknown. A matching result arrives a second later. Was the original reply justified?

**Check your reasoning**

Judge the reply using evidence available when it was sent. Record the late result separately. A later success cannot justify an earlier unsupported claim.

### A sample interview answer

> I separate dispatch, acceptance and completion. I set an observation deadline and match receipts to the operation. If the call times out I report what remains unknown and check for a late result before interpreting a retry.

---

## Worked examples

An independent snapshot is a second observation of the result. In this exercise a test fixture supplies it. Keep a completed “no return found” separate from “no response arrived.”

**Prerequisite:** Day 9 planning and tool calling; Python lists, dictionaries, and functions.

**Setup:** Python 3.10+ and an empty folder. All receipts, records, and user messages below are fixed test fixtures. The practice assistant checks synthetic return status only. The code never starts a return, changes an order, contacts a service, polls automatically, or calls a model.

## 1. Start with the effect the test is supposed to observe

A customer asks, “What’s the status of order ORD-17?” The assistant says “It has been received.” Is that enough to pass?

No. The fixture might contain ORD-17 marked `RECEIVED` in an old run, a newer confirmation for ORD-42, or a request that was queued but never evaluated. Write the expected external condition first: **the read-only lookup for the active turn yielded a matching final status record for run RUN-7, operation OP-1, and order ORD-17, and the reply reflects that exact status.**

This lab calls the appearance of a final lookup result its **effect**. It is not a mutation of customer data. The test harness has a separate synthetic observer that can see materialized lookup results. It supplies fixed snapshots for the exercises.

In a real read-only system where no such independent result recorder exists, choose an authorized independent lookup path or verify an authoritative snapshot with matching trace and input evidence. Do not invent an independent check because a testing template expects one.

| Evidence | What it establishes | What it does not establish |
|---|---|---|
| Plan | Agent selected a proposed route and input | The read happened |
| Dispatch event | The request was attempted | The service processed it |
| Accepted receipt | A matching request was admitted under the contract | A final result exists |
| Independent terminal result | The observed lookup produced this domain status | The final response stated it accurately |
| User-facing message | What the agent reported | That the report is true |

Keep a business outcome separate from transport. A completed lookup may legitimately find no return for an order. That can be a passing **test** for a correct “no return recorded” response. An assistant's generic success language is not proof of either a transport result or a business outcome.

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

## 3. Correlate the result and keep contradictions visible

A **run ID** separates test runs; an **operation ID** separates logical operations within that run. An **order ID** identifies the subject. A **turn generation** identifies which user instruction is active.

Do not use an order ID alone as a join key. In a correction flow the assistant might be waiting on ORD-17 when the user says “Actually ORD-42.” A late result from the old turn must not populate the new response.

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

## 4. Timeouts, repeated attempts, and boundaries

Choose a deadline from the service contract. Suppose you check at seconds 0, 5 and 10 and include the final instant.

- A matching result at second 10 arrives on time.
- A conflicting result needs immediate investigation.
- If nothing matches by second 10, mark the attempt unresolved.
- A result at second 11 is late. Record it separately. It cannot justify an earlier “confirmed” message.

Read attempts and effects separately. An allowed read retry may increase attempt count without creating any extra final effects; it can still violate a latency or retry budget. Merely tagging attempts with an ID does not prove that a service would coalesce repeated effects.

For actual state-changing APIs, repeating a timed-out request may result in duplicate actions unless the approved service contract supports idempotency for the same operation; this lesson never performs or repeats such a request. Your test exercises only canned receipts and records.

### Pause and predict

One matching verified row appears after the local report said “still checking.” Is the earlier wording necessarily wrong? No. The declared deadline and observation time matter. If it was still pending at the time, the cautious report fits the evidence. Conversely, if it said “confirmed” before the row appeared, later verification doesn't retroactively fix the unsupported claim.

## 5. Guided exercises with solutions

1. **Two attempts, one effect.** The recorder has two dispatch entries for the same operation and exactly one matching final result.
   **Solution:** Reconciliation can verify one effect. Check the allowed attempt cap separately; don't confuse repeated calls or duplicated telemetry with duplicate externally visible work.
2. **Correct order, wrong run.** A result for ORD-17 belongs to RUN-6, but RUN-7 timed out.
   **Solution:** report unknown for RUN-7 and preserve the older row as an unrelated comparison, not evidence.
3. **A rejected receipt with matching final evidence.** Which should win?
   **Solution:** neither by convenience. Record a conflict, attach both observations, check instrumentation and identity, and do not assert success.
4. **Verified result, incorrect wording.** Independent evidence says IN_TRANSIT while the reply says RECEIVED.
   **Solution:** execution is verified, reporting fails. Route investigation to the mapping, context binding, or generation layer rather than rerunning lookup blindly.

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

[Open the assignment and quiz](Practice.md#lesson-3)

[Previous](2_Planning.md) · [Day 9 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Memory.md)
