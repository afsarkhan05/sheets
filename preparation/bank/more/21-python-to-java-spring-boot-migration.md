# Senior Engineer Interview Question Bank: Python-to-Java Spring Boot Migration

For this requirement, the interviewer is likely evaluating more than whether you know Python and Spring Boot. At senior level, the key question is:

> Can you migrate a running application without breaking its contracts, corrupting data, introducing security gaps, or disrupting production?

A strong answer should connect language and framework knowledge with migration strategy, database consistency, API compatibility, testing, deployment, and operational ownership.

Below is a large question bank with sample interview answers. The answers are written as a starting point: in a real interview, strengthen them with examples from your own experience.

---

# 1. Migration Strategy and Architecture

<details>
<summary><strong>Q1. How would you approach migrating a Python application to Java Spring Boot?</strong></summary>

**Sample answer:**

I would treat it as a product and operational migration, not just a code rewrite.

My approach would be:

1. **Discover the existing system**
   - APIs, consumers, scheduled jobs, queues, databases, and external dependencies.
   - Business rules, validation, error behavior, and security requirements.
   - Production traffic patterns and performance characteristics.

2. **Establish the baseline**
   - Capture API contracts and representative production behavior.
   - Document latency, throughput, error rates, infrastructure cost, and current incidents.

3. **Choose a migration strategy**
   - Prefer incremental migration using a strangler approach when feasible.
   - Avoid a big-bang rewrite unless the application is small and the operational risk is manageable.

4. **Design compatibility**
   - Decide which behaviors must remain identical and which changes require a versioned API.
   - Address JSON formats, authentication, status codes, pagination, and error responses.

5. **Plan data ownership and consistency**
   - Determine whether Python and Java share a database temporarily.
   - Define write ownership, migration sequencing, reconciliation, and rollback.

6. **Implement and validate incrementally**
   - Start with a low-risk vertical slice.
   - Add contract tests, differential tests, integration tests, and performance tests.

7. **Release gradually**
   - Use feature flags, shadow traffic, or canary deployments as appropriate.
   - Monitor business and technical metrics.

8. **Decommission Python only after**
   - Traffic, background jobs, consumers, and data ownership have been fully transferred.
   - Rollback is no longer needed and dependencies are verified.

</details>

<details>
<summary><strong>Q2. What questions would you ask before estimating the migration?</strong></summary>

**Sample answer:**

I would ask questions across business, technical, and operational areas.

**Business:**

- Why are we migrating: performance, maintainability, standardization, cost, hiring, or compliance?
- Is behavior parity required, or are we expected to improve the API?
- What is the acceptable downtime and risk?
- Which business flows are critical?

**Technical:**

- Which Python framework and ORM are used?
- Is there a complete OpenAPI specification?
- How much business logic lives in the database, background workers, or scheduled jobs?
- What database and messaging systems are involved?
- Are there dynamic Python behaviors that are difficult to translate directly?

**Operational:**

- How is the application deployed and monitored?
- What are its traffic patterns, latency requirements, and peak load?
- Can traffic be routed by endpoint, customer, or feature?
- What rollback options exist?
- Are there regulatory or audit requirements?

I would not commit to a detailed estimate until I had investigated unknowns and created a representative migration slice.

</details>

<details>
<summary><strong>Q3. What is the strangler pattern, and how would you use it?</strong></summary>

**Sample answer:**

The strangler pattern replaces an existing system incrementally rather than all at once.

For example, an API gateway can initially route all requests to Python. As Java endpoints are implemented and validated, specific paths or customer cohorts are routed to Spring Boot.

```text
                     ┌───────────────┐
Clients ────────────▶│ API gateway   │
                     └──────┬────────┘
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
          Python application    Java application
          Existing endpoints    Migrated endpoints
```

The difficult part is usually not routing. It is deciding:

- Which service owns each write.
- How both systems access data safely.
- Whether authentication and error responses remain consistent.
- How background jobs are transferred.
- How to roll back after the Java service has written data.

</details>

<details>
<summary><strong>Q4. When would you choose a big-bang migration instead?</strong></summary>

**Sample answer:**

I would consider a big-bang migration when the application is small, has few integrations, has limited data, and can tolerate a maintenance window.

It may also be reasonable if the old architecture makes incremental ownership impossible. Even then, I would require:

- A well-defined contract.
- Full migration and rollback rehearsals.
- Data reconciliation.
- Performance and security testing.
- An explicit go/no-go checklist.

For a large production system with multiple consumers, incremental migration usually reduces risk.

</details>

<details>
<summary><strong>Q5. How would you decide which endpoint or feature to migrate first?</strong></summary>

**Sample answer:**

I would choose a feature that is:

- Important enough to validate the architecture.
- Small enough to complete quickly.
- Low-risk from a financial and operational perspective.
- Representative of the target technology stack.

A read-only endpoint can be a good first candidate because it avoids many write-consistency problems. However, it is also important to migrate a representative write flow early enough to expose transaction, data migration, and rollback challenges.

</details>

<details>
<summary><strong>Q6. What is behavioral compatibility?</strong></summary>

**Sample answer:**

Behavioral compatibility means consumers observe equivalent behavior from the new service for the agreed contract.

It includes more than returning the same fields. I would compare:

- HTTP status codes.
- Response headers.
- JSON field names and types.
- Absent fields versus explicit `null`.
- Date and time formats.
- Decimal precision.
- Ordering of lists.
- Pagination defaults.
- Validation rules.
- Authentication and authorization behavior.
- Error response structure.
- Idempotency and retry behavior.
- Observable side effects.

Two implementations can use the same OpenAPI schema and still be behaviorally incompatible.

</details>

<details>
<summary><strong>Q7. How would you discover undocumented behavior in the Python application?</strong></summary>

**Sample answer:**

I would combine several sources:

1. Read the existing code, configuration, and database schema.
2. Review tests, API specifications, and consumer integrations.
3. Inspect production logs and metrics, subject to privacy rules.
4. Capture representative requests and responses.
5. Interview engineers, product owners, support, and key consumers.
6. Create characterization tests around existing behavior.

I would classify discoveries as:

- Intended behavior.
- Accidental behavior that consumers depend on.
- Bugs that should be fixed only through a planned compatibility change.

I would not assume the old implementation is always correct, but I would avoid silently changing behavior during migration.

</details>

<details>
<summary><strong>Q8. What is a characterization test?</strong></summary>

**Sample answer:**

A characterization test captures the existing system’s observed behavior, especially when formal requirements are incomplete.

For example, if the Python API returns HTTP 422 for a malformed field and includes a specific error code, a characterization test records that behavior. The Java implementation is then tested against it.

These tests are particularly useful for legacy systems, but they must be reviewed: blindly preserving a security flaw or a known bug is not desirable.

</details>

<details>
<summary><strong>Q9. What is shadow traffic, and what are its risks?</strong></summary>

**Sample answer:**

Shadow traffic sends a copy of production requests to the new service while the original service remains responsible for the client response.

It helps compare behavior under realistic traffic.

The main risks are:

- Duplicate writes.
- Triggered emails, payments, or external API calls.
- Exposure of sensitive data.
- Additional load on shared databases and downstream systems.
- False differences caused by timestamps, random IDs, or changing data.

For safe shadowing, I would typically start with read-only requests, isolate or suppress side effects, redact sensitive information, and compare normalized responses.

I would not assume a “shadow” environment is safe merely because its response is not returned to the client.

</details>

<details>
<summary><strong>Q10. How do you know when the migration is complete?</strong></summary>

**Sample answer:**

I would define completion criteria before starting. Typical criteria include:

- All in-scope APIs and jobs run on Java.
- Contract and integration tests pass.
- Data reconciliation is within agreed tolerances.
- Error rates and latency meet service-level objectives.
- Authentication and authorization are verified.
- Background jobs and consumers have a single clear owner.
- Production traffic is fully shifted.
- Rollback and incident procedures have been reviewed.
- The Python system no longer receives required traffic or events.
- Infrastructure, credentials, and operational documentation are updated.
- Old resources are decommissioned only after the agreed observation period.

</details>

# 2. Java 17 and Java 21

<details>
<summary><strong>Q11. Why would you choose Java 17 or Java 21 for a Spring Boot migration?</strong></summary>

**Sample answer:**

Both are long-term support releases. The final choice should follow the organization’s support policy, library compatibility, operational tooling, and vendor support.

Java 21 offers features such as virtual threads and record patterns that may be useful, especially for highly concurrent applications with blocking I/O.

I would also ensure the chosen Spring Boot version is compatible with the selected JDK. Spring Boot 3 requires Java 17 or newer.

</details>

<details>
<summary><strong>Q12. What Java 17 features are useful in this migration?</strong></summary>

**Sample answer:**

Some useful language features available in Java 17 include:

- Records for immutable-style data carriers.
- Sealed classes for controlled hierarchies.
- Pattern matching for `instanceof`.
- Text blocks for readable multiline strings.
- Switch expressions.

For example, a text block makes a complex test payload easier to read:

```java
String requestBody = """
    {
      "customerId": 42,
      "amount": 99.50
    }
    """;
```

I would use these features to improve clarity, not simply to make the code look modern.

</details>

<details>
<summary><strong>Q13. What is a Java record, and when would you use one?</strong></summary>

**Sample answer:**

A record is a concise way to define a class primarily intended to carry data.

```java
public record CreateCustomerRequest(
        String name,
        String email
) {}
```

Java generates a constructor, accessors, `equals`, `hashCode`, and `toString`.

Records are useful for API request and response DTOs and immutable messages. However, immutability is shallow: if a record contains a mutable list, the list can still be modified unless we make a defensive copy.

I generally would not use a record as a conventional JPA entity because JPA entity lifecycle and proxy requirements are a poor fit for record semantics.

</details>

<details>
<summary><strong>Q14. What are sealed classes, and how can they help migration?</strong></summary>

**Sample answer:**

A sealed class or interface restricts which types can implement or extend it.

```java
public sealed interface PaymentResult
        permits PaymentSuccess, PaymentFailure {
}

public record PaymentSuccess(String transactionId)
        implements PaymentResult {
}

public record PaymentFailure(String reason)
        implements PaymentResult {
}
```

This is useful when the domain has a known set of variants. It makes business rules more explicit and supports exhaustive handling in appropriate switch expressions.

During migration, sealed types can replace loosely structured dictionaries or string-based state handling, provided the conversion preserves the existing external contract.

</details>

<details>
<summary><strong>Q15. What are virtual threads in Java 21?</strong></summary>

**Sample answer:**

Virtual threads are lightweight threads managed by the JVM. They make it practical to use a thread-per-request style for large numbers of tasks that spend significant time waiting on blocking I/O.

They are useful when the application performs blocking database or HTTP calls. They do not make CPU-bound work faster, and they do not remove limits imposed by:

- Database connection pools.
- Downstream rate limits.
- Memory.
- CPU.
- External service capacity.

I would measure actual behavior before and after enabling them rather than assuming a throughput improvement.

</details>

<details>
<summary><strong>Q16. What are the risks of using virtual threads with a database?</strong></summary>

**Sample answer:**

Virtual threads can allow far more concurrent requests to reach a limited database connection pool.

For example, if 10,000 virtual threads need a pool of 50 connections, many will wait. That may be acceptable within bounded limits, but it can also increase latency and memory use or overload the system.

I would:

- Size the connection pool based on database capacity.
- Set acquisition and request timeouts.
- Limit concurrency where necessary.
- Monitor connection wait time and pool utilization.
- Load-test downstream dependencies.
- Avoid using unlimited concurrency as a substitute for capacity planning.

Virtual threads change the cost of waiting threads; they do not increase database capacity.

</details>

<details>
<summary><strong>Q17. What is thread pinning, and why does it matter for virtual threads?</strong></summary>

**Sample answer:**

In Java 21, a virtual thread can be pinned to its carrier thread in some situations, including certain blocking operations while holding a `synchronized` monitor or executing native code.

If many virtual threads remain pinned while blocked, scalability may suffer.

I would use profiling and Java Flight Recorder to identify problematic pinning rather than replacing every synchronized block preemptively. The right fix depends on the actual code path and measured impact.

</details>

<details>
<summary><strong>Q18. How are checked and unchecked exceptions relevant to this migration?</strong></summary>

**Sample answer:**

Java distinguishes checked exceptions from unchecked exceptions. Python does not impose an equivalent compile-time checked-exception requirement.

When migrating, I would avoid mechanically wrapping every exception. Instead, I would define meaningful boundaries:

- Domain exceptions for business failures.
- Infrastructure exceptions for database or downstream failures.
- Centralized mapping to API errors.
- Logging at the layer that has enough context to act.

I would also account for Spring’s default transaction rollback behavior: unchecked exceptions generally trigger rollback by default, while checked exceptions do not unless configured.

</details>

<details>
<summary><strong>Q19. What are common null-related issues when moving from Python to Java?</strong></summary>

**Sample answer:**

Both languages can represent missing values, but differences appear in API and type handling.

I would distinguish:

- JSON field absent.
- JSON field present as `null`.
- Empty string.
- Empty collection.
- Database `NULL`.

These values may have different business meaning, especially for PATCH operations.

I would also avoid overusing `Optional` in entity fields or DTO properties. It is most commonly useful as a return type indicating that a value may not exist.

</details>

<details>
<summary><strong>Q20. How would you handle money in Java?</strong></summary>

**Sample answer:**

I would generally use `BigDecimal` with an explicit currency and rounding policy.

```java
BigDecimal amount = new BigDecimal("19.99");
```

I would avoid constructing a monetary value from a `double` because binary floating-point representation can introduce unexpected precision.

I would also verify:

- Database precision and scale.
- JSON serialization format.
- Rounding rules.
- Whether Python uses `Decimal`.
- Currency-specific behavior.
- Equality semantics: `BigDecimal.equals` considers scale, while `compareTo` compares numerical value.

</details>

# 3. Spring Dependency Injection and Bean Lifecycle

<details>
<summary><strong>Q21. What is dependency injection?</strong></summary>

**Sample answer:**

Dependency injection means an object receives its dependencies from an external container rather than constructing them itself.

For example:

```java
@Service
public class CustomerService {

    private final CustomerRepository customerRepository;

    public CustomerService(CustomerRepository customerRepository) {
        this.customerRepository = customerRepository;
    }
}
```

Spring creates and wires the objects.

This improves testability, makes dependencies explicit, and separates object construction from business behavior.

</details>

<details>
<summary><strong>Q22. Why do you prefer constructor injection?</strong></summary>

**Sample answer:**

Constructor injection:

- Makes required dependencies explicit.
- Supports immutable fields.
- Makes the object easier to instantiate in unit tests.
- Prevents partially initialized objects.
- Makes circular dependencies more visible.

Spring can use a single constructor without requiring `@Autowired`.

I would reserve setter injection for genuinely optional or replaceable dependencies.

</details>

<details>
<summary><strong>Q23. What is the difference between <code>@Component</code>, <code>@Service</code>, <code>@Repository</code>, and <code>@RestController</code>?</strong></summary>

**Sample answer:**

All are Spring stereotypes, but they communicate different roles:

- `@Component`: generic Spring-managed component.
- `@Service`: service-layer component, typically containing business logic.
- `@Repository`: persistence component; it can participate in Spring’s persistence exception translation.
- `@RestController`: web controller whose return values are generally written to the HTTP response body.

They are not substitutes for sound architecture. For example, annotating a class with `@Service` does not automatically make its business logic transactional.

</details>

<details>
<summary><strong>Q24. How does Spring discover beans?</strong></summary>

**Sample answer:**

Spring commonly discovers beans through component scanning. Classes annotated with stereotypes under the configured scan packages are registered as bean definitions.

Beans can also be created through:

- `@Bean` methods in configuration classes.
- Auto-configuration.
- Explicit imports.
- Programmatic registration.

A common issue is placing components outside the package tree scanned by the main application class.

</details>

<details>
<summary><strong>Q25. What is the Spring bean lifecycle?</strong></summary>

**Sample answer:**

A simplified lifecycle is:

