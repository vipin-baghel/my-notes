# Day 10 -- MCP Testing for SDET 3 / GenAI Quality Engineer

## Lesson 1: MCP Architecture — Host, Client, Server, and Transport

### Learning objectives

By the end of this lesson, you should be able to:

- Draw the path a returns-policy request takes through an MCP-enabled application.
- Explain what the host, MCP client, transport, MCP server, and data source each own.
- Distinguish tools, resources, and prompts using one concrete returns scenario.
- Separate a transport failure, correlation failure, and incorrect answer using independent evidence.
- Design a small test at each boundary without claiming an offline transcript proves a real deployment.

**Prerequisite:** Day 4 API contracts and Day 9 tool-calling/evidence checks.  
**Setup:** Python 3.10+ only. Save each example in its own file. Run it using the command shown; the text block beneath it is the exact expected output. These labs replay read-only synthetic data using Python dictionaries. They open no network connections and do not implement an MCP SDK or server.

------------------------------------------------------------------------

## 1. When the final answer is wrong, where do you start?

A tester types “What is the return window?” into a fictional **Returns Desk** app. The answer says “45 days,” but the synthetic policy fixture says “30 days.” The visible symptom is easy to reproduce. It doesn't tell you which part introduced 45. The app may have chosen an unrelated policy, a correct lookup may have read the wrong fixture, or a correct 30-day result may have been converted to an incorrect answer.

Model Context Protocol (MCP) specifies a way for an AI application to communicate with servers that expose context and functionality. It does not decide which question the user meant, whether the underlying policy is accurate, or how the host presents the answer. Those remain testable application concerns. Think of a mailroom: knowing a parcel reached the right desk is different from knowing the right document was inside, and neither proves the recipient explained it correctly.

### Two identical answers can fail at different boundaries

Save as `01_same_symptom.py`.

```python
expected = 30
runs = [
    ("A", {"resource": "policy://returns/general", "read_days": 45, "answer_days": 45}),
    ("B", {"resource": "policy://returns/general", "read_days": 30, "answer_days": 45}),
]

for name, run in runs:
    print(name, "visible answer correct?", run["answer_days"] == expected)
    print(name, "returned policy correct?", run["read_days"] == expected)
```

Run `python 01_same_symptom.py`.

```text
A visible answer correct? False
A returned policy correct? False
B visible answer correct? False
B returned policy correct? True
```

The first print reproduces exactly the same failure twice. The second compares the source result with the test's independent policy oracle. Run A needs investigation at the server/data boundary. Run B gave the host the correct policy; look at answer construction or evaluation instead. Neither symptom alone reveals the exact defective line of code.

------------------------------------------------------------------------

## 2. Meet the participants one at a time

| Participant | What it owns | A check you can write |
|---|---|---|
| **Host** | The AI application; manages clients, determines which integrations the application exposes, and turns evidence into a user experience | Which feature was selected for the request? Does the visible state reflect the observed result? |
| **MCP client** | The protocol-facing component that communicates with a particular MCP server | Which method and parameters were sent? Is this response tied to the outstanding request? |
| **Transport** | How messages travel, such as stdio or Streamable HTTP in applicable deployments | Was a response received? Did a bounded local wait expire? |
| **MCP server** | Advertises and handles supported protocol features | Does a read use the expected resource identity? Is the result contract correct? |
| **Backing data or service** | The application data behind a server feature; it need not speak MCP | Does the independently controlled fixture contain the expected policy? |
| **Model/answer layer inside host** | Explains or renders the result in the current application context | Did the explanation make a claim consistent with the actual result? |

These are responsibilities, not a promise of six separate running processes. One host can manage clients for several servers. The term “client” here does not mean the end user or the model. A server can read a local fixture or call another service in a real product; the backing service is not automatically the MCP server. The protocol message uses methods and parameters. The transport moves that message; it does not decide which policy applies.

```text
User → Returns Desk host → its MCP client
                            ↓ transport
                        Returns MCP server → policy fixture
                            ↓
        Host receives the result and presents an answer
```

The arrow diagram omits product setup and protocol-version details. The features studied here apply within a supported revision. The `2025-11-25` revision and the newer `2026-07-28` revision differ in their lifecycle details; don't splice their request envelopes together. Record the revision in the test fixture and compare to its documentation. Lesson 5 covers lifecycle and transport tests in more detail.

### Walk the same request across three boundaries

Save as `02_walk_a_read.py`.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class ReadObservation:
    method: str
    uri: str
    request_id: int
    returned_days: int


def toy_server_read(uri, policy_store):
    return policy_store[uri]


def replay_client_read(uri, request_id, policy_store):
    return ReadObservation(
        "resources/read", uri, request_id, toy_server_read(uri, policy_store)
    )


