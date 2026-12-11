# 17 — Testing: Unit, Integration, Contract & Performance Testing

**Filename:** `17-testing.md`

**Scope:** 12 senior Java backend interview topics

---

## Q1. Explain the Test Pyramid. What types of tests should a backend application have?

<details>
<summary>Q1. Explain the Test Pyramid. What types of tests should a backend application have?</summary>

### 1. Interview-ready answer

The Test Pyramid is a model for organizing automated tests by scope and execution cost.

It generally recommends:

1. **Unit tests:** Many fast tests that verify individual classes or functions.
2. **Integration tests:** Fewer tests that verify interactions between components, databases, messaging systems, and frameworks.
3. **End-to-end tests:** A smaller number of tests that validate complete business workflows through the application.

The goal is fast feedback, reliable coverage of important behavior, and confidence that components work together.

### 2. Simple explanation

Think about testing an order service:

- Unit test: Does the service calculate the order total correctly?
- Integration test: Does saving an order actually persist it in PostgreSQL?
- End-to-end test: Can a customer place an order and receive the expected response?

### 3. Technical deep dive

```text
             /\
            /  \
           / E2E\       Few, slower
          /------\
         /        \
        /Integration\   Some
       /--------------\
      /                \
     /   Unit Tests     \ Many, fast
    /____________________\
```

Example technology choices:

| Test level   | Typical tools                    |
| ------------ | -------------------------------- |
| Unit         | JUnit 5, Mockito, AssertJ        |
| Spring slice | @WebMvcTest, @DataJpaTest        |
| Integration  | Spring Boot Test, Testcontainers |
| Contract     | Pact, Spring Cloud Contract      |
| End-to-end   | REST Assured, Playwright         |
| Performance  | JMeter, Gatling                  |

A practical backend testing strategy might include:

- Unit tests for business rules and edge cases.
- Repository tests against a real PostgreSQL instance.
- API tests for HTTP status codes, validation, and serialization.
- Kafka integration tests for event publishing and consumption.
- Contract tests for independently deployed services.
- A small number of critical end-to-end workflows.

### 4. Production considerations

Do not optimize only for test count or code coverage.

A large suite of brittle tests can be less valuable than a smaller suite that reliably protects business-critical behavior.

Keep tests:

- Deterministic.
- Independent.
- Fast enough for frequent execution.
- Focused on observable behavior.
- Meaningful when they fail.

### 5. Follow-up questions

1. **Should unit tests be the majority?** Generally, yes, because they are fast and isolate behavior.
2. **Are integration tests more valuable than unit tests?** Neither is universally more valuable. They detect different categories of defects.
3. **Can end-to-end tests replace integration tests?** No. End-to-end tests are slower and often harder to diagnose.

</details>

---

## Q2. Explain Unit Testing vs Integration Testing vs Contract Testing.

<details>
<summary>Q2. Explain Unit Testing vs Integration Testing vs Contract Testing.</summary>

### 1. Interview-ready answer

- **Unit testing** verifies a small unit of behavior in isolation.
- **Integration testing** verifies that multiple components work together correctly.
- **Contract testing** verifies that two independently developed services agree on their communication contract.

They complement one another.

### 2. Simple explanation

Imagine Order Service calls Payment Service.

- Unit: Does Order Service handle a payment decline correctly when its dependency returns a decline?
- Integration: Does Order Service correctly persist an order and publish its event?
- Contract: Does Payment Service return the response format that Order Service expects?

### 3. Technical deep dive

**Unit test with Mockito**

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository repository;

    @InjectMocks
    private OrderService service;

    @Test
    void shouldSaveOrder() {
        var order = new Order();

        service.create(order);

        verify(repository).save(order);
    }
}
```

This tests service behavior without starting Spring or connecting to a database.

**Integration test**

```java
@SpringBootTest
class OrderIntegrationTest {

    @Autowired
    private OrderService service;

