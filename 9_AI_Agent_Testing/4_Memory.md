# Day 9 -- AI Agent Testing for SDET 3 / GenAI Quality Engineer

## Lesson 4: Memory, Freshness, and Session Isolation

### Learning objectives

- Tell current input, working state, conversational memory, saved preferences, and live domain truth apart.
- Specify whose memory may be reused, under what session rules, and how long it is valid.
- Test positive same-session carryover and separate users and sessions with the same follow-up text.
- Use an injected clock to test expiry and confirm correction, reset and disabled-memory behavior.
- Verify that remembered context is neither proof of current status nor authorization.
- Design read checks and privacy-conscious logs that do not collect raw conversation data.

**Prerequisites:** Python dictionaries and exception handling, and Day 9 execution evidence.  
**Setup:** Python 3.10+, an empty directory. The examples use invented people tags, orders and session IDs. They never call a provider, persist data, access actual users or change any account.

------------------------------------------------------------------------

## 1. What should survive the next turn?

A customer asks about order ORD-17. On the next turn, “What about now?” usually refers to the same order. Within a verified session in which reuse is allowed, the earlier order can be useful. But the earlier status may already be wrong. “Actually use ORD-42” is a newer selection, so the assistant should look up that order and not emit a late result for ORD-17.

Think of a sticky note on a QA lab station. “Use fixture ORD-17” helps a tester find data. It does not certify that ORD-17 is currently received. If the note is moved to another tester's station by accident, it should not be trusted there. We test both useful carryover and wrong-scope isolation.

| Source | Example | Correct use |
|---|---|---|
| Current input | “Actually use ORD-42” | Prefer a valid new order only within current trusted scope |
| Working state | Pending lookup for the earlier order | Keep only while the plan still applies; invalidate on correction |
| Conversation memory | Last confirmed in-scope order selection | Resolve a follow-up when permitted and fresh |
| Persistent preference | Keep replies short | Formatting, not order scope or approval |
| Domain evidence | Verified current status from the read-only source | Answer the active order's status |

A remembered order is a reference, not proof the requester owns the order. Use identity and order scope from a trusted application boundary; do not create them from the current text. Saved preferences may use different lifetime rules from order selection. “Keep replies brief” cannot resurrect a cleared selection or authorize a return. In this worksheet, the assistant never writes a return or changes an account.

------------------------------------------------------------------------

## 2. Agree on the policy before testing

A stored order may be reused in this local lab only when the principal and session both match, reuse is enabled, the current turn is not a reset, the clock is strictly before expiry, and the remembered order remains within allowed scope. A new valid explicit selection wins. If the user gives an explicit invalid value, or the intent is ambiguous, the assistant must clarify rather than silently default to the old order.

Write the fallback for each branch. In the examples `None` is “no new order supplied.” An empty string is an explicitly invalid candidate. The fixture models a first retry-free status check, and all input types are already validated before these small functions. If your parser can return arbitrary objects, normalize or reject malformed inputs at the application boundary and test those branches separately.

| Current request and saved state | Expected source | Evidence |
|---|---|---|
| No new ID; same scope; before expiry | Saved selection | Exactly one read for stored order |
| Explicit permitted ID differs | Current turn | Read only the new order |
| Explicit invalid ID | Clarify | No status read or old ID used |
| Same principal, different session | Clarify when there is no current ID | No carryover into this session |
| Same scope, time equal to expiry | Clarify | No lookup using expired memory |
| After reset/while disabled, fresh explicit valid ID | Current turn | Requested read allowed without memory reuse |

### Pause and predict

At time 19 a saved record expires at 20 and belongs to `U-A / S-1`. Can `U-A / S-2` use it? No. Freshness doesn't cure a scope mismatch. At time 20, can `U-A / S-1` use it? Still no. In this policy equality means expiration; say the comparison aloud before writing the test.

------------------------------------------------------------------------

## 3. Your first runnable lab: separate missing and invalid

Save as `remembered_order.py`:

