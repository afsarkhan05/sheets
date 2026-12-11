# 06 — Redis, Caching & Performance

**Filename:** `06-redis-caching-performance.md`  
**Preparation level:** Senior Java Backend Engineer / Solution Architect

---

<details>
<summary><strong>1. What is Redis, and why do we use it?</strong></summary>

### 1. Naive explanation

Imagine an application that repeatedly retrieves a customer's profile from PostgreSQL.

If thousands of requests repeatedly execute the same database query, the database experiences unnecessary load.

Instead, we can keep frequently accessed data in Redis, an in-memory data store.

The next request retrieves the data from Redis rather than querying the database.

### 2. Interview-ready answer

Redis is an in-memory data structure store commonly used as a cache, session store, rate limiter, distributed coordination mechanism, and messaging component.

It supports data structures such as:

- Strings
- Hashes
- Lists
- Sets
- Sorted sets
- Streams
- Bitmaps
- HyperLogLogs

Redis provides low-latency operations because data is primarily served from memory.

It can also provide persistence and replication, depending on configuration.

### 3. Technical deep dive

Typical architecture:

```text
Client
  |
Spring Boot Service
  |
  +---- Redis (cache lookup)
  |
  +---- PostgreSQL (cache miss)
```

Example with Spring Data Redis:

```java
@Service
public class CustomerService {

    private final StringRedisTemplate redisTemplate;

    public CustomerService(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public String getCustomerName(String customerId) {

        String key = "customer:" + customerId;

        String cached = redisTemplate.opsForValue().get(key);

        if (cached != null) {
            return cached;
        }

        String name = loadFromDatabase(customerId);

        redisTemplate.opsForValue()
                .set(key, name, Duration.ofMinutes(10));

        return name;
    }

    private String loadFromDatabase(String customerId) {
        // Repository lookup in a real application
        return "Customer " + customerId;
    }
}
```

This is a simplified example. A production implementation must also consider missing records, serialization, cache errors, concurrent misses, and invalidation.

### 4. Visual example

```text
Request
   |
Redis GET
   |
 +-- Cache Hit --> Return data
 |
 +-- Cache Miss
        |
     Database
        |
     Store in Redis
        |
     Return data
```

**Follow-up questions**

1. Is Redis a database?
    - It is a data store that can be used as a database, cache, or messaging component. Its persistence and durability characteristics depend on configuration.
2. Why is Redis fast?
    - It serves data from memory and supports efficient data structures and operations.
3. Does Redis guarantee data will never be lost?
    - No. Persistence, replication, failover, and recovery configuration determine durability.

</details>

<details>
<summary><strong>2. How do you use Redis in a Spring Boot microservices application?</strong></summary>

### 1. Naive explanation

Different services may need frequently accessed data:

- User profile.
- Product details.
- Authentication session.
- Rate-limit counters.
- Frequently accessed reference data.

Rather than querying the database on every request, services can use Redis.

### 2. Interview-ready answer

I use Redis based on the access pattern and consistency requirements.

Common use cases include:

- Cache frequently accessed database records.
- Store short-lived session or token-related state.
- Implement distributed rate limiting.
- Store temporary workflow information.
- Coordinate distributed operations where an appropriate locking strategy is justified.

I avoid treating Redis as the authoritative source for critical business records unless the architecture explicitly requires it.

### 3. Technical deep dive

Common Redis structures:

| Use case | Redis structure |
|---|---|
| Simple cache | String |
| Customer profile fields | Hash |
| Recent activity | List |
| Unique active users | Set |
| Leaderboard | Sorted set |
| Event processing | Stream |
| Request counter | String with atomic increment |

Example:

```bash
SET customer:1001 "Afsar" EX 600
GET customer:1001
```

Hash example:

```bash
HSET customer:1001 name "Afsar" status "ACTIVE"
HGETALL customer:1001
```

Counter example:

```bash
INCR api:customer:1001:requests
```

For a real rate limiter, the increment and expiration should be coordinated atomically, often with Lua scripting or an appropriate Redis command pattern.

### 4. Visual example

```text
              Redis
                |
       +--------+---------+
       |        |         |
     Cache    Session   Rate Limit
       |        |         |
    Product   User      API Gateway
    Service   Service   / Backend
```