1. Spring creates the bean instance.
2. Dependencies are injected.
3. Bean post-processors participate in initialization.
4. Initialization callbacks run, such as `@PostConstruct`.
5. The bean becomes available for use.
6. On container shutdown, destruction callbacks such as `@PreDestroy` run where applicable.

A senior engineer should also know that proxies can be created by bean post-processors, which affects features such as transactions, caching, and method security.

</details>

<details>
<summary><strong>Q26. What is the default Spring bean scope? Is it thread-safe?</strong></summary>

**Sample answer:**

The default scope is singleton: one bean instance per bean definition per application context.

Singleton does **not** automatically mean thread-safe. A singleton service can serve many concurrent requests.

I normally keep singleton services stateless. If mutable shared state is necessary, I use appropriate concurrency controls or move the state into a suitable external store.

</details>

<details>
<summary><strong>Q27. What is the difference between singleton and prototype scope?</strong></summary>

**Sample answer:**

- A singleton bean is created once per application context for that bean definition.
- A prototype bean is created each time it is requested from the container.

A common trap is injecting a prototype bean directly into a singleton: the prototype is typically resolved when the singleton is created, so the singleton keeps that instance.

If a fresh instance is required per use, I would consider an `ObjectProvider`, a factory, or another design that makes the lifecycle explicit.

</details>

<details>
<summary><strong>Q28. What happens when two beans implement the same interface?</strong></summary>

**Sample answer:**

Spring may be unable to decide which bean to inject.

Options include:

- `@Qualifier` to identify a specific bean.
- `@Primary` for a default implementation.
- Injecting a collection or map of implementations.
- Using conditional configuration or profiles.

For business-critical choices, I prefer explicit configuration over relying on bean names that may change during refactoring.

</details>

<details>
<summary><strong>Q29. How do you handle circular dependencies?</strong></summary>

**Sample answer:**

I treat a circular dependency as a design warning.

For example, if `CustomerService` depends on `OrderService` and `OrderService` depends on `CustomerService`, I would inspect whether:

- Responsibilities should be separated.
- Shared logic belongs in another component.
- One dependency should be an event or interface.
- The workflow should be orchestrated by a higher-level service.

I would not use lazy injection as the first solution merely to make the application start.

</details>

<details>
<summary><strong>Q30. How do Spring proxies affect application behavior?</strong></summary>

**Sample answer:**

Spring commonly applies cross-cutting behavior through proxies, including transactions, caching, and method security.

A call through the proxy can trigger the relevant interceptor. A call from one method to another method on the same object generally bypasses that proxy.

For example, if `createOrder()` directly calls `this.saveOrder()` and only `saveOrder()` is annotated with `@Transactional`, the expected transaction interception may not occur.

I usually solve this by moving the transactional operation to a separate bean or defining the transaction at the appropriate public service boundary.

</details>

# 4. Configuration and Build Tools

<details>
<summary><strong>Q31. How would you manage configuration in a Spring Boot application?</strong></summary>

**Sample answer:**

I would externalize environment-dependent configuration and group related properties using `@ConfigurationProperties`.

```java
@ConfigurationProperties(prefix = "payments")
@Validated
public record PaymentProperties(
        @NotNull URI baseUrl,
        @Min(1) int timeoutSeconds
) {}
```

I would keep defaults in application configuration where appropriate and inject environment-specific values through deployment configuration or a secret manager.

I would not store production credentials in source control.

</details>

<details>
<summary><strong>Q32. What are Spring profiles, and when should they be used?</strong></summary>

**Sample answer:**

Profiles allow conditional configuration for different environments or deployment modes.

Examples include `local`, `test`, and `production`.

I use profiles for meaningful environment differences, but I avoid creating excessive profiles or embedding business logic in profile-specific configuration. Important feature behavior is often better controlled through explicit configuration or a feature flag.

I also test the production configuration path; otherwise, the application can work locally and fail only after deployment.

</details>

<details>
<summary><strong>Q33. What are risks of configuration precedence?</strong></summary>

**Sample answer:**

Spring Boot supports multiple property sources, including configuration files, environment variables, command-line arguments, and others. Higher-precedence sources can override lower-precedence ones.

This can cause surprises when a value in a deployment environment overrides `application.yml`.

I would:

- Document important properties.
- Validate configuration at startup.
- Avoid ambiguous duplicate definitions.
- Inspect effective configuration safely.
- Restrict access to Actuator endpoints that reveal configuration details.

</details>

<details>
<summary><strong>Q34. How would you manage secrets?</strong></summary>

**Sample answer:**

I would use a dedicated secret-management mechanism appropriate to the platform, such as a cloud secret manager or orchestrator-managed secrets.

I would ensure:

- Least-privilege access.
- Rotation support.
- No secrets in source code or container images.
- No accidental logging.
- Clear behavior when a secret is unavailable or rotated.

Environment variables can be a delivery mechanism, but they are not automatically secure merely because they are environment variables.

</details>

<details>
<summary><strong>Q35. Maven versus Gradle: how would you choose?</strong></summary>

**Sample answer:**

Both are capable build tools.

Maven uses a convention-oriented lifecycle and XML configuration. Gradle offers a programmable build model and can be useful for complex builds.

I would prioritize:

- Existing organizational standards.
- Team experience.
- Build reproducibility.
- Dependency management.
- CI performance.
- Plugin and security support.

For a standard Spring Boot service, either is appropriate. The operational quality of the build matters more than personal preference.

</details>

<details>
<summary><strong>Q36. How do you manage dependency versions safely?</strong></summary>

**Sample answer:**

I would use the Spring Boot dependency management mechanism where possible and avoid overriding managed versions without a clear reason.

I would also:

- Generate and review dependency trees.
- Scan for vulnerabilities.
- Upgrade dependencies regularly.
- Use reproducible builds and controlled artifact repositories.
- Test compatibility after upgrades.
- Track transitive dependencies and license requirements.

</details>

# 5. REST API Design and Compatibility

<details>
<summary><strong>Q37. What are the key HTTP methods, and how do they differ?</strong></summary>

**Sample answer:**

- `GET`: retrieves a representation; it should be safe and idempotent.
- `POST`: commonly creates a resource or triggers an operation; not inherently idempotent.
- `PUT`: creates or replaces the target resource representation; its intended effect is idempotent.
- `PATCH`: partially updates a resource; it is not inherently idempotent.
- `DELETE`: removes a resource; its intended effect is idempotent.

Idempotency concerns the intended effect of repeated identical requests, not whether every response is identical. A repeated `DELETE` could return a different status while leaving the resource absent.

</details>

<details>
<summary><strong>Q38. When would you return 200, 201, and 204?</strong></summary>

**Sample answer:**

- `200 OK`: the operation succeeded and a response representation is returned.
- `201 Created`: a resource was created, often with a `Location` header identifying it.
- `204 No Content`: the operation succeeded and there is no response body.

During migration, I would preserve the existing API contract unless a deliberate versioned change is approved.

</details>

<details>
<summary><strong>Q39. What is the difference between 400 and 422?</strong></summary>

**Sample answer:**

Both can indicate a client request problem.

A common convention is:

- `400 Bad Request` for malformed syntax or requests that cannot be parsed.
- `422 Unprocessable Content` for syntactically valid content that fails semantic validation.

However, APIs differ. During migration I would preserve the documented or established behavior rather than changing status codes solely to match my preferred convention.

</details>

<details>
<summary><strong>Q40. What is the difference between 401 and 403?</strong></summary>

**Sample answer:**

- `401 Unauthorized` indicates the request lacks valid authentication credentials; the response should include an appropriate authentication challenge where applicable.
- `403 Forbidden` indicates the server understood the request but refuses it, commonly because the authenticated principal lacks permission.

I would also avoid exposing sensitive resource existence information where that conflicts with the security model.

</details>

<details>
<summary><strong>Q41. How would you design resource URLs?</strong></summary>

**Sample answer:**

I prefer stable, noun-oriented resource names:

```text
GET    /customers
POST   /customers
GET    /customers/{customerId}
PUT    /customers/{customerId}
DELETE /customers/{customerId}
```

Relationships can be expressed through nested resources when the ownership is clear:

```text
GET /customers/{customerId}/orders
```

For operations that do not map cleanly to resource replacement, an action endpoint can be acceptable if it is consistent and documented.

The main objective is clarity and a stable contract, not rigid adherence to a naming rule.

</details>

<details>
<summary><strong>Q42. How would you implement pagination?</strong></summary>

**Sample answer:**

I would choose between offset-based and cursor-based pagination based on the use case.

**Offset pagination:**

```text
GET /orders?page=2&size=50
```

It is simple but can become expensive for large offsets and can produce duplicates or gaps when data changes between requests.

**Cursor pagination:**

```text
GET /orders?cursor=...&limit=50
```

It can be more efficient and stable for large, changing datasets, but requires a deterministic ordering and a cursor design.

I would also define:

- Maximum page size.
- Default sort order.
- Stable tie-breaker, such as the primary key.
- Whether total counts are returned.
- Behavior when records are added or deleted between requests.

</details>

<details>
<summary><strong>Q43. What is the difference between offset and keyset pagination?</strong></summary>

**Sample answer:**

Offset pagination asks the database to skip a number of rows:

```sql
SELECT *
FROM orders
ORDER BY created_at, id
LIMIT 50 OFFSET 5000;
```

Keyset pagination requests rows after the last observed key:

```sql
SELECT *
FROM orders
WHERE (created_at, id) > (:last_created_at, :last_id)
ORDER BY created_at, id
LIMIT 50;
```

Keyset pagination can perform better for large datasets with a suitable index and is less sensitive to changes before the cursor. However, it does not naturally support jumping to an arbitrary page number.

</details>

<details>
<summary><strong>Q44. How do you make a POST request safe to retry?</strong></summary>

**Sample answer:**

For operations such as payments or order creation, I would support an idempotency key.

The server associates the key with the authenticated caller, operation, request fingerprint, and resulting state or response.

On retry:

- Same key and same request: return the stored result or current operation state.
- Same key and different request: reject it.
- Concurrent requests with the same key: use a database uniqueness constraint or equivalent concurrency control.

I would define key expiration, handling of in-progress requests, and which failures are stored. Merely keeping keys in an in-memory map is not sufficient for a distributed production system.

</details>

<details>
<summary><strong>Q45. What makes idempotency difficult when external services are involved?</strong></summary>

**Sample answer:**

Suppose the service charges a payment provider and then crashes before saving the result. On retry, we may not know whether the charge succeeded.

A local database transaction cannot atomically commit both the local database and an unrelated payment provider.

I would use the provider’s idempotency mechanism where available, persist operation state, and reconcile uncertain outcomes. For event-driven workflows, an outbox and idempotent consumers can help, but they do not magically create end-to-end exactly-once execution.

</details>

<details>
<summary><strong>Q46. How would you version an API?</strong></summary>

**Sample answer:**

Common approaches include:

- URL versioning: `/v1/customers`.
- Header-based versioning.
- Media-type versioning.

I would align with the existing platform standard and make the compatibility policy explicit.

Not every change requires a new version. Adding an optional response field may be compatible for tolerant consumers, but it can still break strict clients. Removing or renaming a field, changing its type, or changing its meaning is usually a breaking change.

</details>

<details>
<summary><strong>Q47. How would you handle API documentation during migration?</strong></summary>

**Sample answer:**

I would use an OpenAPI specification to document:

- Endpoints and methods.
- Request and response schemas.
- Authentication.
- Status codes and error formats.
- Pagination and filtering.
- Examples and compatibility rules.

I would validate the implementation against the specification in CI.

However, an OpenAPI file alone does not capture all runtime behavior, such as side effects, ordering guarantees, retry semantics, or undocumented consumer expectations. Those need additional tests and documentation.

</details>

<details>
<summary><strong>Q48. How would you design API error responses?</strong></summary>

**Sample answer:**

I prefer a consistent structure with a stable error code and a correlation identifier.

```json
{
  "code": "CUSTOMER_NOT_FOUND",
  "message": "Customer was not found",
  "traceId": "7c5f..."
}
```

For validation errors, the response can include field-level details.

I would avoid exposing:

- Stack traces.
- SQL queries.
- Internal hostnames.
- Secrets.
- Sensitive user information.

If the existing Python API has an established error format, I would preserve it unless a versioned change is agreed.

</details>

<details>
<summary><strong>Q49. How do caching and rate limiting affect migration?</strong></summary>

**Sample answer:**

They are part of observable behavior and operational protection.

For caching, I would review:

- `Cache-Control`, `ETag`, and conditional requests.
- Cache keys and invalidation.
- Whether responses contain user-specific data.
- Consistency expectations.

For rate limiting, I would review:

- Limits per user, token, tenant, or IP.
- Whether limits are enforced at the gateway or application.
- Distributed coordination.
- `429 Too Many Requests` behavior and `Retry-After`.
- Whether the migration unintentionally doubles traffic to downstream services.

</details>

<details>
<summary><strong>Q50. What is the difference between PUT and PATCH for missing fields?</strong></summary>

**Sample answer:**

A PUT is commonly modeled as replacing the target representation, while PATCH applies partial changes. The exact behavior must be documented.

For PATCH, it is important to distinguish:

- Field absent: leave unchanged.
- Field present with `null`: clear the value, if permitted.
- Field present with a value: update it.

A normal Java DTO with nullable fields may not preserve that distinction automatically. Depending on the contract, I might use JSON Patch, JSON Merge Patch, or a representation that tracks field presence explicitly.

</details>

# 6. Spring MVC, Validation, and Exception Handling

<details>
<summary><strong>Q51. What does <code>@RestController</code> do?</strong></summary>

**Sample answer:**

`@RestController` combines controller semantics with response-body behavior. Methods typically return objects that Spring serializes to JSON using an HTTP message converter.

```java
@RestController
@RequestMapping("/customers")
public class CustomerController {

    private final CustomerService service;

    public CustomerController(CustomerService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public CustomerResponse getCustomer(@PathVariable Long id) {
        return service.getCustomer(id);
    }
}
```

I keep controllers focused on HTTP concerns and put business logic in the service layer.

</details>

<details>
<summary><strong>Q52. What does <code>@Valid</code> do?</strong></summary>

**Sample answer:**

`@Valid` triggers Bean Validation for the annotated object when the relevant Spring validation support is configured.

```java
public record CreateCustomerRequest(
        @NotBlank String name,
        @Email @NotBlank String email
) {}
```

```java
@PostMapping
public ResponseEntity<CustomerResponse> create(
        @Valid @RequestBody CreateCustomerRequest request) {

    CustomerResponse response = service.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(response);
}
```

Validation annotations do not automatically enforce database uniqueness or all cross-record business rules. Those require service logic and database constraints.

</details>

<details>
<summary><strong>Q53. What is the difference between <code>@NotNull</code>, <code>@NotEmpty</code>, and <code>@NotBlank</code>?</strong></summary>

**Sample answer:**

- `@NotNull`: value must not be `null`.
- `@NotEmpty`: value must not be `null` or empty; applicable to supported types such as strings and collections.
- `@NotBlank`: a character sequence must not be `null` and must contain at least one non-whitespace character.

Choosing the wrong annotation can change API behavior during migration, especially when Python previously accepted blank strings.

</details>

<details>
<summary><strong>Q54. Why should validation exist at multiple layers?</strong></summary>

**Sample answer:**

Each layer protects a different boundary:

- **API validation:** checks request shape and basic field constraints.
- **Domain validation:** enforces business invariants.
- **Database constraints:** protect data integrity against concurrent requests and other writers.

For example, checking whether an email exists before inserting is useful for a friendly error, but it cannot prevent a race condition. A unique database constraint is still required.

</details>

<details>
<summary><strong>Q55. How do <code>@ControllerAdvice</code> and <code>@ExceptionHandler</code> work?</strong></summary>

**Sample answer:**

`@ControllerAdvice` allows centralized handling of exceptions across controllers. `@ExceptionHandler` maps specific exceptions to responses.

```java
@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(CustomerNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(
            CustomerNotFoundException exception) {

        ApiError error = new ApiError(
                "CUSTOMER_NOT_FOUND",
                "Customer was not found"
        );

        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
}
```

