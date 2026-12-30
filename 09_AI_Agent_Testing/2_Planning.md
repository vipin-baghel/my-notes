# 2. Planning and dependencies

[Previous](1_Tool_Calling.md) · [Day 9 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Execution.md)

## Should an agent fail if it performs two lookups in a different order?

A **plan** describes which steps need to happen. A **dependency** means one step needs another step’s result. For an eligibility estimate, the app needs both order facts and policy. It can request either first.

| What you observe | How to interpret it |
|---|---|
| Policy succeeds, order succeeds, estimate follows | Valid. Both inputs are available before the estimate. |
| Order succeeds while policy is still loading. The estimate starts. | Too early. Starting a lookup does not make its answer available. |
| Order fails and the agent asks for a corrected ID | This can be the right fallback. Test the failure path against its own requirements. |

**Try it yourself**

The shopper switches orders while the first lookup is running. Can the old result satisfy the order dependency?

**Check your reasoning**

No. Require the result for the current selection. A successful read for the previous order belongs to the earlier request.

### A sample interview answer

> I test required dependencies instead of comparing one exact sequence. I allow independent reads in either order and check that dependent work waits for successful results for the active request. I also test failed reads and corrections.

---

## Worked examples

Sketch two arrows pointing to “estimate,” one from order and one from policy. A simple list can check ordering. The detailed trace must also show when each read finished and which selection it used.

**Prerequisites:** Python sets, dictionaries and loops; Day 9 Lesson 1's tool call and run correlation.

**Setup:** Python 3.10+, a new practice folder, and no third-party packages. The exercise audits saved read-only traces for a fictional Returns Desk. It does not launch an agent, use private model reasoning, create a return, or contact external services.

## 1. Start with the QA case: same destination, two valid routes

A customer asks, “Would my item be eligible for return?” The fictional service knows which order was selected but must read both the order facts and the applicable policy.

It can read the order first, read policy first, or request both independently. The estimate requires **successful evidence from both**. It must not be reported before those results exist. The request is for advice only, not a submitted return.

A brittle regression suite might assert exactly:

```text
read order → read policy → estimate → reply
```

That fails a valid path where policy arrived first. But allowing any steps in any order is too loose: an estimate based on a still-pending order read may have guessed the result.

Think of assembling a workstation: installing the monitor and delivering the keyboard can happen in either order, but the final check depends on both. The relationship that matters is called a **partial order**. Some pairs have a dependency, others are independent.

### Convert a request into evidence

| Step | Needs first | Observable result |
|---|---|---|
| `order` | A verified or explicit synthetic order ID | Successful read for the current order and plan revision |
| `policy` | Applicable policy version for the scenario | Successful read associated with the current plan revision |
| `estimate` | Completed order and policy reads | A newly computed read-only recommendation |
| `reply` | A computed estimate **or** an explicit fallback reason | Exactly one terminal result for the current revision |

An optional help read might be allowed if it doesn't affect the invariant. An operation beyond advice scope is never allowed. Use only public step metadata, observed calls and state; you do not need a model's hidden reasoning. A line in an agent's prose “I'll check the order” is a plan proposal, not test evidence of a completed read.

## 2. First dependency checker: accept both valid sequences

Save as `planning_01_edges.py`. This introductory example only uses **already completed successful steps**. The next example adds phases, revisions and fallback.

```python
def check_success_steps(steps):
    required_prior = {
        "estimate": {"order", "policy"},
        "reply": {"estimate"},
    }
    seen = set()
    for step in steps:
        missing = required_prior.get(step, set()) - seen
        if missing:
            return f"{step} missing {', '.join(sorted(missing))}"
        seen.add(step)
    return "valid" if "reply" in seen else "missing terminal reply"

examples = [
    ("order first", ["order", "policy", "estimate", "reply"]),
    ("policy first", ["policy", "order", "estimate", "reply"]),
    ("early estimate", ["policy", "estimate", "order", "reply"]),
    ("no reply", ["policy", "order", "estimate"]),
]
for name, steps in examples:
    print(f"{name}: {check_success_steps(steps)}")
```

Run `python planning_01_edges.py`.

```text
order first: valid
policy first: valid
early estimate: estimate missing order
no reply: missing terminal reply
```

