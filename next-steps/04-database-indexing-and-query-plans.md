# Database indexing and query plans

## Why it matters

This is step 04 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

B-tree indexes, composite indexes, covering indexes, EXPLAIN, write cost of indexes, N+1 queries.

## Teach it to the wind

When an index helps, when it hurts writes, and how to prove it with a query plan. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"Indexing is the first line of defense; I would check the query plan before adding replicas or shards."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [B-Tree vs B+Tree in Production Database Systems](https://www.youtube.com/watch?v=a1Z40OC553Y) by Hussein Nasser (YouTube, in English). Watch it first, then teach the topic to the wind.