**Follow-up questions**

1. Should every service share the same Redis keys?
    - Not necessarily. Define ownership, namespaces, access policies, and expiration contracts.
2. Should Redis contain sensitive information?
    - Only when justified, with appropriate encryption, access control, network isolation, and retention.
3. What happens if Redis is unavailable?
    - Define a fallback strategy, such as database access with load protection or failing closed for security-sensitive operations.

</details>

<details>
<summary><strong>3. Explain the Cache-Aside pattern.</strong></summary>

### 1. Naive explanation

The application checks Redis first.

If the data exists, it returns it.

If the data does not exist, it retrieves the data from the database, stores it in Redis, and returns it.

The application manages the cache.

### 2. Interview-ready answer

Cache-aside, also called lazy loading, is a caching pattern in which the application checks the cache before accessing the primary data store.

On a cache miss, it reads from the database and populates the cache.

On an update, the application typically updates the database and invalidates the corresponding cache entry.

### 3. Technical deep dive

Read:

```java
public Product getProduct(UUID id) {

    String key = "product:" + id;

    Product cached = redisCache.get(key);

    if (cached != null) {
        return cached;
    }

    Product product = repository.findById(id)
            .orElseThrow();

    redisCache.put(key, product);

    return product;
}
```

Update:

```java
@Transactional
public Product updateProduct(Product product) {

    Product saved = repository.save(product);

    // Invalidate after the database update succeeds.
    redisCache.evict("product:" + saved.getId());

    return saved;
}
```

In a real application, cache invalidation should be coordinated with transaction completion. A database commit followed by a cache eviction failure can leave stale data. More robust designs use after-commit callbacks, an outbox event, or bounded TTLs according to consistency requirements.

### 4. Visual example

```text
READ

Application -> Redis
                  |
             Cache Miss
                  |
             PostgreSQL
                  |
             Store in Redis
                  |
              Response

UPDATE

Application -> PostgreSQL
                  |
                Commit
                  |
             Evict Redis key
```

**Follow-up questions**

1. Why is cache-aside popular?
    - It is simple, flexible, and lets applications cache only data they need.
2. What is its disadvantage?
    - Cache misses increase database load, and invalidation can create consistency challenges.
3. Does cache-aside guarantee strong consistency?
    - No. It commonly provides bounded or eventual consistency depending on invalidation and TTL behavior.

</details>

<details>
<summary><strong>4. What are the differences between cache-aside, write-through, and write-behind?</strong></summary>

### 1. Naive explanation

These patterns describe when data is written to the cache and database.

- Cache-aside: Application loads data into the cache when needed.
- Write-through: Data is written to the cache and backing store as part of the write path.
- Write-behind: Data is written to the cache first and persisted to the backing store later.

### 2. Interview-ready answer

The right strategy depends on read/write ratio, consistency, latency, and durability requirements.

| Pattern | Read behavior | Write behavior |
|---|---|---|
| Cache-aside | Load on miss | Application updates DB and invalidates cache |
| Write-through | Cache serves reads | Write path updates cache and backing store |
| Write-behind | Cache serves reads | Cache accepts write, persistence happens asynchronously |

### 3. Technical deep dive

**Cache-aside**

Best for frequently read data where lazy population is acceptable.

**Write-through**

Can keep cache and backing store synchronized more closely, but the write path incurs additional work.

**Write-behind**

Can reduce write latency but introduces a durability and recovery challenge. If the cache loses unpersisted writes, data can be lost.

Write-behind should not be casually used for financial transactions or other critical business records.

### 4. Visual example

```text
Cache-aside:
Read -> Cache -> Miss -> DB -> Populate cache

Write-through:
Write -> Cache layer -> DB
                    -> Cache

Write-behind:
Write -> Cache -> Queue/async persistence -> DB
```

**Follow-up questions**

1. Which pattern would you choose for product catalog reads?
    - Usually cache-aside, potentially with event-based invalidation.
2. Which pattern is risky for payment records?
    - Write-behind without strong durability and recovery guarantees.
3. Does write-through always mean one atomic transaction?
    - No. Atomicity depends on the actual cache/database integration and transaction design.

</details>

