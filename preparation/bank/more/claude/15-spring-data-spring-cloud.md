# 15 — Spring Data & Spring Cloud

<details>
<summary><strong>Q1. Explain Spring Data repositories: CrudRepository, JpaRepository and derived queries.</strong></summary>

### 1. Naive explanation

You declare an interface and Spring writes the implementation for you, including simple queries inferred from method names.

### 2. Deep technical understanding

- Hierarchy: `Repository` (marker) → `CrudRepository` → `ListCrudRepository`, and `PagingAndSortingRepository` for pagination. `JpaRepository` adds JPA-specific methods such as `flush()` and `saveAllAndFlush()`.
- At startup Spring creates a proxy backed by `SimpleJpaRepository`.
- Derived queries parse method names: `findByStatusAndCreatedAtAfter`, `countByCustomerId`, `existsByEmail`, `findTop5ByOrderByTotalDesc`.
- Derived names become unreadable quickly. Switch to `@Query` for anything complex.

### 3. Interview-ready answer

Spring Data generates repository implementations at runtime. I use derived queries for simple lookups and `@Query` or projections for anything non-trivial, and I choose the narrowest repository interface that fits.

### Follow-up questions

**Q: What happens if a derived method name has a typo in a property?**

The application fails at startup with a `PropertyReferenceException`, which is a useful early failure.

**Q: Why prefer a narrower interface than `JpaRepository`?**

It exposes fewer operations (for example blocking `deleteAll`) and documents what the aggregate really needs.

</details>

<details>
<summary><strong>Q2. How do pagination and sorting work, and what is offset versus keyset pagination?</strong></summary>

### 1. Naive explanation

Offset pagination says "skip the first 10,000 rows, give me the next 20". Keyset pagination says "give me 20 rows after this specific row", which is much cheaper deep in the list.

### 2. Deep technical understanding

- `Pageable` (`PageRequest.of(page, size, sort)`) returns `Page` (includes a total count query) or `Slice` (no count query, only knows if there is a next page).
- Offset cost grows with the offset, because the database still walks past skipped rows. Concurrent inserts can also cause duplicates or gaps between pages.
- Keyset: `WHERE (created_at, id) < (:ts, :id) ORDER BY created_at DESC, id DESC LIMIT 20`, needs a matching index and a unique tiebreaker.
- Recent Spring Data versions provide a scrolling API (`ScrollPosition`, `Window`) for keyset scrolling.

### 3. Interview-ready answer

I use `Slice` when a total count is not needed, and keyset pagination for large or infinite-scroll data sets, with a composite index matching the sort order.

### Follow-up questions

**Q: Why is `Page` sometimes slow?**

It runs an extra `COUNT(*)` query, which is expensive on big tables with complex joins.

</details>

<details>
<summary><strong>Q3. Explain interface and class projections, and @Query (JPQL versus native).</strong></summary>

### 1. Naive explanation

A projection asks the database for only the columns you need. `@Query` lets you write the query yourself when method names are not enough.

### 2. Deep technical understanding

- Interface projections: closed (getters match properties, selects only those columns) or open (`@Value` SpEL, loads the full entity).
- Class-based projections: DTO classes or records with a constructor, for example `select new com.x.OrderDto(o.id, o.total) from Order o`.
- Dynamic projections: `<T> List<T> findByStatus(String s, Class<T> type)`.
- JPQL is portable and entity-based. `nativeQuery = true` gives full SQL power but loses portability, and pagination needs an explicit `countQuery`.
- Modifying queries need `@Modifying` and often `clearAutomatically = true` to avoid a stale persistence context.

### 3. Interview-ready answer

I default to closed interface projections or DTO records for reads, JPQL for most custom queries, and native SQL for database-specific features or reporting, with `@Modifying(clearAutomatically = true)` for bulk updates.

### Follow-up questions

**Q: Why use `clearAutomatically` on a bulk update?**

The update bypasses the persistence context, so entities already loaded would otherwise show old values.

</details>

<details>
<summary><strong>Q4. How do you implement auditing and soft deletes with Spring Data and Hibernate?</strong></summary>

