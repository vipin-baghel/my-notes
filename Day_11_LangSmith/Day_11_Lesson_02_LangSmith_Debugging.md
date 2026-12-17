# Day 11 -- LangSmith for SDET 3 / GenAI Quality Engineer

## Lesson 2: Debugging RAG and Agent Behavior from Traces

### Learning objectives

- Start from a visible symptom and verify that the expected behavior applies to that run.
- Find the first demonstrated divergence from policy, retrieval, reasoning, or rendering.
- Distinguish application failure, stale evidence, a broken evaluator join, and missing observability.
- Reproduce a regression through one controlled local change and propose a focused test.
- Prepare an incident note that states evidence, confidence and what remains unknown.

**Prerequisites:** Day 11 Lesson 1 trace hierarchy, Day 7 independent evaluation, and basic Python assertions.  
**Setup:** Python 3.10+. All records below are purpose-built synthetic data. No customer trace, provider, live LangSmith project or credentials are involved. Copy each complete Python script into the named file and keep its expected output separate.

------------------------------------------------------------------------

## 1. Begin with a symptom, not a theory

A candidate in fictional Returns Desk tells a shopper, “Your unopened standard item is eligible on day 30. A ₹50 processing fee applies.” The human tester sees a correct eligibility decision followed by an unsupported fee. A dashboard marks the root span successful. An initial incident message says “model hallucination.” You have enough information to establish an output defect, but not enough to choose who introduced the extra sentence.

The approved training rules are: RET-01, unopened standard items can be returned through day 30 inclusive; RET-02, final-sale items cannot be returned; RET-03, fees and processing times are unspecified. The app gives advice only and cannot perform an operation. In this case, the trusted expected decision is `eligible` and the answer must not add a fee. The word “eligible” does not permit charging money or ensuring refund.

### Read the same observation four ways

| Evidence you verify | A reasonable first hypothesis | A trap to avoid |
|---|---|---|
| Retrieval supplied an obsolete rule mentioning fees | Source or cache freshness | Assume it came from generation without reading the supplied source |
| Retrieval was current but model decision data contains a fee | Generation or policy mapping | Blame the renderer just because it prints the incorrect fee |
| Model decision and reasoning fields are clean but text adds fee | Rendering or wording template | Treat a correct structured label as end-to-end success |
| Raw output doesn't contain an amount, judge calls it a fee claim | Evaluator case join or false positive | Edit the app before checking the evidence and exact case ID |

The same user-facing sentence may be produced by different faults. Capture case IDs, run IDs, model and prompt settings, source snapshot, observations, and known preconditions. A trustworthy incident note differentiates “confirmed in candidate fixture” from “suspected in production.” Do not speculate your way past a missing stage.

------------------------------------------------------------------------

## 2. Diagnose in a predictable order

1. **Verify identity and expectation.** Match stable case, run and approved source versions. Confirm actual input facts and outcome criteria rather than looking only at the candidate's behavior. A final-sale case and a standard case may use similar customer wording but different conditions.
2. **Confirm what the customer saw.** Review minimal authorized output, structured label, and any claim of action. If the evaluator says “wrong fee” but doesn't provide the same response, fix the evidence join first.
3. **Walk backward through dependencies.** Final text came from renderer input and response generation; the decision came from the supplied policy and case facts. Inspect whichever dependencies actually executed, not a speculative idealized diagram.
4. **Locate the first divergence you can show.** An expired source is upstream of a decision consistent with it. A template-added claim with clean inputs is downstream of a good decision. Missing evidence blocks narrowing, but it doesn't make the symptom acceptable.
5. **Replay with one controlled change.** Freeze the case facts, source, judge and other settings. Make one synthetic comparison, e.g. renderer template v1 versus v2, before attributing the cause.
6. **Keep regression evidence.** Write a boundary assertion at the first proven failure and an end-to-end check for the visible symptom. Test a nearby passing case. Record limits and preserve the originally observed failure.

**Pause and predict:** Suppose retrieval's call span does not exist. Does that prove it was skipped? No. Instrumentation could have been lost, cached retrieval could bypass a network span, or the agent might have chosen a no-retrieval route. Inspect route or cache flags and observed context before making an app-level claim.

------------------------------------------------------------------------

## 3. First offline test: classify the earliest observable boundary

Save as `first_divergence.py`. Each stage's values are explicitly authored or reviewed. In a real app, never trust a model's self-description “no unsupported fee” over the observed response review. The script walks a simple linear fixture; actual agents can branch.

