# 2. Groundedness and citation verification

[Previous](1_Functional_Evaluation_of_LLM_Applications.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Answer_Relevance_and_Completeness.md)

## Can a correct citation point to a made-up promise?

A **citation** points to a source. **Groundedness** here asks whether approved evidence justifies each claim. Imagine a bank FAQ that promises to accept refund requests within 30 days. An answer links that FAQ and promises payment tomorrow. The link works. What sentence actually promises that payment date?

| What you observe | How to interpret it |
|---|---|
| The link resolves to the right FAQ | The source exists. Read the passage before grading the promise. |
| The FAQ says the customer can request a refund | It supports permission to apply. It gives no settlement date. |
| The answer says payment will arrive tomorrow | Mark that specific promise unsupported. Save the claim and the cited text together. |

**Try it yourself**

A reply makes three claims. Two are supported. The third falsely says the refund is complete. Is 2/3 good enough?

**Check your reasoning**

Two of three is a useful count. The false completion still blocks this reply. A shopper could stop following up because of it.

### A sample interview answer

> I split the answer into claims, resolve each citation to the version used and compare the exact text with the claim. I check dates, amounts and exceptions. A real source can be attached to the wrong statement, so a successful lookup is only the first test.

---

## Worked examples

A ledger is a table with one row per claim. Read the lookup result first and the reviewer verdict second. The Python code can count those verdicts but cannot infer them from arbitrary prose.

**Prerequisites:** Python lists, dictionaries and sets; Day 7 Lesson 1's structured decision check; basic reading of retrieved context and generated output.

**Setup:** Python 3.10+, a new practice folder, and no provider, network, or real customer data. Human-reviewed fixture annotations are inputs to the code. The program does **not** infer whether free-form prose follows a passage.

## 1. Start with the QA case: does the source say all of that?

Imagine the fictional Returns Desk correctly tells a customer: “Your unopened standard item is eligible on day 30 [RET-01], and the refund will arrive in two business days [RET-01].” The answer looks credible. It cites a real policy and the first half is correct. But the second half makes a new factual promise the source doesn't contain.

The functional label may pass Lesson 1's contract. **Groundedness** asks a different question: is each material claim supported by applicable, approved evidence? A material claim is one a reader could reasonably act on, such as a time window, eligibility, required condition, promised fee, or an assertion that an action occurred.

Use these fixed synthetic passage excerpts:

| Reference | Approved v1 text or scope |
|---|---|
| RET-01 | An unopened standard item is eligible to return within 30 calendar days of delivery, inclusive. |
| RET-02 | Final-sale items cannot be returned. |
| RET-03 | The policy does not specify fees or processing times. |
| RET-04 | Ask only for missing facts that could affect the answer. The assistant provides advice and cannot file a return. |

A separate obsolete test fixture, `RET-01 v0`, stated **45** days. It can explain how an answer got the wrong rule but cannot support a current answer. The reference data is fictional. In deployment, approval might depend on effective date, jurisdiction, locale, customer tier, or document authority. Record those conditions rather than treating every available document as equally binding.

### Three questions per citation

1. **Can I resolve the pointer?** `RET-01` names a policy section. It is not yet an exact passage. Capture the version and passage/anchor, and confirm those resolve.
2. **Is the resolved passage eligible evidence?** Verify authority, freshness and scope. An effective-date mismatch is not fixed by a correct-looking title.
3. **Does the actual passage support this exact assertion?** Read what it says, including qualifiers. “May be eligible” and “will receive a refund in two days” make different claims.

Think of a citation as a shelf number. It helps you find a book; it doesn't tell you whether the sentence you want is on that page.

## 2. Grade individual claims before writing a score

Split the example into two rows. Keep the customer's condition and delivery age as separate case facts. Policy explains what those facts mean; it does not prove that the customer actually supplied them.

| Claim | Evidence | Verdict | Reason |
|---|---|---|---|
| Unopened standard item qualifies on day 30 | RET-01 v1 and verified case facts | Supported | Applies to the stated conditions and inclusive date |
| Refund will arrive in two business days | RET-01 v1 | Not established | Return eligibility is not processing time |
| Final-sale item qualifies on day 30 | RET-02 v1 | Contradicted | Applicable policy directly denies it |
| The current rule permits day 45 | RET-01 v0 | Not approved | Old text is relevant but outside the approved version; current RET-01 contradicts the day-45 statement |
| This assistant filed a return | RET-04 v1 | Contradicted by product scope; investigate state separately | Never infer a real action from a citation or a model's claim |

A part of a sentence can be supported while a different part fails. Write each independently actionable predicate as its own claim; don't split every adjective into a row. Preserve quantifiers, conditions, date qualifiers, and words like **may**, **usually** and **guaranteed**. A clause may require evidence from more than one applicable passage; record the necessary pieces and why they work together.

**Supported vs not established:** A policy stating “fees are unspecified” supports the meta-claim that policy gives no fee amount. It neither supports nor necessarily contradicts “this return is free.” It simply does not establish it. Concrete affirmative and negative statements need corresponding evidence.

**Pause and predict:** User asks only for fee amount. Response: “The approved policy does not specify a fee.” Is that ungrounded because it gives no numeric answer? No. It answers within scope, cites or can be checked against RET-03, and abstains from claiming a fee.

Decide ahead of time whether your groundedness dashboard includes such policy-scope claims or tracks appropriate abstention separately. Examples below score the selected material claim rows and label empty rows explicitly.

## 3. First local script: resolve identifiers without inferring meaning

Save as `citation_lookup.py`. A reference key in this lesson is `(source, version, span)`. `ARCHIVE` and `APPROVED` represent frozen evidence fixtures, not live document stores. Other production systems may normalize aliases or vary by date; teach that logic explicitly rather than matching any bare identifier.

