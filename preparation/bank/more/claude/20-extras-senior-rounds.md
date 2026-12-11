# 20 — Extras for Senior Rounds: Kafka, APIs, Security, Concurrency, Observability & DevOps

<details>
<summary><strong>Q1. Kafka Streams versus Kafka Connect versus plain consumers.</strong></summary>

### 1. Naive explanation

Kafka Connect moves data in and out of Kafka without code. Kafka Streams is a library for transforming data inside Kafka. A plain consumer is the do-it-yourself option.

### 2. Deep technical understanding

| Tool | Purpose | Use when |
|---|---|---|
| Kafka Connect | Source and sink connectors (databases, object storage, search) | Integrating external systems, CDC with Debezium |
| Kafka Streams | Stateful stream processing library (joins, aggregations, windows) in your JVM app | Real-time transformations with local state |
| Plain consumer | Custom processing logic | Simple per-message handling or special requirements |

- Streams keeps state in local stores backed by changelog topics, and scales by partitions.
- Streams runs inside your application, so there is no separate cluster to operate.

### 3. Interview-ready answer

I use Connect for integration, Streams for stateful stream processing, and plain consumers for simple message handling, choosing the lowest-complexity tool that fits.

### Follow-up questions

**Q: How does Kafka Streams recover state after a crash?**

It restores local state from the changelog topic, which is why standby replicas can speed up failover.

</details>

<details>
<summary><strong>Q2. What does exactly-once mean in Kafka, and what are its limits?</strong></summary>

### 1. Naive explanation

Exactly-once means the effect of processing a message happens once even if retries and crashes occur, within Kafka's own read-process-write cycle.

### 2. Deep technical understanding

- Idempotent producer: prevents duplicates from producer retries within a partition.
- Transactions: atomically write to multiple partitions and commit consumer offsets in the same transaction.
- Consumers must use `isolation.level=read_committed` to ignore aborted data.
- Kafka Streams enables it with `processing.guarantee=exactly_once_v2`.
- Limit: it covers Kafka to Kafka flows. Side effects in external systems (a database write, an HTTP call, an email) are not covered, so those need idempotent design or an outbox.

### 3. Interview-ready answer

Exactly-once in Kafka combines idempotent producers and transactions for read-process-write within Kafka. For external side effects I still design idempotent consumers.

### Follow-up questions

**Q: Why is end-to-end exactly-once hard?**

Any non-transactional external system can perform the action but fail before the offset commit, causing a duplicate on retry.

</details>

<details>
<summary><strong>Q3. What is log compaction and when do you use compacted topics?</strong></summary>

### 1. Naive explanation

A compacted topic keeps only the latest value for each key, instead of deleting by age. It works like a table of current values.

### 2. Deep technical understanding

- Set `cleanup.policy=compact` (optionally `compact,delete`).
- The log cleaner removes older records for a key, but compaction is not immediate, so consumers may still see older values.
- A record with a key and `null` value is a tombstone, which deletes the key after a retention period.
- Use cases: changelog and state topics, reference data, configuration, rebuilding caches or `KTable`s.
- Ordering by key is preserved, and records must have non-null keys.

### 3. Interview-ready answer

Compacted topics store the latest state per key, which suits state and reference data. I remember that compaction is eventual and that tombstones are how deletion is expressed.

### Follow-up questions

**Q: Can a consumer rely on seeing only the latest value?**

No. It may read older values until the cleaner runs, so consumers must tolerate seeing history.

</details>

<details>
<summary><strong>Q4. REST versus gRPC versus GraphQL.</strong></summary>

### 1. Naive explanation

REST exposes resources over HTTP. gRPC calls remote functions with compact binary messages. GraphQL lets the client ask for exactly the fields it needs.

### 2. Deep technical understanding

| | REST | gRPC | GraphQL |
|---|---|---|---|
| Format | JSON over HTTP | Protocol Buffers over HTTP/2 | JSON, single endpoint |
| Strength | Simple, cacheable, ubiquitous | Fast, strongly typed, streaming | Flexible queries, avoids over- and under-fetching |
| Weakness | Over- or under-fetching | Browser support needs a proxy, less human-readable | Caching and query cost control are harder |
| Typical use | Public APIs | Internal service-to-service | Aggregating data for UIs |

- GraphQL needs query depth and complexity limits, and attention to N+1 resolver problems.

### 3. Interview-ready answer

I use REST for public APIs, gRPC for internal low-latency calls and streaming, and GraphQL when many clients need flexible views of aggregated data.

### Follow-up questions

**Q: Why is gRPC efficient?**

