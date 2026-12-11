# 08 — System Design: HLD & LLD

<details>
<summary><strong>1. A repeatable system design interview approach</strong></summary>

### Interview-ready answer

I approach system design in a structured sequence:

1. Clarify functional requirements.
2. Establish non-functional requirements.
3. Estimate traffic, storage, and capacity.
4. Define APIs and data models.
5. Draw the high-level architecture.
6. Explain critical request and event flows.
7. Identify bottlenecks and failure scenarios.
8. Discuss scaling, availability, consistency, and security.
9. Explain trade-offs and alternatives.

I avoid selecting technologies before understanding the requirements.

### Four-part understanding

**Naive:** First understand what the application must do. Then determine how many users it must support and how reliably it must work.

**Expert:** System design is a set of trade-offs among latency, throughput, availability, consistency, cost, and operational complexity.

**Deep dive:** Requirements drive architecture. For example:
- A banking ledger needs strong consistency and durable writes.
- A social feed can often tolerate eventual consistency.
- A real-time chat system needs persistent messages and low-latency delivery.
- An analytics pipeline prioritizes throughput and processing efficiency.

**Visual example:**

```text
Requirements
     |
     v
Capacity estimation
     |
     v
API + Data model
     |
     v
High-level architecture
     |
     v
Detailed component design
     |
     v
Scaling + Failure handling
     |
     v
Trade-offs and final design
```

### Follow-up questions

1. What if the interviewer changes traffic assumptions?
    - Revisit capacity, partitioning, caching, and deployment decisions.
2. How do you prioritize requirements?
    - Identify critical business flows and the most important quality attributes.
3. Should you always use microservices?
    - No. Start with the simplest architecture that meets the requirements.

</details>

<details>
<summary><strong>2. Functional vs non-functional requirements</strong></summary>

### Interview-ready answer

Functional requirements describe what a system does.

Non-functional requirements describe how well it does it.

| Functional | Non-functional |
|---|---|
| User can place an order | 99.99% availability |
| User can search products | Search P95 below 200 ms |
| User can send messages | Low message-delivery latency |
| User can make payments | No duplicate financial transactions |
| User can view order history | Support 1 million users |

### Four-part understanding

**Naive:** Functional means features. Non-functional means quality and operational expectations.

**Expert:** Non-functional requirements influence architectural decisions more strongly than many individual features.

**Deep dive:** Clarify measurable targets:
- Availability: percentage of time the service is usable.
- Latency: time taken to complete a request.
- Throughput: requests or operations per second.
- Durability: probability that committed data survives failures.
- Scalability: ability to handle increased demand.
- Security: confidentiality, integrity, authentication, and authorization.

**Visual example:**

```text
E-commerce system

Functional:
  - Browse products
  - Add to cart
  - Place order
  - Pay

Non-functional:
  - Handle 10,000 requests/second
  - P95 latency below 300 ms
  - High availability
  - Secure payment processing
  - No duplicate orders
```

### Follow-up questions

1. Which NFR has the highest priority?
    - Depends on the business. Financial correctness may outweigh raw throughput.
2. Can two NFRs conflict?
    - Yes. Strong consistency may increase latency or reduce availability during network partitions.
3. How do you validate NFRs?
    - Load testing, chaos testing, monitoring, security testing, and service-level objectives.

</details>

<details>
<summary><strong>3. Capacity estimation</strong></summary>

### Interview-ready answer

Capacity estimation helps determine infrastructure requirements before selecting components.

Consider a service with:
- 10 million daily active users.
- 10 requests per user per day.
- Peak traffic 5 times the average.
- Average request payload of 2 KB.

Requests per day:

```text
10 million × 10 = 100 million requests/day
```

Average requests per second:

```text
100,000,000 / 86,400 ≈ 1,157 requests/second
```

Peak requests per second:

```text
1,157 × 5 ≈ 5,785 requests/second
```

This gives an approximate peak traffic target of 5,800 requests/second.

### Four-part understanding

**Naive:** Estimate how many users, requests, and records the system handles.

**Expert:** Estimate peak load rather than designing only for average traffic.

**Deep dive:** Also estimate:
- Read/write ratio.
- Data growth per day.
- Retention period.
- Network bandwidth.
- Cache hit ratio.
- Database connections.
- Replication overhead.
- Background processing capacity.

For example, if 100 million requests each produce a 1 KB stored event:

```text
100 million × 1 KB = approximately 100 GB/day
```

Actual storage will be higher after indexes, metadata, replication, and backups.

### Follow-up questions

1. Why use peak traffic?
    - Average traffic hides bursts and overload conditions.
2. How do you estimate database capacity?
    - Estimate writes, reads, indexes, data size, connections, and query complexity.
3. What if estimates are wrong?
    - Validate with load tests, production metrics, and incremental scaling.

</details>

<details>
<summary><strong>4. Latency vs throughput</strong></summary>

### Interview-ready answer

Latency measures how long one operation takes.

Throughput measures how many operations the system completes in a given period.

Example:

```text
Request A takes 100 ms.
Request B takes 150 ms.

Latency = time taken by an individual request.

Throughput = 10,000 requests/second, for example.
```

A system can have high throughput but poor latency if requests wait in queues.

### Four-part understanding

**Naive:** Latency is speed for one request; throughput is total work completed.

**Expert:** Optimize both, but understand their relationship. Increasing concurrency can improve throughput until a resource becomes saturated. Beyond that point, queues and latency often grow rapidly.

**Deep dive:** Important latency measurements:
- P50: median latency.
- P95: 95% of requests complete within this time.
- P99: 99% of requests complete within this time.

Average latency can hide a poor tail-latency experience.

Example:

```text
Request latencies:
20 ms, 25 ms, 30 ms, 35 ms, 900 ms

Average = 202 ms
P50     = 30 ms
P95     ≈ 900 ms
```

### Follow-up questions

1. Why is P99 important?
    - A small percentage of slow requests can affect a large number of users at scale.
2. How do you improve latency?
    - Reduce network hops, optimize queries, cache, reduce payloads, and avoid unnecessary synchronous calls.
3. How do you improve throughput?
    - Increase parallelism carefully, optimize bottlenecks, batch operations, and scale horizontally.

</details>

