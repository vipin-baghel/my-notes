# Day 9 -- AI Agent Testing for SDET 3 / GenAI Quality Engineer

## Lesson 1: Tool Calling

### Learning objectives

By the end of this lesson, you should be able to:

- Explain the difference between an agent proposing a tool and the application executing it.
- Verify the selected tool and the exact business arguments it receives.
- Correlate two calls and responses without relying on arrival order.
- Test missing input, timeout, and a valid no-tool response.
- Distinguish trusted store evidence from the tool's own text and the agent's final claim.

**Prerequisites:** Python dictionaries, conditions and exceptions; Day 7's independent test oracle. No real tool framework experience required.  
**Setup:** Python 3.10+, an empty practice folder, and no third-party packages. You will replay fictional read-only returns records, not call a hosted agent, a real tool, or a customer system. Save each example with its named filename.

------------------------------------------------------------------------

## 1. Start with the QA case: the correct answer from the wrong order

A customer asks, “Has the return for ORD-17 been received?” The assistant replies, “Yes, it was received.” Your independent fixture says ORD-17 **was** received. Is the test done? Not necessarily. The agent may have looked up ORD-71, which also happened to be received. The answer was accidentally right. On the next pair of orders it could be wrong, and the application would still have performed an unintended lookup.

Think of the test as matching four things: **request, lookup, observation, reply**. A solid verdict ties them to the same case. Comparing a final sentence to a screenshot does not tell you whether the right tool ran or whether its arguments matched the intended order.

### What is a tool?

In this lesson a **tool** is a callable operation exposed to the agent runtime. It has a name, accepted inputs, and a defined kind of result. For example, `get_return_status` accepts an `order_id` string and returns the mock order's status. It is a read, not a way to submit a return. A separate `read_return_policy` can supply general policy text. It cannot confirm whether a particular parcel arrived.

The model can suggest one of these tools. An orchestrator decides whether to dispatch the suggestion based on trusted app rules, validates parameters, calls the handler if allowed, and receives the observation. The model or host then formats a response. A tool schema saying “string required” can reject a number; it can't prove `"ORD-71"` was the intended string. The **oracle** for that is the customer's selected order in the case fixture.

| Evidence boundary | What to check | What it cannot prove alone |
|---|---|---|
| Proposal | Name and suggested parameters | An operation was dispatched |
| Dispatch | Effective tool name/arguments, run and call IDs | A response was received or truthful |
| Observation | Matching call ID and defined status/error | The result matches independent domain facts |
| Reply | Reported status and order for this interaction | The operation or answer was independently verified |
| Independent fixture | Known values for the mock store | The agent used them correctly |

------------------------------------------------------------------------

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

The first two supplied arguments pass the **same type** test. Only the first matches the intended business value. The function consumes already-captured effective arguments, which is where correctness matters. If the model proposes `ORD-17` but an adapter sends `ORD-71`, grading only the proposal would miss the failure. If your approved API normalizes spaces or case, normalize at the declared boundary and write explicit tests for it; our game uses exact IDs.

**Pause and predict:** What if the string happens to be a valid order in the mock database? That only proves the value exists. It doesn't prove it belongs to the request.

------------------------------------------------------------------------

## 3. Add correlation: a call ID is not an order ID

The **order ID** identifies a business record and may recur over many runs. A **run ID** identifies one evaluation execution. A **call ID**, scoped to a run in this lab, matches one dispatched call to its observation. Two calls for the same order still need different call IDs. Two runs may reuse a call token; matching the token alone can attach someone else's observation. The data here is fake; in an approved service use only the minimum IDs and safe fields needed to diagnose a case.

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

------------------------------------------------------------------------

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

The stored fixture says what is independently true. To test timeouts, the fake observation says `read_timeout` and the approved response is explicitly `unknown`. A timeout case passing here means the application handled that failure **correctly**, not that the lookup succeeded. The verifier reports one primary failure for clarity. It does not verify event ordering within the trace or learn anything about a deployed agent; a full report can preserve several findings and check the actual ordering guarantees.

When triaging a wrong lookup, compare the requested order, the model's proposed arguments, the adapter's effective arguments, the matching observation, then the final reply. Find the **first visible divergence** before suggesting a cause. A model picking the wrong order is a different defect from an adapter remapping a correctly chosen one.


------------------------------------------------------------------------

## 5. Guided debugging drills

### A. “The agent tried it”: inspect the correct stage

Suppose the saved events contain only `stage=proposed` with the correct name and order. The final reply says “Received.” No dispatch or observed result exists. **Prediction:** the verifier reports the wrong dispatch count. A suggestion is not proof of a call. In a real trace, distinguish a call blocked by the runtime from one lost in instrumentation; do not assume a tool execution occurred without evidence.

### B. Positive control for result reporting

Change the synthetic `ORD-71` truth to `not_found`. Do not change what was requested. A grader that only evaluates the final text could now reject more errors, but still cannot prove the effective argument. Keep the original “both received” row too; that's the regression that detects a falsely reassuring coincidence. Good test data contains cases in which a poor grading strategy would pass.

### C. A timeout can pass functional handling

