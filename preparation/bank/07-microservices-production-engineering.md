# 07 — Microservices & Production Engineering

**Filename:** `07-microservices-production-engineering.md`  
**Preparation level:** Senior Java Backend Engineer / Solution Architect

---

<details>
<summary><strong>1. What are microservices, and when should you use them?</strong></summary>

### 1. Naive explanation

Imagine an e-commerce application.

A monolithic application may contain:

- Order management
- Payment processing
- Inventory
- Customer management
- Notifications

All these modules run as one deployable application.

With microservices, we separate independently deployable business capabilities into services.

For example, Order Service, Payment Service, and Inventory Service.

### 2. Interview-ready answer

Microservices architecture decomposes an application into independently deployable services organized around business capabilities.

Each service owns a well-defined responsibility and communicates with other services through APIs or asynchronous messaging.

Benefits include:

- Independent deployment.
- Independent scaling.
- Technology flexibility.
- Better organizational ownership.
- Fault isolation when designed correctly.

However, microservices introduce distributed-system complexity, including network failures, eventual consistency, service discovery, observability, and operational overhead.

I would not choose microservices simply because an application is growing. I would consider team structure, domain boundaries, scaling requirements, deployment independence, and operational maturity.

### 3. Technical deep dive

A good microservice boundary should align with a business capability or domain boundary.

For example:

```text
Order Service
  - Create order
  - Cancel order
  - Track order

Payment Service
  - Authorize payment
  - Capture payment
  - Refund payment

Inventory Service
  - Reserve stock
  - Release stock
  - Update availability
```

Each service should own its data. Avoid multiple services directly modifying the same database tables.

A service boundary is not necessarily one entity or one database table. It should reflect business invariants and transactional boundaries.

### 4. Visual example

```text
             API Gateway
                  |
       +----------+----------+
       |          |          |
     Order     Payment   Inventory
     Service   Service    Service
       |          |          |
    Order DB   Payment DB  Inventory DB
```

**Follow-up questions**

1. What is the biggest disadvantage of microservices?
    - Distributed-system complexity and operational overhead.
2. Should every microservice have its own database?
    - It should own its data and prevent other services from directly modifying it. Separate physical databases are not mandatory in every deployment, but logical ownership must be clear.
3. When would you choose a monolith?
    - When the domain and team are small, deployment independence is not needed, or operational maturity is insufficient.

</details>

<details>
<summary><strong>2. How do you decide microservice boundaries?</strong></summary>

### 1. Naive explanation

Do not split services simply because a database has different tables.

Split based on business responsibilities.

For example, payment processing has different business rules from inventory management.

### 2. Interview-ready answer

I use Domain-Driven Design concepts, particularly bounded contexts, to identify service boundaries.

I consider:

- Business capabilities.
- Domain ownership.
- Transactional consistency requirements.
- Data ownership.
- Team ownership.
- Change frequency.
- Scaling requirements.
- Communication patterns.

A service boundary should minimize unnecessary communication while keeping related business rules together.

### 3. Technical deep dive

Consider an e-commerce domain:

| Bounded context | Responsibility |
|---|---|
| Ordering | Order lifecycle |
| Payments | Payment authorization and settlement |
| Inventory | Stock reservation |
| Shipping | Shipment lifecycle |
| Customer | Customer profile and preferences |

Avoid creating services such as:

- UserNameService
- AddressFieldService
- OrderStatusService

These may be overly granular and create excessive network calls.

A useful design principle is high cohesion and low coupling.

### 4. Visual example

```text
Business domain
      |
Identify bounded contexts
      |
+-----+------+------+
|            |      |
Orders     Payments Inventory
|            |      |
Own data    Own data Own data
```

**Follow-up questions**

1. What is a bounded context?
    - A boundary within which a particular domain model and its terminology have a consistent meaning.
2. Can a bounded context contain multiple services?
    - Yes, but avoid splitting without a clear reason.
3. What is a distributed monolith?
    - An architecture with separate services that remain tightly coupled through deployment, runtime dependencies, or shared data.

</details>

<details>
<summary><strong>3. What is an API Gateway, and why do we need it?</strong></summary>

### 1. Naive explanation

Suppose a mobile application needs to call Order, Payment, Customer, and Inventory services.

Without an API Gateway, the client must know every service's address and handle authentication, routing, and possibly retries independently.

An API Gateway provides a common entry point.

### 2. Interview-ready answer

An API Gateway is an entry point that routes client requests to appropriate backend services and can centralize cross-cutting concerns.

Typical responsibilities include:

- Request routing.
- Authentication and token validation.
- Rate limiting.
- TLS termination.
- Request and response transformation.
- API versioning.
- Request logging and correlation.
- Sometimes response aggregation.

It simplifies client communication but should not become a place for complex business logic.

### 3. Technical deep dive

Example:

```text
Mobile App
    |
API Gateway
    |
    +---- /orders    -> Order Service
    |
    +---- /payments  -> Payment Service
    |
    +---- /customers -> Customer Service
```

Important distinction: an API Gateway is not mandatory merely because there is one backend service.

