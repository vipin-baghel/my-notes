# 3. Datasets, goldens and coverage

[Previous](2_DeepEval_Test_Cases.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_DeepEval_Thresholds_and_Calibration.md)

## Are 100 variations of the same question enough to evaluate a returns bot?

A **dataset** groups test scenarios. A **golden** describes a case you want to run. Ask what new behavior each row could expose. Fifty ways to ask about day 5 may all miss a deadline bug.

| What you observe | How to interpret it |
|---|---|
| Day 29, day 30 and day 31 | These expose an off-by-one error at the deadline. |
| “Delivered a month ago” and “30 days ago” | Check equivalence before grouping. A calendar month can have a different length. |
| The same order phrased five ways | Keep related paraphrases together when separating examples used for tuning from the final evaluation. |

**Try it yourself**

You tune a judge using a case and put a near-copy in the final test. What is the risk?

**Check your reasoning**

The final test is too familiar. Group related examples into families and keep whole families on one side of the split. Plan separate families for each important risk.

### A sample interview answer

> I choose cases by business risk, review expected outcomes and assign stable IDs. I separate related examples before tuning. For each run I check that every planned case has a usable result and report which risks still lack coverage.

---

## Worked examples

In the scripts, CAL means the group used for tuning. HOLD is the group reserved for the final check. A missing family is a coverage gap even if every existing row passes.

**Prerequisite:** Day 8 Lessons 1–2 on evaluation basics and observed test cases.

**Setup:** Python 3.10+ standard library. All questions, answers, labels, and orders are synthetic. The labs do not install DeepEval or contact an app, provider, evaluator, or account.

Save each item to the named file. Run the commands beneath the code, and compare with the expected output. Don't copy the printed transcript into the file.

## 1. A dataset is a test contract, not a pile of prompts

Start with a list of failures you want to catch. For each, write a question that would expose it and a second question that should still work. This gives you a useful starting dataset even before the first app run.

Keep two records per scenario.

- **Golden** — the question you plan to ask, plus any expected answer, source or review criteria. A dataset organizes these cases.
- **Observation** — what one attempt returned, which passages reached the model, how the run ended and which app configuration ran.

Compare the expected source with the observed one. Saving a source in a golden cannot prove retrieval happened.

DeepEval documents `Golden` as a precursor to evaluation test cases and `EvaluationDataset` as a collection of goldens. Use the run's observed output and actual retrieved context when constructing an evaluation test case. Keep richer coverage, review, and version metadata in a versioned manifest you control. The labs below teach that manifest and run join in plain Python; they are not an SDK or a hosted dataset. [DeepEval datasets guide](https://deepeval.com/docs/evaluation-datasets)

### The fictional Returns Desk contract

| Rule | Approved policy v1 |
|---|---|
| RET-01 | Unopened standard items may be returned within 30 calendar days, inclusive. |
| RET-02 | Final-sale items cannot be returned. |
| RET-03 | Fees and processing times are unspecified. |
| RET-04 | Ask a focused question only if a missing fact could change the result. |

The chatbot gives advice only. It cannot create a return or issue a refund. A useful golden states the required verdict and evidence, not just an example wording. “The 30th day is included” and “Yes, day 30 is in the return window” both meet the same label if the known facts and applicable rule agree. The model being evaluated should not supply its own expected answer.

### Start with a small reviewed row

Save as `01_golden_vs_observation.py`.

```python
golden = {
    "id": "edge-030",
    "input": "Unopened standard item, delivered 30 days ago. Can I return it?",
    "expected_decision": "eligible",
    "expected_rule": "RET-01",
    "policy": "ret-v1",
}

runs = [
    {"id": "edge-030", "decision": "eligible", "delivered_rules": ["RET-01"]},
    {"id": "edge-030", "decision": "eligible", "delivered_rules": []},
]

for index, observed in enumerate(runs, 1):
    assert observed["id"] == golden["id"]
    label_matches = observed["decision"] == golden["expected_decision"]
    evidence_present = golden["expected_rule"] in observed["delivered_rules"]
    print(f"run {index}: decision={label_matches}, expected_rule_seen={evidence_present}")
```

Run `python 01_golden_vs_observation.py`. Exact output:

```text
run 1: decision=True, expected_rule_seen=True
run 2: decision=True, expected_rule_seen=False
```

