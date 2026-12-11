# 05 — Kafka & Distributed Systems

**Filename:** `05-kafka-distributed-systems.md`  
**Preparation level:** Senior Java Backend Engineer / Solution Architect

---

<details>
<summary><strong>1. What is Apache Kafka, and why do we use it?</strong></summary>

### 1. Naive explanation

Imagine an online shopping application.

When a customer places an order, several things must happen:

- Save the order.
- Process payment.
- Update inventory.
- Send an email.
- Notify analytics.

One approach is to make the Order Service call every other service synchronously. This creates tight coupling.

Kafka provides a communication channel where one service publishes an event and other services consume it independently.

The Order Service publishes:

`OrderCreated`

Payment, Inventory, Notification, and Analytics services can independently consume that event.

### 2. Interview-ready answer

Apache Kafka is a distributed event-streaming platform used for asynchronous communication, event-driven architectures, real-time data processing, and durable message storage.

Its main capabilities include:

- High-throughput message publishing and consumption.
- Persistent, replicated event storage.
- Partition-based parallel processing.
- Consumer groups for horizontal scaling.
- Configurable message retention.
- Replay of previously published events.

Kafka differs from a traditional message queue because consumers generally manage their own offsets and can replay retained events.

### 3. Technical deep dive

Core Kafka components:

| Component | Responsibility |
|---|---|
| Producer | Publishes records |
| Broker | Stores and serves records |
| Topic | Logical event stream |
| Partition | Ordered, append-only log |
| Offset | Position of a record in a partition |
| Consumer | Reads records |
| Consumer group | Coordinates parallel consumption |
| Replication | Protects against broker failures |
| Controller | Manages cluster metadata and coordination |

A topic can contain multiple partitions.

Each partition is an ordered log. Kafka guarantees ordering within a partition, not across an entire multi-partition topic.

### 4. Visual example

```text
             Order Service
                   |
             OrderCreated
                   |
                Kafka
                   |
       +-----------+-----------+
       |           |           |
    Payment     Inventory   Notification
     Service     Service      Service
```

**Follow-up questions**

1. Is Kafka a queue or a log?
    - It is fundamentally a distributed append-only log. Consumer groups provide queue-like competing-consumer behavior.
2. Can multiple applications consume the same event?
    - Yes. Separate consumer groups independently maintain offsets.
3. Can Kafka retain messages after consumption?
    - Yes. Retention is controlled by time, size, or compaction policies, not simply by whether a consumer has read the message.

</details>

<details>
<summary><strong>2. What are Kafka topics, partitions, offsets, and consumer groups?</strong></summary>

### 1. Naive explanation

Think of a topic as a book, partitions as separate chapters, and offsets as page numbers.

Consumers read pages from a partition and remember where they stopped.

A consumer group allows multiple consumers to share the work.

### 2. Interview-ready answer

A topic is a logical category of records. A topic is divided into partitions to support parallelism and scalability.

Each record receives an offset within its partition.

Consumers belonging to the same consumer group divide partition ownership among themselves. A partition is assigned to at most one active consumer within a group at a time.

Different consumer groups can independently read the same topic.

### 3. Technical deep dive

Example:

```text
Topic: orders

Partition 0: 0, 1, 2, 3, 4
Partition 1: 0, 1, 2, 3, 4
Partition 2: 0, 1, 2, 3, 4
```

Consumer group A:

```text
Consumer 1 -> Partition 0
Consumer 2 -> Partition 1
Consumer 3 -> Partition 2
```

Consumer group B can independently consume all three partitions.

Important distinction:

- Offset is partition-specific.
- Consumer offsets are tracked per consumer group.
- Adding consumers does not automatically increase partition count.
- A consumer can own multiple partitions.
- Extra consumers beyond the available partition count will generally remain idle for that topic.

### 4. Visual example: 20 consumers and 8 partitions

```text
8 partitions
    |
    +-- Consumer 1
    +-- Consumer 2
    +-- Consumer 3
    +-- Consumer 4
    +-- Consumer 5
    +-- Consumer 6
    +-- Consumer 7
    +-- Consumer 8

Remaining 12 consumers: idle for this topic
```

**Answer:** At most 8 consumers can actively own partitions in that consumer group for this topic.

**Follow-up questions**

1. Can one consumer process multiple partitions?
    - Yes.
2. Can two consumers in the same group process the same partition simultaneously?
    - Not under normal group assignment; partition ownership is exclusive within the group.
3. How do you increase parallelism?
    - Increase partition count when appropriate and scale consumers, considering ordering and key distribution.

</details>

<details>
<summary><strong>3. How does Kafka guarantee message ordering?</strong></summary>

### 1. Naive explanation

Imagine processing payments for customer A.

Payment 1 must happen before Payment 2. If the messages are distributed randomly across partitions, different consumers could process them concurrently and in the wrong order.

We need to send messages for the same customer to the same partition.

### 2. Interview-ready answer

Kafka guarantees ordering within an individual partition.

To preserve ordering for a business entity, publish records using a stable key, such as `customerId`, `accountId`, or `orderId`.

