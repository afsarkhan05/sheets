# 13. Integrated Production Scenarios

<details>
<summary><strong>S1. Database transaction commits successfully, but publishing the event to Kafka fails. How do you handle it?</strong></summary>

### 1. Naive explanation

Imagine an Order Service:

1. Customer places an order.
2. Application saves the order in PostgreSQL.
3. Application publishes `OrderCreated` to Kafka.
4. Kafka is unavailable.

The database transaction succeeds, but the event is not published.

Now the order exists, but downstream services never learn about it.

This creates inconsistent system state.

### 2. Expert interview answer

I would use the **Transactional Outbox Pattern**.

Instead of trying to update the database and publish to Kafka as two independent operations, I save the business record and an event record in the same database transaction.

A separate publisher reads the outbox and publishes events to Kafka.

This ensures that either both database records are committed or neither is committed.

### 3. Deep technical understanding

Architecture:

```text
             Order Service
                  |
                  v
          Database Transaction
                  |
          +-------+-------+
          |               |
          v               v
      Orders Table    Outbox Table
          |               |
          +-------+-------+
                  |
                COMMIT
                  |
                  v
           Outbox Publisher
                  |
                  v
                Kafka
                  |
          +-------+-------+
          |               |
          v               v
     Inventory       Notification
```

Example schema:

```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMP NOT NULL
);

CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_id UUID NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMP NOT NULL,
    published_at TIMESTAMP
);
```

Spring transaction:

```java
@Transactional
public Order createOrder(CreateOrderRequest request) {

    Order order = orderRepository.save(
        new Order(request.customerId())
    );

    OutboxEvent event = new OutboxEvent(
        UUID.randomUUID(),
        order.getId(),
        "OrderCreated",
        serialize(order)
    );

    outboxRepository.save(event);

    return order;
}
```

The transaction commits both records together.

A separate publisher:
1. Finds unpublished outbox records.
2. Publishes the event.
3. Marks the record as published after successful acknowledgement.

For multiple publisher instances, use a safe claiming or locking strategy, such as `FOR UPDATE SKIP LOCKED`, or use CDC.

**Important failure case:**

Kafka may successfully receive the event, but the publisher may crash before marking the outbox record as published.

The event can be published again.

Therefore, consumers must be idempotent.

For higher throughput, CDC tools such as Debezium can capture outbox table changes and publish them to Kafka.

### 4. Simple visual example

```text
Database transaction
      |
      +-- Save Order
      |
      +-- Save Outbox Event
      |
      v
     COMMIT
      |
      v
Publisher retries until Kafka accepts event
      |
      v
Consumer processes idempotently
```

### Likely follow-up questions

**Q: Does the outbox guarantee exactly-once delivery?**

No. It provides reliable event publication with eventual delivery under the system's recovery assumptions. Duplicate publication remains possible.

**Q: How do you prevent duplicate processing?**

Use an event ID and an inbox or processed-events table with a unique constraint.

**Q: Why not use two-phase commit across PostgreSQL and Kafka?**

Distributed transactions add complexity and operational constraints. The outbox pattern is generally more practical for this integration.

**Q: What if the outbox table grows indefinitely?**

Archive or delete successfully published records according to retention requirements. Monitor backlog size and publication age.

</details>

<details>
<summary><strong>S2. Payment succeeds, but Order Service fails. How do you maintain consistency?</strong></summary>

### 1. Naive explanation

Suppose a customer pays $100.

The Payment Service successfully charges the customer.

But the Order Service fails before recording the completed order.

The customer has been charged, but the order is not completed.

This is a distributed transaction problem.

### 2. Expert interview answer

I would use the **Saga Pattern** with explicit transaction states and compensating actions.

A saga coordinates multiple local transactions across services.

If a later step fails, the workflow executes compensating operations for earlier completed steps.

For a payment workflow, compensation may mean issuing a refund or voiding an authorization, depending on the payment provider and transaction state.

### 3. Deep technical understanding

Example:

