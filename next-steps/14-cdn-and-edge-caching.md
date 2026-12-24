# CDN and edge caching

## Why it matters

This is step 14 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

CDN push vs pull, cache headers, invalidation at the edge, static vs dynamic content, signed URLs.

## Teach it to the wind

What belongs at the edge and what must never be cached. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"Static content goes to the CDN close to the user; anything personal or financial stays uncached."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [What Is a CDN? How Does It Work?](https://www.youtube.com/watch?v=RI9np1LWzqw) by ByteByteGo (YouTube, in English). Watch it first, then teach the topic to the wind.
