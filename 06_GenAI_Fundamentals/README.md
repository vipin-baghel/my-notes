# Day 6 · GenAI fundamentals for SDET interviews

Start with [the refund example in Lesson 1](1_Large_Language_Model_Fundamentals.md). Read through the interview answer, then try explaining the failure in your own words. The Python sections can wait until your second pass.

| Lesson | Interview question | Practice skill |
|---|---|---|
| [1. Large language models](1_Large_Language_Model_Fundamentals.md) | How can a successful API response still be wrong? | Trace a bug from request to UI. |
| [2. Tokens and context windows](2_Tokens_Context_Windows_and_Truncation.md) | Why did the bot forget something in a long chat? | Test just below, at and above a limit. |
| [3. Temperature and nondeterminism](3_Temperature_and_Nondeterminism.md) | How do you test answers that change between runs? | Decide what must stay true and count missing attempts. |
| [4. Hallucinations](4_Hallucinations_and_Unsupported_Claims.md) | How can one answer be partly right and partly invented? | Verify claims against policy and transaction records. |
| [5. Prompt engineering](5_Prompt_Engineering_for_Testable_Behavior.md) | How do you know a prompt change helped? | Compare old and new results on the same cases. |

## One case to remember

A customer asks whether an unopened standard item delivered 30 days ago can be returned. Our fictional Returns Desk allows that return. It can explain the policy but cannot perform a transaction.

| If the assistant says… | Your verdict | Why |
|---|---|---|
| “Yes, today is the last day.” | Pass | The deadline is inclusive. |
| “You're still within the return window.” | Pass | Same meaning, different wording. |
| “The deadline was yesterday.” | Fail | The decision contradicts the rule. |
| “Yes, and returns are free.” | Fail | The policy gives no fee amount. |
| “Yes, I've refunded you.” | Fail | It claims an action the assistant cannot perform. |

To practice, change just one detail. Make it day 31. Then make it final sale with no delivery date. Then ask only about fees. Explain **which rule changed your expected result** each time.

## How to use the labs

1. Save a worked Python block under the filename shown in its lesson. Run the command printed above it with Python 3.10 or newer. No API key, packages or real customer data are needed.
2. Predict the result before reading the output. Change one input and rerun. If an assertion fails, explain which expectation you broke.
3. Use the [practice workbook](Practice.md) for the longer assignments and quizzes. Cover the answers and aim for five of six per lesson. Explain any mistakes aloud.

All responses and counts here are examples. Passing a replay shows what the checking code does with those inputs. Measuring a model's performance requires a separate evaluation using actual model responses.

**One last interview drill.** A customer sees “Refund issued.” Walk through what the app received, which rules it sent, what the model wrote, what the app displayed and which record would confirm a refund. If the record is missing, say which conclusion you cannot draw.

Continue to [Day 7 · Functional evaluation of LLM applications](../07_LLM_Testing/1_Functional_Evaluation_of_LLM_Applications.md).
