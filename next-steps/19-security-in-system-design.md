# Security in system design

## Why it matters

This is step 19 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

Authentication vs authorization, JWT tradeoffs, OAuth2, rate limiting, encryption in transit and at rest, secrets, audit logs.

## Teach it to the wind

Where auth lives in a microservices system and what each service must verify itself. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"Authentication happens at the edge, but every service still authorizes; tokens are short-lived and secrets never live in code."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Authentication Explained: OAuth 2.0, JWT, Sessions & Refresh Tokens](https://www.youtube.com/watch?v=s6PUIu0qYGo) by Techly Yours (YouTube, in English). Watch it first, then teach the topic to the wind.