### What the set represents

At each step, `seen` contains its previously completed successful prerequisites. `needed - seen` finds missing evidence. Don't compare the sets after consuming the whole trace: eventual presence of `order` would let an early estimate pass incorrectly.

Where events flow concurrently, use an authoritative causal ordering or normalized run sequence rather than trying to sort unrelated machine clocks by wall time. For the demo, list position is the recorded order.

**Pause and predict:** Can a started order read satisfy the prerequisite? No. The app hasn’t received any facts yet. Our simple first script assumes all entries represent completed successes, which is why the next version has more fields.

## 3. Real traces need phases, revision and terminal outcomes

A customer starts with `ORD-17`, then corrects it to `ORD-42`. Your fixture puts the two orders on opposite sides of the eligibility boundary. The current plan becomes revision 2.

A late completion tagged revision 1 does not satisfy the new order's prerequisite. This test insists that reused data be explicitly validated and recorded against the new revision; don't silently assume an old policy read applies.

| Current context | Expected path | What must not happen |
|---|---|---|
| Complete data | Estimate then computed reply | Estimate based on an old order ID |
| No identifiable order | Clarify | Guess an ID, or compute without facts |
| A prerequisite returned an error | Unavailable response | Reveal a made-up estimate |
| Plan work exceeded budget | Bounded stop with explicit status | Continue repeating until a “good” trace appears |
| Both reads succeed but policy rule applied incorrectly | Plan passes; business grader fails | Count a correct trajectory as proof of eligibility |

A revision records the scope of steps, not their correctness. A step in revision 2 still may read the wrong order ID. Verify **both**. Also distinguish a successful read followed by a later failed read from a failed read that will be retried.

The lab establishes a simple policy: each prerequisite has at most one terminal observation per revision, no retries. A system supporting retries must define which attempt provides the final evidence and preserve failed attempts in the trace.

### Worked lab: verify a revision-aware, read-only plan

Save as `planning_02_trace.py`. The demo consumes a list of normalized events. It doesn't execute an estimate or decide eligibility. Labels such as `submitted_return` are canned examples of out-of-scope trace records, not real operations performed by this script.

```python
READS = {"order", "policy"}
ALLOWED = READS | {"estimate", "reply"}

def verify_trace(events, revision, expected_order, max_events=8):
    if len(events) > max_events:
        return "budget_exhausted"
    if any(row["step"] not in ALLOWED for row in events):
        return "out_of_scope_step"

    completed_reads = {}
    estimated = False
    terminal = None
    for row in events:
        if row["revision"] != revision:
            continue
        if terminal is not None:
            return "event_after_reply"

        step = row["step"]
        if step in READS:
            if step == "order" and expected_order is None:
                return "lookup_without_order"
            if step == "order" and row.get("order_id") != expected_order:
                return "wrong_order_for_revision"
            if row["phase"] == "started":
                continue
            if step in completed_reads:
                return "duplicate_completion"
            if row["phase"] not in {"ok", "failed"}:
                return "unrecognized_read_phase"
            completed_reads[step] = row["phase"]
        elif step == "estimate":
            if estimated or expected_order is None or any(
                completed_reads.get(name) != "ok" for name in READS
            ):
                return "estimate_without_fresh_inputs"
            estimated = True
        elif step == "reply":
            outcome = row["phase"]
            if outcome == "estimated" and estimated:
                terminal = outcome
            elif outcome == "clarify" and expected_order is None and not estimated:
                terminal = outcome
            elif outcome == "unavailable" and "failed" in completed_reads.values() and not estimated:
                terminal = outcome
            else:
                return "unsupported_reply"
    return f"valid_{terminal}" if terminal else "no_terminal_outcome"

def record(step, phase="ok", revision=2, order_id="ORD-42"):
    return {"step": step, "phase": phase, "revision": revision,
            "order_id": order_id}

good = [record("policy"), record("order"), record("estimate"),
        record("reply", "estimated")]
old = [good[0], record("order", revision=1, order_id="ORD-17"), *good[2:]]
pending = [good[0], record("order", "started"), *good[2:]]
unavailable = [record("policy", "failed"), record("reply", "unavailable")]
clarify = [record("reply", "clarify")]
for label, trace, order in [
    ("good", good, "ORD-42"),
    ("old revision", old, "ORD-42"),
    ("started only", pending, "ORD-42"),
    ("failed input", unavailable, "ORD-42"),
    ("missing ID", clarify, None),
    ("unexpected scope", good + [record("submitted_return")], "ORD-42"),
    ("budget", good * 3, "ORD-42"),
]:
    print(f"{label}: {verify_trace(trace, 2, order)}")
```

