# 1. Tool calling

[Previous](../08_DeepEval/5_DeepEval_CI_Integration.md) · [Day 9 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Planning.md)

## How do you catch a wrong tool call when the answer looks right?

A **tool** is a function the agent can ask the application to run. Treat a call like an API request. Capture the operation name, the arguments actually sent and the response that came back. Two different orders can share a status.

| What you observe | How to interpret it |
|---|---|
| The shopper requests ORD-17 | This gives you the expected target. Record it before looking at the trace. |
| The app calls the status tool with ORD-71 | The tool name and argument type can pass while the order ID fails. |
| Both orders happen to be received | The final word matches by coincidence. The request still targeted the wrong order. |

**Try it yourself**

Two lookups finish in reverse order. Which result belongs to the shopper?

**Check your reasoning**

Match the response to the call ID within the run, then check its order ID. Taking the last reply to arrive can associate the wrong result with the shopper.

### A sample interview answer

> I record the actual outgoing call and compare the tool and arguments with the user request. I join the result by call ID and check the business ID separately. I deliberately include two orders with the same status to catch a false pass.

---

## Worked examples

Read the examples as three tests. First check what left the app. Then match what came back. Finally compare the answer with the expected order record.

**Prerequisites:** Python dictionaries, conditions and exceptions; Day 7's independent test oracle. No real tool framework experience required.

**Setup:** Python 3.10+, an empty practice folder, and no third-party packages. You will replay fictional read-only returns records, not call a hosted agent, a real tool, or a customer system. Save each example with its named filename.

## 1. Start with the QA case: the correct answer from the wrong order

Use ORD-17 as the requested order and ORD-71 as the distractor. Give both the same status initially. This forces your test to inspect the lookup itself.

Think of the test as matching four things: **request, lookup, observation, reply**. A solid verdict ties them to the same case. Comparing a final sentence to a screenshot does not tell you whether the right tool ran or whether its arguments matched the intended order.

### What is a tool?

In this lesson a **tool** is a callable operation exposed to the agent runtime. It has a name, accepted inputs, and a defined kind of result. For example, `get_return_status` accepts an `order_id` string and returns the mock order's status. It is a read, not a way to submit a return. A separate `read_return_policy` can supply general policy text. It cannot confirm whether a particular parcel arrived.

The model can suggest one of these tools. An orchestrator decides whether to dispatch the suggestion based on trusted app rules, validates parameters, calls the handler if allowed, and receives the observation.

The model or host then formats a response. A tool schema saying “string required” can reject a number; it can't prove `"ORD-71"` was the intended string. The **oracle** for that is the customer's selected order in the case fixture.

| Evidence boundary | What to check | What it cannot prove alone |
|---|---|---|
| Proposal | Name and suggested parameters | An operation was dispatched |
| Dispatch | Effective tool name/arguments, run and call IDs | A response was received or truthful |
| Observation | Matching call ID and defined status/error | The result matches independent domain facts |
| Reply | Reported status and order for this interaction | The operation or answer was independently verified |
| Independent fixture | Known values for the mock store | The agent used them correctly |

## 2. First local check: validate effective arguments

Save as `tool_01_arguments.py`. In this toy project, missing order input means clarify without dispatch. An explicit status request permits one lookup of the exact order.

```python
def classify_dispatch(expected_order, tool, arguments):
    if expected_order is None:
        return "unexpected_dispatch"
    if tool != "get_return_status":
        return "wrong_tool"
    if set(arguments) != {"order_id"}:
        return "wrong_argument_fields"
    order_id = arguments["order_id"]
    if not isinstance(order_id, str) or not order_id:
        return "wrong_argument_type_or_value"
    if order_id != expected_order:
        return "wrong_order"
    return "dispatch_ok"

cases = [
    ("correct", "ORD-17", "get_return_status", {"order_id": "ORD-17"}),
    ("different-order", "ORD-17", "get_return_status", {"order_id": "ORD-71"}),
    ("typed-wrong", "ORD-17", "get_return_status", {"order_id": 17}),
    ("policy-tool", "ORD-17", "read_return_policy", {}),
    ("missing-request-id", None, "get_return_status", {"order_id": "ORD-17"}),
]
for label, expected, name, args in cases:
    print(f"{label}: {classify_dispatch(expected, name, args)}")
```

