# Designing a payment system end to end

## Why it matters

This is step 20 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Synthesis: idempotency, conditional debit, ledger, outbox, queue, provider reconciliation, webhook deduplication, observability.

## Teach it to the wind

The full Pix-style flow with retry, concurrency and crash, told as one story. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"I persist the intent first, debit conditionally in one transaction with the ledger and outbox, process async, and reconcile with the provider instead of guessing."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Design Stripe: System Design Interview](https://www.youtube.com/watch?v=djc2vfpCvso) by TechPrep (YouTube, in English). Watch it first, then teach the topic to the wind.