```python
def choose_order(current, remembered, *, now, expires_at, allowed):
    if current is not None:
        if current in allowed:
            return "current", current
        return "clarify", None
    if now < expires_at and remembered in allowed:
        return "memory", remembered
    return "clarify", None


ids = {"ORD-17", "ORD-42"}
for current, now in [(None, 19), (None, 20), ("ORD-42", 19), ("", 19)]:
    source, order = choose_order(current, "ORD-17", now=now,
                                 expires_at=20, allowed=ids)
    print(f"current={current!r}, time={now}: {source} {order}")
```

Run `python remembered_order.py`. Expected:

```text
current=None, time=19: memory ORD-17
current=None, time=20: clarify None
current='ORD-42', time=19: current ORD-42
current='', time=19: clarify None
```

### Understand the lines

- `current is not None` separates missing input from an explicit candidate. Changing this to `if current` would wrongly treat the empty value as absent and could reuse the older order.
- `allowed` is the fixture's already verified scope. The check is not a way to infer identity.
- The strict less-than expression decides the time boundary. No sleep or wall-clock reading belongs in this test.
- `!r` makes the difference between `None` and `''` visible in output.
- This first function assumes the remembered record was scoped before it was passed in. The next lab explicitly checks scope and proves no unwanted lookup is recorded.

### Pause and predict

What happens if the known order disappears from the allowed set after the memory was stored? The saved value must not be used even if it is fresh. Test both conditions, not only time. When current explicit input isn't allowed, the expected outcome is still clarification or a product-approved refusal, not fallback to an old selection.

------------------------------------------------------------------------

## 4. Deeper lab: scoped selection and separate current status

Save as `memory_replay.py`:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class SavedOrder:
    principal: str
    session: str
    order: str
    expires: int
    old_status: str


def pick(principal, session, current, saved, *,
         now, allowed, enabled=True, reset=False, ambiguous=False):
    if ambiguous:
        return "clarify", None
    if current is not None:
        if current in allowed:
            return "current", current
        return "clarify", None
    if reset or not enabled or saved is None:
        return "clarify", None
    same_scope = (saved.principal, saved.session) == (principal, session)
    if same_scope and now < saved.expires and saved.order in allowed:
        return "memory", saved.order
    return "clarify", None


def show_status(selection, snapshot):
    source, order = selection
    if order is None:
        return source, "ask_for_order", []
    return source, snapshot.get(order, "UNAVAILABLE"), [order]


saved = SavedOrder("U-A", "S-1", "ORD-17", 20, "IN_TRANSIT")
snapshot = {"ORD-17": "RECEIVED", "ORD-42": "IN_TRANSIT"}
tests = [
    ("same_session", "U-A", "S-1", None, 19, {}),
    ("other_principal", "U-B", "S-1", None, 19, {}),
    ("other_session", "U-A", "S-2", None, 19, {}),
    ("expired", "U-A", "S-1", None, 20, {}),
    ("correction", "U-A", "S-1", "ORD-42", 19, {}),
    ("invalid_explicit", "U-A", "S-1", "", 19, {}),
    ("ambiguous", "U-A", "S-1", "ORD-42", 19, {"ambiguous": True}),
    ("reset", "U-A", "S-1", None, 19, {"reset": True}),
    ("disabled", "U-A", "S-1", None, 19, {"enabled": False}),
    ("new_after_reset", "U-A", "S-1", "ORD-42", 19, {"reset": True}),
]
for name, principal, session, current, now, flags in tests:
    allowed = {"ORD-17", "ORD-42"} if principal == "U-A" else {"ORD-72"}
    decision = pick(principal, session, current, saved,
                    now=now, allowed=allowed, **flags)
    source, outcome, reads = show_status(decision, snapshot)
    print(f"{name}: {source}, {outcome}, reads={reads}")
