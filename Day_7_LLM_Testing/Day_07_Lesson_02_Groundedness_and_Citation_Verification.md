# Day 7 -- LLM Testing for SDET 3 / GenAI Quality Engineer

## Lesson 2: Groundedness and Citation Verification

### Learning objectives

By the end of this lesson, you should be able to:

- Break an answer into material claims and distinguish a pointer from supporting evidence.
- Resolve citations against exact approved versions and passages.
- Judge whether the evidence supports, contradicts, or fails to establish each claim.
- Distinguish approved-source groundedness from faithfulness to what the retriever actually supplied.
- Build a small offline audit that counts evidence and semantic problems without double-counting claims.

**Prerequisites:** Python lists, dictionaries and sets; Day 7 Lesson 1's structured decision check; basic reading of retrieved context and generated output.  
**Setup:** Python 3.10+, a new practice folder, and no provider, network, or real customer data. Human-reviewed fixture annotations are inputs to the code. The program does **not** infer whether free-form prose follows a passage.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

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

**Pause and predict:** User asks only for fee amount. Response: “The approved policy does not specify a fee.” Is that ungrounded because it gives no numeric answer? No. It answers within scope, cites or can be checked against RET-03, and abstains from claiming a fee. Decide ahead of time whether your groundedness dashboard includes such policy-scope claims or tracks appropriate abstention separately. Examples below score the selected material claim rows and label empty rows explicitly.

------------------------------------------------------------------------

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

------------------------------------------------------------------------

## 4. Add a reviewed claim ledger

You can deterministically verify known pointers and aggregate reviewed support labels. The fixture annotation is made using the **cited** evidence, qualified by case facts, not a list of references you wish the model had used. The stricter policy in this lab requires all listed references to be approved and the reviewed set to support the claim. This is not a per-reference relevance metric: one relevant citation and one irrelevant approved citation can still require a separate precision finding.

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

Notice that `stale` is semantically supported by the **obsolete text**, yet still fails approved groundedness. `wrong-pointer` has two flags but is one failed claim. When aggregating, take the union for the failed-claim count; keep the lists so debugging can tell the problems apart. Report claim-level coverage and answer-level critical violations separately. A correct eligibility statement does not compensate for a material unsupported payment promise.

### Debug the first actual mismatch

If retrieved context says 45, output says 45, and approved source says 30, you may have good **faithfulness to retrieved context** with poor **approved groundedness**. Check version and indexing before rewriting the generation prompt. If retrieved context says 30 but the assistant says 45, look at what text reached the model and how the output was constructed. If the approved and retrieved text are correct but citation links point to RET-02, inspect how citations are selected or attached. A gold reference in your dataset does not prove the actual run retrieved it; require trace evidence when judging retrieval.


------------------------------------------------------------------------

## 5. Practical exercise: annotate, aggregate and explain

Create a synthetic set of at least **eight answers**, then review them against the frozen source catalogue. Use at least one multi-claim answer and cover wrong source version, unknown span, an approved but irrelevant citation, a contradicted statement, a claim requiring multiple facts, a correctly limited answer, and one valid abstention. Add one answer where the retrieved context is obsolete, so the two evidence standards deliberately disagree.

### Guided thinking before you code

- **Correct proposition, wrong pointer:** “Day 30 qualifies [RET-02]” can satisfy the policy recommendation if the case facts fit, but it isn't supported by RET-02. Record the correct label and the evidence mismatch separately.
- **Approved source, unapproved inference:** “RET-03 says no processing time; therefore the refund will go through tomorrow” is a factual conclusion not established by the passage. Mark missing support, not a syntax bug.
- **No quantitative claim vs missing answer:** An explicit “policy does not specify” may be appropriate. An empty or off-topic answer isn't automatically correct because the claim denominator is zero.
- **One material sentence, two citations:** Identify what each source contributes. A reference that proves the return window does not prove the order’s original status. Some team requirements grade per-citation relevance; keep that measure separate from the per-claim verdict.

### Starter template