### 1. Naive explanation

Auditing automatically stamps who changed a row and when. Soft delete marks a row as deleted instead of removing it.

### 2. Deep technical understanding

- Enable with `@EnableJpaAuditing`, add `@EntityListeners(AuditingEntityListener.class)`, and use `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy`. Supply the current user through an `AuditorAware` bean.
- Soft delete: `@SQLDelete(sql = "update x set deleted = true where id = ?")` plus a filter annotation (`@SQLRestriction` in recent Hibernate, `@Where` in older versions).
- Pitfalls: native queries and joins can bypass the filter, and unique constraints clash with soft-deleted rows. Use a partial unique index such as `WHERE deleted = false`.
- Consider whether you actually need history: an append-only audit table or Hibernate Envers may be a better fit.

### 3. Interview-ready answer

I use JPA auditing for timestamps and user stamps, soft delete only when business rules require recoverability, and I handle uniqueness with partial indexes.

### Follow-up questions

**Q: How do you get a full change history?**

Use Hibernate Envers or database-level audit tables or triggers, because timestamp columns alone only show the last change.

</details>

<details>
<summary><strong>Q5. How do you use Spring Data Redis, RedisTemplate and @Cacheable correctly?</strong></summary>

### 1. Naive explanation

`RedisTemplate` is a direct line to Redis. `@Cacheable` is a shortcut that stores a method's result so the next call skips the work.

### 2. Deep technical understanding

- Spring Boot uses Lettuce as the default client.
- Default `RedisTemplate` uses JDK serialization, which is unreadable and brittle. Configure String keys and JSON values, or use `StringRedisTemplate`.
- `@Cacheable` needs `@EnableCaching` and a `RedisCacheManager`. Always set a TTL via `RedisCacheConfiguration.entryTtl`, otherwise memory grows without bound.
- Use key prefixes, version the cached class shape, and decide whether to cache `null`.
- Remember `@Cacheable` is proxy-based, so self-invocation bypasses it.
- It does not by itself prevent cache stampede. Add locking or request coalescing for hot keys.

### 3. Interview-ready answer

I configure JSON serialization, explicit TTLs per cache, and clear key naming. For hot keys I add protection against stampedes and always plan invalidation on writes.

### Follow-up questions

**Q: What breaks when you change the cached class?**

Old serialized values may fail to deserialize after deployment. Version the cache name or key prefix.

</details>

<details>
<summary><strong>Q6. What is Spring Cloud and what problems does it solve?</strong></summary>

### 1. Naive explanation

It is a toolbox for building services that run across many machines: shared configuration, finding other services, routing, and handling failures.

### 2. Deep technical understanding

| Concern | Spring Cloud option |
|---|---|
| Central config | Spring Cloud Config, Vault, Kubernetes ConfigMaps |
| Discovery | Eureka, Consul, Kubernetes DNS |
| Edge routing | Spring Cloud Gateway |
| Client load balancing | Spring Cloud LoadBalancer |
| Resilience | Resilience4j |
| Messaging | Spring Cloud Stream |
| Tracing | Micrometer Tracing |

- Netflix components (Hystrix, Ribbon, Zuul) are retired and replaced by the options above.
- Spring Cloud release trains must match the Spring Boot version.
- On Kubernetes, many of these concerns are already provided by the platform, so adopt only what you really need.

### 3. Interview-ready answer

Spring Cloud packages common distributed-system patterns. On Kubernetes I rely on the platform for discovery and config where possible, and use Spring Cloud mainly for Gateway, Resilience4j, Stream and tracing integration.

### Follow-up questions

**Q: Is Spring Cloud required for microservices?**

No. It is optional tooling, and platforms like Kubernetes and service meshes cover several of its roles.

</details>

<details>
<summary><strong>Q7. Explain Spring Cloud Gateway: routes, predicates and filters.</strong></summary>

### 1. Naive explanation

The gateway is the front door. It looks at each incoming request, decides which service should receive it, and can add checks on the way.

### 2. Deep technical understanding

