# Sharding and consistent hashing

## Why it matters

This is step 06 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Shard keys, hot shards, modulo hashing, resharding pain, consistent hashing, virtual nodes.

## Teach it to the wind

Why user_id modulo shard count remaps almost every key when a shard is added. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"With modulo hashing, adding a shard remaps almost every key. Consistent hashing only remaps the keys in the affected range."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [What Is Consistent Hashing and Where Is It Used?](https://www.youtube.com/watch?v=zaRkONvyGr8) by Gaurav Sen (YouTube, in English). Watch it first, then teach the topic to the wind.
