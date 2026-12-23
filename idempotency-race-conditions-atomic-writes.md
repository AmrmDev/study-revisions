# My interview gaps: idempotency, race conditions, atomic writes

Mock interview in English, December 21, 2026, based on the study guide I had just read. SQL out of scope.

## What I already know

- Idempotency: a retry after a timeout cannot charge twice; key plus payload validation.
- Mutex: serializes goroutines inside one instance; with several replicas, each pod has its own and nothing coordinates them.
- Data race vs race condition: the general distinction is in my head.
- Persist the intent when the request arrives, before calling the gateway, so a crash after approval does not erase the operation.

## Gaps

1. **Close the answer with the solution.** I explain the problem and stop early. On idempotency I missed: who generates the key (the client, one per intent), where it lives (database, UNIQUE constraint), what the retry gets back (the stored result), same key with a different payload = 409, a key still processing must not start another payment.
2. **The distributed solution for race conditions.** I missed saying where coordination lives outside the process: in the database, with a conditional update (only debit if the balance covers it), a row lock inside the transaction, and a non-negative balance constraint. And naming the lost-update window: both read 1,000, both validate, both write, one overwrites the other.
3. **Atomicity.** I did not have it memorized. Debit, credit and ledger entry in the same transaction: commit together or roll back together. It does not cover external systems: a gateway that already approved does not undo with a local rollback. Atomicity is not isolation.
4. **Reconciliation.** Logs with a request id help debugging, but they are not a source of truth for money. The gateway call carries a stable reference or the provider's idempotency key; after a crash, query the status there and reconcile. Until confirmed, the state is UNKNOWN/PENDING, never failed by guessing: a timeout does not prove failure.
5. **A data race needs a write.** Same address, at the same time, at least one write, no synchronization. A race condition is broader: the outcome depends on timing, can happen across pods and in the database, with no shared memory. The `-race` detector catches data races on executed paths, not logical races; for those, concurrent tests validating invariants.
6. **Effectively-once.** A duplicate webhook is not an eliminable bug: delivery is at-least-once, the provider resends until acknowledged. Deduplicate by event id and make the consumer idempotent: delivery repeats, the effect happens once.
7. **End-to-end synthesis.** I know each piece separately, but froze telling all three together in one flow (Pix with retry, concurrency and crash). That is the format international interviews use.

## Phrases to keep

- "The client sends an idempotency key per payment intent. We persist it with a unique constraint, so even concurrent retries cannot create two payments. On retry, we return the stored result. Same key with a different payload is a conflict. And a timeout doesn't mean failure, the outcome is unknown until we check."
- "All local changes go in one database transaction, so they commit together or roll back together. That does not cover external systems: if the gateway already approved, I need reconciliation or a compensating action, not a rollback."
- "We persist the intent before calling the gateway, with a stable reference. If we crash after approval, the retry finds the existing record, and we query the provider to reconcile the real status instead of charging again."
- "A data race is unsynchronized concurrent access to the same memory, with at least one write. A race condition is broader: the outcome depends on timing, even across services. The race detector catches the first, not the second."
- "Duplicate webhooks are expected, delivery is at-least-once. I deduplicate by event id and make the consumer idempotent, so the effect happens once even if the message arrives three times."

## English notes

Natural overall, only preposition slips: "due to a timeout", "prevent them from being charged", "the problem keeps happening", "use an idempotency key" (not "set a").
