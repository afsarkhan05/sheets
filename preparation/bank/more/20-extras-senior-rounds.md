# 20 — Extras for Gaps & Senior Interview Rounds

**Filename:** `20-extras-senior-rounds.md`

**Scope:** 20 senior-level topic prompts, grouped into six areas.

---

# Part 1 — Advanced Kafka

## Q1. Kafka Streams vs Kafka Connect: What is the difference, and when would you use each?

<details>
<summary>Q1. Kafka Streams vs Kafka Connect: What is the difference, and when would you use each?</summary>

### 1. Interview-ready answer

Kafka Streams is a Java library for building stream-processing applications. It supports transformations, filtering, aggregations, joins, windowing, and stateful processing over Kafka topics.

Kafka Connect is a framework for moving data between Kafka and external systems using reusable source and sink connectors.

- Kafka Streams processes and transforms events.
- Kafka Connect integrates Kafka with external systems.

### 2. Simple explanation

Imagine a banking application:

- Kafka Connect reads customer records from a database and publishes changes to Kafka.
- Kafka Streams reads those events, calculates account activity summaries, and publishes results to another topic.

### 3. Technical deep dive

```text
Database
   |
   v
Kafka Connect Source
   |
   v
Kafka Topic: transactions
   |
   v
Kafka Streams Application
   |
   | Filter / Aggregate / Join
   v
Kafka Topic: account-summary
   |
   v
Kafka Connect Sink
   |
   v
Data Warehouse
```

Kafka Streams features:

- KStream and KTable abstractions.
- Stateful processing.
- Windowed aggregations.
- Local state stores.
- Changelog topics for state recovery.
- Exactly-once processing support when configured appropriately.

Kafka Connect features:

- Source connectors.
- Sink connectors.
- Distributed and standalone modes.
- Connector and task management.
- Offset tracking.
- Configuration-driven integrations.

### 4. Production considerations

Use Kafka Streams when application-specific event processing is required.

Use Kafka Connect when integrating Kafka with databases, object storage, search systems, or other external platforms.

Do not assume that Kafka Connect automatically provides end-to-end exactly-once behavior for every connector and external destination.

### 5. Follow-up questions

1. **Can Kafka Streams join two topics?** Yes. It supports stream-stream, stream-table, and table-table joins with appropriate keying and windowing.
2. **What is a KTable?** A table-like abstraction representing the latest value for each key.
3. **Can Kafka Connect transform messages?** Yes. Single Message Transforms support lightweight transformations, but complex business processing generally belongs in an application or stream processor.

</details>

## Q2. How does exactly-once processing work in Kafka Streams?

<details>
<summary>Q2. How does exactly-once processing work in Kafka Streams?</summary>

### 1. Interview-ready answer

Kafka Streams supports exactly-once processing through transactions that coordinate consumed offsets and produced Kafka records.

With `processing.guarantee=exactly_once_v2`, Kafka Streams can atomically commit output records and consumed offsets within Kafka transactions.

This prevents downstream consumers using the appropriate isolation level from observing output from aborted transactions and helps avoid duplicate processing caused by certain retry and recovery scenarios.

### 2. Simple explanation

Suppose an application:

1. Reads an event.
2. Calculates a result.
3. Publishes a new event.
4. Commits the input offset.

If it crashes between publishing and committing the offset, it may process the input again.

Kafka transactions allow the output record and input offset to be committed atomically within Kafka.

### 3. Technical deep dive

```text
Input Topic
    |
    v
Kafka Streams
    |
    | Begin transaction
    |
    +---- Produce output records
    |
    +---- Commit consumed offsets
    |
    v
Commit transaction atomically
```

Illustrative configuration:

```properties
processing.guarantee=exactly_once_v2
```

The consumer must use transactional visibility when reading transactional output:

```properties
isolation.level=read_committed
```

### 4. Important limitations

Kafka exactly-once processing does not automatically include arbitrary external database writes, REST calls, or email delivery.

For example:

```text
Kafka event
    |
    v
Update PostgreSQL
    |
    v
Publish Kafka event
```

A Kafka transaction cannot automatically make the PostgreSQL transaction atomic with the Kafka transaction.

For external side effects, use patterns such as:

- Transactional outbox.
- Idempotent consumers.
- Deduplication keys.
- Explicit workflow state and reconciliation.

### 5. Follow-up questions

1. **Does exactly-once mean the code executes once?** No. Processing may be attempted more than once; the guarantee concerns transactional visibility and committed effects within the supported boundary.
2. **What is the difference between at-most-once and at-least-once?** At-most-once may lose messages; at-least-once may deliver duplicates.
3. **Can Kafka guarantee exactly-once payment processing?** Not by itself. Payment processing needs durable idempotency and transaction coordination with the payment system.

</details>

## Q3. What are Kafka compacted topics? When would you use log compaction?

<details>
<summary>Q3. What are Kafka compacted topics? When would you use log compaction?</summary>

### 1. Interview-ready answer

Kafka log compaction retains the latest value for each key in a topic partition, allowing Kafka to preserve the latest state for each key without retaining every historical update indefinitely.

It is useful for state reconstruction, configuration updates, customer profile changes, and materialized state.

### 2. Simple explanation

Imagine these events:

```text
customer-1 -> Bronze
customer-1 -> Silver
customer-1 -> Gold
customer-2 -> Bronze
```

A compacted topic eventually retains the latest value for each key:

```text
customer-1 -> Gold
customer-2 -> Bronze
```

Compaction happens asynchronously. It is not an immediate replacement operation.

### 3. Technical deep dive

A topic can use:

```properties
cleanup.policy=compact
```

Tombstone records represent deletion:

```text
customer-1 -> null
```

A tombstone tells compaction-aware consumers that the key should be removed from reconstructed state. Tombstones are retained for a configured period before they can be cleaned up.

### 4. Production considerations

Good use cases:

- Latest customer profile state.
- Product configuration.
- Account settings.
- Service reference data.
- Rebuilding local state stores.

Important considerations:

- Compaction is per partition and based on keys.
- Key design is critical.
- Compaction is asynchronous.
- A compacted topic is not a full immutable audit history.
- Retention and tombstone settings must match recovery requirements.

### 5. Follow-up questions

1. **Compaction vs deletion retention?** Compaction retains latest keyed values; time/size retention removes older log segments based on retention policy.
2. **Can a compacted topic contain duplicate keys?** Yes. Multiple versions can exist until compaction cleans older records.
3. **What is a tombstone?** A keyed record with a null value indicating deletion.

