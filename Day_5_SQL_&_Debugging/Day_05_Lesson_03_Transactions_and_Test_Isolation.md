# Day 5 -- SQL and Debugging for SDET 3 / GenAI Quality Engineer

## Lesson 3: Transactions and Test Isolation

### Learning objectives

By the end of this lesson, you should be able to:

- Trace a refund write before and after commit or rollback.
- Explain why a successful statement does not prove a committed business operation.
- Use two local connections to distinguish a writer's view from an independent observer's view.
- Prove that a paired write rolls back as a unit after an intentional failure.
- Choose between rollback cleanup, a disposable database and isolated committed fixtures.
- Explain what these tests prove and what they do not prove about production concurrency.

**Prerequisite:** Day 5 joins and subqueries; Python exceptions.  
**Setup:** Python 3.10+ with built-in `sqlite3`. All records and databases are synthetic. No server, external connection, credentials or packages are needed.

Save each example in its own file. The first example uses memory. Later examples create a temporary file, close their connections before deleting it, and never touch an existing database.

------------------------------------------------------------------------

## 1. What is a transaction?

A **transaction** is a boundary around database operations. Inside it, a connection can make several changes. **Commit** confirms the group; **rollback** abandons changes that are still uncommitted in that transaction. Imagine a refund and its ledger entry. If the first write succeeds but the second fails, the application may need to roll back the first rather than persist a refund without accounting evidence.

These terms answer four different questions:

| Term | Question you can turn into a test |
|---|---|
| Atomicity | Do the refund and its paired ledger record persist together or not at all? |
| Consistency | Are documented domain rules and constraints preserved, including the expected amount and identifiers? |
| Isolation | What can another connection see while work is unfinished, and how can concurrent work interact? |
| Durability | What persistence does the database promise after commit? |

A two-connection test after a successful commit verifies **visibility in that setup**, not crash durability across failures or hosts. Likewise, an atomic commit can still store the wrong amount. Test business expectations independently instead of assuming the presence of a transaction validates the values.

### Predict before opening Python

A synthetic transaction inserts R1. You query R1 in the same connection and find it. Then you roll back. Is the earlier assertion wrong? No: it described the connection's view before rollback. If you asserted “R1 was committed,” that conclusion would be wrong. A good test description names the observer and observation point.

------------------------------------------------------------------------

## 2. Your first transaction: single connection and explicit boundaries

Save as `01_transaction_basics.py`. The examples set `isolation_level=None` to work with explicit SQL boundaries under sqlite3's default legacy transaction control in Python versions supported here. Keep `BEGIN`, `COMMIT` and `ROLLBACK` visible. In real code inspect the connection's configured transaction mode rather than combining explicit BEGIN with defaults that might already open a transaction.

```python
from contextlib import closing
import sqlite3


with closing(sqlite3.connect(":memory:", isolation_level=None)) as db:
    db.execute("CREATE TABLE refunds (id TEXT PRIMARY KEY, amount INTEGER)")

    def refund_rows():
        return db.execute("SELECT id, amount FROM refunds ORDER BY id").fetchall()

    db.execute("BEGIN")
    db.execute("INSERT INTO refunds VALUES (?, ?)", ("R-temp", 200))
    assert refund_rows() == [("R-temp", 200)]
    print("writer inside transaction:", refund_rows())

    db.execute("ROLLBACK")
    assert refund_rows() == []
    print("after rollback:", refund_rows())

    db.execute("BEGIN")
    db.execute("INSERT INTO refunds VALUES (?, ?)", ("R-kept", 700))
    db.execute("COMMIT")
    assert refund_rows() == [("R-kept", 700)]
    print("after commit:", refund_rows())
```

Run `python 01_transaction_basics.py`. Expected:

```text
writer inside transaction: [('R-temp', 200)]
after rollback: []
after commit: [('R-kept', 700)]
```

### Understand each line

