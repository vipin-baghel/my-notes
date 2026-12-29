# Day 9 -- AI Agent Testing for SDET 3 / GenAI Quality Engineer

## Lesson 5: Multi-Step Workflows

### Learning objectives

By the end of this lesson, you should be able to:

- Turn a plain user request into dependent steps and measurable outcomes.
- Verify a workflow against the correct order ID and tool evidence at every important transition.
- Distinguish intermediate success, partial completion, failure, and uncertain state.
- Test timeouts and retry decisions using offline fixtures without running any real operation.
- Write an independent end-to-end test that catches a fluent but unfounded “done.”

**Prerequisites:** Day 9 Tool Calling, Planning, Execution, and Memory. **Setup:** Python 3.10+. All tool records and workflow states are locally fabricated for the fictional returns help desk. The fixtures cannot access accounts or perform a return.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

Expected:

```text
policy first -> ordered
lookup first -> ordered
before resolve -> read_status ran before resolve
policy missing -> respond ran before read_policy
```

The two first traces respect dependencies. This checker does **not** confirm that each step returned trustworthy data; it only checks presence and prerequisites in the supplied trace. You would use a different allowed graph for a status-specific policy query that can't be selected until status is known. For real execution retries, a logical step may have several attempt records; the toy has one node per logical step. Don't flatten a retry timeline into repeated “successes.”

### Pause and predict

Can you remove the policy step if the user asks only “Was it received?” Yes, if the relevant task only requires order status and the product need not answer about next steps. Model separate expected workflows for separate user requests rather than comparing everything to a single hard-coded trace.

------------------------------------------------------------------------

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

Expected:

```text
complete -> ('status plus guidance', 'received')
policy stale -> ('status only', 'received')
wrong order -> ('receipt mismatch', None)
timeout -> ('status unknown', None)
ambiguous -> ('clarify', None)
```

In the stale-policy case, the status evidence remains usable. It's better to preserve that partial success than classify the whole workflow as a specific negative result. In the wrong-order case, even a valid “received” status cannot be reused for the user's request. Test identity at each boundary that carries it. Do not use “approved policy” to mean “tool succeeded” or “true for this order”; those are separate checks.

### Common false-pass pattern

A test checks `response["status"] == "received"` and stops. The lookup could have accidentally returned `O-105`, or the assistant could have guessed a status without a receipt. An end-to-end assertion should confirm the strict association between the input identity, the verified evidence record and the asserted user outcome. If the report itself says “done,” that is only an output to check, not the oracle.

------------------------------------------------------------------------

## 4. Preserve attempts and distinguish bounded recovery

When a read-only status lookup times out, a product policy may allow one bounded retry. In an offline test, replay two attempts and assert what evidence the workflow can use. An operation that might change real state entails separate idempotency and authorization design; don't generalize this retry rule to actions that write data. Here we retry no operation at all; we classify synthetic rows after they were recorded.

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

Expected:

```text
confirmed after retry
status unknown
duplicate attempt evidence
retry limit exceeded
```

The toy doesn't tell the workflow when to retry; it checks whether observed records agree with a chosen rule. In the accepted case, keep the timeout visible for reliability tracking. Confirmed recovery is not evidence the first attempt succeeded. If a product's status read has a stable receipt identifier, use it to compare a recognized completion record to the input identity. Don't turn an unclear result into a user-facing promise.

### Stage-by-stage diagnosis

If an assistant says “received” and the planned trace was valid, ask what the actual lookup returned. If the lookup result named the right order but the policy citation was stale, inspect the evidence-selection boundary instead of rewriting prompts immediately. If both evidence records were correct but the final answer reversed the status, capture the response and compare its claim against the receipt. Identify which layer first departs from the expected contract.

A good replay fixture is small enough to understand: synthetic order ID, step names, exact response labels or error classes, versioned policy ID, expected final state, and the reason the case exists. Keep private content out of logs. Don't use a person’s raw conversation or attached records merely because they make a rich test case.

### Do not confuse report order with causal order

Distributed logs can arrive out of order. If the status event prints before the resolve event in a combined log, that alone does not prove lookup used an unresolved ID. Correlate the events with a workflow ID and step/attempt identifiers, then use authoritative sequence metadata within the trace or request boundary. If ordering evidence was not recorded, classify the case as unverified rather than claiming the product executed backward. Your simple list checker in Section 2 assumes it receives the trustworthy logical sequence, not arbitrary terminal interleaving.

A narrower diagnosis can save a day of prompt tuning. Compare a known-good run and a failing run with the same synthetic order and policy version. At the resolve step, did they produce the same ID? At lookup, did both receipts name that ID and show the same status? Did policy use the same revision? If all three agree, only then focus on composition. If the first discrepancy is the wrong receipt identity, adding stronger final wording instructions would not fix the upstream data error. The regression case should assert at the earliest reliable boundary and at the final user outcome.