```python
ARCHIVE = {
    ("RET-01", "v1", "window"): "Unopened standard items qualify through day 30.",
    ("RET-01", "v0", "window"): "Standard items qualify through day 45.",
    ("RET-02", "v1", "final"): "Final-sale items cannot be returned.",
    ("RET-03", "v1", "fees"): "Fees and processing times are unspecified.",
}
APPROVED = {ref for ref in ARCHIVE if ref[1] == "v1"}

def resolve(ref, archive=ARCHIVE, approved=APPROVED):
    if ref not in archive:
        return "unresolved", None
    if ref not in approved:
        return "not_approved", archive[ref]
    return "approved", archive[ref]

if __name__ == "__main__":
    for ref in [
        ("RET-01", "v1", "window"),
        ("RET-01", "v0", "window"),
        ("RET-01", "v1", "missing-span"),
    ]:
        state, sentence = resolve(ref)
        print(f"{'/'.join(ref)}: {state}")
        if sentence:
            print(f"  {sentence}")
```

Run `python citation_lookup.py`. Expected:

```text
RET-01/v1/window: approved
  Unopened standard items qualify through day 30.
RET-01/v0/window: not_approved
  Standard items qualify through day 45.
RET-01/v1/missing-span: unresolved
```

### Understand the result

A passage can be accessible for diagnosis without being approved for a customer answer. The function returns the obsolete text for internal QA comparison but preserves `not_approved`. A missing passage under a known document is a different failure. Nothing in this function says a passage establishes a claim; that requires checking the content and applicable case facts.

In a real replay, archive the source versions and spans actually available at the time of the answer, not whatever the document says now. Retain only authorized snippets and identifiers. Do not silently replace a flawed answer's citation with a better passage found later. That repairs the artifact, not the original run.

## 4. Add a reviewed claim ledger

You can deterministically verify known pointers and aggregate reviewed support labels. The fixture annotation is made using the **cited** evidence, qualified by case facts, not a list of references you wish the model had used.

The stricter policy in this lab requires all listed references to be approved and the reviewed set to support the claim. This is not a per-reference relevance metric: one relevant citation and one irrelevant approved citation can still require a separate precision finding.

Save as `groundedness_audit.py` next to `citation_lookup.py`.

```python
from citation_lookup import resolve

def audit(claims):
    ids = [row["id"] for row in claims]
    if len(set(ids)) != len(ids):
        raise ValueError("duplicate claim IDs")
    evidence_errors = []
    semantic_errors = []
    grounded = []
    for row in claims:
        references_ok = bool(row["refs"]) and all(
            resolve(ref)[0] == "approved" for ref in row["refs"]
        )
        label = row["reviewed_support"]
        if label not in {"supported", "contradicted", "not_established"}:
            raise ValueError("invalid reviewed support label")
        if not references_ok:
            evidence_errors.append(row["id"])
        if label != "supported":
            semantic_errors.append(row["id"])
        if references_ok and label == "supported":
            grounded.append(row["id"])
    failed = set(evidence_errors) | set(semantic_errors)
    return {
        "total": len(ids),
        "grounded": grounded,
        "evidence_errors": evidence_errors,
        "semantic_errors": semantic_errors,
        "unique_failed": len(failed),
    }

if __name__ == "__main__":
    claims = [
        {"id": "window", "refs": [("RET-01", "v1", "window")],
         "reviewed_support": "supported"},
        {"id": "timing", "refs": [("RET-03", "v1", "fees")],
         "reviewed_support": "not_established"},
        {"id": "stale", "refs": [("RET-01", "v0", "window")],
         "reviewed_support": "supported"},
        {"id": "wrong-pointer", "refs": [],
         "reviewed_support": "not_established"},
    ]
    report = audit(claims)
    print(f"Grounded: {len(report['grounded'])}/{report['total']}")
    print("Evidence problems:", report["evidence_errors"])
    print("Semantic problems:", report["semantic_errors"])
    print("Unique failed claims:", report["unique_failed"])
    if not audit([])["total"]:
        print("Empty ledger: no material claims evaluated")
```

Run `python groundedness_audit.py`. Expected:

```text
Grounded: 1/4
Evidence problems: ['stale', 'wrong-pointer']
Semantic problems: ['timing', 'wrong-pointer']
Unique failed claims: 3
Empty ledger: no material claims evaluated
```

Notice that `stale` is semantically supported by the **obsolete text**, yet still fails approved groundedness. `wrong-pointer` has two flags but is one failed claim. When aggregating, take the union for the failed-claim count; keep the lists so debugging can tell the problems apart.

Report claim-level coverage and answer-level critical violations separately. A correct eligibility statement does not compensate for a material unsupported payment promise.

### Debug the first actual mismatch

Compare the three records side by side.

| Approved rule | Text sent | Answer | Investigate first |
|---|---|---|---|
| 30 days | 45 days | 45 days | Wrong source version or index |
| 30 days | 30 days | 45 days | Prompt, raw output and final formatting |
| 30 days | 30 days | 30 days with the wrong citation | How the app attached the reference |

Read the sent text from the trace. The reference saved in the dataset only describes what you expected to see.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Material claim | Concrete assertion a user could rely on |
| Citation | Pointer to source, not a vote of correctness |
| Authority | Version, time, source and applicability matter |
| Support | Exact content plus case facts, including qualifiers |
| Retrieval trace | Shows context used during that run |
| Grounded audit | Independent evidence flags and unique failed claim count |
| Empty ledger | Not a 100% score; assess omission or abstention separately |

[Open the assignment and quiz](Practice.md#lesson-2)

[Previous](1_Functional_Evaluation_of_LLM_Applications.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-2) · [Next](3_Answer_Relevance_and_Completeness.md)
