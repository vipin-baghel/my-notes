# Day 7 · LLM testing

[Previous day](../06_GenAI_Fundamentals/README.md) · [Next day](../08_DeepEval/README.md) · [Practice workbook](Practice.md)

Start with an approved returns policy. You will test a decision, check the facts behind it, spot an omitted question and compare two versions of the same assistant.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. Functional evaluation of LLM applications](1_Functional_Evaluation_of_LLM_Applications.md) | A chatbot returns HTTP 200. How do you decide whether it passed? | [Lesson 1](Practice.md#lesson-1) |
| [2. Groundedness and citation verification](2_Groundedness_and_Citation_Verification.md) | Can a correct citation point to a made-up promise? | [Lesson 2](Practice.md#lesson-2) |
| [3. Answer relevance and completeness](3_Answer_Relevance_and_Completeness.md) | Can an answer be accurate and still fail the customer? | [Lesson 3](Practice.md#lesson-3) |
| [4. Faithfulness to retrieved context](4_Faithfulness_to_Retrieved_Context.md) | How can the model follow its instructions and still give the wrong answer? | [Lesson 4](Practice.md#lesson-4) |
| [5. Robustness and regression testing](5_Robustness_Perturbations_and_Regression_Testing.md) | How do you test a chatbot when users rarely ask the same question twice? | [Lesson 5](Practice.md#lesson-5) |

## Terms to know

- **Oracle**  An independent way to work out the expected answer, such as the approved policy.
- **Claim**  One statement the shopper might rely on.
- **Retrieved context**  The material selected from search. For faithfulness, inspect the exact passages that reached the model.
- **Regression**  A case that used to pass now fails under the same requirement.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

The local Python examples use Python 3.10+ and synthetic data. Save the worked blocks under their suggested names in a practice folder. Keep files from the same lesson together for local imports. The workbook starters intentionally leave code or design decisions for you to complete.

## Final interview drill

Ask “Can I return an unopened standard item on day 30, and how much will it cost?” Score “Yes, returns are free [RET-01].” The eligibility decision passes. The answer addresses both topics but invents a fee. The citation supports only eligibility. Repeat on day 31 and check which part must change.

[Previous day](../06_GenAI_Fundamentals/README.md) · [Next day](../08_DeepEval/README.md)