<details>
<summary><strong>5. Availability, reliability and durability</strong></summary>

### Interview-ready answer

- Availability: Is the service accessible when requested?
- Reliability: Does it continue performing correctly over time?
- Durability: Does committed data survive failures?

Availability is often expressed as a percentage.

| Availability | Approximate annual downtime |
|---|---:|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.6 minutes |
| 99.999% | 5.26 minutes |

### Four-part understanding

**Naive:** Availability means the service is up. Reliability means it works correctly. Durability means data is not lost.

**Expert:** High availability requires removing single points of failure through redundancy, health checks, failover, and disaster recovery.

**Deep dive:** Consider:
- Multiple application instances.
- Multi-zone deployment.
- Database replication.
- Automated failover.
- Backups and recovery testing.
- Dependency failure handling.
- Monitoring and alerting.

A replicated database does not automatically guarantee durability or zero data loss. Replication mode and recovery objectives matter.

### Follow-up questions

1. What is RTO?
    - Recovery Time Objective: acceptable time to restore service.
2. What is RPO?
    - Recovery Point Objective: acceptable amount of data loss measured in time.
3. Can a service be available but unreliable?
    - Yes. It may respond successfully but return incorrect results.

</details>

<details>
<summary><strong>6. CAP theorem</strong></summary>

### Interview-ready answer

CAP describes a trade-off in a distributed data system when a network partition occurs.

The three properties are:

- Consistency: every read observes a value consistent with the system's agreed ordering.
- Availability: every request to a non-failing node receives a response.
- Partition tolerance: the system continues operating despite communication failures between nodes.

When a partition occurs, a distributed system must choose between preserving consistency and providing availability for affected operations.

### Four-part understanding

**Naive:** If two database nodes cannot communicate, the system may either reject some requests to protect consistency or accept requests that may temporarily return different values.

**Expert:** CAP is not simply a choice of two properties at all times. It describes the trade-off during a network partition.

**Deep dive:**

Example: A bank account balance is replicated across two regions.

```text
Region A       Network       Region B
   $100       partition       $100
```

A customer withdraws $80 in Region A. Region B cannot learn about this update.

- Consistency-oriented behavior: Region B may reject or delay a withdrawal.
- Availability-oriented behavior: Region B may accept an operation using stale state, creating a risk of conflicting updates.

Real systems have nuanced designs, but this illustrates the fundamental trade-off.

### Follow-up questions

1. Does CA exist in a distributed system?
    - A system may offer consistency and availability when there is no partition, but cannot guarantee both under partition.
2. Is eventual consistency always bad?
    - No. It can be appropriate for feeds, analytics, and non-critical replicated views.
3. Which model would you use for payments?
    - Strong correctness guarantees for the financial ledger, with carefully designed replication and recovery.

</details>

<details>
<summary><strong>7. ACID properties</strong></summary>

### Interview-ready answer

ACID describes database transaction guarantees.

| Property | Meaning |
|---|---|
| Atomicity | All transaction operations succeed or the transaction rolls back |
| Consistency | Constraints and invariants remain valid |
| Isolation | Concurrent transactions behave according to the isolation level |
| Durability | Committed changes survive supported failures |

### Four-part understanding

**Naive:** ACID ensures a transaction does not leave the database in an invalid partial state.

**Expert:** ACID is particularly important for financial operations, inventory updates, and order state transitions.

**Deep dive — money transfer:**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Both changes should commit together. If the second update fails, the transaction should roll back.

Additional protections are needed:
- Check sufficient balance.
- Prevent concurrent overdrafts.
- Enforce constraints.
- Use appropriate isolation.
- Ensure the application handles transaction failures.

### Follow-up questions

1. Does ACID solve distributed transactions?
    - Not automatically. It generally applies to a transaction within a database boundary.
2. Does isolation always mean serial execution?
    - No. Isolation levels provide different guarantees.
3. What provides durability?
    - Database logging, persistent storage, and appropriate replication and recovery configuration.

</details>

<details>
<summary><strong>8. Consistency models</strong></summary>

### Interview-ready answer

Consistency describes what a client can observe when data is updated and replicated.

Common models include:

- Strong consistency: reads reflect the latest committed write according to the system's consistency guarantee.
- Eventual consistency: replicas converge if no new updates occur.
- Read-your-writes: a user sees their own successful updates.
- Monotonic reads: a user does not observe older values after observing newer ones.

### Four-part understanding

**Naive:** After updating a profile picture, should every user immediately see the new picture, or is a short delay acceptable?

**Expert:** Choose a consistency model based on business requirements, not convenience.

**Deep dive:**

| Use case | Typical approach |
|---|---|
| Bank ledger | Strong transactional guarantees |
| Inventory reservation | Strong coordination for critical stock |
| Social feed | Eventual consistency often acceptable |
| Analytics dashboard | Eventual consistency |
| User profile | Read-your-writes can improve experience |

### Follow-up questions

1. How can eventual consistency be handled?
    - Versioning, retries, reconciliation, idempotent events, and read-your-writes behavior.
2. How do you prevent stale reads?
    - Read from the primary or use a consistency mechanism appropriate to the database.
3. Does replication always mean eventual consistency?
    - No. Replication behavior depends on the database and configuration.

</details>

<details>
<summary><strong>9. Synchronous vs asynchronous communication</strong></summary>

### Interview-ready answer

Synchronous communication waits for the downstream operation to complete.

Asynchronous communication allows the caller to continue while work is processed separately.

### Four-part understanding

**Naive:**

Synchronous:

```text
Order Service ----request----> Payment Service
Order Service <---response---- Payment Service
```

Asynchronous:

```text
Order Service ---> Message Broker ---> Payment Worker
       |
       +---- returns accepted/pending
```

**Expert:** Use synchronous calls when an immediate result is required. Use asynchronous messaging for decoupling, buffering, and background processing.

**Deep dive:**

Synchronous risks:
- Network latency.
- Cascading failures.
- Tight runtime dependency.
- Connection exhaustion.

Asynchronous risks:
- Duplicate delivery.
- Delayed processing.
- Ordering concerns.
- Message loss if durability is misconfigured.
- Eventual consistency.
- More complex observability.

A robust asynchronous design generally needs durable messaging, retries, idempotent consumers, dead-letter handling, and reconciliation.