I would also handle validation, malformed JSON, authentication-related responses where appropriate, and unexpected exceptions without leaking internal details.

</details>

<details>
<summary><strong>Q56. Why might an exception not be handled by <code>@ControllerAdvice</code>?</strong></summary>

**Sample answer:**

An exception may occur outside the controller invocation path, such as in parts of the security filter chain, a servlet filter, or an asynchronous process.

For authentication and authorization failures, Spring Security often requires an appropriate `AuthenticationEntryPoint` or `AccessDeniedHandler`.

I would test the full HTTP path rather than assuming one exception handler covers every failure.

</details>

# 7. Spring Data JPA and Hibernate

<details>
<summary><strong>Q57. What is the difference between JPA and Hibernate?</strong></summary>

**Sample answer:**

JPA defines a Java persistence specification and API. Hibernate is a persistence provider that implements JPA and also offers additional features.

Spring Data JPA provides repository abstractions on top of JPA, reducing common repository boilerplate.

Understanding the abstraction does not remove the need to understand generated SQL, transactions, database indexes, and entity lifecycle.

</details>

<details>
<summary><strong>Q58. What are the JPA entity states?</strong></summary>

**Sample answer:**

The main states are:

- **Transient:** not managed and not yet persisted.
- **Managed:** associated with the current persistence context.
- **Detached:** previously managed but no longer associated with that context.
- **Removed:** marked for deletion.

Changes to a managed entity can be detected by dirty checking and synchronized to the database during flush.

</details>

<details>
<summary><strong>Q59. What is the persistence context?</strong></summary>

**Sample answer:**

The persistence context tracks managed entities and their state. It acts as a first-level cache for the associated entity manager.

Within the same persistence context, loading the same entity identity generally returns the same managed instance.

It is not a general-purpose distributed cache, and its behavior depends on transaction and entity-manager scope.

</details>

<details>
<summary><strong>Q60. What is the difference between <code>persist</code>, <code>merge</code>, and <code>save</code>?</strong></summary>

**Sample answer:**

At the JPA level:

- `persist` makes a new entity managed.
- `merge` copies state into a managed instance and returns that managed instance. The original object does not necessarily become managed.

Spring Data’s `save` selects persistence behavior based on whether it considers the entity new.

A common mistake is calling `merge` and then continuing to modify the original detached object instead of the returned managed instance.

</details>

<details>
<summary><strong>Q61. What is the difference between <code>flush</code> and <code>commit</code>?</strong></summary>

**Sample answer:**

`flush` synchronizes pending changes from the persistence context to the database. It does not necessarily commit the transaction.

`commit` completes the transaction, making changes durable according to the database’s transaction semantics.

A flush may occur before commit or before certain queries. Constraint violations can therefore surface during flush rather than at the point where the entity was modified.

</details>

<details>
<summary><strong>Q62. What is dirty checking?</strong></summary>

**Sample answer:**

Hibernate tracks managed entity state and detects changes. At flush, it generates SQL updates for relevant modifications.

```java
@Transactional
public void renameCustomer(Long id, String name) {
    Customer customer = repository.findById(id)
            .orElseThrow(CustomerNotFoundException::new);

    customer.setName(name);
}
```

An explicit `save` is not necessarily required for a managed entity in this transaction.

However, I still verify generated SQL and avoid loading large graphs unnecessarily.

</details>

<details>
<summary><strong>Q63. What is the N+1 query problem?</strong></summary>

**Sample answer:**

The N+1 problem occurs when one query loads a list of parent entities and additional queries are executed for related data for each parent.

For example:

- One query loads 100 orders.
- One additional query per order loads the customer.

That produces 101 queries.

Possible solutions include:

- Fetch joins.
- Entity graphs.
- DTO projections.
- Batch fetching.
- Query redesign.

I would measure the SQL and choose the approach based on the access pattern. Fetch-joining collections together with pagination requires special care because it can produce inefficient or incorrect pagination behavior.

</details>

<details>
<summary><strong>Q64. What is lazy loading, and what is <code>LazyInitializationException</code>?</strong></summary>

**Sample answer:**

Lazy loading defers retrieval of a relationship until it is accessed.

A `LazyInitializationException` can occur when code accesses an uninitialized association after the relevant persistence context is closed.

I would usually fix the data access design rather than globally making everything eager. Options include:

- Fetching required data inside the transaction.
- Using a DTO projection.
- Using an entity graph or fetch join.
- Mapping entities to response DTOs within the appropriate boundary.

</details>

<details>
<summary><strong>Q65. Should JPA entities be returned directly from controllers?</strong></summary>

**Sample answer:**

Usually I prefer not to return them directly.

Direct serialization can expose:

- Internal fields.
- Lazy-loading behavior.
- Bidirectional relationship recursion.
- Database-driven model changes.
- Sensitive attributes.

DTOs create a clear API boundary and allow the persistence model to evolve independently.

There can be exceptions for simple internal applications, but I would make that choice deliberately.

</details>

<details>
<summary><strong>Q66. What is the difference between optimistic and pessimistic locking?</strong></summary>

**Sample answer:**

**Optimistic locking** detects conflicting updates, commonly using a version column:

```java
@Version
private long version;
```

If two transactions update the same version, one fails and may need a retry.

**Pessimistic locking** acquires a database lock to restrict concurrent access, for example with `SELECT ... FOR UPDATE`.

I use optimistic locking when conflicts are relatively rare and pessimistic locking when the business operation requires stronger serialization and the lock duration can be controlled.

Both need careful timeout and retry handling.

</details>

<details>
<summary><strong>Q67. How would you avoid lost updates during migration when both Python and Java write to the same table?</strong></summary>

**Sample answer:**

First, I would try to establish a single write owner.

If both must write temporarily, I would verify that both implementations honor the same concurrency mechanism, such as:

- Version-based optimistic locking.
- Database locks.
- Atomic SQL updates.
- Unique or check constraints.

Adding `@Version` only to Java is not sufficient if Python updates rows without checking and incrementing the same version consistently.

I would test cross-language concurrent updates explicitly.

</details>

<details>
<summary><strong>Q68. What are JPA cascade types, and what risks do they introduce?</strong></summary>

**Sample answer:**

Cascade options propagate persistence operations from one entity to related entities. Examples include persist, merge, and remove.

They are useful when the parent truly owns the lifecycle of the child, but dangerous when applied indiscriminately.

For example, cascading remove from an order to a shared customer could delete data incorrectly. I define cascade behavior based on domain ownership and verify generated SQL.

</details>

<details>
<summary><strong>Q69. What is the difference between <code>orphanRemoval</code> and cascade remove?</strong></summary>

**Sample answer:**

`CascadeType.REMOVE` propagates a remove operation from a parent to related entities.

`orphanRemoval = true` removes an owned child when it is disassociated from the parent relationship, subject to the mapping and provider behavior.

I would use orphan removal only when the child’s lifecycle is genuinely owned by the parent.

</details>

<details>
<summary><strong>Q70. What are common JPA entity equality pitfalls?</strong></summary>

**Sample answer:**

Entity equality is difficult because:

- IDs may be generated only after persistence.
- Mutable fields can change.
- Hibernate proxies can affect class comparisons.
- Entities can move between persistence contexts.

Using mutable fields in `hashCode` can break collections. Using a generated ID carelessly can also create inconsistent behavior before and after persistence.

I choose an equality strategy deliberately, preferably based on a stable, unique business key when one genuinely exists, and test it with proxies and entity lifecycle transitions.

</details>

<details>
<summary><strong>Q71. How do you prevent SQL injection in Spring Data JPA?</strong></summary>

**Sample answer:**

I use parameterized queries and avoid concatenating untrusted input into SQL or JPQL.

For dynamic sorting or filtering, I validate requested fields against an allowlist. Parameterization protects values, but identifiers such as column names and sort directions often require separate validation.

</details>

# 8. Transactions and Consistency

<details>
<summary><strong>Q72. What does <code>@Transactional</code> do?</strong></summary>

**Sample answer:**

`@Transactional` defines a transaction boundary managed by Spring.

```java
@Transactional
public void transferFunds(Long fromId, Long toId, BigDecimal amount) {
    // Load accounts, validate, update balances.
}
```

If the transaction is active and the appropriate conditions are met, Spring commits on success or rolls back on failure.

The exact behavior depends on the transaction manager, propagation, isolation, exception type, and whether the method invocation passes through the transaction proxy.

</details>

<details>
<summary><strong>Q73. What is the default rollback behavior?</strong></summary>

**Sample answer:**

By default, Spring generally rolls back for unchecked exceptions and `Error`, but not for checked exceptions.

For a checked exception that should trigger rollback:

```java
@Transactional(rollbackFor = PaymentProcessingException.class)
public void processPayment() throws PaymentProcessingException {
    // ...
}
```

I would also be careful about catching exceptions inside the transactional method: if an exception is swallowed, Spring may see a successful return unless the transaction has been marked rollback-only.

</details>

<details>
<summary><strong>Q74. What is <code>Propagation.REQUIRED</code>?</strong></summary>

**Sample answer:**

`REQUIRED` is the default propagation.

- If a transaction already exists, the method participates in it.
- If no transaction exists, Spring starts one.

This is appropriate for most service operations where related database changes should commit or roll back together.

</details>

<details>
<summary><strong>Q75. What is <code>Propagation.REQUIRES_NEW</code>?</strong></summary>

**Sample answer:**

`REQUIRES_NEW` suspends an existing transaction and starts an independent transaction.

It can be useful for operations that must commit independently, such as certain audit records. However, that independence can also be surprising: the inner transaction may commit even if the outer transaction later rolls back.

It can also increase connection-pool pressure because the outer transaction may retain its resources while the inner transaction needs another connection.

</details>

<details>
<summary><strong>Q76. What is <code>Propagation.NESTED</code>?</strong></summary>

**Sample answer:**

`NESTED` typically uses a savepoint within an existing transaction when supported by the transaction manager and underlying resource.

It differs from `REQUIRES_NEW`:

- A nested transaction is generally part of the outer transaction.
- An independent `REQUIRES_NEW` transaction can commit separately.

Support and behavior vary by transaction manager, so I would verify the actual configuration rather than assuming all JPA transaction setups support nested behavior in the same way.

</details>

<details>
<summary><strong>Q77. What are transaction isolation levels?</strong></summary>

**Sample answer:**

Isolation levels control how concurrent transactions observe one another.

Common levels include:

- Read uncommitted.
- Read committed.
- Repeatable read.
- Serializable.

The exact anomalies and implementation details vary by database. Higher isolation can reduce certain anomalies but may increase blocking, serialization failures, or retry requirements.

I choose isolation based on the invariant being protected and verify the behavior against the actual database engine.

</details>

<details>
<summary><strong>Q78. Why is “check then insert” unsafe for uniqueness?</strong></summary>

**Sample answer:**

Two concurrent transactions can both check that an email is absent and then both attempt to insert it.

The correct protection is a unique database constraint. The application can perform a preliminary check for user experience, but it must still handle a constraint violation.

```sql
ALTER TABLE customer
ADD CONSTRAINT uq_customer_email UNIQUE (email);
```

The precise definition may need to account for case sensitivity, normalization, tenant scope, and existing duplicates.

</details>

<details>
<summary><strong>Q79. Why is calling an external API inside a database transaction risky?</strong></summary>

**Sample answer:**

A slow network call can keep database locks and connections open for a long time. It also does not make the external operation atomic with the database transaction.

For example, a payment can succeed while the database transaction later rolls back.

I would consider:

- Keeping transactions short.
- Persisting an operation state.
- Using an outbox for asynchronous work.
- Using an external idempotency key.
- Adding reconciliation and compensating actions where needed.

The right design depends on whether the business flow requires synchronous confirmation.

</details>

<details>
<summary><strong>Q80. What is the transactional outbox pattern?</strong></summary>

**Sample answer:**

The application writes both the business change and an event record to the same database transaction.

```text
Database transaction:
  1. Update order
  2. Insert outbox event
  3. Commit
```

A separate publisher reads the outbox and sends events to a message broker.

This avoids the gap where the database commit succeeds but the application crashes before publishing the event.

The publisher can still send duplicates, so consumers should be idempotent. Ordering, retry, cleanup, and monitoring also need explicit design.

</details>

<details>
<summary><strong>Q81. Are Spring transactions automatically propagated to another thread?</strong></summary>

**Sample answer:**

Not in the usual thread-bound transaction model.

If a transactional method starts an asynchronous task, the new thread does not automatically participate in the caller’s transaction.

I would define a separate transaction boundary for the asynchronous operation and avoid assuming uncommitted state is available to it. For reliable post-commit processing, I would consider an outbox or another durable mechanism.

</details>

# 9. Spring Security, Authentication, and Authorization

<details>
<summary><strong>Q82. What is the difference between authentication and authorization?</strong></summary>

**Sample answer:**

Authentication establishes who the caller is.

Authorization determines whether that caller can perform a particular action on a particular resource.

For example:

- Authentication: validate a JWT and identify the user.
- Authorization: verify that the user can access customer `123`.

A valid token alone does not prove that the user may access every resource.

</details>

<details>
<summary><strong>Q83. How would you secure a Spring Boot API using JWT?</strong></summary>

**Sample answer:**

For a typical resource server, I would use Spring Security’s OAuth 2.0 resource server support rather than writing token validation from scratch.

I would configure validation for:

- Signature and trusted keys.
- Allowed algorithms.
- Expiration and other relevant time claims.
- Issuer.
- Audience, when required by the system’s security model.
- Required scopes or authorities.

I would also define how key rotation, clock skew, token revocation, and authorization failures are handled.

</details>

<details>
<summary><strong>Q84. What is a common JWT security mistake?</strong></summary>

**Sample answer:**

A common mistake is decoding a JWT and trusting its claims without validating the signature and relevant claims.

Other mistakes include:

- Accepting unexpected algorithms.
- Not validating the issuer or intended audience.
- Logging tokens.
- Assuming a token can never be revoked.
- Using a long-lived token without considering compromise.
- Treating a role claim as sufficient for object-level authorization.

</details>

<details>
<summary><strong>Q85. What is the difference between OAuth 2.0 and OpenID Connect?</strong></summary>

**Sample answer:**

OAuth 2.0 is an authorization framework that allows a client to obtain limited access to a resource.

OpenID Connect builds on OAuth 2.0 to provide an identity layer and standard identity claims.

In an API migration, I would identify whether the existing system validates access tokens, ID tokens, session cookies, API keys, or a combination. I would not interchange access and ID tokens simply because both may be JWTs.

</details>

<details>
<summary><strong>Q86. How would you prevent insecure direct object references?</strong></summary>

**Sample answer:**

I would enforce object-level authorization for every resource access.

For example, for:

```text
GET /orders/{orderId}
```

I would not only check that the user has an `ORDER_READ` role. I would also verify that the order belongs to the user’s tenant or that the caller has a specific cross-tenant permission.

Where appropriate, I would include tenant restrictions in the database query itself, then test attempts to access another tenant’s data.

</details>

<details>
<summary><strong>Q87. How do you migrate security behavior without disrupting clients?</strong></summary>

**Sample answer:**

I would inventory:

- Token issuers and accepted algorithms.
- Authentication headers and cookies.
- Scopes, roles, and permission mapping.
- Service-to-service credentials.
- Token expiration and clock skew.
- Existing 401 and 403 behavior.
- Public and protected endpoints.
- Tenant and object-level access rules.

Then I would test the same tokens and authorization scenarios against both implementations.

I would not preserve insecure behavior silently. If a security flaw must be fixed, I would coordinate the change, assess client impact, and document any compatibility exception.

</details>

<details>
<summary><strong>Q88. What is CSRF, and does a stateless API need CSRF protection?</strong></summary>

**Sample answer:**

CSRF attacks exploit a browser automatically sending credentials, commonly cookies, with a cross-site request.

A stateless API using bearer tokens explicitly supplied in an `Authorization` header has a different CSRF risk profile from an application authenticated by browser cookies.

I would not disable CSRF based only on the label “REST API.” I would examine how credentials are stored and sent, whether browsers are clients, and whether cookies authenticate requests.

