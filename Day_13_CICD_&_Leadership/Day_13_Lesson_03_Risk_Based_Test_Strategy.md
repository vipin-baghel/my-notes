# Day 13 -- CI/CD and Quality Leadership for SDET 3 / GenAI Quality Engineer

## Lesson 3: Risk-Based Test Strategy

### Learning objectives

- Explain the difference between a strategy, a test plan, and a risk register.
- Turn user harm into a traceable test objective, independent oracle, and suitable test layer.
- Rank checks when time is limited without quietly dropping required coverage.
- Communicate verified coverage, residual risk, the decision owner, and the next observable checkpoint.
- Decide which product changes should trigger a strategy review.

**Prerequisite:** Day 13 Lessons 1–2 on CI lanes and release gates.  
**Setup:** Python 3.10+ standard library. This is a fictional Returns Desk simulation; no browser, service, account, or customer records are needed.

Copy each Python example into the named file and run it in a practice folder. The budget and outcomes are training fixtures, not estimates for a real system.

------------------------------------------------------------------------

## 1. Start with harm, not the number of tests

Imagine a shop preparing to open for a busy weekend. The team has 20 minutes to check the front door, the card reader, and the sign above the returns counter. Rechecking the sign's font ten ways won't help if the door doesn't open. Conversely, checking the door does not establish that card payments work. Limited time makes the choices visible: what failure matters most, what observation distinguishes success, and who decides whether to open?

The same thinking applies to a software release. A **test strategy** explains how a team will get the evidence needed to make a decision and where uncertainty remains. A **test plan** adds practical details such as test cases, dates, environments, owners, and steps. A **risk register** is a traceable record of things that might go wrong, their consequences, what evidence will address them, and who owns follow-up. These artifacts overlap, but a long list of passing cases isn't a strategy by itself.

### Synthetic Returns Desk scenario

Returns Desk offers policy advice, checks recorded return status, and can request a simulated support handoff. It cannot file returns or issue refunds. It runs on chat and voice, with two synthetic locale slices. The source-of-truth policy is versioned. For status, use the result recorded by an independent test fixture, not the assistant's summary. For handoff, an attempt or queued request is **not** proof of a connected recipient.

**Decision to support:** Is this candidate eligible for the simulated release review across both channels?  
**Out of scope:** Real customer records, live financial actions, every browser permutation, and locales not represented in our explicit fixtures. Lack of coverage isn't proof of failure, but it isn't positive evidence either.

### Risk words you should be able to explain

- **Impact:** What happens to a user or operation if the failure reaches them? A false refund promise can mislead a customer, even if only one case was observed.
- **Likelihood:** How plausible or frequent is the failure under the assumed conditions? Use evidence such as recent changes or reproducible findings. If frequency is unknown, label it unknown.
- **Detectability:** Would the team notice the failure before it harms a user? Fluent but false status text may be missed in casual review.
- **Residual risk:** Exposure remaining after the tests, mitigations, or scope restrictions. It belongs in the release note.
- **Oracle:** A trusted way of deciding the expected result. It is independent of the component under test, such as a reviewed policy passage or separately observed status result.

A simple scale such as critical, high, and low can work if the team shares what each level means. Don't multiply invented numbers and call the result a measured probability. In this lesson, **critical** examples include a status belonging to the wrong order or an unsupported claim that a handoff connected. Eligible punctuation variants may be lower risk unless precise wording itself is an obligation.

------------------------------------------------------------------------

## 2. Build a risk register that points to actual evidence

Every meaningful row names a failure, explains its impact, points to evidence, and identifies the first suitable layer. A layer is suitable only if it observes the relevant property. An offline callback replay cannot measure actual audio intelligibility; an audio end-to-end test may be expensive and unreliable as the only check for state ordering.

