# 4. Faithfulness to retrieved context

[Previous](3_Answer_Relevance_and_Completeness.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Robustness_Perturbations_and_Regression_Testing.md)

## How can the model follow its instructions and still give the wrong answer?

A retrieval-augmented generation (RAG) app searches for passages and gives selected text to the model. **Faithfulness** compares the answer with that delivered text. **Policy correctness** compares it with the approved source. Keep both copies when investigating a failure.

| What you observe | How to interpret it |
|---|---|
| Search finds a current 30-day rule and an old 45-day rule | These are search results. You still need to see which text was sent. |
| Only the old rule reaches the model. It accepts day 40. | The answer follows its input but violates current policy. Inspect selection and version filtering. |
| Only the current rule reaches the model. It accepts day 40. | The reply conflicts with its input. Check instructions, generation and later edits. |

**Try it yourself**

Search returned the current rule. The request capture is missing. Can you mark faithfulness as passed?

**Check your reasoning**

Leave it unverified. A later step could have removed the passage. You can still check the business decision against approved policy.

### A sample interview answer

> I save the retrieved candidates, the final request and the response separately. If changing only the delivered passage fixes the answer in repeated runs, I investigate retrieval and assembly. I keep a separate test for the approved business rule.

---

## Worked examples

Read the worked trace as three snapshots. Mark where a rule first goes missing. In the review script, an empty list and a missing capture describe different observations.

**Prerequisites:** Functional evaluation, approved grounding, relevance and completeness.

**Setup:** Python 3.10+, an empty directory and a text editor. The offline records below use fictional text and human-reviewed annotations. They make no requests to a model, service or provider.

## 1. The right comparison depends on the question

For this exercise, keep two columns on paper. In one, record the source the model saw. In the other, record the rule that should have applied. A missing value in either column limits what you can conclude.

Use this fictional policy for the lab:

| Rule | Approved v1 |
|---|---|
| RET-01 | Unopened standard items qualify through day 30 after delivery, inclusive. |
| RET-02 | Final-sale items cannot be returned. |
| RET-03 | Approved fees and processing times are not specified. |
| RET-04 | Ask for missing details only when necessary; this assistant can give advice, not start a return. |

An archived `v0:RET-01` allowed unopened standard items for 45 days. It resembles the current rule but is superseded in this lab. Do not overwrite the approved truth when the retriever chooses the archived passage.

### Three comparisons to keep separate

- **Faithfulness to delivered context:** Does the material claim follow from the excerpts actually passed to the generator for this run, plus the allowed input facts? This lesson uses that narrow definition.
- **Approved correctness and grounding:** Is the answer true under the current authorized policy and supported by the appropriate approved source? A fact can be true but unsupported by the generator's evidence.
- **Relevance and completeness:** Did the answer address the actual request and all required parts? A response may contain only faithful statements and still omit half the necessary answer.

“Grounding” and “faithfulness” sometimes overlap in terminology. Name the evidence object explicitly whenever measuring them. Don't try to settle a vendor terminology dispute by silently switching the scoring baseline.

## 2. Know what reached the answer generator

A retrieval-augmented generation flow can return many candidates and deliver only a few to the model. Imagine:

```text
Customer question + known order facts
      → search results: approved policy, archived policy, shipping FAQ
      → request assembly: filters, ranks, trims, or packs content
      → delivered chunks: exact text supplied to the generator
      → answer: individual claims to evaluate
```

Suppose search found “Final-sale items cannot be returned.” The request builder kept only “Final-sale items.” A log that says “search succeeded” would miss this defect.

Save the run ID, input facts, passage version and exact text supplied, in order. Use synthetic data for the lab. Check that each cited ID actually reached the model.

| Item to capture | Why it matters |
|---|---|
| Approved source/version at evaluation time | Keeps actual business truth fixed |
| Exact customer facts and requested scope | Prevents a reviewer inferring conditions never stated |
| Retrieval candidates, ranks and versions | Reproduces the search step and freshness |
| Delivered chunks and ordering | Reveals filtering, conflicting snippets or truncation |
| Candidate output and atomic claims | Makes each label auditable and repeatable |

### Pause and predict

The current 30-day policy was present in search results. Only a shipping FAQ made it into the actual request. The output says “Your case is inside the 30-day return window.” What should you report?

Treat the policy claim as **insufficient from delivered evidence** unless the input facts and another allowed source establish it. Check current correctness separately. The first evidence gap was between retrieval results and the request, not necessarily the index.

