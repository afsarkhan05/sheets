# 03 — Spring Boot, Spring Framework, REST APIs & Security

## 1. Spring Framework Fundamentals

<details>
<summary><strong>Q1. What is the difference between Spring Framework and Spring Boot?</strong></summary>

### 1. Naive explanation

Spring Framework provides the core infrastructure for building Java applications.

Spring Boot makes it easier to build and run Spring applications by providing sensible defaults, automatic configuration and embedded servers.

Think of Spring Framework as the engine and Spring Boot as a ready-to-use vehicle built around that engine.

### 2. Interview-ready answer

Spring Framework provides capabilities such as:

- Dependency Injection (DI).
- Inversion of Control (IoC).
- Aspect-Oriented Programming (AOP).
- Transaction management.
- Spring MVC.
- Data access abstractions.
- Security integration.

Spring Boot builds on the Spring Framework and simplifies application setup through:

- Auto-configuration.
- Starter dependencies.
- Embedded web servers.
- Externalized configuration.
- Production-oriented features through Spring Boot Actuator.

Spring Boot does not replace Spring Framework. It simplifies configuration and application development on top of it.

### 3. Deep technical understanding

Without Spring Boot, developers traditionally configure many dependencies and application infrastructure components manually.

Spring Boot uses conditional configuration to create beans based on:

- Classes available on the classpath.
- Existing beans.
- Configuration properties.
- Application type.
- Explicit application configuration.

For example, including `spring-boot-starter-web` brings in Spring MVC and the required web infrastructure.

Spring Boot can configure an embedded Tomcat server when the relevant dependencies and application type are present.

### 4. Practical example

```java
@SpringBootApplication
public class TaskApplication {

    public static void main(String[] args) {
        SpringApplication.run(
                TaskApplication.class,
                args
        );
    }
}
```

The `@SpringBootApplication` annotation combines:

- `@Configuration`
- `@EnableAutoConfiguration`
- `@ComponentScan`

### Follow-up questions

**Q: Does Spring Boot eliminate XML configuration?**

No. Java configuration, annotations and XML are all possible, although modern Spring Boot applications generally favor Java configuration and annotations.

**Q: Can Spring Boot run without an embedded server?**

Yes. It can run as a non-web application or be packaged for deployment into an external servlet container.

**Q: Does Spring Boot automatically configure everything?**

No. Auto-configuration is conditional and can be overridden by application-defined beans and properties.

</details>

<details>
<summary><strong>Q2. Explain IoC and Dependency Injection.</strong></summary>

### 1. Naive explanation

Imagine a service needs a repository.

Without dependency injection, the service creates its own repository.

With dependency injection, Spring creates and manages the repository and supplies it to the service.

The service no longer needs to control the creation of its dependencies.

### 2. Interview-ready answer

Inversion of Control means the framework controls object creation and lifecycle rather than application classes managing all dependencies themselves.

Dependency Injection is a technique used to implement IoC by providing dependencies to an object from outside.

Spring manages objects called beans inside its application context.

### 3. Deep technical understanding

Without DI:

```java
public class TaskService {

    private final TaskRepository repository =
            new TaskRepository();
}
```

This creates tight coupling.

With constructor injection:

```java
@Service
public class TaskService {

    private final TaskRepository repository;

    public TaskService(TaskRepository repository) {
        this.repository = repository;
    }
}
```

Spring resolves the dependency and injects the appropriate bean.

Constructor injection provides:

- Explicit dependencies.
- Easier unit testing.
- Support for immutable fields.
- Early detection of missing dependencies.
- Better design clarity.

### Follow-up questions

**Q: What are the different types of dependency injection?**

Constructor, setter and field injection.

**Q: Which one is preferred?**

Constructor injection for required dependencies.

**Q: What is the Spring IoC container?**

The container manages bean creation, dependency resolution, lifecycle and application context configuration.

</details>

<details>
<summary><strong>Q3. Explain Spring Bean lifecycle.</strong></summary>

### 1. Naive explanation

A Spring bean is an object managed by the Spring container.

Spring creates the object, injects dependencies, performs initialization and eventually destroys it when the application context shuts down.

### 2. Interview-ready answer

The Spring bean lifecycle broadly includes:

1. Bean definition registration.
2. Bean instantiation.
3. Dependency population.
4. Awareness callbacks.
5. Bean post-processing before initialization.
6. Initialization callbacks.
7. Bean post-processing after initialization.
8. Bean ready for use.
9. Destruction callbacks during context shutdown.

### 3. Deep technical understanding

Common lifecycle mechanisms:

- Constructor.
- Dependency injection.
- `BeanNameAware`.
- `BeanFactoryAware`.
- `ApplicationContextAware`.
- `BeanPostProcessor`.
- `@PostConstruct`.
- `InitializingBean.afterPropertiesSet()`.
- Custom `initMethod`.
- `@PreDestroy`.
- `DisposableBean.destroy()`.

A BeanPostProcessor can modify or wrap beans before and after initialization.

Spring AOP commonly uses proxies created during bean post-processing.

### 4. Practical example

```java
@Component
public class CacheInitializer {

    @PostConstruct
    public void initialize() {
        System.out.println("Initialize cache");
    }

    @PreDestroy
    public void cleanup() {
        System.out.println("Cleanup resources");
    }
}
```

### Follow-up questions

**Q: Is @PostConstruct called before dependency injection?**

No. It runs after the relevant dependencies have been populated.

**Q: What is BeanPostProcessor?**

An extension point that allows beans to be processed before and after initialization.

**Q: What is the difference between @PostConstruct and InitializingBean?**

Both provide initialization callbacks. `@PostConstruct` is annotation-based, while InitializingBean requires implementing an interface.

</details>

<details>
<summary><strong>Q4. What are Spring bean scopes?</strong></summary>

### 1. Naive explanation

Bean scope defines how many instances Spring creates and how long those instances are managed.

### 2. Interview-ready answer

Common Spring bean scopes include:

| Scope | Meaning |
|---|---|
| singleton | One bean instance per Spring container |
| prototype | A new instance each time requested from the container |
| request | One instance per HTTP request |
| session | One instance per HTTP session |
| application | One instance per ServletContext |
| websocket | One instance per WebSocket session |

Singleton is the default scope.

### 3. Deep technical understanding

Important distinction: Spring singleton does not mean one instance per JVM globally.

It means one managed instance per bean definition within a particular Spring IoC container.

Prototype beans are created by the container, but their complete destruction lifecycle is generally not managed by Spring after handing them to the caller.

A singleton bean depending directly on a prototype bean receives one prototype instance during singleton creation unless a provider or scoped proxy is used to obtain new instances later.

### 4. Practical example

```java
@Component
@Scope("prototype")
public class ReportGenerator {
}
```

To obtain new instances dynamically:

```java
@Service
public class ReportService {

    private final ObjectProvider<ReportGenerator> provider;

    public ReportService(
            ObjectProvider<ReportGenerator> provider) {
        this.provider = provider;
    }

    public void generate() {
        ReportGenerator generator = provider.getObject();
    }
}
```

### Follow-up questions

**Q: Are singleton beans thread-safe automatically?**

No. Spring manages their lifecycle, not the thread safety of mutable state.

**Q: What happens when a singleton bean has a prototype dependency?**

The prototype is normally resolved once when the singleton is constructed unless a provider or scoped proxy is used.

**Q: Should request-specific data be stored in a singleton service field?**

No. Concurrent requests can overwrite each other's data. Use method-local variables or suitable request-scoped context.

</details>

<details>
<summary><strong>Q5. Explain Spring Boot auto-configuration.</strong></summary>

### 1. Naive explanation

Spring Boot examines the application's dependencies and configuration and automatically creates commonly required beans.

### 2. Interview-ready answer

Auto-configuration is Spring Boot's mechanism for conditionally configuring application infrastructure based on the classpath, existing beans, properties and application type.

It reduces boilerplate while allowing developers to override default behavior.

### 3. Deep technical understanding

Common conditional annotations:

- `@ConditionalOnClass`
- `@ConditionalOnMissingBean`
- `@ConditionalOnBean`
- `@ConditionalOnProperty`
- `@ConditionalOnWebApplication`

Example:

```java
@Configuration
@ConditionalOnClass(DataSource.class)
public class DatabaseConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public MyDatabaseService databaseService() {
        return new MyDatabaseService();
    }
}
```

Spring Boot auto-configuration classes are registered through the relevant auto-configuration imports metadata.

The exact mechanism has evolved across Spring Boot versions.

### 4. Production troubleshooting

If a bean is unexpectedly missing:

1. Check the classpath.
2. Check configuration properties.
3. Check active profiles.
4. Check whether another bean caused a conditional configuration to back off.
5. Inspect the auto-configuration condition evaluation report.

Useful command:

```bash
java -jar application.jar --debug
```

### Follow-up questions

**Q: Can we disable a specific auto-configuration?**

Yes, using exclusions such as `@SpringBootApplication(exclude = ...)` or supported configuration mechanisms.