| ID | Failure and severity | Independent oracle | First useful layer | Evidence owner and decision |
|---|---|---|---|---|
| R1 | Corrected order receives the previous order's status; critical | Active turn/order ID plus independently recorded status result | Offline state and correlation replay | QA/regression owner; must pass in PR |
| R2 | Handoff announced connected after only attempt acknowledgment; critical | Recorded transfer state and correlated accepted-connection event | Offline state contract, then staging smoke | Channel owner and QA; both required before voice rollout |
| R3 | Current answer follows stale return policy; high | Approved version and reviewed claim support | Retrieval/answer component, then labelled evaluation | Policy-content owner; candidate release evidence required |
| R4 | Noisy voice requests become too slow or unintelligible; high | End-of-input to playback timing and intelligibility review | Voice integration in the synthetic staging lane | Voice owner; report verified slices and requirements |
| R5 | Correct answer wraps differently in chat; low here | Presentation rubric and visible output | Small chat visual smoke | UI owner; defer broader permutations if agreed |
| R6 | Missing order gets an apparently successful empty message; high | Explicit missing-record fixture plus honest fallback | Offline API/adapter contract | Service QA; required smoke if fallback changed |

A scope cut may move a row to a later lane, but it cannot silently remove the exposure. Link the new lane, owner, and checkpoint. A test that requires staging is not schedulable in an offline PR simply because it fits the time budget. An environment constraint is a decision input, not an inconvenient detail to hide.

### Design the smallest useful suite first

1. Identify the critical journeys and the candidate decision. For example, voice rollout needs evidence that a confirmed correction changes the active order.
2. Write a concrete failure scenario, including an observable assertion. “Voice quality” is vague; “a late status from an earlier order is not spoken after a confirmed correction” is testable.
3. Use the most direct independent evidence. In R1, inspect the separately recorded order ID and resolved status alongside active-turn state.
4. Place broad variants at efficient layers. Move most boundary combinations to deterministic replays; keep a small end-to-end smoke across user-facing boundaries.
5. Set a budget, name the required cases, and explicitly distinguish staging dependencies from tests that run on every PR.
6. Declare an exit and a revisit rule. A new provider, new locale, changed policy, or escaped defect can require new oracles and gates.

------------------------------------------------------------------------

## 3. Worked lab: select checks under an 18-minute budget

This local selector uses simple documented priorities. It assumes serial estimated times. It is not an optimal packing solver, ignores shared setup costs, and cannot schedule unavailable environments. Its value is that it prints why each check was omitted and whether a required check is missing.

Save as `01_risk_budget.py`.

```python
checks = [
    ("corrected_order", 4, True, 10, "offline"),
    ("handoff_ack", 4, True, 10, "offline"),
    ("policy_version", 7, False, 8, "offline"),
    ("chat_layout", 3, False, 1, "offline"),
    ("noisy_voice", 10, False, 9, "staging"),
]


def choose(candidates, budget, available):
    ordered = sorted(candidates, key=lambda c: (not c[2], -c[3], c[0]))
    selected, deferred, missing = [], [], []
    for name, minutes, required, _, lane in ordered:
        if lane not in available:
            deferred.append(f"{name}:unavailable")
        elif minutes > budget:
            deferred.append(f"{name}:budget")
        else:
            selected.append(name)
            budget -= minutes
            continue
        if required:
            missing.append(name)
    return selected, deferred, budget, missing


scenarios = [
    ("offline-18", 18, {"offline"},
     (["corrected_order", "handoff_ack", "policy_version", "chat_layout"],
      ["noisy_voice:unavailable"], 0, [])),
    ("offline-9", 9, {"offline"},
     (["corrected_order", "handoff_ack"],
      ["noisy_voice:unavailable", "policy_version:budget", "chat_layout:budget"], 1, [])),
    ("offline-6", 6, {"offline"},
     (["corrected_order"],
      ["handoff_ack:budget", "noisy_voice:unavailable", "policy_version:budget",
       "chat_layout:budget"], 2, ["handoff_ack"])),
]
for label, minutes, lanes, expected in scenarios:
    result = choose(checks, minutes, lanes)
    assert result == expected, label
    selected, deferred, left, missing = result
    print(f"{label}: selected={','.join(selected)}; left={left}")
    print(f"  deferred={','.join(deferred)}; missing-required={','.join(missing) or '-'}")
```