### Follow-up questions

1. Can asynchronous processing guarantee exactly-once business effects?
    - A broker may offer delivery or processing guarantees, but business-level exactly-once effects usually require idempotency and transactional coordination.
2. When should you avoid asynchronous messaging?
    - When the caller must receive an immediate authoritative result or the workflow is too simple to justify broker complexity.
3. Can a synchronous REST call be retried safely?
    - Only when the operation is idempotent or protected by an idempotency mechanism.

</details>

<details>
<summary><strong>10. Batch vs stream processing</strong></summary>

### Interview-ready answer

Batch processing processes accumulated data at scheduled intervals or in bounded jobs.

Stream processing handles continuously arriving events, often with low latency.

### Four-part understanding

**Naive:**

```text
Batch:
Collect 1 million records
          |
          v
Process together

Streaming:
Event -> Process -> Event -> Process
```

**Expert:**

| Batch | Streaming |
|---|---|
| Periodic execution | Continuous execution |
| Higher processing latency | Lower processing latency |
| Good for historical data | Good for real-time events |
| Often simpler recovery | More complex state and recovery |

**Deep dive:** Examples:
- Daily financial reconciliation: batch.
- Fraud detection: streaming.
- Daily reporting: batch.
- Live clickstream analysis: streaming.

In GCP, examples include:
- Batch: BigQuery scheduled queries, Dataflow batch pipelines, Dataproc jobs.
- Streaming: Pub/Sub with Dataflow streaming pipelines.

### Follow-up questions

1. Can a system combine both?
    - Yes. Lambda-style or unified batch/stream architectures can support historical and real-time processing.
2. What is event-time processing?
    - Processing based on when the event occurred rather than when it arrived.
3. What are late-arriving events?
    - Events that arrive after their expected processing window; watermarks and allowed lateness help manage them.

</details>

<details>
<summary><strong>11. REST API design</strong></summary>

### Interview-ready answer

A good REST API models resources and uses HTTP methods and status codes consistently.

Example:

```http
POST   /api/v1/orders
GET    /api/v1/orders/{orderId}
GET    /api/v1/orders?status=OPEN&page=0&size=20
PUT    /api/v1/orders/{orderId}
PATCH  /api/v1/orders/{orderId}
DELETE /api/v1/orders/{orderId}
```

### Four-part understanding

**Naive:** Use URLs to identify resources and HTTP methods to express operations.

**Expert:** Good API design should include:
- Resource-oriented URLs.
- Appropriate HTTP status codes.
- Validation and consistent error responses.
- Pagination and filtering.
- Authentication and authorization.
- Versioning strategy.
- Idempotency where necessary.

**Deep dive — Spring Boot example:**

```java
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> create(
            @Valid @RequestBody CreateOrderRequest request) {

        OrderResponse response = orderService.create(request);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(response);
    }

    @GetMapping("/{id}")
    public ResponseEntity<OrderResponse> get(
            @PathVariable UUID id) {

        return ResponseEntity.ok(orderService.get(id));
    }
}
```

Use DTOs rather than exposing persistence entities directly.

### Follow-up questions

1. PUT vs PATCH?
    - PUT generally replaces the resource representation; PATCH applies a partial modification.
2. Which status code for a newly created resource?
    - 201 Created, optionally with a Location header.
3. How do you handle API evolution?
    - Versioning, backward-compatible changes, deprecation policies, and contract testing.

</details>

<details>
<summary><strong>12. Rate limiting</strong></summary>

### Interview-ready answer

Rate limiting controls how many requests a client can make within a defined period.

It protects services from overload, abuse, and unfair resource consumption.

### Common algorithms

1. Fixed window counter.
2. Sliding window log.
3. Sliding window counter.
4. Token bucket.
5. Leaky bucket.

### Four-part understanding

**Naive:** If a user can make 100 requests per minute, reject or delay additional requests.

**Expert:** Token bucket is a popular algorithm because it supports controlled bursts while maintaining an average rate.

**Deep dive — token bucket:**

```text
Bucket capacity = 10 tokens
Refill rate     = 1 token/second

Request arrives
      |
      v
Token available?
  /       \
Yes       No
 |         |
Allow     Reject / delay
 |
Remove one token
```

A distributed implementation can use Redis with atomic operations or a Lua script to update counters safely.

Example policy:

```text
100 requests/minute per API key
10 requests/second burst capacity
```

Return HTTP 429 when the limit is exceeded.

### Follow-up questions

1. Why not use an in-memory counter?
    - Each application instance would maintain a different counter.
2. Why use Redis?
    - Shared state and atomic operations across instances.
3. How do you avoid a Redis bottleneck?
    - Partition keys, use efficient scripts, local pre-limits, and carefully define failure behavior.

</details>

<details>
<summary><strong>13. Load balancing</strong></summary>

### Interview-ready answer

A load balancer distributes incoming traffic across multiple healthy application instances.

Common algorithms:
- Round robin.
- Weighted round robin.
- Least connections.
- IP hash.
- Consistent hashing.

### Four-part understanding

**Naive:** Instead of sending all requests to one server, distribute requests among several servers.

**Expert:** Load balancing improves scalability and availability, but requires health checks, capacity awareness, and sensible session handling.

**Deep dive:**

```text
             Clients
                |
                v
          Load Balancer
          /     |     \
         v      v      v
       App 1  App 2  App 3
         |      |      |
         +------+------+
                |
                v
             Database
```

For stateless services, any healthy instance can serve a request.

For stateful workloads, session affinity may be needed, but externalizing session state is often easier to scale.

### Follow-up questions

1. What happens if an instance fails?
    - Health checks remove it from eligible targets.
2. What is sticky session?
    - A client is repeatedly routed to the same instance.
3. Layer 4 vs Layer 7 load balancing?
    - Layer 4 routes using transport-level information; Layer 7 can route using HTTP details such as host, path, or headers.

</details>

<details>
<summary><strong>14. Caching: local vs distributed</strong></summary>

### Interview-ready answer

Caching stores frequently accessed data closer to the application to reduce latency and backend load.

Local cache exists inside an application instance.

Distributed cache is shared across multiple application instances.

### Four-part understanding

**Naive:**