**Q: What happens if we define our own DataSource bean?**

The relevant default DataSource auto-configuration may back off due to conditional bean checks.

**Q: Does auto-configuration mean Spring Boot scans every class?**

No. It uses registered configuration classes and conditions rather than blindly scanning every library class.

</details>

## 2. Spring Boot Web and REST APIs

<details>
<summary><strong>Q6. Explain the Spring MVC request lifecycle.</strong></summary>

### 1. Naive explanation

When a client calls a Spring Boot REST API, the request passes through several components before reaching the controller.

The response travels back through the framework and is serialized into the required format.

### 2. Interview-ready answer

A typical Spring MVC request flow is:

1. Client sends an HTTP request.
2. Servlet container receives the request.
3. Filters execute.
4. DispatcherServlet receives the request.
5. HandlerMapping identifies the appropriate handler.
6. HandlerAdapter invokes the controller.
7. Controller calls application services.
8. The service interacts with repositories or other systems.
9. Return values are processed by message converters.
10. The response is written to the HTTP response.

Exception resolvers and interceptors can participate in the request lifecycle.

### 3. Deep technical understanding

```text
HTTP Client
    |
    v
Servlet Container
    |
    v
Filters
    |
    v
DispatcherServlet
    |
    v
HandlerMapping
    |
    v
HandlerAdapter
    |
    v
Controller
    |
    v
Service
    |
    v
Repository / Database
    |
    v
HttpMessageConverter
    |
    v
HTTP Response
```

Important components:

**DispatcherServlet**

Front controller for Spring MVC.

**HandlerMapping**

Identifies the handler for a request.

**HandlerAdapter**

Invokes the selected handler.

**HttpMessageConverter**

Converts HTTP request and response bodies, commonly JSON using Jackson.

### 4. Practical example

```java
@RestController
@RequestMapping("/api/tasks")
public class TaskController {

    private final TaskService service;

    public TaskController(TaskService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public TaskResponse getTask(@PathVariable UUID id) {
        return service.getTask(id);
    }
}
```

### Follow-up questions

**Q: What is the difference between a Filter and an Interceptor?**

A Servlet Filter operates at the servlet level and can execute before DispatcherServlet. A Spring MVC HandlerInterceptor participates around handler execution.

**Q: Where does Spring Security fit?**

It generally integrates through Servlet filters using the Spring Security filter chain.

**Q: How is JSON converted into a Java object?**

Spring MVC uses an HttpMessageConverter, commonly Jackson-based, to deserialize request bodies.

</details>

<details>
<summary><strong>Q7. Difference between @Controller and @RestController.</strong></summary>

### 1. Naive explanation

@Controller is commonly used for MVC controllers that return views.

@RestController is used for REST APIs that return response bodies such as JSON.

### 2. Interview-ready answer

@RestController combines @Controller and @ResponseBody.

Methods in a RestController return data directly through HTTP message conversion rather than resolving a view by default.

### 3. Deep technical understanding

MVC controller:

```java
@Controller
public class PageController {

    @GetMapping("/home")
    public String home() {
        return "home";
    }
}
```

REST controller:

```java
@RestController
public class HealthController {

    @GetMapping("/health")
    public Map<String, String> health() {
        return Map.of("status", "UP");
    }
}
```

### Follow-up questions

**Q: Can @Controller return JSON?**

Yes, using @ResponseBody on the method or controller.

**Q: Does @RestController always return JSON?**

Not necessarily. The response media type depends on the return value, message converters and content negotiation.

</details>

<details>
<summary><strong>Q8. Difference between PUT and PATCH.</strong></summary>

### 1. Naive explanation

PUT generally replaces the representation of a resource.

PATCH modifies part of a resource.

### 2. Interview-ready answer

PUT is defined as an idempotent HTTP method and is commonly used for complete resource replacement.

PATCH applies partial modifications and is not inherently idempotent, although a particular PATCH operation can be designed to be idempotent.

### 3. Deep technical understanding

PUT:

```http
PUT /api/tasks/100
Content-Type: application/json

{
  "title": "Updated task",
  "status": "COMPLETED"
}
```

PATCH:

```http
PATCH /api/tasks/100
Content-Type: application/merge-patch+json

{
  "status": "COMPLETED"
}
```

For PATCH, define clearly:

- Which fields can be changed.
- How omitted fields are interpreted.
- How null is interpreted.
- Whether the operation is atomic.
- Whether the operation is idempotent.

### Follow-up questions

**Q: What does idempotent mean?**

Repeating the same request has the same intended effect as executing it once.

**Q: Is POST idempotent?**

