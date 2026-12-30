# Day 10 · Model Context Protocol testing

[Previous day](../09_AI_Agent_Testing/README.md) · [Next day](../11_LangSmith/README.md) · [Practice workbook](Practice.md)

Model Context Protocol (MCP) gives an AI application a common way to request information and operations from servers. Apply your API testing experience to the messages exchanged, then verify what the application does with the result.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. MCP architecture](1_Architecture.md) | Which component would you investigate if the assistant quoted the wrong policy? | [Lesson 1](Practice.md#lesson-1) |
| [2. MCP tools](2_Tools.md) | What would you test between seeing a tool in a list and trusting its result? | [Lesson 2](Practice.md#lesson-2) |
| [3. MCP resources](3_Resources.md) | The policy appears in the resource list. Does that mean the model read it? | [Lesson 3](Practice.md#lesson-3) |
| [4. MCP prompts](4_Prompts.md) | What does a successful prompt request actually return? | [Lesson 4](Practice.md#lesson-4) |
| [5. MCP protocol compatibility](5_Protocol_Compatibility_and_Testing.md) | One trace starts with initialization and another starts with an ordinary request. Which is valid? | [Lesson 5](Practice.md#lesson-5) |

## Terms to know

- **Host**  The application a person interacts with.
- **Client**  The component inside the host that communicates with an MCP server.
- **Server**  A program exposing features such as tools, resources or prompts.
- **Transport**  How protocol messages travel, for example through standard input and output or HTTP.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

The local Python examples use Python 3.10+ and synthetic data. Save the worked blocks under their suggested names in a practice folder. Keep files from the same lesson together for local imports. These are transcript checks. They do not contact a server. Use the protocol revision stated in each example.

## Final interview drill

Your assistant says the policy allows 45 days. The current policy allows 30. Draw a line through the selected resource, outgoing request, returned content, model input and final reply. Pick a different place to introduce 45 each time. Which assertion finds it first?

[Previous day](../09_AI_Agent_Testing/README.md) · [Next day](../11_LangSmith/README.md)