</details>

---

# Part 2 — API Architecture and Design

## Q4. Compare REST, gRPC, and GraphQL. When would you choose each?

<details>
<summary>Q4. Compare REST, gRPC, and GraphQL. When would you choose each?</summary>

### 1. Interview-ready answer

REST, gRPC, and GraphQL solve different API communication requirements.

- REST uses resource-oriented HTTP interfaces and commonly JSON.
- gRPC uses Protocol Buffers and HTTP/2-based RPC communication.
- GraphQL provides a query language where clients request the data fields they need.

The decision depends on consumers, performance, flexibility, interoperability, and operational requirements.

### 2. Simple explanation

Suppose a mobile application needs customer details.

- REST: `GET /customers/123`
- gRPC: Call `GetCustomer(CustomerRequest)` on a Customer service.
- GraphQL: Request only `name`, `email`, and `orders` from a graph query.

### 3. Technical deep dive

| Dimension | REST | gRPC | GraphQL |
|---|---|---|---|
| Communication | HTTP | HTTP/2 | Commonly HTTP |
| Payload | Usually JSON | Protobuf | Usually JSON |
| Contract | OpenAPI commonly used | `.proto` | GraphQL schema |
| Streaming | Possible, implementation-dependent | Unary and streaming RPCs | Subscription mechanisms |
| Browser support | Excellent | Often needs gRPC-Web | Excellent |
| Client flexibility | Resource endpoints | Defined RPC methods | Flexible field selection |
| Typical fit | Public APIs | Internal service communication | Complex client-facing data |

Example gRPC contract:

```protobuf
syntax = "proto3";

service CustomerService {
  rpc GetCustomer(CustomerRequest)
      returns (CustomerResponse);
}

message CustomerRequest {
  string customer_id = 1;
}

message CustomerResponse {
  string customer_id = 1;
  string name = 2;
}
```

### 4. Production considerations

- REST is a strong default for broadly interoperable APIs.
- gRPC is useful for strongly typed internal service communication and streaming.
- GraphQL is useful when clients need flexible data composition.
- GraphQL needs protection against expensive nested queries.
- gRPC requires appropriate observability, deadlines, and error mapping.
- REST APIs still need pagination, versioning, validation, and idempotency.

Do not choose gRPC merely because it is faster in a microbenchmark. Consider operational complexity and client compatibility.

### 5. Follow-up questions

1. **Why use Protobuf?** Compact binary serialization and strongly defined schemas.
2. **Can REST support streaming?** Yes, through mechanisms such as Server-Sent Events and streaming HTTP responses.
3. **What is a GraphQL N+1 problem?** Resolving nested fields can trigger excessive backend calls; batching and caching tools such as DataLoader help.

</details>

## Q5. How do you version REST APIs without breaking existing clients?

<details>
<summary>Q5. How do you version REST APIs without breaking existing clients?</summary>

### 1. Interview-ready answer

API versioning allows an API to evolve while preserving compatibility with existing consumers.

Common approaches include:

- URI versioning: `/api/v1/orders`
- Header versioning.
- Media-type versioning.
- Query-parameter versioning.

The best strategy is to minimize breaking changes, introduce a new version when compatibility cannot be maintained, and provide a controlled migration and deprecation process.

### 2. Simple explanation

If 20 consumers depend on an existing API, changing its response unexpectedly may break all 20.

Instead, introduce a compatible change or provide a new contract while consumers migrate.

### 3. Technical deep dive

Potentially compatible changes:

- Adding an optional response field.
- Adding a new endpoint.
- Adding a new optional request field with a safe default.

Potentially breaking changes:

- Renaming a field.
- Removing a field.
- Changing a field type.
- Changing the meaning of an existing field.
- Making an optional request field mandatory.
- Changing error semantics unexpectedly.

Example:

```text
/api/v1/orders
/api/v2/orders
```

A migration plan:

1. Publish the new version.
2. Maintain old behavior.
3. Notify consumers.
4. Track old-version usage.
5. Set a deprecation date.
6. Migrate consumers.
7. Retire the old version after agreed criteria.

### 4. Production considerations

Use OpenAPI specifications and contract tests to detect breaking changes.

Versioning does not replace backward-compatible design. Avoid creating a new major API version for every small change.

### 5. Follow-up questions

1. **Is adding a response field always backward compatible?** Usually, but strict clients and generated models may reject unknown fields.
2. **Should every microservice use the same API version?** Not necessarily. Services can evolve independently while following organization-wide compatibility standards.
3. **How do you know when to remove v1?** Measure consumer usage, coordinate migrations, and enforce a documented deprecation policy.

</details>

## Q6. What are idempotency keys? How do you prevent duplicate API operations?

<details>
<summary>Q6. What are idempotency keys? How do you prevent duplicate API operations?</summary>

### 1. Interview-ready answer

An idempotency key uniquely identifies a client operation so that repeated requests for the same logical operation do not create duplicate side effects.

It is especially important for payments, order creation, and other operations where clients may retry after a timeout without knowing whether the original request succeeded.

### 2. Simple explanation

A customer clicks Pay, but the response times out.

The customer clicks Pay again.

Without protection, two payments might be created. With an idempotency key, the second request returns the original operation result rather than performing the payment again.

### 3. Technical deep dive

Request:

```http
POST /api/payments
Idempotency-Key: 8e2d7a...
Content-Type: application/json
```

A durable record might contain:

```text
idempotency_key
request_hash
operation_status
response_payload
created_at
expires_at
```

Typical workflow:

1. Client sends an idempotency key.
2. Server checks whether the key already exists.
3. If completed, return the stored result.
4. If currently processing, return a suitable in-progress response.
5. If new, reserve the key durably.
6. Execute the operation.
7. Persist the result and status.
8. Return the response.

A database uniqueness constraint protects against concurrent requests using the same key.

### 4. Production considerations

- Scope keys by customer or tenant.
- Store a request hash to detect reuse with different payloads.
- Define key retention and expiry.
- Handle concurrent duplicate requests.
- Persist operation state durably.
- Coordinate with external payment providers that also support idempotency.
- Use reconciliation for uncertain external outcomes.

Do not simply check Redis and then execute the operation without atomic reservation. Concurrent requests can pass the check simultaneously.