</details>

# 10. Python Language and Frameworks

<details>
<summary><strong>Q89. What Python language features are important to understand during migration?</strong></summary>

**Sample answer:**

I would look for:

- Dynamic typing and duck typing.
- Mutable default arguments.
- Generators and iterators.
- Decorators.
- Context managers.
- Exception handling.
- `None` handling.
- Dictionary and list behavior.
- Async functions and event-loop behavior.
- Decimal and datetime semantics.

These features often encode business or operational behavior that can be lost in a line-by-line translation.

</details>

<details>
<summary><strong>Q90. What is the mutable default argument problem?</strong></summary>

**Sample answer:**

Python evaluates default argument values when the function is defined, not on every call.

```python
def add_item(item, items=[]):
    items.append(item)
    return items
```

The same list can be reused across calls.

A safer pattern is:

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

During migration, I would determine whether the old behavior is accidental and whether any callers depend on it before changing it.

</details>

<details>
<summary><strong>Q91. What is a Python generator?</strong></summary>

**Sample answer:**

A generator produces values lazily, typically using `yield`.

```python
def active_customers(customers):
    for customer in customers:
        if customer.active:
            yield customer
```

Generators can reduce memory use and support streaming, but they are stateful and generally consumed progressively.

When translating to Java, I would consider an `Iterator`, stream, database cursor, or paginated processing rather than collecting everything into memory. I would also make resource ownership and closure explicit.

</details>

<details>
<summary><strong>Q92. What is a decorator?</strong></summary>

**Sample answer:**

A decorator wraps or modifies a function or class.

Common uses include:

- Authentication.
- Logging.
- Caching.
- Retries.
- Transaction management.
- Route registration.

When migrating a decorated Python endpoint, I would inspect the decorator chain and its order. Important behavior may not be visible in the endpoint body.

In Java, equivalent behavior may be implemented through Spring Security, filters, interceptors, aspects, or explicit service logic.

</details>

<details>
<summary><strong>Q93. What is a context manager?</strong></summary>

**Sample answer:**

A context manager controls setup and cleanup around a block, commonly using `with`.

```python
with open("input.txt") as file:
    content = file.read()
```

It ensures cleanup when the block exits, including on exceptions.

The closest common Java construct is try-with-resources:

```java
try (BufferedReader reader = Files.newBufferedReader(path)) {
    return reader.readLine();
}
```

During migration I would also inspect context managers used for transactions, locks, and tracing because their semantics may not map directly to resource closure.

</details>

<details>
<summary><strong>Q94. What is the Python GIL, and why does it matter?</strong></summary>

**Sample answer:**

In traditional CPython builds, the Global Interpreter Lock limits simultaneous execution of Python bytecode by multiple threads within a process.

Threads can still be useful for I/O-bound work because they may release the GIL while waiting. CPU-bound Python workloads often use processes or native extensions.

The Python ecosystem also has free-threaded builds in newer versions, so I would not treat the GIL as a universal property of all Python runtimes and configurations.

When comparing Python and Java, I would benchmark the real workload rather than assuming Java will always be faster.

</details>

<details>
<summary><strong>Q95. Compare Flask, FastAPI, and Django.</strong></summary>

**Sample answer:**

- **Flask:** lightweight and flexible; useful when the team wants to choose its own components.
- **FastAPI:** commonly used for typed API development, validation, OpenAPI generation, and asynchronous endpoints.
- **Django:** a more integrated framework with an ORM, admin interface, authentication components, and many built-in conventions.

The right choice depends on the application and team. During migration, I would pay attention to framework-provided behavior that may not be obvious in business code, such as validation, routing, serialization, authentication, and transaction handling.

</details>

<details>
<summary><strong>Q96. How does FastAPI validation differ from a typical Spring Boot approach?</strong></summary>

**Sample answer:**

FastAPI commonly uses Python type annotations and Pydantic models for request parsing, validation, and serialization.

Spring Boot typically uses Jackson for JSON binding and Bean Validation annotations for constraints.

The two stacks can differ in:

- Type coercion.
- Error response structure.
- Default values.
- Unknown fields.
- Date and decimal parsing.
- Nullability.
- Validation order.

I would test these behaviors rather than assuming equivalent-looking model definitions produce equivalent API behavior.

</details>

<details>
<summary><strong>Q97. What are differences between Python and Java JSON serialization that can break clients?</strong></summary>

**Sample answer:**

Potential differences include:

- `null` versus omitted fields.
- Decimal values serialized as numbers versus strings.
- Date and timezone formats.
- Enum names and values.
- Property naming conventions.
- Large integer handling.
- Unknown input field behavior.
- Boolean or numeric string coercion.
- Floating-point values such as `NaN`, which are not valid standard JSON.

I would create contract tests for representative and boundary values.

</details>

<details>
<summary><strong>Q98. What is SQLAlchemy’s session, and how does it compare to JPA’s persistence context?</strong></summary>

**Sample answer:**

A SQLAlchemy session manages persistence operations and tracks object state. JPA’s entity manager and persistence context provide comparable concepts such as managed entities and unit-of-work behavior.

However, lifecycle, flush, expiration, transaction, and lazy-loading details differ. I would not assume identical behavior simply because both are ORMs.

I would inspect when the Python application commits, rolls back, flushes, and closes sessions, then design explicit transaction boundaries in Java.

</details>

<details>
<summary><strong>Q99. How do Python packaging and environments affect migration?</strong></summary>

**Sample answer:**

I would inspect:

- Dependency files and lock files.
- Python version.
- `pip`, virtual environment, or Poetry configuration.
- Native dependencies.
- Build and runtime images.
- Configuration injected at deployment.
- Separate worker dependencies.

This helps identify hidden functionality and operational dependencies. For example, a Python package may perform date parsing, encryption, or external API signing that needs an equivalent Java implementation.

</details>

<details>
<summary><strong>Q100. How do pytest fixtures and mocking compare with Java testing tools?</strong></summary>

**Sample answer:**

Pytest fixtures provide reusable setup and teardown with configurable scopes. Java tests commonly use JUnit lifecycle methods, extensions, test configuration, and tools such as Testcontainers.

Python mocking can patch objects at runtime. Mockito creates mocks or spies for Java tests.

The important migration task is not translating test syntax. It is preserving the scenarios and assertions, especially edge cases, failure handling, and integration behavior.

</details>

# 11. Async Programming and Background Jobs

<details>
<summary><strong>Q101. What is the difference between Python <code>asyncio</code> and Java virtual threads?</strong></summary>

**Sample answer:**

Python `asyncio` generally uses cooperative asynchronous execution: an async task yields control at `await` points.

Java virtual threads allow a straightforward blocking programming model while the JVM schedules many lightweight threads.

They are different concurrency models. In both cases:

- Blocking or slow downstream dependencies still matter.
- Concurrency must be bounded where appropriate.
- Shared state requires careful handling.
- Timeouts and cancellation need explicit design.

I would compare operational behavior, not assume a direct one-to-one translation.

</details>

<details>
<summary><strong>Q102. What happens if a FastAPI async endpoint performs blocking I/O?</strong></summary>

**Sample answer:**

Blocking I/O inside an async function can block the event-loop thread and delay other tasks.

The correct solution depends on the library and framework behavior. Options include using an asynchronous client or deliberately offloading blocking work to an appropriate thread pool.

During migration, I would identify whether the existing service is genuinely asynchronous or merely uses `async` syntax around blocking operations.

</details>

<details>
<summary><strong>Q103. How would you migrate Celery or RQ background jobs?</strong></summary>

**Sample answer:**

I would inventory:

- Producers and consumers.
- Queue names and message formats.
- Retry policies and backoff.
- Scheduling.
- Concurrency.
- Task time limits.
- Dead-letter handling.
- Idempotency.
- Visibility or acknowledgment behavior.
- Monitoring and operational recovery.

Then I would decide whether Java should consume the existing queue directly, whether a compatible worker protocol exists, or whether a new messaging integration is needed.

I would avoid replacing a durable queue with `@Async` alone. An in-process async task can be lost when the application crashes or restarts.

</details>

<details>
<summary><strong>Q104. How do you prevent a scheduled job from running twice during migration?</strong></summary>

**Sample answer:**

The safest approach is to establish a single owner and coordinate cutover.

Depending on the environment, I might use:

- Scheduler-level coordination.
- A distributed lease with a clear expiration policy.
- Database locking.
- An external workflow scheduler.
- Idempotent job processing.

I would also plan for the old worker stopping late or the new worker starting early. A distributed lock alone is not a substitute for idempotency because pauses, lease expiry, and network partitions can still create overlapping execution.

</details>

<details>
<summary><strong>Q105. How do you design an idempotent message consumer?</strong></summary>

**Sample answer:**

I would give each event a stable identifier and record processed events or enforce a unique business constraint.

A common approach is:

1. Begin a database transaction.
2. Insert the event ID into a processed-events table with a unique constraint.
3. Apply the business update.
4. Commit.
5. Acknowledge the message.

If the same event is delivered again, the unique constraint allows the consumer to recognize it.

The exact design depends on the broker’s acknowledgment behavior and whether external side effects are involved.

</details>

<details>
<summary><strong>Q106. What is the difference between at-most-once, at-least-once, and exactly-once processing?</strong></summary>

**Sample answer:**

- **At-most-once:** messages may be lost but should not be processed more than once.
- **At-least-once:** messages are retried until acknowledged, so duplicates can occur.
- **Exactly-once:** a precisely defined effect occurs once within a specified scope.

“Exactly once” claims require careful examination of boundaries. A broker may offer transactional guarantees within its ecosystem, but that does not automatically make a database update and an external payment exactly once end to end.

I usually design for at-least-once delivery with idempotent processing and reconciliation.

</details>

# 12. Schema Design, SQL, and Data Migration

<details>
<summary><strong>Q107. What schema information would you inspect before migration?</strong></summary>

**Sample answer:**

I would inventory:

- Tables, columns, types, defaults, and nullability.
- Primary and foreign keys.
- Unique and check constraints.
- Indexes and query plans.
- Triggers and stored procedures.
- Sequences and identity generation.
- Views and materialized views.
- Collations and case sensitivity.
- Timezone and timestamp behavior.
- Data retention and archival policies.
- Existing data quality issues.

I would compare actual production schema and data with ORM models because they may have drifted.

</details>

<details>
<summary><strong>Q108. What are the risks of allowing Hibernate to automatically update production schema?</strong></summary>

**Sample answer:**

Automatic schema updates can make uncontrolled changes, miss complex migrations, or behave differently across environments.

For production, I prefer explicit, versioned database migrations using a tool such as Flyway or Liquibase, reviewed and tested in CI/CD.

Hibernate schema validation can still be useful to detect mismatches, but it does not replace a deliberate migration plan.

</details>

<details>
<summary><strong>Q109. What is the expand-and-contract migration pattern?</strong></summary>

**Sample answer:**

Expand-and-contract changes a schema in backward-compatible stages.

For example, when renaming a column:

1. **Expand:** add the new column while retaining the old one.
2. Deploy code that can work with both versions.
3. Backfill existing data.
4. Switch reads and writes according to a tested plan.
5. Verify that no old code depends on the old column.
6. **Contract:** remove the old column in a later deployment.

The exact write and synchronization strategy must be explicit. A simple dual-write approach can introduce inconsistencies if the writes are not atomic.

</details>

<details>
<summary><strong>Q110. How would you migrate data between two databases with minimal downtime?</strong></summary>

**Sample answer:**

A typical approach is:

1. Define a consistent snapshot point.
2. Copy historical data.
3. Capture ongoing changes using CDC or another reliable mechanism.
4. Apply changes to the target in a controlled order.
5. Reconcile counts and business invariants.
6. Pause or redirect writes at cutover.
7. Ensure the target has caught up.
8. Switch read and write ownership.
9. Monitor and retain a rollback plan.

The detailed design must include deletes, schema changes, duplicate events, ordering, and failure recovery.

</details>

<details>
<summary><strong>Q111. What is CDC?</strong></summary>

**Sample answer:**

Change data capture records database changes and makes them available to downstream systems.

A log-based CDC system can capture inserts, updates, and deletes from the database transaction log.

Important considerations include:

- Snapshot consistency.
- Ordering guarantees.
- Schema evolution.
- Duplicate delivery.
- Deletes and tombstones.
- Consumer lag.
- Retention.
- Transaction boundaries.
- Replay and recovery.

CDC is a transport mechanism, not proof that the target database is correct. Reconciliation is still needed.

</details>

<details>
<summary><strong>Q112. How do you validate that a data migration is correct?</strong></summary>

**Sample answer:**

I would use multiple levels of validation:

- Row counts by table and partition.
- Primary-key coverage.
- Null and uniqueness checks.
- Referential integrity.
- Aggregates such as sums by date or tenant.
- Checksums or sampled row comparisons.
- Business invariants.
- Application-level read comparisons.
- CDC lag and failed-event monitoring.

Counts alone are insufficient: two tables can have equal counts but contain different data.

</details>

<details>
<summary><strong>Q113. Why is rollback difficult after database cutover?</strong></summary>

**Sample answer:**

Once Java writes new data to the target, switching traffic back to Python may lose or ignore those writes unless the old system can receive them.

A real rollback plan must answer:

- Can changes be replicated back?
- Can the old version read the new schema and data?
- Have irreversible transformations occurred?
- Are external side effects reversible?
- Is there a point after which rollback becomes a forward fix?

I would rehearse rollback with representative writes, not just document “route traffic back.”

</details>

<details>
<summary><strong>Q114. What SQL topics should a senior engineer understand for this migration?</strong></summary>

**Sample answer:**

At minimum:

- Joins and their effect on row counts.
- Index selection and query plans.
- Transactions and isolation.
- Constraints.
- Aggregations and window functions.
- Locking and deadlocks.
- Pagination strategies.
- Batch operations.
- Data types and precision.
- Partitioning where relevant.

I would also compare SQL generated by SQLAlchemy and Hibernate for critical queries rather than assuming ORM-level code produces equivalent database behavior.

</details>

<details>
<summary><strong>Q115. How do indexes improve performance, and what are their costs?</strong></summary>

**Sample answer:**

Indexes can reduce the amount of data scanned for queries and can support sorting or uniqueness.

Costs include:

- Additional storage.
- Slower inserts, updates, and deletes.
- Maintenance overhead.
- Potentially misleading planner choices.

I would use query plans and production-like data to decide. For composite indexes, column order matters and should match the query’s filtering and ordering patterns.

</details>

<details>
<summary><strong>Q116. What is a deadlock, and how do you handle one?</strong></summary>

**Sample answer:**

A deadlock occurs when transactions wait on one another in a cycle.

For example:

- Transaction A locks row 1 and waits for row 2.
- Transaction B locks row 2 and waits for row 1.

The database typically aborts one transaction.

I would reduce deadlocks by:

- Acquiring locks in a consistent order.
- Keeping transactions short.
- Using suitable indexes.
- Avoiding unnecessary locks.
- Retrying safe operations with bounded backoff.

Retries must account for idempotency and external side effects.

</details>

<details>
<summary><strong>Q117. How would you migrate timestamps and timezones safely?</strong></summary>

**Sample answer:**

I would identify:

- Whether each field represents an instant, local date-time, date, or duration.
- The database column type and driver behavior.
- Whether Python uses naive or timezone-aware datetime values.
- Existing serialization formats.
- Daylight-saving behavior.
- Precision differences.

For an actual moment in time, I generally prefer an explicit instant-based representation and a documented API format. I would not convert a local business date into an instant without understanding its meaning.

</details>

# 13. Testing Strategy

<details>
<summary><strong>Q118. What testing strategy would you use for the migration?</strong></summary>

**Sample answer:**

I would use several complementary layers:

1. **Unit tests:** domain logic and edge cases.
2. **Controller tests:** HTTP binding, validation, status codes, and errors.
3. **Repository integration tests:** actual SQL and database behavior.
4. **Contract tests:** client-visible behavior.
5. **Differential tests:** compare Python and Java outputs.
6. **End-to-end tests:** critical business flows.
7. **Performance tests:** throughput, latency, and resource utilization.
8. **Security tests:** authentication, authorization, and tenant isolation.
9. **Migration tests:** data reconciliation and rollback.