```text
Local cache:
App 1 -> its own cache
App 2 -> its own cache

Distributed cache:
App 1 ----+
          +---- Redis
App 2 ----+
```

**Expert:**

| Local cache | Distributed cache |
|---|---|
| Very low latency | Network call required |
| Instance-specific | Shared across instances |
| Simple to implement | Requires infrastructure |
| Potentially stale across nodes | Centralized invalidation is easier |

**Deep dive:** Common caching patterns:

- Cache-aside: application checks cache, then database on miss.
- Read-through: cache loads data from the source.
- Write-through: write to cache and source as part of the cache strategy.
- Write-behind: cache asynchronously persists changes.

Cache-aside example:

```java
public Product getProduct(UUID id) {
    Product cached = redisCache.get(id);

    if (cached != null) {
        return cached;
    }

    Product product = repository.findById(id)
            .orElseThrow();

    redisCache.put(id, product);

    return product;
}
```

Production considerations:
- TTL.
- Invalidation.
- Cache stampede.
- Hot keys.
- Cache penetration.
- Serialization cost.
- Memory limits.

### Follow-up questions

1. How do you prevent cache stampede?
    - Single-flight loading, distributed locks where appropriate, TTL jitter, and stale-while-revalidate.
2. What happens if Redis goes down?
    - Define fallback behavior and protect the database from sudden traffic.
3. How do you invalidate stale data?
    - Event-driven invalidation, versioning, TTL, or explicit eviction.

</details>

<details>
<summary><strong>15. SQL vs NoSQL</strong></summary>

### Interview-ready answer

SQL databases are relational and provide structured schemas, relationships, and transactional capabilities.

NoSQL databases offer different data models and can be useful for flexible schemas, high-scale distributed workloads, or specialized access patterns.

### Four-part understanding

**Naive:**

SQL:

```text
Customers
---------
id
name

Orders
------
id
customer_id
amount
```

NoSQL document:

```json
{
  "customerId": "123",
  "name": "Alex",
  "orders": [
    {"id": "O1", "amount": 100},
    {"id": "O2", "amount": 200}
  ]
}
```

**Expert:** Select based on query patterns, consistency requirements, relationships, scale, and operational needs.

**Deep dive:**

| SQL | NoSQL |
|---|---|
| Relational model | Document, key-value, wide-column, graph, etc. |
| SQL queries and joins | Model-specific access patterns |
| Strong transactional support in many systems | Guarantees vary by database |
| Schema and constraints | Often flexible schema |
| Examples: PostgreSQL, MySQL | Examples: MongoDB, Cassandra, DynamoDB |

NoSQL does not automatically mean faster or more scalable. Poor partition keys or data modeling can create serious bottlenecks.

### Follow-up questions

1. Would you use MongoDB for an order system?
    - Possibly, but PostgreSQL is often a strong default when relational consistency and transactions are central.
2. Can SQL scale horizontally?
    - Yes, through techniques such as sharding, distributed SQL, read replicas, and partitioning.
3. Can NoSQL support transactions?
    - Yes, depending on the database and its transaction model.

</details>

<details>
<summary><strong>16. Database indexing</strong></summary>

### Interview-ready answer

An index improves data retrieval by allowing the database to locate rows without scanning the entire table.

Example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

Query:

```sql
SELECT *
FROM orders
WHERE customer_id = 1001;
```

### Four-part understanding

**Naive:** An index is like the index at the back of a book. It helps find information without reading every page.

**Expert:** Indexes improve read performance but introduce storage and write overhead.

**Deep dive:**

Common index types:
- B-tree.
- Hash.
- Composite.
- Unique.
- Partial.
- Full-text.
- Specialized indexes such as PostgreSQL GIN and GiST.

Composite index:

```sql
CREATE INDEX idx_orders_customer_status
ON orders(customer_id, status);
```

This can help queries filtering by `customer_id` and potentially by both columns.

Column order matters. A composite index on `(customer_id, status)` is not generally equivalent to one on `(status, customer_id)`.

Use `EXPLAIN` or `EXPLAIN ANALYZE` to understand query plans.

### Follow-up questions

1. Why can too many indexes hurt?
    - Every insert, update, or delete may require index maintenance.
2. What is a covering index?
    - An index containing the columns needed by a query, potentially avoiding table-row access.
3. Why might a database ignore an index?
    - Low selectivity, outdated statistics, type conversion, query shape, or a cost estimate favoring a scan.

</details>

<details>
<summary><strong>17. Database replication</strong></summary>

### Interview-ready answer

Replication copies data from one database node to another to improve availability, read scalability, or disaster recovery.

Common patterns:
- Primary-replica.
- Multi-primary.
- Synchronous replication.
- Asynchronous replication.

### Four-part understanding

**Naive:**

```text
            Primary DB
                |
        Replication stream
          /          \
         v            v
     Replica 1    Replica 2
```

**Expert:** Replicas can serve read traffic and provide failover, but replication lag and consistency must be considered.

**Deep dive:**

With asynchronous replication:
- The primary commits a write.
- The replica receives it later.
- A read from the replica may return stale data.

For read-your-writes behavior, route relevant reads to the primary or use a consistency-aware strategy.

### Follow-up questions

1. Can replication guarantee zero data loss?
    - Not automatically. It depends on synchronous/asynchronous configuration and failure behavior.
2. What is replication lag?
    - Delay between a primary update and its visibility on a replica.
3. Can replicas replace backups?
    - No. Accidental deletes and corruption can replicate too. Backups are still necessary.

</details>

<details>
<summary><strong>18. Database sharding</strong></summary>

### Interview-ready answer

Sharding divides a large dataset across multiple database nodes using a shard key.

Example:

```text
Customer ID 1–1,000,000   -> Shard A
Customer ID 1,000,001–2,000,000 -> Shard B
Customer ID 2,000,001–3,000,000 -> Shard C
```

### Four-part understanding

**Naive:** Instead of storing everything in one database, split the data across several databases.

**Expert:** Sharding improves horizontal storage and write scalability, but adds operational and query complexity.

**Deep dive — shard strategies:**

- Range-based: divide by ranges.
- Hash-based: hash the shard key.
- Directory-based: maintain a lookup mapping.
- Geographic: distribute by region.