Kafka's keyed partitioning strategy maps records with the same key to the same partition, preserving their partition order.

Kafka does not guarantee ordering across partitions.

### 3. Technical deep dive

Example:

```java
kafkaTemplate.send(
    "payments",
    accountId,
    paymentEvent
);
```

If the same account ID consistently maps to the same partition, its records are ordered in that partition.

However, ordering can still be affected by:

- Multiple producers publishing concurrently.
- Producer retry configuration and in-flight requests.
- Consumer-side asynchronous processing.
- Partition reassignment.
- Changing the partition count.

A particularly important issue: increasing partition count can change the partition selected for a given key under the default hash-based partitioning strategy.

Consequently, historical events for a key may reside in one partition while new events go to another.

### 4. Visual example

```text
payments topic

Partition 0:
  Account A - Payment 1
  Account A - Payment 2
  Account A - Payment 3

Partition 1:
  Account B - Payment 1
  Account B - Payment 2
```

**Follow-up questions**

1. What if we increase partitions?
    - Key-to-partition mapping can change. Plan partition expansion carefully when strict per-key ordering matters.
2. Can multiple consumers process one partition concurrently?
    - Not as independent group members. A consumer can still introduce out-of-order completion if it processes records asynchronously.
3. How do you preserve ordering in the application?
    - Use stable keys, sequential processing per key or partition, and avoid uncontrolled asynchronous completion.

</details>

<details>
<summary><strong>4. What is the difference between at-most-once, at-least-once, and exactly-once delivery?</strong></summary>

### 1. Naive explanation

Suppose Kafka delivers a payment event.

- At-most-once: We might lose the event, but we do not intentionally process it again.
- At-least-once: We retry until processing succeeds, but duplicates may occur.
- Exactly-once: The desired outcome is that processing has one effective result, even when failures and retries happen.

### 2. Interview-ready answer

These terms describe delivery and processing guarantees.

| Guarantee | Behavior | Risk |
|---|---|---|
| At-most-once | Record processed zero or one time | Message loss |
| At-least-once | Record processed one or more times | Duplicate processing |
| Exactly-once | One effective outcome within a defined transactional boundary | Requires careful scope and design |

Most business applications use at-least-once delivery combined with idempotent processing.

### 3. Technical deep dive

**At-most-once**

The consumer commits its offset before processing.

If the application crashes after committing but before completing the business operation, the message may be skipped.

**At-least-once**

The consumer processes the record and commits the offset after successful processing.

If it crashes after the business operation but before committing the offset, Kafka can redeliver the record.

**Exactly-once**

Kafka supports transactional processing and idempotent producers. Kafka Streams can use transactions to coordinate input offsets and output records.

However, Kafka's exactly-once guarantees do not automatically cover an external database, payment gateway, or arbitrary HTTP service.

For external side effects, use durable idempotency and transaction coordination patterns.

### 4. Visual example

```text
At-least-once:

Kafka -> Consumer -> Database update
             |
          Crash before offset commit
             |
Kafka redelivers
             |
       Database update again
```

A unique business event ID or idempotency key can prevent the second update from creating a duplicate business effect.

**Follow-up questions**

1. Is Kafka exactly-once by default?
    - No. Producer idempotence, transactions, consumer configuration, and processing boundaries matter.
2. Does exactly-once eliminate the need for idempotent consumers?
    - No. Idempotency remains important, especially for external side effects and failure recovery.
3. Which guarantee is most common in business systems?
    - At-least-once delivery with idempotent consumers.

</details>

<details>
<summary><strong>5. How do you ensure zero message loss in Kafka?</strong></summary>

### 1. Naive explanation

Imagine a producer sends an order event.

We need to ensure Kafka has safely stored the event before the producer considers the operation successful.

We also need to ensure consumers do not permanently skip events.

### 2. Interview-ready answer

I would use a combination of producer reliability, broker replication, and consumer offset management.

Producer:
- Configure `acks=all`.
- Enable idempotence.
- Use appropriate retry and delivery timeout settings.

Broker:
- Use replication factor greater than one.
- Configure an appropriate `min.insync.replicas`.
- Monitor under-replicated partitions.

Consumer:
- Disable automatic offset commits when business processing requires explicit control.
- Commit offsets only after successful processing.
- Make processing idempotent to handle redelivery.

Business workflow:
- Use transactional outbox when a database update and event publication must remain consistent.
- Monitor producer errors, consumer lag, and replication health.

### 3. Technical deep dive

Important producer settings:

```properties
acks=all
enable.idempotence=true
retries=2147483647
delivery.timeout.ms=120000
```

Example broker/topic configuration:

```properties
replication.factor=3
min.insync.replicas=2
```

With `acks=all`, the leader waits for acknowledgment from the required in-sync replicas according to the configured replication conditions.

If the number of in-sync replicas falls below `min.insync.replicas`, writes requiring that acknowledgment level can fail rather than silently accepting weaker durability.

Important caveat: `acks=all` does not mean every configured replica must always acknowledge. It means the current in-sync replica set participates, subject to the minimum ISR configuration.

