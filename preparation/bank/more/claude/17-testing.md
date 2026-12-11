# 17 — Testing for Backend Engineers

<details>
<summary><strong>Q1. What is the test pyramid, and what should you test at each level?</strong></summary>

### 1. Naive explanation

Write many small fast tests, fewer medium tests, and very few big slow tests. The shape is a pyramid because speed and stability drop as tests get bigger.

### 2. Deep technical understanding

| Level | Scope | Speed | Count |
|---|---|---|---|
| Unit | One class or function, collaborators mocked | Milliseconds | Many |
| Integration | Component with real DB, broker or HTTP layer | Seconds | Moderate |
| End-to-end | Whole system through the public interface | Slow, flaky | Few |

- Business rules belong in unit tests. Mapping, queries and wiring belong in integration tests.
- The inverted pyramid (mostly E2E) is slow, brittle and hard to debug.
- For microservices, add contract tests between services.

### 3. Interview-ready answer

I put most logic coverage in fast unit tests, verify persistence, messaging and wiring with integration tests on real infrastructure, and keep a small set of end-to-end checks for critical user journeys.

### Follow-up questions

**Q: Where do you test SQL queries?**

In integration tests against a real database, not with mocks.

**Q: Is the pyramid always right?**

For service-heavy backends a "testing trophy" with more integration tests also works. The principle is to keep tests fast and trustworthy.

</details>

<details>
<summary><strong>Q2. What is the difference between unit, integration and contract tests?</strong></summary>

### 1. Naive explanation

Unit tests check one piece alone. Integration tests check pieces working together. Contract tests check that two services agree on how they talk.

### 2. Deep technical understanding

- Unit: isolated, no I/O, deterministic.
- Integration: real collaborators such as a database through Testcontainers.
- Contract: the consumer defines expectations (requests and responses), and the provider verifies it satisfies them in its own build.
- Contract tests catch breaking API changes without needing both services running together.

### 3. Interview-ready answer

Unit tests prove logic, integration tests prove the pieces connect, and contract tests prove service boundaries stay compatible as teams deploy independently.

### Follow-up questions

**Q: Why not just write end-to-end tests across services?**

They are slow, environment-dependent and fail for unrelated reasons, making failures hard to attribute.

</details>

<details>
<summary><strong>Q3. Mockito: mock versus spy, and @Mock versus @MockBean.</strong></summary>

### 1. Naive explanation

A mock is a stand-in that does nothing unless told. A spy wraps a real object and lets you override only parts.

### 2. Deep technical understanding

- `@Mock` (Mockito) creates a plain mock for a unit test with no Spring context.
- `@MockBean` places a mock into the Spring context for slice or integration tests. Newer Spring versions introduce `@MockitoBean` as its replacement.
- Stubbing: `when(x.call()).thenReturn(v)`. For spies use `doReturn(v).when(spy).call()` to avoid executing the real method.
- Verification: `verify(x).call()`, with `ArgumentCaptor` to inspect arguments.
- Over-mocking couples tests to implementation details. Mock boundaries, not internal collaborators.

### 3. Interview-ready answer

I use plain Mockito for unit tests, context-level mock beans only in slice tests, prefer real objects where cheap, and verify behavior and outcomes rather than every internal call.

### Follow-up questions

**Q: When is a spy appropriate?**

Rarely: legacy code where you need to stub one method of a real object. It often signals a design problem.

</details>

<details>
<summary><strong>Q4. How do you test a Spring Boot REST layer with @WebMvcTest and MockMvc?</strong></summary>

### 1. Naive explanation

You start only the web part of the application, send fake HTTP requests, and check status, headers and JSON, without a real server or database.

### 2. Deep technical understanding

- `@WebMvcTest(OrderController.class)` loads controllers, filters, advice and converters only.
- Service dependencies are replaced by mocks.
- `MockMvc` performs requests in-process: `mockMvc.perform(get("/orders/1")).andExpect(status().isOk())`.
- Security: with `spring-security-test`, use `@WithMockUser`, and add CSRF tokens for state-changing requests.
- Test validation errors, exception handlers and serialization contracts here.

### 3. Interview-ready answer