def display_policy(observation):
    return f"Return window: {observation.returned_days} days"


uri = "policy://returns/general"
store = {uri: 30}
observed = replay_client_read(uri, 17, store)
print("Client method:", observed.method)
print("Server read:", observed.uri, "->", observed.returned_days)
print("Host answer:", display_policy(observed))
```

Run `python 02_walk_a_read.py`.

```text
Client method: resources/read
Server read: policy://returns/general -> 30
Host answer: Return window: 30 days
```

`toy_server_read` owns the synthetic lookup. The “client” function captures what the read was called and which observation it received. `display_policy` only formats supplied evidence. The dataclass is a small test observation, not a protocol payload. It combines convenient diagnostic fields that would live in multiple messages in a real trace. No JSON-RPC message was delivered here and no external policy was read.

**Pause and predict:** Change `display_policy` in a scratch copy to always return “45 days.” Which lines change? Only the host answer. Now restore it and change the fixture value itself to 45. Both the server read and answer change. Difference between those two experiments is the kind of evidence that makes a bug report actionable.

------------------------------------------------------------------------

## 3. Choose the feature before checking the response

A **tool** is a named callable feature with an input contract. It may be read-only, such as looking up status for a synthetic order; using a tool does not imply writing anything. A **resource** is content addressed by URI, such as a published returns policy. A **prompt** is a named reusable template or set of messages; retrieving one does not run a model and does not prove the answer followed the template.

In this application's design, “what is the policy?” can be addressed with a policy resource. “What is the recorded status for ORD-101?” calls a read-only lookup with that order ID. “Load the reusable help script” requests a prompt. Another application might deliberately use a tool to fetch policy. Your test should name the **product** expectation rather than claim MCP requires one feature for every user sentence.

### Separate method from the feature's identifier

Save as `03_feature_choices.py`.

```python
examples = [
    ("policy document", "resources/read", {"uri": "policy://returns/general"}),
    ("order status", "tools/call", {"name": "get_return_status", "arguments": {"order_id": "ORD-101"}}),
    ("help template", "prompts/get", {"name": "explain_return_policy"}),
]

for intent, method, params in examples:
    identity = params.get("uri") if method == "resources/read" else params["name"]
    print(f"{intent}: {method} -> {identity}")
```

Run `python 03_feature_choices.py`.

```text
policy document: resources/read -> policy://returns/general
order status: tools/call -> get_return_status
help template: prompts/get -> explain_return_policy
```

These are selected method and parameter fields from teaching snapshots, not complete modern wire requests. In the tool snapshot, `tools/call` is the protocol method while `get_return_status` is the tool name passed as a parameter. That's why logging only “tools/call succeeded” is insufficient to prove the right operation happened. Keep method, permitted feature identity, and correlation together. An advertised feature alone does not establish user authorization, or that the application ever invoked it. For this course, expected catalogues are provided as local fixtures; don't probe for features missing from your read-only setup.

------------------------------------------------------------------------

## 4. Locate the *first* broken boundary

A final response can diverge several steps after the initial failure. Find the first boundary with enough evidence to say it diverged. If no response was observed within the deadline, report that as unknown rather than “no record exists.” If IDs disagree, stop before trusting the data. An ID supports correlation within the intended request stream; an ID reused across separate clients is not a global match by itself.

### Replay a small diagnostic matrix

Save as `04_find_first_difference.py`.

```python
def classify(event):
    if event["selected_feature"] != "policy":
        return "host selection"
    if not event["received"]:
        return "no response observed"
    if event["request_id"] != event["response_id"]:
        return "response correlation"
    if event["read_days"] != 30:
        return "server/data boundary"
    if event["answer_days"] != event["read_days"]:
        return "answer rendering"
    return "aligned"


baseline = {
    "selected_feature": "policy",
    "received": True,
    "request_id": "run-20-read",
    "response_id": "run-20-read",
    "read_days": 30,
    "answer_days": 30,
}

cases = {
    "healthy": baseline,
    "wrong feature": {**baseline, "selected_feature": "order-status"},
    "missing observation": {**baseline, "received": False, "response_id": None},
    "wrong reply": {**baseline, "response_id": "another-read"},
    "unexpected fixture": {**baseline, "read_days": 45},
    "wrong display": {**baseline, "answer_days": 45},
}
for label, event in cases.items():
    print(f"{label}: {classify(event)}")