Not inherently. Application-level idempotency keys can provide safe retry behavior for certain POST operations.

**Q: Can PUT create a resource?**

Yes, depending on the API contract and resource semantics.

</details>

<details>
<summary><strong>Q9. How do you design a good REST API?</strong></summary>

### 1. Naive explanation

A good REST API exposes resources through predictable URLs and standard HTTP methods.

It should be consistent, secure, understandable and easy for clients to consume.

### 2. Interview-ready answer

I design APIs around:

- Resource-oriented URLs.
- Correct HTTP methods.
- Appropriate HTTP status codes.
- Consistent request and response structures.
- Input validation.
- Pagination and filtering.
- Authentication and authorization.
- Versioning strategy.
- Idempotency for retry-sensitive operations.
- Clear error responses.
- Documentation through OpenAPI.

### 3. Deep technical understanding

Example resource endpoints:

```text
POST   /api/tasks
GET    /api/tasks/{id}
GET    /api/tasks
PUT    /api/tasks/{id}
PATCH  /api/tasks/{id}
DELETE /api/tasks/{id}
```

Common status codes:

| Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 202 | Request accepted for asynchronous processing |
| 204 | Successful request with no response body |
| 400 | Invalid request |
| 401 | Authentication required or failed |
| 403 | Access forbidden |
| 404 | Resource not found |
| 409 | Conflict |
| 422 | Semantically invalid request, where used by the API |
| 429 | Too many requests |
| 500 | Internal server error |
| 503 | Service temporarily unavailable |

### 4. Practical Spring Boot example

```java
@PostMapping
public ResponseEntity<TaskResponse> create(
@Valid @RequestBody CreateTaskRequest request) {

        TaskResponse response = taskService.create(request);

        return ResponseEntity
        .created(URI.create("/api/tasks/" + response.id()))
        .body(response);
        }
```

### Follow-up questions

**Q: How do you handle API versioning?**

Common approaches include URI versioning, header versioning and media-type versioning. Choose based on compatibility requirements and organizational conventions.

**Q: How do you handle pagination?**

Use page/size or cursor-based pagination. Cursor pagination is often preferable for large or frequently changing datasets.

**Q: How do you prevent duplicate POST requests?**

Use an idempotency key, persist the request outcome and enforce uniqueness at the database level.

</details>

<details>
<summary><strong>Q10. How do you handle exceptions globally in Spring Boot?</strong></summary>

### 1. Naive explanation

Instead of writing try/catch blocks in every controller, Spring provides a mechanism to handle exceptions centrally.

### 2. Interview-ready answer

Use @ControllerAdvice or @RestControllerAdvice with @ExceptionHandler methods.

This provides consistent error responses and separates error handling from business logic.

### 3. Deep technical understanding

Example:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ProblemDetail> handleNotFound(
            ResourceNotFoundException ex) {

        ProblemDetail problem =
                ProblemDetail.forStatusAndDetail(
                        HttpStatus.NOT_FOUND,
                        ex.getMessage()
                );

        problem.setTitle("Resource not found");

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(problem);
    }
}
```

Spring's ProblemDetail support follows the general structure of RFC 9457 HTTP Problem Details.

Do not expose:

- Stack traces.
- Database credentials.
- SQL statements containing sensitive data.
- Internal hostnames.
- Tokens.
- Detailed implementation information.

### Follow-up questions

**Q: Difference between @ControllerAdvice and @RestControllerAdvice?**

@RestControllerAdvice combines @ControllerAdvice and @ResponseBody behavior.

**Q: Should every exception return HTTP 500?**

No. Map expected business and client errors to appropriate status codes.

**Q: Should the exception message be returned to the client?**

Only if it is safe and meaningful for clients. Internal details should remain in logs.

</details>

<details>
<summary><strong>Q11. What is Spring AOP? How does Spring implement it?</strong></summary>

### 1. Naive explanation

AOP allows common behavior to be applied across multiple methods without duplicating code.

For example, logging, transaction management and security checks can be applied around method execution.

### 2. Interview-ready answer

Aspect-Oriented Programming separates cross-cutting concerns from core business logic.

Spring AOP typically uses proxies:

- JDK dynamic proxies for interfaces.
- CGLIB-based subclass proxies for class-based proxying.

Common AOP concepts include:

- Aspect.
- Advice.
- Pointcut.
- Join point.
- Weaving.

### 3. Deep technical understanding

Example:

```java
@Aspect
@Component
public class LoggingAspect {

