# Real-time systems: WebSockets and polling

## Why it matters

This is step 16 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Long polling, server-sent events, WebSockets, connection scaling, presence, fan-out.

## Teach it to the wind

Designing notifications or chat for 100k concurrent connections. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"For real-time updates I would use WebSockets with a pub/sub layer so any server can reach any connection."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Polling vs Long Polling vs SSE vs WebSockets Explained](https://www.youtube.com/watch?v=zSFrVSHJ-R0) by System Design Bites (YouTube, in English). Watch it first, then teach the topic to the wind.
