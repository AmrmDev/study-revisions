# Caching strategies

## Why it matters

This is step 03 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Cache-aside, read-through, write-through, write-behind, TTL, invalidation, cache stampede, hot keys.

## Teach it to the wind

What breaks when the cache dies and every request hits the database at once. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"Cache improves read latency, but invalidation is the hard part: I need a TTL, a stampede guard and a plan for stale data."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Cache Systems Every Developer Should Know](https://www.youtube.com/watch?v=dGAgxozNWFE) by ByteByteGo (YouTube, in English). Watch it first, then teach the topic to the wind.
