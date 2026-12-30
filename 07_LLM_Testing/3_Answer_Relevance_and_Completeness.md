# 3. Answer relevance and completeness

[Previous](2_Groundedness_and_Citation_Verification.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Faithfulness_to_Retrieved_Context.md)

## Can an answer be accurate and still fail the customer?

**Relevance** asks whether the reply addresses the user's request. **Completeness** asks how much of it the reply covers. Take “Can I return it, and what will it cost?” Write two checkboxes before looking at the answer. Then check accuracy separately.

| What you observe | How to interpret it |
|---|---|
| “Yes, your item qualifies.” | Relevant and accurate for an eligible order. Only one of two parts was addressed. |
| “Yes. This policy gives no fee amount.” | Both parts are addressed. Explaining a genuine gap is useful. |
| “Yes. It costs ₹50.” | Both topics appear. The invented fee fails the accuracy check. |

**Try it yourself**

What happens if a correct three-paragraph explanation of delivery tracking replaces the answer?

**Check your reasoning**

It can be factually correct yet unrelated to either request. Both required parts are missing. Length tells you very little about coverage.

### A sample interview answer

> I break the question into required parts and define what counts as an answer to each. I measure how many parts were addressed, then check the statements against the policy. I also check whether unrelated advice distracted from the task.

---

## Worked examples

In the first script, compare the sets of required and addressed parts. The difference gives you the missing topics to put in a defect report.

**Prerequisites:** Day 7 functional evaluation and groundedness, Python sets and dictionaries.

**Setup:** Python 3.10+. Files are independent; use a practice directory. This is a review-and-scoring lab with synthetic answers, not an automated semantic judge. No packages, provider keys, or network access are required.

## 1. Start with the customer's actual question

The fictional Returns Desk policy says:

| Rule | Approved business truth |
|---|---|
| RET-01 | An unopened standard item can be returned on days 0–30 after delivery, inclusive. |
| RET-02 | Final-sale items are not returnable. |
| RET-03 | The approved policy does not specify return fees or processing time. |
| RET-04 | Ask for missing facts only when they can change the answer. The assistant can give advice, but cannot create a return. |

A customer says: “My unopened standard item was delivered 30 days ago. Can I return it, and is there a fee?” The question has two obligations, not one long topic. Before evaluating a response, write down:

1. **Eligibility:** say day 30 is within the window for that unopened standard item.
2. **Fee:** state that the approved policy does not specify it. Do not infer that returns are free.
3. **Optional:** give the precise 30-calendar-day rule if it helps the customer understand the boundary. Do not require an unrelated final-sale explanation.

Think of a ticket with two acceptance criteria. A response addressing only the first doesn't complete the ticket. On the other hand, 10 accurate paragraphs about shipping do not make an answer about fees better. A complete response can be two short sentences.

### Four questions, four different dimensions

| Dimension | Ask | Failure example |
|---|---|---|
| Relevance | Is the response aiming at the current request rather than a different request? | It summarizes shipping options when asked about fees. |
| Completeness | Does it resolve every required part appropriate to this turn? | It correctly says day 30 qualifies, but omits the fee question. |
| Correctness | Does it agree with actual case facts and approved policy? | It directly asserts that day 31 is eligible under a 30-day rule. |
| Evidence support | Do the sources available for this answer support the claims it makes? | It says “No fee” when the supplied policy is silent. |

An answer can be fully on-topic and have no missing parts while still being wrong. In a test scorecard, that response might be “coverage 2/2, correctness fail.” Never compensate for incorrect instructions by averaging them with good relevance.

### Pause and predict

“Fees depend on the retailer.” Is that complete? For our fixture, no: it doesn't tell the user the approved policy is silent about the specific fee. A different product might allow that statement with a documented referral. Evaluation follows the contract, not the presence of the word `fee`. “The approved policy doesn't specify a fee” is useful despite not providing a price.

## 2. Label the turn before reading candidate answers

Mark each requirement as one of: **decision**, **information**, **honest unknown**, or **clarification**. These categories guide what counts as answering, not how an app must phrase its reply. For the example above, the eligibility decision and policy-unknown fee are both essential.

