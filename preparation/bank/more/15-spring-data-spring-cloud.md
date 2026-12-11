# 15 — Spring Data & Spring Cloud

**Filename:** `15-spring-data-spring-cloud.md`  
**Scope:** Spring Data JPA, Spring Cloud, distributed application development, resilience, observability, scheduling, and modern Spring Boot.

---

# Section 1 — Spring Data

<details>
<summary><strong>Q1. Explain Spring Data repositories: CrudRepository, JpaRepository, and derived query methods.</strong></summary>

### 1. Interview-ready answer

Spring Data provides repository abstractions that reduce data-access boilerplate.

- `CrudRepository`: Basic CRUD operations.
- `PagingAndSortingRepository`: Pagination and sorting abstractions.
- `JpaRepository`: JPA-specific functionality, including flushing and batch-related repository operations, in addition to inherited repository functionality.

Spring Data creates repository implementations dynamically using proxies.

### 2. Simple explanation

Instead of writing repetitive DAO implementations, define an interface and let Spring Data provide the implementation.

### 3. Technical deep dive

```java
public interface OrderRepository
        extends JpaRepository<Order, UUID> {

    List<Order> findByStatus(OrderStatus status);

    Optional<Order> findByOrderNumber(String orderNumber);

    List<Order> findByStatusAndCreatedAtAfter(
            OrderStatus status,
            Instant createdAt
    );
}
```

Spring Data parses method names and derives queries from property names.

For complex queries:

```java
@Query("""
    select o
    from Order o
    where o.customer.id = :customerId
      and o.status = :status
    """)
List<Order> findOrders(
        UUID customerId,
        OrderStatus status
);
```

Spring Data JPA typically delegates operations through the JPA `EntityManager` and configured provider, commonly Hibernate.

### 4. Follow-up questions

1. Can derived queries become difficult to maintain? Yes. Complex queries are often clearer with JPQL, specifications, or custom repository implementations.
2. Does `JpaRepository` execute SQL itself? No. It delegates through JPA.
3. When would you create a custom repository? For complex queries, specialized persistence logic, or database-specific functionality.

**Common mistake:** Putting complex business logic into repository interfaces.

</details>

<details>
<summary><strong>Q2. Explain pagination and sorting in Spring Data. Compare offset and keyset pagination.</strong></summary>

### 1. Interview-ready answer

Spring Data supports pagination using `Pageable` and `Page<T>`.

Offset pagination retrieves a page using an offset and limit. Keyset pagination retrieves the next page based on the last-seen sort key.

Offset pagination is simple and supports jumping to arbitrary pages. Keyset pagination is generally more efficient for deep pagination over large datasets, provided the ordering and cursor are designed correctly.

### 2. Simple explanation

Offset: Skip the first 10,000 records and return the next 20.

Keyset: Remember the last record from the previous page and retrieve records after it.

### 3. Technical deep dive

Offset pagination:

```java
Pageable pageable = PageRequest.of(
        0,
        20,
        Sort.by("createdAt").descending()
);

Page<Order> page = repository.findAll(pageable);
```

SQL concept:

```sql
SELECT *
FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 10000;
```

Keyset pagination:

```sql
SELECT *
FROM orders
WHERE (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The ordering must be deterministic. A unique tie-breaker such as `id` prevents ambiguous page boundaries.

For keyset pagination, a suitable composite index is often important:

```sql
CREATE INDEX idx_orders_created_id
ON orders(created_at DESC, id DESC);
```

Spring Data supports scrolling abstractions, but implementation details and available APIs depend on the Spring Data version. A custom repository query is another option.

### 4. Follow-up questions

1. Why can deep offset pagination be slow? The database may need to walk past many rows before returning the requested page.
2. Does keyset pagination support jumping to page 500? Not naturally; it is designed for sequential navigation.
3. Can records be missed when data changes during pagination? Yes, depending on ordering and consistency requirements. Cursor design and snapshot semantics matter.

**Common mistake:** Using large offsets for high-volume feeds without measuring query performance.

</details>

<details>
<summary><strong>Q3. Compare interface projections, class projections, JPQL, and native queries.</strong></summary>

### 1. Interview-ready answer

Spring Data projections allow an application to retrieve only the data required by a use case.

- Interface projections expose selected properties through getter methods.
- Class or record projections map query results into DTOs.
- JPQL queries use entity and property names.
- Native queries use database-specific SQL.

Use projections to reduce unnecessary entity loading and avoid exposing persistence entities directly.

### 2. Simple explanation

If an API needs only an order ID and total amount, there is no reason to load the entire order graph.

### 3. Technical deep dive

Interface projection:

```java
public interface OrderSummary {
    UUID getId();
    BigDecimal getTotalAmount();
}
```

```java
List<OrderSummary> findByStatus(OrderStatus status);
```

Record DTO projection:

```java
public record OrderSummaryResponse(
        UUID id,
        BigDecimal totalAmount
) {}
```

JPQL:

```java
@Query("""
    select new com.example.OrderSummaryResponse(
        o.id, o.totalAmount
    )
    from Order o
    where o.status = :status
    """)