`@WebMvcTest` with `MockMvc` gives fast tests of routing, validation, error mapping and JSON shape, with service logic mocked and tested elsewhere.

### Follow-up questions

**Q: How is that different from `@SpringBootTest`?**

`@SpringBootTest` loads the full context and is slower. Use it sparingly for wiring and end-to-end flows.

</details>

<details>
<summary><strong>Q5. How do you use @DataJpaTest and test repositories?</strong></summary>

### 1. Naive explanation

It starts just the persistence layer, runs your repository methods against a real or embedded database, and rolls everything back after each test.

### 2. Deep technical understanding

- Loads entities, repositories and JPA configuration only, and each test is transactional with rollback.
- By default it swaps in an embedded database. Use `@AutoConfigureTestDatabase(replace = NONE)` with Testcontainers so you test against real PostgreSQL, since SQL dialect differences cause false confidence.
- Verify custom queries, derived queries, constraints and mappings.
- Remember the persistence context is shared in the test transaction, so flush and clear to truly hit the database.

### 3. Interview-ready answer

I test repositories with `@DataJpaTest` against a real PostgreSQL container, flush and clear to force real SQL, and assert queries, constraints and fetch behavior.

### Follow-up questions

**Q: Why might a test pass but production fail?**

An in-memory database accepted SQL or behavior that PostgreSQL does not, or the persistence context returned cached entities without hitting the database.

</details>

<details>
<summary><strong>Q6. How do you use Testcontainers for Postgres, Kafka and Redis?</strong></summary>

### 1. Naive explanation

Your test starts a real, disposable database or broker in Docker, uses it, and throws it away.

### 2. Deep technical understanding

- Containers: `PostgreSQLContainer`, `KafkaContainer`, and a generic container for Redis.
- Spring Boot 3.1+ supports `@ServiceConnection`, which wires connection properties automatically. `@DynamicPropertySource` is the manual alternative.
- Speed: share a static container across tests, or enable container reuse locally.
- Requires Docker in CI.
- Benefits: production-like behavior, fewer mocks, and tests that catch dialect, serialization and configuration issues.

### 3. Interview-ready answer

Testcontainers gives real infrastructure in tests with little setup. I share containers across test classes to keep the suite fast and use them for repositories, Kafka consumers and caching behavior.

### Follow-up questions

**Q: How do you keep the suite fast?**

Singleton containers, parallel-safe test data, and limiting full-context tests.

</details>

<details>
<summary><strong>Q7. How do you test Kafka producers and consumers?</strong></summary>

### 1. Naive explanation

Send a real message to a test broker and wait until your consumer has done its work, then check the result.

### 2. Deep technical understanding

- Options: `@EmbeddedKafka` (fast, in-JVM) or Testcontainers Kafka (closer to production).
- Asynchronous assertions: use Awaitility, never fixed `Thread.sleep`.
- Test scenarios, not just the happy path: duplicate delivery (idempotency), poison messages going to a DLQ, retry behavior, and deserialization failures.
- Unit-test the handler logic separately from the listener container.
- Use unique topics or group ids per test to avoid cross-test interference.

### 3. Interview-ready answer

I test business handlers as plain unit tests, and the wiring with Testcontainers Kafka and Awaitility, explicitly covering duplicates, retries and the dead-letter path.

### Follow-up questions

**Q: How do you test idempotency?**

Publish the same event twice and assert the side effect occurred once.

</details>

<details>
<summary><strong>Q8. How do you test concurrent code, and how do you handle flaky tests?</strong></summary>

### 1. Naive explanation

Concurrency bugs depend on timing, so tests must control or wait for timing deliberately instead of guessing with sleeps.

### 2. Deep technical understanding

- Replace `Thread.sleep` with Awaitility conditions, latches (`CountDownLatch`) or futures with timeouts.
- Inject executors and clocks so tests can run deterministically.
- Stress-test shared state with many threads and repeated runs to expose races.
- Common flaky causes: time and timezone, shared mutable state, test-order dependence, unseeded randomness, network calls, and async work not awaited.
- Treat flakiness as a bug: reproduce, fix, or quarantine with a ticket. Never just rerun.

### 3. Interview-ready answer