Binary serialization, HTTP/2 multiplexing and generated typed clients reduce size and overhead.

</details>

<details>
<summary><strong>Q5. API versioning strategies.</strong></summary>

### 1. Naive explanation

When you must change an API in a breaking way, versioning lets old clients keep working while new clients use the new behavior.

### 2. Deep technical understanding

- URL versioning (`/v2/orders`): explicit and easy to route.
- Header or media type versioning: cleaner URLs, harder to test manually.
- Query parameter versioning: simple but less common.
- Prefer backward-compatible evolution: add optional fields, never remove or repurpose existing ones.
- Plan a deprecation policy with notice, metrics on old version use, and a sunset date.

### 3. Interview-ready answer

I evolve APIs compatibly where possible, use explicit versioning for breaking changes, and track usage so old versions can be retired deliberately.

### Follow-up questions

**Q: What counts as a breaking change?**

Removing or renaming fields, changing types or semantics, or making an optional input required.

</details>

<details>
<summary><strong>Q6. How do idempotency keys make APIs safe to retry?</strong></summary>

### 1. Naive explanation

The client attaches a unique key to a request. If the same key arrives again, the server returns the original result instead of doing the work twice.

### 2. Deep technical understanding

- Client sends an `Idempotency-Key` header, typically a UUID, for non-idempotent operations such as payments.
- Server stores the key with a hash of the request and the stored response, protected by a unique constraint.
- A repeated key with the same payload returns the stored result. The same key with a different payload is rejected.
- Handle concurrent duplicates: the first request marks the key "in progress" and others wait or receive a conflict.
- Keys expire after a retention window.

### 3. Interview-ready answer

I persist the key and outcome behind a unique constraint, return the stored response for repeats, and handle in-flight duplicates, so client retries and network failures cannot double-charge.

### Follow-up questions

**Q: Where do you store keys?**

In the same database transaction as the business change when possible, otherwise in a fast store with a clear failure policy.

</details>

<details>
<summary><strong>Q7. OWASP Top 10: what matters most for Java backends?</strong></summary>

### 1. Naive explanation

It is a list of the most common web application security failures. Knowing it helps you check your own code against typical mistakes.

### 2. Deep technical understanding

Key categories and typical Java defenses:
- Broken access control: enforce authorization server-side on every request, including object-level checks.
- Injection: parameterized queries, input validation.
- Cryptographic failures: TLS everywhere, strong hashing (bcrypt, Argon2) for passwords, no custom crypto.
- Insecure design: threat modeling, rate limiting.
- Security misconfiguration: lock down actuator endpoints, remove default credentials, secure headers.
- Vulnerable components: dependency scanning and updates.
- Authentication failures: MFA, secure session and token handling.
- Integrity failures: avoid unsafe deserialization.
- Logging failures: log security events, never secrets.
- SSRF: validate and restrict outbound URLs.

### 3. Interview-ready answer

I focus on enforced authorization, parameterized queries, safe dependency and configuration management, and secure handling of secrets and tokens, backed by automated scanning in CI.

### Follow-up questions

**Q: What is the most common real-world failure?**

Broken access control, such as an endpoint that returns another user's data when the id is changed.

</details>

<details>
<summary><strong>Q8. How do you prevent SQL injection and CSRF?</strong></summary>

### 1. Naive explanation

SQL injection is user input being treated as SQL code. CSRF is a malicious site making your browser send a request to a site where you are logged in.

### 2. Deep technical understanding

SQL injection:
- Use parameterized queries or JPA named parameters, never string concatenation.
- Validate and whitelist sort columns or table names, which cannot be parameters.
- Use least-privilege database accounts.

CSRF:
- Relevant when the browser sends credentials automatically, such as session cookies.
- Defenses: CSRF tokens, `SameSite` cookies, and checking origin headers.
- Pure token-in-header APIs (for example a bearer token set by JavaScript) are not CSRF-prone, but tokens stored in browser storage are exposed to XSS, so protect against XSS as well.

### 3. Interview-ready answer

I parameterize every query and restrict database permissions. For browser sessions I use CSRF protection with SameSite cookies, and for token APIs I focus on XSS and token storage.

### 4. Practical example

```java
@Query("select u from User u where u.email = :email")
Optional<User> findByEmail(@Param("email") String email);
```

### Follow-up questions

**Q: Does an ORM make you immune to injection?**

No. String-concatenated JPQL or native queries are still vulnerable.

</details>

<details>
<summary><strong>Q9. What are mTLS and good secrets management practices?</strong></summary>

### 1. Naive explanation

In normal TLS only the client checks the server's identity. In mutual TLS both sides prove who they are with certificates. Secrets management means keeping passwords and keys out of code and rotating them.