Potential problems:
- Hot shards.
- Uneven distribution.
- Cross-shard joins.
- Cross-shard transactions.
- Rebalancing.
- Resharding and migration.

A good shard key distributes traffic evenly and aligns with common query patterns.

### Follow-up questions

1. What is a hot shard?
    - One shard receives disproportionately high traffic.
2. How do you avoid it?
    - Choose a high-cardinality, well-distributed shard key and monitor access patterns.
3. Should you shard immediately?
    - No. First optimize queries, indexes, connection pools, caching, and vertical capacity.

</details>

<details>
<summary><strong>19. Database proxy and read replicas</strong></summary>

### Interview-ready answer

A database proxy sits between applications and databases to manage routing, connections, and sometimes query policies.

Read replicas handle read traffic while the primary handles writes.

### Four-part understanding

**Naive:** A proxy helps applications connect efficiently, while read replicas distribute read load.

**Expert:** Connection pooling, read/write routing, failover, and transaction awareness are important capabilities.

**Deep dive:**

```text
Spring Boot instances
       |
       v
 Database Proxy
    /       \
   v         v
Primary    Read Replica
 Writes      Reads
```

Examples include PgBouncer for PostgreSQL connection pooling and managed database proxy services.

Important caveat: a proxy cannot safely route every read to a replica. A transaction or read-your-writes flow may require the primary.

### Follow-up questions

1. Why is connection pooling important?
    - Database connections consume memory and resources; pooling reuses them.
2. Can a proxy eliminate connection exhaustion?
    - It can help manage connections, but total workload and database capacity still matter.
3. What happens during primary failover?
    - The proxy or application must detect the new primary and reconnect safely.

</details>

<details>
<summary><strong>20. Message queues and event-driven architecture</strong></summary>

### Interview-ready answer

A message queue or event broker decouples producers from consumers.

Producers publish messages; consumers process them independently.

### Four-part understanding

**Naive:**

```text
Order Service
      |
      v
  Kafka Topic
      |
   +--+--+
   |     |
   v     v
Inventory Notification
```

**Expert:** Event-driven architecture improves decoupling, buffering, and independent scaling.

**Deep dive:** Design for:
- At-least-once delivery.
- Idempotent consumers.
- Retry and dead-letter handling.
- Ordering requirements.
- Schema evolution.
- Consumer lag.
- Replay and retention.
- Observability.

Example event:

```json
{
  "eventId": "evt-123",
  "eventType": "OrderCreated",
  "orderId": "ord-456",
  "occurredAt": "2026-12-10T15:00:00Z"
}
```

Use an outbox pattern when a database commit and event publication must be coordinated reliably.

### Follow-up questions

1. Queue vs topic?
    - A queue commonly distributes work among competing consumers; a topic supports publication to subscribers. Actual semantics depend on the broker.
2. How do you prevent duplicate processing?
    - Event IDs, idempotency keys, unique constraints, or an inbox table.
3. How do you handle poison messages?
    - Bounded retries, dead-letter queues, investigation, and controlled replay.

</details>

<details>
<summary><strong>21. Monolith vs microservices</strong></summary>

### Interview-ready answer

A monolith deploys the application as one unit. Microservices divide business capabilities into independently deployable services.

### Four-part understanding

**Naive:**

Monolith:

```text
One application
  ├── Order
  ├── Payment
  ├── Inventory
  └── Customer
```

Microservices:

```text
Order Service
Payment Service
Inventory Service
Customer Service
```

**Expert:** Microservices are useful when independent deployment, ownership, scaling, and fault isolation justify the additional complexity.

**Deep dive:**

| Monolith | Microservices |
|---|---|
| Simpler deployment | Independent deployment |
| Easier local transactions | Distributed consistency challenges |
| Fewer network calls | Network communication overhead |
| Simpler operations initially | More operational complexity |
| Can scale as a unit | Can scale independently |

A modular monolith can be an excellent starting point. Good module boundaries make future extraction easier.

### Follow-up questions

1. When would you split a monolith?
    - When business boundaries, team ownership, scaling, or release independence justify it.
2. What is a distributed monolith?
    - Multiple services that remain tightly coupled through runtime calls, shared databases, or coordinated deployments.
3. Should every service own a database?
    - Services should own their data boundary. They may use separate databases or logically isolated schemas, depending on requirements.

</details>

<details>
<summary><strong>22. Serverless architecture</strong></summary>

### Interview-ready answer

Serverless lets developers deploy code without managing the underlying server infrastructure directly.

The cloud provider manages much of the infrastructure, scaling, and execution environment.

### Four-part understanding

**Naive:** Write a function and let the cloud platform run it when triggered.

**Expert:** Serverless works well for event-driven tasks, APIs, scheduled jobs, and variable workloads.

**Deep dive — GCP examples:**
- Cloud Run: containerized applications.
- Cloud Functions: event-driven functions.
- Pub/Sub: event delivery.
- Cloud Scheduler: scheduled triggers.
- Workflows: orchestration.

Consider:
- Cold starts.
- Execution limits.
- Concurrency settings.
- Cost per invocation.
- Retry semantics.
- Idempotency.
- Vendor-specific dependencies.

### Follow-up questions

1. Is serverless always cheaper?
    - No. Constant, high-volume workloads may be cheaper on provisioned infrastructure.
2. What is a cold start?
    - Startup delay when a new execution environment must be initialized.
3. Can serverless support long-running applications?
    - Some platforms support long-running container services, but execution limits and lifecycle semantics vary.

</details>

# Part II — High-Level Design (HLD) Exercises

<details>
<summary><strong>23. Design a URL shortener</strong></summary>

### Requirements

Functional:
- Generate a short URL from a long URL.
- Redirect users to the original URL.
- Optionally support expiration and custom aliases.
- Track click analytics.

Non-functional:
- High read throughput.
- Low redirect latency.
- High availability.
- Collision-free short codes.
- Durable URL mappings.

### APIs

```http
POST /api/v1/urls
GET  /{shortCode}
GET  /api/v1/urls/{shortCode}/analytics
```

### Data model

```text
UrlMapping
----------
short_code       PK
original_url
created_at
expires_at
user_id
```

### HLD

```text
             Clients
                |
                v
          Load Balancer
                |
                v
          URL Service
                |
          +-----+-----+
          |           |
          v           v
        Redis      Database
          |
          v
     Cached mapping
```