List<OrderSummaryResponse> findSummaries(OrderStatus status);
```

Native SQL:

```java
@Query(
    value = """
        SELECT id, total_amount
        FROM orders
        WHERE status = :status
        """,
    nativeQuery = true
)
List<Object[]> findSummariesNative(String status);
```

For complex native mappings, use an explicit result-set mapping or a custom repository rather than relying on fragile positional conversions.

### 4. Follow-up questions

1. When is native SQL appropriate? For database-specific features, complex SQL, or carefully optimized queries.
2. Are interface projections always more efficient? Not automatically; inspect generated SQL.
3. Can records be used as DTO projections? Yes, with suitable constructor expressions or supported projection mechanisms.

**Common mistake:** Assuming that using a projection automatically guarantees optimal SQL.

</details>

<details>
<summary><strong>Q4. Explain Spring Data auditing and soft deletes.</strong></summary>

### 1. Interview-ready answer

Spring Data auditing automatically maintains metadata such as creation time, modification time, and the users responsible for changes.

Soft delete means marking a record as deleted instead of physically removing it. It is useful for recovery, auditability, and business retention requirements.

### 2. Simple explanation

Auditing answers who created or modified a record and when. Soft delete hides a record without immediately removing it from the database.

### 3. Technical deep dive

Enable auditing:

```java
@Configuration
@EnableJpaAuditing
class JpaConfig {
}
```

Auditable entity:

```java
@Entity
@EntityListeners(AuditingEntityListener.class)
class Customer {

    @Id
    private UUID id;

    @CreatedDate
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    @CreatedBy
    private String createdBy;

    @LastModifiedBy
    private String updatedBy;
}
```

Provide an `AuditorAware<String>` implementation when tracking users.

Soft-delete example:

```java
@Entity
class Customer {

    @Id
    private UUID id;

    private boolean deleted;
}
```

```java
@Modifying
@Query("""
    update Customer c
    set c.deleted = true
    where c.id = :id
    """)
int softDelete(UUID id);
```

Consider:

- Default filtering of deleted records.
- Unique constraints and whether deleted values can be reused.
- Data retention and privacy requirements.
- Whether relationships should include deleted entities.
- Bulk updates bypassing normal entity lifecycle behavior.

### 4. Follow-up questions

1. Does soft delete automatically prevent all queries from returning deleted rows? No. Filtering must be designed consistently.
2. Can database constraints apply to soft-deleted records? Yes, but the constraint design may need partial unique indexes.
3. How do you audit the authenticated user? Integrate Spring Security's authentication context with `AuditorAware`.

**Common mistake:** Implementing soft delete in one repository method but forgetting other query paths.

</details>

<details>
<summary><strong>Q5. How do you use Spring Data Redis, RedisTemplate, and @Cacheable?</strong></summary>

### 1. Interview-ready answer

Spring Data Redis provides abstractions for interacting with Redis.

`RedisTemplate` supports Redis operations such as strings, hashes, lists, sets, and sorted sets. Spring's caching abstraction provides annotations such as `@Cacheable`, `@CachePut`, and `@CacheEvict`.

Use Redis for appropriate use cases such as caching, rate limiting, distributed coordination, and short-lived application data. Choose serialization, expiration, and invalidation strategies deliberately.

### 2. Simple explanation

Redis is a fast in-memory data store. Spring Data Redis provides convenient Java APIs for using it.

### 3. Technical deep dive

Using `@Cacheable`:

```java
@Service
class ProductService {