```text
Order Created
     |
     v
Reserve Inventory
     |
     v
Authorize Payment
     |
     v
Confirm Order
     |
     +---- Failure
               |
               v
        Release Inventory
               |
               v
        Void / Refund Payment
               |
               v
         Mark Failed
```

Two common Saga approaches:

**Choreography**

Services react to events.

```text
OrderCreated
     |
     v
Inventory Service
     |
InventoryReserved
     |
     v
Payment Service
     |
PaymentAuthorized
     |
     v
Order Service
```

**Orchestration**

A central workflow coordinator controls the steps.

```text
Order
  |
  v
Saga Orchestrator
  |
  +--> Inventory
  |
  +--> Payment
  |
  +--> Order Confirmation
```

For a complex payment flow, orchestration often makes the workflow and recovery state easier to understand.

Important payment distinction:

- Authorization reserves funds or establishes an authorization.
- Capture completes the charge.
- Void cancels an authorization where supported.
- Refund reverses a captured payment.

A compensation is a new business operation, not necessarily a true rollback of the original operation.

Persist saga state so that a process restart does not lose workflow progress.

### 4. Simple visual example

```text
Payment Authorized
        |
        v
Order Confirmation Fails
        |
        v
Compensation Begins
        |
        v
Payment Void / Refund
        |
        v
Workflow Reconciled
```

### Likely follow-up questions

**Q: Is Saga equivalent to a database transaction?**

No. It coordinates multiple local transactions and compensating actions. Intermediate states may be visible.

**Q: What if the refund fails?**

Keep the saga in a pending-compensation state, retry safely, alert operations, and provide a reconciliation mechanism.

**Q: How do you prevent duplicate payments?**

Use durable idempotency keys, unique constraints, and provider-supported idempotency.

**Q: When would you use 2PC instead?**

When distributed atomicity is essential, all participants support the protocol, and the operational trade-offs are acceptable. In many microservice systems, Saga is more practical.

</details>

<details>
<summary><strong>S3. A customer submits the same payment request 10 times. How do you prevent duplicate charges?</strong></summary>

### 1. Naive explanation

A customer clicks Pay several times because the page appears slow.

The backend receives multiple identical requests.

Without protection, the system may charge the customer multiple times.

We need idempotency.

### 2. Expert interview answer

I would require an idempotency key for payment creation.

The client generates a unique key for one logical payment attempt and sends it with every retry.

The server stores the key and the outcome. Repeated requests with the same key return the previously stored result rather than creating another payment.

### 3. Deep technical understanding

Example request:

```http
POST /api/v1/payments
Idempotency-Key: payment-attempt-abc123
Content-Type: application/json
```

Request body:

```json
{
  "orderId": "order-100",
  "amount": 100.00,
  "currency": "USD"
}
```

Database schema:

```sql
CREATE TABLE payment_requests (
    id UUID PRIMARY KEY,
    idempotency_key VARCHAR(150) UNIQUE NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    status VARCHAR(30) NOT NULL,
    response JSONB,
    created_at TIMESTAMP NOT NULL
);
```

Processing logic:

1. Receive the request.
2. Look up or atomically claim the idempotency key.
3. Compare the request hash.
4. If the key exists with the same request, return the existing outcome.
5. If the same key is reused with a different request, reject it.
6. Otherwise, create and process the payment.
7. Persist the result.

The unique database constraint is essential. An application-level "check then insert" without atomicity can race under concurrent requests.

Possible state model:

```text
RECEIVED
   |
   v
PROCESSING
   |
   +----> SUCCEEDED
   |
   +----> FAILED
   |
   +----> UNKNOWN / RECONCILIATION_REQUIRED
```

If the application times out after sending a payment-provider request, it must not blindly submit a second charge. It should query the provider using the original idempotency key or payment reference.

### Likely follow-up questions

**Q: What happens if two identical requests arrive simultaneously?**

Use a unique constraint or atomic insert to ensure only one request claims the key.

**Q: How long should idempotency keys be retained?**

Based on payment-provider retry windows, business requirements, and audit needs. Financial operations may require long-lived records.

**Q: What if the client generates a new key on every retry?**

