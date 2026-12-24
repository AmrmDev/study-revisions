# Replication and read scaling

## Why it matters

This is step 05 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Primary-replica, synchronous vs asynchronous replication, replication lag, read-your-writes, failover.

## Teach it to the wind

Which reads can tolerate stale data in a payments system and which cannot. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"Reads go to replicas, writes go to the primary, accepting replication lag where the product allows it."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Distributed Consensus and Data Replication Strategies on the Server](https://www.youtube.com/watch?v=GeGxgmPTe4c) by Gaurav Sen (YouTube, in English). Watch it first, then teach the topic to the wind.