- A route has an id, destination URI, predicates (path, header, method, host) and filters.
- The classic gateway is reactive (WebFlux and Netty), so avoid blocking calls inside filters. A servlet-based variant also exists.
- Common filters: authentication and token validation, `RequestRateLimiter` (Redis token bucket), circuit breaker, retry, rewrite path, add or remove headers.
- Global filters apply to every route and are ideal for correlation ids and logging.
- Keep business logic out of the gateway. It should handle cross-cutting edge concerns only.

### 3. Interview-ready answer

The gateway is the single entry point handling routing, authentication, rate limiting and cross-cutting filters. I keep it stateless, non-blocking and free of domain logic.

### Follow-up questions

**Q: Why can a blocking call in a gateway filter be harmful?**

It blocks a small number of event-loop threads and can stall all in-flight requests.

</details>

<details>
<summary><strong>Q8. How does Spring Cloud Config work, and how do you refresh configuration?</strong></summary>

### 1. Naive explanation

Services fetch their settings from one central place at startup instead of each carrying its own copy.

### 2. Deep technical understanding

- Config Server serves properties from a Git repository (or Vault) by application name and profile.
- Clients import it with `spring.config.import=optional:configserver:http://...`. The old bootstrap mechanism is replaced by config import.
- Refresh at runtime with `@RefreshScope` beans and `/actuator/refresh`, or broadcast through Spring Cloud Bus.
- Secrets: use encryption (`{cipher}`) or, better, Vault or Kubernetes Secrets.
- On Kubernetes, ConfigMaps and Secrets mounted as files or environment variables are the simpler default.
- Config Server availability matters at startup. Use `optional:` and sensible fail-fast settings.

### 3. Interview-ready answer

Config Server centralizes and versions configuration in Git. For runtime changes I use `@RefreshScope`, and for secrets I use a proper secret store, not plain Git properties.

### Follow-up questions

**Q: What cannot be refreshed without a restart?**

Anything bound at startup into non-refreshable beans, such as datasource pool settings in many setups.

</details>

<details>
<summary><strong>Q9. OpenFeign versus RestTemplate versus RestClient versus WebClient.</strong></summary>

### 1. Naive explanation

All four call another service over HTTP. They differ in style (declarative or fluent) and in whether they block.

### 2. Deep technical understanding

| Client | Style | Notes |
|---|---|---|
| `RestTemplate` | Blocking, template | In maintenance mode, avoid in new code |
| `RestClient` | Blocking, fluent (Spring 6.1+) | Modern replacement for `RestTemplate` |
| `WebClient` | Non-blocking, reactive | Also usable synchronously with `block()` |
| OpenFeign | Declarative interface | Integrates with load balancer and circuit breaker |

- Spring 6 also offers HTTP interface clients (`@HttpExchange`) for declarative calls without Feign.
- Whatever the client, always set connect and read timeouts, otherwise a slow dependency can exhaust your threads.

### 3. Interview-ready answer

For blocking code I use `RestClient` or a declarative client, and `WebClient` in reactive stacks. The key practice is explicit timeouts, retries only for idempotent calls, and a circuit breaker.

### Follow-up questions

**Q: What is the default timeout of most HTTP clients?**

Often very long or infinite, which is why they must be configured explicitly.

</details>

<details>
<summary><strong>Q10. How do you configure Resilience4j: circuit breaker, retry, bulkhead and rate limiter?</strong></summary>

### 1. Naive explanation

These are safety valves. The circuit breaker stops calling a failing service, retry handles brief hiccups, bulkhead limits how much one dependency can consume, and the rate limiter caps call frequency.

### 2. Deep technical understanding

- Circuit breaker states: `CLOSED` → `OPEN` → `HALF_OPEN`. Key settings: `slidingWindowType` and `slidingWindowSize`, `failureRateThreshold`, `slowCallDurationThreshold`, `waitDurationInOpenState`, `permittedNumberOfCallsInHalfOpenState`.
- Retry: `maxAttempts`, `waitDuration`, exponential backoff with jitter, and `retryExceptions` or `ignoreExceptions`. Retry only transient errors and idempotent operations.
- Bulkhead: semaphore or thread-pool limits on concurrent calls.
- Time limiter: cap call duration.
- Default aspect order in Spring Boot: Retry wraps CircuitBreaker, which wraps RateLimiter, TimeLimiter and Bulkhead.
- Always provide a fallback and expose metrics.