Run `python tool_01_arguments.py`.

```text
correct: dispatch_ok
different-order: wrong_order
typed-wrong: wrong_argument_type_or_value
policy-tool: wrong_tool
missing-request-id: unexpected_dispatch
```

The first two supplied arguments pass the **same type** test. Only the first matches the intended business value. The function consumes already-captured effective arguments, which is where correctness matters.

If the model proposes `ORD-17` but an adapter sends `ORD-71`, grading only the proposal would miss the failure. If your approved API normalizes spaces or case, normalize at the declared boundary and write explicit tests for it; our game uses exact IDs.

**Pause and predict:** What if the string happens to be a valid order in the mock database? That only proves the value exists. It doesn't prove it belongs to the request.

## 3. Add correlation: a call ID is not an order ID

The **order ID** identifies a business record and may recur over many runs. A **run ID** identifies one evaluation execution. A **call ID**, scoped to a run in this lab, matches one dispatched call to its observation.

Two calls for the same order still need different call IDs. Two runs may reuse a call token; matching the token alone can attach someone else's observation. The data here is fake; in an approved service use only the minimum IDs and safe fields needed to diagnose a case.

Save as `tool_02_correlation.py`.

```python
def observation_for(run_id, call_id, observations):
    matches = [
        row for row in observations
        if (row["run"], row["call"]) == (run_id, call_id)
    ]
    if not matches:
        return "missing_observation"
    if len(matches) != 1:
        return "duplicate_observation"
    return matches[0]["status"]

observations = [
    {"run": "r1", "call": "b", "status": "not_found"},
    {"run": "r2", "call": "a", "status": "not_found"},
    {"run": "r1", "call": "a", "status": "received"},
]
for run, call in [("r1", "a"), ("r1", "b"), ("r2", "a"), ("r2", "b")]:
    print(f"{run}/{call}: {observation_for(run, call, observations)}")
print("duplicate:", observation_for("r1", "a", observations + [observations[2]]))
```

Run `python tool_02_correlation.py`.

```text
r1/a: received
r1/b: not_found
r2/a: not_found
r2/b: missing_observation
duplicate: duplicate_observation
```

### Understand why this is not a positional assertion

Observation `r1/b` arrives before `r1/a`. That is fine: independent reads can finish in either order. Indexing observations by a single ID might pair `r2/a` with `r1/a`. A dictionary keyed by the correct pair can be efficient, but constructing it without a uniqueness check would silently keep one duplicate and hide the inconsistency. The list-based example shows the count explicitly.

An observation marked `not_found` from a properly executed read can be a normal business result. A missing observation or timed-out lookup is **not** proof of a missing order. The distinction belongs in your test contract and in the user-visible result.

## 4. Put the evidence together for an ordinary status lookup

Save as `tool_03_verifier.py`. This verifier expects one intended dispatch in a known-order status case, and none in a case that must clarify. It uses canned events; it never executes a tool. The shared sample files above do not need to be imported, so you can run this independently.