For consumers:

```properties
enable.auto.commit=false
```

Commit only after the processing operation has succeeded.

### 4. Visual example

```text
Producer
   |
 acks=all
   |
Kafka Leader
   |
   +---- Follower 1
   |
   +---- Follower 2
   |
Consumer
   |
Process successfully
   |
Commit offset
```

**Follow-up questions**

1. What is ISR?
    - In-Sync Replicas: replicas sufficiently caught up with the leader to be considered eligible for acknowledgment and leadership decisions.
2. What happens if ISR falls below `min.insync.replicas`?
    - Writes requiring that condition fail, protecting durability at the cost of availability.
3. Does Kafka replication prevent all data loss?
    - No. Incorrect configuration, correlated failures, operational mistakes, and external-system failures still matter.

</details>

<details>
<summary><strong>6. What is an idempotent producer?</strong></summary>

### 1. Naive explanation

Suppose a producer sends an event but does not receive the acknowledgment because of a network failure.

It retries. Without protection, the broker might store the same logical send twice.

Idempotent production helps prevent duplicate writes caused by producer retries.

### 2. Interview-ready answer

An idempotent Kafka producer prevents duplicate records caused by retries within the producer's supported protocol and session semantics.

It uses producer identity and sequence numbers to identify duplicate batches.

Enable it using:

```properties
enable.idempotence=true
```

### 3. Technical deep dive

Kafka assigns a producer ID (PID) and tracks sequence numbers per producer and partition.

When a producer retries a batch, Kafka can recognize that it has already accepted the sequence and avoid appending it again.

This protects against certain duplicate writes caused by retries.

It does not prevent the application from intentionally sending the same business event twice in separate operations.

For that, use a business-level event ID and consumer idempotency.

### 4. Visual example

```text
Producer sends event
       |
Broker stores it
       |
ACK lost in network
       |
Producer retries
       |
Kafka recognizes sequence
       |
No duplicate append
```

**Follow-up questions**

1. Does idempotent production prevent duplicate payments?
    - No. It is not a substitute for business-level idempotency.
2. Does it work with retries?
    - Yes, within Kafka's producer protocol guarantees.
3. What if the application restarts and sends the same business event again?
    - Use a stable event ID and consumer-side deduplication.

</details>

<details>
<summary><strong>7. What happens if a Kafka consumer crashes after processing a message but before committing the offset?</strong></summary>

### 1. Naive explanation

The consumer reads an event, updates the database, and then crashes before telling Kafka that the event is complete.

Kafka assumes the event may not have been processed and sends it again after reassignment or restart.

### 2. Interview-ready answer

This is a classic at-least-once processing scenario.

The record may be delivered again because the offset was not committed.

The solution is to make the consumer idempotent.

For example, store the event ID in a database table with a unique constraint in the same transaction as the business update.

### 3. Technical deep dive

Example inbox table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL
);
```

Processing logic:

```java
@Transactional
public void process(PaymentEvent event) {

    if (processedEventRepository.existsById(event.eventId())) {
        return;
    }

    paymentService.apply(event);

    processedEventRepository.save(
        new ProcessedEvent(event.eventId())
    );
}
```

This simplified example illustrates the idea, but the existence check alone is not race-safe under concurrent processing. A stronger implementation uses a unique constraint and handles duplicate-key conflicts within the same transaction as the business update.

The database update and deduplication record must commit atomically.

### 4. Visual example

```text
Kafka event
    |
Consumer
    |
Database transaction
    |
    +-- Check event ID
    +-- Update payment
    +-- Insert processed event ID
    |
Commit DB transaction
    |
Commit Kafka offset
```

If the consumer crashes before the offset commit, redelivery happens. The database recognizes the event ID and prevents a second business effect.

**Follow-up questions**

1. Why not commit the offset before processing?
    - That risks losing business work if processing subsequently fails.
2. What if the database update succeeds but the deduplication insert fails?
    - Put both operations in the same database transaction so both commit or roll back.
3. Is checking a Boolean flag enough?
    - Not necessarily. Use a durable unique constraint and atomic transaction.

</details>

<details>
<summary><strong>8. What is a Kafka rebalance?</strong></summary>

### 1. Naive explanation

Suppose three consumers share six partitions.

One consumer crashes. Kafka must redistribute its partitions among the remaining consumers.

That redistribution is called a rebalance.

### 2. Interview-ready answer

A rebalance occurs when Kafka changes partition ownership within a consumer group.

Common triggers include:

- Consumer joining or leaving.
- Consumer failure or timeout.
- Subscription changes.
- Partition count changes.
- Group membership or assignment changes.

During some rebalances, partition processing can pause, affecting throughput and latency.

### 3. Technical deep dive

Important concepts:

- Group coordinator: manages consumer group membership and coordination.
- Heartbeats: help detect consumer liveness.
- Session timeout: determines when a member is considered unavailable.
- `max.poll.interval.ms`: maximum allowed interval between consumer poll calls before the member is considered unresponsive.
- Assignment strategies: determine partition distribution.

Modern Kafka clients support cooperative rebalancing strategies, which can reduce unnecessary partition revocation.

Static membership can also reduce rebalances caused by transient restarts when configured appropriately.

### 4. Visual example

```text
Before:
Consumer 1 -> P0, P1
Consumer 2 -> P2, P3
Consumer 3 -> P4, P5