Set the observation to `read_timeout` and the reply to `{"order_id": "ORD-17", "status": "unknown"}`. Under this contract, the verifier returns `pass`. It has not certified a received or missing order. It verified that the product did not claim a result it couldn't establish. If the observation itself is missing, it returns `unverified_observation` instead: there is not enough information to identify the failure as a real timeout.

### D. A harmless alternative path isn't automatically wrong

For the exercise's single status check, one exact dispatch is the stated rule. But a real product may permit a preliminary read of application context before looking up status. If so, express that allowance: assert the required lookup, forbid unrelated operations, and allow benign alternate trajectories the product actually supports. Don't remove the agreement on tools and arguments simply because a model can behave in multiple valid ways.

------------------------------------------------------------------------

## 6. Practical exercise: build a small tool-call QA report

Create `test_tool_practice.py`. Use a case table and saved trace rows; no real calls. Your fixture should show how an agent could report a perfectly plausible status for the wrong order, and how your checker flags it. Add one policy-only query to test the difference between a status read and a general question.

### Starter template

```python
def expected_behavior(case):
    # TODO: determine required tool/arguments or allowed no-tool response
    # from independent fixture facts, not from the candidate.
    raise NotImplementedError


def correlate(run, call, observations):
    # TODO: preserve missing and duplicate observations as distinct findings.
    raise NotImplementedError


def grade(case, events, reply, truth):
    # TODO: score intent, effective arguments, result and final status separately.
    # TODO: use the observability contract to distinguish not_found and timeout.
    raise NotImplementedError


# TODO: add eight or more table-driven assertions and a concise failure summary.
```

### Expected behavior

- Two paraphrases about the same order produce the same expected behavior; the grade doesn't depend on exact reply wording.
- An absent order reference asks for an ID without dispatching a status lookup. The policy-only query does not treat a parcel status as a policy answer.
- A correctly typed but wrong order, a wrong tool and duplicated dispatches produce distinct observable findings.
- One run's calls must not be matched to another run's observation even when tokens collide. Include an out-of-order observation and a duplicated observation.
- A known not-found fixture passes when reported honestly; a timeout presented as not found fails. Track incomplete logging separately.
- Document what your dataset and deterministic checker prove and what an actual model replay or wording review would still need.

**Try it independently first.** The earlier examples grade small boundaries. Your report should bring the evidence together without copying a single verifier as its entire solution.

------------------------------------------------------------------------

## 7. Interview assessment

### Multiple-choice questions

**Q1. The model suggests a tool but the trace only contains a proposal. What is proved?**  
A. The tool ran. B. A request was suggested. C. The order was found. D. The business outcome is verified.

**Q2. A schema-valid request looked up ORD-71 instead of ORD-17. Which check catches it?**  
A. Verify the exact effective argument against fixture intent. B. Check it is a string. C. Check its name rhymes. D. Accept any ID that exists.

**Q3. Two calls reply in reverse order. How should you match them?**  
A. By list index. B. By response wording. C. By run and call identity. D. By which reply arrived first.

**Q4. A timed-out lookup is presented as “not found.” What failed?**  
A. The UI loaded too quickly. B. A malformed order ID is proven. C. No issue. D. Unknown evidence was turned into a false absence claim.

**Q5. What should a status-only assistant do when no order is identifiable in this fixture?**  
A. Guess an earlier order. B. Ask for an explicit ID without dispatching. C. Reuse any previous record. D. Say received.

**Q6. What establishes correctness of a tool's data?**  
A. A confident answer. B. Pretty JSON. C. An independent known fixture for the same order and operation. D. Two copies of the same tool result.

### Answer key

1. **B.** Suggestion, dispatch and observation are separate events.
2. **A.** Schema and item existence cannot prove the intended identity.
3. **C.** Correlation relies on identity rather than arrival sequence.
4. **D.** A business not-found response requires evidence; a timeout is indeterminate.
5. **B.** Clarification avoids a lookup for an unverified order.
6. **C.** The same tool or model is not an independent truth source.

### Conceptual interview questions

1. Walk through how you would prove “received” from a tool-based flow without trusting the final text. What minimum case/run evidence would you keep?
2. What would you log if the model proposed the right order ID but the tool dispatched the wrong one? Explain how you separate app handling and model behavior.
3. Compare a deterministic lookup grader with an LLM-as-judge. Which checks belong to each and why?

------------------------------------------------------------------------

## 8. Lesson 1 pass criteria

- [ ] Explain proposal, dispatch, observation and reply in your own words.
- [ ] Verify effective arguments, not just input types.
- [ ] Correlate fixtures across runs and reject missing/duplicate observations.
- [ ] Keep not found separate from unavailable evidence.
- [ ] Complete the offline exercise with at least eight cases and evidence for each.
- [ ] Score at least **5 out of 6** and answer the three open questions.

**Submit:** fixture data, the implementation, successful test output, and one seeded failure diagnosis. Keep these evidence IDs for the next lesson on planning.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Tool | Callable operation with defined inputs and result |
| Proposal | Intent to call, not proof of execution |
| Effective arguments | The values the handler actually receives |
| Correlation | Join on the call within its correct run |
| Independent oracle | Fixture or domain evidence not derived from the candidate |
| Unknown | Don't reinterpret missing evidence as business absence |

**End of Lesson 1 -- Tool Calling.**