<details>
<summary><strong>5. What is a cache stampede, and how do you prevent it?</strong></summary>

### 1. Naive explanation

Imagine a popular product is cached for 10 minutes.

At expiration, 1,000 requests arrive simultaneously.

All 1,000 requests discover that the cache is empty and query PostgreSQL.

The database suddenly receives 1,000 identical queries.

This is a cache stampede.

### 2. Interview-ready answer

A cache stampede occurs when many requests simultaneously experience a cache miss and regenerate the same expensive value.

I prevent it using:

- Distributed locks or per-key single-flight mechanisms.
- TTL jitter.
- Early refresh.
- Stale-while-revalidate.
- Request coalescing.
- Prewarming for predictable hot data.

I also ensure the database can tolerate a temporary increase in load.

### 3. Technical deep dive

**Approach A: Single-flight**

Only one request regenerates a particular cache key. Other requests wait briefly or receive a stale value.

**Approach B: TTL jitter**

Instead of every entry expiring at exactly 600 seconds:

```java
long ttlSeconds = 600 + ThreadLocalRandom.current()
        .nextLong(0, 120);
```

**Approach C: Stale-while-revalidate**

Serve an older cached value while a background process refreshes it.

**Approach D: Distributed lock**

Acquire a short-lived lock for the cache key. The lock must have a lease, safe ownership token, and release protection. It must not be treated as a substitute for database correctness.

### 4. Visual example

```text
1,000 requests
      |
   Cache miss
      |
  Single-flight
      |
  One request loads DB
      |
  Populate Redis
      |
 Other requests use result
```

**Follow-up questions**

1. Why not simply increase database connections?
    - It can amplify overload rather than solve duplicate work.
2. What is TTL jitter?
    - Randomizing expiration times to prevent synchronized cache expiration.
3. What if the lock holder crashes?
    - Use a lease with expiration and ensure the operation is safe if another request takes over.

</details>

<details>
<summary><strong>6. What is a cache penetration problem?</strong></summary>

### 1. Naive explanation

Suppose attackers or clients repeatedly request a product ID that does not exist.

Redis returns a miss, and PostgreSQL also returns nothing.

Because nothing is cached, every request reaches the database.

### 2. Interview-ready answer

Cache penetration occurs when requests consistently target data that does not exist or is not cacheable, bypassing the cache and increasing database load.

Mitigations include:

- Negative caching.
- Input validation.
- Bloom filters for large key spaces.
- Rate limiting.
- Request authentication and abuse protection.

### 3. Technical deep dive

Negative caching stores the fact that a lookup returned no record.

Example:

```text
product:999999 -> NOT_FOUND
TTL: 30 seconds
```

Use a short TTL because the record might be created later.

A Bloom filter can quickly test whether a key is definitely absent from a known set. A positive result means "possibly present," so the database still needs to be checked.

### 4. Visual example

```text
Request product:999999
        |
      Redis
        |
  NOT_FOUND cached?
     /       \
   Yes        No
   |          |
Return       DB lookup
NOT_FOUND       |
              Cache result
```

**Follow-up questions**

1. What is negative caching?
    - Temporarily caching an absent result.
2. Can a Bloom filter return false positives?
    - Yes. It should not return false negatives under its standard assumptions, but implementation and updates matter.
3. Why use a short TTL?
    - To avoid hiding newly created records for too long.

</details>

<details>
<summary><strong>7. What is cache avalanche?</strong></summary>

### 1. Naive explanation

Imagine thousands of cache entries all expire at the same time.

A large number of requests suddenly hit the database.

This is a cache avalanche.

### 2. Interview-ready answer

A cache avalanche occurs when a large number of cached entries become unavailable simultaneously, causing a sudden increase in requests to the backing data store.

Mitigations include:

- TTL randomization.
- Staggered expiration.
- Cache warming.
- Rate limiting.
- Graceful fallback.
- Circuit breakers and load shedding.

### 3. Technical deep dive

A stampede commonly describes concurrent regeneration of one or a small number of hot keys.

An avalanche can involve many keys expiring together or a broad cache outage.

A Redis outage can produce a similar database-load surge even when TTLs are distributed.

Design the fallback path carefully. If every application instance immediately bypasses Redis and queries the database, the fallback can overload the database.