### 5. Follow-up questions

1. **What if the same key is used with a different amount?** Reject it as an idempotency-key conflict.
2. **Can idempotency keys be stored only in Redis?** It depends on durability requirements; critical financial operations generally need a durable source of truth.
3. **Does idempotency guarantee exactly-once execution?** It helps ensure one logical business outcome, but external side effects still need their own idempotency and recovery strategy.

</details>

## Q7. Compare offset and keyset pagination. When would you use each?

<details>
<summary>Q7. Compare offset and keyset pagination. When would you use each?</summary>

### 1. Interview-ready answer

Offset pagination uses `LIMIT` and `OFFSET` to retrieve a page at a particular position.

Keyset pagination uses the last-seen sort key from the previous page to fetch the next set of records.

Offset pagination is simple and supports direct page navigation. Keyset pagination is generally more efficient and stable for deep traversal of large, frequently changing datasets.

### 2. Simple explanation

Offset:

"Skip the first 100,000 records and give me the next 20."

Keyset:

"Give me the next 20 records after the last record I saw."

### 3. Technical deep dive

Offset:

```sql
SELECT *
FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 100000;
```

Keyset:

```sql
SELECT *
FROM orders
WHERE (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The ordering must be deterministic. The unique `id` tie-breaker prevents ambiguity when timestamps are identical.

An appropriate composite index can improve keyset performance:

```sql
CREATE INDEX idx_orders_created_id
ON orders (created_at DESC, id DESC);
```

### 4. Production considerations

Offset drawbacks:

- Deep offsets can require scanning and discarding many rows.
- Concurrent inserts/deletes can shift page boundaries.
- Large offsets can become expensive.

Keyset drawbacks:

- Random page jumps are difficult.
- Cursor management is more complex.
- The query needs a stable ordering key.

### 5. Follow-up questions

1. **Can keyset pagination use non-unique timestamps?** Yes, with a unique tie-breaker such as the primary key.
2. **Can offset pagination cause duplicates?** Concurrent changes between requests can cause missing or repeated records.
3. **What is cursor pagination?** An API technique that returns a continuation token representing the position from which to fetch the next page, commonly implemented with keyset pagination.

</details>

---

# Part 3 — Application and API Security

## Q8. Explain the OWASP Top 10 and how you secure a Java Spring Boot application.

<details>
<summary>Q8. Explain the OWASP Top 10 and how you secure a Java Spring Boot application.</summary>

### 1. Interview-ready answer

The OWASP Top 10 is an awareness document highlighting major categories of web application security risks.

The 2025 edition includes categories such as broken access control, security misconfiguration, software supply chain failures, cryptographic failures, injection, and authentication failures.

For a Spring Boot application, security should be designed across authentication, authorization, input validation, data access, dependency management, secrets, transport security, and monitoring.

### 2. Simple explanation

A secure application must answer:

- Who are you?
- What are you allowed to do?
- Can your input harm the application?
- Can another user access your data?
- Are secrets protected?
- Can vulnerable dependencies enter production?

### 3. Technical deep dive

Important security areas:

| Area | Example defense |
|---|---|
| Broken access control | Object-level authorization |
| Security misconfiguration | Hardened defaults and configuration reviews |
| Supply chain failures | Dependency scanning and SBOM |
| Cryptographic failures | Modern TLS and secure key management |
| Injection | Parameterized SQL and safe output handling |
| Authentication failures | MFA, secure sessions, rate limits |
| Security logging and alerting failures | Audit events and monitoring |

Spring Security example:

```java
@Bean
SecurityFilterChain securityFilterChain(
        HttpSecurity http) throws Exception {

    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/actuator/health")
                .permitAll()
            .requestMatchers("/api/admin/**")
                .hasRole("ADMIN")
            .anyRequest()
                .authenticated()
        )
        .build();
}
```

This is only an authorization example; a complete application also needs an appropriate authentication mechanism and CSRF/CORS configuration.

### 4. Production considerations

- Enforce authorization at the resource/object level, not just at the endpoint.
- Validate input at application boundaries.
- Use parameterized SQL.
- Store secrets in a managed secret store.
- Patch vulnerable dependencies.
- Protect actuator endpoints.
- Avoid logging passwords, tokens, and sensitive personal information.
- Use threat modeling for high-risk features.
- Apply least privilege to service identities.

### 5. Follow-up questions

1. **Authentication vs authorization?** Authentication establishes identity; authorization determines permissions.
2. **Is JWT encryption?** A typical signed JWT provides integrity and authenticity, not confidentiality. Its payload is generally readable.
3. **How do you prevent IDOR?** Verify that the authenticated principal is authorized to access the specific requested resource.

</details>

## Q9. Explain SQL injection and CSRF. How do you prevent them?

<details>
<summary>Q9. Explain SQL injection and CSRF. How do you prevent them?</summary>

### 1. Interview-ready answer

SQL injection occurs when untrusted input changes the structure of a SQL statement.

Cross-Site Request Forgery (CSRF) tricks an authenticated user's browser into sending an unwanted request to an application where the user is already authenticated.

They are different attack classes and require different defenses.

### 2. Simple explanation

SQL injection: A malicious input changes what the database executes.

CSRF: A malicious website causes a user's browser to submit an action using the user's existing session.

### 3. Technical deep dive

Unsafe SQL construction:

```java
String sql =
    "SELECT * FROM users WHERE username = '"
    + username + "'";
```

Safer parameterized query:

```java
String sql =
    "SELECT * FROM users WHERE username = ?";