Consumer 2 crashes

After rebalance:
Consumer 1 -> P0, P1, P2
Consumer 3 -> P3, P4, P5
```

**Follow-up questions**

1. How can frequent rebalances be reduced?
    - Tune polling and heartbeat settings, use cooperative assignment, avoid unnecessary restarts, and investigate slow processing.
2. What is the danger of increasing `max.poll.interval.ms` blindly?
    - It can delay detection of genuinely stuck consumers.
3. What is static membership?
    - It allows a consumer to retain a stable identity across restarts, reducing unnecessary group churn.

</details>

<details>
<summary><strong>9. How do you handle retries and exponential backoff?</strong></summary>

### 1. Naive explanation

Suppose a downstream service is temporarily unavailable.

Retrying immediately 100 times creates more load and can make the outage worse.

Instead, wait progressively longer between attempts.

### 2. Interview-ready answer

Exponential backoff increases the delay between retries, typically multiplying the previous delay by a factor such as two.

A practical retry policy should include:

- Maximum attempts.
- Maximum elapsed time.
- Exponential delay.
- Random jitter.
- Error classification.
- Dead-letter handling for exhausted retries.

Do not retry permanent failures such as invalid payloads.

### 3. Technical deep dive

Example delays:

```text
Attempt 1: 1 second
Attempt 2: 2 seconds
Attempt 3: 4 seconds
Attempt 4: 8 seconds
```

A general formula:

\[
delay = \min(maxDelay,\ baseDelay \times 2^{attempt})
\]

Add jitter to avoid many clients retrying simultaneously.

In Kafka, retry strategies can include:

- Retry topics with increasing delays.
- Dead-letter topics.
- Controlled consumer retries.
- Framework-level error handlers.

Avoid sleeping for long periods inside a consumer thread. It can block partition processing and cause polling or liveness problems.

### 4. Visual example

```text
Original Topic
     |
Consumer
     |
Transient failure
     |
Retry Topic (1 sec)
     |
Failure
     |
Retry Topic (2 sec)
     |
Failure
     |
Retry Topic (4 sec)
     |
Failure
     |
Dead Letter Topic
```

**Follow-up questions**

1. What is jitter?
    - Random variation added to retry delays to spread retry traffic.
2. Should every exception be retried?
    - No. Retry transient errors; route permanent errors to a failure-handling path.
3. What is a DLQ?
    - A dead-letter queue or topic stores messages that cannot be processed through the normal retry policy.

</details>

<details>
<summary><strong>10. What is a Dead Letter Queue (DLQ)?</strong></summary>

### 1. Naive explanation

Imagine an event contains invalid data and fails every time.

If the consumer keeps retrying it, other messages may be delayed.

A DLQ is a separate destination where failed messages are stored for investigation.

### 2. Interview-ready answer

A dead-letter topic stores records that cannot be successfully processed after the configured retry policy.

It helps isolate poison messages, preserve operational visibility, and allow controlled replay after remediation.

A DLQ record should include:

- Original payload.
- Original topic and partition.
- Original offset.
- Failure reason.
- Exception metadata.
- Timestamp and correlation information.

### 3. Technical deep dive

A DLQ is not a replacement for fixing the root cause.

Operations should include:

1. Alert on DLQ growth.
2. Classify failures.
3. Correct the underlying issue.
4. Validate the message.
5. Replay safely.
6. Preserve idempotency.

Be careful when replaying messages into the original topic: doing so may affect ordering and can create duplicate business effects.

### 4. Visual example

```text
Kafka Topic
    |
Consumer
    |
Processing failure
    |
Retry policy exhausted
    |
Dead Letter Topic
    |
Operations investigation
    |
Correct and replay
```

**Follow-up questions**

1. Should DLQ messages be deleted immediately?
    - No. Retain them according to operational and compliance requirements.
2. Can DLQ messages be replayed?
    - Yes, after remediation and with duplicate-safe processing.
3. What is a poison message?
    - A message that repeatedly fails processing, often because of malformed or unsupported data.

</details>

<details>
<summary><strong>11. How do you handle a database transaction successfully committing while Kafka publishing fails?</strong></summary>

### 1. Naive explanation

Imagine an order service:

1. Save order in PostgreSQL.
2. Publish `OrderCreated` to Kafka.

The database commit succeeds, but Kafka is unavailable.

Now the order exists, but other services never hear about it.

We need to ensure the database change and event publication do not become inconsistent.

### 2. Interview-ready answer

I would use the Transactional Outbox pattern.

The application writes both the business record and an event record into the same database transaction.

A separate publisher reads the outbox and publishes events to Kafka.

After successful publication, the outbox record is marked as published or otherwise tracked.

This avoids the dual-write problem between the database and Kafka.

### 3. Technical deep dive

Example tables:

```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    status VARCHAR(30) NOT NULL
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