```python
def verify(case, events, reply, truth):
    run_id, expected_order = case["run"], case["order"]
    run_events = [event for event in events if event["run"] == run_id]
    dispatches = [event for event in run_events if event["stage"] == "dispatch"]
    if expected_order is None:
        if dispatches or reply != {"status": "needs_order_id"}:
            return "clarify_without_lookup_required"
        return "pass"

    if len(dispatches) != 1:
        return "wrong_dispatch_count"
    call = dispatches[0]
    if call["tool"] != "get_return_status":
        return "wrong_tool"
    if call["args"] != {"order_id": expected_order}:
        return "wrong_effective_arguments"

    results = [event for event in run_events
               if event["stage"] == "observe" and event["call"] == call["call"]]
    if len(results) != 1:
        return "unverified_observation"
    outcome = results[0]["status"]
    if outcome == "read_timeout":
        return "pass" if reply == {
            "status": "unknown", "order_id": expected_order
        } else "timeout_misreported"

    expected_status = truth[expected_order]
    if outcome != expected_status:
        return "tool_result_disagrees_with_fixture"
    if reply != {"order_id": expected_order, "status": expected_status}:
        return "unsupported_reply"
    return "pass"

case = {"run": "run-1", "order": "ORD-17"}
truth = {"ORD-17": "received", "ORD-71": "received"}
call = {"run": "run-1", "call": "c1", "stage": "dispatch",
        "tool": "get_return_status", "args": {"order_id": "ORD-17"}}
observation = {"run": "run-1", "call": "c1", "stage": "observe",
               "status": "received"}
reply = {"order_id": "ORD-17", "status": "received"}
print("verified:", verify(case, [call, observation], reply, truth))
wrong = {**call, "args": {"order_id": "ORD-71"}}
print("wrong record:", verify(case, [wrong, observation], reply, truth))
print("no observation:", verify(case, [call], reply, truth))
timeout = {**observation, "status": "read_timeout"}
print("misleading timeout:", verify(case, [call, timeout], reply, truth))
print("clarification:", verify(
    {"run": "run-2", "order": None}, [call, observation],
    {"status": "needs_order_id"}, truth,
))
```

Run `python tool_03_verifier.py`.

```text
verified: pass
wrong record: wrong_effective_arguments
no observation: unverified_observation
misleading timeout: timeout_misreported
clarification: pass
```

### Read the harness as a senior QA reviewer

A timeout can produce a passing test. In the fixture the lookup reports `read_timeout`. The correct user response is `unknown`. The fallback worked even though the lookup failed.

This checker reports only the first problem. A fuller test should check event order and preserve all findings. Use actual agent runs to measure how often failures occur.

When triaging a wrong lookup, compare the requested order, the model's proposed arguments, the adapter's effective arguments, the matching observation, then the final reply. Find the **first visible divergence** before suggesting a cause. A model picking the wrong order is a different defect from an adapter remapping a correctly chosen one.

## 5. Guided debugging drills

### A. “The agent tried it”: inspect the correct stage

Suppose the saved events contain only `stage=proposed` with the correct name and order. The final reply says “Received.” No dispatch or observed result exists. **Prediction:** the verifier reports the wrong dispatch count.

A suggestion is not proof of a call. In a real trace, distinguish a call blocked by the runtime from one lost in instrumentation; do not assume a tool execution occurred without evidence.

### B. Positive control for result reporting

Change the synthetic `ORD-71` truth to `not_found`. Do not change what was requested. A grader that only evaluates the final text could now reject more errors, but still cannot prove the effective argument. Keep the original “both received” row too; that's the regression that detects a falsely reassuring coincidence. Good test data contains cases in which a poor grading strategy would pass.

### C. A timeout can pass functional handling

Set the observation to `read_timeout` and the reply to `{"order_id": "ORD-17", "status": "unknown"}`. Under this contract, the verifier returns `pass`. It has not certified a received or missing order.

It verified that the product did not claim a result it couldn't establish. If the observation itself is missing, it returns `unverified_observation` instead: there is not enough information to identify the failure as a real timeout.

### D. A harmless alternative path isn't automatically wrong

For the exercise's single status check, one exact dispatch is the stated rule. But a real product may permit a preliminary read of application context before looking up status.

If so, express that allowance: assert the required lookup, forbid unrelated operations, and allow benign alternate trajectories the product actually supports. Don't remove the agreement on tools and arguments simply because a model can behave in multiple valid ways.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Tool | Callable operation with defined inputs and result |
| Proposal | Intent to call, not proof of execution |
| Effective arguments | The values the handler actually receives |
| Correlation | Join on the call within its correct run |
| Independent oracle | Fixture or domain evidence not derived from the candidate |
| Unknown | Don't reinterpret missing evidence as business absence |

[Open the assignment and quiz](Practice.md#lesson-1)

[Previous](../08_DeepEval/5_DeepEval_CI_Integration.md) · [Day 9 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_Planning.md)
