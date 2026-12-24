# Consistency models and CAP

## Why it matters

This is step 11 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Strong vs eventual consistency, CAP theorem, PACELC, quorum reads and writes, tunable consistency.

## Teach it to the wind

What your system chooses during a network partition, in a payments context. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"During a partition I have to choose: for money movement I protect consistency and accept reduced availability."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [CAP Theorem Simplified](https://www.youtube.com/watch?v=BHqjEjzAicA) by ByteByteGo (YouTube, in English). Watch it first, then teach the topic to the wind.
