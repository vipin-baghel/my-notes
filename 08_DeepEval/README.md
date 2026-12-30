# Day 8 · DeepEval

[Previous day](../07_LLM_Testing/README.md) · [Next day](../09_AI_Agent_Testing/README.md) · [Practice workbook](Practice.md)

DeepEval is a framework for evaluating LLM applications. Follow one test from a reviewed question to a recorded answer, a score and a CI decision. The local exercises show the logic behind those steps.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. DeepEval metrics](1_DeepEval_Metrics.md) | A judge gives the reply 0.95. Which part of the answer did it actually check? | [Lesson 1](Practice.md#lesson-1) |
| [2. DeepEval test cases](2_DeepEval_Test_Cases.md) | Which fields come from your test data and which come from the app? | [Lesson 2](Practice.md#lesson-2) |
| [3. Datasets, goldens and coverage](3_DeepEval_Datasets.md) | Are 100 variations of the same question enough to evaluate a returns bot? | [Lesson 3](Practice.md#lesson-3) |
| [4. Thresholds and calibration](4_DeepEval_Thresholds_and_Calibration.md) | How would you defend a cutoff of 0.85 in an interview? | [Lesson 4](Practice.md#lesson-4) |
| [5. DeepEval in continuous integration](5_DeepEval_CI_Integration.md) | The job is green but half the planned evaluations are missing. Can you release? | [Lesson 5](Practice.md#lesson-5) |

## Terms to know

- **Golden**  A reusable question with reviewed expectations where available.
- **Test case**  An interaction to evaluate, including what the app actually returned.
- **Metric**  A scoring rule for one quality such as relevance.
- **Judge**  The evaluator applying a rule. Some metrics use another language model to make that judgment.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

The local Python examples use Python 3.10+ and synthetic data. Save the worked blocks under their suggested names in a practice folder. Keep files from the same lesson together for local imports. The optional SDK snippets illustrate the mapping to DeepEval. The offline scores are teaching examples.

## Final interview drill

A score of 0.92 passes the configured cutoff. The assistant nevertheless approves a final-sale return. Explain which metric ran, which requirement failed, how you would preserve both results and what case belongs in the next regression run.

[Previous day](../07_LLM_Testing/README.md) · [Next day](../09_AI_Agent_Testing/README.md)
