# Practice

[Day 10 · Model Context Protocol testing](README.md)

- [Lesson 1 · MCP architecture](#lesson-1)
- [Lesson 2 · MCP tools](#lesson-2)
- [Lesson 3 · MCP resources](#lesson-3)
- [Lesson 4 · MCP prompts](#lesson-4)
- [Lesson 5 · MCP protocol compatibility](#lesson-5)

Try the assignment with synthetic data. Starter functions are intentionally incomplete. Use the linked lesson for worked examples. Answer the six questions before opening the key, then rehearse the open questions aloud.

## Lesson 1

[Review MCP architecture](1_Architecture.md)

### Audit an offline returns transcript

Save as `architecture_practice.py`. Simulate a correct read, wrong feature selection, absent observation, unrelated response, wrong resource identity, and wrong visible claim. Add distinct IDs for the run and request.

#### Starter template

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

### Quiz

**1. What is the Returns Desk application in the architecture?**
- A. Host
- B. Transport
- C. Individual tool
- D. Backing table

**2. Which component owns protocol communication with a particular MCP server?**
- A. The final answer template
- B. The MCP client
- C. The user
- D. The policy row

**3. The protocol method is `tools/call`. Where does the exact tool name belong?**
- A. In the response ID
- B. In the transport name
- C. Inside the request parameters
- D. In the policy URI

**4. What does retrieving a prompt establish?**
- A. A model has already followed it
- B. A return was approved
- C. A resource was necessarily read
- D. A template or message description was retrieved

**5. The host saw no response by its deadline. What can it conclude?**
- A. No matching order exists
- B. No response was observed; domain outcome is not established
- C. The server returned a valid empty document
- D. The feature should be marked correct

**6. The recorded policy is 30 days; the user-facing answer says 45. What is the next boundary to examine?**
- A. Answer generation or rendering
- B. The physical keyboard
- C. Payment persistence
- D. Tool catalogue pagination only

<details>
<summary>Answer key and explanations</summary>

1. **A.** The host is the application that organizes the interaction.
2. **B.** The client is responsible for protocol-facing operations with that server.
3. **C.** Method and requested feature are independently inspectable.
4. **D.** Prompt retrieval is not model execution.
5. **B.** Distinguish a transport observation from a business outcome.
6. **A.** The source arrived correctly; investigate how it became a wrong claim.

</details>

### Answer aloud

1. Draw the path from the question “What is the return policy?” to the visible answer. At each boundary, name one useful observation.
2. Your catalogue advertises the expected feature, but the UI says “no records.” What would distinguish a wrong tool, missing response, and genuine not-found?
3. A fixture returns correct policy to the host consistently. What can your replay establish, and what separate integration test would you still need?

### Self-assessment

- [ ] Identify host, client, transport, server, and backing data without conflating them.
- [ ] Choose a suitable feature for all three fictional intents.
- [ ] Distinguish absent, uncorrelated, wrong-source, and wrong-rendered results.
- [ ] Complete the transcript exercise with independent controlled mutations.
- [ ] Score at least **5 out of 6** and answer all three interview questions.

**Submit:** The practice file, your case outputs, and the boundary diagram. Review these before Lesson 2: MCP Tools.

[Back to the workbook](#practice)

---

## Lesson 2

[Review MCP tools](2_Tools.md)

### Build an offline tool checker

Create `tool_contract_practice.py`. Use two captured catalogue pages, one read-only target tool and another unrelated helper, and synthetic outcomes for ORD-101, ORD-102, and ORD-404. Keep expected data outside the call/result code so it cannot accidentally grade itself.

#### Starter template

```python
def audit_catalogue(pages, required_tool):
    # TODO: visit every captured page, check continuation and uniqueness,
    # then verify the intended tool's description and schema fixture.
    raise NotImplementedError

def check_case(case, observation):
    # TODO: verify method, tool identity, effective arguments, and reply ID.
    # TODO: distinguish missing reply, incomplete, tool/RPC failure, and completion.
    # TODO: validate successful output shape, order ID, and expected status.
    raise NotImplementedError

# TODO: include second-page discovery and repeated catalogue name.
# TODO: include wrong arguments and a wrong correlated result.
# TODO: include a documented not-found, input-required, and tool error.
```

**Expected behavior:** ORD-101 cleanly passes, ORD-404 passes only with a corresponding documented not-found observation, and a same-shaped wrong-order result fails. A missing second page is reported as an incomplete catalogue, not as proof the tool was never offered. An incomplete request is not accepted as success. Save each diagnostic with a test case label and explain what the offline evidence does not prove.

### Quiz

**1. Which method is used to discover tool entries?**
- A. `tools/list`
- B. `resources/read`
- C. `tools/call`
- D. `prompts/get`

**2. The first page lacks a target and contains a continuation cursor. What next?**
- A. Report tool not found immediately
- B. Follow the expected next page within the supported context
- C. Invoke the tool to check if it exists regardless
- D. Assume the first item is the target

**3. Which check catches ORD-102 when ORD-101 was intended?**
- A. Only requiring arguments to be a dictionary
- B. Checking that the string is nonempty
- C. Comparing the effective order ID with the independent expectation
- D. Looking at the number of response fields

**4. A modern result reports `resultType: "input_required"`. Is the tool outcome complete?**
- A. Yes, because a reply was received
- B. Yes, if a catalogue entry exists
- C. Yes, as long as the tool is read-only
- D. No; it remains incomplete

**5. What does a successfully delivered complete tool result with `isError: true` tell you?**
- A. Tool execution reported a failure
- B. The order is definitively absent
- C. The request was never issued
- D. The tool output should be accepted as healthy

**6. The requested ORD-404 is known absent, and the correct tool returns a documented `not_found` result. What should the test do?**
- A. Count it as a transport timeout
- B. Treat it as the expected business outcome
- C. Rewrite the returned status to delivered
- D. Skip the identity check

<details>
<summary>Answer key and explanations</summary>

1. **A.** Discovery and invocation are separate operations.
2. **B.** Continue using the expected local/authorized context; first-page absence is not enough.
3. **C.** A well-formed ID can still point to the wrong object.
4. **D.** Message receipt isn't a final tool outcome.
5. **A.** A delivered result can describe a tool-level failure.
6. **B.** Expected absence is a valid product result, not a failed transport.

</details>

### Answer aloud

1. Build a test matrix for discovery, selection, arguments, and returned identity. Which evidence would you keep for each?
2. Contrast no reply, RPC error, tool error, input required, and documented no record. How should the UI represent them?
3. How do you verify correctness when the successful payload passes schema but comes from the wrong order or an outdated fixture?

### Self-assessment

- [ ] Check every captured catalogue page without hiding duplicates.
- [ ] Explain required shape versus independent task identity.
- [ ] Separate incomplete, failed, and valid absence outcomes.
- [ ] Complete the offline exercise and preserve diagnostic evidence for each scenario.
- [ ] Answer at least **5 of 6** MCQs and all three open questions.

**Submit:** The checker, sample observations, diagnostic output, and interview answers. Review before Lesson 3: MCP Resources.

[Back to the workbook](#practice)

---

## Lesson 3

[Review MCP resources](3_Resources.md)

### Validate a two-locale returns catalog

Write `resources_practice.py`. Use synthetic Python dictionaries only. Set up two list pages and a toy URI template for the two locale fixtures. Fill in the functions; keep test expectations separate from the catalogs under test.

#### Starter template

```python
def discover(fetch_page):
    # TODO: follow opaque cursors, detect duplicate URIs, reject repeated cursor.
    raise NotImplementedError

def get_expected_uri(locale):
    # TODO: map only en-IN and hi-IN to the documented synthetic URIs.
    raise NotImplementedError

def assert_current_policy(uri, result, locale, revision, expected_days):
    # TODO: require complete result and the one-item policy app contract.
    # TODO: verify URI/media/text then parse and compare independent facts.
    raise NotImplementedError

# TODO: good cases: both catalog entries and one exact read per locale.
# TODO: wrong URI, wrong revision, and reused cursor are distinct failures.
# TODO: test an event for another resource, then a matching event and verified re-read.
```

#### Expected behavior

- Discovery returns exactly the two expected URIs across two pages. A repeat fails instead of silently disappearing.
- Reads prove both the locale and expected revision. The same 30-day value with the wrong URI or stale revision fails.
- A matching event is not treated as content; demonstrate which independently re-read value changes the verdict.
- Complete via `python resources_practice.py` with no network calls and deterministic assertions. In a brief note label which assertions are app-specific, such as “exactly one contents item.”

### Quiz

**1. What identifies a resource?**
- A. Its table index
- B. Its URI
- C. The model response
- D. The current page token

**2. A listed resource implies what?**
- A. The server executed an action
- B. Its body was inserted into the model
- C. It was discovered in the returned catalog
- D. Its contents were verified

**3. How do you handle a continuation cursor?**
- A. Increment it
- B. Lowercase it
- C. Extract a URI from it
- D. Use the supplied token unchanged

**4. Which representation carries base64-encoded binary content?**
- A. `mimeType` alone
- B. `blob`
- C. `nextCursor`
- D. `title`

**5. Is one contents item required for every resource read?**
- A. Yes
- B. Only for binary
- C. No; it is a constraint in this toy policy app
- D. Only if the URI is short

**6. What does a matching change event prove by itself?**
- A. The exact new policy text
- B. A signal relevant to refreshing the selected resource
- C. A new refund
- D. Successful parsing of r3

<details>
<summary>Answer key and explanations</summary>

1. **B.** URI identifies the resource; display labels are not identity.
2. **C.** Discovery is not retrieval or model context inclusion.
3. **D.** Treat the pagination token as opaque.
4. **B.** Decode it and separately verify the expected representation and content.
5. **C.** A generic result can contain more than one item.
6. **B.** Check changed contents independently under the app's refresh policy.

</details>

### Answer aloud

1. A list shows a policy URI but the assistant gives a stale window. How would you separate discovery, retrieval, cached state and model context?
2. Which tests are necessary for a resource template as opposed to a concrete resource? What evidence distinguishes them?
3. How do you teach a QA team not to mix test expectations from 2025-11-25 and 2026-07-28 when reading a subscription trace?

### Self-assessment

- [ ] Explain resource discovery, read and application context placement separately.
- [ ] Catch duplicate/missing entries without inventing cursor meaning.
- [ ] Validate resource identity, representation and two domain facts.
- [ ] Show independently refreshed evidence after a synthetic event.
- [ ] Complete the exercise, score at least **5/6** and answer all three interview questions.

[Back to the workbook](#practice)

---

## Lesson 4

[Review MCP prompts](4_Prompts.md)

### Build a small Returns Desk prompt test harness

Write `prompts_practice.py`. Define two prompt names and two supported locale variants. Advertise `locale` as required and `style` as optional for the explanation prompt. For the display preview, a completed result must include two messages in a known order; a pending result must not produce a preview. Use simple dictionaries and leave anything about network/external execution out.

#### Starter template

```python
def find_prompt(fetch_page, name):
    # TODO: exhaust pages, detect repeats, select by name and return metadata.
    raise NotImplementedError

def resolve_returns_prompt(name, arguments):
    # TODO: require supported locale; default optional style; return messages.
    raise NotImplementedError

def assert_preview_contract(result, expected_locale, expected_style):
    # TODO: distinguish pending/unverified from complete.
    # TODO: check ordered roles, allowed content shape and expected rendered facts.
    raise NotImplementedError

# TODO: verify one prompt published on the second page.
# TODO: exercise omitted/default and explicitly provided style.
# TODO: reject missing locale and unsupported locale.
# TODO: prove swapped role order and pending result never count as ready.
```

#### Expected behavior

- The explanation prompt is found by technical name even if you edit its display title.
- Its advertised argument metadata agrees with the rendered optional/default behavior.
- Exact locale text and role sequence match independent known examples; valid message-shaped data for the wrong locale fails.
- An input-required fixture is classified separately from successful resolution. A good local run executes no tools and calls no model.
- Run `python prompts_practice.py`. Use the supplied fixture outcomes or smaller equivalents. Record what could still go wrong after retrieval, such as a host showing an old cached template preview.

### Quiz

**1. What does `prompts/list` return?**
- A. Generated final answers
- B. Tool activity evidence
- C. Discoverable prompt definitions
- D. Refunds

**2. Which field is the stable invocation identifier here?**
- A. Title
- B. Name
- C. Description length
- D. First message

**3. Which role sequence is evaluated in the lesson's two-message template?**
- A. user then assistant
- B. system then user
- C. assistant only
- D. Unordered roles

**4. Can valid JSON still render the wrong prompt?**
- A. No
- B. Only over HTTP
- C. Only when the user doesn't see it
- D. Yes, shape can be valid while locale or role order is wrong

**5. What should a modern input-required result mean to this preview?**
- A. Complete template
- B. Waiting, not ready
- C. Prompt deleted
- D. Model answer accepted

**6. What does a prompt list-changed event directly establish?**
- A. New prompt messages
- B. The correct locale was rendered
- C. A catalog update signal
- D. A tool was executed

<details>
<summary>Answer key and explanations</summary>

1. **C.** Discovery returns definitions, not the rendered messages or answer.
2. **B.** Friendly labels can change without changing the technical identifier.
3. **A.** The app-specific contract specifies these roles and their order.
4. **D.** Validate meaning and ordered roles independently from JSON shape.
5. **B.** Missing resolution input is distinct from retrieval success.
6. **C.** Re-fetch and inspect the relevant list under the versioned behavior.

</details>

### Answer aloud

1. Explain how you would distinguish failure in prompt listing, prompt resolution and final model behavior. Name one independent artifact for each.
2. The UI title changed and a new locale is supported. What would you update in stable contract checks, display checks and argument coverage?
3. An event indicates a prompt list change. How would you verify what actually updated, and what version-specific assumptions would you state?

### Self-assessment

- [ ] Separate prompt definition, resolved messages and final generated answer.
- [ ] Prove discovery across cursor pages by stable name.
- [ ] Verify required, optional and unsupported values with positive and negative cases.
- [ ] Catch swapped order and unfinished resolution.
- [ ] Complete practice, score at least **5/6**, and answer the three open questions.

[Back to the workbook](#practice)

---

## Lesson 5

[Review MCP protocol compatibility](5_Protocol_Compatibility_and_Testing.md)

### Create a read-only compatibility harness

Make `compatibility_fixtures.py` and `test_compatibility.py`. The fixtures store in-memory dictionaries or mock trace labels only. Plan at least seven cases, including legacy readiness, modern stateless metadata on two distinct requests, matching HTTP version headers, response correlation, a tool error, an incomplete result, and a complete business lookup with a wrong order ID.

#### Starter template

```python
def assert_legacy_ready(events):
    # TODO: verify the fixture's version decision and readiness before operation.
    raise NotImplementedError

def classify_modern_request(metadata, transport, protocol_header):
    # TODO: verify metadata and applicable header for this local mock transcript.
    raise NotImplementedError

def audit_record(case, observed):
    # TODO: distinguish transport, protocol, tool, incomplete, and business failures.
    # TODO: verify the request ID and expected synthetic business identity separately.
    raise NotImplementedError
```

#### Acceptance cases

- A declared supported legacy lifecycle reaches ready; a missing readiness notification does not pass that test.
- Two modern ordinary requests each contain their own metadata; a previous success doesn't fill a missing field in the saved second request.
- A completed result associated with request ID 18 cannot satisfy a fixture expecting ID 17.
- A protocol error, tool error, input-required result, and SDK timeout produce distinct recorded outcomes.
- A successful envelope for a different fictional order fails the business assertion.
- A legacy payload accepted by the compatibility reader is not described as a conformant modern emission.

Submit the offline harness and a short matrix showing actual and expected outcome. Include one release note for an incompatibility that gives the versions, transport, and the earliest layer where behavior differs, without reporting a security issue or an external service probe.

### Quiz

**1. Which pinned revision uses the older initialization handshake in this lesson?**
- A. `2025-11-25`
- B. `2026-07-28` only
- C. Both always
- D. Neither

**2. Where does a normal modern request declare its protocol revision?**
- A. Only in the result
- B. Per-request metadata, with an applicable HTTP version header
- C. Only in a browser cookie
- D. It is inferred from the hostname

**3. What does a different reply ID mean in the normal request/reply fixture?**
- A. It's always fine
- B. It's a version hint
- C. It doesn't corroborate the expected request
- D. It proves the tool ran twice

**4. A valid envelope says `input_required`. Can you mark the workflow complete?**
- A. Always
- B. Only after an HTTP 200
- C. Yes if a tool name appears
- D. No, it is not a completed result

**5. A successful MCP envelope points to the wrong fictional order. Which layer can catch that?**
- A. The business assertion on expected identity
- B. Not possible after success
- C. Only a type checker
- D. Only the transport

**6. Why distinguish old-compatible input from modern server output?**
- A. They have identical requirements
- B. A client may accept earlier shapes even when a modern server must emit the newer form
- C. It removes need for regression tests
- D. It allows missing IDs everywhere

<details>
<summary>Answer key and explanations</summary>

1. **A.** This pinned older lifecycle uses initialization and readiness.
2. **B.** The modern ordinary request carries the protocol information.
3. **C.** Even valid-looking content is not matched to the expected operation.
4. **D.** More interaction or input is required.
5. **A.** An independent order check catches valid structure referring to the wrong record.
6. **B.** Conformant emission and backwards-compatible acceptance are different responsibilities.

</details>

### Answer aloud

1. How would you report a compatibility problem without mixing the two lifecycle models?
2. Describe how to separate an SDK timeout, RPC error, valid tool error, and incomplete result in a test report.
3. An MCP call succeeds technically but uses stale or wrong order data. Which independent checks should fail, and why isn't a valid envelope enough?

### Self-assessment

- [ ] Explain both lifecycle models and the purpose of per-request metadata.
- [ ] Verify mock request/reply correlation and distinguish incomplete outcomes.
- [ ] Demonstrate an intentional mismatch detected at the right layer.
- [ ] Discuss capabilities or version support without inferring permissions.
- [ ] Submit your offline compatibility harness and matrix.
- [ ] Score at least **5/6** and answer the open interview questions.

[Back to the workbook](#practice)