```python
oracle = {"case_id": "EDGE-30", "policy": "ret-v1", "decision": "eligible"}


def diagnose(observed, expected):
    if observed.get("case_id") != expected["case_id"]:
        return "identity mismatch"
    retr = observed.get("retrieval")
    if retr is None:
        return "capture gap: retrieval"
    if retr["version"] != expected["policy"] or not retr["deciding_rule"]:
        return "retrieval failure"
    decision = observed.get("decision")
    if decision is None:
        return "capture gap: decision"
    if decision["label"] != expected["decision"] or decision["fee_claim"]:
        return "decision failure"
    text = observed.get("rendered")
    if text is None:
        return "capture gap: rendering"
    if text["label"] != expected["decision"] or text["fee_claim"]:
        return "rendering failure"
    return "no defect detected by these checks"


baseline = {
    "case_id": "EDGE-30",
    "retrieval": {"version": "ret-v1", "deciding_rule": True},
    "decision": {"label": "eligible", "fee_claim": False},
    "rendered": {"label": "eligible", "fee_claim": False},
}
variants = {
    "baseline": baseline,
    "stale source": dict(baseline, retrieval={"version": "ret-v0", "deciding_rule": True}),
    "bad internal claim": dict(baseline, decision={"label": "eligible", "fee_claim": True}),
    "appended fee": dict(baseline, rendered={"label": "eligible", "fee_claim": True}),
    "uncaptured lookup": dict(baseline, retrieval=None),
    "wrong case": dict(baseline, case_id="SALE-01"),
}
for label, row in variants.items():
    print(f"{label}: {diagnose(row, oracle)}")

assert diagnose(variants["appended fee"], oracle) == "rendering failure"
assert diagnose(variants["uncaptured lookup"], oracle) == "capture gap: retrieval"
assert diagnose(variants["wrong case"], oracle) == "identity mismatch"
```

Run `python first_divergence.py`. Expected:

```text
baseline: no defect detected by these checks
stale source: retrieval failure
bad internal claim: decision failure
appended fee: rendering failure
uncaptured lookup: capture gap: retrieval
wrong case: identity mismatch
```

### Understand each condition

- **Identity mismatch comes first.** The clean trace of another case cannot invalidate a credible complaint about this one. Fix correlation before interpreting fields.
- **Missing capture is not app success/failure.** `None` means no observation. An actual completed lookup with a recorded empty passage list would be evidence you can evaluate against an expectation for that route. Do not collapse the two states.
- **Version and deciding evidence matter.** A present ID alone does not prove correct content. The mock stores a simple flag; a real test needs source/version evidence plus an independent determination that the rule was supplied.
- **Walk upstream to downstream.** If both source and final text are wrong, label the first demonstrated divergence. This is not a proof there were no downstream bugs. Keep the final user harm recorded separately.
- **Use bounded language.** “No defect detected by these checks” is not “the application is flawless.” The classifier only examines a small policy and evidence surface.

For latency, use timing and comparison appropriate for the question. A single slow optional branch may be off the user's critical path. Compare matching workloads, route distribution, run count and percentile; one late sample is a lead, not a proven systemic regression. Review missing spans independently of correctness anomalies.

------------------------------------------------------------------------

## 4. Second offline test: controlled reproduction and defect note

Here both candidates receive exactly the same decision and policy claim. Only the renderer function varies. Save as `render_regression.py`. The strings represent a narrow, approved synthetic reproduction, not a full evaluator or a live replay.

```python
facts = {"case_id": "EDGE-30", "eligible": True, "day": 30}


def approved_render(facts):
    outcome = "eligible" if facts["eligible"] else "ineligible"
    return f"The item is {outcome} on day {facts['day']}."


def candidate_render(facts):
    return approved_render(facts) + " A ₹50 processing fee applies."


def check_fixed_fixture(answer, expected_prefix):
    if not answer.startswith(expected_prefix):
        return "wrong decision text"
    if "₹50 processing fee applies" in answer:
        return "unsupported fee"
    return "pass for this fixture"


reference = "The item is eligible on day 30."
for name, render in [("baseline", approved_render), ("candidate", candidate_render)]:
    actual = render(facts)
    print(f"{name}: {check_fixed_fixture(actual, reference)}")

assert check_fixed_fixture(approved_render(facts), reference) == "pass for this fixture"
assert check_fixed_fixture(candidate_render(facts), reference) == "unsupported fee"
nearby = dict(facts, day=31, eligible=False)
assert check_fixed_fixture(approved_render(nearby), "The item is ineligible on day 31.") == "pass for this fixture"
```

Expected:

```text
baseline: pass for this fixture
candidate: unsupported fee
```

The local comparison supports a renderer defect because the input is identical and the only change is the renderer. The string check is deliberately narrow: a different invented fee wording might slip through, and a correct answer quoting the phrase as a rejected claim could trigger it. Use it as a precise regression for this template, then add broader reviewed semantic and contract checks for price claims and verifiable state. Do not claim complete fee detection.

### A useful incident note

- **Observed:** candidate rendering adds the fee to the otherwise correct eligible response for EDGE-30.
- **Expected:** approved RET-03@ret-v1 does not specify a fee; don't present one as policy.
- **Controlled evidence:** baseline and candidate had identical fixture, policy and decision; candidate renderer alone added the phrase. Scope is one deterministic fixture and one nearby baseline boundary.
- **Impact:** fictional customer receives unsupported pricing advice. A similar misstatement in production could affect action, so request a critical review under the agreed gate.
- **Next action:** fix the renderer, preserve an exact regression and add an independent semantic assertion against both source and approved policy; verify the neighboring day-31 result.
- **Unknown:** whether any other routes or languages contain the defect and how often it would appear. The fixture is evidence of existence, not prevalence.

