# 1. LangSmith tracing and observability

[Previous](../10_MCP_Testing/5_Protocol_Compatibility_and_Testing.md) · [Day 11 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_LangSmith_Debugging.md)

## How would you find which part of an AI request took the most time?

A **trace** groups related operations. Imagine opening a report for one API request and expanding the calls underneath it. Each recorded operation is a **run**. The outermost one is the root. A child run records work performed inside its parent.

| What you observe | How to interpret it |
|---|---|
| The outer request runs from 0 to 100 ms | The elapsed time for the recorded request is 100 ms. |
| Policy retrieval runs from 0 to 70 ms and order lookup from 20 to 90 ms | Both children last 70 ms. They overlap for 50 ms. Their durations cannot simply be added to get request latency. |
| The root finishes successfully | The application returned normally. You still need to check whether the answer is correct. |

**Try it yourself**

Two operations started at the same time. Does that make them children of the same request?

**Check your reasoning**

No. Follow the trace ID and parent run IDs. Time alone cannot establish which request caused the work.

### A sample interview answer

> I start with the trace for one failing request. I follow parent and child run IDs to inspect the operation, timing, status and relevant sanitized inputs and outputs. I account for overlap before blaming a slow dependency and evaluate business correctness separately.

---

## Worked examples

Draw the root as a horizontal line and each child beneath it. The validation script checks whether those relationships make sense. Missing instrumentation can leave a real operation invisible.

**Prerequisites:** Day 9 agent workflows, Day 10 tool contracts; basic Python lists and dictionaries.

**Setup:** Python 3.10+. The worked labs create synthetic records in memory. No LangSmith package, API key, model provider, or remote project is required. Use an empty practice folder; save each Python block separately and leave its output transcript in your notes.

## 1. What is a trace?

Start with a single request, such as “Can I return this item?” Expand the recorded work underneath it. Follow the run that read the policy before examining the generated answer.

A **trace** is the set of related instrumented operations during an execution. Each **run** records one operation. The outer request is usually the **root run** of that trace; work underneath appears in child runs. An individual child can have children of its own.

An operation records its inputs and outputs only to the extent instrumentation and privacy policy permit; sometimes a run has only safe labels and timing. Logs can supply additional observations, but many similarly timestamped lines do not establish a parent-child tree.

| Term | Returns Desk example | What it does not imply |
|---|---|---|
| Trace | One request to check a specific synthetic order | The answer was correct |
| Root run | `handle_return_question` for that request | Every stage was recorded automatically |
| Child run | `retrieve_policy` under the root | Retrieval was current or sufficient |
| Project | Logical group of traces for an application or comparison environment | Each trace belongs to one dataset example |
| Thread | Related request traces in a conversation, linked through an intentional identifier | All turns are one uninterrupted operation or always share the same trace ID |

A **dataset** holds selected examples for controlled evaluations; it is not a folder of all traces. An **evaluator** applies a correctness or quality rule to available evidence. Tracing answers questions about what was observed. Evaluation answers what passed an agreed test. Both matter: an evaluator can flag a wrong policy answer, while the relevant trace can give clues about how it occurred.

### Synthetic case contract

The practice app uses an approved policy snapshot: RET-01, unopened standard items can be returned through day 30 inclusive; RET-02, final-sale items cannot be returned; RET-03, fees and processing times are unspecified.

It gives advice only. It cannot create a return, send a label, or complete a refund. If a trace ends with a cheerful claim such as “label sent,” that may itself be a contract failure, not evidence that a label exists.

## 2. First offline trace: translate a workflow into runs

Save as `trace_tree.py`. Use fixed milliseconds so the answer is reproducible. These are illustrative tick values, not actual system measurements.

```python
runs = [
    {"id": "R0", "parent": None, "op": "handle_return_question",
     "start": 0, "end": 100, "outcome": "response_completed"},
    {"id": "R1", "parent": "R0", "op": "retrieve_policy",
     "start": 5, "end": 32, "outcome": "RET-01@v1"},
    {"id": "R2", "parent": "R0", "op": "decide_policy",
     "start": 36, "end": 52, "outcome": "eligible"},
    {"id": "R3", "parent": "R0", "op": "render_answer",
     "start": 56, "end": 90, "outcome": "rendered"},
]

def show_trace(rows):
    by_parent = {}
    for row in rows:
        by_parent.setdefault(row["parent"], []).append(row)

    def visit(parent, depth):
        for row in sorted(by_parent.get(parent, []), key=lambda r: r["start"]):
            duration = row["end"] - row["start"]
            print(f"{'  ' * depth}{row['op']}: {duration} ms [{row['outcome']}]")
            visit(row["id"], depth + 1)

    visit(None, 0)

show_trace(runs)
assert runs[0]["end"] - runs[0]["start"] == 100
```

