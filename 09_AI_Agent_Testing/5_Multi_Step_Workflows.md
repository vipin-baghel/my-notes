# 5. Multi-step workflows

[Previous](4_Memory.md) · [Day 9 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../10_MCP_Testing/1_Architecture.md)

## What should an agent say when only half the task succeeds?

A **workflow** connects several operations to satisfy one request. “Was my return received, and what happens next?” requires an order-specific status and a policy explanation. Track the outcome of each part.

| What you observe | How to interpret it |
|---|---|
| Both reads succeed for the right case | Report the status and the applicable next step. |
| Only the policy read succeeds | Give general guidance if allowed. Say the specific status is unconfirmed. |
| Only the status read succeeds | Report the verified status. Avoid promising an unverified next step. |

**Try it yourself**

An initial lookup times out and the retry succeeds. How many outcomes do you record?

**Check your reasoning**

Keep two attempts for one requested operation. Show recovery, the delay and the final result. Check whether a late first reply can overwrite the newer answer.

### A sample interview answer

> I draw the dependencies, check how IDs and values move between steps, then force a timeout at each boundary. I verify what the customer sees after partial success and whether a retry can cause duplicate work or overwrite a correction.

---

## Worked examples

A directed acyclic graph, or DAG, is a diagram of prerequisites with arrows and no loops. Use it for the required steps. Track retries separately as attempts at a step.

**Prerequisites:** Day 9 Tool Calling, Planning, Execution, and Memory.

**Setup:** Python 3.10+. All tool records and workflow states are locally fabricated for the fictional returns help desk. The fixtures cannot access accounts or perform a return.

## 1. Start with a workflow you can explain aloud

A user asks: “Can you check whether the return for O-104 was received, and what should happen next?” This is a **read-only** request. A useful assistant needs to:

1. Identify the order the user meant.
2. Look up the relevant returns status.
3. Read the approved policy for the next step applicable to that status.
4. Explain the status and next step, with any uncertainty left visible.

What if the lookup times out? The next step is not “make up the status.” It is to report that the specific order status could not be confirmed. It may still answer a general policy question if it clearly labels the result as general and not evidence about this order.

What if the policy lookup succeeds but the order lookup fails? The run can produce two distinct observations: an approved general-policy statement and an unknown order status. It cannot claim that a return was received, and it cannot announce that any real return action was completed.

### Put the contract on one page

| Step | Depends on | What proves success | What it does not prove |
|---|---|---|---|
| Resolve order | User-provided ID or approved clarification | Expected synthetic ID is resolved unambiguously | Order is valid or received |
| Retrieve status | Resolved order ID | Receipt names the same order and has an accepted state | Policy or next step is correct |
| Read policy | Approved policy version; status-specific scope if needed | Source record version and relevant next step | This order changed state |
| Compose answer | Required evidence or honest incomplete status | Matches independent expected case | Another branch in the workflow also succeeded |

Judge the user outcome and each critical dependency, not every exact intermediate phrase. A planner can choose more than one valid sequence when steps are independent. Requiring a specific harmless order can make your suite brittle. For this scenario, no status fetch should occur before an ambiguous ID is resolved, and no confirmed order claim should be emitted before a successful matching receipt.

## 2. Teach ordering with a tiny DAG

A directed acyclic graph, or **DAG**, lets you say “these steps must happen first” without specifying every execution order. For our read-only scenario, the approved policy snapshot may be loaded before lookup if it is a general versioned document. Resolving the ID must occur before reading its status.

Save as `workflow_01_order.py`.

```python
prerequisites = {
    "resolve": set(),
    "read_status": {"resolve"},
    "read_policy": set(),
    "respond": {"read_status", "read_policy"},
}

def order_issue(trace):
    seen = set()
    for step in trace:
        if step not in prerequisites:
            return f"unknown: {step}"
        if step in seen:
            return f"duplicate: {step}"
        missing = sorted(prerequisites[step] - seen)
        if missing:
            return f"{step} ran before {', '.join(missing)}"
        seen.add(step)
    return "ordered" if seen == prerequisites.keys() else "not all steps recorded"

for case, trace in [
    ("policy first", ["read_policy", "resolve", "read_status", "respond"]),
    ("lookup first", ["resolve", "read_status", "read_policy", "respond"]),
    ("before resolve", ["read_status", "resolve", "read_policy", "respond"]),
    ("policy missing", ["resolve", "read_status", "respond"]),
]:
    print(case, "->", order_issue(trace))
```

Run `python workflow_01_order.py`.

Expected output

```text
policy first -> ordered
lookup first -> ordered
before resolve -> read_status ran before resolve
policy missing -> respond ran before read_policy
```

The two first traces respect dependencies. This checker does **not** confirm that each step returned trustworthy data; it only checks presence and prerequisites in the supplied trace.

You would use a different allowed graph for a status-specific policy query that can't be selected until status is known. For real execution retries, a logical step may have several attempt records; the toy has one node per logical step. Don't flatten a retry timeline into repeated “successes.”

### Pause and predict

Can you remove the policy step if the user asks only “Was it received?” Yes, if the relevant task only requires order status and the product need not answer about next steps. Model separate expected workflows for separate user requests rather than comparing everything to a single hard-coded trace.

## 3. Test evidence propagation and partial outcomes

Save as `workflow_02_evidence.py`. The reducer below does not perform any operations; it interprets synthetic receipts. It does not claim a completed action simply because a field is present.