The backend sees each as a new logical request. The client must reuse the key for retries of the same operation.

**Q: Does idempotency mean exactly-once execution?**

It provides effectively-once business behavior within a defined scope, using durable deduplication and recovery. It does not make every network operation execute exactly once.

</details>

<details>
<summary><strong>S4. A Kafka consumer updates the database, then crashes before committing the offset. What happens?</strong></summary>

### 1. Naive explanation

A consumer receives an event.

It updates PostgreSQL successfully.

Before committing the Kafka offset, the application crashes.

Kafka believes the message has not been completed and delivers it again.

The database update may happen twice.

### 2. Expert interview answer

This is a normal consequence of at-least-once processing.

I would design consumers to be idempotent.

Use a unique event ID and a database inbox or processed-events table to detect duplicate messages.

### 3. Deep technical understanding

Example inbox table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL
);
```

Conceptual consumer transaction:

```java
@Transactional
public void process(OrderEvent event) {

    boolean firstDelivery =
        processedEventRepository.insertIfAbsent(event.id());

    if (!firstDelivery) {
        return;
    }

    orderRepository.updateStatus(
        event.orderId(),
        event.status()
    );
}
```

The insertion and business update must happen in the same database transaction.

If the transaction fails, both operations roll back.

If it commits, a replay sees the existing event ID and skips duplicate processing.

Offset management:
- Commit offsets after successful processing.
- Use appropriate acknowledgement modes.
- Avoid committing before the database transaction succeeds.
- Understand the interaction between listener transactions and Kafka transactions.

For an external side effect, such as calling a payment provider, database deduplication alone is insufficient. Use the provider's idempotency mechanism or another durable workflow.

### 4. Simple visual example

```text
Kafka Event
    |
    v
Consumer
    |
    v
Database Transaction
    |
    +-- Insert Event ID
    |
    +-- Update Business Data
    |
    v
COMMIT
    |
    v
Commit Kafka Offset
```

If the process crashes before offset commit, replay is harmless because the event ID is already recorded.

### Likely follow-up questions

**Q: What if the consumer crashes before the database transaction commits?**

The transaction rolls back, and the event can be processed again.

**Q: What if the database commits but the offset commit fails?**

The event is replayed and deduplicated through the inbox.

**Q: What is the difference between at-least-once and at-most-once?**

At-least-once may produce duplicates but avoids silently losing acknowledged processing under its assumptions. At-most-once may lose messages but avoids redelivery.

**Q: Does Kafka exactly-once semantics solve database duplication?**

Kafka transactions can provide exactly-once processing within Kafka's transactional boundary. They do not automatically make an external database transaction atomic with Kafka.

</details>

<details>
<summary><strong>S5. Redis cache expires and 1,000 requests arrive simultaneously. How do you prevent a cache stampede?</strong></summary>

### 1. Naive explanation

Suppose a frequently accessed product is cached in Redis.

The cache entry expires.

One thousand requests arrive at the same time.

All requests miss the cache and query PostgreSQL.

The database becomes overloaded.

This is a cache stampede.

### 2. Expert interview answer

I would combine:
- Cache-aside.
- Per-key request coalescing or distributed locking.
- TTL jitter.
- Stale-while-revalidate where appropriate.
- Rate limiting or controlled database fallback.

### 3. Deep technical understanding

Normal cache-aside:

```text
Request
   |
   v
Redis GET
   |
   +---- Hit ----> Return
   |
   +---- Miss
          |
          v
       Database
          |
          v
       Redis SET
          |
          v
        Return
```

With request coalescing:

```text
1,000 Requests
      |
      v
 Redis Cache Miss
      |
      v
 One Request Acquires Lock
      |
      v
 Query Database
      |
      v
 Populate Redis
      |
      v
 Other Requests Read Cache