### 4. Visual example

```text
Thousands of keys expire
          |
     Redis misses
          |
     PostgreSQL
          |
    Traffic spike
          |
 Rate limit / jitter /
 controlled fallback
```

**Follow-up questions**

1. What is the difference between stampede and avalanche?
    - Stampede is often concentrated on one hot key; avalanche affects many entries or the cache broadly.
2. How does TTL jitter help?
    - It spreads expiration times.
3. What if Redis is completely unavailable?
    - Use bounded fallback traffic, circuit breaking, and load shedding rather than uncontrolled database bypass.

</details>

<details>
<summary><strong>8. Explain Redis eviction policies.</strong></summary>

### 1. Naive explanation

Redis has limited memory.

When it reaches the configured memory limit, it needs a policy to decide what happens to new writes.

### 2. Interview-ready answer

Redis eviction policies determine which keys are removed when Redis reaches its configured memory limit and a command requires additional memory.

The policy should match the workload and data importance.

### 3. Technical deep dive

Common policies include:

| Policy | Behavior |
|---|---|
| noeviction | Reject writes that need more memory |
| allkeys-lru | Evict least recently used keys among all keys |
| volatile-lru | Evict least recently used keys with expiration |
| allkeys-lfu | Evict least frequently used keys among all keys |
| volatile-lfu | Evict least frequently used keys with expiration |
| allkeys-random | Randomly evict any key |
| volatile-random | Randomly evict keys with expiration |
| volatile-ttl | Prefer keys with shorter remaining TTL |

Redis may use approximate LRU/LFU algorithms rather than maintaining a perfect global ordering.

The exact behavior and available policies depend on Redis version and deployment configuration.

### 4. Visual example

```text
Redis memory limit reached
          |
      Eviction policy
          |
   +------+------+
   |             |
Remove key    Reject write
   |             |
Free memory   noeviction
```

**Follow-up questions**

1. Why might `noeviction` be appropriate?
    - When silently deleting keys is unacceptable, although applications must handle write failures.
2. Why use LFU?
    - It can preserve frequently accessed keys even when they have not been accessed recently.
3. What happens if Redis cannot evict enough memory?
    - Writes may fail, depending on the policy and memory conditions.

</details>

<details>
<summary><strong>9. What happens when Redis reaches maxmemory and writes start failing?</strong></summary>

### 1. Naive explanation

Redis reaches its configured memory limit.

If the eviction policy does not allow enough keys to be removed, new writes fail.

Applications must handle those failures instead of assuming cache writes always succeed.

### 2. Interview-ready answer

I would investigate memory usage, key distribution, TTL coverage, eviction policy, and large values.

I would then determine whether the correct action is to:

- Increase memory capacity.
- Change the eviction policy.
- Reduce cache footprint.
- Shorten unnecessary TTLs.
- Remove unused keys.
- Correct unexpected key growth.
- Scale or shard the Redis deployment.

If the cache is non-authoritative, the application should degrade gracefully when writes fail. It must not silently treat failed cache writes as successful durable writes.

### 3. Technical deep dive

Useful Redis commands:

```bash
INFO memory
INFO stats
INFO keyspace
CONFIG GET maxmemory
CONFIG GET maxmemory-policy
```

Useful metrics:

- `used_memory`
- `used_memory_peak`
- `evicted_keys`
- `expired_keys`
- `keyspace_hits`
- `keyspace_misses`
- `rejected_connections`

A high miss rate can be caused by poor TTL selection, key churn, insufficient memory, or incorrect key design.

### 4. Visual example

```text
Redis memory reaches limit
          |
 Check maxmemory policy
          |
   +------+------+
   |             |
 Eviction      noeviction
   |             |
Remove keys    Write fails
```

**Follow-up questions**

1. Should the application fail if a cache write fails?
    - Usually not for a non-authoritative cache, but it depends on the business operation.
2. What if the Redis data is authoritative?
    - Treat the failure as a data-store availability or durability problem, not merely a cache miss.
3. Why monitor evicted keys?
    - A sudden increase may indicate memory pressure or an unsuitable cache policy.

</details>

<details>
<summary><strong>10. What is a hot key in Redis?</strong></summary>

### 1. Naive explanation