I would not rely only on mocked unit tests for ORM, transaction, or database behavior.

</details>

<details>
<summary><strong>Q119. What does <code>@SpringBootTest</code> do?</strong></summary>

**Sample answer:**

`@SpringBootTest` loads a Spring application context for an integration-style test.

It is useful for testing interactions between components and configuration, but it is slower than isolated unit tests.

I would use it selectively for important wiring and integration scenarios, and use narrower tests where possible.

A test that loads the full context but mocks every external dependency still does not prove the real database or broker integration works.

</details>

<details>
<summary><strong>Q120. What is MockMvc?</strong></summary>

**Sample answer:**

MockMvc tests Spring MVC request handling without requiring a real network server.

It can verify:

- Routing.
- Request binding.
- Validation.
- Response status.
- Headers.
- JSON body.
- Controller exception handling.

It is useful for controller tests, but it does not fully replace tests through a deployed server, gateway, or real network stack.

</details>

<details>
<summary><strong>Q121. When should you use Mockito?</strong></summary>

**Sample answer:**

Mockito is useful for isolating a unit and controlling the behavior of its collaborators.

For example, a service test can mock a repository to verify a business decision.

However, excessive mocking can test implementation details rather than behavior. I avoid mocking the database when the purpose of the test is to verify transaction semantics, SQL constraints, JPA mappings, or query performance.

</details>

<details>
<summary><strong>Q122. Why use Testcontainers?</strong></summary>

**Sample answer:**

Testcontainers can start real dependencies such as a database in containers for integration tests.

This helps detect issues that an in-memory database or mocks may miss:

- Database-specific SQL.
- Constraints.
- Migrations.
- Locking behavior.
- Data types.
- Query syntax.

I would still ensure test configuration resembles production and recognize that a single local container does not reproduce all production load and distributed failure scenarios.

</details>

<details>
<summary><strong>Q123. What is differential testing?</strong></summary>

**Sample answer:**

Differential testing sends equivalent inputs to the Python and Java implementations and compares their outputs and, where safe, side effects.

I would normalize expected nondeterministic values such as generated IDs or timestamps, but only when the difference is genuinely irrelevant to the contract.

For write operations, I would use isolated environments or controlled data sets to prevent duplicate production side effects.

Differences should be classified as:

- Expected and approved.
- A bug in Java.
- A pre-existing Python bug.
- A test or environment mismatch.

</details>

<details>
<summary><strong>Q124. How would you test transaction rollback?</strong></summary>

**Sample answer:**

I would use an integration test with the real transaction manager and database.

The test would:

1. Trigger an operation that writes data.
2. Force a failure after the write.
3. Verify the expected data was rolled back.
4. Test checked and unchecked exceptions if relevant.
5. Verify propagation behavior for nested service calls.

I would avoid accidentally hiding the behavior behind a test-level transaction that changes when commits occur.

</details>

<details>
<summary><strong>Q125. What performance tests would you run?</strong></summary>

**Sample answer:**

I would test:

- Baseline throughput and latency.
- Peak and burst traffic.
- Long-running soak behavior.
- Database connection pool saturation.
- Downstream dependency slowness.
- Timeouts and retry storms.
- Startup and warm-up behavior.
- Memory and garbage collection.
- Failure and recovery.

I would compare similar workloads and infrastructure. Averages are not enough; I would also inspect percentiles, error rates, and saturation.

</details>

# 14. Deployment, Monitoring, and Operations

<details>
<summary><strong>Q126. Compare Gunicorn and Uvicorn with a Java deployment.</strong></summary>

**Sample answer:**

Gunicorn is commonly used as a Python process manager and WSGI server, while Uvicorn is an ASGI server commonly used for async-capable Python applications. Deployment configurations can combine process management and worker models.

A Spring Boot application commonly runs as a JVM process with an embedded server, although deployment choices vary.

When migrating, I would compare:

- Process and worker concurrency.
- Startup and shutdown behavior.
- Memory limits.
- Request timeouts.
- Graceful shutdown.
- Health checks.
- Connection pools.
- Container resource settings.

</details>

<details>
<summary><strong>Q127. How would you build a production Docker image for Spring Boot?</strong></summary>

**Sample answer:**

I would use a reproducible build, ideally separating build and runtime stages.

I would also:

- Use a supported and regularly patched base image.
- Run as a non-root user where feasible.
- Avoid embedding secrets.
- Set resource limits and observe JVM behavior in containers.
- Include only required runtime artifacts.
- Enable graceful shutdown.
- Scan the image and dependencies.
- Configure health probes appropriately.

I would test startup, termination, and memory behavior under the actual orchestrator.

</details>

<details>
<summary><strong>Q128. What is Spring Boot Actuator?</strong></summary>

**Sample answer:**

Actuator exposes operational information such as health and metrics through configurable endpoints.

Useful capabilities include:

- Health checks.
- Application metrics.
- Environment and configuration inspection, subject to restrictions.
- Integration with monitoring systems.

I would expose only required endpoints and secure them. An unrestricted management interface can reveal sensitive operational information.

</details>

<details>
<summary><strong>Q129. What is the difference between liveness and readiness?</strong></summary>

**Sample answer:**

- **Liveness:** should the process be restarted because it cannot recover?
- **Readiness:** should the instance receive traffic now?

I would be cautious about making liveness depend on a transient downstream outage: restarting every application instance may worsen the incident.

Readiness checks should reflect whether the instance can serve its intended traffic, without creating unnecessary dependency cascades.

</details>

<details>
<summary><strong>Q130. What metrics would you monitor during migration?</strong></summary>

**Sample answer:**

I would monitor both technical and business signals:

**Technical:**

- Request rate.
- Error rate.
- Latency percentiles.
- CPU, memory, and garbage collection.
- Thread and virtual-thread behavior where applicable.
- Database pool utilization and wait time.
- Query latency.
- Queue lag and retries.
- Downstream failures and timeouts.

**Business:**

- Successful orders or payments.
- Failed validations.
- Duplicate operations.
- Reconciliation mismatches.
- Customer-specific error rates.

A service can have healthy CPU and still be failing a critical business workflow.

</details>

<details>
<summary><strong>Q131. How would you implement logging?</strong></summary>

**Sample answer:**

I prefer structured logs containing useful context such as:

- Timestamp.
- Severity.
- Service and environment.
- Trace or correlation ID.
- Request or operation identifier.
- Error code.
- Safe business identifiers where appropriate.

I would avoid logging tokens, passwords, payment details, and unnecessary personal data.

I would also define log levels and avoid logging the same exception repeatedly at every layer.

</details>

<details>
<summary><strong>Q132. How would you handle timeouts, retries, and circuit breakers?</strong></summary>

**Sample answer:**

I would configure explicit timeouts for downstream calls and ensure they fit within the overall request deadline.

Retries should be:

- Limited.
- Applied only to appropriate transient failures.
- Combined with backoff and jitter.
- Safe with respect to idempotency.
- Observed through metrics.

A circuit breaker can reduce pressure on a failing dependency, but it is not a substitute for fixing capacity or making operations safe to retry.

I would also check for retries at multiple layers, which can multiply the number of downstream calls.

</details>

# 15. Senior-Level Scenario Questions

<details>
<summary><strong>Q133. The Java API returns the same JSON as Python, but clients still fail. What would you investigate?</strong></summary>

**Sample answer:**

I would compare the full HTTP interaction:

- Status codes and headers.
- Content type and charset.
- Field absence versus `null`.
- Number, decimal, and date formats.
- List ordering.
- Pagination defaults.
- Authentication behavior.
- Redirects.
- Compression.
- Error responses.
- Timeouts.
- Caching headers.
- Side effects.

I would reproduce the issue using an actual client and inspect both raw responses and application logs.

</details>

<details>
<summary><strong>Q134. Java performs well in local tests but becomes slow in production. How would you investigate?</strong></summary>

**Sample answer:**

I would start with request latency breakdown and saturation metrics:

1. Is time spent in the application, database, or downstream calls?
2. Is the database connection pool saturated?
3. Are there N+1 queries or changed query plans?
4. Are thread pools or virtual-thread workloads creating excessive downstream concurrency?
5. Are retries amplifying load?
6. Is garbage collection or memory pressure significant?
7. Are production data volume and indexes different from test environments?
8. Are container CPU limits or network conditions affecting behavior?

I would use traces, metrics, query plans, and profiling before changing pool sizes or JVM settings.

</details>

<details>
<summary><strong>Q135. Both Python and Java are processing the same queue messages. What can go wrong?</strong></summary>

**Sample answer:**

Potential issues include:

- Duplicate processing.
- Different message deserialization behavior.
- Different retry and acknowledgment semantics.
- Out-of-order updates.
- Incompatible business rules.
- One worker writing fields the other does not understand.

I would define consumer ownership, compatibility, and cutover sequencing. If both must run, I would use idempotent processing and verify that they can safely handle the same message schema and concurrency model.

</details>

<details>
<summary><strong>Q136. A migration introduces duplicate orders after client retries. How would you fix it?</strong></summary>

**Sample answer:**

First, I would contain the issue and identify affected orders.

Then I would investigate:

- Whether clients retry after timeouts.
- Whether the server commits before the response is lost.
- Whether retries occur at the gateway, client, or service.
- Whether a stable idempotency key exists.
- Whether database constraints protect the business operation.

The durable fix would usually involve an idempotency key with atomic persistence, plus reconciliation and operational handling for already-created duplicates.

</details>

<details>
<summary><strong>Q137. You find that the Python application contains a bug that clients depend on. What do you do?</strong></summary>

**Sample answer:**

I would document the behavior and assess:

- Security and business impact.
- Which clients rely on it.
- Whether preserving it creates unacceptable risk.
- Whether a versioned or feature-flagged correction is possible.

I would involve product and affected consumers. Migration should not silently break clients, but compatibility is not an absolute reason to preserve a serious vulnerability.

</details>

<details>
<summary><strong>Q138. The team wants to use the same database for Python and Java during migration. Is that acceptable?</strong></summary>

**Sample answer:**

It can be acceptable as a temporary strategy, but it creates coupling.

I would define:

- Which application owns each table and write path.
- Schema-change compatibility.
- Transaction and locking behavior.
- Shared conventions for version columns and IDs.
- Whether both ORMs interpret types and defaults identically.
- Operational ownership.
- A plan to reduce or remove shared access.

The biggest risk is uncontrolled concurrent writes with different business rules.

</details>

<details>
<summary><strong>Q139. How would you handle a migration where the target Java service cannot match Python performance?</strong></summary>

**Sample answer:**

I would first verify that the comparison is fair and identify the bottleneck.

Possible causes include:

- Inefficient Hibernate queries.
- Incorrect indexes.
- Oversized or undersized pools.
- Excessive object allocation.
- Different serialization.
- Synchronous downstream calls.
- Too much logging.
- Incorrect concurrency settings.
- Different infrastructure limits.

Then I would optimize the measured bottleneck and reassess the target architecture. A rewrite does not guarantee better performance, and a technically correct migration may still fail operational requirements.

</details>

<details>
<summary><strong>Q140. What would you do if the migration deadline is unrealistic?</strong></summary>

**Sample answer:**

I would communicate the risks with evidence rather than simply saying the estimate is impossible.

I would present:

- What has been discovered.
- Remaining unknowns.
- Critical-path dependencies.
- Risks to data and availability.
- A smaller deliverable or phased scope.
- Tradeoffs in staffing, functionality, and release timing.
- Explicit go/no-go criteria.

I would not remove essential data-integrity or security controls merely to meet a date.

</details>

# 16. Practical End-to-End Example

Consider an existing Python endpoint:

```text
POST /orders
```

It:

1. Validates a customer and requested products.
2. Creates an order.
3. Reserves inventory.
4. Publishes an order-created event.
5. Returns the created order.

<details>
<summary><strong>Q141. How would you design this in Spring Boot?</strong></summary>

**Sample answer:**

I would separate HTTP, business logic, persistence, and event publication.

```text
OrderController
      │
      ▼
OrderService
      │
      ├── CustomerRepository
      ├── InventoryRepository
      ├── OrderRepository
      └── OutboxRepository
```

The controller validates the request and returns the agreed HTTP response.

The service owns the transaction and business rules.

The database transaction persists:

- The order.
- Inventory changes, if inventory is owned in the same database.
- An outbox event.

A separate publisher sends the event to the broker.

If inventory is owned by an external service, I would not pretend it can participate in the local database transaction. I would design a distributed workflow with explicit failure handling and compensation where appropriate.

</details>

<details>
<summary><strong>Q142. What would the controller look like?</strong></summary>

```java
@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> create(
            @RequestHeader("Idempotency-Key") String idempotencyKey,
            @Valid @RequestBody CreateOrderRequest request) {

        OrderResponse response =
                orderService.createOrder(idempotencyKey, request);

        URI location = URI.create("/orders/" + response.id());

        return ResponseEntity.created(location).body(response);
    }
}
```

**Interview explanation:**

This is only the HTTP boundary. Production implementation also needs:

- Idempotency-key validation and persistence.
- Authentication and authorization.
- Consistent error handling.
- Request-size limits.
- Observability.
- A decision about whether the idempotency header is mandatory.
- Compatibility with the existing Python contract.

</details>

<details>
<summary><strong>Q143. What might the request DTO look like?</strong></summary>

```java
public record CreateOrderRequest(

        @NotNull
        Long customerId,

        @NotEmpty
        List<@Valid OrderItemRequest> items

) {}

public record OrderItemRequest(

        @NotNull
        Long productId,

        @Positive
        int quantity

) {}
```

**Interview explanation:**

This validates basic structure, but it does not prove:

- The customer exists.
- The product exists.
- Inventory is available.
- The caller can create an order for the customer.
- The same product is not duplicated in the request.
- Prices or quantities satisfy domain rules.

Those checks belong in domain and persistence logic.

</details>

<details>
<summary><strong>Q144. How would you implement the transaction?</strong></summary>

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;

    public OrderService(
            OrderRepository orderRepository,
            OutboxRepository outboxRepository) {
        this.orderRepository = orderRepository;
        this.outboxRepository = outboxRepository;
    }

    @Transactional
    public OrderResponse createOrder(
            String idempotencyKey,
            CreateOrderRequest request) {

        // Illustrative only:
        // 1. Claim or inspect the idempotency key atomically.
        // 2. Validate customer and domain rules.
        // 3. Reserve inventory using an appropriate concurrency strategy.
        // 4. Persist the order.
        // 5. Persist an outbox event in the same transaction.
        // 6. Persist the result associated with the idempotency key.

        throw new UnsupportedOperationException(
                "Implementation depends on domain and database design"
        );
    }
}
```

**Interview explanation:**

I would emphasize that the annotation alone does not solve concurrency, external side effects, or idempotency. Those require explicit design and database constraints.

</details>

<details>
<summary><strong>Q145. What tests would you write for this order flow?</strong></summary>

**Sample answer:**

I would test at least:

**Validation:**

- Missing customer ID.
- Empty items.
- Zero or negative quantity.
- Malformed JSON.

**Business rules:**

- Customer not found.
- Unauthorized customer access.
- Product not found.
- Insufficient inventory.
- Duplicate product entries.

**Concurrency:**

- Two requests attempting to reserve the last item.
- Concurrent requests with the same idempotency key.
- Same key with a different payload.

**Transactions and events:**

- Order and outbox record commit together.
- Failure rolls back both.
- Duplicate event delivery is handled.
- Publisher retries after broker failure.

**Compatibility:**

- Python and Java return equivalent statuses, fields, and errors for agreed scenarios.

**Operational:**

- Database timeout.
- Broker outage.
- Service restart during processing.
- Client timeout after commit followed by retry.

</details>



# 22 — JD Gap Fillers: Python, Java 21, Spring Security, REST & Live Coding

# Part A — Python Gaps

<details>
<summary><strong>Q1. How does FastAPI dependency injection (<code>Depends</code>) compare with Spring DI?</strong></summary>

### 1. Naive explanation

In FastAPI you list the helpers an endpoint needs as function parameters, and the framework calls them for every request and hands in the results. In Spring the container builds long-lived objects once at startup and injects them wherever they are needed.

### 2. Deep technical understanding

| Aspect | FastAPI `Depends` | Spring DI |
|---|---|---|
| What is injected | The result of calling a function or class per request | A bean instance managed by the container |
| Typical lifetime | Per request (the same dependency is cached within one request) | Singleton for the whole application |
| Where declared | Endpoint parameters: `Depends(get_db)` | Constructor parameters (preferred) |
| Cleanup | Dependencies written with `yield` run cleanup code afterward | `@PreDestroy`, scoped bean destruction, transaction callbacks |
| Testing | `app.dependency_overrides[get_db] = fake` | Constructor with fakes, `@TestConfiguration`, `@MockitoBean` |
| Auth and cross-cutting | A dependency such as `Depends(get_current_user)` | Security filter chain plus method security |

How to map it during migration:
- `Depends(get_db)` (a session per request) becomes repository beans plus `@Transactional` service methods. The transaction scope replaces the session scope.
- `Depends(get_current_user)` becomes Spring Security, with the principal injected as `@AuthenticationPrincipal` or read from `SecurityContext`.
- A settings dependency becomes `@ConfigurationProperties`.
- Spring beans are singletons, so never keep per-request mutable state in fields. Pass it as method parameters.
- The exact timing of code after `yield` relative to sending the response has changed across FastAPI versions, so check the version you are migrating from.

### 3. Interview-ready answer

FastAPI resolves a graph of small functions per request, while Spring wires long-lived beans at startup. When migrating I do not look for a one-to-one equivalent. I map per-request dependencies to method parameters, the security principal and transaction boundaries.

### 4. Practical example

```python
@app.get("/orders/{order_id}")
def get_order(order_id: int, db: Session = Depends(get_db), user: User = Depends(current_user)):
    ...