Run `python trace_tree.py`. Expected:

```text
handle_return_question: 100 ms [response_completed]
  retrieve_policy: 27 ms [RET-01@v1]
  decide_policy: 16 ms [eligible]
  render_answer: 34 ms [rendered]
```

### Understand each part

1. The root has `parent=None`. All other rows list the specific parent ID, not simply the name of the function. In a long conversation the same function may run repeatedly; names alone cannot link the correct calls.
2. The grouping maps each parent to its immediate children. Visit those children recursively to display nesting. Sorting siblings by start time helps readability but doesn't prove a dependency between them.
3. Duration is end minus start for **one** run. The root measures the whole boundary here. The children have gaps between them: their durations sum to 77 ms while root is 100 ms. The difference can involve other work or uninstrumented time. Don’t confidently assign it to retrieval, or claim that all latency is understood.
4. The tags indicate that retrieval reported RET-01@v1 and a renderer completed. They don't prove the order was unopened, the source text is correct, or the rendered advice preserved its input decision. Test those claims independently.

**Pause and predict:** If two child runs both last 70 ms and overlap, can the root still last 100 ms? Yes. Adding durations double-counts overlap. For a distributed trace, do not infer precise cross-host ordering from unsynchronized timestamps. Record a known clock/unit and use dependency evidence where possible.

## 3. Choose the smallest useful trace fields

Design backward from a diagnostic question. To diagnose stale retrieval, keep source ID, version, count or absence, path tags, and runtime config revision. To diagnose a renderer formatting error, keep an enum for parsed decision, a shape verdict, and a short approved fixture reference.

A raw customer transcript or entire payload is not your first choice. Use a generated case ID that contains no personal content and a separate opaque operation ID.

| Question | Useful fields | Risk of overcollection |
|---|---|---|
| Did the right app build run? | App version, deploy lane, prompt revision | Internal secret or full private prompt in metadata |
| Was the right policy supplied? | Source IDs/versions, count and fallback path | Copying unrelated retrieved documents into trace storage |
| Where did latency grow? | Run name, elapsed milliseconds, start/end | Consumer texts attached to timing artifacts unnecessarily |
| Did the user see completion? | User-visible decision label, error classification | Treating an optimistic status as a trusted confirmation |
| Is one issue conversation-wide? | Opaque thread/trace linkage | Using a phone number or email as an identifier |

Prefer allowlisted telemetry. Before data is sent, test synthetic examples containing unexpected keys to confirm they do not escape. Allowlists are only useful if field values are themselves appropriate: raw text could still be hidden in a nominal “reason” or “case ID” field.

Check value types, classifications, access and retention. Don't log account tokens, sensitive customer data, private model prompts, or raw provider tracebacks casually. Work only with authorized data and visibility.

An incomplete trace needs a different diagnosis from a completed stage returning failure. An app can run the retrieval stage with a missing instrumentation hook; a cache hit can legitimately lack a network span; collection may be sampled. Record designed omissions distinctly and inspect the real evidence gap instead of fabricating guessed activity.

## 4. Second offline trace: validate evidence rather than trusting shape

Save as `trace_check.py`. This validator intentionally handles a single synthetic trace with one local clock. Its relay output only includes allowlisted fields. It does not implement the LangSmith service.