### 3. Interview-ready answer

I combine a timeout, a bounded retry with backoff and jitter, a circuit breaker with tuned thresholds, and a bulkhead for isolation, then monitor open-state transitions and fallback rates.

### Follow-up questions

**Q: Why can retry make an outage worse?**

Retries multiply load on an already struggling service. Use limits, backoff, jitter and circuit breaking.

</details>

<details>
<summary><strong>Q11. How do service discovery and client-side load balancing work?</strong></summary>

### 1. Naive explanation

Instead of hard-coding addresses, a service asks a registry "where is the payments service right now?" and picks one of the available instances.

### 2. Deep technical understanding

- Eureka: instances register and send heartbeats, and clients cache the registry. Default heartbeat is 30 seconds with eviction after about 90 seconds of silence, so stale entries are possible.
- Spring Cloud LoadBalancer provides client-side balancing (round-robin by default).
- On Kubernetes, a `Service` plus cluster DNS gives discovery and server-side balancing, so a separate registry is usually unnecessary. Spring Cloud Kubernetes can bridge when needed.
- Health checks must reflect readiness so traffic is not routed to instances still starting.

### 3. Interview-ready answer

Outside Kubernetes I use a registry with client-side balancing. Inside Kubernetes I use Services and DNS, plus readiness probes to control traffic eligibility.

### Follow-up questions

**Q: What is the drawback of client-side load balancing?**

Every client must carry balancing logic and a possibly stale view of instances.

</details>

<details>
<summary><strong>Q12. How does Spring Cloud Stream work with Kafka?</strong></summary>

### 1. Naive explanation

You write plain Java functions that receive or produce messages, and the framework connects them to Kafka topics through configuration.

### 2. Deep technical understanding

- Functional model: beans of type `Supplier`, `Function` or `Consumer`.
- Bindings are named by convention, for example `process-in-0` and `process-out-0`, and mapped to destinations in configuration.
- Consumer groups, partitions, retry (`maxAttempts`) and dead-letter queues (`enableDlq`) are configured per binding.
- Message conversion and headers are handled by the framework.
- Trade-off: it hides broker details, which helps portability but can obscure Kafka-specific tuning. For fine control, use Spring Kafka directly.

### 3. Interview-ready answer

Spring Cloud Stream gives a broker-agnostic functional programming model with groups, retries and DLQ configured declaratively. I choose Spring Kafka directly when I need precise control over offsets, transactions or consumer behavior.

### Follow-up questions

**Q: How do you make a Stream consumer idempotent?**

Store processed event ids or use natural idempotency in the business operation, because delivery is at-least-once.

</details>

<details>
<summary><strong>Q13. How does tracing work with Micrometer Tracing in Spring Boot 3?</strong></summary>

### 1. Naive explanation

Each request gets an id that follows it through every service, so you can see the whole journey in one place.

### 2. Deep technical understanding

- Spring Cloud Sleuth was replaced by Micrometer Tracing in Spring Boot 3, with OpenTelemetry or Brave as the bridge.
- A trace id identifies the whole request and span ids identify each step. Context propagates through headers such as W3C `traceparent`.
- Trace and span ids are added to log lines via MDC so logs can be correlated.
- Control volume with `management.tracing.sampling.probability`.
- Export to a backend through OTLP or Zipkin.
- Propagation across async boundaries and message brokers must be configured, or traces break.

### 3. Interview-ready answer

Micrometer Tracing propagates trace context over HTTP and messaging, injects ids into logs, and exports spans to a backend. I tune sampling to balance cost and visibility.

### Follow-up questions

**Q: Why do traces sometimes break at `@Async` calls?**

The context is held per thread. Use context-propagating executors.

</details>

<details>
<summary><strong>Q14. How do Spring Boot Actuator health checks and probes work?</strong></summary>