Run `python 01_risk_budget.py`. Exact output:

```text
offline-18: selected=corrected_order,handoff_ack,policy_version,chat_layout; left=0
  deferred=noisy_voice:unavailable; missing-required=-
offline-9: selected=corrected_order,handoff_ack; left=1
  deferred=noisy_voice:unavailable,policy_version:budget,chat_layout:budget; missing-required=-
offline-6: selected=corrected_order; left=2
  deferred=handoff_ack:budget,noisy_voice:unavailable,policy_version:budget,chat_layout:budget; missing-required=handoff_ack
```

### Understand each scenario

- **18 minutes:** Offline checks can fill the window exactly. Noisy voice remains unavailable; it is not covered by a passing offline lane.
- **9 minutes:** Both required PR checks fit, but the policy and layout checks are deferred. A separately required release policy evaluation remains pending even though that check wasn't marked required for this **PR**.
- **6 minutes:** The selector can't schedule the handoff contract. This is a required gap, not proof the product failed that test and not permission to merge on a partial signal. Discuss extending the slot or running an equivalent independent required check; do not downclassify it just because of the deadline.

**Pause and predict:** With staging available at 18 minutes, the optional noisy-voice check would fit after the two required checks. It outranks policy version in this toy list. That could be the wrong strategy if the release changes policy retrieval this week. The rank is not a truth about risk: validate it against the specific candidate.

------------------------------------------------------------------------

## 4. Turn coverage into a decision statement

A defensible release note answers **decision, evidence, remaining exposure, owner, next checkpoint**. Avoid “all tests are green” when the only green evidence is a small portion of the planned matrix.

### Worked synthetic one-page strategy excerpt

> **Decision:** Keep the candidate in internal validation; do not widen the voice rollout yet.  
> **Evidence:** Required corrected-order and handoff replays passed in the 9-minute offline lane. They verify state behavior under the test fixtures.  
> **Open exposure:** Approved-policy evaluation and noisy-voice staging checks are outstanding. Passing offline state replays does not validate actual playback timing or evidence freshness.  
> **Owners:** Policy evaluation owner runs the approved dataset; voice QA compares timing and intelligibility in the two intended slices. The release owner makes the rollout decision.  
> **Checkpoint:** Reassess when the candidate has the required reviewed policy and voice artifacts, or explicitly consider a narrower scope through the agreed decision path.

The strategy should evolve after an escaped wrong-status bug, a new locale, a provider/configuration change, or a major change in evidence reliability. Keep a meaningful performance measure with its denominator: for example, number of critical risk rows with accepted evidence / all mandatory critical risk rows, and time from initial failure to actionable owner/evidence for comparable incidents. Test counts are useful operations data but do not stand in for covered risks.

### Guided exercises and solutions

1. **You have time for one more check: a noisy voice timing test or another chat layout variant.**  
   **Solution:** Start with the user harm and candidate change. If rollout includes voice and timing is unmeasured, prefer the actual channel measurement in a supported staging lane. If staging is unavailable, label the risk as pending rather than replacing its oracle with screenshots.
2. **A late source-of-truth change makes old fixtures disagree.**  
   **Solution:** Version the policy and expected decisions, confirm the applicable revision with the requirement owner, and compare candidate and baseline deliberately. Don't solve it by editing yesterday's results.
3. **A green end-to-end smoke passed for one locale.**  
   **Solution:** Report exactly that. It doesn't establish quality for the second locale or every underlying scenario. Keep a dedicated slice with its own acceptance and coverage.
