# Practice

[Day 13 · CI/CD and quality leadership](README.md)

- [Lesson 1 · CI/CD integration for QA](#lesson-1)
- [Lesson 2 · Release gates and rollback](#lesson-2)
- [Lesson 3 · Risk-based test strategy](#lesson-3)
- [Lesson 4 · Mentoring, triage and quality leadership](#lesson-4)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the six questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review CI/CD integration for QA](1_CI_CD_Integration_for_QA.md)

### Build a CI evidence plan locally

Use only synthetic tests and saved XML strings. Keep any YAML as a file to review, not a workflow to publish. Define a four-case manifest for your offline returns suite and a separate slower regression lane.

#### Starter template

```python
def audit_local_run(exit_code, reports, required_ids):
    # TODO: distinguish setup/collection failure from product test failure.
    # TODO: count each required identifier before indexing it.
    # TODO: list missing, duplicate, and non-passing evidence.
    # TODO: keep the original status even if artifact extraction succeeds.
    raise NotImplementedError

# TODO: build green, red, empty-selection, and incomplete-report fixtures.
# TODO: include a first failure followed by a diagnostic rerun.
# TODO: write one paragraph assigning tests to PR vs scheduled lanes.
```

**Expected behavior:** Matching required passes yield confirmed green. A failed assertion stays red with its evidence even if artifact extraction works. An empty selection or incomplete report isn't confirmed green. A rerun adds context without rewriting the first observation. Document which command and fixture version should appear in each report.

### Quiz

**1. What does continuous delivery aim to keep ready?**
- A. A verified releasable candidate
- B. A deployment for every passing test
- C. A report with no case IDs
- D. A staging service operated by every PR test

**2. The test step fails, but evidence upload succeeds. What should be visible?**
- A. A completely green job
- B. A failed test and its available evidence
- C. Only upload status
- D. No diagnostic output

**3. In normal pytest reporting, what does exit code 5 mean?**
- A. All tests passed
- B. Two tests failed
- C. No tests collected
- D. A release was withheld

**4. Why record the selected case IDs?**
- A. To remove all skips
- B. To make hosted runners run faster
- C. To replace pass/fail outcomes
- D. A status and test count can hide missing or duplicated cases

**5. A test only fails when workers run together. What do you inspect early?**
- A. Shared mutable fixtures and resource ownership
- B. Release naming alone
- C. Artifact encryption key length
- D. Whether tests have enough comments

**6. Which belongs in the fast PR lane when it is both quick and critical?**
- A. Releasing the product
- B. A deterministic synthetic test for an unsupported success claim
- C. Every possible long-running model evaluation
- D. Only a manual screen recording

<details>
<summary>Answer key and explanations</summary>

1. **A.** Continuous delivery prepares the candidate; deployment is a separate action.
2. **B.** Evidence preservation must not change the original test outcome.
3. **C.** No collection is different from a clean run.
4. **D.** Coverage and result are separate dimensions.
5. **A.** Sharing can make outcomes depend on ordering or parallel execution.
6. **B.** It catches a meaningful bug early without an external dependency.

</details>

### Answer aloud

1. Which tests would you include in a fast PR run, a nightly run, and a release candidate review? Explain what risk each lane covers.
2. Walk through a green local run and a CI run that produces no test cases. How would you diagnose the mismatch without ignoring the exit status?
3. A failure passes on retry. How would you preserve evidence and decide whether it was fixture, infrastructure, or product behavior?

### Self-assessment

- [ ] Differentiate integration, delivery, and deployment.
- [ ] Explain the synthetic test command, return code, and report separately.
- [ ] Detect missing and skipped cases without counting them as passing.
- [ ] Complete four practice fixtures and explain first-failure preservation.
- [ ] Score at least **5 of 6** and answer all three interviews.

**Submit:** Local code, fixture results, and your one-page CI lane/evidence plan before Lesson 2: Release Gates and Rollback.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Release gates and rollback](2_Release_Gates_and_Rollback.md)

### Design the release scorecard

Use only synthetic records. Define three must-pass checks and two required slices. Build one candidate report with all evidence and three reports that demonstrate a verified hard failure, incomplete evidence, and a pooled score that hides a failing slice. Add a written, nonexecuting recovery recommendation.

#### Starter template

```python
def evaluate(candidate, baseline, required_cases, required_slices):
    # TODO: validate case identity, uniqueness, and paired coverage.
    # TODO: find known blockers without erasing other evidence gaps.
    # TODO: evaluate candidate floor and baseline drop for every required slice.
    # TODO: return a disposition and separate inspectable reasons.
    raise NotImplementedError

def recovery_note(observations):
    # TODO: name a trigger, owner, compatible recovery option,
    # and independent version/behavior confirmation criteria.
    raise NotImplementedError
```

**Expected behavior:** Green passes only with sufficient paired evidence. A known critical failure blocks even if overall score and other slices look healthy. Missing slices or invalid/duplicate terminal evidence are inconclusive unless a verified blocker already applies. Calculate the candidate floor and allowable drop at exact boundaries. The recovery note states what has been observed, what would be recommended, and what proves recovery; it never claims to have performed an action.

### Quiz

**1. What should happen after a verified critical wrong-order result?**
- A. Block according to the hard rule
- B. Add more passing cases to dilute it
- C. Mark it skipped
- D. Treat it as a warning without review

**2. Why pair baseline and candidate cases?**
- A. To count every positive case twice
- B. To make the score comparison use the same case identities
- C. To ignore failed slices
- D. To avoid retaining a manifest

**3. Baseline is 96% and candidate is 92%. What's the drop?**
- A. Two points
- B. Three points
- C. Four percentage points
- D. Fifty percent

**4. Voice was required but never evaluated. No known critical failure exists. What is the appropriate decision?**
- A. Pass
- B. Confirmed product failure
- C. Rollback executed
- D. Inconclusive

**5. Can two duplicate terminal rows be mapped to a single result without an audit?**
- A. Yes, last row always wins
- B. No; preserve and reconcile the conflicting evidence
- C. Yes, if there are exactly two
- D. Yes, if the score is above 90%

**6. What verifies recovery better than the rollback request alone?**
- A. Observing the expected recovered version and a passing independent behavior check
- B. A successful message saying “requested”
- C. The original candidate's pooled score
- D. A chart without case IDs

<details>
<summary>Answer key and explanations</summary>

1. **A.** A verified hard failure cannot be averaged away.
2. **B.** The same case IDs support an interpretable comparison.
3. **C.** Subtract the two percentages as points; this exceeds the practice limit.
4. **D.** Missing evidence isn't a pass or a confirmed product defect.
5. **B.** Reconcile terminal/attempt records rather than overwriting.
6. **A.** It proves more than submission or deployment status alone.

</details>

### Answer aloud

1. A candidate improves overall but regresses in one required slice. How do you justify your decision to an engineering lead?
2. What paired evidence and human review would you ask for if an evaluator score moves near a threshold?
3. Write a dry-run response to a confirmed critical canary error. Who should own the next decision, and what evidence would establish recovery?

### Self-assessment

- [ ] Distinguish pass, verified block, inconclusive, and nonblocking warning.
- [ ] Demonstrate a pooled result that hides a failing slice.
- [ ] Verify exact boundaries with comparable denominators and case identity.
- [ ] Keep the known failure and evidence gaps separately in the scorecard.
- [ ] Provide a nonexecuting recovery plan and independent confirmation criteria.
- [ ] Score at least **5 of 6** and answer all three interview prompts.

**Submit:** The scorecard code, synthetic outcomes, and your go/hold and dry-run recovery notes.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Risk-based test strategy](3_Risk_Based_Test_Strategy.md)

### Write a release strategy under a time cut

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

#### Acceptance criteria

- Include three distinct oracle types and distinguish where each can actually observe the risk.
- Map every critical risk to required evidence or an explicit hold. Show the impact of reduced time without inventing confidence.
- Preserve owners, reset/isolation assumptions, scope boundaries, measured vs. unmeasured slices, and evidence required for rollout.
- Provide two practical quality measures with denominators or clear timing definitions, and two triggers for revising the strategy.

### Quiz

**1. What distinguishes a strategy from a case inventory?**
- A. An extra column.
- B. Choices tied to risk, evidence, and decisions.
- C. More screenshots.
- D. A list of dates.

**2. Which supports a confirmed handoff?**
- A. An assistant statement.
- B. Initial attempt acknowledgment.
- C. Correlated confirmed connection evidence.
- D. A passing chat check.

**3. A required PR check cannot fit. What is the correct status?**
- A. Unobserved coverage gap.
- B. Product failure proved.
- C. Safe to ignore.
- D. Passed.

**4. When should you use a voice integration test?**
- A. For every calculation.
- B. To measure channel timing and intelligibility.
- C. Instead of all deterministic replays.
- D. To replace policy ownership.

**5. What is residual risk?**
- A. All documented bugs.
- B. Exposure after tests and mitigations.
- C. Runtime.
- D. Number of automation scripts.

**6. Which result supports a wider voice rollout?**
- A. A green offline-only state check.
- B. Unreviewed staging absence.
- C. All required independent decision evidence for the intended slice.
- D. An estimated date.

<details>
<summary>Answer key and explanations</summary>

1. **B.** The strategy connects why a check matters to what decision it supports.
2. **C.** A queued or attempted transfer is not an accepted connection.
3. **A.** Missing evidence must remain visible and may require a hold.
4. **B.** Observe channel properties at the layer that actually exercises them.
5. **B.** Existing evidence narrows uncertainty; it does not eliminate all exposure.
6. **C.** Each required layer and slice needs the appropriate evidence, not a substitute metric.

</details>

### Answer aloud

1. You inherit 200 UI tests and a 15-minute PR window. How do you identify which checks move down a layer, which stay end-to-end, and what risk remains?
2. A team wants to launch a new locale after chat tests pass in the old locale. How do you present coverage and ownership without overstating certainty?
3. Describe an evidence-driven release note when a mandatory voice gate cannot be verified before the target date.

### Self-assessment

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

[Back to the workbook](#practice)

---

## Lesson 4

[Review Mentoring, triage and quality leadership](4_Mentoring_and_Quality_Leadership.md)

### An attempted handoff is not a connected handoff

The fictional assistant said “I connected you” even though the fixture records only an accepted request to enter a queue. Prepare a coaching note, five-minute pairing plan, local trace check, and brief recommendation. The learner should own the neighboring fixture for a failed or cancelled handoff.

Save the optional starter as `02_practice_handoff_coaching.py`.

```python
CURRENT_ATTEMPT = "transfer-2"
KNOWN_CASES = [
    # TODO: Add accepted-queue, confirmed connection, and old-attempt fixtures.
]

def check_connection_claim(current_attempt, trace, displayed_claim):
    # TODO: Use the independently recorded state and current attempt.
    # TODO: Keep a requested transfer separate from a confirmed connection.
    raise NotImplementedError

if __name__ == "__main__":
    print("Starter loaded: implement the check and write your coaching notes.")
```

#### Acceptance criteria

- Demonstrate a known false green with an attempted or queued transfer and a correct confirmed fixture with matching correlation.
- Give feedback as observation, impact, and concrete next action. Put the learner in control of the adjacent scenario.
- Write a fact-first triage record with evidence, one falsifiable hypothesis, owners, and exit condition.
- Provide a short recommendation acknowledging whether chat or other slices were measured and who owns rollout.
- Write a truthful interview story using **situation, your task, your action, evidenced result**. Name what you personally owned and what another teammate owned. Include a realistic observable follow-up measure.

### Quiz

**1. Which feedback contains a clear next step?**
- A. “More tests.”
- B. “Be thorough.”
- C. “Compare the active order and independent lookup; add a mismatched-ID fixture.”
- D. “Use my style.”

**2. A reply matches the old order perfectly. What makes it still wrong?**
- A. Formatting.
- B. It does not match the active attempt and confirmed order.
- C. Too few words.
- D. The old trace must be fake.

**3. What should lead initial triage?**
- A. An observed failure and evidence.
- B. An individual blame statement.
- C. An unverified root cause.
- D. Last retry only.

**4. Who should write the next practice scenario?**
- A. The mentor secretly.
- B. Nobody.
- C. The learner, with an agreed review.
- D. A release dashboard.

**5. A valid-looking sentence says a transfer connected; evidence shows only attempt acknowledgment. What is confirmed?**
- A. Connection.
- B. The request was attempted or acknowledged, not connected.
- C. Successful escalation.
- D. A system-wide outage.

**6. Which makes an honest interview result?**
- A. A guessed percentage.
- B. Claiming team ownership as yours.
- C. A relevant result you can substantiate with your role.
- D. Taking credit for an unverified deployment.

<details>
<summary>Answer key and explanations</summary>

1. **C.** The learner can implement and demonstrate a concrete independent check.
2. **B.** A valid past state is not evidence for the user's current request.
3. **A.** Record what happened, then test possible explanations.
4. **C.** Ownership transfer is the point of mentoring; review provides guardrails.
5. **B.** Attempt acknowledgment and connected state are different evidence.
6. **C.** Specific verified contributions are strong without inflated titles or invented metrics.

</details>

### Answer aloud

1. A tester wrote an assertion that matches plausible text but ignores independently recorded state. How do you coach them without taking their work away?
2. How do you lead triage when a new wrong-order case has one confirmed trace and uncertain frequency?
3. Describe how you would communicate a rollout hold and the exact evidence needed to reconsider, while distinguishing your own role from the release owner's.

### Self-assessment

- [ ] I reproduced all three local outcomes and explained the false green.
- [ ] I wrote a coaching loop that leaves the learner owning the next check.
- [ ] My triage notes separate observations, hypotheses, owners, and evidence still missing.
- [ ] My decision note and interview story do not overclaim results, scope, or authority.
- [ ] I answered at least five MCQs and can discuss the three open questions.

| Topic | Remember | Evidence |
|---|---|---|
| Mentoring | Model, pair, hand off ownership, review | Learner independently applies technique |
| Feedback | Observation, impact, next action | Exact assertion, consequence, practical change |
| False green | Passing test despite wrong behavior | Independent record and known-bad replay |
| Triage | Fact, hypothesis, unknown, owner | First failure and correlated observations |
| Release communication | Decision, impact, evidence, owner, checkpoint | Explicit exit conditions and coverage boundary |
| Interview integrity | Personal action is not team-wide outcome | Verified contribution and honest result |

[Back to the workbook](#practice)