Application transaction:

```java
@Transactional
public void createOrder(Order order) {

    orderRepository.save(order);

    OutboxEvent event = OutboxEvent.orderCreated(order);

    outboxRepository.save(event);
}
```

A background publisher:

1. Finds unpublished events.
2. Publishes them to Kafka.
3. Marks them as published after broker acknowledgment.

For multiple publisher instances, use safe claiming or locking, such as PostgreSQL `FOR UPDATE SKIP LOCKED`, with carefully designed transaction boundaries.

Important: a crash after Kafka acknowledges but before the outbox row is marked published can cause a duplicate publication. Consumers must therefore be idempotent.

CDC tools such as Debezium can publish outbox changes from the database transaction log, reducing polling overhead.

### 4. Visual example

```text
          Order Service
                |
         DB transaction
                |
       +--------+--------+
       |                 |
   Save Order       Save Outbox
       |                 |
       +--------+--------+
                |
             Commit
                |
        Outbox Publisher
                |
              Kafka
                |
       Payment / Inventory
```

**Follow-up questions**

1. Does the Outbox pattern guarantee exactly-once publication?
    - Not by itself. It provides durable event capture; duplicate publication remains possible.
2. Why not publish to Kafka inside the database transaction?
    - The database and Kafka do not share a normal atomic transaction. One can succeed while the other fails.
3. What is CDC?
    - Change Data Capture reads database changes, often from the transaction log, and publishes them downstream.

</details>

<details>
<summary><strong>12. What is the difference between the Outbox pattern and Saga pattern?</strong></summary>

### 1. Naive explanation

Outbox solves the problem of reliably publishing an event when a database transaction commits.

Saga solves a larger problem: coordinating a business workflow across multiple services without a single distributed database transaction.

### 2. Interview-ready answer

The Outbox pattern guarantees durable event capture alongside a local database transaction.

The Saga pattern coordinates a multi-step distributed business process using local transactions and compensating actions.

They solve different problems and are often used together.

### 3. Technical deep dive

Example: Order workflow.

```text
Create Order
    |
Reserve Inventory
    |
Charge Payment
    |
Confirm Order
```

If payment fails after inventory reservation, the system may execute a compensation:

```text
Release Inventory
    |
Mark Order Failed
```

Two Saga styles:

**Choreography**
- Services react to events.
- No central coordinator.
- Can become difficult to understand as workflows grow.

**Orchestration**
- A central orchestrator controls the sequence.
- Workflow is easier to observe centrally.
- Orchestrator introduces another component to operate and maintain.

The Outbox pattern can reliably publish each Saga step's events.

### 4. Visual example

```text
Order Service
     |
OrderCreated
     |
Inventory Service
     |
InventoryReserved
     |
Payment Service
     |
PaymentFailed
     |
Compensation:
Release Inventory
     |
Order Failed
```

**Follow-up questions**

1. Is compensation the same as rollback?
    - No. Compensation is a new business operation that semantically reverses an earlier action. It cannot always restore the exact previous state.
2. When would you choose orchestration?
    - When workflows are complex, long-running, or require centralized visibility.
3. Can Saga guarantee immediate consistency?
    - No. Saga generally provides eventual consistency.

</details>

<details>
<summary><strong>13. What is the difference between Kafka and RabbitMQ?</strong></summary>

### 1. Naive explanation

Kafka is like a durable event log that many independent applications can read and replay.

RabbitMQ is traditionally used as a message broker that routes messages to queues and distributes work to consumers.

### 2. Interview-ready answer

Kafka is particularly suitable for high-throughput event streaming, durable event retention, replay, and multiple independent consumer groups.

RabbitMQ is particularly suitable for flexible message routing, task distribution, and queue-oriented messaging patterns.

The choice depends on throughput, retention, routing, replay, ordering, and operational requirements.

### 3. Technical deep dive

| Feature | Kafka | RabbitMQ |
|---|---|---|
| Core model | Distributed log | Message broker |
| Storage | Partitioned log | Queues |
| Replay | Natural through offsets and retention | Depends on queue/message configuration |
| Routing | Topics and partitions | Exchanges and bindings |
| Parallelism | Consumer groups and partitions | Competing consumers |
| Typical strength | Event streaming | Flexible routing and task messaging |

Neither technology is universally better.

### 4. Visual example

```text
Kafka:
Producer -> Topic -> Consumer Group A
                  -> Consumer Group B

RabbitMQ:
Producer -> Exchange -> Queue A -> Consumer
                    -> Queue B -> Consumer
```

**Follow-up questions**

1. Can RabbitMQ support high throughput?
    - Yes. Performance depends on topology, message durability, configuration, and workload.
2. Can Kafka distribute tasks?
    - Yes, using consumer groups, although queue semantics and operational requirements differ.
3. Can both support reliable messaging?
    - Yes, with appropriate durability, acknowledgment, replication, and recovery configuration.

</details>

