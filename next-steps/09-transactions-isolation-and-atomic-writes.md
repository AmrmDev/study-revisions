# Transactions, isolation and atomic writes

## Why it matters

This is step 09 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

ACID, isolation levels, lost update, conditional updates, row locks, optimistic locking, atomicity vs isolation.

## Teach it to the wind

Two transfers racing on one balance, and why atomicity does not cover an external gateway. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"All local changes go in one transaction, so they commit together or roll back together. External systems need reconciliation, not rollback."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Relational Database ACID Transactions (Explained by Example)](https://www.youtube.com/watch?v=pomxJOFVcQs) by Hussein Nasser (YouTube, in English). Watch it first, then teach the topic to the wind.
