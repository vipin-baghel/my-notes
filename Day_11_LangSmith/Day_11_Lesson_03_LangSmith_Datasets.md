# Day 11 -- LangSmith for SDET 3 / GenAI Quality Engineer

## Lesson 3: Datasets, Reviewed Examples, and Frozen Snapshots

### Learning objectives

- Distinguish a candidate app run from a reviewed dataset example and an evaluation experiment.
- Turn a synthetic trace failure into independent QA test data without copying the bug into the expectation.
- Design useful slices, stable example IDs, and scenario-family splits.
- Validate an offline manifest, fingerprint a frozen snapshot, and detect leaks or missing labels.
- Explain what should be pinned before comparing candidate and baseline.

**Prerequisites:** Day 8 goldens and calibration, and Day 11 tracing/debugging.  
**Setup:** Python 3.10+, no account or remote storage. All records use fictional Returns Desk evidence. Each complete code block is a standalone offline script. Use an empty directory and do not copy output transcripts into the .py files.

------------------------------------------------------------------------

## 1. A trace is a source of cases, not a source of truth

The latest Returns Desk trace contains this output: “Day 31 is eligible for a return.” We want to add a test to catch future mistakes. A beginner might copy the question into a dataset and label the observed answer as expected. Now a future model that correctly says ineligible would fail. The dataset has enshrined the defect.

A LangSmith **dataset** organizes examples. An **example** contains inputs, can carry reviewed reference outputs and metadata, and is suitable for repeatedly evaluating an application. An **experiment** contains actual target runs on examples and observed feedback. A **trace** describes an execution and may contain material worth reviewing. Do not use these terms interchangeably.

| Artifact | For one fictional return | Role |
|---|---|---|
| Trace | Candidate asked about day 31 and replied “eligible” | What happened |
| Example input | Standard, unopened, 31 calendar days since delivery | What to ask again |
| Example reference | ineligible, approved RET-01@ret-v1 | What should happen |
| Example metadata | boundary slice, case ID, source revision and review status | How to select, reproduce and audit |
| Experiment output | Baseline ineligible, candidate eligible | Actual behavior compared against reference |

The approved synthetic policy is RET-01: standard unopened goods may be returned through day 30 inclusive. RET-02: final-sale goods cannot be returned. RET-03: fee and processing timing unspecified. The assistant advises; it cannot confirm returns, labels or refund completion. A reviewed expected response may be a structured decision and required/excluded facts, not a mandatory exact sentence. Choose exact strings only where wording is contractually required.

### Pause and predict

The trace has a returned fee number and a reviewer sees no authoritative fee information. What should the new reference say? Unknown or not specified, depending on the approved contract. The observed amount belongs only in reviewed diagnostic evidence (and may be omitted if not necessary). If all we know comes from the candidate, we lack a reviewed oracle; mark the case pending instead of copying the number or inventing a new policy.

------------------------------------------------------------------------

## 2. First offline lab: convert a safe trace to a new example

Save as `make_example.py`. The record maps only allowed synthetic facts to model inputs. The expected value is from an approved source, not from the candidate. Metadata is for the harness, not for the target to read.

```python
def make_example(trace, reviewed, *, split):
    if trace["case_id"] != reviewed["case_id"]:
        raise ValueError("trace/reference mismatch")
    if reviewed["status"] != "approved":
        raise ValueError("reference not approved")
    return {
        "id": trace["case_id"],
        "inputs": {
            "item_type": trace["item_type"],
            "condition": trace["condition"],
            "age_days": trace["age_days"],
        },
        "outputs": {
            "decision": reviewed["decision"],
            "rule": reviewed["rule"],
        },
        "metadata": {
            "family": trace["family"],
            "slice": "boundary",
            "split": split,
            "policy_version": reviewed["policy_version"],
        },
    }


observed = dict(case_id="RET-31", family="outside-window-A", item_type="standard",
                condition="unopened", age_days=31, answer_decision="eligible",
                raw_text="private-looking synthetic note that should not be copied")
reference = dict(case_id="RET-31", decision="ineligible", rule="RET-01",
                 policy_version="ret-v1", status="approved")
example = make_example(observed, reference, split="development")
print("inputs:", example["inputs"])
print("reference:", example["outputs"])
print("trace:", observed["answer_decision"])
print("split:", example["metadata"]["split"])

assert example["outputs"]["decision"] != observed["answer_decision"]
assert "raw_text" not in example["inputs"]
assert "decision" not in example["inputs"]
try:
    make_example(observed, dict(reference, status="pending"), split="development")
except ValueError as error:
    print(error)
else:
    raise AssertionError("unreviewed example was accepted")
```

Run `python make_example.py`. Expected:

```text
inputs: {'item_type': 'standard', 'condition': 'unopened', 'age_days': 31}
reference: {'decision': 'ineligible', 'rule': 'RET-01'}
trace: eligible
split: development
reference not approved
```

### Follow the data step by step