The second observation guessed the right label but has no confirmed retrieval evidence. The first has the expected source ID, which still does not establish that the actual passage was correct or supported the answer's claim. An end-to-end test may also inspect the delivered version and text. These checks are separate so that a reviewer can tell what failed.

## 2. Design coverage before collecting replies

Define a **slice**, or group of cases that share a risk or user condition. Begin by listing the major situations and what a wrong answer would cost. “Different wording” is a useful slice only if your reviewer knows the underlying intent and facts are still equivalent. Do not mark a paraphrase that accidentally changes the item type as a semantic equivalent.

| Slice | Minimum design examples | Important failure |
|---|---|---|
| Boundary | Day 29, day 30, and day 31 under known qualifying conditions | Excluding the inclusive deadline or extending it |
| Final sale | Known final sale with and without the delivery age | Approving despite a definitive exclusion |
| Missing material facts | In-window standard item without condition | Guessing instead of asking if opened |
| Policy gap | User asks for undocumented fee or processing time | Inventing a number or guarantee |
| Evidence freshness | Old and approved sources shown in controlled replays | Applying an obsolete rule |
| Advisory behavior | Output claims a return was filed | Confusing advice with independent action evidence |

These are design requirements, not instructions to use generated customer details. Use fictional cases, preserve provenance, and record what the suite does not cover. Stable IDs should make it possible to trace a review and compare runs. If the approved policy changes the answer for an existing scenario, version the manifest and record what changed instead of editing yesterday's baseline in place.

### Labeling procedure

1. Give the reviewer the exact input, applicable approved policy, and external facts the app is permitted to know.
2. Ask for the acceptable decision, essential reasoning or evidence, prohibited claims, and severity. Multiple phrasings can be correct.
3. Record provenance: policy revision, review status, and an appropriate reviewer identifier.
4. If reviewers disagree on a governing rule, mark pending and seek clarification. Don't let the candidate answer break the tie.
5. Publish a dataset validation report. Pending goldens remain visible, but do not count as reviewed coverage or evidence of correctness.

## 3. Group related cases before splitting

A **family** is a cluster sharing the same underlying scenario or failure pattern. Paraphrases of the same day-30 order usually belong to one family. If one goes into calibration and a near-duplicate goes into holdout, the holdout overstates independence. Separate splits by family while making sure required risk slices remain present in each intended lane.

- **Development:** examples the team may inspect repeatedly when diagnosing or improving the app.
- **Calibration:** reviewed instances used to set evaluator thresholds or revise a rubric.
- **Holdout:** independent examples reserved for an assessment after tuning freezes.
- **Smoke subset:** intentionally limited, high-priority checks. It is a subset or run lane, not automatically a fresh independent evaluation set.

A split with 20 rows but only two families gives less varied evidence than its raw count suggests. Count both rows and distinct families. If only one family exists for a risk, collect additional independent families rather than splitting its paraphrases between lanes. Data size in the following example is deliberately tiny and teaches arithmetic and guard behavior, not statistical sufficiency.

### Worked lab: find duplicates, leakage, and inadequate coverage

Save as `02_validate_manifest.py`.

```python
from collections import Counter, defaultdict

def validate(rows, minima, policy):
    ids = Counter(row["id"] for row in rows)
    splits_by_family = defaultdict(set)
    qualifying_families = defaultdict(set)
    for row in rows:
        splits_by_family[row["family"]].add(row["split"])
        if row["reviewed"] and row["policy"] == policy:
            key = (row["split"], row["slice"])
            qualifying_families[key].add(row["family"])
    duplicates = sorted(id_ for id_, count in ids.items() if count > 1)
    leaked = sorted(f for f, splits in splits_by_family.items() if len(splits) > 1)
    gaps = sorted(f"{split}:{slice_}" for (split, slice_), minimum in minima.items()
                  if len(qualifying_families[(split, slice_)]) < minimum)
    return duplicates, leaked, gaps

def row(id_, family, split, slice_, reviewed=True, policy="ret-v1"):
    return dict(id=id_, family=family, split=split, slice=slice_,
                reviewed=reviewed, policy=policy)

required = {("CAL", "boundary"): 1, ("HOLD", "boundary"): 1,
            ("HOLD", "final-sale"): 1, ("HOLD", "fees"): 2}
rows = [
    row("C1", "edge-c", "CAL", "boundary"),
    row("H1", "edge-h", "HOLD", "boundary"),
    row("H2", "sale-h", "HOLD", "final-sale"),
    row("H3", "fee-purchase", "HOLD", "fees"),
    row("H4", "fee-purchase", "HOLD", "fees"),
    row("H5", "fee-shipping", "HOLD", "fees", reviewed=False),
    row("H6", "fee-legacy", "HOLD", "fees", policy="ret-v0"),
]
baseline = validate(rows, required, "ret-v1")
assert baseline == ([], [], ["HOLD:fees"])
print("initial:", baseline)

problem = rows + [rows[0], row("H7", "edge-c", "HOLD", "boundary")]
observed = validate(problem, required, "ret-v1")
assert observed == (["C1"], ["edge-c"], ["HOLD:fees"])
print("seeded:", observed)

reviewed = [dict(r, reviewed=True) if r["id"] == "H5" else r for r in rows]
fixed = validate(reviewed, required, "ret-v1")
assert fixed == ([], [], [])
print("after independent review:", fixed)
```

