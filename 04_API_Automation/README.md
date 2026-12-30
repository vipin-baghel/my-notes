# Day 4 · API automation

[Previous day](../03_Automation_Framework/README.md) · [Next day](../05_SQL_&_Debugging/README.md) · [Practice workbook](Practice.md)

Test a synthetic returns API from request construction to the final business outcome. Learn to distinguish a malformed body, a documented rejection, a missing response and a side effect you did not expect.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. REST APIs and HTTP contracts](1_REST_API_Contracts.md) | What else would you assert after checking the response status? | [Lesson 1](Practice.md#lesson-1) |
| [2. Python Requests](2_Python_Requests.md) | How do you tell a 404 response from a request that timed out? | [Lesson 2](Practice.md#lesson-2) |
| [3. Authentication and role coverage](3_Authentication_and_Role_Coverage.md) | How do you test the difference between “not signed in” and “not allowed”? | [Lesson 3](Practice.md#lesson-3) |
| [4. JSON Schema validation](4_JSON_Schema_Validation.md) | The response shows 2500. Why would an amount check fail? | [Lesson 4](Practice.md#lesson-4) |
| [5. Negative functional API testing](5_Negative_Functional_API_Testing.md) | When is an error response a passing test? | [Lesson 5](Practice.md#lesson-5) |

## Terms to know

- **Contract**  The agreed request, response and observable effects for one operation.
- **Header**  A field carrying information such as the body format.
- **Schema**  Machine-readable rules for the structure and values of a document.
- **Side effect**  A change caused by the operation, such as creating a return record.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

Use Python 3.10+. Lessons 2 and 4 use `python -m pip install requests "jsonschema[format]"`. The HTTP labs bind only to the local loopback interface. The role examples use synthetic records. Keep real credentials and customer data out of the exercises.

## Final interview drill

The API took too long to respond to a return request. Describe which records you would check before retrying. Then explain how you would test a documented rejection, including the expected error body and unchanged order state.

[Previous day](../03_Automation_Framework/README.md) · [Next day](../05_SQL_&_Debugging/README.md)
