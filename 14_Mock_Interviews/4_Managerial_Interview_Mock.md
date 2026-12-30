# 4. Managerial and leadership mock

[Previous](3_GenAI_Quality_Scenario_Mock.md) · [Day 14 guide](README.md) · [Practice](Practice.md#lesson-4) · [All mocks](README.md)

## How do you answer a release disagreement question without overstating your role?

Use a real example for a past-tense question. Give the interviewer enough information to see what was at stake, what you personally did and how you know the result. For practice, consider a fictional team debating a release after a wrong-order failure.

| Interview situation | How to respond |
|---|---|
| “Everyone wanted to ship. What did you do?” | Explain the failing customer journey, how you reproduced it and what you recommended. |
| “Who made the final call?” | Separate your QA recommendation from the decision made by the release owner. |
| “How do you know the fix worked?” | Name a failing example that passed after the fix, a nearby control and any remaining gap. |

**Try it yourself**

You remember the defect and your fix but have no reliable percentage for the improvement. What should you say?

**Check your reasoning**

Give an observable result you can support, such as the failing replay passing after the fix, if that happened. Explain what you would measure next instead of estimating a percentage from memory.

### A sample interview answer

> In that hypothetical situation I would show the incorrect order lookup, explain the customer impact and recommend holding the affected path. I would agree on a retest with engineering and tell the release owner exactly what evidence would change my recommendation.

---

## Coached practice

Prepare one story about a test you improved and another about a difficult decision. Use the examples to rehearse structure. The 25-minute workbook round asks for your own reasoning.

**Prerequisites:** Day 13 release and leadership lessons; Day 14 coding, design and GenAI mock practice.

**Setup:** A timer and a private note file. Use genuine experience only where you can describe it truthfully. The releases, learners and incident details below are fictional. Don't copy private customer transcripts, confidential metrics, or internal screenshots into interview practice.

## 1. How to use this lesson

Prepare for the follow-up “How did you know?” Think of a specific test result, trace or review that informed your decision. Leave out confidential details.

A useful answer describes **your contribution** and **the team's outcome** separately. “I wrote validation that compared expected and observed order identity using test data.

The team owned release approval.” That is more credible than “I was responsible for everything.” If you haven't led a particular type of work, say so and describe how you'd approach it as a hypothetical. A truthful boundary is a feature, not a flaw.

| Phase | Time | Evidence to produce |
|---|---:|---|
| Build three experience cards | 15 min | Scope, personal action, supportable result |
| Coached scenarios | 20 min | Release note and coaching plan |
| Blind mock | 25 min | Five spoken/written answers plus follow-ups |
| Score and redo | 15 min | Two weaker answers rewritten |
| Prepare questions for interviewer | 5 min | Two questions you genuinely want answered |

## 2. Build cards from work you can explain

Use **situation, task, action and result** as a frame, then add a decision and a reflection. The point is not to memorize a script. It is to recall what ownership and evidence looked like in the real case so you can answer follow-up questions without stretching the truth.

| Card field | Ask yourself |
|---|---|
| Situation | Which workflow mattered, and who would notice a failure? |
| Scope | What was my responsibility, and which decisions belonged to someone else? |
| Action | What did I personally change, investigate, propose or verify? |
| Alternatives | What else could I have done, and why did I choose this method? |
| Result | What was independently observed after the action? |
| Reflection | What would I keep, adjust or measure next time? |

For one card, you could choose genuine Python/Robot Framework automation, a flaky Selenium check, REST/Postman and SQL reconciliation, or a synthetic GenAI/agent evaluation where you actually know what you verified. Use available facts only.

An observable result can be “the corrected fixture caught a mismatch the previous assertion missed,” if true. It needn't be a fabricated percentage or a claim about all customer outcomes. If you only contributed to a section, name that section instead of inflating the role.

### Coach yourself to make the claim concrete

Weak: “I improved quality a lot and made the team more efficient.”
More useful structure: “When [observable issue], I owned [bounded part]. I changed [specific behavior] because [reason]. I verified [test or outcome]; [team or release owner] made [their decision]. I didn't track [missing metric], so I would add [measurement] next time.”

**Pause and revise:** If the card's result is “the tool output looked good,” ask which independent signal supports that outcome. If none exists, say what was actually observed and limit the conclusion. If asked for a metric that wasn't measured, say you don't have one. Do not estimate a percentage during the interview unless you can explain the basis and uncertainty.

## 3. Coached warm-up A: release disagreement

**Fictional prompt:** A Friday release candidate passes 98% of checks. One required check shows the returns assistant can report the wrong status after a customer corrects an order number. Product argues rollback is easy and wants to launch. What do you do?

### Step 1: State impact without overclaiming frequency

The reported mistake is wrong order identity on a synthetic transaction, not merely awkward wording. That can be high-impact even if one case failed. The 98% figure describes the suite, not traffic, customer impact or confidence in the correction path. A rollback capability may limit exposure but cannot make a known required failure acceptable on its own.

### Step 2: Verify the narrow claim

Check exact fixture, active turn, intended order ID, independent adapter observation and final rendered status. Rule out wrong fixture or a stale test observation before asserting product cause.

Save the minimal safe evidence: build/case ID, expected and observed identifiers, timing and outcome. Do not speculate that every order correction fails. Ask whether chat and voice share the failing component before proposing independent rollback or a narrower release.

### Step 3: Offer options and a release criterion

- Hold the affected scope and ask the relevant engineering owner to fix or isolate the boundary.
- Keep a last known-good version for the affected surface only if separation is proven. If not, hold the full release rather than imply unaffected channels are independently safe.
- Recheck the critical correction case, a passing control and the exact scope the release owner intends to deploy. Require independent evidence and an agreed rollback trigger before reopening launch.

### Step 4: Communicate who decides and when

A clear answer might be: “The correction case returned the wrong synthetic order status, confirmed by independent lookup evidence. I don't yet know its frequency or whether both channels share the defect. I recommend holding the affected scope. Engineering can verify component scope and fix the correction path; the release owner can revisit once the required regression has credible evidence.”

That answer shows leadership without inventing approval authority. If the interviewer asks “what if product still launches?” explain who owns risk and note it in the release decision, escalate high-impact unresolved evidence through the team's agreed channel, and state what you will monitor or verify if explicitly authorized; do not imply you could click a rollback without ownership.

### Pause and predict

What if you cannot recover independent recorder evidence? Do not restate the issue as verified. Separate the user-visible symptom from the incomplete causal or state evidence. The release still lacks proof for a required path. State that limitation, seek the missing observation and follow the agreed policy on incomplete gates.

## 4. Coached warm-up B: coaching and a shrinking test window

**Fictional prompt:** A teammate's automated return test asserts a 200 and the pipeline stays green, yet a wrong settled amount can still pass. The regression window is reduced from two hours to 45 minutes. How can you improve quality without adding a slow, fragile suite?

### Pair on one meaningful mismatch

Ask your teammate to predict what happens if the API returns HTTP 200 with the wrong amount. Use a synthetic transaction and compare its ID and value with a trusted record.

Run the improved test against a correct and an incorrect response. Have the author explain why only one passed. Then review a related check they wrote independently.

### Prioritize based on coverage and credible cost

Keep required identity, money/state reconciliation and honest failure handling. Move long-tail presentation or paraphrase checks only if the new cadence is agreed, and retain coverage for any high-risk locale or channel.

If a critical end-to-end check exceeds budget, first see if deterministic API/state checks remove duplication while a thin user-facing proof remains. Do not classify a test as redundant only because its title shares a word with another test. Identify which distinct boundary or failure mode it detects.

### Use a neutral evidence-based coaching note

> I saw the 200 check pass on the synthetic mismatch. Let's add one assertion for the requested order and expected amount, then run the good and known-wrong fixtures. If the new pair distinguishes the outcomes, you can apply the pattern to the next return test and we'll review what the fixture proves.

This avoids telling the teammate they lack skill and gives them a concrete experiment. Ask what slowed the first attempt: unclear requirements, shared data, weak fixture design, missing review examples, or time pressure. Your job is not to rewrite every test. It is to make the better choice observable and reusable.

### Guided transfer

If a model judge and a human reviewer disagree, reproduce the disagreement on the same case definition, output, evidence and rubric version. Decide whether the judge missed an explicit criterion, the rubric was underspecified, or the case is legitimately ambiguous.

Use reviewer calibration and a held-out example before changing thresholds. A required critical outcome is not a place to lower the threshold quietly.

If a manager asks for the “time saved,” what can you offer without a historic measurement? Provide actual run times from comparable runs if available and clearly label them; otherwise cite the observed narrower assertion or reduced duplicated setup and describe the measurement you would collect going forward.

[Open the timed mock and quiz](Practice.md#lesson-4)

[Previous](3_GenAI_Quality_Scenario_Mock.md) · [Day 14 guide](README.md) · [Practice](Practice.md#lesson-4) · [All mocks](README.md)