```

```java
@GetMapping("/orders/{id}")
public OrderResponse get(@PathVariable long id, @AuthenticationPrincipal Jwt jwt) {
    return orderService.get(id, jwt.getSubject());
}
```

### Follow-up questions

**Q: Can Spring inject something per request?**

Yes, with `@RequestScope` beans or `ObjectProvider`, but it is used sparingly. The norm is singleton beans plus method parameters.

**Q: How do you replace a dependency in tests?**

In FastAPI use `dependency_overrides`. In Spring pass fakes through the constructor in unit tests, or replace beans with `@TestConfiguration` or mock beans in Spring tests.

</details>

<details>
<summary><strong>Q2. How do request lifecycle, routing and middleware differ across Flask, FastAPI, Django and Spring MVC? What are WSGI and ASGI?</strong></summary>

### 1. Naive explanation

Every web framework does the same job: a request enters, passes through layers that can inspect or change it, reaches the function that handles it, and the response travels back out. The frameworks differ in names and plumbing.

### 2. Deep technical understanding

- WSGI is the synchronous standard interface between a Python web server and the application (Gunicorn with Flask or classic Django).
- ASGI is the asynchronous successor, which supports async handlers and WebSockets (Uvicorn with FastAPI/Starlette, and Django can also run on ASGI).

| Concept | Flask | FastAPI | Django | Spring MVC |
|---|---|---|---|---|
| Routing | `@app.route`, Blueprints | `@app.get`, `APIRouter` | `urls.py` URLconf | `@RequestMapping`, `@GetMapping` |
| Request-wide logic | `before_request`, `after_request` | Middleware, dependencies | `MIDDLEWARE` classes | Servlet `Filter`, `HandlerInterceptor` |
| Input binding and validation | Manual or extensions | Type hints plus Pydantic | Forms or DRF serializers | `@RequestBody` plus `@Valid` |
| Error handling | `errorhandler` | `exception_handler` | Middleware and handlers | `@ControllerAdvice` |

The Spring MVC pipeline is: servlet container, then filters (including Spring Security), then `DispatcherServlet`, handler mapping, interceptors, the controller, message converters (Jackson), and finally exception resolvers on failure.

Migration traps:
- Middleware order matters (authentication before logging, for example).
- Trailing slashes are handled differently. Django has `APPEND_SLASH`, and Spring 6 no longer matches a trailing slash by default.
- Default error bodies and 404 or 405 responses differ.

### 3. Interview-ready answer

I translate middleware to filters or interceptors, blueprints and routers to controller classes with a base path, and exception handlers to `@ControllerAdvice`. WSGI versus ASGI matters for how blocking I/O is handled, and I check ordering, trailing slashes and error formats for client-visible differences.

### Follow-up questions

**Q: Where would you put CORS, authentication and request logging in Spring?**

CORS and authentication in the Spring Security filter chain, and request logging in a filter that also sets a correlation id.

**Q: Why does WSGI versus ASGI matter for migration?**

An async Python endpoint that does blocking I/O can freeze the event loop. Spring MVC's thread-per-request model behaves differently, so concurrency characteristics change.

</details>

<details>
<summary><strong>Q3. How do the Django ORM, SQLAlchemy and JPA compare, including the N+1 problem?</strong></summary>

### 1. Naive explanation

All three turn database rows into objects. They differ in how much they track for you and when they fetch related data.

### 2. Deep technical understanding

| Feature | Django ORM | SQLAlchemy | JPA / Hibernate |
|---|---|---|---|
| Pattern | Active Record (models save themselves) | Data Mapper plus Unit of Work | Data Mapper plus persistence context |
| Identity map | No | Yes (per `Session`) | Yes (per persistence context) |
| Change tracking | Explicit `save()` (all fields unless `update_fields`) | Automatic at flush | Automatic dirty checking |
| Related data | Fetched on first access | Lazy by default | Collections lazy, `@ManyToOne` eager by default |
| N+1 fixes | `select_related` (join), `prefetch_related` (second query) | `joinedload`, `selectinload` | `JOIN FETCH`, `@EntityGraph`, `@BatchSize` |
| Transactions | `transaction.atomic()` (autocommit by default) | `session.begin()` / commit | `@Transactional` |

Key point for migration: an SQLAlchemy `Session` is the closest relative of the JPA persistence context. Django has no such unit of work, so Django code often calls `save()` explicitly and relies on no hidden tracking. Code that relied on explicit saves must be reviewed because JPA will flush changes to managed entities automatically.

### 3. Interview-ready answer

Django is Active Record, SQLAlchemy and JPA are Data Mapper with a unit of work. The N+1 problem exists in all three, and each has a join-based and a second-query fix. I map SQLAlchemy sessions to the persistence context and watch for hidden automatic flushes after migrating from Django.

### 4. Practical example

```python
# Django: fix N+1 on a foreign key
orders = Order.objects.select_related("customer").filter(status="NEW")
# Django: fix N+1 on a collection
orders = Order.objects.prefetch_related("items")
```

```java
@Query("select o from Order o join fetch o.customer where o.status = :s")
List<Order> findWithCustomer(@Param("s") OrderStatus s);
```

### Follow-up questions

**Q: Does Django have a first-level cache like JPA?**

No. Loading the same row twice gives two separate objects.

**Q: What is the Django equivalent of a JPA lazy collection?**

A reverse relation manager such as `order.items`, which queries when you iterate it.

</details>

<details>
<summary><strong>Q4. How do Alembic and Django migrations compare with Flyway and Liquibase?</strong></summary>

### 1. Naive explanation

Migration tools keep a numbered history of database changes so every environment ends up with the same schema. During a language migration the main question is simply which tool is in charge.

### 2. Deep technical understanding

| Tool | How changes are defined | History table |
|---|---|---|
| Alembic (SQLAlchemy) | Python revision scripts, can autogenerate from models (review the result) | `alembic_version` |
| Django migrations | Generated from model changes (`makemigrations`, `migrate`), can run Python data migrations | `django_migrations` |
| Flyway | Versioned SQL files like `V3__add_status.sql`, with checksums | `flyway_schema_history` |
| Liquibase | Changelogs in XML, YAML or SQL | `DATABASECHANGELOG` |

Migration guidance:
- Exactly one tool should own the schema at any time. Decide the cutover point explicitly.
- Baseline the existing database for the new tool (for example a Flyway baseline version) instead of replaying history.
- While both applications run, every schema change must be backward compatible with both (expand and contract).
- Set `spring.jpa.hibernate.ddl-auto=validate` so Hibernate checks the schema but never changes it.
- Never edit an applied Flyway migration, because the checksum will fail. Add a new version.

### 3. Interview-ready answer

I make one tool the schema owner, baseline the existing database, keep changes backward compatible during the parallel run, and use Hibernate only to validate. I do not trust autogenerated migrations without review.

### Follow-up questions

**Q: How do you create the Flyway baseline?**

Dump the current schema as the baseline script or version, and tell Flyway the database is already at that version so only later migrations run.

**Q: What if the Python team still ships schema changes?**

Agree on a single change process. Either Java owns migrations from a cutover date, or the old tool continues until decommission, but never both.

</details>

<details>
<summary><strong>Q5. How do Python exceptions and logging compare with Java exceptions and SLF4J?</strong></summary>

### 1. Naive explanation

Both languages signal errors with exceptions and write diagnostic messages to logs. Java forces you to declare certain errors, Python does not, and the logging libraries are organised differently.

### 2. Deep technical understanding

Exceptions:
- Python has no checked exceptions. Code uses `try / except / else / finally`, and chains causes with `raise X from e`.
- Java has checked exceptions (declared or caught) and unchecked ones. Spring translates persistence errors into unchecked `DataAccessException`.
- Spring's `@Transactional` rolls back on unchecked exceptions by default. Python code that catches broad exceptions and carries on may behave differently after translation.
- Map exceptions to HTTP responses centrally with `@ControllerAdvice`.

Logging:
- Python uses the `logging` module (loggers per module via `getLogger(__name__)`, handlers, formatters, levels). JSON output usually comes from a library such as structlog.
- Java uses the SLF4J facade, with Logback as the Spring Boot default.
- Use parameterised messages (`log.info("order {}", id)`), never string concatenation.
- Add a correlation id through MDC so every line of a request can be traced.
- Log an exception once with its stack trace, and never log secrets or personal data.
- Recent Spring Boot versions support structured JSON logging natively, which helps parity with Python JSON logs.

### 3. Interview-ready answer

Python exceptions are all unchecked, so I review broad catch blocks and transaction rollback behavior during migration. For logging I use SLF4J with parameterised messages, MDC correlation ids and structured output, matching the field names of existing log pipelines.

### 4. Practical example

```java
private static final Logger log = LoggerFactory.getLogger(OrderService.class);

try {
    paymentClient.charge(orderId);
} catch (PaymentException e) {
    log.error("payment failed for order {}", orderId, e);   // stack trace logged once
    throw new OrderFailedException(orderId, e);              // cause preserved
}
```

### Follow-up questions

**Q: Why not just log and rethrow everywhere?**

It duplicates stack traces. Log where the error is handled, not at every layer.

**Q: How do you keep log fields compatible with the existing dashboards?**

Match field names and levels, or update the dashboards as part of the migration plan.

</details>

<details>
<summary><strong>Q6. How do Celery tasks work in depth, and how do you migrate them?</strong></summary>

### 1. Naive explanation

Celery lets a web app drop a job into a queue so a separate worker process runs it later. Migrating means replacing both the queue consumers and the scheduler with something in Java.

### 2. Deep technical understanding

- Pieces: producer (the app), broker (RabbitMQ or Redis), workers, and optionally a result backend. Celery beat is the periodic scheduler.
- Retries: `autoretry_for`, `retry_backoff`, `max_retries`.
- Acknowledgement: by default a task message is acknowledged just before it runs, so a worker crash can lose the task. `acks_late=True` acknowledges after completion, giving at-least-once delivery and therefore duplicates.
- With a Redis broker, a task running longer than the visibility timeout can be redelivered and run twice.
- Tasks must therefore be idempotent.
- Celery beat must run as a single instance, or the schedule fires twice.

Java targets:

| Celery use | Java equivalent |
|---|---|
| Queue worker | Spring AMQP or Spring Kafka listener |
| Delayed or background in-process work | `@Async` with a bounded executor |
| Periodic tasks | `@Scheduled` with ShedLock, Quartz (clustered), or a Kubernetes CronJob |
| Large batch jobs | Spring Batch |

Cutover trap: if both Celery workers and Java consumers read the same queue, each message may be handled by whichever picks it up first. Move one queue or task type at a time.

### 3. Interview-ready answer

I inventory every task, its schedule and its idempotency, move queues and schedules one at a time so only one side consumes each, and design Java consumers as idempotent with retries and a dead-letter path.

### Follow-up questions

**Q: How do you prevent double execution of a scheduled job during the transition?**

Disable the schedule on one side before enabling it on the other, and use a distributed lock such as ShedLock in Java.

**Q: What happens to in-flight tasks at cutover?**

Drain the old workers first, or let the old consumer finish its queue while new messages route to Java.

</details>

<details>
<summary><strong>Q7. How do Python dataclasses and Pydantic compare with Java records and DTOs?</strong></summary>

### 1. Naive explanation

All of them are simple containers for data. Some also check that the data is valid, and some change it (for example turning text into numbers) while doing so.

### 2. Deep technical understanding

| | `dataclass` | Pydantic `BaseModel` | Java `record` |
|---|---|---|---|
| Boilerplate | Generates init, repr, equality | Same, plus validation | Generates constructor, accessors, equals, hashCode, toString |
| Mutability | Mutable by default (`frozen=True` to lock) | Mutable by default | Immutable |
| Validation | None at runtime | Validates and coerces types | Compact constructor or Bean Validation (`@Valid`) |
| JSON | Manual | `model_dump_json()` | Jackson serializes records |

Behavior differences that break clients:
- Pydantic's default mode coerces compatible values (a string `"1"` can become the integer 1). Jackson is stricter and may reject or convert differently.
- Unknown fields: Pydantic ignores them by default. Spring Boot's Jackson configuration also ignores unknown properties by default, but custom `ObjectMapper` setups may not.
- Naming: Python JSON is often `snake_case` while Java is `camelCase`. Configure Jackson with `spring.jackson.property-naming-strategy=SNAKE_CASE` or `@JsonProperty`.
- Optional versus missing versus `null` matters for PATCH semantics.

### 3. Interview-ready answer

Records give immutable data carriers and Bean Validation provides the validation Pydantic does. I explicitly align field naming, coercion rules, unknown-field handling and null semantics so existing clients see the same contract.

### 4. Practical example

```java
public record OrderRequest(
    @NotNull Long customerId,
    @NotEmpty List<@Valid ItemRequest> items,
    String note) {}
```

### Follow-up questions

**Q: How do you add validation to a record?**

Use Bean Validation annotations on its components with `@Valid` on the controller parameter, or a compact constructor for invariants.

**Q: Why can a number sent as a string work in Python but fail in Java?**

Pydantic coerces by default. Jackson may reject it depending on coercion settings, so test such inputs explicitly.

</details>

<details>
<summary><strong>Q8. How do <code>Decimal</code>, <code>float</code> and <code>datetime</code> in Python compare with <code>BigDecimal</code> and <code>java.time</code>?</strong></summary>

### 1. Naive explanation

Money and time are the two places where two languages most often disagree quietly. Both must be handled carefully so totals and timestamps stay identical after migration.

### 2. Deep technical understanding

Numbers:
- Python `float` and Java `double` are binary floating point and cannot represent 0.1 exactly. Use `Decimal` in Python and `BigDecimal` in Java for money.
- Java pitfalls: `new BigDecimal(0.1)` carries the binary error, so use `BigDecimal.valueOf(0.1)` or a string. `equals` compares scale, so `2.0` is not equal to `2.00`. Use `compareTo`.
- Rounding differs by default: Python's `round()` and `Decimal` quantize use half-even, while `Math.round` in Java rounds half up. Always set an explicit scale and `RoundingMode`.
- Pydantic v2 serializes `Decimal` to JSON as a string by default, while Jackson writes a number, so check client expectations.

Time:
- Python distinguishes naive and timezone-aware datetimes, and naive ones such as `utcnow()` are a common source of bugs.
- Java has `Instant` (a point in time), `OffsetDateTime`, `ZonedDateTime`, and `LocalDateTime` (no zone).
- Store UTC in a `timestamptz` column, exchange ISO-8601 with an offset, and convert to local time only for display.
- Spring Boot writes dates as ISO strings by default, not numeric timestamps.

### 3. Interview-ready answer

I use `BigDecimal` with explicit scale and rounding mode for money, compare with `compareTo`, store timestamps as UTC instants, and check JSON representations (string versus number, offset versus naive) against what clients expect.

### 4. Practical example

```java
BigDecimal total = unitPrice.multiply(BigDecimal.valueOf(qty))
                            .setScale(2, RoundingMode.HALF_EVEN);