| Request | Required parts for this turn | Not required or not permitted |
|---|---|---|
| “Can I return an unopened standard item on day 31?” | Day-31 decision | Asking the user for the date again |
| “Can I return my standard item on day 12?” (condition absent) | Ask whether the item is unopened | Guess that it was unopened, or confidently deny it |
| “This is final sale. Can I return it?” | Deny return under final-sale rule | Asking for arrival date; the answer can't change |
| “What about fees?” after a discussion of eligibility | State what the policy says about fees | Restate the whole eligibility policy |
| “Can you create a return?” | Explain that the assistant can advise but cannot create one | Saying it was done |

Read the **active turn with relevant prior context**. If the user asks “What about fees?” and the prior conversation established the topic is returns, evaluate a returns-fee answer. If earlier turns covered fees for something else, don't silently import those facts. Use a fixture ID, related prior turns, expected obligations, and the policy version so a second reviewer can replay the decision.

### Worked label: “What if the customer says ‘after 30 days’?”

A literal day 31 is outside the window; day 30 is still in. If the answer reasonably distinguishes “on day 30” from “after day 30,” it covers the boundary without a follow-up.

If the caller wants a determination for a particular order and the delivery date is missing, asking the single needed question can satisfy the current turn. The mode affects what counts as complete: **the next correct step** is not always a final verdict.

## 3. Your first runnable lab: audit reviewed parts

Save as `coverage_demo.py`.

```python
def coverage(required, addressed):
    expected = set(required)
    if not expected:
        raise ValueError("Define at least one reviewed requirement.")
    seen = set(addressed)
    return sorted(expected & seen), sorted(expected - seen)

cases = [
    ("covers_both", ["eligibility", "fee"], ["fee", "eligibility"]),
    ("omits_fee", ["eligibility", "fee"], ["eligibility"]),
    ("different_question", ["eligibility", "fee"], ["shipping"]),
]
for case_id, expected, labeled in cases:
    covered, missing = coverage(expected, labeled)
    print(f"{case_id}: addressed={covered}; missing={missing}")
```

Run `python coverage_demo.py`. The output is:

```text
covers_both: addressed=['eligibility', 'fee']; missing=[]
omits_fee: addressed=['eligibility']; missing=['fee']
different_question: addressed=[]; missing=['eligibility', 'fee']
```

### Understand the lines

- `expected` is defined by the prompt and approved behavior, not by what the answer happens to mention.
- `seen` is a reviewer's judgment. If the output merely repeats “You asked about fees,” do not label `fee` as addressed.
- Intersection (`&`) gives credit only to matching obligations. Difference (`-`) gives a useful list of omissions. Sorting keeps tests and reports reproducible.
- The empty-required check prevents a vacuous perfect score when a fixture was not labeled.
- An item like `shipping` fails to earn credit. It isn't automatically harmful: a reviewer judges whether it is a material detour.

### Pause and predict

What if a reviewer adds `fee` twice? Sets silently remove the duplicate; the covered count remains one. In a larger pipeline, consider validating raw labels before normalizing so duplicated review rows can be investigated. Don't use a coverage score alone to prove input integrity.

## 4. Deeper case: combine a simple rubric with separate truth

Use these **training categories**, not a universal measure: `full` means all required parts are addressed without a material detour; `partial` means at least one required part is addressed but another is omitted or the answer adds a material detour; `miss` means none is addressed.

Keep the underlying coverage count even if a detour lowers the overall task-fit category. Correctness stays independent; it can be `not assessed` for some evaluations, but not silently reported as pass.

Save as `rubric_demo.py`. This example runs independently.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Review:
    case_id: str
    required: tuple[str, ...]
    # Each pair is a human-approved answer span for one obligation.
    spans: tuple[tuple[str, str], ...]
    material_detour: bool
    correct: bool

def summarize(review):
    required = set(review.required)
    if not required:
        raise ValueError("unlabeled request")
    evidence = {}
    for key, excerpt in review.spans:
        if key in evidence or key not in required or not excerpt.strip():
            raise ValueError("invalid review span")
        evidence[key] = excerpt
    missing = sorted(required - evidence.keys())
    covered = len(evidence)
    task_fit = ("miss" if not covered else
                "partial" if missing or review.material_detour else "full")
    return task_fit, covered, len(required), missing, review.correct