### Short-code generation

Option 1: Generate a unique numeric ID, then encode it using Base62.

Characters:

```text
0-9, a-z, A-Z
```

Option 2: Generate a random code and enforce uniqueness with a database constraint and retry on collision.

### Deep dive

Base62 encoding produces compact codes from unique numeric IDs.

For example:

```text
Numeric ID -> Base62 -> aZ91x
```

Avoid exposing sequential database IDs directly if enumeration or information disclosure is a concern.

### Scaling and failure handling

- Cache popular mappings.
- Use database indexes on `short_code`.
- Partition data when necessary.
- Protect against hot URLs.
- Apply rate limits.
- Handle expired links.
- Make creation idempotent if clients may retry.

### Follow-up questions

1. How do you prevent collisions?
    - Unique constraints and retry, or centrally allocated unique IDs.
2. How do you handle millions of redirects?
    - Cache hot mappings, horizontally scale stateless redirect services, and scale the storage layer.
3. What if Redis is unavailable?
    - Fall back to the database with load protection.

</details>

<details>
<summary><strong>24. Design a distributed ID generator</strong></summary>

### Requirements

- Generate unique IDs.
- Support high throughput.
- Low generation latency.
- Work across multiple application instances.
- Avoid central bottlenecks.

### Common approaches

1. Database sequence.
2. UUID.
3. Snowflake-style IDs.
4. Dedicated ID generation service.

### Snowflake-style design

A common layout is:

```text
| Timestamp | Worker ID | Sequence |
```

Example allocation:

```text
Timestamp: time component
Worker ID: unique generator instance
Sequence:  counter within a time unit
```

### HLD

```text
Application instances
     |       |       |
     v       v       v
 Generator Generator Generator
    A         B         C
     |         |         |
     +---------+---------+
       Unique IDs
```

### Deep dive

A Snowflake-style generator needs:
- Unique worker IDs.
- Clock management.
- Sequence overflow handling.
- Safe worker registration.
- Monitoring for clock drift.

Clock moving backwards can cause collisions if not handled.

UUIDs are simpler for decentralized generation but can be larger and have different indexing characteristics.

### Follow-up questions

1. Can two generators create the same ID?
    - They must have unique worker identities and correctly handle sequence allocation.
2. What happens if the clock moves backwards?
    - Pause generation, use logical time, or apply another carefully designed mitigation.
3. UUID vs Snowflake?
    - UUIDs are easy to generate independently; Snowflake-style IDs are often more compact and roughly time ordered.

</details>

<details>
<summary><strong>25. Design a WhatsApp-like chat system</strong></summary>

### Requirements

Functional:
- One-to-one chat.
- Group chat.
- Message delivery.
- Message history.
- Online/offline presence.
- Delivery/read receipts.
- Media sharing.

Non-functional:
- Low latency.
- Message durability.
- Horizontal scalability.
- Per-conversation ordering.
- High availability.

### APIs and communication

```http
POST /api/v1/messages
GET  /api/v1/conversations/{id}/messages
```

Use WebSockets for persistent real-time communication.

### HLD

```text
               Mobile/Web Clients
                       |
                       v
                Load Balancer
                       |
                       v
                WebSocket Gateway
                       |
                +------+------+
                |             |
                v             v
          Message Service  Presence Service
                |
                v
             Kafka
                |
         +------+------+
         |             |
         v             v
   Persistence     Notification
         |
         v
     Message DB
```

### Deep dive

A message should have:
- Unique message ID.
- Conversation ID.
- Sender ID.
- Server timestamp.
- Sequence or ordering metadata.
- Delivery status.

Persist messages before acknowledging durable acceptance, according to the product's durability requirement.

Use conversation ID as a partitioning key when per-conversation ordering is required.

Offline users can retrieve messages after reconnecting using a cursor or sequence number.

### Scaling and failure handling

- Partition by conversation or another suitable key.
- Use WebSocket gateways horizontally.
- Externalize connection and presence coordination.
- Persist before acknowledging.
- Use push notifications for offline users.
- Handle duplicate delivery with message IDs.
- Manage group fan-out efficiently.

### Follow-up questions

1. How do you maintain message ordering?
    - Sequence messages per conversation and preserve ordering through partitioning or coordinated assignment.
2. How do you support offline users?
    - Durable storage, synchronization cursors, and push notifications.
3. How do you scale group chat?
    - Fan-out strategies, partitioned processing, and controlled delivery batching.

</details>

<details>
<summary><strong>26. Design a news feed</strong></summary>

### Requirements

- Users follow other users.
- Users publish posts.
- Users view a personalized feed.
- Support pagination and ranking.
- Handle high read traffic.

### Two major strategies

**Pull model (fan-out on read):**

When a user opens a feed, fetch posts from followed accounts.

**Push model (fan-out on write):**

When someone publishes a post, distribute it into followers' feed storage.

### HLD

```text
              User
               |
               v
           Feed API
               |
               v
           Feed Cache
               |
               v
          Feed Service
               |
       +-------+-------+
       |               |
       v               v
   Feed Store       Post Store
       ^
       |
   Fan-out Workers
       ^
       |
     Kafka
       ^
       |
    Post Service
```

### Deep dive

Push model:
- Fast feed reads.
- Expensive writes for users with millions of followers.

Pull model:
- Cheaper post creation.
- More expensive feed reads.

Hybrid:
- Push for ordinary users.
- Pull for high-follower accounts.
- Merge results during feed retrieval.

Use cursor-based pagination rather than offset pagination for large, changing feeds.

### Follow-up questions

1. Why not push every post to every follower?
    - Celebrity accounts can create enormous fan-out workloads.
2. How do you handle ranking?
    - Combine recency, relevance, engagement, and personalization.
3. What if a feed cache is stale?
    - Rebuild or refresh from authoritative post and relationship data.

</details>

<details>
<summary><strong>27. Design autocomplete/search suggestions</strong></summary>

### Requirements

- Suggestions while typing.
- Low response latency.
- Prefix-based lookup.
- Popular suggestions ranked higher.
- Handle large query datasets.

### HLD

```text
           Client
              |
              v
          Search API
              |
              v
         Suggestion Cache
              |
              v
        Search Service
              |
       +------+------+
       |             |
       v             v
    Trie Index    Search Engine
       |             |
       +------+------+
              |
              v
         Suggestions
```