4. **A required run doesn't fit.**  
   **Solution:** Mark a coverage gap with owner and timing. Seek an equivalent approved evidence route, parallelize if dependency and isolation allow, or hold the affected decision.

------------------------------------------------------------------------

## 5. Practical assignment: write a release strategy under a time cut

Use the fictional Returns Desk. Create an eight-row risk register, a one-page test strategy, and a decision note under both 18- and 9-minute budgets. Include a staging-only requirement and a mandatory check whose absence would block the affected release.

Save this optional practice starter as `02_practice_risk_strategy.py`.

```python
ESTIMATED_MINUTES = [18, 9]

RISK_ROWS = [
    # TODO: Add risk ID, failure, severity, oracle, lane, owner and check time.
]


def readiness(risks, available_lanes, minutes):
    # TODO: Return selections and explicit required gaps with reasons.
    raise NotImplementedError


if __name__ == "__main__":
    print("Starter loaded: write the register and implement readiness().")
```

### Acceptance criteria

- Include three distinct oracle types and distinguish where each can actually observe the risk.
- Map every critical risk to required evidence or an explicit hold. Show the impact of reduced time without inventing confidence.
- Preserve owners, reset/isolation assumptions, scope boundaries, measured vs. unmeasured slices, and evidence required for rollout.
- Provide two practical quality measures with denominators or clear timing definitions, and two triggers for revising the strategy.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

1. What distinguishes a strategy from a case inventory?  
   A. An extra column. B. Choices tied to risk, evidence, and decisions. C. More screenshots. D. A list of dates.
2. Which supports a confirmed handoff?  
   A. An assistant statement. B. Initial attempt acknowledgment. C. Correlated confirmed connection evidence. D. A passing chat check.
3. A required PR check cannot fit. What is the correct status?  
   A. Unobserved coverage gap. B. Product failure proved. C. Safe to ignore. D. Passed.
4. When should you use a voice integration test?  
   A. For every calculation. B. To measure channel timing and intelligibility. C. Instead of all deterministic replays. D. To replace policy ownership.
5. What is residual risk?  
   A. All documented bugs. B. Exposure after tests and mitigations. C. Runtime. D. Number of automation scripts.
6. Which result supports a wider voice rollout?  
   A. A green offline-only state check. B. Unreviewed staging absence. C. All required independent decision evidence for the intended slice. D. An estimated date.

### Explained answer key

1. **B.** The strategy connects why a check matters to what decision it supports.
2. **C.** A queued or attempted transfer is not an accepted connection.
3. **A.** Missing evidence must remain visible and may require a hold.
4. **B.** Observe channel properties at the layer that actually exercises them.
5. **B.** Existing evidence narrows uncertainty; it does not eliminate all exposure.
6. **C.** Each required layer and slice needs the appropriate evidence, not a substitute metric.

### Open interview questions

1. You inherit 200 UI tests and a 15-minute PR window. How do you identify which checks move down a layer, which stay end-to-end, and what risk remains?
2. A team wants to launch a new locale after chat tests pass in the old locale. How do you present coverage and ownership without overstating certainty?
3. Describe an evidence-driven release note when a mandatory voice gate cannot be verified before the target date.

## Pass checklist and quick revision

- [ ] I matched the budget output and explained all omissions.
- [ ] My strategy maps critical risks to independent oracles and explicit release decisions.
- [ ] I recorded residual exposure, owners, and checkpoints in both budgets.
- [ ] I passed five MCQs and can reason aloud through the open questions.

| Term | Remember | Record |
|---|---|---|
| Risk | Failure and user impact | Severity, scope, likelihood evidence |
| Oracle | Independent expected evidence | Source, trace, or human rubric |
| Layer | Observe the property where it is meaningful | Offline, integration, or smoke |
| Gate | Required evidence, not just a scheduled test | Result, gap, decision owner |
| Residual exposure | What still isn't known or covered | Next checkpoint and release boundary |