jdbcTemplate.query(
    sql,
    rowMapper,
    username
);
```

For CSRF, a browser-based application using cookie authentication can be vulnerable because browsers automatically attach cookies to requests.

Defenses include:

- CSRF tokens.
- SameSite cookie attributes.
- Origin/Referer validation as an additional defense.
- Avoiding unsafe state-changing GET endpoints.

### 4. Spring Boot considerations

Spring Security enables CSRF protection by default in many servlet-based configurations.

Do not disable it blindly.

For a stateless API using bearer tokens explicitly supplied in the Authorization header, the CSRF threat model may differ. Evaluate how credentials are stored and sent before changing CSRF settings.

CORS is not a replacement for CSRF protection.

### 5. Follow-up questions

1. **Does ORM prevent SQL injection automatically?** Parameterized ORM queries help, but unsafe native SQL or dynamic query construction can still introduce injection.
2. **Does HTTPS prevent CSRF?** No. HTTPS protects transport; it does not stop a browser from sending an authenticated unwanted request.
3. **What is SameSite?** A cookie attribute that restricts when browsers attach cookies to cross-site requests.

</details>

## Q10. What is mutual TLS (mTLS)? How is it different from ordinary TLS?

<details>
<summary>Q10. What is mutual TLS (mTLS)? How is it different from ordinary TLS?</summary>

### 1. Interview-ready answer

In ordinary TLS, the client verifies the server's certificate, establishing a secure connection to the intended server.

In mutual TLS, both the client and server present certificates and authenticate each other.

mTLS is commonly used for service-to-service authentication in zero-trust environments.

### 2. Simple explanation

Ordinary TLS:

- Client verifies server identity.

mTLS:

- Client verifies server identity.
- Server verifies client identity.

### 3. Technical deep dive

```text
Service A                         Service B
   |                                 |
   |------ TLS handshake ----------->|
   |                                 |
   |<----- Server certificate -------|
   |                                 |
   |------ Client certificate ------>|
   |                                 |
   |<----- Authentication result ---|
   |                                 |
   |====== Encrypted connection ====|
```

Certificates are issued by a trusted Certificate Authority (CA).

The receiving service validates certificate chains, validity, identity, and applicable trust policy.

### 4. Production considerations

- Automate certificate issuance and rotation.
- Protect private keys.
- Define trust boundaries.
- Revoke compromised certificates.
- Monitor certificate expiry.
- Use workload identity and service-mesh integration where appropriate.
- Avoid treating a valid certificate as sufficient business authorization.

mTLS authenticates workloads; authorization still determines what each workload may do.

### 5. Follow-up questions

1. **mTLS vs JWT?** mTLS authenticates the connection/workload using certificates; JWT carries claims that can represent identity and authorization context.
2. **Does mTLS encrypt traffic?** Yes, it uses TLS to establish an encrypted channel.
3. **Is mTLS enough for authorization?** No. The application must still enforce resource and operation permissions.

</details>

## Q11. How do you manage secrets in Kubernetes and cloud-native applications?

<details>
<summary>Q11. How do you manage secrets in Kubernetes and cloud-native applications?</summary>

### 1. Interview-ready answer

Secrets management protects credentials, API keys, certificates, and other sensitive configuration from unauthorized access.

A production system should use centralized secret management, least-privilege access, encryption, auditability, and automated rotation.

Examples include Google Cloud Secret Manager, HashiCorp Vault, and Kubernetes Secrets integrated with an external secrets provider.

### 2. Simple explanation

A database password should not be committed to Git or embedded in a Docker image.

The application should retrieve it securely at runtime using an authorized workload identity.

### 3. Technical deep dive

Example architecture:

```text
Spring Boot Pod
      |
      | Workload Identity
      v
Cloud IAM
      |
      | Authorized access
      v
Secret Manager
      |
      v
Database Credential
```

For Google Cloud, Workload Identity can allow a Kubernetes workload to access approved cloud resources without distributing long-lived service-account keys.

### 4. Production considerations

- Never commit secrets to source control.
- Avoid putting credentials in container images.
- Restrict secret access by service identity.
- Enable audit logging.
- Rotate credentials.
- Prefer short-lived credentials where supported.
- Avoid exposing secrets through logs, traces, environment dumps, or diagnostic endpoints.
- Have an incident response process for compromised credentials.

Kubernetes Secret objects require appropriate encryption-at-rest and access-control configuration; Base64 encoding is not encryption.

### 5. Follow-up questions

1. **Why not store secrets in ConfigMaps?** ConfigMaps are for non-sensitive configuration.
2. **Are Kubernetes Secrets encrypted?** They are not automatically encrypted at rest in every cluster configuration; verify the cluster's encryption and access policies.
3. **How do you rotate a database password without downtime?** Use an overlapping credential or coordinated rotation process, update workloads, verify connections, then retire the old credential.

</details>

---

# Part 4 — Advanced Java Concurrency

## Q12. Explain CountDownLatch, Semaphore, and ForkJoinPool.

<details>
<summary>Q12. Explain CountDownLatch, Semaphore, and ForkJoinPool.</summary>

### 1. Interview-ready answer

These are concurrency utilities with different purposes:

- `CountDownLatch`: Allows threads to wait until a count reaches zero.
- `Semaphore`: Controls access to a limited number of permits or resources.
- `ForkJoinPool`: Executes tasks using work-stealing, particularly useful for recursively divided workloads.

### 2. Simple explanation

- CountDownLatch: Wait until five services finish initialization.
- Semaphore: Allow only ten requests to use a scarce resource simultaneously.
- ForkJoinPool: Split a large computation into smaller tasks and combine results.

### 3. Technical deep dive

**CountDownLatch**

```java
var latch = new CountDownLatch(3);

executor.submit(() -> {
    initializeServiceA();
    latch.countDown();
});

executor.submit(() -> {
    initializeServiceB();
    latch.countDown();
});

executor.submit(() -> {
    initializeServiceC();
    latch.countDown();
});

latch.await();
```

**Semaphore**

```java
var semaphore = new Semaphore(10);

void callExternalService() throws InterruptedException {
    semaphore.acquire();

    try {
        invokeExternalService();
    } finally {
        semaphore.release();
    }
}
```

**ForkJoinPool**

```java
var pool = new ForkJoinPool();