### Deep dive

Possible structures:
- Trie.
- Prefix hash map.
- Search engine prefix index.
- Sorted dictionary with prefix range lookup.

A trie supports prefix traversal, but memory usage can become significant.

For production:
- Precompute popular prefixes.
- Cache frequent suggestions.
- Rank by popularity and relevance.
- Limit the number of results.
- Debounce client requests.
- Handle typo tolerance if required.

### Follow-up questions

1. Why use a trie?
    - Efficient prefix lookup.
2. How do you reduce memory?
    - Compressed tries, compact representations, and storing only useful prefixes.
3. How do you handle real-time updates?
    - Incremental index updates or periodic rebuilds, depending on freshness requirements.

</details>

<details>
<summary><strong>28. Design a scalable order-processing system</strong></summary>

### Requirements

Functional:
- Create orders.
- Reserve inventory.
- Process payment.
- Confirm or reject orders.
- Notify customers.
- Retrieve order status.

Non-functional:
- No duplicate orders or payments.
- Durable order state.
- High availability.
- Independent scaling.
- Traceability and auditability.

### API

```http
POST /api/v1/orders
GET  /api/v1/orders/{orderId}
POST /api/v1/orders/{orderId}/cancel
```

Use an idempotency key for order creation.

### Data model

```text
Orders
------
id
customer_id
status
total_amount
idempotency_key
created_at

OrderItems
----------
id
order_id
product_id
quantity
unit_price

OrderEvents
-----------
event_id
order_id
event_type
created_at
```

### HLD

```text
                  Client
                    |
                    v
              Load Balancer
                    |
                    v
                Order API
                    |
                    v
               Order Service
                    |
             +------+------+
             |             |
             v             v
         Order DB       Outbox
                           |
                           v
                     Outbox Publisher
                           |
                           v
                         Kafka
                     /     |      \
                    v      v       v
              Inventory  Payment  Notification
                Service  Service   Service
                    |      |
                    v      v
              Inventory  Payment
                 DB        DB
```

### End-to-end flow

1. Client submits an order with an idempotency key.
2. Order Service validates the request.
3. Order Service creates an order with `PENDING` status.
4. The order and outbox event are committed in one database transaction.
5. An outbox publisher sends the event to Kafka.
6. Inventory Service reserves stock.
7. Payment Service processes payment.
8. Order state advances based on the outcomes.
9. Notification Service sends confirmation.

### Distributed transaction strategy

Avoid assuming that one database transaction can cover several independent services.

Use a Saga workflow:
- Reserve inventory.
- Authorize or capture payment according to the business flow.
- Confirm order.
- If a later step fails, execute appropriate compensating actions.

Example:

```text
Order Created
     |
     v
Inventory Reserved
     |
     v
Payment Successful?
    /       \
  Yes        No
   |          |
   v          v
Confirm    Release Inventory
Order      Mark Failed
```

### Important design decisions

- API Gateway is optional, not mandatory. For a single backend service, a load balancer and application endpoint may be sufficient. Add a gateway when centralized API policies, routing, authentication, quotas, or multiple backend services justify it.
- Use an outbox to avoid the database-commit/Kafka-publish dual-write problem.
- Consumers must be idempotent.
- Keep order status transitions explicit and validated.
- Use bounded retries and a dead-letter process.
- Reconcile stuck or inconsistent orders.
- Do not report a payment as successful merely because a downstream service timed out. Use an explicit pending or unknown state and reconcile.

### Follow-up questions

1. What if payment succeeds but the response is lost?
    - Query the payment provider using a stable payment reference; do not blindly charge again.
2. What if inventory reservation succeeds but payment fails?
    - Release the reservation through a compensating action.
3. How do you avoid duplicate orders?
    - Idempotency key, unique database constraint, and deterministic response handling.
4. How do you handle a Kafka outage?
    - Persist the outbox event and retry publication after recovery.
5. How do you identify stuck orders?
    - Monitor workflow age, use reconciliation jobs, and alert on abnormal state transitions.

</details>

# Part III — Low-Level Design (LLD) Exercises

<details>
<summary><strong>29. Parking lot design</strong></summary>

### Requirements

- Multiple floors.
- Different parking spot sizes.
- Cars, motorcycles, and trucks.
- Entry and exit gates.
- Ticket generation.
- Fee calculation.
- Spot availability.

### Core classes

```text
ParkingLot
  |
  +-- ParkingFloor
  |      |
  |      +-- ParkingSpot
  |
  +-- ParkingGate
  |
  +-- Ticket
  |
  +-- Vehicle
         |
         +-- Car
         +-- Motorcycle
         +-- Truck
```

### Java 21 example

```java
enum VehicleType {
    MOTORCYCLE,
    CAR,
    TRUCK
}

enum SpotType {
    MOTORCYCLE,
    COMPACT,
    LARGE
}

record Ticket(
        UUID id,
        String licensePlate,
        int floor,
        String spotId,
        Instant entryTime
) {}

interface ParkingStrategy {
    Optional<ParkingSpot> findSpot(
            Vehicle vehicle,
            List<ParkingSpot> availableSpots
    );
}
```

### Design principles

- Strategy pattern for spot allocation.
- Factory or polymorphism for vehicle creation.
- Separate pricing from parking allocation.
- Thread-safe spot reservation.
- Avoid one giant class managing all behavior.

### Follow-up questions

1. How do you prevent two cars taking the same spot?
    - Atomic reservation or transactional locking.
2. How do you add electric vehicle charging?
    - Introduce a compatible spot capability or a specialized spot type.
3. How do you calculate fees?
    - A pricing strategy based on vehicle type, duration, and business rules.

</details>

<details>
<summary><strong>30. Splitwise / expense-sharing design</strong></summary>

### Requirements

- Create groups.
- Add members.
- Add expenses.
- Split equally or by exact amounts/percentages.
- Track balances.
- Settle debts.

### Core classes

```text
User
Group
Expense
Split
Balance
Settlement
```

### Example

Alice pays $120 for three people:

```text
Alice: pays $120
Bob:   owes $40
Carol: owes $40
Alice: owes $0

Net result:
Bob   -> Alice: $40
Carol -> Alice: $40
```