If one service is the only backend, direct access through a load balancer or ingress may be sufficient.

An API Gateway becomes useful when centralized routing, security, API governance, traffic management, or future service composition justifies the additional component.

### 4. Visual example

```text
             Clients
                |
           API Gateway
                |
       +--------+--------+
       |        |        |
     Order   Payment  Customer
```

**Follow-up questions**

1. Is an API Gateway a load balancer?
    - Not exactly. A load balancer distributes traffic; an API Gateway provides API-aware routing and cross-cutting capabilities. Some products perform both roles.
2. Can an API Gateway aggregate responses?
    - Yes, although complex orchestration should be carefully evaluated.
3. Can it become a bottleneck?
    - Yes. It must be horizontally scalable, highly available, and monitored.

</details>

<details>
<summary><strong>4. What is service discovery?</strong></summary>

### 1. Naive explanation

Suppose Payment Service needs to call Inventory Service.

In Kubernetes, individual pod IP addresses can change. Hardcoding pod addresses is unreliable.

Service discovery allows one service to find another using a stable name or registry.

### 2. Interview-ready answer

Service discovery is the mechanism through which services locate healthy instances of other services dynamically.

It can be implemented through:

- DNS-based discovery.
- Service registries.
- Kubernetes Services.
- Cloud-native service discovery platforms.

It avoids hardcoding individual instance addresses and supports scaling and instance replacement.

### 3. Technical deep dive

Kubernetes example:

```text
payment-service
       |
inventory-service.default.svc.cluster.local
       |
Kubernetes Service
       |
   +---+---+
   |       |
 Pod A   Pod B
```

The Kubernetes Service provides a stable virtual endpoint. Endpoint discovery and traffic distribution are handled by Kubernetes networking components.

Outside Kubernetes, systems such as Consul or cloud service registries can maintain instance registration and health information.

### 4. Visual example

```text
Payment Service
       |
inventory-service
       |
Service Discovery
       |
Healthy Inventory instances
```

**Follow-up questions**

1. Why not use pod IP addresses?
    - Pods are ephemeral and their IPs can change.
2. What is the difference between client-side and server-side discovery?
    - Client-side discovery makes the client select an instance; server-side discovery sends requests to a stable endpoint that routes them.
3. Does DNS always provide immediate updates?
    - No. Caching and TTLs can delay visibility of changes.

</details>

<details>
<summary><strong>5. How do microservices communicate: synchronous vs asynchronous?</strong></summary>

### 1. Naive explanation

Synchronous communication is like making a phone call. The caller waits for the response.

Asynchronous communication is like sending a message. The sender does not need the receiver to process it immediately.

### 2. Interview-ready answer

I choose communication style based on latency, coupling, consistency, and workflow requirements.

Synchronous communication, usually REST or gRPC, is appropriate when an immediate response is required.

Asynchronous communication, often Kafka or another messaging system, is useful for event-driven workflows, buffering, fan-out, and decoupling services.

### 3. Technical deep dive

| Aspect | Synchronous | Asynchronous |
|---|---|---|
| Caller waits | Yes | Usually no |
| Coupling | Runtime dependency | Lower temporal coupling |
| Failure handling | Timeout and retry | Retry and redelivery |
| Consistency | Often immediate response | Often eventual |
| Typical use | Query, immediate validation | Events and background work |

A hybrid workflow is common:

- REST request creates an order.
- Database commits the order and outbox event.
- Kafka publishes `OrderCreated`.
- Payment and Inventory services process independently.
- The order status changes as events arrive.

### 4. Visual example

```text
Synchronous:
Order -> Payment -> Response

Asynchronous:
Order -> Kafka -> Payment
               -> Inventory
               -> Notification
```

**Follow-up questions**

1. Is asynchronous always better?
    - No. It adds eventual consistency, retries, monitoring, and operational complexity.
2. Can synchronous calls be resilient?
    - Yes, using timeouts, circuit breakers, bulkheads, and bounded retries.
3. What if a user needs an immediate result from an asynchronous workflow?
    - Return an accepted response with an operation ID and provide status polling, WebSocket, or callback notification.

</details>

<details>
<summary><strong>6. What is a Circuit Breaker pattern?</strong></summary>

### 1. Naive explanation

Imagine Order Service calls Payment Service.

Payment Service becomes unavailable.

If Order Service keeps sending requests, it wastes threads and connections and can make the outage worse.

A circuit breaker temporarily stops calls to the failing dependency.

### 2. Interview-ready answer

A circuit breaker prevents repeated calls to a dependency that is experiencing failures or excessive latency.

It has three common states:

- Closed: requests are allowed.
- Open: requests are rejected or sent to a fallback.
- Half-open: a limited number of test requests are allowed to determine whether recovery has occurred.

It helps prevent cascading failures and allows unhealthy dependencies time to recover.

### 3. Technical deep dive

Typical configuration includes:

- Failure-rate threshold.
- Slow-call-rate threshold.
- Sliding window size.
- Minimum number of calls.
- Open-state wait duration.
- Permitted half-open calls.

Example using Resilience4j:

```java
@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "paymentFallback"
)
public PaymentResponse charge(PaymentRequest request) {
    return paymentClient.charge(request);
}

public PaymentResponse paymentFallback(
        PaymentRequest request,
        Throwable exception) {

    return PaymentResponse.pending();
}
```

This fallback is appropriate only if the business workflow can safely represent an unknown or pending payment state.

Do not return a fake successful payment response when the actual outcome is unknown.

### 4. Visual example

```text
Closed
  |
Failure threshold exceeded
  |
Open
  |
Wait duration expires
  |
Half-open
  |
 +---- Success ----> Closed
 |
 +---- Failure ----> Open
```

**Follow-up questions**

1. What is the difference between retry and circuit breaker?
    - Retry attempts the operation again; circuit breaker prevents calls when the dependency is unhealthy.
2. Should every service call have a circuit breaker?
    - Not necessarily. Apply it to meaningful remote dependency boundaries.
3. Can a fallback be dangerous?
    - Yes. A fallback must preserve business correctness and must not invent success.

</details>

<details>
<summary><strong>7. What is the difference between timeout, retry, circuit breaker, and bulkhead?</strong></summary>

### 1. Naive explanation

These patterns solve different problems:

- Timeout: Stop waiting too long.
- Retry: Try again after a failure.
- Circuit breaker: Stop calling an unhealthy dependency.
- Bulkhead: Limit how much one failing dependency can affect the rest of the application.

### 2. Interview-ready answer

They are complementary resilience mechanisms.

| Pattern | Purpose |
|---|---|
| Timeout | Bounds waiting time |
| Retry | Handles transient failures |
| Circuit breaker | Stops repeated calls to an unhealthy dependency |
| Bulkhead | Isolates resource consumption |
| Rate limiter | Controls request rate |

### 3. Technical deep dive

Example:

```text
Incoming Request
      |
Rate Limiter
      |
Bulkhead
      |
Circuit Breaker
      |
Timeout
      |
Remote Service
```

Retries need careful placement. They should be bounded, use backoff and jitter, and avoid retrying non-idempotent operations blindly.

Be careful with retry multiplication. If three layers each retry three times, one logical request can generate many downstream attempts.

Also distinguish connection timeout from response/read timeout and an overall request deadline.

### 4. Visual example

```text
Payment Service slow
       |
Order Service
       |
Bulkhead limits calls
       |
Timeout limits waiting
       |
Circuit breaker opens
       |
Other services remain healthy
```

**Follow-up questions**

1. Why are retries dangerous?
    - They can amplify load during outages and duplicate side effects.
2. What does bulkhead isolation mean?
    - Separate resource pools or concurrency limits prevent one dependency from consuming all capacity.
3. What is a retry storm?
    - Many clients retry simultaneously and overload an already unhealthy service.

</details>

<details>
<summary><strong>8. What is the difference between rate limiting and throttling?</strong></summary>

### 1. Naive explanation

Rate limiting defines how many requests a client is allowed to make.

Throttling controls or slows traffic when demand exceeds available capacity.

### 2. Interview-ready answer

Rate limiting enforces a defined request quota over time, often per client, API, or tenant.

Throttling is broader traffic control that can delay, reject, or reduce requests when the system is under pressure.

Common algorithms include fixed window, sliding window, token bucket, and leaky bucket.

### 3. Technical deep dive

Example API limit:

```text
100 requests / minute / customer
```

When exceeded, return:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

Rate limiting can be implemented at:

- API Gateway.
- Load balancer.
- Application.
- Redis-backed shared state.
- Service mesh.

A global limit may be necessary in addition to per-customer limits to protect shared downstream capacity.

### 4. Visual example

```text
Client requests
       |
Rate limiter
       |
  +----+----+
  |         |
Allowed   Limit exceeded
  |         |
Process   HTTP 429
```

**Follow-up questions**

1. Why use distributed rate limiting?
    - To share limits across application instances.
2. Can rate limiting protect a database?
    - Yes, when limits reflect actual downstream capacity.
3. What is the difference between 429 and 503?
    - 429 indicates the client exceeded a rate limit; 503 indicates the service is temporarily unavailable or unable to handle the request.

</details>

<details>
<summary><strong>9. How do you handle service-to-service authentication?</strong></summary>

### 1. Naive explanation

A user authenticating to the application does not automatically mean every backend service should trust every request.

Each service needs a way to verify the identity and permissions of the calling workload.

### 2. Interview-ready answer

I use workload identity and secure service-to-service authentication.

Common mechanisms include:

- OAuth 2.0 client credentials flow.
- Mutual TLS.
- Cloud workload identities.
- Short-lived service tokens.
- Service mesh identity.

Authorization should be enforced at the service boundary rather than relying only on network location.

### 3. Technical deep dive

Example:

```text
Order Service
     |
Obtain service token
     |
Authorization Server
     |
Access token
     |
Payment Service
     |
Validate token and permissions
```

Important considerations:

- Short token lifetime.
- Audience validation.
- Issuer validation.
- Scope or role validation.
- Secure credential storage.
- Key rotation.
- Certificate rotation for mTLS.
- Least privilege.