Suppose one product is extremely popular.

Millions of requests access the same Redis key.

That key becomes much hotter than others, creating a bottleneck.

### 2. Interview-ready answer

A hot key is a Redis key that receives disproportionately high traffic compared with other keys.

It can create uneven CPU and network load and limit throughput.

Mitigations include:

- Local in-process caching.
- Replicated read paths where supported.
- Key sharding for suitable data.
- Request coalescing.
- Precomputation.
- Rate limiting.

### 3. Technical deep dive

Suppose:

```text
product:popular-1
```

receives 80% of all requests.

Potential approaches:

**Local cache**

Keep a short-lived copy in each application instance. This reduces Redis traffic but introduces additional consistency and invalidation complexity.

**Key sharding**

For suitable counters or aggregatable data, split one logical key into several physical keys:

```text
views:product-1:0
views:product-1:1
views:product-1:2
views:product-1:3
```

Read by aggregating the shards.

This is not appropriate for every data type. For example, splitting an authoritative mutable account balance introduces significant correctness complexity.

**Redis Cluster**

Redis Cluster distributes keys across hash slots, but a single hot key still maps to one slot and one primary shard. Cluster mode alone does not solve a single-key hotspot.

### 4. Visual example

```text
Before:
100% traffic
     |
popular-product key
     |
One Redis shard

After:
Local cache + controlled reads
     |
Reduce repeated Redis access
```

**Follow-up questions**

1. Does Redis Cluster automatically distribute one key across nodes?
    - No. A key maps to one hash slot.
2. Can local caching create stale data?
    - Yes. Use short TTLs, invalidation, or versioning according to consistency requirements.
3. When is key sharding useful?
    - For high-volume counters and aggregatable data where splitting and combining values is safe.

</details>

<details>
<summary><strong>11. How do you implement distributed locking using Redis?</strong></summary>

### 1. Naive explanation

Imagine two application instances processing the same scheduled job.

Both must not perform the same critical operation simultaneously.

A distributed lock coordinates ownership across instances.

### 2. Interview-ready answer

A basic Redis lock can be acquired using an atomic `SET` operation with `NX` and an expiration.

For example:

```bash
SET lock:job:daily token-123 NX PX 30000
```

- `NX`: create only if the key does not exist.
- `PX`: set expiration in milliseconds.
- The token identifies the lock owner.

Release the lock only if the stored token matches the caller's token.

### 3. Technical deep dive

A safe release uses a Lua script:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

Why not simply run `DEL lock:key`?

Because the original lock may have expired and another instance may have acquired it. The old owner could accidentally delete the new owner's lock.

Important limitations:

- The lease may expire while work is still running.
- A process can pause for a long time due to GC or scheduling.
- Redis failover and replication characteristics matter.
- A lock does not automatically prevent stale owners from writing to a database.

For critical resources, use fencing tokens or enforce correctness through the database itself.

A fencing token is a monotonically increasing number. The resource being protected rejects operations with older tokens.

### 4. Visual example

```text
Instance A
    |
Acquire lock
    |
Token = 123
    |
Perform work
    |
Compare token
    |
Release lock
```

**Follow-up questions**

1. Why does the lock need expiration?
    - To prevent permanent locks after a process crashes.
2. Why use a unique token?
    - To ensure only the actual owner can release the lock.
3. Is a Redis lock sufficient for financial correctness?
    - Not by itself. Enforce business invariants at the durable data store and consider fencing or other coordination mechanisms.

</details>

<details>
<summary><strong>12. What is the difference between Redis persistence and replication?</strong></summary>

### 1. Naive explanation

Persistence stores Redis data so it can be recovered after a restart.

Replication copies data from a primary Redis instance to replicas.

They solve different problems.

### 2. Interview-ready answer

Redis persistence protects against data loss across restarts, subject to the configured persistence strategy.

Replication provides copies of data on other nodes and supports read scaling or failover architectures.

Replication alone does not guarantee durability because replication is generally asynchronous.

### 3. Technical deep dive

Two common persistence options:

**RDB snapshots**

Redis periodically creates snapshots of the dataset.

Advantages:
- Compact snapshot files.
- Often efficient recovery.

Trade-off:
- Changes since the latest snapshot can be lost.