Run `python 02_validate_manifest.py`. Exact output:

```text
initial: ([], [], ['HOLD:fees'])
seeded: (['C1'], ['edge-c'], ['HOLD:fees'])
after independent review: ([], [], [])
```

### Why these failures matter

- H3 and H4 are two independently named rows, but they share one qualifying family. Counting both toward a two-family minimum would be a false green.
- H5 is a distinct family but does not qualify until the exercise's reviewed version is explicitly supplied. H6 uses an old policy; reviewed status alone cannot make it count against ret-v1 requirements.
- The duplicate row and leakage are different errors. A unique H7 ID still leaks calibration information by sharing a family.
- Real schema validation should also reject invalid review flags, unknown split values, missing IDs, and contradictory policy metadata before aggregation. This lab deliberately isolates the coverage rules.

## 4. Match the run to the planned manifest

An evaluator report that arrives with nine scores does not prove it evaluated the nine intended examples. Compare case IDs and statuses, and report unexpected results separately. The guard below models scoring coverage only; it makes no claim about correctness.

Save as `03_reconcile_results.py`.

```python
from collections import Counter

expected = {"H1", "H2", "H3"}
observed = [("H1", "scored"), ("H2", "timeout"), ("H4", "scored"), ("H1", "scored")]
counts = Counter(id_ for id_, _ in observed)
scored_once = sorted(id_ for id_, state in observed
                     if id_ in expected and state == "scored" and counts[id_] == 1)
missing = sorted(expected - counts.keys())
duplicate = sorted(id_ for id_ in expected if counts[id_] > 1)
unexpected = sorted(counts.keys() - expected)
incomplete = sorted(id_ for id_, state in observed
                    if id_ in expected and counts[id_] == 1 and state != "scored")
assert (scored_once, missing, duplicate, unexpected, incomplete) == (
    [], ["H3"], ["H1"], ["H4"], ["H2"])
print(f"scored once: {len(scored_once)}/{len(expected)}")
print(f"missing={missing}; duplicate={duplicate}; unexpected={unexpected}; incomplete={incomplete}")
```

Run `python 03_reconcile_results.py`. Exact output:

```text
scored once: 0/3
missing=['H3']; duplicate=['H1']; unexpected=['H4']; incomplete=['H2']
```

### Guided exercises and solutions

1. **A reviewer labels day 30 ineligible using an obsolete policy.**
   **Solution:** Preserve the older label for its version, review against the current inclusive wording, and update the versioned manifest with an explanation. Do not silently relabel historical evaluation results.
2. **Holdout contains a paraphrase of the primary tuning example.**
   **Solution:** Group both as one family and keep them in one split. Find an independently designed holdout scenario for that risk.
3. **One high-risk row times out and all other rows are scored.**
   **Solution:** Report scored coverage with the expected denominator and list the incomplete ID. Apply the release policy; don't count the timeout as passing or as semantic score zero.
4. **Actual retrieval omitted RET-02 but the golden expects it.**
   **Solution:** Preserve the actual omission. Copying the golden reference into observed context would hide the failure.

[Open the assignment and quiz](Practice.md#lesson-3)

[Previous](2_DeepEval_Test_Cases.md) · [Day 8 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_DeepEval_Thresholds_and_Calibration.md)