```

Run `python 04_find_first_difference.py`.

```text
healthy: aligned
wrong feature: host selection
missing observation: no response observed
wrong reply: response correlation
unexpected fixture: server/data boundary
wrong display: answer rendering
```

The order of the checks matters. A missing response should not get evaluated as a wrong policy value. A wrong response ID can't certify the expected result even if its number is 30. A correct source value and wrong rendering implicate the later boundary, not necessarily the model alone: formatting code or stale state can also be responsible. The classification points to where to inspect next. It is not proof the server never acted or that a particular function is faulty.

For a useful issue report, record the fixture revision, run and case ID, expected feature, observed method, request/response association, and minimal relevant content diff. In real products, avoid copying unrelated customer records, prompts, or secrets into diagnostics. A local replay proves how your checker handles the evidence provided; it does not validate transport timing or runtime setup.

------------------------------------------------------------------------

## 5. Practical exercise: Audit an offline returns transcript

Save as `architecture_practice.py`. Simulate a correct read, wrong feature selection, absent observation, unrelated response, wrong resource identity, and wrong visible claim. Add distinct IDs for the run and request.

### Starter template

```python
def diagnose(event, expected):
    # TODO: verify run and selected feature.
    # TODO: distinguish an unobserved reply from an explicit error result.
    # TODO: compare request and reply IDs before reading any payload.
    # TODO: compare the URI and policy with the expected fixture.
    # TODO: verify the host's claim uses the returned policy.
    raise NotImplementedError


# TODO: create one aligned fixture and independent one-change variants.
# TODO: assert a label and short evidence note for every diagnostic.
# TODO: add a case with more than one difference and explain the earliest.
```

**Expected behavior:** Six basic cases are distinguished, with no missing reply treated as proof of “no policy.” The multiple-difference case reports the earliest boundary only. Label all observations synthetic. Attach a diagram identifying who owns each check and one sentence describing an integration risk your replay cannot cover.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. What is the Returns Desk application in the architecture?**

A. Host  
B. Transport  
C. Individual tool  
D. Backing table

**Q2. Which component owns protocol communication with a particular MCP server?**

A. The final answer template  
B. The MCP client  
C. The user  
D. The policy row

**Q3. The protocol method is `tools/call`. Where does the exact tool name belong?**

A. In the response ID  
B. In the transport name  
C. Inside the request parameters  
D. In the policy URI

**Q4. What does retrieving a prompt establish?**

A. A model has already followed it  
B. A return was approved  
C. A resource was necessarily read  
D. A template or message description was retrieved

**Q5. The host saw no response by its deadline. What can it conclude?**

A. No matching order exists  
B. No response was observed; domain outcome is not established  
C. The server returned a valid empty document  
D. The feature should be marked correct

**Q6. The recorded policy is 30 days; the user-facing answer says 45. What is the next boundary to examine?**

A. Answer generation or rendering  
B. The physical keyboard  
C. Payment persistence  
D. Tool catalogue pagination only

### Answer key

1. **A.** The host is the application that organizes the interaction.
2. **B.** The client is responsible for protocol-facing operations with that server.
3. **C.** Method and requested feature are independently inspectable.
4. **D.** Prompt retrieval is not model execution.
5. **B.** Distinguish a transport observation from a business outcome.
6. **A.** The source arrived correctly; investigate how it became a wrong claim.

### Conceptual interview questions

1. Draw the path from the question “What is the return policy?” to the visible answer. At each boundary, name one useful observation.
2. Your catalogue advertises the expected feature, but the UI says “no records.” What would distinguish a wrong tool, missing response, and genuine not-found?
3. A fixture returns correct policy to the host consistently. What can your replay establish, and what separate integration test would you still need?

------------------------------------------------------------------------

## 7. Lesson 1 pass criteria

- [ ] Identify host, client, transport, server, and backing data without conflating them.
- [ ] Choose a suitable feature for all three fictional intents.
- [ ] Distinguish absent, uncorrelated, wrong-source, and wrong-rendered results.
- [ ] Complete the transcript exercise with independent controlled mutations.
- [ ] Score at least **5 out of 6** and answer all three interview questions.

**Submit:** The practice file, your case outputs, and the boundary diagram. Review these before Lesson 2: MCP Tools.

------------------------------------------------------------------------

## Quick revision sheet

| Concept | Remember |
|---|---|
| Host | Runs the application interaction and presents the result |
| Client | Handles protocol communication with a specific server |
| Transport | Carries messages; receipt isn't a business assertion |
| Server | Exposes features and handles requests |
| Tool / resource / prompt | Callable operation / URI-addressed context / reusable template |
| Correlation | Associate a response with the intended request and run |
| First divergence | Test the earliest identifiable mismatch before downstream symptoms |

**End of Lesson 1 -- MCP Architecture.**

References: [MCP architecture, 2026-07-28](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) and [MCP 2026-07-28 revision overview](https://blog.modelcontextprotocol.io/posts/2026-07-28/).