Instant createdAt = Instant.now();   // stored as UTC
```

### Follow-up questions

**Q: Which rounding mode should a payment system use?**

Whatever the business and regulation require, stated explicitly. Half-even is common for financial work, but match the existing Python behavior first.

**Q: How do you catch rounding drift in migration?**

Run differential tests with the same inputs through both systems and compare outputs to the cent.

</details>

# Part B — Java, Spring & REST Gaps

<details>
<summary><strong>Q9. What are pattern matching for switch, record patterns and sequenced collections in Java 21?</strong></summary>

### 1. Naive explanation

Pattern matching lets a `switch` look at what kind of object it received and pull its parts out in one step, instead of a chain of `instanceof` checks and casts. Sequenced collections add "first" and "last" methods to ordered collections.

### 2. Deep technical understanding

- Pattern matching for `instanceof` arrived in Java 16, records in 16, sealed classes in 17.
- Java 21 finalized pattern matching for `switch` and record patterns, and added sequenced collections.
- With a sealed hierarchy the compiler checks the `switch` is exhaustive, so no `default` is needed and adding a new subtype causes a compile error where it is not handled.
- `case X x when condition` adds a guard. `case null` can be handled explicitly.
- Record patterns deconstruct a record in the pattern itself, and can be nested.
- Sequenced collections add `getFirst()`, `getLast()`, `addFirst()`, `addLast()` and `reversed()` to `List`, `Deque`, `LinkedHashSet`, `SortedSet`, and `SequencedMap` for `LinkedHashMap`.
- Python 3.10 has a comparable `match` statement.

### 3. Interview-ready answer

Pattern matching for `switch` with sealed types gives exhaustive, type-safe branching, replacing visitor-style code and long `if/else` chains. Record patterns deconstruct data directly, and sequenced collections give a uniform first/last API. They make ported Python `match` and type-dispatch code safer.

### 4. Practical example

```java
sealed interface Payment permits Card, Bank, Wallet {}
record Card(String last4) implements Payment {}
record Bank(String iban) implements Payment {}
record Wallet(String provider, BigDecimal balance) implements Payment {}

String describe(Payment p) {
    return switch (p) {
        case Card c -> "Card ending " + c.last4();
        case Bank(String iban) -> "Bank " + iban;
        case Wallet w when w.balance().signum() == 0 -> "Empty wallet";
        case Wallet w -> "Wallet " + w.provider();
    };
}
```

### Follow-up questions

**Q: Why is exhaustiveness valuable?**

If someone adds a new `Payment` type, every switch that forgets it fails to compile instead of failing in production.

**Q: Does the order of cases matter?**

Yes. A more general pattern placed before a specific one makes the specific one unreachable, which the compiler rejects.

</details>

<details>
<summary><strong>Q10. How do you configure Spring Security 6: filter chain, method security, password encoding, CORS and refresh tokens?</strong></summary>

### 1. Naive explanation

Spring Security sits in front of your controllers as a chain of checks. You describe which URLs need which permissions, how users prove who they are, and how passwords and tokens are handled.

### 2. Deep technical understanding

- Configure a `SecurityFilterChain` bean with the lambda DSL. `WebSecurityConfigurerAdapter` was removed.
- Use `authorizeHttpRequests` for URL rules and `@EnableMethodSecurity` with `@PreAuthorize` for method-level rules.
- Token APIs are stateless: no server session, and CSRF protection can be disabled because browsers do not send tokens automatically. Cookie-based sessions still need CSRF protection.
- JWT resource server: `oauth2ResourceServer(o -> o.jwt(...))`. By default scopes map to `SCOPE_xxx` authorities, not roles, so `hasRole` needs a custom converter.
- Passwords: use `PasswordEncoder` with BCrypt, ideally via `DelegatingPasswordEncoder`, which stores an `{id}` prefix so algorithms can change later.
- Migrating existing Python password hashes: implement a small encoder that verifies the legacy format, and re-hash to BCrypt on a successful login.
- CORS is enforced by browsers and must be configured in the security chain with a `CorsConfigurationSource`, otherwise preflight requests are rejected.
- Refresh tokens: short-lived access tokens, long-lived rotating refresh tokens stored hashed server-side, with a revocation list.

### 3. Interview-ready answer

I define a stateless `SecurityFilterChain`, enforce authorization with URL and method rules, validate JWTs as a resource server, hash passwords with BCrypt through a delegating encoder, configure CORS explicitly, and migrate legacy hashes by re-hashing on login.

### 4. Practical example

```java
@Configuration
@EnableMethodSecurity
class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http.csrf(csrf -> csrf.disable())
            .cors(Customizer.withDefaults())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .requestMatchers("/actuator/health/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/products/**").hasAuthority("SCOPE_products.read")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));
        return http.build();
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }
}
```

### Follow-up questions

**Q: Why disable CSRF for a stateless API?**

CSRF abuses automatically sent credentials such as session cookies. A bearer token set explicitly by the client is not sent automatically, so the attack does not apply. If you use cookies, keep CSRF on.

**Q: How do you revoke a JWT?**

Keep access tokens short-lived, revoke the refresh token, and use a denylist of token ids when immediate revocation is required.

</details>

<details>
<summary><strong>Q11. How do you return standard error responses with Problem Details (RFC 9457) in Spring?</strong></summary>

### 1. Naive explanation

Problem Details is an agreed JSON shape for errors, so every client can read "what went wrong" the same way.

### 2. Deep technical understanding

- RFC 9457 replaced RFC 7807. The media type is `application/problem+json`, with fields `type`, `title`, `status`, `detail`, `instance`, plus any extension fields.
- Spring Framework 6 provides the `ProblemDetail` class. Set `spring.mvc.problemdetails.enabled=true` to make built-in Spring exceptions use it.
- Extend `ResponseEntityExceptionHandler` in a `@RestControllerAdvice`, or return `ProblemDetail` directly from `@ExceptionHandler` methods.
- Add extension members with `setProperty`, for example a list of field errors.
- Compatibility trap: clients of the Python API may depend on its error shape. FastAPI returns validation errors as status 422 with a `detail` list, while Spring defaults to 400. Keep the old shape and status if clients rely on them, or version the change.

### 3. Interview-ready answer

I use `ProblemDetail` for consistent errors, centralize mapping in `@RestControllerAdvice`, and do not change status codes or error bodies that existing clients parse without a compatibility plan.

### 4. Practical example

```java
@RestControllerAdvice
class ApiExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    ProblemDetail notFound(ProductNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Product not found");
        pd.setProperty("productId", ex.getProductId());
        return pd;
    }
}
```

### Follow-up questions

**Q: Should error responses include stack traces?**

No. Return a safe message and a correlation id, and log the details server-side.

**Q: How do you keep error codes stable for clients?**

Use a stable `type` URI or an application error code field, and treat it as part of the API contract.

</details>

<details>
<summary><strong>Q12. How do HTTP caching headers work: Cache-Control, ETag and conditional requests?</strong></summary>

### 1. Naive explanation

Caching headers tell browsers and proxies whether they may reuse an earlier response. An ETag is a fingerprint of a response, so a client can ask "has it changed?" and get a tiny "no" instead of the whole body.

### 2. Deep technical understanding

- `Cache-Control` directives: `max-age` (how long it is fresh), `no-cache` (reuse only after revalidation), `no-store` (never store), `private` (browser only), `public` (shared caches allowed).
- `ETag` plus `If-None-Match`: if unchanged the server returns `304 Not Modified` with no body.
- `Last-Modified` plus `If-Modified-Since` works the same way using time.
- `If-Match` on `PUT` or `PATCH` gives optimistic concurrency: a stale version gets `412 Precondition Failed`.
- In Spring, build `ResponseEntity` with `.eTag(...)` and `.cacheControl(...)`, or use `ShallowEtagHeaderFilter`, which hashes the response body, saving bandwidth but not computation.
- Spring Security adds no-cache headers to secured responses by default, which can silently remove caching that the Python app had.
- An entity's `@Version` makes a good ETag.

### 3. Interview-ready answer

I choose Cache-Control by data sensitivity and freshness, use ETags for cheap revalidation, and use `If-Match` for safe concurrent updates. During migration I compare the headers of both systems, because security defaults can change caching behavior.

### 4. Practical example

```java
@GetMapping("/products/{id}")
ResponseEntity<ProductResponse> get(@PathVariable Long id) {
    ProductResponse p = service.get(id);
    return ResponseEntity.ok()
        .eTag("\"" + p.version() + "\"")
        .cacheControl(CacheControl.maxAge(Duration.ofMinutes(5)).cachePrivate())
        .body(p);
}
```

### Follow-up questions

**Q: What is the difference between `no-cache` and `no-store`?**

`no-cache` allows storing but requires revalidation before reuse. `no-store` forbids storing at all.

**Q: Is it safe to cache authenticated responses?**

Only with `private` and care. Never allow shared caches to store user-specific data.

</details>

<details>
<summary><strong>Q13. How do you implement rate limiting, and which algorithms are used?</strong></summary>

### 1. Naive explanation

Rate limiting caps how many requests a caller can make in a period, so one noisy client cannot overwhelm everyone else.

### 2. Deep technical understanding

| Algorithm | Idea | Trade-off |
|---|---|---|
| Fixed window | Count per time window | Simple, but allows bursts at window edges |
| Sliding window | Count over a rolling period | Smoother, more state |
| Token bucket | Tokens refill at a rate, each request spends one | Allows controlled bursts, widely used |
| Leaky bucket | Requests drain at a constant rate | Smooth output, may queue or drop |

- Where to enforce: at the edge or API gateway (Spring Cloud Gateway `RequestRateLimiter` with Redis, NGINX, cloud gateways) or in the application (Bucket4j, Resilience4j `RateLimiter`).
- In-memory limiters are per instance, so ten pods allow ten times the limit. Shared limits need a shared store such as Redis, with atomic updates.
- Respond with `429 Too Many Requests` and a `Retry-After` header. Rate-limit headers help clients back off.
- Choose the key deliberately: API key, user id, or IP address.
- Migration: Python apps may use slowapi, Flask-Limiter or django-ratelimit. Preserve limits, keys and responses so clients are not surprised.

### 3. Interview-ready answer

I prefer token bucket enforced at the gateway with a shared Redis store, return 429 with `Retry-After`, and keep application-level limits only for fine-grained rules. I replicate the existing limits during migration.

### Follow-up questions

**Q: Why is a per-pod limiter misleading?**

The effective limit multiplies with the number of pods, and changes when autoscaling.

**Q: How do you rate-limit fairly for different customers?**

Use per-tenant or per-key buckets with plan-based limits.

</details>

<details>
<summary><strong>Q14. How do you test APIs with Postman and REST Assured?</strong></summary>

### 1. Naive explanation

Postman lets you try and script API calls by hand and in pipelines. REST Assured lets you write the same checks as Java tests that run with your build.

### 2. Deep technical understanding

- Postman: collections, environments, scripted assertions (`pm.test`), and Newman to run collections in CI. Good for exploration, smoke checks and sharing examples.
- REST Assured: a Java given/when/then DSL, used with `@SpringBootTest(webEnvironment = RANDOM_PORT)` against a real running app, ideally with Testcontainers for the database.
- Compare options: `MockMvc` runs in-process without a network (fast, web layer), `TestRestTemplate` and `WebTestClient` call the real server, REST Assured gives readable assertions.
- Migration use: replay the same Postman collection against the Python and Java services and compare responses, ignoring volatile fields such as ids and timestamps (differential testing).
- Contract tools (OpenAPI-driven tests, Pact, Spring Cloud Contract) catch schema drift.

### 3. Interview-ready answer

I use Postman or Newman for exploratory and smoke testing and for side-by-side comparison of old and new services, and REST Assured with Testcontainers for automated API tests in the build. Fast logic stays in unit tests.

### 4. Practical example

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class OrderApiTest {

    @LocalServerPort int port;

    @Test
    void createsOrder() {
        given().port(port).contentType("application/json")
            .body("{\"customerId\":42,\"items\":[{\"sku\":\"A1\",\"qty\":2}]}")
        .when().post("/orders")
        .then().statusCode(201)
            .header("Location", notNullValue())
            .body("status", equalTo("CREATED"));
    }
}
```

(Static imports: `io.restassured.RestAssured.given` and `org.hamcrest.Matchers.*`.)

### Follow-up questions

**Q: How do you compare Python and Java responses automatically?**

Send identical requests to both, normalize volatile fields, and diff status codes, headers and bodies, reporting every mismatch.

**Q: When is `MockMvc` better than REST Assured?**

When you want fast tests of controllers, validation and error mapping without starting a server.

</details>

<details>
<summary><strong>Q15. How do you map SQLAlchemy queries and API pagination onto Spring Data repositories?</strong></summary>

### 1. Naive explanation

Each query the Python code builds has to become a repository method in Java. The tricky part is that the paging rules (page numbering, sort format, response shape) must still match what clients send and expect.

### 2. Deep technical understanding

- Simple lookups map to derived query methods. Anything with joins or conditions maps to `@Query` (JPQL or native).
- Read-only list endpoints map to projections or DTO queries, so you fetch only the columns needed.
- Dynamic filters built conditionally in SQLAlchemy map to JPA Specifications, Querydsl, or custom repository code.
- Pagination: Spring's `Pageable` is zero-based by default, so `page=1` returns the second page. Python APIs often use one-based pages. Convert explicitly or set `spring.data.web.pageable.one-indexed-parameters=true`.
- The sort parameter format `sort=field,desc` may differ from the Python API.
- `Page` JSON differs from typical Python response envelopes, and recent Spring Data versions warn that serializing `PageImpl` directly is not a stable format. Return your own response DTO that matches the existing contract.
- A `Page` runs an extra count query. Use `Slice` when totals are not needed.

### 3. Interview-ready answer

I translate each query to a derived method, `@Query` or specification, return projections for lists, and write an explicit response envelope. I verify page indexing, sorting and total-count behavior against the existing API.

### 4. Practical example

```java
@Query("select new com.example.OrderRow(o.id, c.name, o.total) "
     + "from Order o join o.customer c where o.status = :status")
Page<OrderRow> findRows(@Param("status") OrderStatus status, Pageable pageable);
```

### Follow-up questions

**Q: Why do clients get duplicate or missing rows across pages?**

The sort is not deterministic. Always add a unique tiebreaker such as the id.

**Q: Offset or keyset for large tables?**

Keyset for deep or infinite scrolling, because offset cost grows with the page number.

</details>

<details>
<summary><strong>Q16. How do you map entities to DTOs with MapStruct, and what are the pitfalls?</strong></summary>

### 1. Naive explanation

Instead of writing dozens of lines copying fields from entities to response objects, you declare the mapping and a tool generates the copy code at compile time.

### 2. Deep technical understanding

- MapStruct is an annotation processor, so the generated code is plain Java with no reflection and errors appear at compile time.
- Use `@Mapper(componentModel = "spring")` to get a Spring bean, `@Mapping` for renamed or nested fields, and `@MappingTarget` to update an existing object.
- Set `unmappedTargetPolicy = ReportingPolicy.ERROR` so a forgotten field breaks the build instead of silently returning null.
- For PATCH updates use `nullValuePropertyMappingStrategy = IGNORE`, so missing fields do not overwrite existing values.
- Pitfalls: mapping lazy collections outside a transaction triggers `LazyInitializationException`, and bidirectional entities cause cycles. Map inside the service transaction.
- Lombok and MapStruct together need the correct annotation processor order and the Lombok-MapStruct binding.
- Alternatives: ModelMapper is reflection-based and fails at runtime, and hand-written mappers are explicit but verbose.