Do not assume a JWT is trustworthy merely because it is correctly formatted. Validate signature and claims.

### 4. Visual example

```text
Service A
   |
Authenticated request
   |
Service B
   |
Validate identity
   |
Authorize operation
   |
Execute
```

**Follow-up questions**

1. What is mTLS?
    - Mutual TLS authenticates both sides of a connection using certificates.
2. What is the client credentials flow?
    - A machine-to-machine OAuth flow in which a client obtains an access token using its own identity.
3. Should internal APIs be unauthenticated?
    - No. Internal network location is not sufficient authorization.

</details>

<details>
<summary><strong>10. What is distributed tracing, and how does it work?</strong></summary>

### 1. Naive explanation

A request enters Order Service, then calls Payment Service, Inventory Service, and Notification Service.

If the request takes 5 seconds, we need to know which service caused the delay.

Distributed tracing follows the request across services.

### 2. Interview-ready answer

Distributed tracing records the path of a request across service boundaries using traces and spans.

A trace represents the complete operation. A span represents an individual operation within that trace.

Trace context is propagated across HTTP and messaging boundaries so related work can be correlated.

### 3. Technical deep dive

A span may contain:

- Trace ID.
- Span ID.
- Parent span ID.
- Start and end times.
- Attributes.
- Events.
- Status and error information.

Common tooling:

- OpenTelemetry for instrumentation and context propagation.
- Jaeger or Zipkin for trace visualization.
- Cloud Trace for GCP environments.

Example flow:

```text
Trace ID: abc123

API Gateway       0-100 ms
  Order Service    100-250 ms
    Payment        250-4500 ms
    Inventory      250-350 ms
```

The Payment Service is the likely latency bottleneck.

Do not put passwords, access tokens, or unnecessary personal data in trace attributes.

### 4. Visual example

```text
Incoming Request
       |
  API Gateway
       |
  Order Service
       |
 +-----+------+
 |            |
Payment    Inventory
 |            |
Slow         Fast
```

**Follow-up questions**

1. What is the difference between logs and traces?
    - Logs describe events; traces show the causal path and timing across components.
2. What is trace context propagation?
    - Passing trace identifiers between services so spans belong to the same trace.
3. What is sampling?
    - Recording only a selected portion of traces to control storage and processing costs.

</details>

<details>
<summary><strong>11. What is the difference between logs, metrics, and traces?</strong></summary>

### 1. Naive explanation

When production has an issue:

- Logs tell us what happened.
- Metrics tell us how much or how often.
- Traces tell us where time was spent across services.

### 2. Interview-ready answer

These are complementary observability signals.

| Signal | Example |
|---|---|
| Logs | Payment authorization failed |
| Metrics | Payment failure rate increased to 8% |
| Traces | Payment provider call took 4 seconds |

A mature system correlates these signals using request IDs, trace IDs, consistent service attributes, and structured logging.

### 3. Technical deep dive

For Spring Boot:

- Micrometer can expose application metrics.
- OpenTelemetry can provide distributed tracing.
- Structured JSON logging supports centralized analysis.
- Actuator exposes health and operational endpoints.

Useful metrics:

- Request rate.
- Error rate.
- Latency percentiles.
- JVM heap and GC.
- Thread pool utilization.
- Database connection pool usage.
- Kafka consumer lag.
- Redis latency.

### 4. Visual example

```text
Production Incident
       |
  +----+----+
  |    |    |
 Logs Metrics Traces
  |    |    |
What? How? Where?
```

**Follow-up questions**

1. Why use p95 or p99 latency instead of only average?
    - Averages can hide slow requests affecting a meaningful subset of users.
2. What is a cardinality problem in metrics?
    - Too many unique label combinations can create excessive time-series storage and query cost.
3. Should every request be traced?
    - Not necessarily. Sampling is commonly used.

</details>

<details>
<summary><strong>12. What is graceful degradation?</strong></summary>

### 1. Naive explanation

Suppose the recommendation service is unavailable.

Should the entire shopping application stop working?

Not necessarily. The application can still show products and allow checkout without personalized recommendations.

### 2. Interview-ready answer

Graceful degradation allows a system to continue providing its core functionality when noncritical components fail or become unavailable.

It involves:

- Identifying critical versus optional dependencies.
- Defining fallback behavior.
- Using timeouts and circuit breakers.
- Applying load shedding.
- Preserving business invariants.
- Communicating degraded functionality clearly.

### 3. Technical deep dive

Example:

| Dependency | Degraded behavior |
|---|---|
| Recommendation Service | Show popular products |
| Review Service | Hide reviews temporarily |
| Notification Service | Queue notifications |
| Payment Service | Do not claim payment succeeded; return pending or unavailable |
| Inventory Service | Do not confirm stock without an authoritative check |

The fallback must be business-safe.

For example, returning a fake payment success to keep the user interface responsive is not graceful degradation.

### 4. Visual example

```text
Shopping Application
       |
Recommendation Service down
       |
Fallback to popular products
       |
Checkout remains available
```

**Follow-up questions**

1. Is fallback always appropriate?
    - No. It depends on business correctness and risk.