**AOF (Append Only File)**

Redis records write operations for replay.

Advantages:
- Can provide stronger durability depending on fsync policy.

Trade-off:
- More write overhead and potentially larger persistence files.

Replication:

```text
Primary
  |
  +---- Replica 1
  |
  +---- Replica 2
```

Replication is useful for availability and read distribution, but asynchronous replication can lose recently acknowledged writes during certain failures.

### 4. Visual example

```text
Persistence:
Redis -> Disk -> Restart -> Load data

Replication:
Primary Redis -> Replica Redis
```

**Follow-up questions**

1. Does replication replace backups?
    - No. Replication can copy accidental deletions or corrupted data.
2. Does RDB guarantee every recent write survives?
    - No. It depends on snapshot timing.
3. What does AOF `appendfsync everysec` imply?
    - It generally limits the potential loss window to around one second under normal assumptions, not an absolute guarantee.

</details>

<details>
<summary><strong>13. How do you design a distributed rate limiter using Redis?</strong></summary>

### 1. Naive explanation

Suppose an API allows 100 requests per minute per customer.

If each application instance maintains its own counter, customers can exceed the limit by sending requests to different instances.

Redis provides shared state across application instances.

### 2. Interview-ready answer

I would use Redis to maintain distributed rate-limit state keyed by client, API, or tenant.

Possible algorithms include:

- Fixed window.
- Sliding window log.
- Sliding window counter.
- Token bucket.
- Leaky bucket.

The choice depends on whether burst traffic is allowed, how precise the limit must be, and the expected request volume.

### 3. Technical deep dive

Fixed-window example:

```text
Key: rate:user:1001:minute:2026-12-10T10:30
Value: 75
TTL: remaining window duration
```

An atomic increment updates the counter.

However, incrementing and setting the expiration must be handled safely. A Lua script can combine these operations atomically.

Token bucket provides controlled bursts:

- Tokens are added at a fixed rate.
- Each request consumes a token.
- Requests are rejected when insufficient tokens remain.

For distributed correctness, avoid relying on unsynchronized application clocks. Redis server time or carefully designed scripts can help.

### 4. Visual example

```text
Client Request
      |
API Service
      |
Redis rate-limit script
      |
 +----+----+
 |         |
Allowed   Rejected
 |         |
Process   HTTP 429
```

**Follow-up questions**

1. Why not use a local counter?
    - It is not shared across application instances.
2. What is the limitation of fixed-window counters?
    - Requests can cluster around a window boundary and exceed the intended average rate.
3. Which algorithm supports bursts?
    - Token bucket.

</details>

<details>
<summary><strong>14. How do you prevent stale cache data after a database update?</strong></summary>

### 1. Naive explanation

A customer record is updated in PostgreSQL, but Redis still contains the old version.

The next request reads stale data.

We need an invalidation or refresh strategy.

### 2. Interview-ready answer

For most cache-aside systems, I update the database first and invalidate the cache after the transaction commits.

For systems with multiple writers or services, I use domain events or an outbox to distribute invalidation messages.

I also use bounded TTLs as a safety mechanism.

### 3. Technical deep dive

A dangerous sequence:

```text
Request A reads old DB value
Request B updates DB and deletes cache
Request A writes old value into cache
```

This is a stale-fill race.

Possible mitigations:

- Versioned cache entries.
- Compare-and-set using versions.
- Delayed or coordinated cache population.
- Event-driven invalidation.
- Short TTLs.
- Write-through where justified.

A versioned key can look like:

```text
customer:1001:v42
```

The application must still have a reliable way to determine the current version.

### 4. Visual example

```text
Database update
      |
Commit
      |
Publish invalidation event
      |
All service instances
      |
Evict or refresh cache
```

**Follow-up questions**

1. Why invalidate after commit?
    - Invalidating before commit can cause a concurrent reader to reload old data and repopulate the cache.
2. Is TTL enough?
    - Sometimes, but it permits stale data until expiration.
3. What is cache coherence?
    - Keeping cached copies sufficiently consistent with the authoritative data source.

</details>

<details>
<summary><strong>15. How do you troubleshoot high Redis latency?</strong></summary>

### 1. Naive explanation