long result = pool.invoke(
    new RecursiveTask<>() {
        @Override
        protected Long compute() {
            // Split work into smaller tasks
            // and combine their results.
            return 42L;
        }
    }
);
```

### 4. Production considerations

- CountDownLatch is one-shot; use CyclicBarrier for reusable barrier synchronization.
- Semaphore is useful for bulkheading access to limited resources.
- ForkJoinPool works well for decomposable CPU-bound tasks.
- Blocking operations inside ForkJoinPool workers can reduce parallelism.
- Always define timeout and interruption behavior where appropriate.
- Avoid unbounded task submission.

### 5. Follow-up questions

1. **CountDownLatch vs CyclicBarrier?** Latch is one-shot; barrier supports repeated synchronization phases.
2. **Semaphore vs lock?** A lock generally provides exclusive access; a semaphore allows a configured number of concurrent permits.
3. **What is work stealing?** Idle workers take tasks from other workers' queues to improve utilization.

</details>

## Q13. What is Structured Concurrency in Java? How is it different from CompletableFuture?

<details>
<summary>Q13. What is Structured Concurrency in Java? How is it different from CompletableFuture?</summary>

### 1. Interview-ready answer

Structured concurrency treats related concurrent tasks as one logical unit with a defined parent-child relationship and lifecycle.

It improves task ownership, cancellation, error handling, and observability.

In Java 21, structured concurrency was introduced as a preview API through `StructuredTaskScope`. Its API evolved in later releases, so interview answers should identify the Java version and preview status being discussed.

### 2. Simple explanation

Suppose an API needs customer information and account information from two services.

Both calls belong to one request. Structured concurrency makes it easier to manage them together rather than allowing unrelated asynchronous tasks to continue after the request has failed.

### 3. Technical deep dive

Conceptual example based on Java 21 preview APIs:

```java
// Java 21 preview API: compile/run with preview enabled.
// Exact API details differ in later Java releases.

try (var scope =
        new StructuredTaskScope.ShutdownOnFailure()) {

    var customer =
        scope.fork(() -> customerService.fetch(id));

    var account =
        scope.fork(() -> accountService.fetch(id));

    scope.join();
    scope.throwIfFailed();

    return new CustomerSummary(
        customer.get(),
        account.get()
    );
}
```

The scope owns the subtasks and coordinates their lifecycle.

### 4. Structured concurrency vs CompletableFuture

| Area | Structured concurrency | CompletableFuture |
|---|---|---|
| Task relationship | Parent-child scope | Explicit completion stages |
| Lifecycle | Scope-oriented | Developer-managed |
| Cancellation | Coordinated within scope | Requires careful composition |
| Composition | Fork/join within scope | Flexible async pipelines |
| Best fit | Related concurrent subtasks | Async pipelines and completion stages |

### 5. Production considerations

- Identify the actual Java version and API maturity.
- Structured concurrency does not remove the need for timeouts.
- Cancellation must be propagated and honored.
- Do not allow a failed request to leave unnecessary downstream work running.
- Resource limits and downstream bulkheads remain necessary.

### 6. Follow-up questions

1. **Is StructuredTaskScope a stable Java 21 API?** No. In Java 21 it was preview functionality.
2. **Does it replace CompletableFuture?** No. They address overlapping but different concurrency composition needs.
3. **What happens when one subtask fails?** The scope policy determines how sibling tasks are handled; shutdown-on-failure policies can cancel remaining work.

</details>

## Q14. Explain Java Virtual Threads. What are their benefits and pitfalls?

<details>
<summary>Q14. Explain Java Virtual Threads. What are their benefits and pitfalls?</summary>

### 1. Interview-ready answer

Virtual threads are lightweight threads introduced as a preview in Java 19 and finalized in Java 21.

They allow applications to support large numbers of concurrent tasks without requiring one expensive operating-system thread per task.

They are particularly useful for I/O-heavy workloads with a thread-per-request programming model.

### 2. Simple explanation

Traditional platform threads are relatively expensive.

Virtual threads are lightweight and are scheduled by the JVM onto a smaller number of platform threads.

This makes blocking-style application code practical for high-concurrency I/O workloads.

### 3. Technical deep dive

Example:

```java
try (var executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    var futures = IntStream.range(0, 1_000)
        .mapToObj(i ->
            executor.submit(() -> callRemoteService(i))
        )
        .toList();

    for (var future : futures) {
        future.get();
    }
}
```

Virtual threads do not make CPU-bound work execute faster.

They primarily improve scalability when tasks spend significant time waiting for I/O.

### 4. Production pitfalls

- Virtual threads do not increase database connection capacity.
- A downstream API can still be overloaded.
- Use semaphores or other bulkheads to limit scarce resources.
- Avoid huge numbers of unbounded tasks.
- Monitor memory and task creation.
- Be aware of pinning and JVM-version-specific behavior.
- In Java 21, certain synchronized/native interactions could pin virtual threads to carrier threads. Later JDK versions have improved some of these behaviors.

Do not replace every executor with virtual threads without measuring the workload.

### 5. Follow-up questions

1. **Can virtual threads replace the database connection pool?** No. Database connections remain limited external resources.
2. **Are virtual threads faster than platform threads?** Not necessarily. They are cheaper to create and block in large numbers.
3. **Should CPU-heavy processing use virtual threads?** It can run on them, but they do not provide extra CPU parallelism; a bounded CPU-oriented executor is often more appropriate.

</details>

---

# Part 5 — Observability and Reliability

## Q15. Explain Prometheus, Grafana, and OpenTelemetry. How do they work together?

<details>
<summary>Q15. Explain Prometheus, Grafana, and OpenTelemetry. How do they work together?</summary>

### 1. Interview-ready answer

These tools serve complementary observability purposes.

- Prometheus collects and stores time-series metrics.
- Grafana visualizes metrics and other telemetry through dashboards and alerts.
- OpenTelemetry provides APIs, SDKs, and instrumentation for generating and exporting traces, metrics, and logs.

They can work together to provide visibility into application and infrastructure behavior.

### 2. Simple explanation

A user reports that an API is slow.

- Metrics show latency increased.
- A Grafana dashboard displays the trend.
- A distributed trace identifies the slow downstream service.
- Logs provide the detailed failure context.

### 3. Technical deep dive

```text
Spring Boot Service
       |
       | OpenTelemetry instrumentation
       |
       +------ Metrics --------> Prometheus
       |                            |
       |                            v
       |                         Grafana
       |
       +------ Traces ---------> Trace Backend
       |
       +------ Logs -----------> Log Backend
