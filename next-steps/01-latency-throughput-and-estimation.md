# Latency, throughput and back-of-the-envelope estimation

## Why it matters

This is step 01 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Requests per second, read/write ratio, storage growth, bandwidth, p50/p95/p99 latency.

## Teach it to the wind

Estimate before designing: users, actions per day, peak factor, data size per record. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"I would estimate first: traffic, read/write ratio and storage, so every component I add answers a number, not a guess."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Back-Of-The-Envelope Estimation / Capacity Planning](https://www.youtube.com/watch?v=UC5xf8FbdJc) by ByteByteGo (YouTube, in English). Watch it first, then teach the topic to the wind.