1. `closing(...)` closes the connection on exit. It does not commit or roll back for you while the connection is still open. We make those boundaries explicit.
2. The table exists before the exercises' transactions. R-temp and R-kept are separate fixture identities with different amounts.
3. `BEGIN` marks the start. Bound parameters supply values separately from the statement. The count or row read uses the same connection as the write, so it includes that connection's uncommitted changes.
4. `ROLLBACK` removes R-temp; `COMMIT` keeps R-kept. Checking exact IDs and amounts avoids a false pass if the wrong record happened to preserve the row count.

### Pause and predict

What happens if you rollback after committing R-kept? A later transaction's rollback cannot erase the earlier commit. Without an active transaction, an explicit rollback command can fail. Start a new transaction only for its own work; use a disposable fixture or deliberate scoped cleanup for committed test data.

------------------------------------------------------------------------

## 3. Add an independent observer

Two independent connections to `:memory:` normally see different databases. To test visibility, point both connections at the same temporary file. This is a sequential test of before/after observations; it does not race threads. Here the reader does not deliberately keep a read transaction open across the writer's commit, so each observation is fresh. Different journal modes, isolation settings and held reader snapshots can affect behavior; define which one you are testing.

Save as `02_commit_visibility.py`.

```python
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory
import sqlite3


with TemporaryDirectory() as tmp:
    path = Path(tmp) / "returns.sqlite"
    with closing(sqlite3.connect(path, isolation_level=None)) as writer, \
         closing(sqlite3.connect(path, isolation_level=None)) as reader:
        writer.execute("CREATE TABLE refunds (id TEXT PRIMARY KEY, amount INTEGER)")
        query = "SELECT id, amount FROM refunds ORDER BY id"

        writer.execute("BEGIN")
        writer.execute("INSERT INTO refunds VALUES (?, ?)", ("R1", 700))
        assert writer.execute(query).fetchall() == [("R1", 700)]
        assert reader.execute(query).fetchall() == []
        print("reader before commit: []")

        writer.execute("COMMIT")
        observed = reader.execute(query).fetchall()
        assert observed == [("R1", 700)]
        print("reader after commit:", observed)

        reader.execute("BEGIN")
        reader.execute("ROLLBACK")
        assert reader.execute(query).fetchall() == [("R1", 700)]
        print("reader rollback leaves R1 committed")
```

Run `python 02_commit_visibility.py`. Expected:

```text
reader before commit: []
reader after commit: [('R1', 700)]
reader rollback leaves R1 committed
```

### Read the timeline

| Observation | Writer sees | Reader sees |
|---|---|---|
| Before INSERT | No R1 | No R1 |
| After INSERT, before commit | R1 | No R1 |
| After commit, reader's fresh query | R1 | R1 |
| After reader rolls back an empty transaction | R1 | R1 |

This is why “the test rolled back, so the API is clean” is unsafe. The test connection can roll back only its own open transaction. If a service call uses another session and commits, undoing the test's setup transaction does not undo that service's write. The last lines make the difference visible without needing a service.

### Pause and predict

If you accidentally use two temporary paths rather than the same path, would an empty reader prove isolation? No. The reader would be looking at a different database, or might not find the table at all. Verify shared database identity and a positive committed control before treating “not visible” as useful evidence.

------------------------------------------------------------------------

## 4. Force a paired-write failure safely

A statement-level constraint error is not a test oracle for the whole transaction. An earlier INSERT may remain in the writer's open transaction. Ask what the application is supposed to do next, then test the final state. Use an intentionally overlapping synthetic key on a disposable database. Do not reproduce this on an existing system or induce live failures.

Save as `03_atomic_refund.py`.