### Java model

```java
record Expense(
        UUID id,
        UUID paidBy,
        BigDecimal amount,
        String description,
        List<ExpenseSplit> splits
) {}

record ExpenseSplit(
        UUID userId,
        BigDecimal amount
) {}
```

Use `BigDecimal` for monetary calculations rather than `double`.

### Deep dive

Validate that:

```text
Sum of splits = Total expense
```

Use a defined currency and rounding policy.

Balance calculation:

```text
Net balance =
Total paid - Total owed
```

For settlement optimization, minimize the number of transfers where practical, but explain that minimizing transactions is a separate algorithmic problem.

### Follow-up questions

1. How do you handle rounding?
    - Use a currency-aware scale and a deterministic remainder-allocation rule.
2. How do you prevent concurrent balance corruption?
    - Database transactions and appropriate locking or version checks.
3. How do you support multiple currencies?
    - Store currency explicitly and define conversion-rate and settlement rules.

</details>

<details>
<summary><strong>31. Chess move validator</strong></summary>

### Requirements

- Represent an 8×8 board.
- Represent pieces.
- Validate legal moves.
- Support check and checkmate.
- Handle turn order.

### Core design

```text
ChessGame
   |
   +-- Board
   |     |
   |     +-- Square
   |
   +-- Player
   |
   +-- Piece
         |
         +-- King
         +-- Queen
         +-- Rook
         +-- Bishop
         +-- Knight
         +-- Pawn
```

### Java example

```java
enum Color {
    WHITE,
    BLACK
}

record Position(int row, int column) {}

abstract class Piece {

    private final Color color;

    protected Piece(Color color) {
        this.color = color;
    }

    public Color color() {
        return color;
    }

    public abstract boolean canMove(
            Position from,
            Position to,
            Board board
    );
}
```

### Deep dive

Avoid putting all piece-specific movement logic inside `ChessGame`.

Use polymorphism for piece movement rules, but distinguish:
- Geometrically valid movement.
- Path obstruction.
- Captures.
- King safety.
- Special rules such as castling, en passant, and promotion.

A move that leaves the player's king in check is illegal even if the piece's movement rule is satisfied.

### Follow-up questions

1. Why use polymorphism?
    - Each piece owns its movement rules.
2. How do you prevent illegal moves exposing the king?
    - Simulate the move and check whether the king is attacked.
3. How do you test it?
    - Unit tests for each piece, board state, check, checkmate, and special moves.

</details>

<details>
<summary><strong>32. Distributed queue design</strong></summary>

### Requirements

- Producers publish messages.
- Consumers retrieve messages.
- Messages are durable.
- Support acknowledgments.
- Retry failed messages.
- Scale horizontally.
- Preserve ordering where required.

### HLD

```text
      Producers
          |
          v
      Queue API
          |
          v
     Broker Cluster
       /       \
      v         v
   Partition  Partition
      A          B
      |          |
      v          v
   Consumer   Consumer
```

### Core concepts

- Message ID.
- Partition.
- Offset or sequence.
- Acknowledgment.
- Visibility timeout or consumer lease.
- Retry count.
- Dead-letter queue.
- Retention policy.

### Deep dive

A distributed queue must handle:
- Producer retries.
- Consumer crashes.
- Duplicate delivery.
- Broker failures.
- Replication.
- Ordering.
- Backpressure.
- Rebalancing.

A consumer should acknowledge only after the required processing is durable.

Example failure:

```text
1. Consumer reads message.
2. Consumer updates database.
3. Consumer crashes before acknowledgment.
4. Message is delivered again.
```

The consumer must safely handle the duplicate.

### Follow-up questions

1. How do you prevent duplicate effects?
    - Idempotent processing and durable deduplication.
2. How do you preserve ordering?
    - Partition related messages by a common key.
3. What is backpressure?
    - A mechanism to prevent producers from overwhelming consumers or downstream resources.

</details>

# Part IV — Senior-Level System Design Expectations

<details>
<summary><strong>33. How to explain trade-offs</strong></summary>

A senior engineer should not say:

"I will use Kafka, Redis, Kubernetes, and microservices because they are scalable."

Instead, explain:

"I would use Kafka if the workflow requires durable asynchronous event distribution, independent consumers, and buffering. If the workflow is a simple synchronous operation with one consumer, a direct call may be easier to operate."

For every major technology choice, explain:

1. What problem does it solve?
2. What alternatives exist?
3. Why is it appropriate here?
4. What new failure modes does it introduce?
5. How will we monitor and operate it?

</details>

## 34. Common system design mistakes

- Starting with technology instead of requirements.
- Designing for unrealistic scale without evidence.
- Using microservices by default.
- Ignoring data ownership.
- Ignoring idempotency.
- Treating retries as a complete reliability strategy.
- Ignoring database connection limits.
- Using caching without an invalidation strategy.
- Assuming replicas are always current.
- Ignoring security and authorization.
- Forgetting observability and disaster recovery.
- Drawing boxes without explaining request and failure flows.

## 35. System design interview checklist

Before finishing an HLD, verify:

- [ ] Functional requirements are clear.
- [ ] NFRs have measurable targets.
- [ ] Traffic and storage estimates are reasonable.
- [ ] APIs and data models are defined.
- [ ] Critical request and event flows are explained.
- [ ] Database choices are justified.
- [ ] Caching and indexing are considered.
- [ ] Horizontal scaling is addressed.
- [ ] Failure scenarios are discussed.
- [ ] Consistency and idempotency are addressed.
- [ ] Security and authorization are included.
- [ ] Monitoring, logging, and tracing are included.
- [ ] Trade-offs and alternatives are explained.

## 36. Final interview mindset

For a senior backend or solution architect interview, the interviewer is evaluating more than whether you can draw a scalable architecture.

They want to see that you can:

- Translate business requirements into technical decisions.
- Identify the most important constraints.
- Design for failure, not just the happy path.
- Understand distributed systems trade-offs.
- Explain why a simpler design may be better.
- Estimate capacity and recognize bottlenecks.
- Communicate clearly and adapt when requirements change.

**Remember:** A good design is not the one with the most components. It is the simplest design that satisfies the business requirements and can evolve safely as the system grows.