1. Verify that trace and review refer to the same stable scenario. In a larger harness also check the exact input facts and intended reference version, because an unchanged ID can hide a modified record.
2. Filter input fields deliberately. Don't copy entire trace objects or labels into the application input. If the app sees `expected_decision`, the experiment becomes a test of copying the answer key.
3. Put rule reference in expected outputs only because the independent evaluator needs it. The target can receive legitimate policy text through its normal interface; the test reference must remain separately controlled. A test deliberately targeting explanation wording might use expected key facts rather than one answer.
4. Mark the extracted case as development. It came from a known failure and may be used to tune the fix. Calling it an unseen holdout would overstate how independently you've evaluated the repaired system.
5. Reject pending labels. In a collection workflow you may store review items somewhere outside scored datasets, but a pending case shouldn't earn scored-release coverage. When disagreement reflects missing policy, record the ambiguity rather than picking a convenient expected result.

------------------------------------------------------------------------

## 3. Design coverage before collecting lots of rows

A test dataset with thirty variations of “May I return this on day 30?” covers presentation variation but not thirty independent policy situations. Count scenario families as well as examples. A family groups closely related facts or paraphrases. Use slices for risk reporting: boundary, final-sale, ambiguous input, unknown fee or timing, stale source, and inappropriate action claims can reveal different weaknesses.

| Split or lane | What to use it for | What not to do |
|---|---|---|
| Development | Known failures and examples used to change prompt/code | Present those scores as unseen validation |
| Calibration | Reviewed examples for tuning a judge threshold or rubric | Tune and report on the same holdout |
| Holdout | Protected families for a fresh assessment | Move paraphrases from a tuned family here |
| Smoke | Intentional concise selection from an approved lane with declared scope | Treat a small subset as full risk coverage |

Variants of the same source scenario should stay in one split. For example, if a development case uses a boundary example authored as day 30 in one locale, also keep its paraphrases and translations with that family. Make an independent boundary family in holdout using independently varied context and reviewed facts rather than simply rewording. Independence matters more than row-count quotas. For high-risk slices, define the minimum number of **reviewed** cases and independent families, plus whether synthetic coverage is sufficient for the release question.

Write down the allowed input contract and exceptions first. Does “30 days” mean calendar days in the order’s locale or elapsed hours? Does final-sale status take precedence if the date is missing? Use authoritative requirements for such decisions. If they remain unsettled, keep examples pending until reviewers resolve them. Do not flip a known reviewed reference when the current candidate contradicts it. Only change it with a documented policy update and new version.

### Snapshot two distinct things

The **dataset snapshot** freezes example identifiers, inputs, reviewed outputs, relevant metadata, and version. The **run manifest** states which exact snapshot and cases were actually expected, app and retrieval revisions, evaluators/rubric, and planned repeats. Both candidate and baseline should reference the intended snapshot. Since systems may allow edits to a dataset, do not rely on the visible title “Returns QA” as proof both used the same revision. A digest is an equality check for a canonical serialization, not proof that a service actually executed that snapshot.

------------------------------------------------------------------------

## 4. Second offline lab: fingerprint and audit the example manifest

Save as `snapshot_lab.py`. This toy manifest accepts a subset with a reviewed reference for each row, rejects same-family split leakage, and calculates a fingerprint. The examples are tiny; do not read the number of cases as a production sufficiency claim.

```python
from collections import Counter
import hashlib
import json


def snapshot(examples, required):
    ids = [e["id"] for e in examples]
    if set(ids) != set(required) or len(ids) != len(set(ids)):
        raise ValueError("missing, unexpected or duplicate IDs")
    families = {}
    coverage = Counter()
    for row in examples:
        meta = row["metadata"]
        if not meta["reviewed"]:
            raise ValueError(f"unreviewed label: {row['id']}")
        prior = families.setdefault(meta["family"], meta["split"])
        if prior != meta["split"]:
            raise ValueError("family crosses splits")
        coverage[(meta["split"], meta["slice"])] += 1

    stable = json.dumps(sorted(examples, key=lambda e: e["id"]),
                        sort_keys=True, separators=(",", ":"), allow_nan=False)
    digest = hashlib.sha256(stable.encode("utf-8")).hexdigest()
    return digest, coverage


def row(case_id, family, split, age, expected):
    return dict(id=case_id, inputs={"age_days": age, "type": "standard"},
                outputs={"decision": expected},
                metadata={"family": family, "split": split, "slice": "edge",
                          "reviewed": True, "policy_version": "ret-v1"})


a = row("A", "cal-family", "calibration", 30, "eligible")
b = row("B", "hold-family", "holdout", 31, "ineligible")
first, coverage = snapshot([a, b], {"A", "B"})
print("reorder stable:", first == snapshot([b, a], {"A", "B"})[0])
print("holdout edge cases:", coverage["holdout", "edge"])
edited = dict(b, outputs={"decision": "eligible"})
print("reference change detected:", first != snapshot([a, edited], {"A", "B"})[0])
leak = dict(b, metadata=dict(b["metadata"], family="cal-family"))
for rows in ([a, a], [a, leak], [a]):
    try:
        snapshot(rows, {"A", "B"})
    except ValueError as error:
        print(error)
    else:
        raise AssertionError("invalid manifest was accepted")
```

Expected:

```text
reorder stable: True
holdout edge cases: 1
reference change detected: True
missing, unexpected or duplicate IDs
family crosses splits
missing, unexpected or duplicate IDs
```

### Trace the validation rules

- The manifest comparison catches missing and extra IDs. Set equality alone would overlook duplicate delivery, so check original cardinality as well. A real system should also assert uniqueness in the expected manifest before accepting it.
- Families cannot cross calibration and holdout simply because rows have different IDs. Detect leakage using a designated family scheme; sophisticated variant detection can supplement explicit grouping but shouldn't replace review.
- Sort example rows and JSON keys to make content order irrelevant for this fingerprint. Semantic order **inside** lists, such as conversation turns, remains relevant. Define serialization and escaping intentionally rather than comparing ad hoc object representations.
- The counter makes a tiny coverage summary possible. Enforcement would additionally compare a written minimum per split and risk slice. A digest matching doesn't prove associated labels are correct or that a target really used them.
- A reference edit changes the digest. Preserve the previous version and label why the change occurred: correction, new policy, or new test coverage. Do not rewrite earlier experiment outcomes to match a revised oracle.

See the official [LangSmith dataset guide](https://docs.langchain.com/langsmith/manage-datasets) for current examples and documented dataset management, and [evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts) for the relationship among examples, target runs and evaluation. This lesson does not call the SDK or create a live dataset. If an approved workspace is later used, verify selected examples, access, storage and retention before uploading anything; use only permitted synthetic material.

------------------------------------------------------------------------

## 5. Guided exercises and worked answers

1. **The app says “day 31 qualifies.” Should that be a reference?** No. Store the eligible claim only as diagnostic actual evidence. Review intended policy independently and expect ineligible. Start the new regression in development because you already saw it and may tune against it.
2. **Ten wording variants are split five/five for calibration and holdout.** Put a family in just one split, then collect a genuinely different scenario for the other. Report case and distinct family counts.
3. **The named dataset was edited during baseline/candidate comparison.** Freeze the same snapshot and rerun both, or explicitly compare only a verified identical overlap while reporting excluded scope. Different datasets invalidate an unqualified metric delta.
4. **A required slice has twelve rows but only two have approved labels.** Report two reviewed rows, and count distinct families rather than blindly claiming coverage. Hold where the stated release minimum is not satisfied.

## 6. Independent exercise: build a versioned Returns Desk mini-dataset

Create 12 synthetic reviewed cases across deadline, final-sale, missing facts and unknown fee. Use two separate relevant splits plus a development fixture derived from an observed failure. Include near-duplicate variants but keep their family members in one split, and reserve at least one genuinely different holdout family.

```python
# starter: validate_snapshot.py
def freeze_examples(records, expected_ids, required_coverage):
    # TODO: validate reviewed references, unique IDs, and family separation.
    # TODO: calculate reviewed coverage by slice and split.
    # TODO: return a canonical snapshot digest without changing source records.
    raise NotImplementedError
```

**Acceptance:** Submit JSONL or Python fixtures, independent expected decisions and policy refs, manifest with minimum split-slice coverage, and local outputs for valid/lost/duplicate/unreviewed/leaky cases. Mutate one reference in a copied record and verify the fingerprint changes. Show your approved target input excludes reference data. Keep a short changelog for a hypothetical policy revision and preserve original results. No remote upload is required.

## 7. Interview assessment

### Six multiple-choice questions

1. Where do actual candidate answers belong? A. As golden truth B. Run output C. Scenario ID.
2. A failure is discovered during tuning. Where put the extracted regression first? A. Protected holdout B. Calibration by coincidence C. Development.
3. Paraphrases of one scenario belong: A. In one split by family B. Randomly mixed C. All in expected output.
4. A matching digest proves: A. Labels are true B. Canonical content matches C. The provider ran it.
5. The candidate gets expected decision in its input by mistake. This is: A. Good quality evidence B. More diverse data C. Reference leakage.
6. Two experiments use different dataset revisions. Best initial step: A. Compare averages anyway B. Verify/pin a common snapshot C. Remove all failed rows.

**Explained key:** 1 B, never confuse observation and oracle. 2 C, the failure already informed the fix. 3 A, closely related rows must not leak. 4 B, equality isn't proof of review or execution. 5 C, the target should only receive legitimate inputs. 6 B, comparable evidence requires a common case set.

### Three open interview questions

1. How do you turn a recorded agent failure into a reviewed dataset example without teaching to the holdout?
2. Which metadata would you pin to compare two candidate experiments reproducibly?
3. How would you report good overall scores with missing approved examples in a critical slice?

## 8. Pass checklist

Get at least 5/6 MCQs and 80/100: independent evidence and example fields 25, coverage and split practice 30, local validation and reproducibility 30, honest interview reasoning 15. Do not pass if reference material leaks into target inputs or if missing reviewed coverage is hidden.

## Quick revision sheet

- Trace describes an observation. Example describes a reviewed test. Experiment measures runs.
- Stable case/family IDs support auditability and guard against split leakage.
- Count reviewed cases and distinct families by risk.
- Pin snapshots and validate exact manifest before comparing candidate and baseline.
- Preserve old versions after a reviewed policy change.
