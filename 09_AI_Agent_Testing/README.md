# Day 9 · AI agent testing

[Previous day](../08_DeepEval/README.md) · [Next day](../10_MCP_Testing/README.md) · [Practice workbook](Practice.md)

An agent can choose a tool, pass arguments, read the result and decide what to do next. Test that chain using a synthetic order lookup. Start with one call and finish with a workflow that can recover from a timeout.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. Tool calling](1_Tool_Calling.md) | How do you catch a wrong tool call when the answer looks right? | [Lesson 1](Practice.md#lesson-1) |
| [2. Planning and dependencies](2_Planning.md) | Should an agent fail if it performs two lookups in a different order? | [Lesson 2](Practice.md#lesson-2) |
| [3. Execution, receipts and independent checks](3_Execution.md) | The tool says “accepted.” Has the operation finished? | [Lesson 3](Practice.md#lesson-3) |
| [4. Agent memory and session isolation](4_Memory.md) | What should a chatbot remember when the shopper asks “What about now?” | [Lesson 4](Practice.md#lesson-4) |
| [5. Multi-step workflows](5_Multi_Step_Workflows.md) | What should an agent say when only half the task succeeds? | [Lesson 5](Practice.md#lesson-5) |

## Terms to know

- **Dispatch**  The app actually sent a request.
- **Correlation ID**  An identifier used to match one request to its response.
- **Receipt**  A record from the receiving service. Read its status to learn whether the work is finished.
- **Terminal result**  An outcome that ends the operation under the agreed contract.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

The local Python examples use Python 3.10+ and synthetic data. Save the worked blocks under their suggested names in a practice folder. Keep files from the same lesson together for local imports. The workbook starters intentionally leave code or design decisions for you to complete.

## Final interview drill

Two orders both show “received.” The agent looked up the wrong one. Explain why the final text passes a simple check and which trace would expose the defect. Then change the wrong order to “in transit” and predict which checks will fail.

[Previous day](../08_DeepEval/README.md) · [Next day](../10_MCP_Testing/README.md)
