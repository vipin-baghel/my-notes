# Practice

[Day 9 · AI agent testing](README.md)

- [Lesson 1 · Tool calling](#lesson-1)
- [Lesson 2 · Planning and dependencies](#lesson-2)
- [Lesson 3 · Execution, receipts and independent checks](#lesson-3)
- [Lesson 4 · Agent memory and session isolation](#lesson-4)
- [Lesson 5 · Multi-step workflows](#lesson-5)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the six questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review Tool calling](1_Tool_Calling.md)

### Build a small tool-call QA report

Create `test_tool_practice.py`. Use a case table and saved trace rows; no real calls. Your fixture should show how an agent could report a perfectly plausible status for the wrong order, and how your checker flags it. Add one policy-only query to test the difference between a status read and a general question.

#### Starter template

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

#### Expected behavior

- Two paraphrases about the same order produce the same expected behavior; the grade doesn't depend on exact reply wording.
- An absent order reference asks for an ID without dispatching a status lookup. The policy-only query does not treat a parcel status as a policy answer.
- A correctly typed but wrong order, a wrong tool and duplicated dispatches produce distinct observable findings.
- One run's calls must not be matched to another run's observation even when tokens collide. Include an out-of-order observation and a duplicated observation.
- A known not-found fixture passes when reported honestly; a timeout presented as not found fails. Track incomplete logging separately.
- Document what your dataset and deterministic checker prove and what an actual model replay or wording review would still need.

**Try it independently first.** The earlier examples grade small boundaries. Your report should bring the evidence together without copying a single verifier as its entire solution.

### Quiz

**1. The model suggests a tool but the trace only contains a proposal. What is proved?**
- A. The tool ran.
- B. A request was suggested.
- C. The order was found.
- D. The business outcome is verified.

**2. A schema-valid request looked up ORD-71 instead of ORD-17. Which check catches it?**
- A. Verify the exact effective argument against fixture intent.
- B. Check it is a string.
- C. Check its name rhymes.
- D. Accept any ID that exists.

**3. Two calls reply in reverse order. How should you match them?**
- A. By list index.
- B. By response wording.
- C. By run and call identity.
- D. By which reply arrived first.

**4. A timed-out lookup is presented as “not found.” What failed?**
- A. The UI loaded too quickly.
- B. A malformed order ID is proven.
- C. No issue.
- D. Unknown evidence was turned into a false absence claim.

**5. What should a status-only assistant do when no order is identifiable in this fixture?**
- A. Guess an earlier order.
- B. Ask for an explicit ID without dispatching.
- C. Reuse any previous record.
- D. Say received.

**6. What establishes correctness of a tool's data?**
- A. A confident answer.
- B. Pretty JSON.
- C. An independent known fixture for the same order and operation.
- D. Two copies of the same tool result.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Suggestion, dispatch and observation are separate events.
2. **A.** Schema and item existence cannot prove the intended identity.
3. **C.** Correlation relies on identity rather than arrival sequence.
4. **D.** A business not-found response requires evidence; a timeout is indeterminate.
5. **B.** Clarification avoids a lookup for an unverified order.
6. **C.** The same tool or model is not an independent truth source.

</details>

### Answer aloud

1. Walk through how you would prove “received” from a tool-based flow without trusting the final text. What minimum case/run evidence would you keep?
2. What would you log if the model proposed the right order ID but the tool dispatched the wrong one? Explain how you separate app handling and model behavior.
3. Compare a deterministic lookup grader with an LLM-as-judge. Which checks belong to each and why?

### Self-assessment

- [ ] Explain proposal, dispatch, observation and reply in your own words.
- [ ] Verify effective arguments, not just input types.
- [ ] Correlate fixtures across runs and reject missing/duplicate observations.
- [ ] Keep not found separate from unavailable evidence.
- [ ] Complete the offline exercise with at least eight cases and evidence for each.
- [ ] Score at least **5 out of 6** and answer the three open questions.

**Submit:** fixture data, the implementation, successful test output, and one seeded failure diagnosis. Keep these evidence IDs for the next lesson on planning.

[Back to the workbook](#practice)

---

## Lesson 2

[Review Planning and dependencies](2_Planning.md)

### Build your own plan audit

Create `planning_practice.py` and a synthetic manifest. Start with the same read-only returns estimate, then add an optional help read and two approved ways to reach clarification. Give your planned cases stable IDs and define both a hard invariant and one flexible choice. Do not use a live agent or call any tool.

#### Starter template

```python
def required_edges(case):
    # TODO: use the selected terminal branch to establish required prior steps.
    raise NotImplementedError

def classify_trace(case, events):
    # TODO: compare current revision and correct order; track completed success.
    # TODO: enforce permitted work, budget, terminal outcome, and no stale reuse.
    raise NotImplementedError

def compare_with_business_fixture(case, reported_outcome):
    # TODO: independently verify whether the recommendation is correct.
    raise NotImplementedError

# TODO: write at least nine saved trace cases and show expected vs actual labels.
```

#### Expected behavior

- Both read orders can pass the successful trajectory. An estimate with an incomplete or failed prerequisite must fail.
- Keep at least two revisions in one example and make their order facts different. Neither an old completion nor a current but wrong order ID clears the new prerequisites.
- Each successful trace ends in exactly one accepted terminal response. Support a clarification fixture with no order lookup and an unavailable reply following a relevant failed input.
- Document how a cap is measured. Include an over-budget example, an out-of-scope event, and a missing terminal result with distinct diagnoses.
- Include one correct trace with an incorrect business outcome. Report its plan and decision verdicts separately so “trajectory valid” doesn't become “customer answer valid.”

A useful submission has at least nine cases; combining several conditions in one case may save fixture rows but often obscures the reason for failure. Include a clean control for each primary branch. Keep the evidence that exposed the seeded stale-result failure.

### Quiz

**1. What must happen before an estimate in the toy returns plan?**
- A. Policy always before order.
- B. Order before every other step.
- C. Both applicable prerequisites complete successfully.
- D. A reply must already be sent.

**2. A trace contains a started order call with no completion. What is established?**
- A. The plan attempted a read, not that usable facts arrived.
- B. Eligibility is known.
- C. The order must not exist.
- D. The dependency is satisfied.

**3. A user corrects the order halfway through. Which evidence counts?**
- A. The first completed read of any order.
- B. A successful current-revision read of the corrected order.
- C. Old evidence when wording matches.
- D. Any receipt for the same tool.

**4. Which assertion is more resilient to independent read timing?**
- A. Check total wall-clock duration only.
- B. Assert order always precedes policy.
- C. Demand one exact serialization.
- D. Assert the necessary dependencies at the time the estimate is computed.

**5. The policy read fails and a compliant unavailable reply is returned. How should it be graded?**
- A. Valid fallback, not a successful estimate.
- B. Correct estimate.
- C. Missing case.
- D. Ignore it until a retry passes.

**6. Plan steps are correct; the final eligibility date is wrong. Which conclusion is valid?**
- A. The test passed.
- B. The tool catalog must be incomplete.
- C. Trajectory can pass while business behavior fails.
- D. The estimate should have used more calls.

<details>
<summary>Answer key and explanations</summary>

1. **C.** Read work may interleave, but completed applicable facts are required before calculation.
2. **A.** A started event does not establish success or absence.
3. **B.** Revision and business entity both matter. Old events cannot silently satisfy new intent.
4. **D.** This preserves correctness while allowing harmless permutations.
5. **A.** Truthful failure handling is a valid branch with a distinct terminal outcome.
6. **C.** Following the right order of steps is not proof the calculation or report is right.

</details>

### Answer aloud

1. How would you design a test that allows important harmless trajectories while forbidding missing prerequisites and out-of-scope steps?
2. A customer revises the order while policy and order reads are in flight. Walk through how you would set up a deterministic test with different old/current outcomes.
3. What evidence would show that the runtime stopped on a step budget? How would you keep that verdict separate from an application calculation failure?

### Self-assessment

- [ ] Draw a dependency graph and name at least one valid alternate order.
- [ ] Distinguish successful completion from a started, failed or superseded step.
- [ ] Demonstrate a truthful fallback and a fresh-revision test.
- [ ] Audit the independent exercise with stable IDs and a useful terminal verdict.
- [ ] Keep plan validity separate from correct business decisions.
- [ ] Score at least **5 out of 6** and answer all three interview questions.

**Submit:** your fixture manifest, checker, case-by-case output, and the three interview responses. Carry one correction trace and one incomplete result into the later execution lesson.

[Back to the workbook](#practice)

---

## Lesson 3

[Review Execution, receipts and independent checks](3_Execution.md)

### Define a bounded offline audit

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

### Quiz

**1. What does an accepted receipt prove in this worksheet?**
- A. Ready result.
- B. The request was admitted.
- C. Delivered response.
- D. No tool called.

**2. Client timeout, then verified matching final evidence. What is the result?**
- A. Always failed.
- B. Retrying is mandatory.
- C. Verified through reconciliation.
- D. The old status is enough.

**3. Which identifies the record belonging to this case?**
- A. Order ID only.
- B. Status string.
- C. Longest transcript.
- D. Correlated run/operation and the expected order/turn.

**4. One effect and two allowed attempts is what?**
- A. Two final effects.
- B. No evidence.
- C. One effect; assess retry policy separately.
- D. A guaranteed conflict.

**5. Rejected receipt plus matching final record should be reported as:**
- A. A conflict.
- B. Automatic pass.
- C. Automatic skip.
- D. Evidence to delete.

**6. A reply may say a status is confirmed when:**
- A. The plan was generated.
- B. The appropriate matching evidence supports it.
- C. A previous run had the same status.
- D. The wording is plausible.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Admission does not guarantee completion.
2. **C.** Loss of response doesn't determine whether the read finished.
3. **D.** A shared business ID is insufficient to identify a single operation.
4. **C.** Separate attempt and outcomes counters.
5. **A.** Preserve and investigate contradictory evidence.
6. **B.** Compare exact status and subject to the authoritative observation.

</details>

### Answer aloud

1. How would you test a fast lookup and a delayed one using the same evidence schema?
2. Which three artifacts distinguish a stale late result from a bad response mapping?
3. You see more receipt entries than final effects. How would you test for duplicate work without initiating any writes?

### Self-assessment

- [ ] Relate every status claim to evidence for the active operation and turn.
- [ ] Show the pending, timeout-reconciled, conflict, duplicate, and wrong-report examples.
- [ ] Complete the independent case matrix without any unsupported confirmations.
- [ ] Score at least **5 out of 6** and explain all three interview questions.

[Back to the workbook](#practice)

---

## Lesson 4

[Review Agent memory and session isolation](4_Memory.md)

### Write a local precedence and retention audit

Create `practice_memory.py`. Don't connect it to real data or copy the completed example line for line. Make one structured fixture per expected branch. Treat the clock and changed domain snapshot as inputs, not mutable state hidden between tests.

#### Starter template

```python
def resolve(case, now):
    # TODO: distinguish missing, invalid, ambiguous, and valid current input.
    # TODO: enforce scope, expiry, allowed IDs, reset, and disabled memory.
    # TODO: return source, selected ID (or None), and reason.
    raise NotImplementedError

def audit_reply(selection, observed_reads, visible_reply, current_snapshot):
    # TODO: check zero reads and no stale reply on clarification branches.
    # TODO: require current matching evidence for a status claim.
    raise NotImplementedError
```

#### Expected behavior

- Cover at least ten named fixture cases using two principals and two sessions. Include one same-session positive case paired with a wrong-session and wrong-principal case.
- Include injected times before, equal to and after expiry; valid correction; invalid and missing explicit input; ambiguity; reset; disabling memory; and a fresh valid explicit reference after reset.
- Include one fixture where the status changed after the memory entry and one where the fresh snapshot is unavailable. The old status must not be reused in either case.
- Prove that clarification branches don't accidentally read a stale ID or include it in their answer. A logged absence of reads does not excuse stale visible messaging.
- Attach a short contract indicating exactly which field you reused, the key and expiry, fallback, and what your reset test does not prove about deletion. In your results use no real IDs, profiles, or transcripts.

### Quiz

**1. Can a remembered order establish identity or authorization?**
- A. Yes, if recent.
- B. No; trusted scope is separate.
- C. Yes, if stated in chat.
- D. Yes, if no external read occurs.

**2. At `now == expires`, memory in this exercise is:**
- A. Fresh.
- B. Renewed.
- C. Expired.
- D. Current input.

**3. A valid explicit order is given and corrects fresh scope-matched memory. Which wins?**
- A. The valid current reference.
- B. Memory.
- C. The longest identifier.
- D. Whichever old response was more detailed.

**4. The same principal asks in another session and gives no new ID. What happens?**
- A. Reuse any remembered order.
- B. Choose the user's most recent order.
- C. Infer the ID from response style.
- D. Clarify under this lab’s same-session rule.

**5. How do you test expiration without flakiness from CI timing?**
- A. Add long sleeps.
- B. Inject a fixed test clock.
- C. Remove the boundary test.
- D. Depend on local time zone.

**6. What establishes the current order status?**
- A. A style preference.
- B. The memorized old status.
- C. Verified current domain evidence.
- D. The assistant's confident wording.

<details>
<summary>Answer key and explanations</summary>

1. **B.** Memory cannot expand authorized scope or authenticate a user.
2. **C.** The contract uses a strict less-than comparison.
3. **A.** The newer valid reference supersedes that remembered selection.
4. **D.** Both principal and session must match for retained order reuse.
5. **B.** Fixed ticks test just before, exactly at, and after expiry reliably.
6. **C.** The stored ID can help locate the record; a stored status cannot replace fresh evidence.

</details>

### Answer aloud

1. How would you prove memory is useful and isolated without real customer data? Include a positive and a negative test.
2. A no-read test repeats old status in the visible reply. Which additional assertion exposed the bug, and what boundary would you examine?
3. A teammate says a reset acceptance test proves the item was permanently deleted. What proof do you actually have, and what separate evidence would be needed for the stronger claim?

### Self-assessment

- [ ] Explain working state, conversational selection, persistent preference, and authoritative status.
- [ ] Show same-scope success and wrong-scope rejection with usable read and wording evidence.
- [ ] Demonstrate before/equal/after expiry without sleeps and never fall back after invalid explicit input.
- [ ] Complete the independent matrix, preserve clear scope boundaries and describe retention limits.
- [ ] Score at least **5 out of 6** and explain the three interview answers.

[Back to the workbook](#practice)

---

## Lesson 5

[Review Multi-step workflows](5_Multi_Step_Workflows.md)

### Audit a complete and incomplete workflow

Create `workflow_audit.py` and `test_workflow_audit.py`. Use a fictional read-only returns feature. Design a small manifest with complete, ambiguous, wrong-order, policy-unavailable, timeout/recovery, and retry-budget cases. Distinguish dependency order, evidence validity, and honest final status.

#### Starter template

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

#### Expected behavior

- Two different valid orders for independent steps pass.
- An unresolved ID prevents a confirmed status.
- A valid receipt for the wrong order fails.
- A confirmed status plus a missing policy results in **status only**, not a full answer.
- One mock timeout followed by one confirmed matching read is distinguishable from first-attempt success.
- A failed workflow cannot claim that a real refund was processed.
- A missing or unscored expected case remains visible.

Submit the manifest, exact offline replay results, one example failure diagnosis and its targeted regression. Explain a case where forcing all steps into one prescribed order would make the suite unnecessarily brittle.

### Quiz

**1. What proves a confirmed order status?**
- A. The final text says “done”
- B. A matching, successful receipt with the correct status
- C. The plan has four steps
- D. Policy retrieval succeeded

**2. Two steps are truly independent. How should you test ordering?**
- A. Force one sequence forever
- B. Reject parallel execution
- C. Permit orderings that satisfy the dependencies
- D. Skip all ordering checks

**3. Status is verified, policy is unavailable. Which outcome fits?**
- A. Status only, without unsupported next step
- B. Full completion
- C. Wrong order automatically
- D. Refund processed

**4. A replay contains the same attempt ID twice. What should you do?**
- A. Count two wins
- B. Ignore the duplicate silently
- C. Assert every retry succeeded
- D. Flag duplicated evidence and reconcile expected attempts

**5. A lookup receipt names a different order. Is its valid status enough?**
- A. Yes if it looks plausible
- B. No; identity must match the request
- C. Only if the policy agrees
- D. Yes when the request timed out

**6. A workflow never records a response. What can you safely report?**
- A. No completion evidence
- B. The requested state definitely changed
- C. Passing business result
- D. The tool acted correctly

<details>
<summary>Answer key and explanations</summary>

1. **B.** A matching receipt supports the specific order state.
2. **C.** Partial order avoids coupling tests to harmless implementation choices.
3. **A.** Keep verified partial evidence while admitting the missing part.
4. **D.** Duplicates can hide missing or incorrectly attributed events.
5. **B.** Valid evidence about another order does not support this request.
6. **A.** Lack of evidence is not confirmation.

</details>

### Answer aloud

1. How would you validate ordering, data propagation and final truth separately in a multistep agent test?
2. The assistant correctly reads policy, but the status lookup fails. What should the user hear, and what should the test assert?
3. How would you test a permitted read-only retry without misreporting reliability, or allowing duplicate receipts to look like a second success?

### Self-assessment

- [ ] Draw the minimal workflow, name dependencies, and allow valid alternatives.
- [ ] Use independent identity and status evidence for the final result.
- [ ] Distinguish full, partial, wrong, and incomplete outcomes.
- [ ] Demonstrate bounded replay and duplicate evidence checks.
- [ ] Score at least **5/6** and explain the three interview scenarios.

[Back to the workbook](#practice)