Redis is usually fast, but latency can increase because of large commands, high CPU, network problems, memory pressure, or hot keys.

We need to identify the actual bottleneck rather than simply increasing capacity.

### 2. Interview-ready answer

I would investigate:

- Redis command latency.
- Slow commands.
- CPU and memory.
- Network round-trip time.
- Key size and data structure choice.
- Hot keys.
- Client connection pooling.
- Persistence activity.
- Evictions and memory fragmentation.

I would use metrics and command-level evidence to identify whether the issue is Redis itself or the application/client.

### 3. Technical deep dive

Useful commands:

```bash
SLOWLOG GET 20
INFO memory
INFO stats
INFO clients
LATENCY LATEST
```

Potential causes:

| Symptom | Possible cause |
|---|---|
| High CPU | Expensive commands or hot keys |
| High memory | Large values or uncontrolled key growth |
| High latency across commands | Network, CPU, persistence, or host pressure |
| One key unusually busy | Hot key |
| Connection errors | Client pool or connection limit |
| Rising evictions | Memory pressure or policy mismatch |

Avoid expensive operations such as broad key scans or commands that block Redis for long periods on large datasets.

Prefer incremental scanning and bounded operations.

### 4. Visual example

```text
High Redis latency
       |
   Investigate
       |
 +-----+------+---------+
 |            |         |
 CPU         Memory   Network
 |            |         |
Commands    Evictions  RTT
Hot keys    Big values Connections
```

**Follow-up questions**

1. Why should `KEYS *` be avoided in production?
    - It can block the server while scanning a large keyspace.
2. What is `SCAN`?
    - An incremental cursor-based way to iterate over keys, although it can return duplicates and does not provide a snapshot.
3. What if Redis is healthy but application latency is high?
    - Investigate client connection pools, serialization, thread pools, network calls, and application-side contention.

</details>

<details>
<summary><strong>16. What is the difference between local cache and distributed cache?</strong></summary>

### 1. Naive explanation

A local cache lives inside one application instance.

A distributed cache is shared by multiple instances.

### 2. Interview-ready answer

Local caches such as Caffeine provide very low-latency access without network calls, but each instance maintains its own copy.

Distributed caches such as Redis provide shared state across application instances but introduce network latency and external availability dependencies.

A two-level caching design can combine both.

### 3. Technical deep dive

| Property | Local cache | Distributed cache |
|---|---|---|
| Location | Application process | Separate service |
| Latency | Very low | Network-dependent |
| Sharing | Per instance | Shared |
| Consistency | Requires coordination | Shared cache state |
| Availability | Depends on app instance | Depends on cache service |
| Memory | JVM memory | Redis memory |

A two-level cache:

```text
Application
    |
L1: Caffeine
    |
L2: Redis
    |
Database
```

However, invalidation becomes more complicated because every application instance may have its own L1 cache.

Use short local TTLs, event-based invalidation, or versioning depending on consistency requirements.

### 4. Visual example

```text
Instance A ----+
               |
Instance B ----+---- Redis ---- PostgreSQL
               |
Instance C ----+
```

**Follow-up questions**

1. Which cache is faster?
    - Local cache, because it avoids network communication.
2. Which cache is easier to share across instances?
    - Distributed cache.
3. What is the main challenge of two-level caching?
    - Keeping local copies sufficiently consistent.

</details>

<details>
<summary><strong>17. Production Scenario: 1,000 requests arrive after cache expiration</strong></summary>

### Scenario

A frequently accessed customer record expires from Redis. Approximately 1,000 requests arrive at the same time.

### Senior-level answer

This is a cache stampede.

I would use per-key request coalescing or a distributed lock so only one request regenerates the value. Other requests can wait briefly or receive a stale value if the business allows it.

I would also add TTL jitter and consider background refresh for frequently accessed keys.

I would protect PostgreSQL with connection limits, rate limiting, and controlled fallback behavior.

### Follow-up questions

1. What if the lock holder crashes?
    - Use a lease with expiration and ensure the refresh operation can safely be repeated.
2. What if the cached value is stale but still usable?
    - Stale-while-revalidate can reduce latency and database load.
3. Would you use a distributed lock for every cache miss?
    - Not necessarily. Use it for expensive or highly contended keys; simpler request coalescing may be enough within one instance.