```

Typical Spring Boot integrations:

- Micrometer for application metrics.
- Micrometer Tracing / OpenTelemetry integration for distributed tracing.
- Prometheus registry for metrics scraping.
- Grafana for dashboards.

Example Prometheus metrics:

```text
http_server_requests_seconds_count
http_server_requests_seconds_sum
jvm_memory_used_bytes
process_cpu_usage
```

Exact metric names depend on the instrumentation and configuration.

### 4. Production considerations

- Use consistent trace and request correlation.
- Avoid high-cardinality metric labels.
- Do not put customer IDs or request IDs into metric labels.
- Protect telemetry endpoints.
- Define retention and sampling policies.
- Monitor the monitoring infrastructure itself.
- Ensure sensitive data is not exposed in traces or logs.

### 5. Follow-up questions

1. **Metrics vs logs vs traces?** Metrics show aggregate behavior, logs record events, traces show request execution across components.
2. **Why is high-cardinality dangerous?** It can create excessive time series and increase storage and query costs.
3. **Does OpenTelemetry store telemetry?** It provides instrumentation and collection/export capabilities; a backend is needed for storage and analysis.

</details>

## Q16. Explain SLI, SLO, SLA, and error budgets.

<details>
<summary>Q16. Explain SLI, SLO, SLA, and error budgets.</summary>

### 1. Interview-ready answer

- **SLI:** A measurable indicator of service performance or reliability.
- **SLO:** A target for an SLI over a defined time window.
- **SLA:** A formal agreement with customers that may include consequences if targets are missed.
- **Error budget:** The amount of unreliability allowed by the SLO.

### 2. Simple explanation

Suppose a service has a 99.9% monthly availability SLO.

The allowed downtime/error budget is the remaining 0.1% of the measurement period, according to the agreed SLI definition.

### 3. Technical deep dive

For a 30-day month:

\[
30 \times 24 \times 60 = 43{,}200 \text{ minutes}
\]

At 99.9% availability:

\[
43{,}200 \times 0.001 = 43.2 \text{ minutes}
\]

The service's error budget is 43.2 minutes under a time-based availability definition.

For request-based availability, the calculation may instead use eligible good and bad requests.

### 4. Production considerations

- Choose SLIs that reflect user experience.
- Define the measurement window.
- Separate availability and latency objectives where appropriate.
- Use error-budget burn rates to identify rapidly worsening reliability.
- Slow risky releases when the budget is being consumed too quickly.
- Avoid defining targets that teams cannot measure reliably.

### 5. Follow-up questions

1. **Is 99.9% always a good SLO?** No. It depends on customer expectations, business impact, cost, and technical capability.
2. **Does an SLA always equal an SLO?** No. An SLO is an internal or service target; an SLA is a formal customer commitment.
3. **What do you do when the error budget is exhausted?** Follow the organization's reliability policy, often prioritizing reliability work and limiting risky changes.

</details>

---

# Part 6 — DevOps and Senior Engineering Leadership

## Q17. What are Helm and GitOps? Explain how Argo CD works.

<details>
<summary>Q17. What are Helm and GitOps? Explain how Argo CD works.</summary>

### 1. Interview-ready answer

Helm is a package manager for Kubernetes that uses charts to define and deploy Kubernetes resources.

GitOps is an operational model where Git repositories hold the desired system configuration, and automation reconciles the running environment to match that desired state.

Argo CD is a GitOps continuous delivery tool for Kubernetes.

### 2. Simple explanation

A developer updates the application's Kubernetes configuration in Git.

Argo CD notices the change and synchronizes the Kubernetes cluster to match the declared configuration.

### 3. Technical deep dive

```text
Developer
   |
   v
Git Repository
   |
   v
Argo CD
   |
   | Compare desired vs actual state
   v
Kubernetes API
   |
   v
Deploy / Reconcile Workloads
```

Helm chart example:

```text
task-api/
  Chart.yaml
  values.yaml
  templates/
    deployment.yaml
    service.yaml
    ingress.yaml
```

Helm helps package reusable deployment templates with environment-specific values.

### 4. Production considerations

- Protect Git repositories and deployment credentials.
- Review production configuration changes.
- Use separate environment values.
- Define rollback procedures.
- Manage secrets outside ordinary plaintext Git files.
- Monitor synchronization and health.
- Avoid uncontrolled manual changes that create drift.

GitOps improves traceability, but does not automatically guarantee safe deployments or good application health.

### 5. Follow-up questions

1. **Helm vs Argo CD?** Helm packages and templates Kubernetes resources; Argo CD reconciles desired state from Git.
2. **What is configuration drift?** The actual cluster state differs from the desired declared configuration.
3. **Can Argo CD deploy Helm charts?** Yes. It supports Helm-based application sources.

</details>

## Q18. Explain Terraform and Infrastructure as Code.

<details>
<summary>Q18. Explain Terraform and Infrastructure as Code.</summary>

### 1. Interview-ready answer

Infrastructure as Code (IaC) means defining and managing infrastructure through version-controlled configuration rather than manual console operations.

Terraform is a declarative IaC tool that uses configuration files to describe desired infrastructure and calculates the changes needed to reach that state.

### 2. Simple explanation

Instead of manually creating a database, network, and Kubernetes cluster through a cloud console, define them in code and apply the configuration consistently.

### 3. Technical deep dive

Basic Terraform example:

```hcl
resource "google_storage_bucket" "documents" {
  name     = "example-documents-bucket"
  location = "US"

  uniform_bucket_level_access = true
}
```

Typical workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Terraform uses state to map declared resources to real infrastructure.

### 4. Production considerations

- Protect and secure remote state.
- Use locking where supported by the backend.
- Separate environments and manage dependencies.
- Review plans before applying changes.
- Avoid hardcoded secrets.
- Use modules for reusable infrastructure.
- Understand destructive changes before approval.
- Avoid multiple uncontrolled writers to the same state.

### 5. Follow-up questions

1. **What is Terraform state?** A record that maps Terraform-managed resources to real infrastructure.
2. **Why use remote state?** To support shared collaboration, controlled access, and centralized state management.
3. **What is drift detection?** Identifying differences between declared infrastructure and actual infrastructure.

</details>

## Q19. Design a CI/CD pipeline for a Java Spring Boot microservice.

<details>
<summary>Q19. Design a CI/CD pipeline for a Java Spring Boot microservice.</summary>

### 1. Interview-ready answer

A CI/CD pipeline should automatically validate code, build artifacts, execute tests, scan for vulnerabilities, publish immutable artifacts, and deploy through controlled environments.

For a Java Spring Boot service, a typical pipeline includes:

1. Source checkout.
2. Compilation.
3. Unit tests.
4. Integration tests.
5. Static analysis.
6. Dependency and container scanning.
7. Build container image.
8. Publish image.
9. Deploy to a test environment.
10. Run smoke tests.
11. Promote to production with health checks and rollback capability.

### 2. Simple explanation

Every code change should prove that it builds, passes tests, and can be deployed safely before reaching production.

### 3. Technical deep dive

```text
Git Commit / Pull Request
          |
          v
      Compile
          |
          v
      Unit Tests
          |
          v
  Integration Tests
          |
          v
 Static / Security Scan
          |
          v
   Build Container
          |
          v
   Publish Image
          |
          v
    Deploy Staging
          |
          v
   Smoke / E2E Tests
          |
          v
  Production Approval
          |
          v
   Progressive Deploy
          |
          v
     Health Checks
