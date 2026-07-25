# Operating Systems — Concurrency & Race Conditions

Coursework exploring core OS concurrency concepts — threads, shared mutable state, race conditions, and lock-based synchronization — built around a deliberate **broken-then-fixed progression**, plus a producer-consumer queue implementation.

The centerpiece of this repo isn't abstract theory: it's the same shared bank account implemented twice — once with no synchronization at all, then again with proper locking — making the race condition and its fix directly comparable side by side.

---

## Thread fundamentals (`section_1`)

`GreetingRunnable` / `GreetingThreadRunner` — a minimal `Runnable` that prints a timestamped greeting 10 times with a 1-second delay between iterations. The warm-up exercise before shared state enters the picture.

---

## The race condition, demonstrated (`section_3`)

`BankAccount.java` here has **no synchronization whatsoever** — `deposit()`, `withdraw()`, and `getBalance()` are plain methods operating on a shared balance field.

`BankAccountThreadRunner.java` then deliberately attacks it: **200 threads** (100 running `DepositRunnable`, 100 running `WithdrawRunnable`), each performing 100 operations of 100 units against the *same* `BankAccount` instance, concurrently.

This is a textbook race condition, and it's real, not hypothetical: `deposit()` and `withdraw()` are both read-modify-write operations (read balance → compute new value → write balance back). When two threads interleave those three steps without coordination, updates get lost — thread A reads the balance, thread B reads the same stale value before A writes back, and one of their updates silently disappears. Run this code and the final balance won't match what 100 deposits and 100 withdrawals of equal size should net to.

**This is exactly [CWE-362](https://cwe.mitre.org/data/definitions/362.html) (Race Condition)** — the same defect class behind real-world TOCTOU (time-of-check-to-time-of-use) vulnerabilities: symlink-race privilege escalation, double-spend bugs in financial systems, and permission-check races in OS security models. This repo doesn't just define the concept, it reproduces the failure.

---

## The fix (`section_5`)

Same `BankAccount`, same `BankAccountThreadRunner` stress test — but now properly synchronized, using explicit lock objects instead of the bare `synchronized` keyword:

- A `ReentrantLock` (`balanceChangeLock`) guards every balance-mutating operation, acquired and released in try/finally blocks so a lock is never leaked even if an exception occurs mid-operation.
- A `Condition` (`sufficientFundsCondition`) coordinates `withdraw()`: if funds are insufficient, the withdrawing thread calls `await()` and blocks — rather than failing outright or busy-waiting — until a `deposit()` call succeeds and calls `signalAll()` to wake it back up.

This is real producer/consumer-style coordination, not just "add a lock and hope": withdrawals that can't proceed yet wait efficiently instead of spinning or erroring.

**Worth calling out honestly:** `getBalance()` in this version *still* isn't lock-protected. That's a real, subtle residual race — a "torn read" that can return a balance mid-update from another thread. It's the same category of bug as the one this section fixes, just not fully closed out. Good illustration of a real lesson: fixing one race condition doesn't mean every access path to shared state has been secured — each read *and* write needs coverage.

---

## Algorithm visualization (`section_6`)

Not concurrency-related — `ArrayUtil`, `SelectionSorter`, and a `SelectionSortComponent`/`SelectionSortViewer` pair implement and visually animate selection sort. A separate topic from the same course, included here for completeness.

---

## Final project — a thread-safe producer-consumer queue (`project/`)

`Queue.java`, `QueueThreadRunner.java`, `enQRunnable.java`, `deQRunnable.java` implement the classic **bounded-buffer / producer-consumer problem**:

- `Queue` is a fixed-capacity (10-element) circular buffer backed by a `String[]`, with `head`/`tail`/`size` tracking, guarded by a `ReentrantLock`.
- Two `Condition`s coordinate access: `notFullCondition` blocks producer threads when the queue is at capacity, `notEmptyCondition` blocks consumer threads when it's empty — both signaled via `signalAll()` when state changes.
- `enQRunnable` is a producer: it enqueues a timestamped string every 10 seconds.
- `deQRunnable` is a consumer: it dequeues entries as they become available.
- `QueueThreadRunner` spins up a user-specified number of producer and consumer threads (looped 100 times each) to stress-test the synchronization under real concurrent load — not just a single producer/consumer pair.

**Why this matters beyond the classroom:** this is the exact same synchronization pattern behind OS-level pipes, message queues, and I/O buffers. Get the bounds-checking or the wait/signal logic wrong here — say, an unprotected capacity check before an insert — and the real-world failure modes are either silent data corruption/overwrites (an integrity problem) or threads that block forever waiting for a signal that never comes (a deadlock — a genuine denial-of-service vector, not just a bug). Implementing this correctly is the same discipline that prevents those failures in production OS and driver code.

---

## What this repo demonstrates

- A concrete, reproducible before/after understanding of race conditions (CWE-362) — the broken version, its actual failure mode under load, and the working fix, not just a textbook definition
- Lock-based synchronization using `ReentrantLock` and `Condition` variables — more explicit and flexible than the bare `synchronized` keyword, with proper try/finally lock hygiene
- The producer-consumer / bounded-buffer problem, a foundational OS and systems-programming synchronization pattern
- The lesson that synchronization has to cover *every* access path to shared state, including reads — underscored by the intentionally-noted unsynchronized `getBalance()`
- Direct relevance to security: race conditions remain a real, actively-exploited vulnerability class (TOCTOU bugs in privilege checks, file handling, and financial logic), and correctly synchronizing shared mutable state is precisely the discipline that prevents them