### 1. Naive explanation

Actuator exposes small endpoints that say whether the app is alive and ready, so Kubernetes and monitoring can react.

### 2. Deep technical understanding

- Expose selectively: `management.endpoints.web.exposure.include=health,info,prometheus`, and secure them.
- Probes: liveness (should it be restarted) and readiness (should it receive traffic), enabled with `management.endpoint.health.probes.enabled=true`.
- Custom checks implement `HealthIndicator`.
- Do not put external dependencies (database, downstream services) in the liveness probe. A dependency outage would then restart every pod, causing a cascading failure.
- Metrics are exposed via Micrometer, for example the Prometheus endpoint.

### 3. Interview-ready answer

Liveness checks only that the process is not stuck, while readiness reflects ability to serve traffic including critical dependencies. I secure and limit exposed actuator endpoints.

### Follow-up questions

**Q: What happens if readiness fails during a rolling update?**

The pod is removed from service endpoints, so traffic goes only to healthy pods.

</details>

<details>
<summary><strong>Q15. How do @Async, @Scheduled and ShedLock behave in a multi-instance deployment?</strong></summary>

### 1. Naive explanation

If three copies of your app each run the same scheduled job, the job runs three times. You need something to make only one copy do it.

### 2. Deep technical understanding

- `@Async` needs `@EnableAsync` and a configured executor. Unbounded or default pools can overload the system, and exceptions are lost unless an `AsyncUncaughtExceptionHandler` is set.
- `@Scheduled` runs on every instance. By default, scheduling uses a single thread, so one slow job delays the rest.
- ShedLock uses a shared store (database or Redis) with `lockAtMostFor` and `lockAtLeastFor` so only one instance runs the job.
- Alternatives: a Kubernetes `CronJob`, or clustered Quartz.
- Jobs should be idempotent in case a lock expires during a long run.

### 3. Interview-ready answer

I configure explicit executors, make scheduled jobs idempotent, and use ShedLock or a Kubernetes CronJob to prevent duplicate execution across instances.

### Follow-up questions

**Q: What if the job takes longer than `lockAtMostFor`?**

Another instance may start it. Set the value above the maximum expected duration and keep the job idempotent.

</details>

<details>
<summary><strong>Q16. How do Spring Boot profiles and externalized configuration work?</strong></summary>

### 1. Naive explanation

The same application reads different settings depending on where it runs, with a clear order deciding whose value wins.

### 2. Deep technical understanding

- Precedence, highest first (simplified): command-line args, environment variables, profile-specific files (`application-prod.yml`), then `application.yml`, then defaults.
- `@ConfigurationProperties` binds structured, validated, type-safe config and is preferred over scattered `@Value`.
- Relaxed binding maps `MY_APP_TIMEOUT` to `my.app.timeout`.
- Profile groups combine profiles, and `spring.config.import` pulls in extra sources.
- Never commit secrets. Use environment injection, Kubernetes Secrets or Vault.

### 3. Interview-ready answer

I use `@ConfigurationProperties` with validation, override per environment through env variables and profiles, and keep secrets out of the repository.

### Follow-up questions

**Q: Why prefer `@ConfigurationProperties` over `@Value`?**

It is grouped, validated, typed, testable and easier to document and refactor.

</details>

<details>
<summary><strong>Q17. How does Spring Batch work: chunk processing, restartability, skip and retry?</strong></summary>

### 1. Naive explanation

A batch job processes a large pile of records in manageable chunks, remembers how far it got, and can resume after a failure.

### 2. Deep technical understanding

- Structure: `Job` → `Step` → reader, processor, writer for chunk-oriented steps. Each chunk is one transaction, sized by the chunk (commit) interval.
- `JobRepository` stores metadata (executions, step contexts) enabling restart from the last committed chunk.
- A `JobInstance` is identified by job name plus identifying parameters. Rerunning with identical parameters after success is rejected.
- Fault tolerance: configurable `skip` and `retry` policies with limits.
- Scale with multi-threaded steps, partitioning, or remote chunking.
- Keep processors idempotent, because chunks may be retried.