```

Example Maven commands:

```bash
./mvnw clean verify
./mvnw package
```

Use the same immutable image artifact across environments rather than rebuilding different images for each environment.

### 4. Production considerations

- Use immutable versioned artifacts.
- Protect credentials and signing keys.
- Generate SBOMs where appropriate.
- Scan dependencies and container images.
- Require review and approval for sensitive production changes.
- Use canary or blue-green deployment when appropriate.
- Validate readiness before shifting traffic.
- Support automated rollback or traffic reversal.
- Keep database migrations backward compatible.

### 5. Follow-up questions

1. **CI vs CD?** Continuous integration validates changes frequently; continuous delivery/deployment automates release preparation or production deployment.
2. **Why use immutable images?** The artifact tested in staging should be the artifact deployed in production.
3. **How do you handle database schema changes?** Use backward-compatible expand-and-contract migrations and coordinate application rollout.

</details>

## Q20. Compare blue-green and canary deployments.

<details>
<summary>Q20. Compare blue-green and canary deployments.</summary>

### 1. Interview-ready answer

Blue-green and canary are progressive deployment strategies designed to reduce release risk.

- **Blue-green:** Maintain two production-like environments. Deploy the new version to the inactive environment, validate it, and switch traffic.
- **Canary:** Gradually expose a small percentage of production traffic to the new version, observe results, and increase traffic if healthy.

### 2. Simple explanation

Blue-green:

Switch all traffic from the old environment to the new environment after validation.

Canary:

Send 5% of traffic to the new version, then 25%, 50%, and eventually 100%, if the metrics remain healthy.

### 3. Technical deep dive

Blue-green:

```text
             Load Balancer
                  |
           Traffic Switch
             /       \
        Blue v1     Green v2
        Inactive     Active
```

Canary:

```text
             Load Balancer
                  |
           Traffic Routing
              /       \
        Stable v1    Canary v2
          95%           5%
