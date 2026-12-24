# Rate limiting and abuse protection

## Why it matters

This is step 12 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Token bucket, leaky bucket, fixed vs sliding window, per-user and per-IP limits, distributed counters in Redis.

## Teach it to the wind

Designing a rate limiter that works across many servers. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"I would use a token bucket in Redis so the limit holds across instances, with different quotas per client."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Rate Limiter System Design: Token Bucket, Leaky Bucket, Scaling](https://www.youtube.com/watch?v=YXkOdWBwqaA) by ByteByteGo (YouTube, in English). Watch it first, then teach the topic to the wind.