2. What is load shedding?
    - Rejecting lower-priority work to preserve critical system capacity.
3. How do you identify critical dependencies?
    - Map business workflows and their invariants.

</details>

<details>
<summary><strong>13. What is the difference between horizontal and vertical scaling?</strong></summary>

### 1. Naive explanation

Vertical scaling means giving one machine more resources.

Horizontal scaling means adding more machines or application instances.

### 2. Interview-ready answer

Vertical scaling increases CPU, memory, or other resources on an existing instance.

Horizontal scaling adds instances and distributes traffic across them.

Horizontal scaling generally offers greater scalability and availability potential, but requires stateless application design, load balancing, and coordination for shared state.

### 3. Technical deep dive

Vertical:

```text
One instance
  4 CPU -> 16 CPU
  8 GB  -> 64 GB
```

Horizontal:

```text
Before:
  1 instance

After:
  5 instances behind load balancer
```

A horizontally scaled Spring Boot application should avoid storing essential shared state in local memory.

Sessions, locks, and distributed counters may need external storage or carefully designed stateless alternatives.

Horizontal scaling is not unlimited. Database capacity, connection pools, network bandwidth, and partition count can become bottlenecks.

### 4. Visual example

```text
           Load Balancer
                 |
       +---------+---------+
       |         |         |
    Instance  Instance  Instance
       A         B         C
```

**Follow-up questions**

1. What is the biggest challenge in horizontal scaling?
    - Shared state and downstream capacity.
2. Does adding pods always increase throughput?
    - No. A database or external dependency may become saturated.
3. What is stateless architecture?
    - Instances do not rely on local state being preserved between requests.

</details>

<details>
<summary><strong>14. How do you handle a downstream service becoming slow?</strong></summary>

### 1. Naive explanation

Order Service calls Payment Service.

Payment becomes slow, so Order threads wait.

Eventually all Order threads may be blocked waiting for Payment.

We need to bound resource consumption and prevent cascading failures.

### 2. Interview-ready answer

I would implement:

- Connection and response timeouts.
- Overall request deadlines.
- Bounded concurrency using bulkheads.
- Circuit breakers.
- Bounded retries with exponential backoff and jitter.
- Load shedding.
- Metrics and tracing.
- Business-safe fallback or pending states.

I would also investigate the downstream bottleneck rather than hiding it with more threads.

### 3. Technical deep dive

Consider a bounded thread pool:

```java
@Bean
public ExecutorService paymentExecutor() {
    return new ThreadPoolExecutor(
            10,
            20,
            60,
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(100),
            new ThreadPoolExecutor.AbortPolicy()
    );
}
```

This example limits concurrent work and queue growth. In production, manage the executor lifecycle and define an appropriate rejection policy.

For Java 21, virtual threads can simplify blocking I/O concurrency, but they do not remove downstream connection limits, rate limits, or the need for bounded admission control.

### 4. Visual example

```text
Order Service
     |
Bounded concurrency
     |
Timeout
     |
Circuit Breaker
     |
Payment Service
```

**Follow-up questions**

1. Why are timeouts essential?
    - They prevent requests from waiting indefinitely.
2. Why not retry every failure?
    - Retries can amplify load and duplicate non-idempotent operations.
3. Do virtual threads eliminate bulkheads?
    - No. They reduce thread-management cost but do not create unlimited downstream capacity.

</details>

<details>
<summary><strong>15. How do you deploy microservices safely?</strong></summary>

### 1. Naive explanation

A new version of a service may contain bugs.

We should avoid replacing every running instance immediately.

Instead, gradually introduce the new version and observe behavior.

### 2. Interview-ready answer

I choose a deployment strategy based on risk, rollback requirements, infrastructure cost, and application compatibility.

Common strategies:

- Rolling deployment.
- Blue-green deployment.
- Canary deployment.
- Feature flags.

I also use automated tests, health checks, observability, backward-compatible schema changes, and rollback procedures.

### 3. Technical deep dive

**Rolling deployment**

Gradually replace old instances with new ones.

**Blue-green**

Maintain two environments. Route traffic to the new environment after validation.

**Canary**

Send a small percentage of traffic to the new version, then increase gradually based on health and business metrics.

**Feature flags**

Deploy code separately from enabling a feature.

Database changes should follow an expand-and-contract strategy:

1. Add compatible schema.
2. Deploy code supporting both old and new structures.
3. Migrate data.
4. Remove obsolete structures after old code is gone.

### 4. Visual example

```text
Old version: 100% traffic

Canary:
Old: 95%
New:  5%

After validation:
Old: 50%
New: 50%

Final:
New: 100%
```

**Follow-up questions**

1. What is the safest deployment strategy?
    - There is no universal answer. Canary and blue-green offer useful control but have infrastructure and operational costs.
2. What if the database schema changes?
    - Use backward-compatible migrations and staged rollout.
3. When should a canary be rolled back?
    - When error rate, latency, resource usage, or business metrics exceed defined thresholds.

</details>

<details>
<summary><strong>16. What is the difference between liveness and readiness probes?</strong></summary>