    @Cacheable(
        cacheNames = "products",
        key = "#productId"
    )
    public ProductResponse getProduct(UUID productId) {
        return loadFromDatabase(productId);
    }
}
```

Updating a cache entry:

```java
@CachePut(
    cacheNames = "products",
    key = "#result.id"
)
public ProductResponse updateProduct(
        UUID id,
        UpdateProductRequest request
) {
    return updateDatabase(id, request);
}
```

Eviction:

```java
@CacheEvict(
    cacheNames = "products",
    key = "#productId"
)
public void deleteProduct(UUID productId) {
    repository.deleteById(productId);
}
```

RedisTemplate example:

```java
redisTemplate.opsForValue().set(
        "product:123",
        serializedValue,
        Duration.ofMinutes(10)
);
```

Important production considerations:

- Define TTLs.
- Choose safe serialization formats.
- Avoid Java native serialization for untrusted or long-lived data.
- Prevent cache stampedes.
- Handle Redis outages.
- Plan invalidation after database updates.
- Understand cache consistency and key versioning.

Spring cache annotations use proxy-based interception, so self-invocation can bypass caching just as it can bypass transactions.

### 4. Follow-up questions

1. What is cache-aside? Read from cache first; on a miss, load from the database and populate the cache.
2. How do you prevent cache stampedes? Use request coalescing, locks where justified, TTL jitter, or stale-while-revalidate.
3. What if Redis is unavailable? Use a deliberate fallback and protect the database from sudden load.

**Common mistake:** Adding `@Cacheable` without defining eviction, TTL, and failure behavior.

</details>

---

# Section 2 — Spring Cloud & Microservices

<details>
<summary><strong>Q6. What is Spring Cloud, and what problems does it solve?</strong></summary>

### 1. Interview-ready answer

Spring Cloud provides libraries and integrations that help build distributed systems using Spring Boot.

It addresses common microservice concerns such as centralized configuration, service discovery, API gateways, client-side load balancing, messaging, distributed tracing, and resilience.

Spring Cloud is not mandatory for every microservice architecture. Kubernetes and cloud-provider services may already provide some of these capabilities.

### 2. Simple explanation

Spring Boot helps build an individual application. Spring Cloud provides tools for communication and coordination across distributed applications.

### 3. Technical deep dive

Typical capabilities include:

| Concern | Common solution |
|---|---|
| Externalized configuration | Spring Cloud Config |
| API routing | Spring Cloud Gateway |
| Service discovery | Eureka or Kubernetes Services |
| Client-side load balancing | Spring Cloud LoadBalancer |
| Resilience | Resilience4j integrations |
| Messaging abstraction | Spring Cloud Stream |
| Distributed tracing | Micrometer Tracing |

Choose components based on the platform rather than adding every Spring Cloud module by default.

For example, on Kubernetes, service discovery and load balancing can often be handled by Kubernetes DNS and Services.

### 4. Follow-up questions

1. Is Spring Cloud required for microservices? No.
2. Does Spring Cloud replace Kubernetes? No. They address different layers and can complement each other.
3. Why avoid unnecessary infrastructure components? They increase operational complexity and failure modes.

**Common mistake:** Treating Spring Cloud as a mandatory bundle for every Spring Boot service.

</details>

<details>
<summary><strong>Q7. Explain Spring Cloud Gateway: routing, filters, authentication, and rate limiting.</strong></summary>

### 1. Interview-ready answer

Spring Cloud Gateway is an API gateway built on Spring's reactive infrastructure. It routes incoming requests to downstream services and supports filters for cross-cutting concerns such as authentication, request transformation, logging, and rate limiting.

It provides a centralized entry point, but business authorization and domain validation should remain in the relevant services.

### 2. Simple explanation

The gateway acts like a traffic controller: it receives a request and forwards it to the appropriate backend service.

### 3. Technical deep dive

Example configuration:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: http://order-service:8080
          predicates:
            - Path=/api/orders/**
          filters:
            - StripPrefix=1
```

A route contains:

- ID.
- Destination URI.
- Predicates that determine whether it matches.
- Filters that modify request or response behavior.

Rate limiting can use Redis-backed infrastructure. Authentication can be performed at the gateway, with services still validating authorization requirements and trusted identity context.

Production considerations:

- Gateway replicas and availability.
- Request and response size limits.
- Timeouts and connection pools.
- Rate-limit key design.
- Authentication and token validation.
- Header spoofing protection.
- Observability and trace propagation.

### 4. Follow-up questions

1. Should all authorization be done at the gateway? No. Services must enforce their own domain-level access rules.
2. Can a gateway become a bottleneck? Yes. Scale it horizontally and monitor latency and saturation.
3. Is a gateway required for a single backend service? Not necessarily; use it when the routing, security, or operational requirements justify it.

**Common mistake:** Turning the gateway into a centralized business-logic service.

</details>

<details>
<summary><strong>Q8. Explain Spring Cloud Config and refreshing configuration at runtime.</strong></summary>

### 1. Interview-ready answer

Spring Cloud Config provides centralized external configuration for distributed applications.

A Config Server can retrieve configuration from a Git repository or another supported backend. Client applications load configuration for their application name and profile.

Configuration refresh can update eligible properties at runtime, but not every configuration change can safely be applied without restarting the application.

### 2. Simple explanation

Instead of maintaining configuration separately in every service deployment, centralize configuration and let services retrieve the appropriate settings.

### 3. Technical deep dive

A typical setup:

- Config Server reads configuration from a repository.
- Config Client retrieves configuration during startup.
- Environment and profile determine the configuration returned.
- A refresh mechanism can rebind supported properties.

Example:

```yaml
spring:
  application:
    name: order-service
  config:
    import: optional:configserver:http://config-server:8888
```

Refresh mechanisms can involve Spring Boot Actuator and Spring Cloud Bus, depending on the architecture and version.

Security requirements:

- Protect configuration endpoints.
- Encrypt or externalize secrets.
- Use least privilege.
- Audit configuration changes.
- Roll out changes gradually.
- Validate configuration before applying it.

For secrets, a dedicated secret manager is generally preferable to treating a Git repository as a secret store.

### 4. Follow-up questions

1. Does refresh restart the application? Not necessarily.
2. Are all properties refreshable? No. Some infrastructure and startup-time settings require restart.
3. How do you avoid configuration drift? Use version control, validation, environment-specific policies, and controlled rollout.

**Common mistake:** Storing production credentials in plain-text configuration repositories.

</details>

<details>
<summary><strong>Q9. Compare OpenFeign, RestTemplate, and WebClient.</strong></summary>

### 1. Interview-ready answer

These are HTTP client approaches used in Spring applications.

- `RestTemplate` is a synchronous, blocking client. It is in maintenance mode in modern Spring development.
- `WebClient` is a non-blocking reactive client and can also be used synchronously when needed, though that removes much of its non-blocking benefit.
- OpenFeign provides a declarative HTTP client where interfaces describe remote service operations.