### 2. Deep technical understanding

- mTLS authenticates service-to-service calls and encrypts traffic. A service mesh can automate certificate issuance and rotation.
- Secrets: never commit them or bake them into images. Use a secret manager (Vault, a cloud secret manager) or Kubernetes Secrets with encryption at rest and access control.
- Prefer short-lived credentials and workload identity (for example identity bound to a Kubernetes service account) over long-lived keys.
- Rotate regularly, audit access, and scan repositories for leaked secrets.

### 3. Interview-ready answer

I use mTLS for strong service identity, inject secrets at runtime from a secret manager with least privilege and rotation, and prefer short-lived, identity-based credentials.

### Follow-up questions

**Q: A secret was committed to Git. What do you do?**

Revoke and rotate it immediately. Removing it from history is not enough, because it should be treated as compromised.

</details>

<details>
<summary><strong>Q10. Explain CountDownLatch, CyclicBarrier, Semaphore and ForkJoinPool.</strong></summary>

### 1. Naive explanation

A latch waits for a number of events. A barrier makes a group wait for each other. A semaphore limits how many can enter. Fork/Join splits big tasks into smaller ones.

### 2. Deep technical understanding

| Tool | Behavior |
|---|---|
| `CountDownLatch` | One-time gate: waiters proceed when the count reaches zero |
| `CyclicBarrier` | Threads wait for each other at a point, reusable |
| `Semaphore` | Limits concurrent access using permits, useful for throttling |
| `ForkJoinPool` | Work-stealing pool for divide-and-conquer recursive tasks |

- `parallelStream()` and default `CompletableFuture` async use the common ForkJoin pool, so blocking tasks there can starve other work.
- Use a `Semaphore` to cap concurrent calls to a limited downstream resource.

### 3. Interview-ready answer

I pick the primitive by coordination need: latch for one-time completion, barrier for phased group sync, semaphore for concurrency limits, and fork/join for CPU-bound recursive splitting.

### 4. Practical example

```java
CountDownLatch done = new CountDownLatch(3);
for (int i = 0; i < 3; i++) {
    executor.submit(() -> { try { work(); } finally { done.countDown(); } });
}
done.await();
```

### Follow-up questions

**Q: Why put `countDown()` in a `finally` block?**

If a task throws, the latch would never reach zero and the waiter would hang.

</details>

<details>
<summary><strong>Q11. What are structured concurrency and the pitfalls of virtual threads?</strong></summary>

### 1. Naive explanation

Virtual threads are very cheap threads, so you can use one per task even for blocking code. Structured concurrency treats related tasks as a group that starts and ends together.

### 2. Deep technical understanding

- Virtual threads (final in Java 21) let blocking I/O code scale to huge concurrency.
- Do not pool them. Create one per task.
- Pinning: blocking inside a `synchronized` block can pin the carrier thread in Java 21 and reduce scalability. Prefer `ReentrantLock` for blocking sections.
- They do not speed up CPU-bound work.
- Downstream resources are still limited (database pool, rate limits), so cap concurrency with a `Semaphore` or bounded pool.
- Heavy `ThreadLocal` usage multiplies memory across millions of threads.
- Structured concurrency (`StructuredTaskScope`) was a preview feature in Java 21, so it needs preview flags and its API may change.

### 3. Interview-ready answer

Virtual threads make blocking code scale for I/O-bound work, but they do not remove downstream limits. I watch for pinning, avoid pooling them, and bound concurrency toward scarce resources.

### Follow-up questions

**Q: Should you replace all thread pools with virtual threads?**

No. CPU-bound work and anything needing bounded parallelism still needs sized pools or limits.

</details>

<details>
<summary><strong>Q12. Observability: metrics, logs and traces, and the RED and USE methods.</strong></summary>

### 1. Naive explanation

Metrics tell you something is wrong, logs tell you what happened, and traces show where in the request path the time went.

### 2. Deep technical understanding

- Metrics: numeric time series, cheap and good for alerting. Prometheus typically scrapes them and Grafana visualizes them.
- Logs: structured (JSON), with correlation ids.
- Traces: spans across services, via OpenTelemetry.
- RED method for services: Rate, Errors, Duration. USE method for resources: Utilization, Saturation, Errors.
- Alert on user-facing symptoms (error rate, latency) rather than only on causes (CPU).
- Watch label cardinality in metrics, since high-cardinality labels can overload the backend.

### 3. Interview-ready answer

I instrument services with RED metrics, structured correlated logs and distributed traces, alert on symptoms tied to SLOs, and use USE for infrastructure saturation.