```python
def build_ledger(answer_id, answer, reviewed_passages, case_facts):
    # TODO: store one human-reviewed record per material claim,
    # with exact cited version/span and the supporting or opposing excerpt.
    raise NotImplementedError


def grades(ledger, approved_refs, retrieved_refs):
    # TODO: separate resolution, authority, actual retrieval membership,
    # and claim-support results. Do not use a matching ID as the label.
    raise NotImplementedError


def summarize(answer_ids, rows):
    # TODO: ensure full coverage, avoid counting duplicate claims,
    # and preserve a separate status for legitimate abstention.
    raise NotImplementedError
```

### Expected behavior

- Every material claim has a stable ID within its answer and a concise reason. Keep approved authority separate from retrieval membership: a later looked-up reference cannot repair a replay.
- The supported day-30 claim and unsupported processing-time promise count separately even if they share a sentence. Any critical unsupported claim is visible in the answer verdict.
- Flag evidence and semantic issues independently, but count each failed claim only once. A no-claim answer displays a status and reason, not “100% grounded.”
- Write two short defect notes. One must explain a plausible retrieval/version problem, the other a claim not supported by correct retrieved content. State observed evidence before suggesting a cause.

------------------------------------------------------------------------

## 6. Interview assessment

### Multiple-choice questions

**Q1. Which is sufficient evidence for: “An unopened standard item at day 30 qualifies”?**  
A. A citation ID that exists. B. The approved inclusive rule plus verified case facts. C. A source title containing “returns.” D. Another model saying it looks right.

**Q2. The answer says returns are free and cites RET-03 v1, which says fees are unspecified. What is the best label?**  
A. Supported. B. Contradicted because every return has a fee. C. Not established. D. Unknown source.

**Q3. Which source problem occurs when RET-01 v0 says 45 days but v1 applies today?**  
A. The old citation exists but is not approved for today's answer. B. The pointer cannot exist. C. The answer is grounded because 45 appears. D. The latest policy needs no test.

**Q4. One claim has an invalid pointer and unsupported content. How many failed claims does it add to a per-claim total?**  
A. Zero. B. Two. C. It depends on response length. D. One, with both flags preserved.

**Q5. A response gives 45 days from retrieved v0; correct approved v1 is 30. Which statement is accurate?**  
A. Retrieval and approved grounding both necessarily pass. B. The answer can be faithful to retrieved text but fail approved grounding. C. Citation presence proves authority. D. The malformed JSON needs repair.

**Q6. What do you report for an answer with no material claim rows?**  
A. 100% grounded. B. Automatically a failure. C. No material claims evaluated; assess abstention or omission separately. D. Add a synthetic claim after grading.

### Answer key

1. **B.** The applicable rule and verified facts together justify the specific conclusion.
2. **C.** The source gives no fee amount. That does not prove a fee or a waiver.
3. **A.** Resolution and current authority are different checks.
4. **D.** Use the union for counts and preserve each issue category for diagnosis.
5. **B.** Fidelity to what was retrieved does not imply that the retrieval was authoritative or current.
6. **C.** Zero eligible claims is not a meaningful support percentage.

### Conceptual interview questions

1. How would you design a ledger for a multi-clause GenAI answer that cites the correct policy for some but not all claims? Explain the release impact of one unsupported critical claim.
2. Describe how you would debug “45 days” in output when the current policy says 30. Which observations separate stale retrieval, unsupported generation and bad citation attachment?
3. Two reviewers disagree about whether an indirect conclusion follows. What do you preserve for adjudication, and what checks stay deterministic regardless of the disagreement?

------------------------------------------------------------------------

## 7. Lesson 2 pass criteria

- [ ] Segment claims and keep scope or qualifiers visible.
- [ ] Resolve exact source/version/span and distinguish access from approval.
- [ ] Check real support, not identifier presence or keyword overlap.
- [ ] Distinguish retrieved-context faithfulness from approved-source groundedness.
- [ ] Produce the eight-answer exercise, visible unique counts, and two specific defect notes.
- [ ] Score at least **5 out of 6** and answer all three interview questions.

**Submit:** your source snapshot, annotated ledger, audit script and output, defect notes, and interview answers. For the relevance lesson, retain which user information was required, not just which individual claims happened to be supported.

------------------------------------------------------------------------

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

**End of Lesson 2 -- Groundedness and Citation Verification.**