For new Spring applications, prefer the supported modern client appropriate to the application model and Spring version. `RestClient` is also available in modern Spring Framework versions as a synchronous fluent HTTP client.

### 2. Simple explanation

- RestTemplate: Write HTTP calls using a client API.
- WebClient: Use a reactive HTTP client.
- OpenFeign: Declare a Java interface and let the framework generate the client.

### 3. Technical deep dive

OpenFeign:

```java
@FeignClient(
    name = "inventory-service",
    url = "${inventory-service.url}"
)
public interface InventoryClient {

    @GetMapping("/api/inventory/{sku}")
    InventoryResponse getInventory(
            @PathVariable String sku
    );
}
```

WebClient:

```java
InventoryResponse response = webClient.get()
        .uri("/api/inventory/{sku}", sku)
        .retrieve()
        .bodyToMono(InventoryResponse.class)
        .block();
```

Use reactive composition rather than `.block()` when working in a reactive request pipeline.

For every remote call, design:

- Connection and response timeouts.
- Retry policy.
- Circuit breaker where justified.
- Error mapping.
- Authentication.
- Observability.
- Idempotency for retried operations.

### 4. Follow-up questions

1. Is WebClient always faster? No. It depends on concurrency, workload, and whether the application benefits from non-blocking I/O.
2. Can Feign use load balancing? Yes, with suitable Spring Cloud integrations.
3. Should every HTTP error be retried? No. Retry only appropriate transient failures and safe operations.

**Common mistake:** Choosing WebClient without understanding reactive programming or blocking the event-loop thread.

</details>

<details>
<summary><strong>Q10. Explain Resilience4j: circuit breaker, retry, bulkhead, and rate limiter.</strong></summary>

### 1. Interview-ready answer

Resilience4j provides fault-tolerance patterns for distributed applications.

- Circuit breaker: Stops calls to an unhealthy dependency temporarily.
- Retry: Repeats eligible failed operations.
- Bulkhead: Limits concurrent operations to isolate failures.
- Rate limiter: Restricts how frequently operations can execute.
- Time limiter: Limits operation duration where supported by the execution model.

These patterns should be combined carefully because incorrect retry and timeout configuration can amplify an outage.

### 2. Simple explanation

They protect an application when another service becomes slow, overloaded, or unavailable.

### 3. Technical deep dive

Circuit breaker states:

- CLOSED: Requests pass through.
- OPEN: Requests are rejected or short-circuited.
- HALF_OPEN: A limited number of test calls determine whether recovery has occurred.

Example:

```java
@CircuitBreaker(
    name = "inventoryService",
    fallbackMethod = "inventoryFallback"
)
public InventoryResponse getInventory(String sku) {
    return inventoryClient.getInventory(sku);
}

private InventoryResponse inventoryFallback(
        String sku,
        Throwable exception
) {
    return InventoryResponse.unavailable();
}
```

A real configuration must define:

- Failure and slow-call thresholds.
- Sliding-window size.
- Open-state wait duration.
- Half-open permitted calls.
- Retry count and backoff.
- Bulkhead capacity.
- Timeout budget.

A fallback must preserve business meaning. For example, a payment timeout must not be converted into a false payment success. An unknown or pending status is safer.

### 4. Follow-up questions

1. Should circuit breaker and retry always be combined? No. Retrying an open circuit is usually pointless.
2. What is retry amplification? Multiple layers retrying the same operation can multiply traffic during an outage.
3. What does bulkhead isolation protect? It prevents one slow dependency from consuming all available concurrency.

**Common mistake:** Configuring unlimited retries or retrying non-idempotent operations without protection.

</details>

<details>
<summary><strong>Q11. Explain service discovery and load balancing. Compare Eureka with Kubernetes-native discovery.</strong></summary>

### 1. Interview-ready answer

Service discovery allows an application to find available instances of another service without hardcoding individual IP addresses.

Eureka is a service registry commonly used in Spring Cloud architectures. Kubernetes provides service discovery through Services and cluster DNS.

Load balancing distributes requests across available instances. It can happen at the network, platform, or client level.

### 2. Simple explanation

Instead of calling a specific server IP, an application calls a logical service name. The platform or discovery system resolves that name to available instances.

### 3. Technical deep dive

Eureka model:

1. Service instance registers with Eureka.
2. Instances periodically send heartbeats.
3. Clients obtain instance information.
4. A load balancer chooses an instance.

Kubernetes model:

```text
order-service.default.svc.cluster.local
```

Kubernetes DNS resolves the Service name. The Service routes traffic to eligible Pods.

In Kubernetes, readiness probes influence which Pods receive Service traffic.

Avoid running Eureka and Kubernetes service discovery together unless there is a specific architectural reason.

### 4. Follow-up questions

1. What happens when a service instance dies? Discovery and health mechanisms remove or stop routing to unhealthy instances.
2. Does DNS guarantee immediate removal of failed instances? No. DNS caching and platform behavior affect propagation.
3. What is the difference between client-side and server-side load balancing? Client-side chooses an instance; server-side infrastructure distributes requests.

**Common mistake:** Treating service discovery and load balancing as exactly the same capability.

</details>