```

A distributed lock may be implemented with an atomic Redis operation such as `SET key value NX PX`.

The lock should:
- Have a bounded expiry.
- Use a unique ownership token.
- Be released only by its owner.
- Avoid allowing an expired lock holder to overwrite newer results.

For many applications, a local in-process single-flight mechanism is enough within one instance, but it does not coordinate multiple application pods.

**TTL jitter**

Instead of expiring every entry at exactly 300 seconds, vary the TTL:

```java
Duration ttl = Duration.ofSeconds(
    300 + ThreadLocalRandom.current().nextInt(0, 60)
);
```

**Stale-while-revalidate**

Return an older value while one process refreshes it, if the business permits stale data.

### Likely follow-up questions

**Q: What if Redis is unavailable?**

Use controlled fallback, bounded database concurrency, circuit breakers, and load shedding. Do not allow unlimited requests to hit the database.

**Q: Is distributed locking always necessary?**

No. Use it when cross-instance coordination is needed and the additional complexity is justified.

**Q: What is cache penetration?**

Repeated requests for keys that do not exist in the database. Mitigate with short-lived negative caching, input validation, or Bloom filters for suitable workloads.

**Q: What is cache avalanche?**

Many keys expire or become unavailable around the same time, causing a large surge of database traffic.

</details>

<details>
<summary><strong>S6. Application traffic suddenly increases by 10x. How do you handle it?</strong></summary>

### 1. Naive explanation

If traffic increases ten times, adding more pods may not solve the problem.

The database, connection pools, Kafka consumers, external APIs, or thread pools may become bottlenecks.

We need to understand where capacity is exhausted.

### 2. Expert interview answer

I would approach this in layers:

1. Measure incoming traffic and saturation.
2. Identify the bottleneck.
3. Scale stateless services horizontally.
4. Optimize database and cache usage.
5. Use asynchronous processing for noncritical work.
6. Apply rate limiting and load shedding.
7. Protect downstream dependencies.
8. Validate capacity with load testing.

### 3. Deep technical understanding

Architecture:

```text
Users
  |
  v
Load Balancer
  |
  v
Spring Boot Pods
  |
  +---- Redis
  |
  +---- PostgreSQL
  |
  +---- Kafka
            |
            v
       Consumer Pods
```

Potential bottlenecks:

| Component | Possible issue | Mitigation |
|---|---|---|
| Spring Boot | CPU or thread saturation | Scale, profile, bound concurrency |
| PostgreSQL | Connection exhaustion | Pool sizing, query optimization |
| Redis | Hot keys or capacity | Analyze distribution, scale appropriately |
| Kafka | Consumer lag | Increase partitions where appropriate, scale consumers |
| External API | Rate limits | Backoff, bulkheads, caching |
| Kubernetes | Insufficient capacity | Resource requests, limits, autoscaling |

**Important connection-pool calculation**

Suppose:
- 20 pods.
- Maximum 30 database connections per pod.

Potential connections:

\[
20 \times 30 = 600
\]

If PostgreSQL supports only 300 connections for the application workload, the design is unsafe.

The pool budget must account for all application instances and other database users.

**Load shedding**

If the system is overloaded:
- Reject noncritical requests.
- Prioritize critical business operations.
- Apply per-client quotas.
- Limit expensive queries.
- Protect payment and order paths.

### Likely follow-up questions

**Q: Should we always increase pod count?**

No. First identify whether the bottleneck is application CPU, database, network, or downstream dependencies.

**Q: What is backpressure?**

A mechanism that prevents upstream producers from overwhelming downstream consumers.

**Q: How do you scale Kafka consumers?**

Consumers in a group can process partitions in parallel. Effective parallelism is limited by partition count.

**Q: What if database capacity cannot scale quickly?**

Optimize queries, reduce unnecessary database calls, cache suitable reads, queue asynchronous work, and control incoming load.

</details>

<details>
<summary><strong>S7. A Kubernetes node fails while processing business transactions. What happens?</strong></summary>

### 1. Naive explanation

A Kubernetes node runs several application pods.

If the node fails, the pods running there become unavailable.

Kubernetes can schedule replacement pods on healthy nodes, assuming capacity and scheduling constraints allow it.

However, Kubernetes does not automatically guarantee that an interrupted business transaction is completed exactly once.

### 2. Expert interview answer

I design applications to tolerate pod and node failures using:

- Multiple replicas.
- Appropriate pod distribution.
- Readiness, liveness, and startup probes.
- Graceful shutdown.
- Durable external state.
- Idempotent request processing.
- Message redelivery handling.
- Persistent storage where required.
- Multi-zone deployment where availability requirements justify it.

### 3. Deep technical understanding

```text
Kubernetes Cluster
  |
  +---- Node A
  |       +-- Order Pod
  |       +-- Payment Pod
  |
  +---- Node B
  |       +-- Order Pod
  |       +-- Notification Pod
  |
  +---- Node C
          +-- Payment Pod
          +-- Notification Pod