### 1. Naive explanation

A service may be running but not ready to receive traffic.

For example, Spring Boot may still be initializing or waiting for critical startup tasks.

Kubernetes uses different probes to determine whether to restart a container or send traffic to it.

### 2. Interview-ready answer

A liveness probe determines whether a container is alive and should continue running.

A readiness probe determines whether the application is ready to receive traffic.

A startup probe gives a slow-starting application additional time to initialize before liveness checks begin.

### 3. Technical deep dive

- Liveness failure can trigger a container restart.
- Readiness failure removes the pod from ready service endpoints.
- Startup probes protect slow-starting applications from premature liveness restarts.

Avoid making liveness depend on every external dependency. A temporary database outage should not necessarily cause every application pod to restart repeatedly.

Readiness can include critical dependency checks when that accurately represents whether the service can handle traffic.

### 4. Visual example

```text
Container starts
      |
Startup probe
      |
Application initialized
      |
Readiness succeeds
      |
Receive traffic
      |
Liveness checks continue
```

**Follow-up questions**

1. Can readiness fail without restarting the container?
    - Yes. It removes the pod from ready traffic endpoints.
2. Why not put database checks in liveness?
    - A database outage could cause unnecessary restart loops.
3. What does a startup probe solve?
    - It allows slow initialization without premature liveness failure.

</details>

<details>
<summary><strong>17. How do you handle a critical production incident?</strong></summary>

### 1. Naive explanation

When production breaks, the first priority is restoring service safely, not immediately finding someone to blame.

We need to understand the impact, mitigate it, communicate, and then investigate the root cause.

### 2. Interview-ready answer

I follow a structured incident-response process:

1. Assess severity and customer impact.
2. Establish incident ownership and communication.
3. Inspect dashboards, alerts, logs, traces, and recent deployments.
4. Identify the failing dependency or component.
5. Mitigate the issue through rollback, traffic reduction, failover, or feature disablement.
6. Verify service recovery.
7. Perform root-cause analysis.
8. Implement preventive actions.

I prioritize customer impact and safe recovery over speculative fixes.

### 3. Technical deep dive

Useful initial signals:

- Request rate.
- Error rate.
- p95/p99 latency.
- CPU and memory.
- JVM GC pauses.
- Thread pool saturation.
- Database connection pool usage.
- Kafka lag.
- Redis latency.
- Recent deployments and configuration changes.

Use the four golden signals:

- Latency.
- Traffic.
- Errors.
- Saturation.

A good post-incident review should be blameless and identify systemic improvements, not just individual mistakes.

### 4. Visual example

```text
Incident detected
       |
Assess impact
       |
Mitigate safely
       |
Verify recovery
       |
Root cause analysis
       |
Prevent recurrence
```

**Follow-up questions**

1. What is the first thing you do during an outage?
    - Establish impact and stop further customer harm.
2. Should you always fix the root cause immediately?
    - Not if the system needs urgent mitigation first.
3. What is a blameless postmortem?
    - An investigation focused on system conditions and process improvements rather than assigning personal blame.

</details>

<details>
<summary><strong>18. How do you design a service to handle 10x traffic?</strong></summary>

### 1. Naive explanation

If an application currently handles 1,000 requests per second, we should not assume adding ten times as many pods will handle 10,000.

We need to identify every bottleneck.

### 2. Interview-ready answer

I would start with workload characterization and capacity testing.

Then I would:

- Profile application CPU and memory.
- Optimize database queries and indexes.
- Use caching for suitable read-heavy workloads.
- Scale stateless application instances horizontally.
- Use asynchronous processing for non-immediate work.
- Apply rate limiting and load shedding.
- Tune connection pools and thread pools.
- Scale messaging and downstream dependencies.
- Run load and stress tests.

The objective is to increase end-to-end throughput without violating latency or correctness requirements.

### 3. Technical deep dive

Example:

```text
Client
  |
Load Balancer / Gateway
  |
Multiple Application Pods
  |
  +---- Redis
  |
  +---- PostgreSQL
  |
  +---- Kafka
```

Suppose each pod creates 50 database connections.

With 20 pods:

```text
20 x 50 = 1,000 possible connections
```

If PostgreSQL supports only 300 application connections, horizontal scaling can overwhelm the database.

Use connection budgets, pooling, query optimization, and potentially a connection proxy or read replicas.

Also consider queue depth, partition count, memory pressure, and downstream quotas.

### 4. Visual example

```text
10x traffic
     |
Capacity analysis
     |
Identify bottlenecks
     |
+----+------+-------+
|           |       |
App       Database  Cache
Scale     Optimize  Improve
     |
Load testing
     |
Controlled rollout
```

**Follow-up questions**

1. Why can scaling pods reduce performance?
    - They may overload shared dependencies.
2. What is a bottleneck?
    - The constrained component limiting overall system throughput.
3. What is load shedding?
    - Rejecting nonessential or excess work to protect critical operations.

</details>

<details>
<summary><strong>19. How do you prevent cascading failures?</strong></summary>

### 1. Naive explanation

Service A calls B, B calls C, and C becomes unavailable.