<details>
<summary><strong>Q12. Explain Spring Cloud Stream with Kafka.</strong></summary>

### 1. Interview-ready answer

Spring Cloud Stream provides an abstraction for building message-driven applications using binders.

A Kafka binder connects Spring Cloud Stream applications to Kafka. It lets developers define functional message handlers without directly managing every Kafka API detail.

It simplifies integration but does not remove the need to understand Kafka partitions, offsets, consumer groups, ordering, delivery semantics, and error handling.

### 2. Simple explanation

Spring Cloud Stream lets you write message-processing functions while the binder connects them to Kafka.

### 3. Technical deep dive

Example:

```java
@Bean
public Consumer<OrderCreatedEvent> processOrder() {
    return event -> {
        orderService.process(event);
    };
}
```

Example configuration:

```yaml
spring:
  cloud:
    function:
      definition: processOrder
    stream:
      bindings:
        processOrder-in-0:
          destination: order-created
          group: order-service
```

Important considerations:

- Consumer groups and partition assignment.
- Offset management.
- Retry and dead-letter configuration.
- Message serialization.
- Idempotent processing.
- Schema compatibility.
- Partition ordering.
- Transactional requirements.

A database update followed by Kafka offset commit can still create duplicate processing after a crash. Consumers should be idempotent or use an appropriate inbox/deduplication strategy.

### 4. Follow-up questions

1. Does Spring Cloud Stream guarantee exactly-once business processing? No. Application and database semantics still matter.
2. Can multiple instances consume the same group? Yes, subject to partition count and assignment.
3. When would you use KafkaTemplate directly? When you need lower-level Kafka functionality or more explicit control.

**Common mistake:** Assuming a messaging abstraction removes the underlying broker's delivery and ordering constraints.

</details>

<details>
<summary><strong>Q13. Explain Spring Cloud Sleuth and Micrometer Tracing.</strong></summary>

### 1. Interview-ready answer

Distributed tracing follows a request as it travels across multiple services.

Historically, Spring Cloud Sleuth provided tracing instrumentation for Spring applications. In modern Spring Boot 3 applications, Micrometer Tracing is the preferred approach.

It supports trace and span creation, context propagation, and integration with tracing systems such as Zipkin and OpenTelemetry-based backends.

### 2. Simple explanation

A trace lets you follow one request across multiple microservices and understand where time was spent.

### 3. Technical deep dive

Example request flow:

```text
API Gateway
    |
    v
Order Service
    |
    +----> Inventory Service
    |
    +----> Payment Service
```

Each service contributes spans to the overall trace.

Important concepts:

- Trace ID: Identifies the end-to-end request.
- Span ID: Identifies one operation within the trace.
- Parent span: Connects nested operations.
- Context propagation: Carries tracing information across service boundaries.

Micrometer Tracing can integrate with OpenTelemetry and Zipkin-related components.

Do not put sensitive personal or payment information into trace attributes. Sampling and cardinality must also be controlled.

### 4. Follow-up questions

1. What is the difference between logs and traces? Logs record events; traces show relationships and timing across operations.
2. What is a span? A timed operation within a trace.
3. Why might a trace be missing? Sampling, missing instrumentation, or broken context propagation.

**Common mistake:** Logging a trace ID in only one service instead of propagating trace context end to end.

</details>

<details>
<summary><strong>Q14. Explain Spring Boot Actuator and custom health indicators.</strong></summary>

### 1. Interview-ready answer

Spring Boot Actuator provides production-oriented endpoints for monitoring and managing application behavior.

Common endpoints include health, metrics, info, and environment-related diagnostics, subject to configuration and access controls.

Custom health indicators allow an application to report the status of important dependencies or capabilities.

### 2. Simple explanation

Actuator exposes operational information so monitoring systems and orchestration platforms can understand application health.

### 3. Technical deep dive

Dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Custom health indicator:

```java
@Component
class InventoryHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        boolean available = checkInventoryDependency();

        if (available) {
            return Health.up().build();
        }

        return Health.down()
                .withDetail("dependency", "inventory")
                .build();
    }
}
```

Important distinction:

- Liveness: Is the application process functioning?
- Readiness: Should this instance receive traffic?
- Startup: Has initialization completed?

Do not make liveness depend on every external service. A temporary database outage should not necessarily cause every application Pod to restart.

Protect sensitive Actuator endpoints using network restrictions and authentication.

### 4. Follow-up questions

1. Should a dependency failure always make liveness DOWN? Usually not.
2. How does Kubernetes use readiness? It stops sending normal Service traffic to unready Pods.
3. Can Actuator expose sensitive information? Yes. Restrict endpoint exposure and access.

**Common mistake:** Exposing every Actuator endpoint publicly.

</details>

<details>
<summary><strong>Q15. Explain @Async, @Scheduled, and ShedLock in a multi-instance application.</strong></summary>

### 1. Interview-ready answer

`@Async` runs eligible methods asynchronously using a configured task executor.

`@Scheduled` triggers methods according to a configured schedule.

In a multi-instance deployment, the same scheduled method may run independently on every application instance. ShedLock provides distributed locking so that only one instance executes a scheduled task at a time, assuming a correctly configured shared lock provider.

### 2. Simple explanation

