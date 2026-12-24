# Idempotency and exactly-once effects

## Why it matters

This is step 08 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Idempotency keys, unique constraints, stored results, 409 on payload mismatch, effectively-once processing.

## Teach it to the wind

Timeout after charge, client retry, duplicate webhooks: one effect, many deliveries. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"The client sends an idempotency key per intent. We persist it with a unique constraint and return the stored result on retry."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Designing Idempotent API Endpoints for Payments at Stripe](https://www.youtube.com/watch?v=J2IcD9FZvZU) by Arpit Bhayani (YouTube, in English). Watch it first, then teach the topic to the wind.