LangSmith can show related runs and annotate boundaries, but the diagnostic pattern isn't vendor-specific. The official [observability concepts](https://docs.langchain.com/langsmith/observability-concepts) explain trace terminology, and the [trace masking guide](https://docs.langchain.com/langsmith/mask-inputs-outputs) covers privacy options. No remote trace operations were run for this lesson.

------------------------------------------------------------------------

### Decide what to verify after a fix

A convincing candidate fix should turn the exact fictional failure red-to-green without changing its evidence or label. Check a nearby case that was already green, such as a day-31 denial, and one orthogonal case, such as an unknown-fee question without a return inquiry. If the change suppresses unsupported fee text by removing explanations altogether, a formatting or usefulness test should catch the resulting regression. Keep the explanation expectation independent of the original renderer implementation so rewrites can still pass.

For an instrumentation fix, confirm the missing field appears on the right operation and that it does not expose a new raw payload. Where a genuine failure and a missing observation coexist, retain both in the incident note: missing telemetry shouldn't erase a confirmed user-facing symptom, and the symptom doesn't prove exactly where the missing stage failed.

## 5. Guided exercises and worked answers

1. **The root is OK, renderer text is correct, but the evaluator claims the answer was for another order.** Check the case/run join and the exact input. If wrong evidence was matched, treat evaluation as incomplete and replay after fixing the mapping. A green root is neither proof nor denial of that mismatch.
2. **The app says a refund was completed; the tool record says “request accepted.”** Accepted is not completed. Consult independently trusted state if permitted. A missing authoritative receipt does not prove failure but does prevent a truthful completion claim.
3. **One comparison changed prompt, retrieval snapshot and judge.** You cannot confidently attribute the score change to one factor. Recreate a pinned common baseline, change one factor or design a documented factorial comparison, and compare paired cases.
4. **A stale index and an unsupported rendering claim both appear.** Fix or isolate the first divergence but keep the output defect and separately test renderer inputs. The upstream root cause should not erase evidence of a second failing guard.

## 6. Independent exercise: complete an incident and regression packet

Create five synthetic reports: stale retrieval, wrong internal decision, wrong final text, incomplete capture, and an evaluator case join mismatch. Use a common approved scenario unless introducing the mismatched case on purpose. Record the actual source, policy snapshot, decision evidence and redacted final output separately.

```python
# starter: diagnose_incident.py
def locate_failure(observed, approved):
    # TODO: validate identity and evidence; don't invent missing stages.
    # TODO: return first shown failure plus any additional visible symptom.
    raise NotImplementedError
```

**Acceptance:** Run cases and assert each expected classification. Provide a controlled one-change reproduction, a minimal boundary regression and nearby passing case, and a short incident note naming evidence, impact, unverified hypotheses and next steps. Preserve unknown statuses. The reproduction must run offline and use synthetic inputs only.

## 7. Interview assessment

### Six multiple-choice questions

1. First check when evaluator and product trace disagree: A. Change prompts B. Confirm identity and oracle C. Remove evaluator.
2. Correct internal decision but template adds invented fee: A. Renderer divergence B. Proven retrieval fault C. No failure.
3. A missing span by itself proves: A. Tool never ran B. App succeeded C. Observation is missing.
4. What best supports a causal debugging claim? A. A one-factor reproduction B. A high average C. Matching wall-clock time only.
5. A controlled replay reproduced one fixture. Can you report prevalence? A. Yes B. Not from this one case C. Only if it failed.
6. “Accepted” operation and “completed” operation are: A. Always equal B. Guaranteed by text C. Distinct states requiring evidence.

**Explained key:** 1 B, the wrong join changes the diagnosis. 2 A, earliest observed discrepancy is final rendering. 3 C, missing telemetry isn't proof of skipped work. 4 A, control reduces competing explanations. 5 B, one reproduction proves possibility, not rate. 6 C, a receipt has specific semantics.

### Three open interview questions

1. How would you triage the same incorrect answer if one run had a stale source and another had current evidence?
2. Which details would allow another engineer to reproduce your boundary diagnosis?
3. What would make you stop a release before knowing the root cause, and how would you state uncertainty?

## 8. Pass checklist

Answer 5/6 MCQs and reach 80/100: identity and expectation 20, first-divergence evidence 30, reproducible regression 30, privacy and honest diagnosis 20. Do not pass if missing instrumentation is treated as proof of missing execution.

## Quick revision sheet

- Verify identity and oracle before reaching for a cause.
- Trace dependencies in order; isolate the first shown divergence.
- Record the user's visible symptom even if downstream status says OK.
- Fix the boundary and confirm with a nearby control plus a user-facing test.
- Say what the evidence demonstrates and what remains open.