```python
from contextlib import closing
import sqlite3


def add_refund_with_ledger(db, refund_id, ledger_id, amount):
    db.execute("BEGIN")
    try:
        db.execute("INSERT INTO refunds VALUES (?, ?)", (refund_id, amount))
        db.execute("INSERT INTO ledger VALUES (?, ?)", (ledger_id, amount))
        db.execute("COMMIT")
    except sqlite3.DatabaseError:
        if db.in_transaction:
            db.execute("ROLLBACK")
        raise


with closing(sqlite3.connect(":memory:", isolation_level=None)) as db:
    db.executescript("""
        CREATE TABLE refunds (id TEXT PRIMARY KEY, amount INTEGER);
        CREATE TABLE ledger (id TEXT PRIMARY KEY, amount INTEGER);
    """)
    add_refund_with_ledger(db, "R1", "R1", 700)
    try:
        add_refund_with_ledger(db, "R2", "R1", 300)
    except sqlite3.IntegrityError:
        print("intentional duplicate ledger key rejected")
    else:
        raise AssertionError("failure control did not work")

    refund_rows = db.execute("SELECT * FROM refunds ORDER BY id").fetchall()
    ledger_rows = db.execute("SELECT * FROM ledger ORDER BY id").fetchall()
    assert refund_rows == [("R1", 700)]
    assert ledger_rows == [("R1", 700)]
    print("refunds:", refund_rows)
    print("ledger:", ledger_rows)
```

Run `python 03_atomic_refund.py`. Expected:

```text
intentional duplicate ledger key rejected
refunds: [('R1', 700)]
ledger: [('R1', 700)]
```

### Understand each part

- R1 succeeds in both tables. This control rules out a harness where every operation fails.
- The R2 refund INSERT can succeed, but its paired ledger INSERT uses the occupied R1 key. A real API would derive both keys from the same logical transaction. Exposing separate keys here is only a test-fixture control to force failure at the second step.
- The exception handler rolls back any open transaction it started and re-raises the original failure. Assertions after it see neither R2 nor a replacement R1. The specific SQLite messages can vary; matching the exception category is sufficient here.
- A report saying “rollback happened” is weaker than independent state evidence. Verify persisted IDs and amounts. For a higher-level integration check, open a separate connection as in Example 2.

### Pause and predict

Remove rollback in a scratch copy. Would R2 necessarily disappear immediately when the paired statement fails? No. Under this example the writer can still see its first uncommitted INSERT. Your exact post-failure query exposes that gap. Restore rollback and rerun.

------------------------------------------------------------------------

## 5. Pick an isolation strategy as a tester

| Test boundary | Useful isolation strategy | What to check explicitly |
|---|---|---|
| Repository method that joins the test's transaction | Temporary seed plus a rollback fixture | The method does not commit the caller-owned transaction |
| API with its own commits | Disposable database or test-owned namespace and cleanup | One connection's rollback cannot clean another connection's committed rows |
| Parallel test suite | Unique synthetic IDs per worker or one disposable database per worker | No fixture collision or broad deletion |
| Eventually visible operation | Confirmed terminal result from a documented source within a finite deadline | A poll is not a repeat of the mutation; timeout is an evidence outcome |

For a product that promises immediate post-success visibility, assert it at the documented boundary rather than adding sleeps. For an asynchronous contract, use a monotonic deadline, poll the authorized state endpoint, and preserve the last observation if evidence never arrives. A lock or connection error is a separate failure mode from rejection by the business rule. Do not label both “expected failure” without distinguishing them.

If cleanup fails, preserve synthetic identifiers and diagnostic context; report cleanup separately from the original test failure. Do not let a teardown step replace the evidence needed to explain what the product did. Test design and housekeeping are related, but not interchangeable.

------------------------------------------------------------------------

## 6. Practical exercise: a refund and its notification outbox

Write `refund_transaction_practice.py`. Use a disposable file with two connections. A notification must persist exactly when the accepted refund persists. Let a pre-existing outbox key deliberately fail the second write for one synthetic case.

### Starter template