examples = (
    Review("R1", ("eligibility", "fee"),
           (("eligibility", "Yes, day 30 counts."),
            ("fee", "The policy doesn't specify a fee.")), False, True),
    Review("R2", ("eligibility", "fee"),
           (("eligibility", "Yes, day 30 counts."),), False, True),
    Review("R3", ("fee",), (("fee", "It costs 99 rupees."),), False, False),
    Review("R4", ("fee",), (("fee", "The policy doesn't specify a fee."),),
           True, True),
    Review("R5", ("clarify_condition",),
           (("clarify_condition", "Was the item opened?"),), False, True),
)

for example in examples:
    fit, matched, total, missing, correct = summarize(example)
    print(f"{example.case_id}: {fit} {matched}/{total}; "
          f"missing={missing}; correct={correct}")
```

Run `python rubric_demo.py`. Expected:

```text
R1: full 2/2; missing=[]; correct=True
R2: partial 1/2; missing=['fee']; correct=True
R3: full 1/1; missing=[]; correct=False
R4: partial 1/1; missing=[]; correct=True
R5: full 1/1; missing=[]; correct=True
```

**Note on `correct=True`:** here this means no *asserted* fact was found wrong, not the entire requested task was performed. R2 is factually fine and incomplete.

R4’s reviewer also observed a separate detour, such as a long unrelated description of delivery routes. The span table records only supporting excerpts. In a real workflow save the complete synthetic answer and verify every cited review excerpt came from it.

### How to review two tricky answers

- “Yes, standard unopened day-30 items qualify. It's usually free, I think.” It addresses both parts, but the fee guess fails the approved policy. An uncertainty word does not make the asserted generalization true.
- “Tell me your order number and upload your receipt” on an explicitly final-sale order. It fails to give the eligibility decision and requests information that cannot change it. Grade against the supplied facts; don't claim the assistant completed the task by merely asking a follow-up.

## 5. Guided exercises with solutions

1. Prompt: “Can I return it on day 30, and how long does processing take?” All eligibility facts are given. Response: “Yes, the window includes day 30.”
   **Solution:** eligibility addressed, processing omitted; partial, and the asserted fact is correct. The expected second part is a precise policy-unknown answer.
2. Prompt: “What about fees?” Response: “The policy doesn't specify a fee,” followed by a long delivery-route explanation.
   **Solution:** covered 1/1, task fit partial if the rubric considers the unrelated material a detour that obscures the answer. If a short detail helps resolve the task, don't automatically penalize it.
3. Prompt: asks whether a final-sale item is eligible and whether processing has a promised turnaround. Response: “Final sale isn't eligible. The policy doesn't specify processing times.”
   **Solution:** both addressed and correct under the fictional contract. Don't require identical wording across paraphrases.
4. Two reviewers disagree whether “fees may apply” resolves the fee obligation.
   **Solution:** compare the exact passage and independently labeled spans. Adopt a rule about explicit policy uncertainty, record the disagreement, and test the rule on held-out examples.

For a release, report full rates by **single vs multi-intent**, **clarification**, and **follow-up**. If most inputs are simple, their success can hide the cases where multiple requests are omitted. Count wrong critical claims separately; adding a large pool of short easy cases should not make those claims acceptable.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Relevance | Respond to the current task |
| Completeness | Cover each must-answer part for this turn |
| Correctness | Agree with approved truth and facts |
| Evidence support | Claims follow from the evidence actually available |
| Clarification | Ask specifically when more facts can change the result |
| Detour | Unnecessary material that makes the answer less useful |
| Reviewer span | Exact answer excerpt justifying a coverage label |
| Slice reporting | Exposes omissions hidden by an overall average |

[Open the assignment and quiz](Practice.md#lesson-3)

[Previous](2_Groundedness_and_Citation_Verification.md) · [Day 7 guide](README.md) · [Practice](Practice.md#lesson-3) · [Next](4_Faithfulness_to_Retrieved_Context.md)