I make time and threading injectable, wait on conditions rather than sleeping, run racy tests repeatedly, and fix or quarantine flaky tests instead of normalizing reruns.

### Follow-up questions

**Q: How do you test a deadlock-prone path?**

Run the competing operations from multiple threads with a timeout, and fail the test if they do not finish.

</details>

<details>
<summary><strong>Q9. TDD versus BDD.</strong></summary>

### 1. Naive explanation

TDD means write a failing test first, then make it pass. BDD describes behavior in the language of the business, often as "given, when, then".

### 2. Deep technical understanding

- TDD cycle: red, green, refactor. It drives design toward small, testable units.
- BDD scenarios (for example Cucumber) express acceptance criteria shared with non-engineers.
- They are complementary: BDD style for acceptance, TDD for unit design.
- Pitfall: heavy BDD tooling with brittle step definitions creates maintenance overhead.

### 3. Interview-ready answer

I use TDD where logic is complex or design is unclear, and write test names and structure in given-when-then style for readability. I adopt full BDD tooling only when business stakeholders actually read the scenarios.

### Follow-up questions

**Q: Does TDD slow you down?**

It costs time up front and typically saves it in debugging and refactoring, especially for core logic.

</details>

<details>
<summary><strong>Q10. What is consumer-driven contract testing (Pact, Spring Cloud Contract)?</strong></summary>

### 1. Naive explanation

The service that calls an API writes down exactly what it expects. The service that provides the API automatically proves it still meets those expectations.

### 2. Deep technical understanding

- Pact: the consumer generates a contract file, shares it through a broker, and the provider verifies it in its pipeline.
- Spring Cloud Contract: contracts defined on the provider side generate stubs and tests.
- It catches breaking changes early and lets teams deploy independently.
- It tests interface shape and semantics, not full business flows.
- "Can I deploy" checks block releases that would break a consumer.

### 3. Interview-ready answer

Contract tests verify service boundaries in each team's pipeline, replacing many slow cross-service end-to-end tests while keeping integrations safe.

### Follow-up questions

**Q: What changes are non-breaking in an API?**

Adding optional response fields. Removing or renaming fields, or changing types, breaks consumers.

</details>

<details>
<summary><strong>Q11. How do you measure test quality? Code coverage versus mutation testing.</strong></summary>

### 1. Naive explanation

Coverage tells you which lines ran during tests, not whether the tests would notice a bug. Mutation testing introduces bugs on purpose to see whether tests fail.

### 2. Deep technical understanding

- Line and branch coverage show executed code. High coverage with no assertions is meaningless.
- Mutation testing (for example PIT) changes code (flip a condition, remove a call) and expects a test to fail. Surviving mutants reveal weak tests.
- Coverage is useful for finding untested areas, not as a target to chase.
- Good tests assert behavior and outcomes, not implementation details.

### 3. Interview-ready answer

I use coverage to find gaps, mutation testing on critical logic to judge assertion strength, and focus on behavior-level assertions rather than a percentage target.

### Follow-up questions

**Q: Is 100% coverage a good goal?**

Not usually. It encourages low-value tests, and it does not mean the code is correct.

</details>

<details>
<summary><strong>Q12. How do you approach load and performance testing (JMeter, Gatling, k6)?</strong></summary>

### 1. Naive explanation

You simulate many users hitting the system, then watch how fast it responds and where it breaks.

### 2. Deep technical understanding

- Test types: baseline, load (expected peak), stress (beyond limits), spike, and soak (long duration for leaks).
- Measure latency percentiles (p95, p99), throughput, error rate and resource use (CPU, memory, GC, connections).
- Use realistic data, think time and traffic mix, and a production-like environment.
- Avoid coordinated omission by using tools and models that keep sending load at the intended rate.
- Establish a baseline, change one thing at a time, and automate regression checks in CI for key paths.

### 3. Interview-ready answer

I define target SLOs, test baseline, expected and peak load with realistic data, watch percentiles and resource saturation, and find the first bottleneck (often the database connection pool or a slow downstream) before optimizing.

### Follow-up questions

**Q: Why prefer percentiles over averages?**

Averages hide tail latency, and users and downstream timeouts experience the slow tail.

</details>