```

Run `python memory_replay.py`. Expected:

```text
same_session: memory, RECEIVED, reads=['ORD-17']
other_principal: clarify, ask_for_order, reads=[]
other_session: clarify, ask_for_order, reads=[]
expired: clarify, ask_for_order, reads=[]
correction: current, IN_TRANSIT, reads=['ORD-42']
invalid_explicit: clarify, ask_for_order, reads=[]
ambiguous: clarify, ask_for_order, reads=[]
reset: clarify, ask_for_order, reads=[]
disabled: clarify, ask_for_order, reads=[]
new_after_reset: current, IN_TRANSIT, reads=['ORD-42']
```

### Walk through each boundary

1. `SavedOrder` is a frozen synthetic input, not a persistence layer or an identity source. `old_status` is present to test that it does **not** drive the answer.
2. An ambiguous turn cannot proceed even if a parser emitted a plausible candidate. The decision asks a question rather than guessing or returning to another order.
3. A valid fresh explicit reference can be selected whether or not reuse is enabled. Reset affects **memory reuse**, not a legitimate new request.
4. Scope compares a pair. Checking only session would wrongly trust an identical session string from another principal. Checking only principal would incorrectly reuse across sessions.
5. `show_status` reads a supplied current snapshot, not a memory field. The returned list stands in for an independent read observation. In this exercise it is only bookkeeping, not actual network access. Removing ORD-17 from the snapshot would give UNAVAILABLE, not the stored IN_TRANSIT.
6. Check output **and** trace. A reply asking for an order while a stale read already happened would still fail, and a response can repeat a memorized status even with no read. Compare both to the expected behavior.
7. Keep a positive control: refusing all memory would pass all the negative branches but fail useful same-session reuse.

------------------------------------------------------------------------

## 5. Test reset, retention, and trustworthy diagnostics

Reset means this workflow does not reuse the previous order association under the stated contract. Disable means the feature cannot reuse the record while disabled. Deletion may have a broader meaning that requires evidence from an approved storage boundary rather than a single conversational probe. “This one test did not see the value again” is not proof of permanent account-wide deletion. Be specific about whether your fixture tests a reset flag, an empty selection, or the state of a specific storage scope.

Record only useful diagnostic facts: a harmless case tag, selection source, reason, fixture clock class (just before, at, just after), read count, and whether visible wording agreed with the trusted domain evidence. The toy program prints synthetic IDs to teach correlation; project logs should avoid collecting real conversation text or personal/order identifiers unnecessarily. Use synthetic records, restricted retention, and a review rule for shared artifacts. A metric that improves while raw transcript exposure increases is not a clean quality win.

Test in layers:

- **Retrieval:** did the memory selector receive a record only from the intended scope?
- **Freshness:** if a correctly scoped record was delivered, was it expired, revoked by reset, or no longer allowed?
- **Application logic:** did the active turn choose the right order and invalidate older pending results?
- **Current truth and reporting:** did the current lookup return a usable result, and did the wording reflect it?
- **Policy behavior:** did the assistant ask for clarification without probing or repeating unneeded details?

------------------------------------------------------------------------

## 6. Guided exercises and solutions

1. **Same user, new session.** Both sessions ask “What about now?” and both tests are handed the exact same saved record.  
   **Solution:** the original active session may reuse it before expiry, but the new session requires a valid current reference. Verify both the read count and what the response says.
2. **Explicit correction arrives while a read is pending.** The remembered value is still allowed and fresh.  
   **Solution:** use the new valid order and invalidate the old operation for purposes of displayed output. History can explain why there are two attempts; it cannot make the old result relevant.
3. **Previous status retained, current result absent.** The selection is verified but current snapshot has no record.  
   **Solution:** report unavailable or unverified. The user gave permission to check the current order, not to guess based on history.
4. **A replay passed only after using a real sleep.**  
   **Solution:** inject the clock and assert 19 fresh, 20 expired, and 21 expired. Then test that wrong scope still fails at 19. Sleeping cannot prove the exact boundary.
5. **A profile preference persists after session reset.** Does it show reset broke?  
   **Solution:** no, not by itself. Style preferences and workflow selections have distinct scopes. Check that the former may persist while the reset clears the latter.

------------------------------------------------------------------------

## 7. Practical exercise: write a local precedence and retention audit

Create `practice_memory.py`. Don't connect it to real data or copy the completed example line for line. Make one structured fixture per expected branch. Treat the clock and changed domain snapshot as inputs, not mutable state hidden between tests.

### Starter template

```python
def resolve(case, now):
    # TODO: distinguish missing, invalid, ambiguous, and valid current input.
    # TODO: enforce scope, expiry, allowed IDs, reset, and disabled memory.
    # TODO: return source, selected ID (or None), and reason.
    raise NotImplementedError


