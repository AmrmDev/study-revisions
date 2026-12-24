# Message queues and async processing

## Why it matters

This is step 07 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

SQS vs SNS vs Kafka, at-least-once delivery, visibility timeout, dead letter queues, backpressure, ordering.

## Teach it to the wind

When to answer 202 and process later, and what guarantees the work is not lost or duplicated. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"I would put the heavy work on a queue and answer fast; delivery is at-least-once, so the consumer must be idempotent."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Kafka vs. RabbitMQ vs. Messaging Middleware vs. Pulsar](https://www.youtube.com/watch?v=x4k1XEjNzYQ) by ByteByteGo (YouTube, in English). Watch it first, then teach the topic to the wind.
