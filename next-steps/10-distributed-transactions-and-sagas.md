# Distributed transactions and sagas

## Why it matters

This is step 10 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Two-phase commit and why it hurts, saga pattern, compensating actions, transactional outbox.

## Teach it to the wind

Moving money across services without a distributed transaction. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"I would avoid two-phase commit and use a saga with compensating actions, plus a transactional outbox for events."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Saga Pattern Explained: How Microservices Handle a Distributed Transaction](https://www.youtube.com/watch?v=G893Sn1phwU) by Pixelain (YouTube, in English). Watch it first, then teach the topic to the wind.