```

If Node A fails:
- Its pods become unavailable.
- Kubernetes detects the node condition.
- Replacement pods may be scheduled elsewhere.
- Services route traffic to healthy ready endpoints.

Important probes:

| Probe | Purpose |
|---|---|
| Startup | Allows slow initialization before other probes |
| Readiness | Determines whether a pod should receive traffic |
| Liveness | Determines whether a container should be restarted |

Graceful shutdown:
- Stop accepting new work.
- Mark the pod unready.
- Allow in-flight requests to finish within the termination grace period.
- Stop consumers safely.
- Avoid committing offsets before processing succeeds.

For Kafka consumers, ensure interrupted work can be safely replayed.

For databases, keep business state durable outside the container.

### Likely follow-up questions

**Q: Does Kubernetes restart a failed database transaction?**

No. The application and database transaction semantics determine whether the transaction commits or rolls back.

**Q: How do you avoid duplicate processing after pod failure?**

Use idempotency keys and durable event processing records.

**Q: Is three replicas enough for high availability?**

Not necessarily. Placement across nodes and availability zones, dependencies, capacity, and failure domains matter.

**Q: What is the difference between readiness and liveness?**

Readiness controls traffic eligibility. Liveness controls whether the container should be restarted.

</details>

<details>
<summary><strong>S8. A downstream service becomes slow. How do you prevent cascading failures?</strong></summary>

### 1. Naive explanation

Imagine Order Service calls Inventory Service.

Inventory Service becomes slow.

Order requests start waiting.

Threads and connections are consumed.

Soon Order Service becomes slow too.

Other services may then fail.

This is a cascading failure.

### 2. Expert interview answer

I use resilience patterns:

- Connection and request timeouts.
- Circuit breakers.
- Bulkheads.
- Bounded retries.
- Exponential backoff with jitter.
- Rate limiting.
- Fallbacks where semantically valid.
- Asynchronous communication where appropriate.

### 3. Deep technical understanding

**Circuit breaker states**

```text
CLOSED
  |
  | Failure threshold reached
  v
OPEN
  |
  | Wait duration expires
  v
HALF_OPEN
  |
  +---- Success ----> CLOSED
  |
  +---- Failure ----> OPEN