    @Around("execution(* com.example.service.*.*(..))")
    public Object logExecution(ProceedingJoinPoint joinPoint)
            throws Throwable {

        long start = System.nanoTime();

        try {
            return joinPoint.proceed();
        } finally {
            long duration =
                    System.nanoTime() - start;

            System.out.println(
                    joinPoint.getSignature()
                            + " took " + duration + " ns"
            );
        }
    }
}
```

Spring AOP is proxy-based, so calls that bypass the proxy can bypass advice.

### Follow-up questions

**Q: What is self-invocation?**

A method in a bean calls another method on the same object using `this` implicitly. That call does not pass through the Spring proxy.

**Q: Why can @Transactional fail during self-invocation?**

Because the transaction advice is applied through the proxy and the internal call bypasses it.

**Q: Is Spring AOP the same as AspectJ?**

No. Spring AOP is primarily proxy-based. AspectJ supports more extensive weaving capabilities, including compile-time and load-time weaving.

</details>

## 3. Spring Transactions and Configuration

<details>
<summary><strong>Q12. Explain @Transactional and how it works internally.</strong></summary>

### 1. Naive explanation

A database transaction groups multiple database operations into one logical unit.

If everything succeeds, commit the transaction. If an appropriate failure occurs, roll it back.

### 2. Interview-ready answer

Spring's @Transactional declaratively manages transaction boundaries.

Spring typically applies transaction behavior through AOP proxies.

The transaction interceptor obtains or joins a transaction according to the configured propagation behavior, invokes the method and then commits or rolls back according to the outcome and rollback rules.

### 3. Deep technical understanding

```java
@Service
public class PaymentService {

    private final PaymentRepository repository;