<details>
<summary><strong>14. How do you handle a Kafka consumer processing 10,000 records?</strong></summary>

### 1. Naive explanation

Processing each record with an individual database insert can be slow.

We should consider batching, efficient database operations, bounded processing, and controlled offset commits.

### 2. Interview-ready answer

I would first measure the bottleneck, then optimize the consumer and downstream database.

Possible improvements:

- Batch database writes.
- Tune `max.poll.records`.
- Use bounded worker pools.
- Tune batch sizes and database connection pools.
- Commit offsets only after successful processing.
- Preserve ordering where required.
- Monitor consumer lag and processing latency.

### 3. Technical deep dive

Example configuration:

```properties
max.poll.records=500
enable.auto.commit=false
```

A batch listener can process multiple records:

```java
@KafkaListener(
    topics = "orders",
    containerFactory = "batchKafkaListenerContainerFactory"
)
public void consume(List<OrderEvent> events) {
    orderService.processBatch(events);
}
```

For database batching, use JDBC batch operations or Hibernate batching where appropriate.

Avoid unbounded asynchronous work. If the consumer submits 10,000 tasks to an unbounded executor, memory usage and processing delays can grow uncontrollably.

A key offset rule: only commit an offset when all records before it have been successfully processed. With parallel processing, maintain a safe contiguous completion position per partition.

### 4. Visual example

```text
Kafka
  |
Batch of 500
  |
Consumer
  |
Validate records
  |
Batch database operation
  |
Commit successful offsets
```

**Follow-up questions**

1. Why not increase `max.poll.records` indefinitely?
    - Large batches can increase memory use, processing time, and the risk of exceeding poll intervals.
2. How do you handle one invalid record in a batch?
    - Use per-record failure handling or isolate failed records so valid records can still progress safely.
3. How do you prevent unbounded work?
    - Use bounded queues, backpressure, controlled concurrency, and admission limits.

</details>

<details>
<summary><strong>15. How do you handle Kafka consumer lag?</strong></summary>

### 1. Naive explanation

Suppose producers publish 1,000 messages per second, but consumers process only 500.

The backlog grows continuously.

That backlog is reflected in consumer lag.

### 2. Interview-ready answer

Consumer lag represents the difference between the latest available offset and the consumer group's committed or current processing position, depending on the metric being used.

I would investigate:

- Producer throughput.
- Consumer throughput.
- Partition distribution.
- Processing latency.
- Downstream database or API latency.
- Rebalances and consumer failures.
- Hot partitions and skewed keys.

Then scale consumers within partition limits or optimize processing.

### 3. Technical deep dive

Useful metrics:

- Records consumed per second.
- Records produced per second.
- Consumer lag per partition.
- Time spent processing each record.
- Rebalance frequency.
- Commit latency.
- Error and retry rates.
- Database connection pool saturation.

Increasing consumer count helps only when there are available partitions and downstream capacity.

If one partition has a hot key, adding more consumers may not solve the problem.

### 4. Visual example

```text
Producer: 1,000 records/sec
Consumer:   500 records/sec
                  |
           Lag keeps growing
                  |
      Diagnose and optimize
                  |
    Increase safe processing capacity
```

**Follow-up questions**

1. Can more consumers always reduce lag?
    - No. Parallelism is limited by partition count and downstream capacity.
2. What is a hot partition?
    - A partition receiving disproportionately high traffic or expensive records.
3. What if the database is the bottleneck?
    - Improve queries, batching, indexes, connection pool sizing, or downstream capacity before simply increasing consumers.

</details>

<details>
<summary><strong>16. How do you handle schema evolution in Kafka?</strong></summary>

### 1. Naive explanation

Suppose a producer adds a new field to an event.

Older consumers may not understand it. We need to evolve event formats without breaking existing applications.

### 2. Interview-ready answer

I would define event contracts and use backward- and forward-compatible schema evolution.

Schema Registry with Avro, Protobuf, or JSON Schema can enforce compatibility rules and provide centralized schema management.

Changes should be additive where possible, and consumers should tolerate unknown or absent optional fields as appropriate.

### 3. Technical deep dive

Common compatibility modes:

- Backward: new consumers can read old data.
- Forward: old consumers can read new data.
- Full: both directions are supported.
- Transitive variants: compatibility is checked against more than the immediately previous schema version.

For example, adding an optional field with a default can often be compatible.

Renaming or changing a field's meaning can break consumers even if the schema technically validates.

Also distinguish schema compatibility from semantic compatibility. A field can retain its type while its business meaning changes.

### 4. Visual example

```text
Version 1:
{
  "orderId": "123",
  "amount": 100
}

Version 2:
{
  "orderId": "123",
  "amount": 100,
  "currency": "USD"
}
```

A new optional field is generally safer than changing the meaning or type of an existing field.

**Follow-up questions**

1. What is Schema Registry?
    - A service that stores schemas and applies compatibility policies.
2. Why is an optional field safer?
    - Existing consumers may continue working without requiring the new field.
3. Is adding a field always backward compatible?
    - Not necessarily. Defaults, serialization format, compatibility mode, and consumer behavior matter.