```

Canary rollout can be controlled by an ingress controller, service mesh, or deployment platform.

### 4. Production considerations

Blue-green:

- Fast traffic switching.
- Easier rollback by switching back.
- Requires duplicate or sufficient environment capacity.
- Database compatibility is still essential.

Canary:

- Limits initial exposure.
- Requires reliable metrics and traffic control.
- Needs careful analysis of user cohorts and traffic distribution.
- Rollback can be automatic based on defined thresholds.

Neither strategy makes incompatible database migrations safe automatically.

### 5. Follow-up questions

1. **Which strategy is cheaper?** It depends on infrastructure capacity and traffic management; blue-green often requires two environments.
2. **Can canary deployment use 1% traffic?** Yes, if the routing infrastructure supports it and the sample size is meaningful.
3. **How do you decide whether to promote a canary?** Use defined health metrics such as error rate, latency, saturation, and business indicators.

</details>

---

# Part 7 — Senior Behavioral and Ownership Rounds

These prompts are intentionally scenario-based. Use real examples from your experience rather than memorized generic answers.

## Q21. Tell me about a technical failure or production incident you owned.

<details>
<summary>Q21. Tell me about a technical failure or production incident you owned.</summary>

### 1. Interview-ready answer framework

Use STAR:

- **Situation:** What was happening?
- **Task:** What responsibility did you own?
- **Action:** What did you investigate and change?
- **Result:** What was the measurable outcome and what did you learn?

A senior engineer should demonstrate calm incident response, technical diagnosis, communication, and prevention.

### 2. Simple explanation

The interviewer is not expecting a perfect history.

They want to know whether you take responsibility, understand the technical issue, and improve the system after the incident.

### 3. Example structure

**Situation:** A production service experienced elevated latency and message backlog.

**Task:** I was responsible for identifying the bottleneck and restoring service.

**Action:**
- Checked service-level metrics and distributed traces.
- Identified downstream database saturation.
- Reduced unnecessary concurrency and applied controlled backpressure.
- Coordinated with the team to restore normal processing.
- Added alerts and capacity safeguards.

**Result:** Explain the actual recovery time, impact reduction, or measurable improvement if you have verified figures.

### 4. Follow-up questions

1. **What would you do differently?** Explain a concrete improvement based on what the incident revealed.
2. **How did you communicate with stakeholders?** Describe updates, impact, mitigation, and recovery.
3. **How did you prevent recurrence?** Discuss permanent corrective actions and measurable monitoring.

</details>

## Q22. Describe a technical disagreement with another engineer or architect.

<details>
<summary>Q22. Describe a technical disagreement with another engineer or architect.</summary>

### 1. Interview-ready answer framework

A senior engineer should demonstrate that disagreements are resolved through evidence and business trade-offs rather than authority or personal preference.

Explain:

1. What the disagreement was.
2. What alternatives existed.
3. What criteria were used.
4. How the decision was made.
5. How you supported the final decision.

### 2. Example structure

Suppose the team disagreed about synchronous REST calls versus asynchronous Kafka communication.

You can explain:

- The business requirement for response time and consistency.
- Operational complexity.
- Failure handling.
- Ordering and replay requirements.
- Team experience and supportability.
- The selected design and why.

### 3. Follow-up questions

1. **What if your preferred approach was rejected?** Support the agreed decision unless it creates a material safety, compliance, or reliability issue.
2. **How do you challenge a senior architect?** Use evidence, alternatives, measurable trade-offs, and respectful discussion.
3. **When do you escalate?** When risks remain unresolved and materially affect business, security, compliance, or system reliability.

</details>

## Q23. How do you demonstrate ownership beyond your assigned coding tasks?

<details>
<summary>Q23. How do you demonstrate ownership beyond your assigned coding tasks?</summary>

### 1. Interview-ready answer

Ownership means taking responsibility for outcomes, not merely completing assigned implementation tasks.

A senior engineer considers:

- Business requirements.
- Design quality.
- Production reliability.
- Security.
- Operational support.
- Documentation.
- Team knowledge.
- Long-term maintainability.

### 2. Example structure

Describe a situation where you identified a production or architectural gap that was outside your immediate task.

Explain how you:

1. Identified the issue.
2. Evaluated its impact.
3. Communicated the risk.
4. Coordinated the solution.
5. Followed through to deployment and verification.

### 3. Follow-up questions

1. **How do you avoid becoming a bottleneck?** Delegate ownership, document decisions, and enable other engineers.
2. **What if priorities conflict?** Make trade-offs visible and align with business impact.
3. **How do you measure ownership?** Outcomes such as reliability, delivery quality, reduced operational burden, and team capability.

</details>

## Q24. How do you estimate work and negotiate scope when deadlines are unrealistic?

<details>
<summary>Q24. How do you estimate work and negotiate scope when deadlines are unrealistic?</summary>

### 1. Interview-ready answer

I break work into deliverable components, identify dependencies and risks, estimate using available evidence, and communicate uncertainty.

If a deadline is unrealistic, I present options:

- Reduce scope.
- Deliver in phases.
- Add capacity where parallelization is possible.
- Move the deadline.
- Accept explicitly documented risk.

The objective is to reach a transparent decision rather than silently compromise quality.

### 2. Simple explanation

If the full feature takes six weeks but the business needs something in two weeks, identify a safe two-week MVP and define what moves to the next release.

### 3. Technical deep dive

A useful estimation breakdown:

| Area | Questions |
|---|---|
| Requirements | Are acceptance criteria clear? |
| Design | Are architecture decisions known? |
| Dependencies | Are external teams or APIs involved? |
| Implementation | What can be parallelized? |
| Testing | What integration and regression work is required? |
| Deployment | Are migrations and rollout risks understood? |
| Contingency | What uncertainty remains? |

### 4. Follow-up questions

1. **What if management refuses to reduce scope or move the deadline?** Explain the risks and document the decision; do not hide technical or operational risks.
2. **How do you estimate unfamiliar technology?** Use a time-boxed spike or proof of concept.
3. **How do you avoid padding estimates?** Base them on decomposition, evidence, historical delivery, and explicit uncertainty.

</details>

---

# Document 20 — Senior Interview Review

## 1. Topic coverage map

| Area | Topics |
|---|---|
| Kafka advanced | Streams vs Connect, exactly-once, compaction |
| API design | REST/gRPC/GraphQL, versioning, idempotency, pagination |
| Security | OWASP, SQL injection, CSRF, mTLS, secrets |
| Java concurrency | CountDownLatch, Semaphore, ForkJoinPool, Structured Concurrency, Virtual Threads |
| Observability | Prometheus, Grafana, OpenTelemetry, SLI/SLO/SLA |
| DevOps | Helm, GitOps, Argo CD, Terraform, CI/CD, deployment strategies |
| Leadership | Production failure, conflict, ownership, estimation |

## 2. Architecture decision cheat sheet

| Requirement | Likely choice |
|---|---|
| Service-to-service strongly typed RPC | gRPC |
| Broadly interoperable public API | REST |
| Flexible client-selected data | GraphQL |
| External database integration with Kafka | Kafka Connect |
| Stateful stream processing | Kafka Streams |
| Latest value per Kafka key | Compacted topic |
| Prevent duplicate payment requests | Durable idempotency key |
| Deep pagination | Keyset pagination |
| Service-to-service certificate authentication | mTLS |
| High-concurrency blocking I/O | Virtual threads, with bounded resources |
| Related concurrent subtasks | Structured concurrency where supported |
| Distributed request tracing | OpenTelemetry |
| Kubernetes deployment from Git | GitOps / Argo CD |

## 3. Senior-level integrated scenarios

1. Your Kafka Streams application processes an event and updates an external PostgreSQL database. How do you handle failures between the two systems?
2. A mobile application retries a payment request after a timeout. How do you prevent duplicate charges?
3. A GraphQL endpoint causes database saturation due to nested queries. How would you protect it?
4. Your microservices use mTLS, but one service can still access another service's sensitive operation. What is missing?
5. Your Spring Boot application supports 20,000 concurrent requests using virtual threads, but PostgreSQL connections are exhausted. What would you change?
6. P99 latency rises while average latency remains healthy. How do you investigate?
7. A GitOps deployment reports healthy Kubernetes resources, but users receive errors. What additional checks are needed?
8. A canary release has low technical error rates but a decline in successful payments. Should it be promoted?
9. Two architects disagree about Kafka versus synchronous REST for a business workflow. How do you decide?
10. The business requests a release in two weeks, but your assessment says six weeks. How do you negotiate scope and risk?

## 4. Readiness checklist

- [ ] Explain Kafka Streams, Connect, and log compaction.
- [ ] Explain Kafka exactly-once boundaries.
- [ ] Compare REST, gRPC, and GraphQL.
- [ ] Explain API compatibility and versioning.
- [ ] Implement durable idempotency.
- [ ] Compare offset and keyset pagination.
- [ ] Explain major OWASP security risks.
- [ ] Explain SQL injection and CSRF defenses.
- [ ] Explain mTLS and secrets management.
- [ ] Understand Java concurrency utilities.
- [ ] Explain Structured Concurrency and its Java version history.
- [ ] Explain virtual thread limitations.
- [ ] Design metrics, logs, and traces.
- [ ] Explain SLI, SLO, SLA, and error budgets.
- [ ] Explain Helm, GitOps, Argo CD, and Terraform.
- [ ] Design a CI/CD pipeline.
- [ ] Compare blue-green and canary releases.
- [ ] Prepare four real leadership stories: incident, disagreement, ownership, and estimation.

## 5. Practical exercise — apply to task-api-lab

Extend your Java 21 Spring Boot project with a senior-level architecture review:

1. Add an idempotency mechanism to task creation or another appropriate operation.
2. Document REST API versioning and compatibility rules.
3. Add OpenTelemetry tracing and useful application metrics.
4. Define a basic SLO for API availability and latency.
5. Add a GitHub Actions CI pipeline for tests and image building.
6. Prepare a Helm chart for Kubernetes deployment.
7. Define a canary or blue-green deployment strategy.
8. Document how secrets and service identities are managed.
9. Add a Kafka event-processing failure scenario and recovery design.
10. Write a short architecture decision record (ADR) explaining one important technology trade-off.

**Final principle:** At senior and architect level, knowing a technology is not enough. You must explain why you chose it, what alternatives you considered, what can fail, how you detect that failure, and how the system recovers.