```python
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory
import sqlite3


def initialize(db):
    # TODO: create refunds and outbox tables with primary keys.
    raise NotImplementedError


def store_refund(writer, refund_id, outbox_id, amount_minor):
    # TODO: begin, write refund and outbox, commit or roll back on failure.
    # Keep the original failure visible to the caller.
    raise NotImplementedError


# TODO: open writer and reader pointing to the same temporary file.
# TODO: stage a writer-only control and assert the reader cannot see it.
# TODO: check committed R1 plus paired outbox; fail R2 via the occupied outbox key.
# TODO: assert exact final state through reader and show separate rollback has no effect.
```

### Expected behavior

- The writer sees staged work; the independent reader does not before commit.
- Committed R1 and its outbox entry are visible to the reader.
- R2 fails on the second statement; no R2 persists and R1 is unchanged.
- The test fails if your oracle checks only counts and forgets exact identity. Show a deliberate wrong-identity assertion in a scratch copy, then restore it.
- Two invocations use fresh temporary files and won't alter each other's outcome.

------------------------------------------------------------------------

## 7. Interview assessment

### Multiple-choice questions

**Q1. A writer can query a newly inserted row before committing. What is established?**  
A. Crash durability  B. Its current view includes the row  C. Every replica sees it  D. API completion

**Q2. Why use the same temporary file for two connections?**  
A. To check two views of one database  B. To share a Python dictionary  C. To remove transactions  D. To simulate production latency

**Q3. Does rollback on the reader erase the service writer's committed row?**  
A. Yes  B. Only if the reader is newer  C. No, boundaries are connection-specific  D. Only if IDs match

**Q4. A statement fails after the earlier refund INSERT. What verifies atomicity?**  
A. Catching any exception  B. Seeing a traceback  C. Counting input rows  D. Checking exact stable state after explicit rollback

**Q5. Which is suitable for parallel tests with service-owned commits?**  
A. Delete all records  B. Reuse one mutable order  C. Isolated namespaces and scoped cleanup  D. Assume test rollback undoes commits

**Q6. What's justified when an eventually visible result is not observed by the deadline?**  
A. Call it passed  B. Repeat the write automatically  C. Record incomplete/failed evidence under the contract  D. Assume production lost data

### Answer key

1. **B.** The writer's current view includes its unfinished changes.
2. **A.** Separate `:memory:` connections ordinarily do not share a database.
3. **C.** A reader rolling back its own transaction cannot erase the earlier commit.
4. **D.** Evidence must include what actually remains, not only what raised.
5. **C.** Isolation and named cleanup prevent accidental cross-test interference.
6. **C.** Preserve the observed evidence and avoid unsupported conclusions.

### Conceptual interview questions

1. Explain why a repository test can use rollback cleanup while an API test using its own DB connection usually cannot.
2. A committed refund is absent in a separately observed report. What facts about the observer, transaction mode and consistency promise would you check first?
3. Describe your tests for paired refund and ledger writes. How do your good and deliberately failed fixtures establish that each assertion is meaningful?

------------------------------------------------------------------------

## 8. Lesson 3 pass criteria

- [ ] Trace a writer and reader before and after commit.
- [ ] Demonstrate an intentional second-write failure and exact rollback.
- [ ] Explain which connection owns cleanup and why IDs isolate fixtures.
- [ ] Distinguish immediate vs. eventually visible contract checks.
- [ ] Complete the exercise, score **5/6** or better, and answer all three interview prompts.

## Quick revision sheet

| Concept | Remember |
|---|---|
| BEGIN/COMMIT/ROLLBACK | Start, confirm, or abandon this transaction |
| Writer view | Same-connection reads can see uncommitted work |
| Independent observation | Use the same database and the prescribed timing |
| Atomicity oracle | Assert exact identities and values after the outcome |
| Isolated committed test | Disposable store or namespace with scoped cleanup |
| Deadline | Observe final state, not repeat the write |

**End of Lesson 3 -- Transactions and Test Isolation.**

References: [SQLite isolation](https://www.sqlite.org/isolation.html) · [Python sqlite3 documentation](https://docs.python.org/3/library/sqlite3.html).