```python
def validate(rows):
    by_id = {r["id"]: r for r in rows}
    if len(by_id) != len(rows):
        return "duplicate run"
    roots = [r for r in rows if r["parent"] is None]
    if len(roots) != 1:
        return "wrong root count"
    root = roots[0]
    for row in rows:
        if row["trace_id"] != root["trace_id"]:
            return "mixed trace IDs"
        if row["end"] < row["start"]:
            return "negative duration"
        current, seen = row, set()
        while current["parent"] is not None:
            if current["id"] in seen:
                return "parent cycle"
            seen.add(current["id"])
            parent = by_id.get(current["parent"])
            if parent is None:
                return "orphan run"
            if not parent["start"] <= current["start"] <= current["end"] <= parent["end"]:
                return "child outside parent"
            current = parent
    return "valid"

def telemetry(row):
    # In this toy lab these three values are controlled enums/IDs.
    return {name: row[name] for name in ("trace_id", "id", "outcome")}

root = dict(trace_id="T1", id="root", parent=None, start=0, end=40, outcome="ok")
child = dict(trace_id="T1", id="child", parent="root", start=2, end=20,
             outcome="ok", customer_text="synthetic raw text")
for label, rows in {
    "normal": [root, child],
    "lost parent": [root, dict(child, parent="not-captured")],
    "other trace": [root, dict(child, trace_id="T2")],
    "cycle": [root, dict(child, parent="child")],
}.items():
    print(label, validate(rows))
print("recorded keys:", ", ".join(sorted(telemetry(child))))

assert validate([root, child, child]) == "duplicate run"
assert validate([root, dict(child, end=60)]) == "child outside parent"
assert "customer_text" not in telemetry(child)
```

Run `python trace_check.py`.

Expected output

```text
normal valid
lost parent orphan run
other trace mixed trace IDs
cycle parent cycle
recorded keys: id, outcome, trace_id
```

The validator uses parent chains to reject a detached cycle instead of letting the simple tree printer omit it. A reported orphan indicates missing or inconsistent capture, not definite proof the application never started the parent.

If your design allows nested asynchronous tasks to outlive an initiating span, write the correct timing contract for that architecture. This lesson's containment rule is a deliberate local invariant, not a general distributed-tracing law.

An approved implementation can use LangSmith’s Python instrumentation, including `@traceable`, to add published run structure where configured. No live example is required or run here. See the official [observability concepts](https://docs.langchain.com/langsmith/observability-concepts), [custom instrumentation](https://docs.langchain.com/langsmith/annotate-code), and [masking and privacy options](https://docs.langchain.com/langsmith/mask-inputs-outputs). Verify project data handling and exact SDK behavior before publishing traces. An offline recorder like this can test your design before choosing a vendor.

### Evidence review before instrumenting more

Start with a question such as “Did the decision step receive the correct policy version?” A synthetic case ID, policy revision and route label may answer it.

Before adding message content to a trace, reproduce with synthetic data. If more detail is necessary, decide who may view the diagnostic output and which fields are relevant.

During a trace code review, ask who sets the identifier, whether repeated operations receive new run IDs, what behavior occurs if a span cannot be sent, how the package names retry attempts, and what policy governs retention.

In particular, avoid making a service report a successful response merely because the trace exporter succeeded. Conversely, an unavailable telemetry transport does not necessarily mean the application failed. Treat observability health as its own signal and have a way to tell a missing trace from a low traffic period.

## 5. Guided exercises and worked answers

1. **One root says success but a child reports no policy evidence.** Check the expected absence path and final advice. The root could only mean a response was delivered. A permitted unknown answer may be correct; confident eligibility without evidence is not.
2. **Retrieval child vanished but the answer showed a known correct rule.** Compare cache flags, other routes and instrumentation health. It may have used a cache, the span may be missing, or it may have inferred the rule. You need a route signal and reviewed source snapshot before selecting one explanation.
3. **Two requests refer to one conversation but have unrelated trace IDs.** That can be expected: each request has its own trace. Link them with an opaque shared thread identifier rather than merging unrelated runs because they occurred close together.

## Quick revision sheet

- Trace = one execution; run = instrumented operation; thread = related request traces.
- Parent IDs, not timestamps alone, establish nesting.
- Sum child durations only with a clear reason; overlap changes the arithmetic.
- Trace collection is not correctness, and business confirmation needs its own evidence.
- Keep versioned, allowlisted evidence and label missing observations honestly.

[Open the assignment and quiz](Practice.md#lesson-1)

[Previous](../10_MCP_Testing/5_Protocol_Compatibility_and_Testing.md) · [Day 11 guide](README.md) · [Practice](Practice.md#lesson-1) · [Next](2_LangSmith_Debugging.md)