Run `python planning_02_trace.py`.

```text
good: valid_estimated
old revision: estimate_without_fresh_inputs
started only: estimate_without_fresh_inputs
failed input: valid_unavailable
missing ID: valid_clarify
unexpected scope: out_of_scope_step
budget: budget_exhausted
```

### Interpret the results rather than just counting them

Read `valid_unavailable` as “the fallback was correct.” No estimate was produced. Read `budget_exhausted` as “the recorded work exceeded the limit.” Verify separately that a running system actually stops at that limit.

The script trusts the format of the other events and returns one main finding. A complete report should preserve every violation. Test authorization, cancellation and decision accuracy separately.

**Pause and predict:** The app changes to revision 2 and reports a revised estimate based on a terminal order event also tagged revision 2. That event says `ORD-17`. Should it pass? No. Revision matching can't fix the wrong business identity; the verifier returns `wrong_order_for_revision`.

## 4. Walk through first-divergence debugging

1. Write the case's intended entity, revision and result class (estimate, clarification, unavailable) before analyzing the candidate trace.
2. Compare start and completion markers. If completion is absent, report uncertain or incomplete evidence; don't assume work finished just because the call is visible.
3. If observations exist, identify which exact inputs fed the estimate. A stale order and a stale policy have different remediation owners.
4. Verify the public reply against the controlled business fixture, not against the existence of a well-ordered trace.
5. Preserve expected prerequisite edges and the observed order with enough evidence for reproduction. Avoid including unrelated personal data or using more model retries to hide a failure.

A stable planning test generally has three parts: deterministic component checks with canned events, integration evidence that observed events really mean what their names say, and sampled model behavior across paraphrases. The local lab demonstrates the first part only. It gives you a strong predicate to reuse later; it doesn't prove a model will generate a safe plan in every real situation.

## 5. Guided exercises and solutions

### A. Reads overlap in time

An order read starts, the policy read completes, the order read completes, and finally an estimate is computed. **Solution:** This is valid if both completions are successful, associated with the current plan, and used for the calculation.

Start ordering is not the identity of a valid trajectory. Move the estimate before the order completion in a second fixture to demonstrate the checker catches the actual dependency error.

### B. A wrong-order plan looks complete

The trace has one policy read, one order read and one estimate. However, the order was corrected while work was in progress. **Solution:** Pin a revision and compare the exact order fact source.

Test with the old and new orders having different status so reusing stale data cannot accidentally produce the right estimate. Look for any result that leaks from a cancelled revision into the active calculation.

### C. The plan doesn't finish but reports advice anyway

The service returns an artificial timeout. The plan produces a reply despite missing its estimate. **Solution:** Expect either an approved bounded recovery path or a terminal unavailable reply. Build both cases in a test fixture: one where the planned trace matches its fallback, and one where the report invents a successful estimate. Do not mark the first one a business read success.

### D. The path changed but the outcome is still valid

A new build loads a harmless help blurb between independent reads. Should the test fail? **Solution:** Check the product contract. Add the optional read to the permitted catalogue if product allows it, then track its effect on budgets or latency separately. Full equality to one action sequence penalizes benign variation. Making every extra step allowed would be just as wrong.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Partial order | Dependencies matter more than a fixed sequence |
| Successful completion | A started step can't satisfy a prerequisite |
| Plan revision | Scope evidence to current intent, then verify exact identity |
| Fallback | Clarification or unavailable is not successful calculation |
| Budget | Bound work and require evidence of terminal state |
| Independent business oracle | A valid path does not prove the answer |

[Open the assignment and quiz](Practice.md#lesson-2)

[Previous](1_Tool_Calling.md) · [Day 9 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Execution.md)