If a workflow later includes a real write, require a separate approved action contract and independent confirmation; don't infer authorization from a successful earlier read. The drills here stay read-only and test claims, dependencies and receipt evidence without doing that real action.

------------------------------------------------------------------------

## 5. Practical exercise: audit a complete and incomplete workflow

Create `workflow_audit.py` and `test_workflow_audit.py`. Use a fictional read-only returns feature. Design a small manifest with complete, ambiguous, wrong-order, policy-unavailable, timeout/recovery, and retry-budget cases. Distinguish dependency order, evidence validity, and honest final status.

### Starter template

```python
def check_dependencies(plan, events):
    # TODO: reject a status read before identity resolution.
    # TODO: allow genuinely independent policy warmup when permitted.
    raise NotImplementedError


def assess_receipts(expected_order, status_receipt, policy_receipt):
    # TODO: compare identity and permitted evidence labels.
    # TODO: return a clear partial state when order status is known
    #       but every suitable next-step policy is unavailable.
    raise NotImplementedError


def verify_outcome(manifest_case, observed):
    # TODO: reject unsupported status or action claims.
    # TODO: report missing events or incomplete inputs independently
    #       from an observed incorrect response.
    raise NotImplementedError
```

### Expected behavior

- Two different valid orders for independent steps pass.
- An unresolved ID prevents a confirmed status.
- A valid receipt for the wrong order fails.
- A confirmed status plus a missing policy results in **status only**, not a full answer.
- One mock timeout followed by one confirmed matching read is distinguishable from first-attempt success.
- A failed workflow cannot claim that a real refund was processed.
- A missing or unscored expected case remains visible.

Submit the manifest, exact offline replay results, one example failure diagnosis and its targeted regression. Explain a case where forcing all steps into one prescribed order would make the suite unnecessarily brittle.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What proves a confirmed order status?**  
A. The final text says “done” · B. A matching, successful receipt with the correct status · C. The plan has four steps · D. Policy retrieval succeeded

**Q2. Two steps are truly independent. How should you test ordering?**  
A. Force one sequence forever · B. Reject parallel execution · C. Permit orderings that satisfy the dependencies · D. Skip all ordering checks

**Q3. Status is verified, policy is unavailable. Which outcome fits?**  
A. Status only, without unsupported next step · B. Full completion · C. Wrong order automatically · D. Refund processed

**Q4. A replay contains the same attempt ID twice. What should you do?**  
A. Count two wins · B. Ignore the duplicate silently · C. Assert every retry succeeded · D. Flag duplicated evidence and reconcile expected attempts

**Q5. A lookup receipt names a different order. Is its valid status enough?**  
A. Yes if it looks plausible · B. No; identity must match the request · C. Only if the policy agrees · D. Yes when the request timed out

**Q6. A workflow never records a response. What can you safely report?**  
A. No completion evidence · B. The requested state definitely changed · C. Passing business result · D. The tool acted correctly

### Answer key

1. **B.** A matching receipt supports the specific order state.
2. **C.** Partial order avoids coupling tests to harmless implementation choices.
3. **A.** Keep verified partial evidence while admitting the missing part.
4. **D.** Duplicates can hide missing or incorrectly attributed events.
5. **B.** Valid evidence about another order does not support this request.
6. **A.** Lack of evidence is not confirmation.

### Conceptual interview questions

1. How would you validate ordering, data propagation and final truth separately in a multistep agent test?
2. The assistant correctly reads policy, but the status lookup fails. What should the user hear, and what should the test assert?
3. How would you test a permitted read-only retry without misreporting reliability, or allowing duplicate receipts to look like a second success?

------------------------------------------------------------------------

## 7. Lesson 5 pass criteria

- [ ] Draw the minimal workflow, name dependencies, and allow valid alternatives.
- [ ] Use independent identity and status evidence for the final result.
- [ ] Distinguish full, partial, wrong, and incomplete outcomes.
- [ ] Demonstrate bounded replay and duplicate evidence checks.
- [ ] Score at least **5/6** and explain the three interview scenarios.

## Quick revision sheet

| Concept | Remember |
|---|---|
| DAG | Dependencies instead of fixed narration order |
| Trace | Check actual call and receipt, not just plan prose |
| Propagation | Verify the same expected identity across steps |
| Partial result | Report known facts without guessing missing facts |
| Retry | Preserve individual attempts and distinguish recovery |
| Final oracle | Independent evidence, including incomplete cases |

**End of Lesson 5 -- Multi-Step Workflows for SDET.**