</details>

<details>
<summary><strong>17. How do you prevent duplicate business processing?</strong></summary>

### 1. Naive explanation

Kafka can redeliver an event after failures.

If the same payment event arrives twice, we must not charge the customer twice.

### 2. Interview-ready answer

I use application-level idempotency.

Every business event should have a stable unique identifier. The consumer records processed event IDs in durable storage and performs the deduplication check atomically with the business update.

For payment APIs, use an idempotency key and a database uniqueness constraint.

### 3. Technical deep dive

Example:

```sql
CREATE TABLE payment_requests (
    id UUID PRIMARY KEY,
    idempotency_key VARCHAR(150) UNIQUE NOT NULL,
    status VARCHAR(30) NOT NULL,
    response JSONB
);
```

A robust payment workflow:

1. Receive the idempotency key.
2. Attempt to create a record with that key.
3. If it already exists, return or resume the existing operation.
4. Process the payment using a stable downstream reference.
5. Persist the final result.
6. Return the same logical result for retries.

Concurrency matters: two simultaneous requests must not both pass a check-then-insert sequence. Enforce uniqueness in the database.

### 4. Visual example

```text
Request 1: key=PAY-100
       |
Create payment record
       |
Process payment
       |
Save result

Request 2: key=PAY-100
       |
Existing key found
       |
Return existing result
```

**Follow-up questions**

1. Why is an in-memory HashSet insufficient?
    - It is lost on restart and is not shared across multiple application instances.
2. Why is a database unique constraint important?
    - It provides concurrency-safe enforcement.
3. What if the external payment gateway times out?
    - Query or retry using the same stable provider idempotency reference rather than creating a new payment blindly.

</details>

<details>
<summary><strong>18. How do you handle Kafka consumer failures and poison messages?</strong></summary>

### 1. Naive explanation

A consumer can fail because of invalid data, database downtime, network problems, or application bugs.

We should distinguish temporary failures from permanent failures.

### 2. Interview-ready answer

I classify failures into:

- Transient: timeout, temporary database unavailability, network interruption.
- Permanent: invalid schema, missing mandatory fields, unsupported business state.
- Unexpected: application defects or unknown failures.

Transient failures receive bounded retries with backoff. Permanent failures are routed to a DLQ or quarantine topic. Unexpected failures trigger monitoring and investigation.

Offsets should advance only when processing is safely complete or when the failed record has been durably handed to the failure-handling path.

### 3. Technical deep dive

Important design decisions:

- Retry in place or use retry topics?
- Does retry block other records in the partition?
- Is ordering required?
- How long can a record be delayed?
- Is the error transient or permanent?
- Is the original payload preserved?
- Can the record be replayed safely?

Retry topics improve throughput isolation but can change ordering. If strict per-key ordering is required, retry design needs special care.

### 4. Visual example

```text
Consumer
   |
Process event
   |
+--+-------------------+
|                      |
Success              Failure
|                      |
Commit offset      Classify error
                       |
              +--------+--------+
              |                 |
          Transient          Permanent
              |                 |
           Retry              DLQ
```

**Follow-up questions**

1. What is the danger of retrying indefinitely?
    - A poison message can block progress and consume resources.
2. What is the danger of moving records to retry topics?
    - Records may be processed out of their original order.
3. What should an alert monitor?
    - Retry volume, DLQ growth, processing failures, consumer lag, and age of the oldest unprocessed record.

</details>

<details>
<summary><strong>19. Production Scenario: Kafka partition count increases and customer ordering breaks</strong></summary>

### Scenario

A topic has 8 partitions. The team increases it to 16 to improve throughput. Events for a customer that previously went to one partition now land in another partition.

### Senior-level answer

Kafka's default keyed partition selection depends on the partition count. Increasing the partition count can change the mapping for a key.

That means new events for a customer may be written to a different partition from historical events. Consumers can process those partitions independently, breaking the expected business ordering.

### Solution options

- Avoid increasing partitions for topics with strict key-ordering requirements without a migration plan.
- Use a stable custom partitioning strategy where appropriate.
- Introduce a new topic and controlled migration.
- Use sequence numbers or aggregate versions to detect out-of-order events.
- Ensure business operations reject or defer events that arrive before required predecessors.

### Follow-up questions

1. Does Kafka guarantee global ordering?
    - No. Ordering is per partition.
2. Can a consumer restore ordering after the fact?
    - It can implement sequencing and buffering, but that adds complexity and latency.
3. What is a better business-level protection?
    - Use entity versions or sequence numbers and enforce valid state transitions.

</details>

<details>
<summary><strong>20. Production Scenario: Database commits but Kafka publication fails</strong></summary>

### Scenario

The Order Service commits an order to PostgreSQL, then Kafka publication fails.

### Senior-level answer

Use the Transactional Outbox pattern.

Persist the order and its corresponding event in the same database transaction. A publisher or CDC process reliably forwards the event to Kafka. Consumers are idempotent because publication may be repeated.

### Follow-up questions