    @Autowired
    private OrderRepository repository;

    @Test
    void shouldPersistOrder() {
        var order = service.create(new Order());

        assertTrue(repository.existsById(order.getId()));
    }
}
```

A complete integration test should use an appropriately configured database, ideally the same database engine as production when database behavior matters.

**Contract test**

A consumer defines what it expects from a provider. The provider verifies that it satisfies those expectations.

For example:

```text
Order Service (consumer)
        |
        | Expected contract:
        | POST /payments
        | Request: amount, currency
        | Response: paymentId, status
        v
Payment Service (provider)
```

Tools include Pact and Spring Cloud Contract.

### 4. Production considerations

- Mock external dependencies in unit tests, not every internal class.
- Use real infrastructure in integration tests when behavior depends on it.
- Contract tests reduce surprises when services deploy independently.
- Contract tests do not prove that every production workflow works end to end.

### 5. Follow-up questions

1. **Why not mock the repository in every test?** Because then you do not verify actual database mapping, SQL, constraints, or transaction behavior.
2. **Does a contract test require both services running?** Not necessarily. Contract artifacts can be generated and verified independently.
3. **What is consumer-driven contract testing?** The consumer defines expectations that the provider must satisfy.

</details>

---

## Q3. Explain Mockito: mock vs spy, @Mock vs @InjectMocks, and @MockBean.

<details>
<summary>Q3. Explain Mockito: mock vs spy, @Mock vs @InjectMocks, and @MockBean.</summary>

### 1. Interview-ready answer

Mockito is a Java mocking framework used to isolate units under test by replacing dependencies with controlled test doubles.

- `@Mock` creates a mock object.
- `@Spy` wraps a real object and allows selected methods to be stubbed.
- `@InjectMocks` creates the object under test and attempts to inject its mock dependencies.
- Spring's `@MockitoBean` replaces a bean in the application context with a Mockito mock in modern Spring Framework testing. Older Spring Boot projects commonly use the deprecated `@MockBean`.

### 2. Simple explanation

Suppose OrderService depends on PaymentService.

For a unit test, you don't want to call a real payment provider. You create a mock PaymentService and define what it should return.

### 3. Technical deep dive

**Mock**

```java
@Mock
PaymentService paymentService;

@Test
void shouldHandlePaymentDecline() {
    when(paymentService.pay(any()))
            .thenReturn(PaymentResult.declined());

    // Invoke service and assert the result.
}
```

**Spy**

```java
@Spy
private OrderValidator validator =
        new OrderValidator();
```

A spy calls real methods by default unless behavior is stubbed.

Be careful: `when(spy.method())` can invoke the real method during stubbing. `doReturn(...).when(spy).method()` avoids that for appropriate cases.

**@InjectMocks**

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    OrderRepository repository;

    @Mock
    PaymentService paymentService;

    @InjectMocks
    OrderService orderService;
}
```

Mockito attempts constructor, setter, or field injection. Constructor injection is generally the clearest design.

**Spring context mock**

```java
@SpringBootTest
class OrderServiceSpringTest {

    @MockitoBean
    PaymentService paymentService;
}
```

Use a Spring-context mock when the test needs the Spring application context but one collaborator should be replaced.

For a plain unit test, avoid starting Spring just to create mocks.

### 4. Important pitfalls

- Over-mocking makes tests verify implementation details rather than behavior.
- A spy can execute real code unexpectedly.
- `@InjectMocks` is not Spring dependency injection.
- Do not mock value objects or simple collections unnecessarily.
- Verify interactions only when the interaction itself matters to the behavior.

### 5. Follow-up questions

1. **Mock vs Spy?** A mock is fully controlled; a spy wraps a real object and calls real methods by default.
2. **When would you use @MockitoBean?** When a Spring test needs to replace a bean in the application context.
3. **Should every method call be verified?** No. Prefer asserting observable outcomes unless interaction verification is important.

