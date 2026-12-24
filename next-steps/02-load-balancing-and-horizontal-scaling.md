# Load balancing and horizontal scaling

## Why it matters

This is step 02 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Vertical vs horizontal scaling, load balancer algorithms, health checks, stateless servers, shared session store.

## Teach it to the wind

Why sessions cannot live in server memory once there is more than one server. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"The servers are stateless behind a load balancer with health checks, so sessions live in a shared store like Redis."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Scalability Simply Explained in 10 Minutes](https://www.youtube.com/watch?v=EWS_CIxttVw) by ByteByteGo (YouTube, in English). Watch it first, then teach the topic to the wind.