- `@Async`: Execute work on another thread.
- `@Scheduled`: Run work periodically.
- ShedLock: Coordinate scheduled work across multiple application instances.

### 3. Technical deep dive

Enable scheduling and asynchronous execution:

```java
@Configuration
@EnableScheduling
@EnableAsync
class SchedulingConfig {
}
```

Scheduled task:

```java
@Scheduled(cron = "0 0/5 * * * *")
public void reconcileOrders() {
    // Reconciliation work
}
```

Async task:

```java
@Async("applicationTaskExecutor")
public CompletableFuture<Void> sendNotification() {
    notificationService.send();
    return CompletableFuture.completedFuture(null);
}
```

ShedLock example:

```java
@Scheduled(cron = "0 0/5 * * * *")
@SchedulerLock(
    name = "reconcileOrders",
    lockAtMostFor = "PT10M",
    lockAtLeastFor = "PT1M"
)
public void reconcileOrders() {
    // Run on one instance at a time.
}
```

Important details:

- Configure a bounded executor.
- Define queue capacity and rejection behavior.
- Avoid blocking shared worker pools.
- Set lock duration based on expected execution time.
- Understand lock expiry and crash behavior.
- Make jobs idempotent because distributed locks are not a substitute for durable business guarantees.

### 4. Follow-up questions

1. Does `@Scheduled` run only once in a cluster? No.
2. Does ShedLock guarantee exactly-once processing? No. It coordinates execution, but crashes and lock expiry still require idempotency.
3. Does `@Async` automatically propagate transactions? No. Transactions are generally thread-bound and need explicit design.

**Common mistake:** Using `@Scheduled` in a horizontally scaled application without considering duplicate execution.

</details>

<details>
<summary><strong>Q16. Explain Spring Boot profiles and externalized configuration.</strong></summary>

### 1. Interview-ready answer

Spring Boot profiles allow environment-specific configuration and bean registration.

Externalized configuration allows values to come from properties files, YAML, environment variables, command-line arguments, configuration servers, and other supported sources.

Sensitive values should be provided through a secret-management mechanism rather than committed into source control.

### 2. Simple explanation

The same application can use different configuration for development, testing, and production without changing application code.

### 3. Technical deep dive

Example:

```yaml
spring:
  profiles:
    active: dev
```

Profile-specific files:

```text
application.yml
application-dev.yml
application-test.yml
application-prod.yml
```

Typed configuration:

```java
@ConfigurationProperties(prefix = "payment")
public record PaymentProperties(
        String baseUrl,
        Duration timeout,
        int maxRetries
) {}
```

Register the configuration using `@ConfigurationPropertiesScan` or `@EnableConfigurationProperties`.

Important practices:

- Validate required configuration at startup.
- Keep defaults safe.
- Avoid secrets in Git.
- Separate configuration from application artifacts.
- Avoid excessive profile-specific business logic.
- Document precedence and overrides.

### 4. Follow-up questions

1. What is the difference between `@Value` and `@ConfigurationProperties`? The latter is better for structured, validated groups of settings.
2. What happens when a required property is missing? Depending on binding and validation, startup can fail.
3. Should production behavior be controlled by many profiles? Prefer a small, clear configuration model.

**Common mistake:** Using profiles to maintain separate application implementations instead of configuration differences.

</details>

<details>
<summary><strong>Q17. Explain Spring Batch: chunk processing, restartability, skip, and retry.</strong></summary>

### 1. Interview-ready answer

Spring Batch is designed for robust batch-processing workloads.

A job consists of steps. A chunk-oriented step reads items, processes them, and writes them in configured chunks within transaction boundaries.

It supports restartability, execution metadata, skip policies, retry policies, listeners, and partitioning.

### 2. Simple explanation

Read a group of records, process them, and write them as one chunk rather than processing the entire dataset in one transaction.

### 3. Technical deep dive

Typical flow:

```text
Job
 |
 +-- Step
      |
      +-- ItemReader
      |
      +-- ItemProcessor
      |
      +-- ItemWriter
```

Example:

```java
@Bean
Step importOrders(
        JobRepository jobRepository,
        PlatformTransactionManager transactionManager,
        ItemReader<OrderInput> reader,
        ItemProcessor<OrderInput, Order> processor,
        ItemWriter<Order> writer
) {
    return new StepBuilder("importOrders", jobRepository)
            .<OrderInput, Order>chunk(100, transactionManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .build();
}
```

Important concepts:

- Chunk size controls transaction grouping.
- JobRepository stores execution metadata.
- Restartability depends on reader state and job configuration.
- Skip is appropriate for known bad records.
- Retry is appropriate for transient failures.
- Partitioning can distribute work across workers.

External side effects require special attention. A database rollback cannot automatically undo an email or external API call. Use idempotency and outbox-style patterns where necessary.

### 4. Follow-up questions

1. What happens if a chunk fails? The transaction generally rolls back and the step follows configured retry/skip behavior.
2. How do you make batch jobs restartable? Persist execution state and use restartable readers/processors/writers.
3. Should every error be skipped? No. Business-critical failures should fail the job when appropriate.

**Common mistake:** Treating a batch job as a simple loop without transaction, restart, and idempotency design.