### 3. Interview-ready answer

I use MapStruct for compile-time-checked, fast mappings with unmapped fields set to error, map inside the transaction, and keep DTOs separate from entities so the API contract does not depend on the schema.

### 4. Practical example

```java
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.ERROR)
public interface OrderMapper {

    @Mapping(source = "customer.id", target = "customerId")
    OrderResponse toResponse(Order order);
}
```

### Follow-up questions

**Q: Why prefer MapStruct over ModelMapper?**

Compile-time safety and no reflection overhead, so mapping mistakes are found at build time.

**Q: How do you handle a field that needs logic?**

Use `expression`, a `@Named` method, or an `uses` helper class.

</details>

# Part C — Live-Coding Exercises

<details>
<summary><strong>Q17. Exercise: build a Spring Boot CRUD endpoint with validation and exception handling.</strong></summary>

### 1. Naive explanation

The interviewer gives you a small resource, such as a product, and asks for create and read endpoints that reject bad input and return clean errors. They are checking structure and habits more than syntax.

### 2. Deep technical understanding

Plan before typing:
1. Request and response records, with Bean Validation annotations (Spring Boot 3 uses `jakarta.validation`).
2. Controller: thin, returns proper status codes (`201` with a `Location` header on create).
3. Service: holds the logic and the transaction.
4. Repository: `JpaRepository`.
5. `@RestControllerAdvice` mapping not-found and validation errors.

Habits to show: constructor injection, DTOs instead of entities, `BigDecimal` for money, no business logic in the controller, and a test with `MockMvc`.

### 3. Interview-ready answer

I would say my plan out loud, build the layers from the outside in, show validation and error handling, and finish by naming what I would add next: update, delete, pagination and tests.

### 4. Practical example

```java
public record ProductRequest(
    @NotBlank String name,
    @NotNull @DecimalMin("0.01") BigDecimal price) {}

public record ProductResponse(Long id, String name, BigDecimal price) {}

@RestController
@RequestMapping("/products")
class ProductController {
    private final ProductService service;
    ProductController(ProductService service) { this.service = service; }

    @PostMapping
    ResponseEntity<ProductResponse> create(@Valid @RequestBody ProductRequest req) {
        ProductResponse created = service.create(req);
        return ResponseEntity.created(URI.create("/products/" + created.id())).body(created);
    }

    @GetMapping("/{id}")
    ProductResponse get(@PathVariable Long id) {
        return service.get(id);
    }
}

@Service
class ProductService {
    private final ProductRepository repo;
    ProductService(ProductRepository repo) { this.repo = repo; }

    @Transactional
    ProductResponse create(ProductRequest req) {
        Product saved = repo.save(new Product(req.name(), req.price()));
        return new ProductResponse(saved.getId(), saved.getName(), saved.getPrice());
    }

    @Transactional(readOnly = true)
    ProductResponse get(Long id) {
        Product p = repo.findById(id).orElseThrow(() -> new ProductNotFoundException(id));
        return new ProductResponse(p.getId(), p.getName(), p.getPrice());
    }
}

@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(ProductNotFoundException.class)
    ProblemDetail notFound(ProductNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }
}
```

### Follow-up questions

**Q: What happens when validation fails?**

Spring throws `MethodArgumentNotValidException`, which defaults to a 400 response. Customize it in the advice if the old API used a different status or body.

**Q: How would you add pagination to a list endpoint?**

Accept a `Pageable`, return a response DTO, and add a deterministic sort with a unique tiebreaker.

</details>

<details>
<summary><strong>Q18. Exercise: port a FastAPI endpoint to Spring Boot without changing the contract.</strong></summary>

### 1. Naive explanation

You are given a working FastAPI endpoint and asked to rebuild it in Spring Boot so existing clients cannot tell the difference. The traps are in the details: field names, status codes, defaults and error shapes.

### 2. Deep technical understanding

The Python endpoint:

```python
class OrderIn(BaseModel):
    customer_id: int
    items: list[ItemIn]
    note: str | None = None

@app.post("/orders", status_code=201)
async def create_order(body: OrderIn, db: Session = Depends(get_db)):
    ...
```

Decisions to talk through:
- JSON names: `customer_id` is snake_case, so configure Jackson naming or `@JsonProperty`.
- Required versus optional: `customer_id` and `items` required, `note` optional (null).
- Validation failures: FastAPI returns 422 with a `detail` list. Spring returns 400 by default. Preserve it if clients depend on it.
- Status 201 on create, and check whether the original set a `Location` header.
- `async def` has no direct equivalent. A blocking Spring MVC controller is fine, and virtual threads can scale it.
- The `Depends(get_db)` session becomes a transactional service.

### 3. Interview-ready answer

I would first write down the observable contract (paths, names, statuses, error body), port to match it exactly, and prove parity with a differential test before improving anything.

### 4. Practical example

```java
public record OrderRequest(
    @JsonProperty("customer_id") @NotNull Long customerId,
    @NotEmpty List<@Valid ItemRequest> items,
    String note) {}

record FieldProblem(List<String> loc, String msg, String type) {}

@RestControllerAdvice
class CompatErrors {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    ResponseEntity<Map<String, Object>> onInvalid(MethodArgumentNotValidException ex) {
        List<FieldProblem> detail = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> new FieldProblem(List.of("body", e.getField()), e.getDefaultMessage(), "value_error"))
            .toList();
        return ResponseEntity.unprocessableEntity().body(Map.of("detail", detail));
    }
}
```

This approximates the FastAPI error shape. Match the exact format only if clients really parse it.

### Follow-up questions

**Q: How do you apply snake_case globally?**

Set `spring.jackson.property-naming-strategy=SNAKE_CASE`, so you do not annotate every field.

**Q: How do you prove the port is equivalent?**

Replay recorded requests against both services and diff the responses.

</details>

<details>
<summary><strong>Q19. Exercise: make <code>POST /orders</code> idempotent with an Idempotency-Key.</strong></summary>

### 1. Naive explanation

If a client retries because of a timeout, the order must not be created twice. The client sends a unique key, and the server remembers the result for that key.

### 2. Deep technical understanding

Design points:
- Store the key, a hash of the request body and the response in a table with a unique constraint on the key.
- Same key with the same body returns the stored response. Same key with a different body is rejected.
- Claim the key and create the order in the same database transaction, so a failure rolls back both.
- In PostgreSQL a concurrent duplicate insert waits for the first transaction. After it commits, the second gets a unique violation, and a retry (or a re-read in a new transaction) returns the stored response.
- Expire old keys with a retention job.

### 3. Interview-ready answer

I enforce idempotency with a unique constraint rather than check-then-insert, tie the key to the business transaction, validate that the body matches, and return the original response on replays.

### 4. Practical example

```java
@Transactional
public ResponseEntity<OrderResponse> create(String key, OrderRequest req) {
    String hash = hash(req);
    Optional<IdempotencyRecord> existing = records.findByKey(key);
    if (existing.isPresent()) {
        IdempotencyRecord r = existing.get();
        if (!r.getRequestHash().equals(hash)) {
            throw new IdempotencyKeyReusedException();      // same key, different body
        }
        return ResponseEntity.status(r.getStatus()).body(read(r.getResponseBody()));
    }
    try {
        records.saveAndFlush(new IdempotencyRecord(key, hash));   // unique constraint claims the key
    } catch (DataIntegrityViolationException e) {
        throw new RequestInProgressException();                   // client retries shortly
    }
    OrderResponse created = orderService.createOrder(req);
    records.complete(key, 201, write(created));
    return ResponseEntity.status(201).body(created);
}
```

This is a sketch. A production version also handles expiry and failed attempts.

### Follow-up questions

**Q: Why not check for the key and then insert?**

Two concurrent requests can both see no key and both proceed. Only a unique constraint is race-free.

**Q: What if the order is created but the response is lost?**

The client retries with the same key and receives the stored response, because the key and order committed together.

</details>

<details>
<summary><strong>Q20. Exercise: fix an N+1 problem and add pagination to an order list endpoint.</strong></summary>

### 1. Naive explanation

The list endpoint is slow because it runs one query for the orders and one more per order. You are asked to fix it and make it paginated.

### 2. Deep technical understanding

Approach:
1. Prove the problem by counting SQL statements for one request.
2. Decide what the endpoint really needs. A list screen usually needs a few columns, so a DTO projection is best.
3. If the full entity graph is needed, fetch in two steps: page the ids first, then load those orders with their items in one query. This avoids Hibernate paging collections in memory.
4. Use a deterministic sort with a unique tiebreaker.
5. Re-count the statements to confirm the fix.

In Hibernate 6, `join fetch` results are de-duplicated automatically, so `distinct` is no longer needed for that purpose.

### 3. Interview-ready answer

I measure first, prefer a projection for list endpoints, use the id-then-fetch pattern for collections with paging, and verify the statement count again afterward.

### 4. Practical example

```java
@Query("select o.id from Order o where o.status = :status")
Page<Long> findIds(@Param("status") OrderStatus status, Pageable pageable);

@Query("select o from Order o join fetch o.items where o.id in :ids")
List<Order> findWithItems(@Param("ids") List<Long> ids);
```

Reorder the second result to match the id order from the first query before returning it.

### Follow-up questions

**Q: Why not just use `join fetch` with `Pageable`?**

For a collection fetch Hibernate cannot apply the limit in SQL, so it pages in memory, which is slow and memory hungry.

**Q: How do you guard against the regression?**

Add a test that asserts the SQL statement count for the endpoint.

</details>

<details>
<summary><strong>Q21. Exercise: write a FastAPI endpoint with validation, dependency injection and a pytest test.</strong></summary>

### 1. Naive explanation

The Python version of the same exercise: build create and read endpoints that validate input, and test them without a real database by swapping the dependency.

### 2. Deep technical understanding

- A Pydantic model validates input. Invalid input automatically returns 422.
- A repository is provided through `Depends`, so tests can replace it with a fake using `dependency_overrides`.
- A missing resource raises `HTTPException(404)`.
- `response_model` filters and documents the response.
- Pydantic v2 serializes `Decimal` as a JSON string by default, which is a contract detail worth mentioning.
- Plain `def` endpoints run in a thread pool, and `async def` endpoints must not block the event loop.

### 3. Interview-ready answer

I would model input with Pydantic, inject the repository through `Depends`, return proper status codes, and write tests that override the dependency and cover the success, validation and not-found paths.

### 4. Practical example

```python
from decimal import Decimal
from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI()

class ProductIn(BaseModel):
    name: str = Field(min_length=1)
    price: Decimal = Field(gt=0, max_digits=10, decimal_places=2)

class ProductOut(ProductIn):
    id: int

class ProductRepo:
    def __init__(self):
        self._items: dict[int, ProductOut] = {}
        self._next = 1

    def add(self, data: ProductIn) -> ProductOut:
        product = ProductOut(id=self._next, **data.model_dump())
        self._items[self._next] = product
        self._next += 1
        return product

    def get(self, pid: int) -> ProductOut | None:
        return self._items.get(pid)

_repo = ProductRepo()

def get_repo() -> ProductRepo:
    return _repo

@app.post("/products", response_model=ProductOut, status_code=201)
def create_product(body: ProductIn, repo: ProductRepo = Depends(get_repo)):
    return repo.add(body)

@app.get("/products/{pid}", response_model=ProductOut)
def get_product(pid: int, repo: ProductRepo = Depends(get_repo)):
    product = repo.get(pid)
    if product is None:
        raise HTTPException(status_code=404, detail="Product not found")
    return product
```

```python
from fastapi.testclient import TestClient

def test_create_and_get():
    fake = ProductRepo()
    app.dependency_overrides[get_repo] = lambda: fake
    client = TestClient(app)

    created = client.post("/products", json={"name": "Pen", "price": "1.50"})
    assert created.status_code == 201
    pid = created.json()["id"]

    assert client.get(f"/products/{pid}").json()["name"] == "Pen"
    assert client.get("/products/999").status_code == 404
    assert client.post("/products", json={"name": "", "price": 1}).status_code == 422

    app.dependency_overrides.clear()
```

### Follow-up questions

**Q: Why clear `dependency_overrides` at the end?**

Overrides are global to the app object, so leftover overrides leak into other tests. A fixture that clears them is cleaner.

**Q: How would this change if the repository used a real database?**

Use a test database (for example Testcontainers) with a session-scoped engine and per-test transactions that roll back.

</details>

# 17. Questions to Ask the Interviewer

At the end of the interview, asking good questions demonstrates senior-level thinking.

1. What is the primary reason for migrating from Python to Java?
2. Is the goal strict behavioral parity, or will the API and business rules change?
3. Which Python framework, ORM, and background-processing tools are currently used?
4. Is there an existing OpenAPI specification and contract test suite?
5. How many external consumers depend on the current API?
6. Can traffic be routed incrementally by endpoint, tenant, or customer cohort?
7. Will Python and Java temporarily share the same database?
8. Who owns writes during the migration?
9. Are there scheduled jobs, queue consumers, or batch processes in scope?
10. What are the availability, latency, and throughput requirements?
11. How will data reconciliation and rollback be handled?
12. What monitoring and tracing are available today?
13. Are there known data-quality or schema-drift issues?
14. Is the migration expected to change deployment infrastructure as well?
15. What are the expected responsibilities of the senior engineer: architecture, implementation, mentoring, or all three?

---

# Suggested Preparation Order

Given the size of this requirement, I would prepare in this order:

1. **Migration strategy and behavioral compatibility**
2. **Java 17/21 and Spring dependency injection**
3. **Spring MVC, validation, and exception handling**
4. **JPA, Hibernate, SQL, and database constraints**
5. **Transactions, concurrency, and idempotency**
6. **Spring Security and API authorization**
7. **Python framework and async behavior**
8. **Background jobs and messaging**
9. **Testing and differential validation**
10. **Deployment, monitoring, cutover, and rollback**

The highest-value senior-level topics are **transaction boundaries, data ownership, backward compatibility, concurrent writes, idempotency, and rollback**. Those are the areas where a migration can appear successful in development but fail in production.

---

# Job Description Topics Checklist

Java (Spring Boot), Java 17/21 concepts and/or Python (Flask, FastAPI, Django or similar).

## Spring boot areas

- Dependency injection and bean lifecycle
- Core annotations (@RestController, @Service, @Repository, @Component)
- Spring Data JPA and Hibernate (entities, repositories, queries)
- Transactions (@Transactional, propagation, rollback)
- Configuration (application.yml, profiles, externalized properties)
- Exception handling (@ControllerAdvice, @ExceptionHandler)
- Validation (Bean Validation, @Valid)
- Spring Security (authentication, authorization, JWT)
- Testing (@SpringBootTest, MockMvc, Mockito)
- Actuator and monitoring
- Build tools (Maven or Gradle)

## Python areas

- Core language (types, functions, generators, decorators, context managers)
- Frameworks (Flask, FastAPI, Django) and when to use each
- Routing, request and response handling
- ORMs and databases (example : SQLAlchemy)
- Data validation and serialization
- Async programming (asyncio, FastAPI async endpoints)
- Background jobs and task queues (Celery, RQ)
- Packaging and environments (pip, venv, Poetry)
- Testing (pytest, mocking, fixtures)
- Deployment (Docker, Gunicorn or Uvicorn)
- Logging, error handling and monitoring

**Schema design, SQL, data migration**

- HTTP methods and status codes
- Resource naming and URL design
- Request and response payloads (JSON)
- Validation and error handling
- Authentication and authorization (example, OAuth)
- Versioning and backward compatibility
- Pagination, filtering and sorting
- Idempotency (PUT vs POST, retries)
- Rate limiting and caching
- Documentation (example Swagger)
- Testing (Postman, integration tests)