```

**Bulkhead**

Separate resources for different dependencies so one slow dependency cannot consume all application capacity.

**Timeout**

Always set reasonable timeouts. A retry should not continue beyond the overall request deadline.

**Retry**

Use bounded exponential backoff with jitter.

Example delays might be approximately:

```text
Attempt 1: 100 ms
Attempt 2: 200 ms
Attempt 3: 400 ms
```

Add randomness to avoid synchronized retry storms.

**Fallback**

A fallback must preserve business meaning.

For example:
- Product catalog: cached data may be acceptable.
- Payment: do not report success just because the payment provider is unavailable.
- Inventory: do not invent stock availability.

### Likely follow-up questions

**Q: Should every exception trigger a retry?**

No. Retry transient failures, not validation errors or permanent business failures.

**Q: What is a retry storm?**

Many clients retry simultaneously, increasing load on an already unhealthy dependency.

**Q: What is the difference between a timeout and a circuit breaker?**

A timeout limits how long one operation waits. A circuit breaker prevents repeated calls to a dependency that is likely unhealthy.

**Q: Can a circuit breaker guarantee availability?**

No. It limits the impact of failures and helps preserve capacity, but it cannot make an unavailable dependency healthy.

</details>

<details>
<summary><strong>S9. Production reports high CPU, latency, and Kafka consumer lag. How do you troubleshoot?</strong></summary>

### 1. Naive explanation

Three symptoms appear:

- CPU is high.
- API responses are slow.
- Kafka consumers are falling behind.

We need to determine whether they have a common cause or are separate problems.

### 2. Expert interview answer

I follow evidence-based incident diagnosis:

1. Establish the time of onset.
2. Check recent deployments and configuration changes.
3. Identify affected services and traffic patterns.
4. Inspect CPU, memory, GC, threads, and connection pools.
5. Check database and Kafka metrics.
6. Trace slow requests.
7. Mitigate customer impact.
8. Identify root cause.
9. Validate recovery.

### 3. Deep technical understanding

Useful metrics:

| Layer | Metrics |
|---|---|
| JVM | Heap, GC pause, allocation rate, thread count |
| CPU | Usage, throttling, hot methods |
| Database | Query latency, locks, active connections |
| Kafka | Consumer lag, throughput, rebalances |
| API | P50/P95/P99 latency, error rate |
| Kubernetes | Restarts, throttling, memory pressure |

Useful JVM tools:

```bash
jcmd <pid> GC.heap_info
jcmd <pid> Thread.print
jcmd <pid> JFR.start duration=60s filename=recording.jfr
```

Other tools:
- `jstack`: thread dump.
- `jmap`: heap dump and memory analysis, subject to JVM/version and operational considerations.
- JFR: CPU, allocation, lock, and runtime profiling.
- GC logs: garbage-collection behavior.

Potential root causes:

**High CPU**
- Infinite loop.
- Expensive serialization.
- Excessive JSON transformations.
- Busy waiting.
- High allocation rate.
- Contention.

**High latency**
- Slow SQL.
- Thread-pool saturation.
- External dependency latency.
- GC pauses.
- Connection-pool exhaustion.

**Kafka lag**
- Slow consumer processing.
- Downstream database bottleneck.
- Too few partitions for desired parallelism.
- Consumer rebalance loops.
- Large batches or expensive processing.

Do not assume increasing consumer count will help if the database is the bottleneck.

### Likely follow-up questions

**Q: How do you identify a memory leak?**

Inspect heap growth, heap dumps, GC behavior, retained objects, and GC roots. Look for unexpectedly retained collections, static references, listeners, and ThreadLocal values.

**Q: How do you distinguish CPU saturation from GC overhead?**

Use JFR, GC logs, CPU profiles, and allocation metrics.

**Q: How do you investigate Kafka lag?**

Compare incoming and outgoing rates, inspect consumer processing latency, rebalances, partition assignment, and downstream dependencies.

</details>

<details>
<summary><strong>S10. A RAG application gives unsupported answers even though the correct document exists. How do you troubleshoot?</strong></summary>

### 1. Naive explanation

The document exists, but the application does not necessarily retrieve the correct part of it.

The problem could be:
- Document extraction.
- Chunking.
- Embedding.
- Retrieval.
- Ranking.
- Prompt construction.
- Generation.

We should investigate each stage rather than immediately changing the LLM.

### 2. Expert interview answer

I trace one problematic question end to end.

1. Confirm the document was ingested successfully.
2. Verify extracted text.
3. Inspect chunk boundaries and metadata.
4. Confirm embedding model and dimensions.
5. Inspect retrieved top-K results.
6. Evaluate retrieval relevance.
7. Inspect reranking.
8. Review prompt and context assembly.
9. Check output citations and grounding.
10. Add the case to the evaluation dataset.

### 3. Deep technical understanding

```text
Source Document
      |
      v
Extraction
      |
      v
Chunking
      |
      v
Embedding
      |
      v
Vector Index
      |
      v
Query Embedding
      |
      v
Retrieval
      |
      v
Reranking
      |
      v
Prompt Construction
      |
      v
LLM Generation
      |
      v