</details>

<details>
<summary><strong>Q18. Compare Spring WebFlux and Spring MVC. When is reactive programming worth it?</strong></summary>

### 1. Interview-ready answer

Spring MVC is based on the Servlet model and is commonly used for synchronous, blocking request processing.

Spring WebFlux supports reactive programming and non-blocking I/O using Reactive Streams types such as `Mono` and `Flux`.

WebFlux is useful when an application has high concurrent I/O workloads and uses non-blocking dependencies end to end. It is not automatically better for CPU-intensive tasks or applications that rely heavily on blocking libraries.

### 2. Simple explanation

MVC typically uses a request-handling thread that may wait for blocking work.

WebFlux can use a smaller number of event-loop threads to manage many concurrent I/O operations without blocking those threads.

### 3. Technical deep dive

MVC:

```java
@GetMapping("/orders/{id}")
public OrderResponse getOrder(@PathVariable UUID id) {
    return orderService.getOrder(id);
}
```

WebFlux:

```java
@GetMapping("/orders/{id}")
public Mono<OrderResponse> getOrder(@PathVariable UUID id) {
    return orderService.getOrderReactive(id);
}
```

Key differences:

- MVC is commonly paired with blocking JDBC/JPA.
- WebFlux is commonly paired with reactive database drivers such as R2DBC.
- Blocking calls on event-loop threads can severely reduce throughput.
- Reactive pipelines introduce additional complexity around debugging, context propagation, and error handling.

For an existing Spring Boot application using JPA, moving to WebFlux does not make the database access non-blocking.

### 4. Follow-up questions

1. Can WebFlux call a blocking JPA repository? Yes, but blocking work must be isolated appropriately; the design may lose much of the reactive benefit.
2. Is reactive programming useful for CPU-intensive work? Usually not by itself.
3. Can Spring MVC handle high concurrency? Yes. Thread pools, connection management, and modern Java virtual threads can make it suitable for many workloads.

**Common mistake:** Assuming reactive programming is always faster or that returning `Mono` automatically makes all underlying operations non-blocking.

</details>

<details>
<summary><strong>Q19. What are common Spring Boot 3 and Java 21 migration pitfalls?</strong></summary>

### 1. Interview-ready answer

Migrating to Spring Boot 3 and Java 21 requires reviewing framework compatibility, Java runtime behavior, dependencies, and application infrastructure.

Important Spring Boot 3 changes include the move from Java EE `javax.*` APIs to Jakarta EE `jakarta.*` APIs and the requirement for Java 17 or later.

Java 21 adds features such as virtual threads, record patterns, pattern matching for switch, and sequenced collections. These features should be adopted selectively rather than as an automatic migration objective.

### 2. Simple explanation

A framework upgrade is not just changing the Java version. It can involve package changes, dependency incompatibilities, configuration changes, and runtime behavior.

### 3. Technical deep dive

Migration checklist:

1. Verify Spring Boot and Spring Cloud release-train compatibility.
2. Upgrade Java and build plugins.
3. Replace applicable `javax.*` imports with `jakarta.*`.
4. Review Hibernate and Spring Security migration changes.
5. Check third-party library compatibility.
6. Review removed or deprecated APIs.
7. Validate serialization and database behavior.
8. Run integration tests and production-like performance tests.

Java 21 virtual threads:

```properties
spring.threads.virtual.enabled=true
```

When enabled in supported Spring Boot versions, virtual threads can reduce the cost of blocking thread-per-request workloads.

However:

- They do not increase database connection capacity.
- They do not remove downstream service limits.
- Thread-local assumptions require review.
- Pinning and native blocking behavior should be investigated.
- Concurrency still needs bounded resource access.

### 4. Follow-up questions

1. Can Java 21 virtual threads replace all thread pools? No. Resource limits and specialized execution workloads still need control.
2. Why did `javax.persistence` imports stop compiling? Spring Boot 3 uses Jakarta Persistence APIs.
3. Can Spring Boot and Spring Cloud versions be upgraded independently? They must be chosen from compatible release trains.

**Common mistake:** Upgrading the JDK without validating framework, dependency, and deployment compatibility.

</details>

<details>
<summary><strong>Q20. Explain Spring Boot native images and startup optimization.</strong></summary>

### 1. Interview-ready answer

Spring Boot can create native executables using GraalVM Native Image and Spring AOT processing.

Native images can reduce startup time and memory footprint for suitable workloads, but they introduce build-time constraints around reflection, dynamic class loading, proxies, and resource discovery.

Startup optimization should begin with measurement. A native image is one option, not the first solution for every slow-starting application.

### 2. Simple explanation

A traditional Java application runs on the JVM and loads classes at runtime. A native image compiles the application and much of its reachable code ahead of time into a native executable.

### 3. Technical deep dive

Potential benefits:

- Faster startup.
- Lower memory footprint in some workloads.
- Useful for serverless and short-lived workloads.

Potential trade-offs:

- Longer and more complex builds.
- Reflection and dynamic behavior may require configuration or hints.
- Different runtime characteristics.
- More difficult debugging in some cases.
- Native compatibility of third-party libraries must be checked.

Before adopting native images, measure:

- Application startup time.
- Container memory.
- Readiness time.
- JIT warm-up impact.
- Request throughput and latency.
- Build and deployment costs.

Other startup improvements include:

- Removing unnecessary dependencies.
- Avoiding expensive initialization in constructors.
- Lazy initialization where appropriate.
- Optimizing database migration and connection startup.
- Reducing synchronous remote calls during startup.
- Correctly configuring Kubernetes startup probes.

### 4. Follow-up questions

1. Is native image always faster at runtime? Not necessarily. Startup and memory may improve while peak throughput or warm-up behavior differs.
2. Why is reflection challenging? Native image analysis needs to know what code and metadata are reachable at build time.
3. Should slow startup be fixed with a longer Kubernetes liveness delay? First determine the cause and configure startup probes appropriately; do not hide an unhealthy initialization process.

**Common mistake:** Choosing native image before measuring whether startup time or memory is actually the bottleneck.

</details>

---

# Senior-Level Integration Scenarios

<details>
<summary><strong>Scenario 1. Your application has 20 pods, and all of them execute the same scheduled reconciliation job. How would you fix it?</strong></summary>

### Recommended answer

First, establish whether the job should run once per cluster or independently per pod.

If it should run once, use a distributed coordination mechanism such as ShedLock backed by a shared database or Redis provider. Ensure lock duration and recovery behavior are correct.

For critical business processing, also make the job idempotent and persist its progress. A distributed lock alone does not guarantee exactly-once business execution.

Alternative approaches include Kubernetes CronJobs or a dedicated scheduler service, depending on operational requirements.

### Follow-up questions

1. What if the lock expires while the job is still running?
2. What if the worker crashes after partially processing records?
3. How would you distribute a large reconciliation workload?

</details>

<details>
<summary><strong>Scenario 2. Your Spring Boot service uses WebClient but has poor performance because a developer calls block() everywhere. What is happening?</strong></summary>

### Recommended answer

The application is using a reactive client but blocking its execution flow. If blocking occurs on event-loop threads, it can prevent those threads from processing other requests efficiently.

I would identify the blocking call sites, inspect thread dumps and latency metrics, and determine whether the application should use a genuinely reactive stack or a simpler synchronous MVC architecture.

Do not mix blocking and non-blocking code without an explicit execution strategy.

### Follow-up questions

1. Why are event-loop threads important?
2. Can a blocking JPA repository be used in WebFlux?
3. Would Spring MVC with virtual threads be a simpler alternative?

</details>

<details>
<summary><strong>Scenario 3. Your service uses @Cacheable, but users sometimes see stale product information. How do you investigate?</strong></summary>

### Recommended answer

I would inspect cache key construction, TTL, invalidation behavior, update paths, serialization, and concurrent update scenarios.

I would also determine whether multiple service instances share the same cache and whether other systems update the database without invalidating the cache.

Possible fixes include explicit eviction, event-driven invalidation, versioned keys, shorter TTLs, or cache-aside with controlled refresh.

### Follow-up questions

1. What if a database update succeeds but Redis eviction fails?
2. How would you prevent cache stampedes?
3. When would you use write-through versus cache-aside?

</details>

<details>
<summary><strong>Scenario 4. A downstream service becomes slow and your Spring Boot service starts exhausting its request threads. What would you do?</strong></summary>

### Recommended answer

I would first inspect downstream latency, thread utilization, connection pools, pending requests, and timeouts.

Then I would introduce bounded timeouts, concurrency limits, and bulkhead isolation. A circuit breaker can prevent repeatedly calling an unhealthy dependency.

Retries must be bounded, use backoff and jitter, and apply only to safe operations.

I would also consider graceful degradation where business semantics allow it.

### Follow-up questions

1. Why are timeouts necessary even with circuit breakers?
2. How does a bulkhead differ from a rate limiter?
3. What is the danger of retrying at multiple service layers?

</details>

---

# Final Readiness Checklist

- [ ] Explain Spring Data repository abstractions and query derivation.
- [ ] Compare offset and keyset pagination.
- [ ] Design interface and DTO projections.
- [ ] Implement auditing and soft deletes.
- [ ] Explain Redis caching and invalidation.
- [ ] Explain Spring Cloud's purpose and when not to use it.
- [ ] Configure Gateway routes and filters.
- [ ] Explain centralized configuration and secret management.
- [ ] Compare Feign, RestClient, RestTemplate, and WebClient.
- [ ] Configure resilience patterns without retry amplification.
- [ ] Explain Kubernetes-native discovery versus Eureka.
- [ ] Build message-driven functions with Spring Cloud Stream.
- [ ] Trace requests across services with Micrometer Tracing.
- [ ] Secure Actuator endpoints and design health checks.
- [ ] Coordinate scheduled jobs across instances.
- [ ] Configure Spring Batch restart, skip, and retry behavior.
- [ ] Explain MVC versus WebFlux trade-offs.
- [ ] Plan Spring Boot 3 and Java 21 migration.
- [ ] Evaluate native images using measurable startup and runtime goals.

**Senior interview principle:** Be ready to explain not only how to configure a Spring feature, but also how it behaves under concurrency, failure, horizontal scaling, and production load.