    public PaymentService(PaymentRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void createPayment(Payment payment) {
        repository.save(payment);
    }
}
```

Conceptual execution:

```text
Caller
  |
  v
Spring Proxy
  |
  v
Transaction Interceptor
  |
  v
Begin / Join Transaction
  |
  v
Target Method
  |
  v
Repository Operations
  |
  v
Commit or Rollback
```

Important default behavior:

- RuntimeException: rollback by default.
- Error: rollback by default.
- Checked exceptions: no rollback by default unless configured.
- Exceptions caught and swallowed inside the method may not trigger rollback automatically.

### Follow-up questions

**Q: Does @Transactional work on private methods?**

In standard proxy-based transaction management, private methods are not intercepted through the usual proxy mechanism.

**Q: Does @Transactional work on self-invocation?**

Not through the standard proxy-based approach.

**Q: Can @Transactional be used on a controller?**

Technically possible, but transaction boundaries are generally better placed in the service layer.

</details>

<details>
<summary><strong>Q13. Explain Spring transaction propagation.</strong></summary>

### 1. Naive explanation

Propagation determines what happens when a transactional method calls another transactional method.

Should the second method join the existing transaction or start a separate one?

### 2. Interview-ready answer

Important propagation types:

| Propagation | Behavior |
|---|---|
| REQUIRED | Join existing transaction or create one |
| REQUIRES_NEW | Suspend existing transaction and create a new one |
| SUPPORTS | Join if one exists; otherwise run without a transaction |
| MANDATORY | Require an existing transaction |
| NOT_SUPPORTED | Suspend existing transaction and run without one |
| NEVER | Fail if a transaction exists |
| NESTED | Use a nested transaction where supported, often with savepoints |

### 3. Deep technical understanding

Example:

```java
@Transactional
public void processOrder() {
        saveOrder();
        auditService.writeAudit();
        }
```

If both methods use REQUIRED, they normally participate in the same transaction.

If the audit method uses REQUIRES_NEW, Spring suspends the outer transaction and runs the audit transaction independently.

Important trade-off: REQUIRES_NEW can consume another database connection while the outer transaction is suspended.

### Follow-up questions

**Q: What is the difference between REQUIRED and REQUIRES_NEW?**

REQUIRED joins an existing transaction. REQUIRES_NEW creates an independent transaction.

**Q: Does NESTED always work?**

No. It depends on the transaction manager and underlying savepoint support.

**Q: Can REQUIRES_NEW cause connection pool exhaustion?**

Yes, especially with many concurrent outer transactions each requesting another connection.

</details>

<details>
<summary><strong>Q14. Explain transaction isolation levels.</strong></summary>

### 1. Naive explanation

Isolation determines how concurrent database transactions interact.

Higher isolation generally provides stronger guarantees but may reduce concurrency.

### 2. Interview-ready answer

The common JDBC isolation levels are:

- READ_UNCOMMITTED
- READ_COMMITTED
- REPEATABLE_READ
- SERIALIZABLE

They control which effects of concurrent transactions are visible.

### 3. Deep technical understanding

Common anomalies:

**Dirty read**

A transaction reads data another transaction has not committed.

**Non-repeatable read**

A row read twice by the same transaction returns different committed values.

**Phantom read**

Repeating a query returns a different set of rows because another transaction inserted or deleted matching rows.

| Isolation level | Dirty reads | Non-repeatable reads | Phantom reads |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Depends on database semantics |
| Serializable | Prevented | Prevented | Prevented |

PostgreSQL uses MVCC and implements READ UNCOMMITTED as READ COMMITTED. PostgreSQL REPEATABLE READ also provides stronger snapshot behavior than the minimum SQL standard guarantees, while SERIALIZABLE uses Serializable Snapshot Isolation.

### Follow-up questions

**Q: Which isolation level does PostgreSQL use by default?**

READ COMMITTED.

**Q: Does higher isolation always mean better application correctness?**

Not automatically. It can introduce more contention, serialization failures or retries. The application must be designed for the selected semantics.

**Q: What is optimistic locking?**

A mechanism that detects conflicting updates, often using a version column.

</details>

<details>
<summary><strong>Q15. How do you externalize configuration in Spring Boot?</strong></summary>

### 1. Naive explanation

Applications should not hardcode environment-specific values such as database URLs or API endpoints.

Externalized configuration lets the same application artifact run in different environments.

### 2. Interview-ready answer

Spring Boot supports configuration through:

- application.properties.
- application.yml.
- Environment variables.
- Command-line arguments.
- Profile-specific configuration.
- External configuration sources.
- Configuration properties classes.

### 3. Deep technical understanding

Example:

```yaml
payment:
  service:
    timeout: 3s
    retry-count: 3
```

Bind configuration:

```java
@ConfigurationProperties(prefix = "payment.service")
public record PaymentProperties(
        Duration timeout,
        int retryCount
) {}
```

Enable configuration properties:

```java
@Configuration
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentConfiguration {
}
```

Use environment variables for deployment-specific values.

Do not store production secrets directly in source-controlled configuration files.

### Follow-up questions

**Q: Difference between @Value and @ConfigurationProperties?**

@Value is useful for individual property injection. @ConfigurationProperties provides structured, type-safe binding and validation for groups of properties.

**Q: How do profiles work?**

Profiles activate environment-specific configuration and bean definitions, such as local, test and production.

**Q: How should secrets be stored?**

Use a secrets manager or secure platform integration, with least-privilege access and rotation.

</details>

## 4. Spring Security

<details>
<summary><strong>Q16. Explain Spring Security authentication and authorization.</strong></summary>

### 1. Naive explanation

Authentication answers: Who are you?

Authorization answers: What are you allowed to do?

For example, a user may successfully log in but still not have permission to access an administrator endpoint.

### 2. Interview-ready answer

Spring Security provides an authentication and authorization framework.

Authentication verifies credentials or tokens and establishes the authenticated principal.

Authorization evaluates whether that principal has the required authority to access a URL or execute a method.

Spring Security commonly integrates through a Servlet filter chain.

### 3. Deep technical understanding

```text
HTTP Request
     |
     v
Security Filter Chain
     |
     v
Authentication Filter
     |
     v
AuthenticationManager
     |
     v
AuthenticationProvider
     |
     v
UserDetailsService / Token Validation
     |
     v
SecurityContext
     |
     v
Authorization Decision
     |
     v
Controller
```

Important components:

- SecurityFilterChain.
- AuthenticationManager.
- AuthenticationProvider.
- UserDetailsService.
- PasswordEncoder.
- SecurityContextHolder.
- AuthorizationManager.

### 4. Practical configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfiguration {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/public/**").permitAll()
                        .requestMatchers("/admin/**").hasRole("ADMIN")
                        .anyRequest().authenticated()
                )
                .httpBasic(Customizer.withDefaults())
                .build();
    }
}
```

This is a simplified example. Production authentication should be selected based on the application architecture and threat model.

### Follow-up questions

**Q: What is the SecurityContext?**

It stores the current security-related information, commonly including the authenticated principal.

**Q: What is the difference between roles and authorities?**

Authorities represent granted permissions. Role-based checks conventionally use a ROLE_ prefix.

**Q: Is authentication enough to secure an application?**

No. Authorization, input validation, secure session/token handling and appropriate security controls are also required.

</details>

<details>
<summary><strong>Q17. Explain JWT authentication in Spring Boot.</strong></summary>

### 1. Naive explanation

JWT is a token format that can carry signed claims about a user.

After successful authentication, a server may issue a token. The client sends it with later requests.

### 2. Interview-ready answer

A JSON Web Token commonly contains:

- Header.
- Payload.
- Signature.

The server validates the signature and relevant claims before accepting the token.

JWTs are commonly used with OAuth 2.0 and OpenID Connect architectures, but JWT itself is a token format, not a complete authentication protocol.

### 3. Deep technical understanding

Typical flow:

```text
Client
  |
  | Login
  v
Authentication Service
  |
  | Validate Credentials
  v
Issue Access Token
  |
  v
Client Stores Token
  |
  | Authorization: Bearer <token>
  v
API Gateway / Resource Server
  |
  v
Validate Signature, Issuer,
Audience and Expiration
  |
  v
Authorize Request
```

Important security considerations:

- Short-lived access tokens.
- Secure refresh-token handling.
- Validate issuer and audience.
- Validate expiration and not-before claims.
- Use appropriate signing algorithms.
- Protect signing keys.
- Never put secrets in the JWT payload.
- Do not trust unsigned or incorrectly validated tokens.

JWT payloads are generally encoded, not encrypted.

### Follow-up questions

**Q: Can a JWT be revoked immediately?**

A self-contained token may remain valid until expiration unless the system uses revocation mechanisms, token introspection or a denylist.

**Q: What happens if a JWT signing key is compromised?**

Tokens signed with that key may become untrustworthy. Rotate keys, reject compromised keys and investigate affected sessions.

**Q: Should every microservice validate JWT independently?**

A resource server can validate tokens independently using trusted signing keys and issuer metadata. Centralized gateways can add protection but should not replace necessary service-level authorization.

</details>

<details>
<summary><strong>Q18. Explain OAuth 2.0 and OpenID Connect.</strong></summary>

### 1. Naive explanation

OAuth 2.0 allows an application to obtain limited access to resources.

OpenID Connect adds an identity layer so clients can authenticate users.

### 2. Interview-ready answer

OAuth 2.0 is an authorization framework.

OpenID Connect (OIDC) is an identity layer built on top of OAuth 2.0.

Common OAuth 2.0 flows include:

- Authorization Code with PKCE.
- Client Credentials.
- Device Authorization Grant.

For user authentication in modern applications, Authorization Code with PKCE is commonly recommended for public clients.

### 3. Deep technical understanding

**Authorization Code with PKCE**

1. Client initiates authorization.
2. User authenticates with the identity provider.
3. User grants requested consent.
4. Authorization server returns an authorization code.
5. Client exchanges the code with the verifier.
6. Client receives tokens.
7. Client accesses protected resources.

**Client Credentials**

Used for machine-to-machine access when a confidential client authenticates as itself.

Important distinction:

- Access token: used to access protected resources.
- ID token: communicates authentication information to the OIDC client.
- Refresh token: used to obtain new tokens when allowed.

### Follow-up questions

**Q: What is the difference between OAuth and JWT?**

OAuth is an authorization framework. JWT is a token format. OAuth access tokens may be JWTs or opaque tokens.

**Q: What is PKCE?**

Proof Key for Code Exchange. It protects authorization-code flows against code interception by requiring a verifier during token exchange.

**Q: Should an API accept an ID token as an access token?**

No. An ID token is intended for the client to establish authentication information. APIs should validate and accept access tokens according to their authorization contract.

</details>

# 5. Integrated Spring Boot Production Scenarios

<details>
<summary><strong>Scenario 1. @Transactional catches an exception and partially commits data.</strong></summary>

### Problem

A service saves two records, encounters an exception and catches it without rethrowing.

The transaction commits even though the business operation failed.

### Answer

Spring's transaction interceptor sees normal method completion if the exception is swallowed. By default, caught exceptions do not automatically mark the transaction rollback-only.

Fix by propagating the failure or explicitly marking rollback-only when appropriate.

Also inspect checked-exception rollback rules.

</details>

<details>
<summary><strong>Scenario 2. @Transactional does not work when one method calls another method in the same class.</strong></summary>

### Problem

A method calls another method annotated with @Transactional, but no new transaction behavior is observed.

### Answer

Proxy-based Spring transaction management intercepts calls passing through the proxy.

Self-invocation bypasses the proxy.

Possible solutions:

- Move the transactional method into another Spring bean.
- Redesign transaction boundaries.
- Use an appropriate programmatic transaction mechanism where justified.

Avoid treating self-injection as the default design solution.

</details>

<details>
<summary><strong>Scenario 3. A singleton Spring bean stores the current user's information in an instance variable.</strong></summary>

### Problem

Multiple requests are processed concurrently.

One request may overwrite another request's user information.

### Answer

Spring singleton beans are shared by all request threads.

Avoid storing request-specific mutable data in singleton instance fields.

Use method parameters, local variables and appropriate request context.

</details>

<details>
<summary><strong>Scenario 4. An API accepts duplicate payment requests.</strong></summary>

### Problem

A client retries after a timeout. The original payment may already have succeeded.

### Answer

Use an idempotency key.

Persist the key with a unique database constraint and associate it with the processing result.

Repeated requests using the same key should return the previously recorded result rather than execute the payment again.

Do not rely only on an in-memory cache for financial idempotency.

</details>

<details>
<summary><strong>Scenario 5. An API becomes slow after adding a new external service call.</strong></summary>

### Problem

A Spring Boot controller calls three downstream services sequentially.

One downstream service becomes slow.

### Answer

Investigate:

- Request latency by dependency.
- Connection-pool usage.
- Thread-pool utilization.
- Timeout settings.
- Retry amplification.
- Circuit-breaker state.

Consider bounded concurrency for independent calls, sensible timeouts and resilience patterns.

Avoid unlimited retries or unbounded asynchronous task creation.

</details>

<details>
<summary><strong>Scenario 6. How would you secure a Spring Boot microservice?</strong></summary>

### Answer

Use layered security:

1. TLS for transport.
2. Authentication through a trusted identity provider.
3. Authorization at API and service boundaries.
4. Method-level security for sensitive operations.
5. Input validation.
6. Secure secret storage.
7. Safe error handling.
8. Audit logging.
9. Rate limiting.
10. Dependency and vulnerability management.

For machine-to-machine communication, use an appropriate OAuth 2.0 client-credentials flow or workload identity mechanism.

</details>

# 6. Additional Follow-up Topics to Master

1. Spring BeanFactory vs ApplicationContext.
2. BeanFactoryPostProcessor vs BeanPostProcessor.
3. JDK dynamic proxy vs CGLIB proxy.
4. Spring transaction proxy internals.
5. Transaction synchronization.
6. Read-only transactions and their limitations.
7. Transaction propagation and connection pool impact.
8. Spring MVC vs WebFlux.
9. RestClient vs WebClient.
10. RestTemplate and its maintenance status.
11. Servlet Filter vs HandlerInterceptor.
12. HandlerMethodArgumentResolver.
13. Spring validation and custom validators.
14. Spring Boot Actuator and health indicators.
15. Graceful application shutdown.
16. Spring Security filter ordering.
17. CSRF and CORS.
18. Stateless versus stateful authentication.
19. OAuth 2.0 token introspection.
20. Method-level authorization with @PreAuthorize.

# 7. Interview Revision Checklist

- [ ] Q1 Spring Framework vs Spring Boot
- [ ] Q2 IoC and Dependency Injection
- [ ] Q3 Spring Bean lifecycle
- [ ] Q4 Bean scopes
- [ ] Q5 Auto-configuration
- [ ] Q6 Spring MVC request lifecycle
- [ ] Q7 @Controller vs @RestController
- [ ] Q8 PUT vs PATCH
- [ ] Q9 REST API design
- [ ] Q10 Global exception handling
- [ ] Q11 Spring AOP and proxies
- [ ] Q12 @Transactional internals
- [ ] Q13 Transaction propagation
- [ ] Q14 Isolation levels
- [ ] Q15 Externalized configuration
- [ ] Q16 Authentication vs authorization
- [ ] Q17 JWT authentication
- [ ] Q18 OAuth 2.0 vs OpenID Connect
- [ ] Scenario 1 Transaction rollback
- [ ] Scenario 2 Self-invocation
- [ ] Scenario 3 Singleton mutable state
- [ ] Scenario 4 Payment idempotency
- [ ] Scenario 5 Slow downstream dependency
- [ ] Scenario 6 Microservice security

---

# 8. Senior-Level Interview Takeaway

A mid-level developer might answer:

"Spring Boot automatically creates beans, and @Transactional manages database transactions."

A stronger senior-level answer is:

"Spring Boot uses conditional auto-configuration to register infrastructure beans based on the classpath, existing beans and configuration. Dependency injection is managed by the application context. Many Spring features, including declarative transactions and AOP, use proxies. Therefore, proxy boundaries, bean lifecycle, transaction propagation and exception rollback rules directly affect application behavior. I design service boundaries and transaction scopes carefully, especially when integrating databases with external services."

The goal is to demonstrate that you understand not just the annotations, but the runtime behavior behind them.