Answer Validation
```

Troubleshooting examples:

| Failure | Investigation |
|---|---|
| Document not searchable | Ingestion status, parsing errors |
| Correct document absent from top-K | Chunking, embedding, retrieval |
| Correct chunk ranked too low | Hybrid search, reranker |
| Context missing important text | Token truncation, context assembly |
| Correct evidence but wrong answer | Prompt, model behavior, validation |
| Wrong source citation | Chunk-to-source mapping |
| Old policy returned | Versioning and metadata filters |

A critical security point: retrieval filters must enforce the user's access rights before the retrieved content is passed to the LLM.

### 4. Simple visual example

```text
Correct document exists
          |
          v
Was it extracted correctly?
          |
          v
Was it chunked correctly?
          |
          v
Was it retrieved?
          |
          v
Was it ranked correctly?
          |
          v
Was it included in prompt?
          |
          v
Did the model use it correctly?
```

### Likely follow-up questions

**Q: Would you immediately change the embedding model?**

No. First identify where the failure occurs. A parsing or metadata issue cannot be solved by changing the embedding model.

**Q: How do you know whether retrieval or generation is responsible?**

Inspect retrieved evidence independently. If the correct evidence is missing, investigate retrieval. If it is present but the answer is unsupported, investigate context assembly and generation.

**Q: How do you prevent the same issue from recurring?**

Add the example to a golden evaluation dataset and run regression tests whenever ingestion, chunking, embeddings, prompts, or models change.

</details>

# Cross-Scenario Interview Reference

## Patterns you should recognize immediately

| Problem | Pattern / technique |
|---|---|
| Database commit succeeds, Kafka publish fails | Transactional Outbox |
| Multiple services need coordinated business completion | Saga |
| Duplicate payment requests | Idempotency key |
| Kafka message replay | Inbox / idempotent consumer |
| Cache expiry creates database overload | Stampede protection |
| Sudden traffic surge | Autoscaling, backpressure, load shedding |
| Kubernetes node failure | Replicas, graceful shutdown, durable state |
| Slow downstream service | Timeout, circuit breaker, bulkhead |
| High CPU and Kafka lag | Observability and bottleneck analysis |
| RAG gives unsupported answers | End-to-end retrieval and generation evaluation |

## Common interview traps

1. **Claiming exactly-once delivery everywhere:** Distinguish Kafka guarantees, database transactions, and external side effects.
2. **Retrying every failure:** Retries must be bounded, selective, and safe.
3. **Scaling without capacity analysis:** Pod count, thread pools, database connections, and downstream limits are connected.
4. **Treating compensation as rollback:** A refund is a new business operation, not erasure of the original payment.
5. **Using Redis as the only durable record:** Cache data should not replace authoritative business state unless explicitly designed as a durable store.
6. **Assuming Kubernetes guarantees transaction recovery:** Application-level durability and idempotency remain essential.
7. **Returning fake success during outages:** Preserve accurate business state, especially for payments and inventory.
8. **Using more Kafka consumers than partitions:** Additional consumers in the same group do not create additional partition-level parallelism.
9. **Treating RAG as hallucination-free:** Retrieval, grounding, citations, and abstention reduce risk but do not guarantee correctness.
10. **Skipping observability:** Without metrics, logs, traces, and runtime diagnostics, production troubleshooting becomes guesswork.

# How to Answer Any Production Scenario

Use this seven-step structure:

1. **Clarify the problem:** Identify the business failure and impact.
2. **Explain the root cause:** Describe the underlying technical mechanism.
3. **Propose the architecture or pattern:** Explain why it fits.
4. **Show the implementation:** Include database, Java, Spring Boot, Kafka, or Kubernetes details.
5. **Discuss failure cases:** Explain retries, duplicates, timeouts, recovery, and consistency.
6. **Explain observability:** Identify metrics, logs, traces, and alerts.
7. **Explain trade-offs:** Discuss complexity, latency, cost, and operational implications.

A senior engineer should explain how to implement the fix. An architect should additionally explain why the approach is appropriate across the entire system.