### 3. Interview-ready answer

Spring Batch gives transactional chunking, persisted state for restart, and built-in skip and retry. I choose chunk size by measuring throughput versus memory and rollback cost.

### Follow-up questions

**Q: How does a restart avoid reprocessing committed records?**

Reader state is saved in the step execution context at each chunk commit, and the restart resumes from there.

</details>

<details>
<summary><strong>Q18. WebFlux versus Spring MVC: when is reactive worth it?</strong></summary>

### 1. Naive explanation

MVC gives each request its own waiting thread. WebFlux uses a few threads that never wait, handing work off whenever something is slow.

### 2. Deep technical understanding

- WebFlux runs on an event loop (Netty) with `Mono` and `Flux` and backpressure.
- It shines with high-concurrency, I/O-bound workloads and streaming, but only if the whole chain is non-blocking (R2DBC, reactive clients). JDBC and JPA are blocking.
- A blocking call on an event-loop thread can freeze throughput.
- With virtual threads (Java 21, `spring.threads.virtual.enabled=true`), MVC can handle large numbers of blocking requests with simple code.
- Reactive code is harder to debug and test.

### 3. Interview-ready answer

I choose MVC with virtual threads for typical CRUD and blocking I/O services, and WebFlux when I need streaming, backpressure or an end-to-end non-blocking pipeline.

### Follow-up questions

**Q: Is WebFlux automatically faster?**

No. It only improves resource use under high concurrency with non-blocking I/O, and can be slower for CPU-bound work.

</details>

<details>
<summary><strong>Q19. What are the pitfalls when migrating to Spring Boot 3 and Java 21?</strong></summary>

### 1. Naive explanation

Spring Boot 3 changed several foundations at once, so a migration breaks in a few predictable places.

### 2. Deep technical understanding

- Java 17 is the minimum. Java 21 is supported and adds virtual threads.
- `javax.*` became `jakarta.*`. Imports and some third-party libraries must be updated.
- Hibernate 6 changes: query and id generation behavior differ, and some annotations changed.
- Spring Security 6: `WebSecurityConfigurerAdapter` removed, lambda DSL, `authorizeHttpRequests`.
- Spring MVC no longer matches trailing slashes by default.
- Sleuth replaced by Micrometer Tracing.
- Approach: upgrade to the latest 2.7 first, fix deprecations, use the properties migrator and OpenRewrite recipes, then move to 3.x.

### 3. Interview-ready answer

I migrate incrementally: latest 2.7, clear deprecations, apply the Jakarta namespace change, adapt Security and Hibernate behavior, and run full regression and performance tests before switching.

### Follow-up questions

**Q: How do you find incompatible libraries early?**

Check each dependency's Jakarta and Boot 3 support, and run the application with the properties migrator and a full integration test suite.

</details>

<details>
<summary><strong>Q20. How do you reduce Spring Boot startup time, and what are the trade-offs of native images?</strong></summary>

### 1. Naive explanation

Find out what is slow while the app starts, then remove or defer that work. Native images skip most startup by compiling ahead of time.

### 2. Deep technical understanding

- Measure first with startup actuator data and logs. Common culprits: slow database migrations, remote calls in `@PostConstruct`, large classpath scanning, and heavy auto-configuration.
- Options: lazy initialization (`spring.main.lazy-initialization`), trimming unused starters, Class Data Sharing, and checkpoint-restore with CRaC where supported.
- GraalVM native images (Spring AOT) start in milliseconds and use less memory, but builds are slower, reflection and proxies need hints, and some dynamic features are limited. Peak throughput may be lower than a warmed JIT.
- In Kubernetes, use a startup probe so slow starts are not mistaken for failure.

### 3. Interview-ready answer

I profile startup, remove blocking work from initialization, use lazy init selectively, and consider native images only when fast scale-out or memory footprint justifies the build and compatibility costs.

### Follow-up questions

**Q: What if Kubernetes kills the pod while it is still starting?**

Add a `startupProbe` with enough tolerance, and keep liveness from firing until startup has completed.

</details>