Without protection, waiting requests consume resources throughout the entire chain.

One failure can spread through the system.

### 2. Interview-ready answer

I prevent cascading failures through:

- Timeouts and request deadlines.
- Circuit breakers.
- Bulkheads.
- Bounded queues.
- Concurrency limits.
- Rate limiting.
- Load shedding.
- Graceful degradation.
- Dependency isolation.

I also ensure retries are bounded and do not amplify an outage.

### 3. Technical deep dive

Example:

```text
API Gateway
    |
Order Service
    |
Payment Service
    |
External Provider
```

If the external provider slows down:

- Order Service should not wait indefinitely.
- Payment concurrency should be bounded.
- The circuit breaker should stop repeated calls when the failure threshold is reached.
- Uncertain payment outcomes should be persisted as pending.
- Reconciliation should resolve uncertain results.

### 4. Visual example

```text
External service failing
          |
Circuit breaker opens
          |
Bulkhead limits work
          |
Timeout releases resources
          |
Other business functions continue
```

**Follow-up questions**

1. Can retries create cascading failures?
    - Yes. Unbounded or synchronized retries amplify load.
2. What is a bulkhead?
    - Isolation of resource pools or concurrency limits between workloads.
3. Why are pending business states important?
    - They represent uncertainty without incorrectly reporting success or failure.

</details>

<details>
<summary><strong>20. How do you handle distributed configuration and secrets?</strong></summary>

### 1. Naive explanation

Different environments need different configuration.

Database passwords and API credentials should not be hardcoded in source code or container images.

### 2. Interview-ready answer

I externalize configuration and use a secure secrets-management system.

Configuration includes:

- Database endpoints.
- Service URLs.
- Feature settings.
- Timeouts.
- Resource limits.

Secrets include:

- Passwords.
- API keys.
- Private keys.
- Certificates.

Secrets should be encrypted, access-controlled, rotated, audited, and injected at runtime using an appropriate platform mechanism.

### 3. Technical deep dive

For Spring Boot, external configuration can come from:

- Environment variables.
- Config files.
- Command-line properties.
- Kubernetes ConfigMaps.
- Kubernetes Secrets.
- Cloud secret-management services.

For GCP, Secret Manager can manage application secrets.

Use workload identity where possible instead of distributing long-lived service account keys.

Avoid logging configuration values that may contain credentials.

### 4. Visual example

```text
Spring Boot Pod
      |
Workload Identity
      |
Secret Manager
      |
Retrieve authorized secret
      |
Connect to dependency
```

**Follow-up questions**

1. Should secrets be stored in Git?
    - No.
2. Are Kubernetes Secrets automatically encrypted?
    - Their protection depends on cluster configuration, encryption at rest, RBAC, and access controls.
3. Why prefer short-lived credentials?
    - They reduce the impact window if credentials are compromised.

</details>

<details>
<summary><strong>21. Production Scenario: Payment Service is slow</strong></summary>

### Scenario

Order Service calls Payment Service. Payment response time increases dramatically.

### Senior-level answer

I would establish an overall request deadline, bound concurrent calls, and use a circuit breaker with carefully bounded retries.

I would trace requests to identify whether latency is in Payment Service, its database, or an external payment provider.

If the payment result is uncertain, I would persist a pending state and reconcile rather than returning a false success or failure.

### Follow-up questions

1. Should we retry a payment timeout?
    - Only with a stable idempotency key or provider-supported idempotency.
2. What if the payment provider charged the customer but our request timed out?
    - Reconcile using the provider's transaction reference or query API.
3. Should Order Service wait indefinitely?
    - No. Use deadlines and an explicit pending workflow.

</details>

<details>
<summary><strong>22. Production Scenario: Kubernetes scales pods from 5 to 20 and PostgreSQL connections are exhausted</strong></summary>

### Scenario

Traffic increases. Kubernetes scales the service, but PostgreSQL starts rejecting connections.

### Senior-level answer

I would calculate the total connection budget across all pods.

For example:

```text
20 pods x 30 connections = 600 connections
```

If PostgreSQL can support only 300 application connections, the deployment can exhaust the database.

I would:

- Reduce per-pod pool sizes.
- Set a global connection budget.
- Check for connection leaks and long transactions.
- Optimize query execution time.
- Use a connection proxy where appropriate.
- Scale the database only after evaluating its actual capacity.

I would also review autoscaling thresholds so pod scaling does not exceed downstream capacity.

### Follow-up questions

1. Why does HPA create this issue?
    - Each additional pod can create its own connection pool.
2. Is increasing PostgreSQL `max_connections` always the solution?
    - No. More connections consume memory and can increase contention.
3. What is connection pooling?
    - Reusing a bounded set of database connections instead of opening one for every request.

</details>

<details>
<summary><strong>23. Production Scenario: Spring Boot startup takes 90 seconds and Kubernetes keeps restarting pods</strong></summary>

### Scenario

The application takes 90 seconds to initialize. Kubernetes restarts it before startup completes.

### Senior-level answer

I would inspect startup logs and probe configuration.