</details>

---

## Q4. How do you test Spring Boot REST APIs using @WebMvcTest and MockMvc?

<details>
<summary>Q4. How do you test Spring Boot REST APIs using @WebMvcTest and MockMvc?</summary>

### 1. Interview-ready answer

`MockMvc` tests Spring MVC request handling without starting a real HTTP server.

`@WebMvcTest` loads a focused MVC test slice, typically including controllers, filters, converters, validation, and MVC configuration.

It is useful for testing:

- Request mapping.
- JSON serialization and deserialization.
- Bean validation.
- HTTP status codes.
- Exception handling.
- Controller interactions with mocked dependencies.

### 2. Simple explanation

Instead of deploying the application and making a real network request, MockMvc simulates an HTTP request through Spring MVC.

### 3. Technical deep dive

Example controller:

```java
@RestController
@RequestMapping("/api/orders")
class OrderController {

    private final OrderService service;

    OrderController(OrderService service) {
        this.service = service;
    }

    @PostMapping
    ResponseEntity<OrderResponse> create(
            @Valid @RequestBody CreateOrderRequest request) {

        var response = service.create(request);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(response);
    }
}
```

Test:

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockitoBean
    OrderService orderService;

    @Test
    void shouldCreateOrder() throws Exception {
        when(orderService.create(any()))
                .thenReturn(new OrderResponse("order-123"));

        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {
                      "customerId": "customer-123"
                    }
                    """))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id")
                        .value("order-123"));
    }
}
```

### 4. What should you test?

- Valid request → expected response.
- Invalid request → 400 Bad Request.
- Missing required field → validation error.
- Unknown resource → 404 Not Found.
- Business conflict → appropriate 409 response.
- Unexpected exception → standardized 500 response without leaking internal details.

### 5. Follow-up questions

1. **@WebMvcTest vs @SpringBootTest?** MVC slice vs full application context.
2. **Does MockMvc start a real server?** No. It executes through Spring MVC's test infrastructure.
3. **How do you test security?** Include the relevant security configuration and use Spring Security test support such as `@WithMockUser` or request post-processors.

</details>

---

## Q5. How do you test Spring Data JPA repositories using @DataJpaTest?

<details> <summary>Q5. How do you test Spring Data JPA repositories using @DataJpaTest?</summary>

### 1. Interview-ready answer

`@DataJpaTest` loads a focused JPA test slice, including entity mappings and Spring Data repositories.

It is useful for validating:

- Entity mappings.
- Derived queries.
- JPQL and native queries.
- Relationships.
- Constraints.
- Persistence behavior.

By default, tests are transactional and roll back after each test.

### 2. Simple explanation

A mocked repository test only checks how your service interacts with a mock. It does not prove that your query works against a database.

`@DataJpaTest` verifies actual persistence behavior.

### 3. Technical deep dive

```java
@DataJpaTest
class OrderRepositoryTest {

    @Autowired
    OrderRepository repository;

    @Test
    void shouldFindOrdersByStatus() {
        var order = new Order();
        order.setStatus(OrderStatus.OPEN);

        repository.saveAndFlush(order);

        var results =
                repository.findByStatus(OrderStatus.OPEN);

        assertEquals(1, results.size());
    }
}
```

**Important: database choice**

Spring Boot may configure an embedded database if one is available. That can hide PostgreSQL-specific differences.

For PostgreSQL-specific behavior, use Testcontainers or explicitly configure the test datasource.

**Flush and clear**

JPA's persistence context can make a test pass without proving that the database contains the expected state.

Use:

```java
repository.saveAndFlush(order);
entityManager.clear();
```

Then reload the entity to verify database persistence rather than merely reading the same managed instance.

### 4. Production considerations

Test:

- Lazy/eager relationships.
- Unique constraints.
- Optimistic locking.
- Pagination and sorting.
- Native queries.
- Database-specific functions.
- Transaction boundaries.

Remember that an in-memory database may not behave exactly like PostgreSQL.

### 5. Follow-up questions

1. **Why does @DataJpaTest roll back?** It uses test-managed transactions to isolate tests.
2. **Why call flush()?** To force pending persistence operations to execute against the database.
3. **Why clear the persistence context?** To avoid retrieving an already-managed entity and accidentally bypassing database verification.

</details>

---

## Q6. What is Testcontainers? Why use it for PostgreSQL, Kafka, and Redis tests?

<details> <summary>Q6. What is Testcontainers? Why use it for PostgreSQL, Kafka, and Redis tests?</summary>

### 1. Interview-ready answer

Testcontainers is a testing library that provisions disposable infrastructure using containers.

It allows integration tests to run against real services such as PostgreSQL, Kafka, Redis, and other databases or middleware.

It reduces the gap between test infrastructure and production infrastructure.

### 2. Simple explanation

Instead of mocking PostgreSQL or relying on an in-memory database, your test starts a real PostgreSQL container, executes tests, and removes the container afterward.

### 3. Technical deep dive

Example PostgreSQL test:

```java
@Testcontainers
@DataJpaTest
class OrderRepositoryContainerTest {

    @Container
    static PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void configure(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url",
                postgres::getJdbcUrl);
        registry.add("spring.datasource.username",
                postgres::getUsername);
        registry.add("spring.datasource.password",
                postgres::getPassword);
    }
}
```

A complete setup also needs the appropriate Testcontainers dependencies and PostgreSQL JDBC driver.

For Kafka and Redis, use the corresponding Testcontainers modules or compatible container images.

### 4. Production considerations

Advantages:

- Real database engine.
- Real SQL and constraints.
- More realistic transaction behavior.
- Better confidence in integration behavior.
- Repeatable infrastructure configuration.

Trade-offs:

- Container startup adds time.
- CI runners need container support.
- Image versions should be pinned.
- Tests must clean up data and avoid shared-state collisions.
- Reuse can improve speed but must not compromise isolation.

Testcontainers does not automatically reproduce production scale, network failures, or every cloud-specific behavior.

### 5. Follow-up questions

1. **Why not H2 instead of PostgreSQL?** H2 may differ in SQL dialect, locking, indexes, types, and transaction behavior.
2. **Can Testcontainers run in CI/CD?** Yes, provided the runner supports the required container runtime or compatible execution environment.
3. **Should every unit test start a container?** No. Use containers for integration tests where real infrastructure behavior matters.

</details>

---

## Q7. How do you test Kafka producers and consumers?

<details>
<summary>Q7. How do you test Kafka producers and consumers?</summary>

### 1. Interview-ready answer

Kafka testing should cover both application behavior and integration with the broker.

A useful strategy includes:

- Unit tests for event mapping and business logic.
- Producer tests verifying the correct topic, key, headers, and payload.
- Consumer tests verifying processing and error handling.
- Integration tests using a real Kafka broker.
- Tests for duplicate delivery, retries, ordering, and serialization.

### 2. Simple explanation

For an order event:

- Producer test: Did we publish the correct `OrderCreated` event?
- Consumer test: Does the inventory consumer reserve stock when it receives the event?
- Integration test: Can the application actually send and receive the event through Kafka?

### 3. Technical deep dive

**Unit test the consumer's business logic**

Keep business processing separate from Kafka listener mechanics:

```java
@Component
class OrderEventHandler {

    void handle(OrderCreated event) {
        // Validate and process event
    }
}

@Component
class OrderListener {

    private final OrderEventHandler handler;

    OrderListener(OrderEventHandler handler) {
        this.handler = handler;
    }

    @KafkaListener(
        topics = "orders",
        groupId = "inventory-service")
    void consume(OrderCreated event) {
        handler.handle(event);
    }
}
```

Test `OrderEventHandler` directly with JUnit.

**Integration test**

Use a real Kafka container and publish an event through the application producer. Verify the consumer's observable outcome, such as a database record or a downstream event.

Avoid arbitrary sleeps such as `Thread.sleep(5000)` as the main synchronization strategy. Use polling assertions with a bounded timeout.

### 4. Critical scenarios to test

- Correct topic and partition key.
- Serialization/deserialization failures.
- Duplicate messages.
- Retry and dead-letter behavior.
- Consumer restart and offset behavior.
- Idempotency.
- Ordering for events with the same key.
- Database failure during processing.
- Rebalancing and partition assignment where relevant.

**Important:** A test that confirms a producer method was called does not prove that the message was durably delivered or correctly consumed.

### 5. Follow-up questions

1. **How do you test duplicate messages?** Publish the same event more than once and verify that the business outcome is applied only once.
2. **How do you test retries?** Force a controlled failure and verify retry count, backoff behavior, and eventual recovery or dead-letter routing.
3. **How do you test ordering?** Publish events with the same key and verify processing order under the configured partitioning and consumer behavior.

</details>

---

## Q8. How do you test concurrent code and avoid flaky tests?

<details>
<summary>Q8. How do you test concurrent code and avoid flaky tests?</summary>

### 1. Interview-ready answer

Concurrent code should be tested for correctness under competing execution, not just for successful execution in a single thread.

Important concerns include:

- Race conditions.
- Visibility problems.
- Atomicity.
- Deadlocks.
- Lost updates.
- Ordering assumptions.
- Thread safety.

Tests should coordinate threads explicitly and assert invariants rather than relying on timing.

### 2. Simple explanation

Suppose two threads withdraw money from the same account simultaneously.

A test should verify that the final balance is correct and that an invalid negative balance cannot occur.

### 3. Technical deep dive

Example using `CountDownLatch`:

```java
@Test
void shouldHandleConcurrentRequests() throws Exception {
    int workers = 10;

    var ready = new CountDownLatch(workers);
    var start = new CountDownLatch(1);
    var done = new CountDownLatch(workers);

    var executor = Executors.newFixedThreadPool(workers);

    try {
        for (int i = 0; i < workers; i++) {
            executor.submit(() -> {
                ready.countDown();

                try {
                    start.await();
                    // Invoke the operation under test.
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    done.countDown();
                }
            });
        }

        assertTrue(ready.await(5, TimeUnit.SECONDS));
        start.countDown();

        assertTrue(done.await(10, TimeUnit.SECONDS));

        // Assert the final business invariant.
    } finally {
        executor.shutdownNow();
    }
}
```

The two latches coordinate readiness and simultaneous release. The test should assert a meaningful final invariant rather than merely checking that threads completed.

### 4. Avoid flaky tests

- Avoid arbitrary sleeps.
- Use latches, barriers, and bounded waits.
- Use deterministic test data.
- Avoid sharing mutable state between unrelated tests.
- Ensure executors and resources are shut down.
- Use timeouts to detect hangs.
- Repeat stress tests where appropriate.

For advanced concurrency testing, tools such as JCStress can explore Java Memory Model outcomes that ordinary JUnit tests may miss.

### 5. Follow-up questions

1. **Can a test prove there is no race condition?** A finite test cannot prove all possible schedules are safe. Combine tests, code reasoning, static analysis, and stress testing.
2. **CountDownLatch vs CyclicBarrier?** A latch is one-shot; a barrier can be reused across phases.
3. **How do you test deadlocks?** Create controlled concurrent operations, use bounded timeouts, and capture thread dumps when a test hangs.

</details>

---

## Q9. Explain TDD vs BDD.

<details>
<summary>Q9. Explain TDD vs BDD.</summary>

### 1. Interview-ready answer

**Test-Driven Development (TDD)** is a development approach in which tests guide implementation through a repeated Red-Green-Refactor cycle.

**Behavior-Driven Development (BDD)** describes expected system behavior using examples and a shared language understood by developers, testers, and business stakeholders.

TDD focuses on development design and correctness; BDD focuses on specifying behavior collaboratively.

### 2. Simple explanation

TDD:

1. Write a failing test.
2. Write the minimum code to pass.
3. Refactor.
4. Repeat.

BDD:

- Given a customer has sufficient funds.
- When the customer makes a valid withdrawal.
- Then the balance decreases by the withdrawal amount.

### 3. Technical deep dive

**TDD example**

```java
@Test
void shouldRejectNegativeWithdrawal() {
    var account = new BankAccount(
            new BigDecimal("100.00"));

    assertThrows(
        IllegalArgumentException.class,
        () -> account.withdraw(new BigDecimal("-10.00"))
    );
}
```

Write the test first, implement the rule, then refactor.

**BDD example**

```gherkin
Feature: Account withdrawal

  Scenario: Successful withdrawal
    Given an account has a balance of 100
    When the customer withdraws 30
    Then the remaining balance should be 70
```

Tools such as Cucumber can automate executable specifications.

### 4. Production considerations

- TDD is not about writing tests after implementation.
- BDD is not simply writing Gherkin files; collaboration on examples is central.
- Avoid excessive UI-level BDD scenarios that duplicate lower-level tests.
- Use examples that describe business outcomes rather than implementation details.

### 5. Follow-up questions

1. **Can TDD and BDD be combined?** Yes. BDD can define expected behavior while TDD guides implementation.
2. **Does TDD guarantee bug-free software?** No. It improves feedback and design but cannot guarantee correctness.
3. **When is BDD useful?** When business rules are complex or multiple stakeholders need a shared understanding of expected behavior.

</details>

---

## Q10. What is Consumer-Driven Contract Testing? Explain Pact and Spring Cloud Contract.

<details>
<summary>Q10. What is Consumer-Driven Contract Testing? Explain Pact and Spring Cloud Contract.</summary>

### 1. Interview-ready answer

Consumer-driven contract testing verifies that a provider service satisfies the expectations of its consumers.

The consumer defines the interactions it relies on. The provider verifies that it can fulfill those interactions.

Pact and Spring Cloud Contract are commonly used tools.

### 2. Simple explanation

Order Service expects Payment Service to return:

```json
{
  "paymentId": "p-123",
  "status": "APPROVED"
}
```

If Payment Service changes `status` to an incompatible structure, Order Service may fail even though Payment Service's own tests pass.

A contract test detects this compatibility problem before deployment.

### 3. Technical deep dive

```text
Consumer Test
     |
     | Defines expected interaction
     v
Contract Artifact
     |
     | Provider verification
     v
Provider Test
```

**Pact**

- Consumer tests generate a contract.
- Provider verification checks the provider against it.
- A broker can store contracts and verification results.
- Deployment pipelines can check compatibility between versions.

**Spring Cloud Contract**

- Contracts can be defined using DSL or supported contract formats.
- Provider-side tests and stubs can be generated.
- Useful for Spring-based service ecosystems.

### 4. Production considerations

- Version and publish contracts.
- Verify all relevant consumer contracts before provider deployment.
- Keep contracts focused on behavior consumers actually rely on.
- Handle optional fields and backward-compatible evolution deliberately.
- Do not expose internal implementation details as contract requirements.

Contract tests complement, rather than replace, integration and end-to-end tests.

### 5. Follow-up questions

1. **Who owns the contract?** Consumer-driven contracts begin with consumer expectations, while provider verification establishes whether they are fulfilled.
2. **Can contracts test Kafka events?** Yes. Messaging interactions and event payloads can also be contract-tested.
3. **Do contracts guarantee runtime availability?** No. They verify compatibility, not infrastructure reliability or production availability.

</details>

---

## Q11. What is code coverage? Does 100% coverage mean the application is well tested?

<details>
<summary>Q11. What is code coverage? Does 100% coverage mean the application is well tested?</summary>

### 1. Interview-ready answer

Code coverage measures which parts of the code execute during tests.

Common metrics include:

- Line coverage.
- Branch coverage.
- Instruction coverage.
- Method coverage.

Coverage is useful for identifying untested code, but high coverage does not guarantee meaningful assertions or correct behavior.

### 2. Simple explanation

A test may execute a method without checking whether it returns the correct result.

The line is covered, but the behavior may still be wrong.

### 3. Technical deep dive

Consider:

```java
int calculateDiscount(int amount) {
    if (amount > 100) {
        return 10;
    }
    return 0;
}
```

A test that only uses `amount = 200` executes one branch.

Branch coverage requires tests for both:

- `amount > 100`
- `amount <= 100`

Even 100% branch coverage does not prove that the logic is correct for every possible input.

Tools:

- JaCoCo for Java coverage.
- SonarQube for code quality analysis and coverage reporting.
- Mutation testing tools such as PIT to evaluate whether tests detect injected defects.

### 4. What makes a test meaningful?

- Assertions validate expected behavior.
- Boundary conditions are covered.
- Failure paths are tested.
- Business invariants are verified.
- Tests fail when relevant behavior is broken.

For example, mutation testing can change `>` to `>=` or remove a validation condition. If tests still pass, they may not adequately protect that behavior.

### 5. Follow-up questions

1. **Line vs branch coverage?** Line coverage measures executed lines; branch coverage measures decision outcomes.
2. **What coverage target should a team use?** Set a practical target based on risk and existing quality, not a universal number.
3. **What is mutation testing?** It deliberately introduces small code changes to see whether tests detect them.

</details>

---

## Q12. How do you perform load and performance testing using JMeter or Gatling?

<details>
<summary>Q12. How do you perform load and performance testing using JMeter or Gatling?</summary>

### 1. Interview-ready answer

Performance testing evaluates how an application behaves under expected and unexpected workloads.

Common types include:

- Load testing: Expected traffic.
- Stress testing: Traffic beyond expected capacity.
- Spike testing: Sudden traffic increase.
- Soak testing: Sustained traffic over time.
- Scalability testing: Behavior as resources or instances increase.

JMeter and Gatling can simulate concurrent users and measure response times, throughput, and error rates.

### 2. Simple explanation

Suppose an API normally receives 500 requests per second.

You want to understand:

- Can it sustain that load?
- What happens at 1,000 requests per second?
- Does latency increase?
- Does the database become saturated?
- Do errors or timeouts appear?

### 3. Technical deep dive

A practical test plan:

1. Define the workload and user journeys.
2. Establish a baseline.
3. Warm up the application.
4. Ramp traffic gradually.
5. Hold the target load.
6. Increase load to identify saturation.
7. Observe recovery after traffic decreases.
8. Correlate results with application and infrastructure metrics.

Important metrics:

| Metric              | Meaning                                  |
| ------------------- | ---------------------------------------- |
| Throughput          | Requests processed per second            |
| P50 latency         | Median response time                     |
| P95 latency         | 95% of requests finish within this time  |
| P99 latency         | 99% finish within this time              |
| Error rate          | Failed requests as a proportion of total |
| CPU and memory      | Resource consumption                     |
| DB pool utilization | Database connection pressure             |
| Kafka lag           | Consumer processing delay                |

Example Gatling-style simulation:

```java
// Conceptual Java DSL example
// Exact imports and setup depend on Gatling version.

var scenario = scenario("Order API")
    .exec(
        http("Create order")
            .post("/api/orders")
            .body(StringBody("""
                {"customerId":"customer-123"}
            """))
            .asJson()
    );
```

The workload configuration determines how many virtual users or requests are generated and how quickly load increases.

### 4. Production considerations

- Test with representative data.
- Avoid running load tests against production without explicit safeguards and approval.
- Ensure the load generator itself is not the bottleneck.
- Observe application, database, broker, and infrastructure metrics together.
- Include realistic think times and request distributions.
- Monitor connection pools, thread pools, garbage collection, and downstream dependencies.
- Do not optimize only average latency; tail latency matters.

### 5. Follow-up questions

1. **Why is P99 important?** It reveals slow experiences affecting the tail of requests that averages can hide.
2. **What is the difference between throughput and latency?** Throughput is work completed per unit time; latency is time taken by an individual request.
3. **How do you identify the bottleneck?** Correlate latency and throughput with CPU, memory, thread pools, database connections, query plans, Kafka lag, and distributed traces.

</details>

---

# Document 17 — Senior Interview Review

## Testing strategy for a Spring Boot microservice

```text
                  CI Pipeline
                      |
          +-----------+-----------+
          |           |           |
        Unit       Integration  Contract
        Tests        Tests       Tests
          |           |           |
       JUnit       PostgreSQL   Consumer /
       Mockito     Kafka        Provider
                   Redis        Verification
          |           |           |
          +-----------+-----------+
                      |
                 Build / Deploy
                      |
                Smoke / E2E Tests
                      |
              Performance Testing
```

## Tool selection cheat sheet

| Requirement                 | Recommended tool      |
| --------------------------- | --------------------- |
| Unit testing                | JUnit 5               |
| Mocking                     | Mockito               |
| Assertions                  | AssertJ               |
| MVC testing                 | MockMvc               |
| JPA slice testing           | @DataJpaTest          |
| Spring integration          | @SpringBootTest       |
| Real PostgreSQL/Kafka/Redis | Testcontainers        |
| Consumer-driven contracts   | Pact                  |
| Spring contract testing     | Spring Cloud Contract |
| Coverage                    | JaCoCo                |
| Mutation testing            | PIT                   |
| Load testing                | JMeter / Gatling      |
| Concurrency stress testing  | JCStress              |

## Senior-level scenario questions

1. Unit tests pass, but production SQL fails. What is missing from the test strategy?
2. A test passes locally but fails intermittently in CI. How do you diagnose it?
3. A Kafka consumer works in isolation but processes duplicate events in production. How would you test and fix it?
4. Order Service and Payment Service deploy independently. How do you prevent incompatible API changes?
5. A team has 95% code coverage but frequent production defects. What would you investigate?
6. API P95 latency increases sharply at 1,000 concurrent users. How do you identify the bottleneck?
7. Your integration tests take 25 minutes. How would you improve feedback time without losing confidence?

## Readiness checklist

- [ ] Explain the Test Pyramid and its trade-offs.
- [ ] Write unit tests using JUnit 5 and Mockito.
- [ ] Explain mock vs spy and @Mock vs @InjectMocks.
- [ ] Test REST controllers with MockMvc.
- [ ] Test JPA repositories against PostgreSQL.
- [ ] Use Testcontainers for real infrastructure.
- [ ] Test Kafka producers and consumers.
- [ ] Design deterministic concurrent tests.
- [ ] Explain TDD and BDD.
- [ ] Explain consumer-driven contract testing.
- [ ] Distinguish coverage from test quality.
- [ ] Explain load testing and P95/P99 latency.

## Practical exercise

Build a test suite for your `task-api-lab` application:

1. Unit-test TaskService business rules.
2. Test REST validation and error responses with MockMvc.
3. Test TaskRepository against PostgreSQL using Testcontainers.
4. Test Kafka event publishing and consumption if the messaging flow is implemented.
5. Add a concurrency test for simultaneous task updates.
6. Add an API load test and record throughput, P95, P99, and error rate.

**Suggested next document:** `18-data-platform-snowflake-bigquery-dataproc-pubsub.md` — data platform architecture, warehouse internals, Spark, streaming, and pipeline reliability.
