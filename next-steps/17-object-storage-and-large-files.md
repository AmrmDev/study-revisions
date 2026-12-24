# Object storage and large files

## Why it matters

This is step 17 of my path from system design fundamentals to advanced interview level. Each step builds on the previous one, and the final step combines all of them into one end-to-end payment system design.

## What to learn

S3, presigned URLs, multipart upload, chunking, metadata database, lifecycle rules.

## Teach it to the wind

Uploading large files without passing bytes through your API servers. Explain it out loud, in English, without looking. Wherever I get stuck is the gap to write down.

## Interview phrase

"Clients upload directly to object storage with presigned URLs; my API only stores metadata."

## Gap check

- Can I explain the problem this solves in one sentence?
- Can I name the tradeoff it creates?
- Can I say what breaks first when it fails?

## Watch

- [Large File Handling: 3 Approaches for Interviews, AWS S3](https://www.youtube.com/watch?v=bcrVmzJ7npY) by ShaanLabs (YouTube, in English). Watch it first, then teach the topic to the wind.