</details>

<details>
<summary><strong>18. Production Scenario: Redis maxmemory reached and writes fail</strong></summary>

### Scenario

Redis reaches its memory limit and new cache writes return errors.

### Senior-level answer

I would inspect `INFO memory`, eviction metrics, TTL coverage, key sizes, and the configured eviction policy.

If Redis is only a cache, the application should continue operating through a controlled fallback, while avoiding an uncontrolled database traffic surge.

Then I would correct the underlying capacity or key-management issue.

### Follow-up questions

1. What does `noeviction` do?
    - Rejects writes that require additional memory.
2. What if the application treats a failed cache write as a failed business transaction?
    - That is usually unnecessary for a non-authoritative cache; separate cache availability from business-data durability.
3. How do you detect memory leaks in Redis?
    - Track memory growth, key counts, TTL distribution, key cardinality, and value sizes.

</details>

<details>
<summary><strong>19. Production Scenario: One Redis Cluster node has 100% CPU while others are idle</strong></summary>

### Scenario

Redis Cluster is running, but one node is overloaded.

### Senior-level answer

I would investigate hash-slot distribution, hot keys, command patterns, and traffic distribution.

A single hot key maps to one hash slot and therefore one primary node. Redis Cluster does not automatically distribute requests for that one key across all nodes.

For suitable data, I would consider key sharding, local caching, request coalescing, or redesigning the access pattern.

### Follow-up questions

1. Does adding more Redis Cluster nodes solve a hot key?
    - Not necessarily. A single key remains assigned to one slot.
2. How can key sharding help?
    - It spreads suitable aggregatable operations across multiple keys and slots.
3. What is the trade-off?
    - Reads and updates may require aggregation or coordination, increasing complexity.

</details>

<details>
<summary><strong>20. Production Scenario: Cache invalidation fails after a successful database update</strong></summary>

### Scenario

A product is updated in PostgreSQL, but the Redis eviction operation fails.

### Senior-level answer

I would treat PostgreSQL as the authoritative source and ensure the cache cannot remain stale indefinitely.

Possible solutions:

- Short TTLs.
- After-commit invalidation.
- Outbox events for durable invalidation.
- Versioned cache entries.
- Retryable invalidation consumers.

For multiple services, I prefer a durable event-based invalidation approach when stale data has significant business impact.

### Follow-up questions

1. Why not evict before the database commit?
    - A concurrent reader could repopulate the cache with the old database value.
2. What if the invalidation event is delivered twice?
    - Eviction should be idempotent.
3. What if invalidation is delayed?
    - TTL and versioning can limit stale-data exposure.

</details>

# 21. Senior-Level Redis Design Checklist

Before introducing Redis, answer:

- Is Redis a cache or an authoritative data store?
- What is the cache key structure?
- What is the expected key cardinality?
- What is the TTL?
- What happens on a cache miss?
- What happens when Redis is unavailable?
- What is the eviction policy?
- How is cache invalidation handled?
- Can concurrent requests cause a stampede?
- Are there hot keys?
- Is local caching useful?
- Is distributed locking actually necessary?
- How are memory and latency monitored?
- What is the persistence and replication strategy?
- How are sensitive values protected?
- What is the recovery and fallback plan?

## Revision checklist

- [ ] Redis architecture and data structures
- [ ] Spring Boot Redis integration
- [ ] Cache-aside
- [ ] Write-through and write-behind
- [ ] Cache stampede
- [ ] Cache penetration
- [ ] Cache avalanche
- [ ] TTL and eviction policies
- [ ] Redis maxmemory failures
- [ ] Hot keys and cluster distribution
- [ ] Distributed locking and fencing tokens
- [ ] Persistence vs replication
- [ ] Distributed rate limiting
- [ ] Cache invalidation and stale data
- [ ] Local vs distributed cache
- [ ] Redis latency troubleshooting
- [ ] Production failure scenarios

## Final interview takeaway

Redis is not simply a faster database.

A senior engineer must understand the consistency, availability, memory, and failure trade-offs introduced by caching.

**Cache design is about more than reducing database queries: it is about controlling load, managing stale data, preventing traffic spikes, protecting shared state, and degrading gracefully when the cache fails.**