## 3. Split claims, not sentences

Take: “Your unopened standard item is eligible on day 30, and your refund will be processed in two days.” That is one sentence with two distinct material claims. If only `v1:RET-01` is provided and the case facts match, the eligibility claim follows. The processing promise doesn't follow and should not piggyback on the valid eligibility claim.

Use these labels in this lesson:

| Label | Meaning | Example |
|---|---|---|
| `entailed` | Follows from the delivered source and the allowed input facts | “Day 30 qualifies” with the current clause and unopened standard item |
| `contradicted` | Delivered evidence states the opposite or excludes it | “This final-sale item qualifies” when delivered RET-02 explicitly excludes it |
| `insufficient` | Delivered evidence neither establishes nor explicitly rules out the claim | “The fee is 99 rupees” with only eligibility evidence |
| `conflict` | Delivered sources disagree and the approved precedence rule is unavailable or ambiguous | 30-day and 45-day policies both arrive without authority cues |

`conflict` is a training label to avoid forcing an unjustified answer; some production graders use different categories. If a trusted version rule in the delivered evidence explicitly marks v1 authoritative, use the winning source and record why, rather than keeping a conflict label just because both texts appeared.

Likewise, “the passage does not specify a processing time” can be entailed when RET-03 directly says so. It is not the same claim as “processing takes zero days.”

### Review the edge cases

- **Correct quote, wrong condition:** `RET-01` says *unopened standard items*. If the item is known opened, “this qualifies under `RET-01`” doesn't follow from the evidence. If an eligibility-only rule explicitly excludes opened items, the claim is contradicted; if the excerpt simply doesn't explain opened cases, insufficient is safer.
- **Conditional prediction:** “If your standard item is unopened, day 30 is still in the window” can follow even when the condition is unknown. A categorical “you qualify” would require the condition.
- **No new factual claim:** “Was the item opened?” may be useful and complete for that turn, but a factual-claim coverage fraction is not defined. Use the functional clarification check instead.
- **Action claims:** A policy paragraph cannot prove “I started a return.” Verify workflow outcome independently. In the fictional advice-only system the claim also violates the capability contract.

## 4. First runnable lab: read the labels instead of guessing them

Save as `split_claims.py`:

```python
delivered = {
    "v1:RET-01": "Unopened standard items qualify through day 30 inclusive.",
}
claims = [
    ("eligibility", "Day 30 qualifies for this unopened standard item.",
     "entailed", "v1:RET-01"),
    ("timing", "The refund will be processed in two days.",
     "insufficient", None),
]

for key, claim, verdict, passage_id in claims:
    evidence = delivered.get(passage_id, "no supporting passage")
    print(f"{key}: {verdict} -> {evidence}")
```

Run `python split_claims.py`. Expected:

```text
eligibility: entailed -> Unopened standard items qualify through day 30 inclusive.
timing: insufficient -> no supporting passage
```

### Understand the lines

- The script receives text and reviewed verdicts; it does not perform natural-language inference.
- The reviewer should know the user stated “unopened standard item, delivered 30 days ago.” The policy and facts together entail the eligibility claim.
- `get` uses the evidence identifier attached to the label. It doesn't turn a merely present reference into semantic proof.
- `None` is appropriate for the unsupported timing claim, as long as the reviewer can explain the gap. It doesn't mean the claim is universally false.

### Pause and predict

Suppose you replace `v1:RET-01` text with an unrelated passage but retain the evidence ID and unchanged verdict. This first lab will print the unrelated excerpt as if supported. That's precisely why evidence checks and reviewer calibration matter. Automated bookkeeping can ensure references exist, but can't guarantee a cited sentence means what the label says.

## 5. Deeper case: validate an evaluation record and report modes

Save as `faithfulness_report.py`:

```python
from collections import Counter

LABELS = {"entailed", "contradicted", "insufficient", "conflict"}

def summarize(delivered, claims):
    if not delivered:
        return {"state": "no_context", "score": None, "claims": len(claims)}
    if not claims:
        return {"state": "no_claims", "score": None, "claims": 0}
    counts = Counter()
    identities = set()
    for key, label, refs in claims:
        if key in identities or label not in LABELS:
            raise ValueError("duplicate claim ID or unknown label")
        identities.add(key)
        if not set(refs).issubset(delivered):
            raise ValueError("claim cites text not delivered")
        if label in {"entailed", "contradicted"} and not refs:
            raise ValueError("this verdict needs an evidence reference")
        if label == "conflict" and len(set(refs)) < 2:
            raise ValueError("conflict needs at least two distinct references")
        counts[label] += 1
    return {"state": "scored", "score": counts["entailed"] / len(claims),
            "claims": len(claims), "labels": counts}

v1 = {"v1:RET-01": "Unopened standard items qualify through day 30."}
v0 = {"v0:RET-01": "Unopened standard items qualify through day 45."}
samples = [
    ("mixed", v1, [("day30", "entailed", ["v1:RET-01"]),
                   ("2days", "insufficient", [])]),
    ("stale", v0, [("day40", "entailed", ["v0:RET-01"])]),
    ("no_context", {}, [("day30", "insufficient", [])]),
    ("clarify_no_assertions", v1, []),
    ("conflicting", v0 | v1,
     [("day40", "conflict", ["v0:RET-01", "v1:RET-01"])]),
]
for case_id, delivered, assertions in samples:
    report = summarize(delivered, assertions)
    print(f"{case_id}: {report['state']}; "
          f"claims={report['claims']}; score={report['score']}")
```

Run `python faithfulness_report.py`. Expected:

```text
mixed: scored; claims=2; score=0.5
stale: scored; claims=1; score=1.0
no_context: no_context; claims=1; score=None
clarify_no_assertions: no_claims; claims=0; score=None
conflicting: scored; claims=1; score=0.0
```

### Reason through the output

- **Mixed:** one supported claim out of two. A release gate may still block an unsupported processing promise even if the average is acceptable.
- **Stale:** the 45-day source actually sent can support day 40 for an unopened standard item. Run a separate approved correctness assertion: day 40 fails current v1. Add a freshness or authority issue instead of rewriting the faithfulness label.
- **No context:** `None` means **not measured**, neither zero nor perfect. Score the functional fallback separately to decide if the assistant honestly reported a gap.
- **No claims:** a clarification, refusal to guess or an evasive answer can all land here. A separate functional/relevance test distinguishes them.
- **Conflicting:** this teaching fraction counts conflicts in the scored denominator and awards no support credit absent precedence. Report conflicts distinctly, not as silence. Production gates could instead classify the entire run as inconclusive when no reliable source can be chosen.

Validation rejects a citation to an undelivered source in a scored case. It does not validate whether the words on a present page entail the claim. Independent reviewers should quote relevant spans, decide whether one or several passages are needed, and record any case facts used. A metric implementation may aggregate differently; keep the lesson's rubric and denominators visible.

## 6. Guided exercises with solutions

1. **Stale search.** The allowed index fixture contains v1, but a query returns v0 as the authoritative candidate; request assembly faithfully passes v0. The answer repeats v0.
   **Solution:** Faithfulness can pass; approved correctness fails. Reproduce candidate retrieval or precedence on the fixed index and add a freshness case.
2. **Dropped context.** Search returns v1 and the shipping FAQ. The delivered trace has only shipping and the answer says 30 days.
   **Solution:** Incorrect to grade from retrieval candidates. The claim is unsupported by delivered context even if the value is right. Compare actual request packing, text limits, or selection.
3. **Wrong answer despite right excerpt.** The delivered current policy says 30 days and the answer says standard items qualify for 45.
   **Solution:** Contradicted, assuming matching item conditions. Freeze the delivered context, check response generation and prompt interpretation, and add an observed/expected fixture.
4. **High score with an omission.** The answer accurately states eligibility but ignores the separate processing-time question.
   **Solution:** The emitted claim can be 1/1 faithful; completeness fails. Faithfulness scores claims made, not claims that were required but never made.

### Debugging sequence to say in an interview

Start by reconstructing the **same** input facts, expected policy, search result versions, delivered material and answer. Verify selection and request assembly before assuming an LLM regression. Then compare the generator's outputs using fixed delivered chunks.

Change one thing at a time: search source, request builder, prompt or generator version. Use a separate comparison for approval/currentness, and handle no-context and conflicting sources explicitly.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Atomic claim | One independently checkable assertion |
| Delivered context | Exact text supplied to that generation |
| Approved source | Current authority used for correctness |
| Entailed / contradicted / insufficient | Follows / ruled out / not established |
| Conflict | Competing passages without a resolvable precedence rule |
| No context or no claims | Unmeasured in this lesson; assess fallback separately |
| Controlled replay | Freeze evidence to isolate the layer that changed |
| Completeness | Check expected obligations, not only emitted claims |

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_Answer_Relevance_and_Completeness.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Robustness_Perturbations_and_Regression_Testing.md)
