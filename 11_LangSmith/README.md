# Day 11 · LangSmith

[Previous day](../10_MCP_Testing/README.md) · [Next day](../12_Voice_&_Chatbot_Testing/README.md) · [Practice workbook](Practice.md)

LangSmith helps you inspect application executions and evaluate changes. Walk through one defect from its first trace to a regression case and a comparison between two versions.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. LangSmith tracing and observability](1_LangSmith_Tracing.md) | How would you find which part of an AI request took the most time? | [Lesson 1](Practice.md#lesson-1) |
| [2. Debugging RAG and agents with traces](2_LangSmith_Debugging.md) | The bot added a ₹50 fee. Where would you look before blaming the model? | [Lesson 2](Practice.md#lesson-2) |
| [3. From traces to versioned datasets](3_LangSmith_Datasets.md) | How do you turn a production failure into a regression test? | [Lesson 3](Practice.md#lesson-3) |
| [4. Experiments and paired comparisons](4_LangSmith_Experiments.md) | Both versions pass 75% of cases. What changed for users? | [Lesson 4](Practice.md#lesson-4) |
| [5. Evaluations, rubrics and reviewer calibration](5_LangSmith_Evaluations.md) | How do you check whether your evaluator can catch a subtle failure? | [Lesson 5](Practice.md#lesson-5) |

## Terms to know

- **Trace**  The related operations recorded for an execution.
- **Run**  One recorded operation inside a trace.
- **Dataset**  A collection of reusable examples and, where available, references.
- **Experiment**  Results from running a target application on a dataset and evaluating its behavior.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

The local Python examples use Python 3.10+ and synthetic data. Save the worked blocks under their suggested names in a practice folder. Keep files from the same lesson together for local imports. The scripts analyze local trace records without sending data to LangSmith.

## Final interview drill

The UI displays a surprise fee. Locate the first appearance of the amount, convert the failure into a synthetic example, define a reviewer rule and explain how you would compare a fix with the baseline.

[Previous day](../10_MCP_Testing/README.md) · [Next day](../12_Voice_&_Chatbot_Testing/README.md)