If initialization legitimately takes longer, configure a startup probe with suitable thresholds so liveness checks do not trigger premature restarts.

I would separately investigate why startup is slow, including dependency initialization, database migrations, bean creation, connection attempts, and class loading.

Readiness should remain false until the service can safely handle traffic.

### Follow-up questions

1. Should you simply increase the liveness timeout?
    - Not without understanding startup and failure behavior.
2. What does a startup probe do?
    - It protects slow-starting containers until initialization completes.
3. Should a pod receive traffic before readiness succeeds?
    - No, not through normal readiness-aware service routing.

</details>

<details>
<summary><strong>24. Production Scenario: A critical downstream service becomes unavailable</strong></summary>

### Scenario

The Notification Service is down. Orders can still be created, but notifications cannot be sent.

### Senior-level answer

I would decouple notification delivery from the order-creation transaction.

The Order Service should persist an event through an outbox and allow notification processing to retry asynchronously.

The core order workflow should continue if notification is noncritical.

I would monitor pending events, retry counts, DLQ growth, and oldest message age.

### Follow-up questions

1. Should order creation fail if email delivery fails?
    - Usually not, if notification is not a core business invariant.
2. How do you avoid losing notifications?
    - Durable event capture, retries, and monitoring.
3. What if the notification provider remains down for hours?
    - Retain work durably, apply retry policies, and provide operational recovery or replay.

</details>

<details>
<summary><strong>25. Production Scenario: A deployment introduces high error rates</strong></summary>

### Scenario

A new version of Order Service is deployed. Error rates increase shortly afterward.

### Senior-level answer

I would compare the new version with the previous version using deployment and service metrics.

If the increase is correlated with the release and customer impact is significant, I would roll back or disable the feature using a feature flag.

After recovery, investigate logs, traces, schema compatibility, configuration changes, and integration failures.

I would ensure the rollback does not conflict with irreversible database migrations.

### Follow-up questions

1. Why use canary deployment?
    - It limits exposure while validating the new version.
2. What if the database migration cannot be rolled back?
    - Use backward-compatible expand-and-contract migrations.
3. What metrics determine canary success?
    - Error rate, latency, saturation, and business-specific metrics.

</details>

<details>
<summary><strong>26. Production Scenario: High CPU, latency, and Kafka consumer lag</strong></summary>

### Scenario

Production dashboards show increasing CPU, high API latency, and growing Kafka lag.

### Senior-level answer

I would correlate the symptoms rather than assume they share one cause.

I would inspect:

- CPU profiles and thread activity.
- JVM GC and allocation rates.
- Thread pool and queue utilization.
- Kafka consumer processing time.
- Database and Redis latency.
- Recent deployments.
- Per-partition lag.

I would first mitigate customer impact, then isolate the bottleneck using JFR, thread dumps, metrics, and traces.

### Follow-up questions

1. What if CPU is high because of excessive GC?
    - Investigate allocation rate, heap pressure, object retention, and GC logs.
2. What if Kafka lag increases but CPU is low?
    - The consumer may be waiting on a slow external dependency or blocked on I/O.
3. Why not immediately increase consumer count?
    - It can overload downstream systems without increasing useful throughput.

</details>

# 27. Senior-Level Microservices Design Checklist

Before presenting a microservices architecture, consider:

- Are the service boundaries aligned with business capabilities?
- Does each service own its data?
- Which calls are synchronous?
- Which workflows are asynchronous?
- Where is eventual consistency acceptable?
- How are cross-service transactions handled?
- How are duplicate requests prevented?
- What happens when a dependency is unavailable?
- Are timeouts and deadlines defined?
- Are retries bounded and idempotent?
- Are circuit breakers and bulkheads appropriate?
- Is service-to-service authentication enforced?
- Is distributed tracing available?
- Are logs and metrics correlated?
- Can services scale independently?
- Are database connection budgets defined?
- How are deployments rolled out and rolled back?
- Are readiness, liveness, and startup probes correct?
- Are secrets securely managed?
- Are incident-response procedures documented?

## Revision checklist

- [ ] Microservices fundamentals and trade-offs
- [ ] Bounded contexts and service boundaries
- [ ] API Gateway
- [ ] Service discovery
- [ ] Synchronous vs asynchronous communication
- [ ] Circuit breaker
- [ ] Timeout, retry, bulkhead, rate limiting
- [ ] Service-to-service authentication
- [ ] Distributed tracing
- [ ] Logs, metrics, traces
- [ ] Graceful degradation
- [ ] Horizontal vs vertical scaling
- [ ] Downstream failure handling
- [ ] Deployment strategies
- [ ] Kubernetes probes
- [ ] Production incident response
- [ ] Scaling to 10x traffic
- [ ] Cascading failure prevention
- [ ] Configuration and secrets
- [ ] Production troubleshooting scenarios

## Final interview takeaway

A senior engineer should demonstrate that microservices are not just independently deployed Spring Boot applications.

They are distributed systems with network failures, partial failures, independent data ownership, operational complexity, and consistency trade-offs.

**A strong architecture protects business correctness first, isolates failures second, scales safely third, and makes every important behavior observable.**