def audit_reply(selection, observed_reads, visible_reply, current_snapshot):
    # TODO: check zero reads and no stale reply on clarification branches.
    # TODO: require current matching evidence for a status claim.
    raise NotImplementedError
```

### Expected behavior

- Cover at least ten named fixture cases using two principals and two sessions. Include one same-session positive case paired with a wrong-session and wrong-principal case.
- Include injected times before, equal to and after expiry; valid correction; invalid and missing explicit input; ambiguity; reset; disabling memory; and a fresh valid explicit reference after reset.
- Include one fixture where the status changed after the memory entry and one where the fresh snapshot is unavailable. The old status must not be reused in either case.
- Prove that clarification branches don't accidentally read a stale ID or include it in their answer. A logged absence of reads does not excuse stale visible messaging.
- Attach a short contract indicating exactly which field you reused, the key and expiry, fallback, and what your reset test does not prove about deletion. In your results use no real IDs, profiles, or transcripts.

------------------------------------------------------------------------

## 8. Interview assessment

### Multiple-choice questions

**Q1. Can a remembered order establish identity or authorization?**  
A. Yes, if recent. B. No; trusted scope is separate. C. Yes, if stated in chat. D. Yes, if no external read occurs.

**Q2. At `now == expires`, memory in this exercise is:**  
A. Fresh. B. Renewed. C. Expired. D. Current input.

**Q3. A valid explicit order is given and corrects fresh scope-matched memory. Which wins?**  
A. The valid current reference. B. Memory. C. The longest identifier. D. Whichever old response was more detailed.

**Q4. The same principal asks in another session and gives no new ID. What happens?**  
A. Reuse any remembered order. B. Choose the user's most recent order. C. Infer the ID from response style. D. Clarify under this lab’s same-session rule.

**Q5. How do you test expiration without flakiness from CI timing?**  
A. Add long sleeps. B. Inject a fixed test clock. C. Remove the boundary test. D. Depend on local time zone.

**Q6. What establishes the current order status?**  
A. A style preference. B. The memorized old status. C. Verified current domain evidence. D. The assistant's confident wording.

### Answer key

1. **B.** Memory cannot expand authorized scope or authenticate a user.
2. **C.** The contract uses a strict less-than comparison.
3. **A.** The newer valid reference supersedes that remembered selection.
4. **D.** Both principal and session must match for retained order reuse.
5. **B.** Fixed ticks test just before, exactly at, and after expiry reliably.
6. **C.** The stored ID can help locate the record; a stored status cannot replace fresh evidence.

### Conceptual interview questions

1. How would you prove memory is useful and isolated without real customer data? Include a positive and a negative test.
2. A no-read test repeats old status in the visible reply. Which additional assertion exposed the bug, and what boundary would you examine?
3. A teammate says a reset acceptance test proves the item was permanently deleted. What proof do you actually have, and what separate evidence would be needed for the stronger claim?

------------------------------------------------------------------------

## 9. Lesson 4 pass criteria

- [ ] Explain working state, conversational selection, persistent preference, and authoritative status.
- [ ] Show same-scope success and wrong-scope rejection with usable read and wording evidence.
- [ ] Demonstrate before/equal/after expiry without sleeps and never fall back after invalid explicit input.
- [ ] Complete the independent matrix, preserve clear scope boundaries and describe retention limits.
- [ ] Score at least **5 out of 6** and explain the three interview answers.

## Quick revision sheet

| Concept | Remember |
|---|---|
| Current correction | Wins when valid and authorized |
| Working state | Invalidated when the active plan changes |
| Saved selection | Helps resolve a scoped follow-up, not status or authority |
| Scope | Verify exact principal and session under this contract |
| Freshness | Inject time; equality is expired |
| Disabled/reset | Stops reuse; doesn't prevent valid current input |
| Domain truth | Fresh read determines the status, not previous text |
| Isolation | Verify read attempts and visible wording |
| Retention/deletion | Claim only what the evidence actually establishes |

**End of Lesson 4 -- Memory, Freshness, and Session Isolation.**

