# System design fundamentals

Revision from December 22, 2026, based on a video that scales a system from 10 to 100k users.

## The starting point

10 users: client, server, database. Simple works. The design only changes when a number breaks.

## Latency vs throughput

- **Latency**: how long one request takes.
- **Throughput**: how many requests the system handles per second.
- Improving one can hurt the other. A queue raises perceived throughput, but adds latency until the work finishes.

## Scale up vs horizontal scaling

- 10k users: **scale up** (vertical), a bigger machine. Simple, but it has a ceiling and is a single point of failure.
- 100k users: **horizontal scaling**, several smaller machines behind a load balancer.

## Load balancer and health checks

- Distributes traffic across servers.
- **Health check**: if a server dies, the load balancer stops sending it traffic.

## Stateless servers and shared store

- With several servers, the session cannot live in one server's memory, because the next request may land on another one.
- Solution: **stateless** servers, sessions and tokens in a **shared store** (e.g. Redis) that every server can reach.

## When the database overloads

Repeated reads and heavy searches hit the database every time. Two ways out:

### Cache (Redis)

- **Cache hit**: found in cache, never touches the database.
- **Cache miss**: not found, reads from the database and stores it in cache.
- **TTL**: how long data lives in cache before it is fetched again.
- **Cache invalidation**: the hard problem. Data changes in the database, the cache has to know, otherwise it serves stale data. Classic tradeoff: cache improves read latency, but creates inconsistency risk.

### Replicas

- The primary takes writes, replicas serve reads.
- Tradeoff: asynchronous replication can serve stale data (replication lag).

## Sharding

- Split data across several databases, each holding one slice.
- Solves write volume and storage, but complicates queries that cross shards.

### Gap closed: resharding and the modulo problem

Picking a shard by `user_id % number_of_shards` works until you add a shard. With 4 shards, user 10 lives on shard 2 (10 % 4 = 2). With 5 shards, 10 % 5 = 0: the user moves house, and almost everyone moves at once. Moving the whole database while the system is live is painful resharding.

Solution: **consistent hashing**. Shards and keys live on a ring; each key belongs to the next shard on the ring. A new shard joins and only the keys in that range move.

Interview phrase: *"With modulo hashing, adding a shard remaps almost every key. Consistent hashing only remaps the keys in the affected range."*

## Ready-to-say phrases

- *"I would start simple: client, server, database, and only add components when a number breaks."*
- *"Vertical scaling is simple but has a ceiling and a single point of failure, so at this scale I would go horizontal behind a load balancer."*
- *"The servers are stateless, so sessions live in a shared store like Redis."*
- *"Cache improves read latency, but invalidation is the hard part: I need a TTL and a strategy for stale data."*
- *"Reads go to replicas, writes go to the primary, accepting some replication lag."*