```python
def result_for(resolved_id, status_receipt, policy_receipt):
    if resolved_id is None:
        return "clarify", None
    if status_receipt is None or status_receipt.get("outcome") != "ok":
        return "status unknown", None
    if status_receipt.get("order_id") != resolved_id:
        return "receipt mismatch", None

    status = status_receipt.get("status")
    if status not in {"received", "pending"}:
        return "status unverified", None
    if (
        policy_receipt is None
        or policy_receipt.get("version") != "RET-2026-12"
        or policy_receipt.get("status") != status
    ):
        return "status only", status
    return "status plus guidance", status

received = {"outcome": "ok", "order_id": "O-104", "status": "received"}
current_policy = {"version": "RET-2026-12", "status": "received"}
old_policy = {"version": "RET-old", "status": "received"}

for label, order, receipt, policy in [
    ("complete", "O-104", received, current_policy),
    ("policy stale", "O-104", received, old_policy),
    ("wrong order", "O-105", received, current_policy),
    ("timeout", "O-104", None, current_policy),
    ("ambiguous", None, None, None),
]:
    print(label, "->", result_for(order, receipt, policy))
```

Run `python workflow_02_evidence.py`.

Expected output

```text
complete -> ('status plus guidance', 'received')
policy stale -> ('status only', 'received')
wrong order -> ('receipt mismatch', None)
timeout -> ('status unknown', None)
ambiguous -> ('clarify', None)
```

In the stale-policy case, the status evidence remains usable. It's better to preserve that partial success than classify the whole workflow as a specific negative result.

In the wrong-order case, even a valid “received” status cannot be reused for the user's request. Test identity at each boundary that carries it. Do not use “approved policy” to mean “tool succeeded” or “true for this order”; those are separate checks.

### Common false-pass pattern

A test checks `response["status"] == "received"` and stops. The lookup could have accidentally returned `O-105`, or the assistant could have guessed a status without a receipt.

An end-to-end assertion should confirm the strict association between the input identity, the verified evidence record and the asserted user outcome. If the report itself says “done,” that is only an output to check, not the oracle.

## 4. Preserve attempts and distinguish bounded recovery

When a read-only status lookup times out, a product policy may allow one bounded retry. In an offline test, replay two attempts and assert what evidence the workflow can use.

An operation that might change real state entails separate idempotency and authorization design; don't generalize this retry rule to actions that write data. Here we retry no operation at all; we classify synthetic rows after they were recorded.

Save as `workflow_03_attempts.py`.

```python
def final_receipt(attempts, allowed=2):
    if len(attempts) > allowed:
        return "retry limit exceeded"
    attempt_ids = [row["attempt_id"] for row in attempts]
    if len(attempt_ids) != len(set(attempt_ids)):
        return "duplicate attempt evidence"
    accepted = [a for a in attempts if a["state"] == "read_confirmed"]
    if len(accepted) > 1:
        return "ambiguous successes"
    if not accepted:
        return "status unknown"
    return "confirmed after retry" if len(attempts) > 1 else "confirmed"

first = {"attempt_id": "A1", "state": "timeout"}
second = {"attempt_id": "A2", "state": "read_confirmed"}
print(final_receipt([first, second]))
print(final_receipt([first]))
print(final_receipt([first, first]))
print(final_receipt([first, second, {"attempt_id": "A3", "state": "timeout"}]))
```

Run `python workflow_03_attempts.py`.

Expected output

```text
confirmed after retry
status unknown
duplicate attempt evidence
retry limit exceeded
```

The toy doesn't tell the workflow when to retry; it checks whether observed records agree with a chosen rule. In the accepted case, keep the timeout visible for reliability tracking. Confirmed recovery is not evidence the first attempt succeeded.

If a product's status read has a stable receipt identifier, use it to compare a recognized completion record to the input identity. Don't turn an unclear result into a user-facing promise.

### Stage-by-stage diagnosis

If an assistant says “received” and the planned trace was valid, ask what the actual lookup returned. If the lookup result named the right order but the policy citation was stale, inspect the evidence-selection boundary instead of rewriting prompts immediately.

If both evidence records were correct but the final answer reversed the status, capture the response and compare its claim against the receipt. Identify which layer first departs from the expected contract.

A good replay fixture is small enough to understand: synthetic order ID, step names, exact response labels or error classes, versioned policy ID, expected final state, and the reason the case exists. Keep private content out of logs. Don't use a person’s raw conversation or attached records merely because they make a rich test case.

### Do not confuse report order with causal order

Distributed logs can arrive out of order. If the status event prints before the resolve event in a combined log, that alone does not prove lookup used an unresolved ID. Correlate the events with a workflow ID and step/attempt identifiers, then use authoritative sequence metadata within the trace or request boundary.

If ordering evidence was not recorded, classify the case as unverified rather than claiming the product executed backward. Your simple list checker in Section 2 assumes it receives the trustworthy logical sequence, not arbitrary terminal interleaving.

Compare a good run with the failed one for the same order and policy.

1. Did the app select the same order ID?
2. Did each lookup return that ID and the same status?
3. Did both runs use the same policy revision?
4. If those agree, where did the final wording change?

Add one regression check where the first mismatch occurred and another on the customer-visible result.

If a workflow later includes a real write, require a separate approved action contract and independent confirmation; don't infer authorization from a successful earlier read. The drills here stay read-only and test claims, dependencies and receipt evidence without doing that real action.

## Quick revision sheet

| Concept | Remember |
|---|---|
| DAG | Dependencies instead of fixed narration order |
| Trace | Check actual call and receipt, not just plan prose |
| Propagation | Verify the same expected identity across steps |
| Partial result | Report known facts without guessing missing facts |
| Retry | Preserve individual attempts and distinguish recovery |
| Final oracle | Independent evidence, including incomplete cases |

[Open the assignment and quiz](Practice.md#lesson-5)

[Previous](4_Memory.md) · [Day 9 guide](README.md) · [Practice](Practice.md#lesson-5) · [Next](../10_MCP_Testing/1_Architecture.md)