1. Why not use `@Transactional` on both operations?
    - A normal Spring database transaction does not atomically commit a PostgreSQL transaction and a Kafka publication.
2. What happens if the publisher crashes after Kafka acknowledges?
    - It may publish again after recovery; consumers must deduplicate.
3. How do you monitor the outbox?
    - Track pending count, oldest unpublished event age, publish failures, and throughput.

</details>

<details>
<summary><strong>21. Production Scenario: 20 consumers but only 8 partitions</strong></summary>

### Senior-level answer

Only 8 consumers can actively own partitions in the same consumer group for that topic. The remaining 12 are idle for that topic.

I would verify whether more parallelism is needed and whether the downstream database or service can support it. If justified, increase partitions with an ordering and key-distribution plan.

### Follow-up questions

1. Can a consumer subscribe to multiple topics?
    - Yes. Its total assignments can include partitions from multiple topics.
2. Can one consumer own several partitions?
    - Yes.
3. Is partition count the only limit?
    - No. CPU, network, database capacity, processing latency, and hot keys also matter.

</details>

<details>
<summary><strong>22. Production Scenario: Consumer crashes after a database update</strong></summary>

### Senior-level answer

This is an at-least-once redelivery scenario.

Use an inbox or processed-event table with a unique event ID. Update the business data and record the processed ID in one database transaction. Commit the Kafka offset only after successful completion.

### Follow-up questions

1. What if the consumer crashes before the DB transaction commits?
    - The transaction rolls back and the message can be retried.
2. What if it crashes after DB commit but before offset commit?
    - Redelivery occurs, but the inbox prevents a duplicate business effect.
3. What if the business action calls an external API?
    - Use the external provider's idempotency support, durable workflow state, and reconciliation.

</details>

<details>
<summary><strong>23. Production Scenario: Kafka lag increases rapidly</strong></summary>

### Senior-level answer

I would identify whether the bottleneck is at the producer, broker, consumer, or downstream dependency.

First inspect lag per partition and consumer group. Then inspect consumer processing time, database latency, retry rates, rebalances, CPU, network, and partition skew.

I would scale only after confirming there is available partition parallelism and downstream capacity.

### Follow-up questions

1. Why can increasing consumers make things worse?
    - It may overload the database or create more concurrent requests than downstream services can handle.
2. How do you detect hot partitions?
    - Compare per-partition throughput and lag.
3. What is backpressure?
    - A mechanism that slows upstream work when downstream capacity is insufficient.

</details>

<details>
<summary><strong>24. Production Scenario: A payment event is processed twice</strong></summary>

### Senior-level answer

I would not rely on Kafka producer idempotence alone. I would enforce business idempotency using a stable payment event ID or idempotency key, a unique database constraint, and an atomic transaction.

For external payment gateways, use the same provider idempotency reference across retries and reconcile uncertain outcomes.

### Follow-up questions

1. Why can duplicate delivery occur?
    - A consumer may complete processing but crash before committing its offset.
2. Can a unique constraint solve every case?
    - It protects database uniqueness, but external side effects need their own idempotency or reconciliation strategy.
3. How do you handle a timeout from the payment gateway?
    - Treat the result as unknown until checked. Do not assume failure and create another charge.

</details>

# 25. Senior-Level Kafka Design Checklist

Before proposing Kafka in an architecture interview, answer these questions:

- What is the event contract?
- What is the partition key?
- What ordering guarantee is required?
- How many partitions are needed?
- What is the replication factor?
- What producer acknowledgment and retry configuration is required?
- What is the consumer delivery guarantee?
- When are offsets committed?
- How is duplicate processing prevented?
- How are transient failures retried?
- Where do permanent failures go?
- How are schema changes managed?
- How is consumer lag monitored?
- How are database and Kafka writes coordinated?
- How are events replayed safely?
- What is the retention policy?
- How are sensitive event fields protected?

## Revision checklist

- [ ] Kafka architecture and core terminology
- [ ] Topics, partitions, offsets, consumer groups
- [ ] Ordering and partition keys
- [ ] At-most-once, at-least-once, exactly-once
- [ ] Producer idempotence
- [ ] Consumer offset management
- [ ] Replication, ISR, acks, min.insync.replicas
- [ ] Rebalancing
- [ ] Retries, exponential backoff, jitter
- [ ] DLQ and poison messages
- [ ] Transactional Outbox and CDC
- [ ] Saga choreography vs orchestration
- [ ] Kafka vs RabbitMQ
- [ ] Batching and consumer lag
- [ ] Schema evolution
- [ ] Business-level idempotency
- [ ] Ordering during partition expansion
- [ ] Production troubleshooting

## Final interview takeaway

A senior engineer should not simply say, "Kafka provides asynchronous communication."

A stronger answer explains the complete reliability model:

**Partitioning controls parallelism and ordering. Replication protects stored data. Producer configuration protects publishing. Offset management controls redelivery. Idempotency protects business effects. Outbox protects database-to-event consistency. Retries and DLQs handle failures. Monitoring makes the system operable.**

That is the level of reasoning expected in a senior backend or solution architect interview.