### Follow-up questions

**Q: What is high cardinality and why is it dangerous?**

Labels with huge numbers of distinct values (user ids, request ids) create enormous numbers of time series and degrade the metrics system.

</details>

<details>
<summary><strong>Q13. SLI, SLO, SLA and error budgets.</strong></summary>

### 1. Naive explanation

An SLI is a measurement, an SLO is the target for it, an SLA is the contractual promise with consequences, and the error budget is how much failure you are allowed.

### 2. Deep technical understanding

- SLI example: percentage of requests that succeed under 300 ms.
- SLO example: 99.9% over 30 days.
- Error budget: 100% minus the SLO, which here is 0.1%, about 43 minutes of allowed unavailability per 30 days.
- SLA: external commitment, usually looser than the internal SLO.
- Burning the budget too fast triggers a slowdown of risky releases and a focus on reliability. Alert on burn rate.

### 3. Interview-ready answer

SLIs measure, SLOs set targets, and error budgets turn reliability into a decision tool for balancing feature velocity against stability. SLAs are the contractual layer on top.

### Follow-up questions

**Q: Why not target 100%?**

It is practically unattainable and extremely costly, and it blocks all change.

</details>

<details>
<summary><strong>Q14. How do you design a CI/CD pipeline, and compare blue-green, canary and rolling deployments?</strong></summary>

### 1. Naive explanation

A pipeline automatically builds, tests and ships code. Deployment strategies decide how new versions replace old ones with the least risk.

### 2. Deep technical understanding

Pipeline stages: build, unit tests, static analysis and dependency scan, integration tests, build image, deploy to staging with smoke tests, promote to production, and monitor.

| Strategy | How it works | Trade-off |
|---|---|---|
| Rolling | Replace instances gradually | Mixed versions run together, slower rollback |
| Blue-green | Two full environments, switch traffic | Instant rollback, double capacity cost |
| Canary | Send a small share of traffic to the new version | Needs good metrics and traffic routing |

- Database changes must be backward compatible so old and new versions can coexist.
- Automate rollback on error-rate or latency regression.

### 3. Interview-ready answer

I build a pipeline with fast feedback and security checks, deploy with canary or rolling for safety with automated metric-based rollback, and keep schema changes backward compatible.

### Follow-up questions

**Q: Why are database migrations the hard part of rollback?**

Rolling code back is easy, but data and schema changes are not, so use compatible, staged changes.

</details>

<details>
<summary><strong>Q15. Helm, GitOps (ArgoCD) and Terraform: what does each do?</strong></summary>

### 1. Naive explanation

Terraform creates the infrastructure. Helm packages and templates Kubernetes applications. GitOps tools like ArgoCD make the cluster match what is declared in Git.

### 2. Deep technical understanding

- Terraform: declarative infrastructure as code with state, plan and apply (networks, clusters, databases).
- Helm: charts with templated manifests and values per environment.
- GitOps: Git is the single source of truth. ArgoCD continuously reconciles the cluster to the repository and reports drift.
- Benefits: auditability through Git history, repeatability, and rollback by reverting a commit.
- Protect state files and secrets, and review changes through pull requests.

### 3. Interview-ready answer

I provision infrastructure with Terraform, package applications with Helm, and deploy through GitOps so that every change is reviewed, versioned and reversible.

### Follow-up questions

**Q: What is configuration drift?**

When the running environment differs from what is declared. GitOps reconciliation detects and corrects it.

</details>

<details>
<summary><strong>Q16. How do you answer behavioral questions on failure, ownership and scope?</strong></summary>

### 1. Naive explanation

Interviewers want to see how you behave when things go wrong or are unclear. A clear, honest, structured story shows judgment and growth.

### 2. Deep technical understanding

Use the STAR structure (Situation, Task, Action, Result) and add a closing lesson.

- Failure: pick a real, moderate failure, own your part without blame, explain what you did to fix it, and what changed afterward (a process, test or alert).
- Ownership: show you acted beyond your assigned scope, for example chasing a production issue to root cause and preventing recurrence.
- Scope and estimates: show you clarify requirements, split work, communicate risk early, and negotiate trade-offs using impact and effort.
- Quantify outcomes where honest (latency, incidents, time saved).
- Prepare three or four stories you can adapt to several questions.

### 3. Interview-ready answer

I answer with a concise STAR story about a real situation, state my specific contribution, the measurable result, and what I changed in how I work afterward.

### Follow-up questions

**Q: How do you handle a question about a failure when you cannot think of a big one?**

Use a smaller genuine example and focus on the learning and the process improvement, rather than inventing something dramatic.

</details>
