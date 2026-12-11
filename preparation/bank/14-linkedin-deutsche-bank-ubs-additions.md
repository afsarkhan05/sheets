# 14. LinkedIn & Deutsche Bank/UBS Interview Additions

## Section A — Java Coding and Language Fundamentals

<details>
<summary><strong>Q1. Calculate factorial of N and print the first 10 digits. How would you verify the result?</strong></summary>

**Naive explanation**

Factorial means multiplying all positive integers from 1 through N.

For example:

\[
5! = 5 \times 4 \times 3 \times 2 \times 1 = 120
\]

The result grows very quickly. A normal Java `int` or `long` cannot store large factorials.

**Expert answer**

Use `BigInteger` to avoid primitive integer overflow.

```java
import java.math.BigInteger;

public class Factorial {

    public static BigInteger factorial(int n) {

        if (n < 0) {
            throw new IllegalArgumentException(
                "Factorial is undefined for negative integers"
            );
        }

        BigInteger result = BigInteger.ONE;

        for (int i = 2; i <= n; i++) {
            result = result.multiply(BigInteger.valueOf(i));
        }

        return result;
    }

    public static void main(String[] args) {

        BigInteger result = factorial(100);

        String value = result.toString();

        System.out.println("First 10 digits: "
            + value.substring(0, Math.min(10, value.length())));
    }
}
```

**Deep dive**

- Time complexity: \(O(N)\) multiplications, excluding the increasing cost of large-number arithmetic.
- Space complexity: proportional to the number of digits in the result.
- `BigInteger` uses arbitrary-precision integer arithmetic.
- Primitive `long` overflows for sufficiently large factorials.

Verification strategies:
- Check known values such as `0! = 1`, `1! = 1`, `5! = 120`.
- Verify the recurrence \(N! = N \times (N-1)!\).
- Compare with an independently implemented recursive or test reference for small values.
- Use property-based tests for a range of inputs.

**Follow-up questions**

1. Why not use `long`? Because factorial grows beyond its maximum range quickly.
2. What is the result of `0!`? It is 1 by mathematical definition.
3. Can recursion be used? Yes, but iterative code avoids stack growth for large N.

</details>

<details>
<summary><strong>Q2. Find the middle element of a linked list in one traversal.</strong></summary>

**Naive explanation**

Use two pointers:
- Slow moves one node at a time.
- Fast moves two nodes at a time.

When fast reaches the end, slow is at the middle.

**Expert Java solution**

```java
public static <T> T middle(Node<T> head) {

    if (head == null) {
        return null;
    }

    Node<T> slow = head;
    Node<T> fast = head;

    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    return slow.value;
}

static class Node<T> {
    T value;
    Node<T> next;

    Node(T value) {
        this.value = value;
    }
}
```

**Deep dive**

- Time: \(O(N)\).
- Extra space: \(O(1)\).
- One traversal in the sense that the algorithm advances through the list without first counting its length.

For an even-sized list, this implementation returns the second middle node.

Example:

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6

Slow: 1 -> 2 -> 3 -> 4
Fast: 1 -> 3 -> 5 -> null

Result: 4
```

**Follow-up questions**

1. How do you return the first middle node? Start `fast = head.next` and carefully handle short lists.
2. How do you detect a cycle? Use Floyd's slow/fast pointer algorithm.
3. Why not use an ArrayList? A linked list may not support constant-time indexed access.

</details>

<details>
<summary><strong>Q3. Parse "$123,840/y" into an integer.</strong></summary>

**Naive explanation**

Remove characters that are not part of the numeric value, then parse the remaining digits.

**Java solution**

```java
public static int parseSalary(String input) {

    if (input == null || input.isBlank()) {
        throw new IllegalArgumentException("Input is required");
    }

    String digits = input.replaceAll("[^0-9]", "");

    if (digits.isEmpty()) {
        throw new IllegalArgumentException("No numeric value found");
    }

    return Integer.parseInt(digits);
}
```

Output:

```text
123840
```

**Deep dive**

The regex approach is suitable for a simple coding exercise, but production parsing should validate the expected format.

For monetary values, use `BigDecimal` rather than `double`.

For a stricter format:

```java
import java.text.NumberFormat;
import java.text.ParsePosition;
import java.util.Locale;

public static int parseCurrency(String input) {

    String normalized = input.replace("/y", "").trim();

    NumberFormat format =
        NumberFormat.getNumberInstance(Locale.US);

    ParsePosition position = new ParsePosition(0);

    Number parsed = format.parse(normalized, position);

    if (parsed == null || position.getIndex() != normalized.length()) {
        throw new IllegalArgumentException("Invalid amount");
    }

    return parsed.intValue();
}
```

This is appropriate only when the input follows the expected US number format and the amount fits in an `int`.

**Follow-up questions**

1. What if the input contains decimals? Use `BigDecimal`.
2. What if the input is negative? Define and validate the expected format.
3. Why not use `double` for money? Binary floating-point cannot exactly represent many decimal fractions.

</details>

<details>
<summary><strong>Q4. Check whether brackets are balanced.</strong></summary>

**Naive explanation**

Every opening bracket must have a matching closing bracket in the correct order.

A stack remembers opening brackets.

**Java solution**

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Map;

public static boolean isBalanced(String input) {

    Map<Character, Character> pairs = Map.of(
        ')', '(',
        ']', '[',
        '}', '{'
    );

    Deque<Character> stack = new ArrayDeque<>();

    for (char ch : input.toCharArray()) {

        if (ch == '(' || ch == '[' || ch == '{') {
            stack.push(ch);
        } else if (pairs.containsKey(ch)) {

            if (stack.isEmpty() ||
                stack.pop() != pairs.get(ch)) {
                return false;
            }
        }
    }

    return stack.isEmpty();
}
```

**Deep dive**

- Time: \(O(N)\).
- Space: \(O(N)\) in the worst case.

Examples:

```text
{[()]}  -> true
{[(])}  -> false
((()))  -> true
(()     -> false
```

The stack is appropriate because the most recently opened bracket must be closed first: last-in, first-out.

**Follow-up questions**

1. Why can't we just count opening and closing brackets? Counts do not detect incorrect nesting.
2. How do you handle brackets inside quoted strings? Add a state machine that tracks string and escape states.
3. What happens if a closing bracket appears first? Return false because the stack is empty.

</details>

<details>
<summary><strong>Q5. Convert a number to binary and find the longest consecutive run of zeros.</strong></summary>

**Naive explanation**

Convert the number to binary, then scan the resulting string and count consecutive zeros.

**Java solution**

```java
public static int longestZeroRun(int number) {

    if (number < 0) {
        throw new IllegalArgumentException(
            "This implementation expects a non-negative number"
        );
    }

    String binary = Integer.toBinaryString(number);

    int current = 0;
    int maximum = 0;

    for (char bit : binary.toCharArray()) {

        if (bit == '0') {
            current++;
            maximum = Math.max(maximum, current);
        } else {
            current = 0;
        }
    }

    return maximum;
}
```

**Example**

```text
Number: 529
Binary: 1000010001

Longest consecutive zeros: 4
```

**Deep dive**

- Time: \(O(B)\), where B is the number of binary digits.
- Space: \(O(B)\) because of the binary string.

A bitwise solution can avoid constructing the string, but the string-based implementation is often clearer in an interview.

**Follow-up questions**

1. What about negative numbers? Define whether the problem uses signed two's-complement representation or only non-negative values.
2. Can you solve it without a string? Yes, scan bits using shifts and masks.
3. What is the complexity? Linear in the number of bits inspected.

</details>

<details>
<summary><strong>Q6. Find the nearest common parent class for a list of classes.</strong></summary>

**Naive explanation**

Given multiple Java classes, find the nearest class in their inheritance hierarchy that is a parent of all of them.

Example:

```text
       Animal
       /    \
     Dog    Cat
```

For `Dog` and `Cat`, the nearest common parent class is `Animal`.

**Java solution**

```java
import java.util.List;

public static Class<?> nearestCommonSuperclass(
        List<Class<?>> classes) {

    if (classes == null || classes.isEmpty()) {
        throw new IllegalArgumentException("Classes are required");
    }

    Class<?> candidate = classes.getFirst();

    while (candidate != null) {

        boolean common = true;

        for (Class<?> type : classes) {

            if (!candidate.isAssignableFrom(type)) {
                common = false;
                break;
            }
        }

        if (common) {
            return candidate;
        }

        candidate = candidate.getSuperclass();
    }

    return Object.class;
}
```

**Deep dive**

`isAssignableFrom` answers whether instances of the supplied type can be assigned to a variable of the target type.

Important distinction:

This implementation finds a common superclass, not necessarily a common interface.

Java supports multiple interface inheritance, so finding a nearest common interface requires a separate definition of "nearest" and a different algorithm.

**Follow-up questions**

1. What happens with unrelated classes? Their common superclass is usually `Object`.
2. What about interfaces? `getSuperclass()` does not enumerate implemented interfaces.
3. What if the list contains null? Validate and reject null entries.

</details>

<details>
<summary><strong>Q7. How do you choose the right Java collection for a scenario?</strong></summary>

| Requirement | Collection |
|---|---|
| Unique elements | HashSet |
| Unique elements in insertion order | LinkedHashSet |
| Sorted unique elements | TreeSet |
| Key-value lookup | HashMap |
| Insertion-ordered key-value data | LinkedHashMap |
| Sorted keys | TreeMap |
| FIFO processing | ArrayDeque |
| LIFO stack | ArrayDeque |
| Concurrent key-value access | ConcurrentHashMap |
| Read-heavy immutable list | List.of or List.copyOf |
| Priority-based processing | PriorityQueue |

**Deep dive**

Do not choose a collection only by its name.

Consider:
- Ordering.
- Uniqueness.
- Null handling.
- Concurrency.
- Read/write ratio.
- Memory usage.
- Expected collection size.
- Time complexity.
- Mutability.

**Follow-up questions**

1. Why prefer ArrayDeque over Stack? `Stack` is a legacy synchronized class; `ArrayDeque` is usually the better single-threaded stack/queue choice.
2. Is HashMap thread-safe? No.
3. Is ConcurrentHashMap always faster? No. It is designed for concurrent access, but workload and contention matter.

</details>

<details>
<summary><strong>Q8. Implement a region-specific scheduler without if/else.</strong></summary>

**Naive explanation**

Instead of writing:

```java
if (region.equals("US")) {
    // US scheduling
} else if (region.equals("EU")) {
    // EU scheduling
}
```

We define one strategy per region and select the strategy using a registry.

**Expert solution: Strategy Pattern**

```java
public interface SchedulerStrategy {
    void schedule();
}
```

```java
@Component("US")
public class UsScheduler implements SchedulerStrategy {

    @Override
    public void schedule() {
        System.out.println("US scheduling");
    }
}
```

```java
@Component("EU")
public class EuScheduler implements SchedulerStrategy {

    @Override
    public void schedule() {
        System.out.println("EU scheduling");
    }
}
```

Registry:

```java
@Service
public class SchedulerService {

    private final Map<String, SchedulerStrategy> strategies;

    public SchedulerService(
            Map<String, SchedulerStrategy> strategies) {
        this.strategies = strategies;
    }

    public void schedule(String region) {

        SchedulerStrategy strategy =
            strategies.get(region.toUpperCase());

        if (strategy == null) {
            throw new IllegalArgumentException(
                "Unsupported region: " + region
            );
        }

        strategy.schedule();
    }
}
```

**Deep dive**

Spring can inject beans by name into a map.

Benefits:
- Open/closed principle.
- New region can be added without modifying central selection logic.
- Each strategy is independently testable.
- Region-specific configuration can be encapsulated.

For production, validate region identifiers and consider an enum or typed key rather than accepting arbitrary strings.

**Follow-up questions**

1. Which design pattern is used? Strategy.
2. How does Spring populate the map? It injects matching beans keyed by bean name.
3. What if two strategies use the same bean name? Spring bean registration will fail or conflict depending on configuration.

</details>

## Section B — Java Concurrency and JVM

<details>
<summary><strong>Q9. Diagnose deadlock in a money-transfer application.</strong></summary>

**Scenario**

Two threads transfer money:

- Thread 1 locks Account A, then Account B.
- Thread 2 locks Account B, then Account A.

Each thread waits for a lock held by the other.

**Naive explanation**

Neither thread can continue because each is waiting for the other to release a resource.

**Expert answer**

Use a consistent lock ordering or another synchronization strategy.

Example:

```java
public void transfer(
        Account from,
        Account to,
        BigDecimal amount) {

    Account first =
        from.getId().compareTo(to.getId()) < 0 ? from : to;

    Account second = first == from ? to : from;

    synchronized (first) {
        synchronized (second) {

            from.debit(amount);
            to.credit(amount);
        }
    }
}
```

**Deep dive**

The four necessary deadlock conditions are:

1. Mutual exclusion.
2. Hold and wait.
3. No preemption.
4. Circular wait.

Consistent lock ordering removes circular wait.

For database transfers, use a database transaction and consistent row-lock ordering, for example locking account rows in sorted ID order.

For multi-instance applications, Java `synchronized` is insufficient because it coordinates only threads within one JVM.

**Follow-up questions**

1. How do you identify deadlock? Inspect a thread dump using `jstack` or `jcmd Thread.print`.
2. Can `ReentrantLock.tryLock()` help? Yes, it can avoid indefinite waiting if timeout and recovery behavior are designed correctly.
3. Does a database transaction automatically prevent deadlock? No. Databases can detect deadlocks and abort one transaction.

</details>

<details>
<summary><strong>Q10. Print a sequence in strict order using exactly four threads.</strong></summary>

**Problem**

Four threads must print:

```text
A B C D A B C D ...
```

**Naive explanation**

Only one thread should print at a time.

After printing, it signals the next thread.

**Expert answer**

Use a shared state variable and `wait()` / `notifyAll()`.

```java
public class OrderedPrinter {

    private final Object lock = new Object();

    private int turn = 0;
    private final int totalRounds;

    public OrderedPrinter(int totalRounds) {
        this.totalRounds = totalRounds;
    }

    public void print(int threadId, char value) {

        for (int i = 0; i < totalRounds; i++) {

            synchronized (lock) {

                while (turn % 4 != threadId) {
                    try {
                        lock.wait();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                        return;
                    }
                }

                System.out.print(value + " ");

                turn++;

                lock.notifyAll();
            }
        }
    }

    public static void main(String[] args) {

        OrderedPrinter printer = new OrderedPrinter(3);

        Thread a = new Thread(() -> printer.print(0, 'A'));
        Thread b = new Thread(() -> printer.print(1, 'B'));
        Thread c = new Thread(() -> printer.print(2, 'C'));
        Thread d = new Thread(() -> printer.print(3, 'D'));

        a.start();
        b.start();
        c.start();
        d.start();
    }
}
```

Output:

```text
A B C D A B C D A B C D
```

**Deep dive**

Important details:
- Use `while`, not `if`, because threads can wake spuriously.
- `wait()` releases the monitor.
- `notifyAll()` wakes waiting threads, which recheck the condition.
- Shared state must be protected by the same monitor.
- Interrupted status should be preserved.

Alternative approaches include:
- Four semaphores.
- ReentrantLock with Condition.
- Blocking queues.

**Follow-up questions**

1. Why use `notifyAll()`? Because the wrong waiting thread may be notified; all wake and check their conditions.
2. Why not `sleep()`? Sleep does not coordinate or establish ordering.
3. Can virtual threads solve this automatically? No. They make threads cheaper but do not establish synchronization order.

</details>

<details>
<summary><strong>Q11. Explain multithreading in Spring Boot microservices.</strong></summary>

**Naive explanation**

A Spring Boot application can process multiple requests concurrently.

For example, multiple HTTP requests may be handled by different server threads.

**Expert interview answer**

Spring MVC applications typically use a servlet-container thread pool to handle requests.

Other concurrency mechanisms include:
- `@Async`.
- `ExecutorService`.
- `CompletableFuture`.
- Scheduled tasks.
- Kafka listener containers.
- Virtual threads, when configured and supported.

**Deep technical understanding**

```text
Incoming HTTP Requests
        |
        v
Servlet Container Thread Pool
        |
        +---- Thread 1 -> Request A
        |
        +---- Thread 2 -> Request B
        |
        +---- Thread 3 -> Request C
```

Example:

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean
    public Executor taskExecutor() {

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");

        executor.initialize();

        return executor;
    }
}
```

Important production considerations:
- Bound concurrency.
- Avoid unbounded queues.
- Define rejection policies.
- Propagate tracing and security context appropriately.
- Avoid blocking event-loop threads in reactive applications.
- Monitor pool saturation.

**Follow-up questions**

1. Does Spring Boot create a new thread for every request? Not necessarily; the server manages request-processing threads through its configured execution model.
2. What happens when the pool is exhausted? Requests may queue, be rejected, or experience increased latency depending on configuration.
3. Are virtual threads a replacement for all thread pools? No. Resource limits and downstream concurrency still need control.

</details>

<details>
<summary><strong>Q12. Explain JVM architecture, class loaders, runtime memory areas, and garbage collection.</strong></summary>

**Naive explanation**

The JVM loads Java classes, manages memory, executes bytecode, and performs garbage collection.

**Expert interview answer**

Major JVM components:

1. Class loader subsystem.
2. Runtime data areas.
3. Execution engine.
4. JNI and native libraries.

Class loading stages:

```text
Loading
   |
   v
Linking
   |
   +-- Verification
   +-- Preparation
   +-- Resolution
   |
   v
Initialization
```

Runtime memory areas:

| Area | Purpose |
|---|---|
| Heap | Objects and arrays |
| Java Stack | Method frames and local variables |
| Metaspace | Class metadata |
| PC Register | Current instruction position per thread |
| Native Method Stack | Native method execution support |

Garbage collection reclaims memory occupied by unreachable objects.

**Deep technical understanding**

GC roots can include:
- Active thread stacks.
- Static references.
- JNI references.
- Other JVM-internal roots.

An object is eligible for collection when it is no longer reachable from GC roots.

Common production tools:
- `jcmd`.
- `jstack`.
- `jmap`.
- JFR.
- GC logs.
- Heap dumps.

**Follow-up questions**

1. What causes StackOverflowError? Excessive call-stack depth, often due to uncontrolled recursion.
2. What causes OutOfMemoryError? Heap exhaustion, Metaspace exhaustion, native memory exhaustion, or other resource limits.
3. What is the difference between heap and stack? Heap stores objects; each thread has its own stack for execution frames.

</details>

## Section C — Spring Boot and Transaction Management

<details>
<summary><strong>Q13. A Spring <code>@Transactional</code> method catches an exception. Why might partial data still commit?</strong></summary>

**Scenario**

```java
@Transactional
public void process() {

    repository.save(entityA);

    try {
        externalOperation();
    } catch (Exception ex) {
        log.error("Operation failed", ex);
    }

    repository.save(entityB);
}
```

**Naive explanation**

The exception is caught, so it does not escape the transactional method.

Spring may see a normal method return and commit the transaction.

**Expert answer**

By default, Spring rolls back on unchecked exceptions (`RuntimeException` and `Error`), but not on checked exceptions.

If the exception is caught and swallowed, the transaction may commit unless it has been marked rollback-only or another transactional failure occurs.

**Solution**

If the operation must roll back:

```java
@Transactional
public void process() {

    repository.save(entityA);

    try {
        externalOperation();
    } catch (Exception ex) {

        TransactionAspectSupport
            .currentTransactionStatus()
            .setRollbackOnly();

        throw ex;
    }
}
```

In a real application, prefer a suitable unchecked domain exception or explicitly define rollback rules.

**Follow-up questions**

1. What happens with a checked exception? No rollback by default.
2. How do you configure rollback for checked exceptions? `@Transactional(rollbackFor = Exception.class)`.
3. Does catching an exception always commit? Not necessarily; the transaction may already be marked rollback-only.

</details>

<details>
<summary><strong>Q14. Does <code>@Transactional</code> roll back on checked exceptions?</strong></summary>

By default, Spring's traditional declarative transaction rules roll back for unchecked exceptions and errors, not checked exceptions.

Example:

```java
@Transactional(rollbackFor = Exception.class)
public void createOrder() throws Exception {

    orderRepository.save(order);

    throw new Exception("Processing failed");
}
```

This configuration requests rollback for the checked exception.

**Follow-up questions**

1. What does `noRollbackFor` do? Excludes specified exception types from rollback rules.
2. What happens if the exception is caught? It may not trigger rollback unless rollback-only is set.
3. Does `@Transactional` work on private methods by default? Standard proxy-based Spring transaction management does not intercept private methods.

</details>

<details>
<summary><strong>Q15. Why is an <code>@Value</code> field null inside a constructor?</strong></summary>

Example:

```java
@Component
public class PaymentService {

    @Value("${payment.timeout}")
    private int timeout;

    public PaymentService() {
        System.out.println(timeout);
    }
}
```

**Explanation**

The constructor executes before field injection is completed.

Therefore, the field may still contain its default value.

**Better approach: constructor injection**

```java
@Component
public class PaymentService {

    private final int timeout;

    public PaymentService(
            @Value("${payment.timeout}") int timeout) {
        this.timeout = timeout;
    }
}
```

For multiple related configuration values, use `@ConfigurationProperties`.

**Follow-up questions**

1. Why prefer constructor injection? It makes dependencies explicit and supports immutability.
2. What happens if a required property is missing? Application startup generally fails when a required placeholder cannot be resolved.
3. Can `@Value` be used on constructors? Yes, as shown.

</details>

<details>
<summary><strong>Q16. A Spring Boot upgrade causes a circular dependency startup failure. How do you fix it?</strong></summary>

**Naive explanation**

Two or more beans depend on each other.

For example:

```text
OrderService -> PaymentService
PaymentService -> OrderService
```

Spring cannot construct the dependency graph cleanly.

**Expert answer**

I would redesign the dependency direction rather than immediately enabling circular-reference workarounds.

Possible approaches:
- Extract shared logic into a third service.
- Introduce an event-driven boundary.
- Use an interface and restructure dependencies.
- Separate orchestration from domain services.
- Use `@Lazy` only where a justified deferred dependency is acceptable.

Example:

```text
Before:
OrderService <----> PaymentService

After:
       OrderWorkflow
        /       \
       v         v
OrderService  PaymentService
```

**Deep dive**

Circular dependencies often reveal:
- Incorrect responsibility boundaries.
- Excessive service coupling.
- Unclear domain ownership.
- Orchestration logic inside domain services.

**Follow-up questions**

1. Why did an older Spring Boot version work? Framework behavior and defaults may have changed; do not assume the old dependency cycle was architecturally sound.
2. Is `@Lazy` always wrong? No, but it can conceal an undesirable dependency.
3. What is dependency inversion? High-level modules depend on abstractions rather than concrete low-level implementations.

</details>

## Section D — PostgreSQL and Hibernate

<details>
<summary><strong>Q17. Kubernetes pods increase from 5 to 20, and PostgreSQL connections become exhausted.</strong></summary>

**Naive explanation**

Each pod may have its own connection pool.

Scaling the number of pods multiplies the potential database connections.

**Expert answer**

Calculate the total connection budget across all instances.

Example:

```text
5 pods  x 20 connections = 100
20 pods x 20 connections = 400
```

If PostgreSQL only has capacity for 250 application connections, the new configuration is unsafe.

**Solutions**
- Reduce per-pod pool size.
- Set a global connection budget.
- Optimize slow queries.
- Reuse connections efficiently.
- Consider PgBouncer.
- Apply backpressure.
- Monitor active, idle, and waiting connections.

**Follow-up questions**

1. Should pool size equal thread count? Not necessarily.
2. What is PgBouncer? A PostgreSQL connection-pooling proxy.
3. Why can more pods make latency worse? They can overload shared database resources.

</details>

<details>
<summary><strong>Q18. Hibernate <code>saveAll()</code> processes 10,000 entities but still performs 10,000 inserts. Why?</strong></summary>

**Naive explanation**

Calling `saveAll()` does not guarantee a single bulk SQL statement.

Hibernate may execute individual inserts.

**Expert answer**

Enable JDBC batching and configure the database identifier strategy appropriately.

Example configuration:

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

For large operations, periodically flush and clear the persistence context.

```java
for (int i = 0; i < entities.size(); i++) {

    entityManager.persist(entities.get(i));

    if (i > 0 && i % 50 == 0) {
        entityManager.flush();
        entityManager.clear();
    }
}
```

**Deep dive**

Important considerations:
- JDBC batching groups compatible SQL operations.
- Identity-based ID generation may prevent insert batching in some Hibernate configurations.
- Large persistence contexts consume memory.
- Flush sends pending SQL to the database.
- Clear detaches managed entities.
- Transaction boundaries affect consistency and batch size.

**Follow-up questions**

1. Is `saveAll()` always faster than a loop? No.
2. Why call `clear()`? To prevent persistence-context growth.
3. Does batching mean one SQL insert statement? Usually it means grouped JDBC execution, not necessarily one multi-row SQL statement.

</details>

<details>
<summary><strong>Q19. Disabling Open Session in View causes <code>LazyInitializationException</code>. What is the correct fix?</strong></summary>

**Naive explanation**

Hibernate tries to load a lazy relationship after the persistence session has closed.

The application attempts to access data that is no longer available through the closed session.

**Expert answer**

Fetch the required data within the service transaction and return a DTO.

Possible approaches:
- Fetch join.
- Entity graph.
- Projection.
- Explicit initialization within the transaction.
- Dedicated query for the required response.

Example:

```java
@Query("""
    select o
    from Order o
    join fetch o.customer
    where o.id = :id
    """)
Optional<Order> findWithCustomer(UUID id);
```

Then map to a response DTO while the transaction is active.

**Follow-up questions**

1. What is OSIV? Open Session in View keeps the persistence session open across more of the web request lifecycle.
2. Why disable it? It makes database access boundaries more explicit and avoids unexpected lazy loading during response rendering.
3. Is `FetchType.EAGER` the solution? Not generally. It can cause excessive loading and performance problems.

</details>

## Section E — Kafka and Distributed Systems

<details>
<summary><strong>Q20. Increasing Kafka partition count breaks per-customer ordering. Why?</strong></summary>

**Naive explanation**

Kafka guarantees ordering within a partition, not across all partitions.

When partition count changes, the mapping of keys to partitions may change.

Events for one customer may then be distributed differently over time.

**Expert answer**

Use a stable customer key and understand the impact of partition expansion.

```java
kafkaTemplate.send(
    "customer-events",
    customerId,
    event
);
```

Messages with the same key are routed to the same partition under the configured partitioning strategy.

However, increasing partitions can change the key-to-partition mapping for future messages.

**Deep dive**

If strict per-customer ordering must survive partition expansion:
- Plan partition count carefully.
- Use a stable partitioning strategy or controlled migration.
- Version and coordinate consumers.
- Avoid concurrent processing of events for the same key.
- Consider a migration strategy when ordering continuity is critical.

**Follow-up questions**

1. Does Kafka guarantee global ordering? No.
2. What does a partition key do? Determines which partition receives a record under the partitioner.
3. Can multiple consumers process the same partition concurrently in one group? A partition is assigned to one consumer in a group at a time, though application-level asynchronous processing can still reorder completion.

</details>

<details>
<summary><strong>Q21. Explain Kafka delivery semantics.</strong></summary>

**At-most-once**
- Message may be lost.
- Processing is not repeated.

**At-least-once**
- Message may be delivered multiple times.
- Consumer must be idempotent.

**Exactly-once**
- Kafka supports transactional processing within its supported Kafka read-process-write boundaries.
- External databases and APIs require separate coordination or idempotency.

**Follow-up questions**

1. Which delivery guarantee is most common in business systems? At-least-once plus idempotent processing.
2. What is a DLQ? A dead-letter queue or topic for messages that cannot be processed successfully.
3. Should every failed event go immediately to a DLQ? No. Transient failures may need bounded retries first.

</details>

## Section F — Redis

<details>
<summary><strong>Q22. Redis reaches <code>maxmemory</code>, and writes start failing. What do you do?</strong></summary>

**Naive explanation**

Redis has reached its configured memory limit.

Its behavior depends on the configured eviction policy.

**Expert answer**

I would inspect:
- Memory usage.
- Key distribution.
- TTL configuration.
- Eviction policy.
- Large values.
- Unexpected key growth.

Common eviction policies include:
- `noeviction`
- `allkeys-lru`
- `allkeys-lfu`
- `volatile-lru`
- `volatile-lfu`
- `allkeys-random`
- `volatile-random`
- `volatile-ttl`

With `noeviction`, writes that need additional memory can fail.

**Follow-up questions**

1. What is LRU? Least Recently Used.
2. What is LFU? Least Frequently Used.
3. Should every Redis key have a TTL? Not necessarily. It depends on whether the data is cache state or durable application state.

</details>

<details>
<summary><strong>Q23. Redis Cluster has one node at 100% CPU while others are idle.</strong></summary>

**Naive explanation**

One partition of the key space may receive disproportionately high traffic.

This is a hot-key or hot-slot problem.

**Expert answer**

Investigate:
- Hot keys.
- Slot distribution.
- Key access frequency.
- Large commands.
- Expensive scripts.
- Client behavior.
- Uneven data distribution.

Potential mitigations:
- Cache frequently read data locally where appropriate.
- Replicate or denormalize read-heavy data.
- Split hot logical keys.
- Improve command efficiency.
- Review hash-tag usage.
- Rebalance slots when distribution is the underlying issue.

**Follow-up questions**

1. What is a Redis hash slot? A unit of key-space distribution in Redis Cluster.
2. Can one hot key be distributed across multiple slots automatically? No. A single key maps to one slot.
3. Why can hash tags cause hotspots? Multiple keys sharing a hash tag are deliberately mapped to the same slot.

</details>

## Section G — Security

<details>
<summary><strong>Q24. A JWT remains valid for 30 minutes after logout. How do you fix it?</strong></summary>

**Naive explanation**

JWTs are usually self-contained.

The server can validate a signed token without checking a central session record.

Logging out on the client does not automatically invalidate an already issued token.

**Expert answer**

Options include:
- Short-lived access tokens.
- Refresh-token revocation.
- Token denylist.
- Token-version checking.
- Centralized session management.
- Provider-supported revocation mechanisms.

**Deep dive**

A practical approach:

1. Access token lifetime is short.
2. Refresh token is stored securely.
3. Logout revokes the refresh token.
4. If immediate access-token revocation is required, check a denylist or session/token version on protected requests.

Trade-off: a denylist introduces state and an additional lookup.

**Follow-up questions**

1. Why not make access tokens valid for several days? Revocation and exposure risk increase.
2. Is JWT encryption required? Not necessarily. Signing provides integrity; encryption is needed only if token contents must be confidential.
3. What is the difference between authentication and authorization? Authentication establishes identity; authorization determines permitted actions.

</details>

## Section H — Java Modernization and Language Traps

<details>
<summary><strong>Q25. Why does <code>Stream.toList()</code> throw <code>UnsupportedOperationException</code> when adding an element?</strong></summary>

**Naive explanation**

`Stream.toList()` returns an unmodifiable list.

You cannot modify its structure.

**Example**

```java
List<String> values = Stream.of("A", "B").toList();

values.add("C"); // UnsupportedOperationException
```

For a mutable list:

```java
List<String> values =
    Stream.of("A", "B")
        .collect(Collectors.toCollection(ArrayList::new));

values.add("C");
```

**Deep dive**

- `Stream.toList()` returns an unmodifiable list.
- `Collectors.toList()` does not promise a particular concrete type or mutability.
- `Collectors.toCollection(ArrayList::new)` explicitly creates an ArrayList.

**Follow-up questions**

1. Does unmodifiable mean deeply immutable? No. Mutable elements can still change.
2. What is the difference between `List.of()` and `new ArrayList<>()`? The former is unmodifiable; the latter is mutable.
3. Which should you use when mutation is required? Explicitly request a mutable collection.

</details>

<details>
<summary><strong>Q26. Why does comparing two <code>Long</code> values with <code>==</code> work in tests but fail in production?</strong></summary>

**Naive explanation**

`Long` is an object wrapper, not a primitive.

The `==` operator compares object references when both operands are reference types.

**Example**

```java
Long a = 100L;
Long b = 100L;

System.out.println(a == b); // Often true due to caching

Long x = 1000L;
Long y = 1000L;

System.out.println(x == y); // Often false
```

**Correct solution**

```java
Objects.equals(a, b)
```

Or, when null is impossible:

```java
a.longValue() == b.longValue()
```

**Deep dive**

Java caches certain boxed integral values, including the standard small `Long` range.

Therefore, tests using small values may accidentally pass.

**Follow-up questions**

1. What does `equals()` compare? Logical value equality for wrapper types.
2. What is autoboxing? Automatic conversion between primitive values and wrapper objects.
3. Can `==` compare two primitive longs safely? Yes, because primitive values are compared.

</details>

<details>
<summary><strong>Q27. Why does removing an item from a list inside a for-each loop cause ConcurrentModificationException?</strong></summary>

**Naive explanation**

The enhanced for loop uses an iterator internally.

Modifying the collection directly while the iterator is traversing it can invalidate iterator state.

This can happen in a single thread. It is not necessarily a multithreading problem.

**Incorrect**

```java
for (String value : values) {
    if (value.isBlank()) {
        values.remove(value);
    }
}
```

**Correct: iterator**

```java
Iterator<String> iterator = values.iterator();

while (iterator.hasNext()) {

    String value = iterator.next();

    if (value.isBlank()) {
        iterator.remove();
    }
}
```

**Correct: removeIf**

```java
values.removeIf(String::isBlank);
```

**Deep dive**

Fail-fast iterators generally detect structural modifications that occur outside the iterator's supported mutation methods.

This behavior is best-effort detection, not a concurrency-safety guarantee.

**Follow-up questions**

1. Is ConcurrentModificationException always caused by multiple threads? No.
2. Is ArrayList thread-safe? No.
3. What is CopyOnWriteArrayList? A collection that creates a new backing array for structural modifications, useful for read-heavy workloads with relatively few writes.

</details>

<details>
<summary><strong>Q28. What happens when both the try block and <code>close()</code> throw exceptions in try-with-resources?</strong></summary>

**Naive explanation**

The main exception from the try block is thrown.

The exception from `close()` is recorded as a suppressed exception.

**Java example**

```java
try (Resource resource = new Resource()) {
    throw new RuntimeException("Main failure");
}
```

If `close()` also throws, Java preserves the primary exception and attaches the close exception.

**Inspect suppressed exceptions**

```java
catch (Exception ex) {

    System.out.println(ex.getMessage());

    for (Throwable suppressed : ex.getSuppressed()) {
        System.out.println(suppressed.getMessage());
    }
}
```

**Deep dive**

Try-with-resources calls `close()` automatically for resources implementing `AutoCloseable`.

Resources are closed in reverse declaration order.

Suppressed exceptions preserve secondary failures without hiding the primary failure.

**Follow-up questions**

1. What interface is required? `AutoCloseable`; `Closeable` extends it.
2. What happens if the try block succeeds but close fails? The close exception is propagated.
3. Why is this better than manual finally blocks? It handles resource cleanup and suppressed exceptions consistently.

</details>

## Section I — Additional Concurrency and Production Scenarios

<details>
<summary><strong>Q29. ThreadPoolExecutor has core size 10, maximum size 50, and an unbounded queue. Traffic increases 10x. What happens?</strong></summary>

**Naive explanation**

The executor may not grow to 50 threads.

With an unbounded queue, tasks are queued after core threads are busy. The executor generally has no reason to create threads beyond the core size.

The queue may grow until memory pressure becomes severe.

**Expert answer**

Use a bounded queue and define a deliberate rejection policy.

```java
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        10,
        50,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(200),
        new ThreadPoolExecutor.CallerRunsPolicy()
    );
```

**Deep dive**

The usual task admission sequence is:

1. Create workers until core pool size.
2. Queue tasks.
3. If queueing fails, create workers up to maximum pool size.
4. If neither is possible, reject the task.

An unbounded queue can effectively prevent growth beyond core size.

`CallerRunsPolicy` can apply backpressure by making the submitting thread execute the task, but it must be evaluated carefully for request threads.

**Follow-up questions**

1. Why is an unbounded queue dangerous? It can cause memory exhaustion and uncontrolled latency.
2. What is queue capacity? The maximum number of waiting tasks.
3. How do you size the pool? Based on workload type, downstream limits, CPU capacity, and load testing.

</details>

<details>
<summary><strong>Q30. Why can <code>CompletableFuture.supplyAsync()</code> cause production problems without an explicit executor?</strong></summary>

**Naive explanation**

Without an executor, the asynchronous task generally uses the common ForkJoinPool.

If tasks block on slow network or database calls, shared pool resources may become constrained.

**Expert answer**

Use a dedicated, bounded executor for blocking operations.

```java
CompletableFuture<Order> future =
    CompletableFuture.supplyAsync(
        () -> orderClient.fetchOrder(orderId),
        orderExecutor
    );
```

**Deep dive**

The common pool is shared process-wide.

Blocking work can interfere with unrelated asynchronous operations.

Consider:
- Executor isolation.
- Bounded concurrency.
- Timeout handling.
- Exception propagation.
- Cancellation behavior.
- Context propagation.

**Follow-up questions**

1. Which pool is normally used by `supplyAsync()` without an executor? The common ForkJoinPool.
2. What is the difference between `thenApply()` and `thenApplyAsync()`? The latter schedules execution asynchronously using a default or supplied executor.
3. Does CompletableFuture guarantee a new thread? No.

</details>

<details>
<summary><strong>Q31. Why does <code>SimpleDateFormat</code> produce incorrect dates under concurrent load?</strong></summary>

**Naive explanation**

`SimpleDateFormat` is mutable and not thread-safe.

Sharing one instance between threads can cause incorrect parsing or formatting.

**Incorrect**

```java
private static final SimpleDateFormat FORMAT =
    new SimpleDateFormat("yyyy-MM-dd");
```

**Correct: modern Java time API**

```java
private static final DateTimeFormatter FORMAT =
    DateTimeFormatter.ofPattern("yyyy-MM-dd");

String formatted =
    LocalDate.now().format(FORMAT);
```

**Deep dive**

`DateTimeFormatter` is immutable and thread-safe.

For timestamps, be explicit about:
- Time zone.
- Offset.
- Locale.
- Daylight saving behavior.
- Whether the value represents an instant or a local date/time.

**Follow-up questions**

1. Is `DateTimeFormatter` thread-safe? Yes.
2. What should represent a point in time? Usually `Instant`.
3. What should represent a date without a time zone? `LocalDate`.

</details>

<details>
<summary><strong>Q32. Spring Boot takes 90 seconds to start, and Kubernetes repeatedly restarts it. How do you diagnose it?</strong></summary>

**Naive explanation**

The application may not be ready when Kubernetes starts checking it.

If a liveness probe fails during initialization, Kubernetes may restart the container repeatedly.

**Expert answer**

First, determine whether the application is:
- Actually failing.
- Still initializing.
- Ready but slow.
- Blocked on external dependencies.

Use the correct Kubernetes probes.

```text
Container starts
      |
      v
Startup probe
      |
      v
Initialization completes
      |
      v
Readiness probe
      |
      v
Receives traffic
      |
      v
Liveness probe monitors health
```

**Deep technical understanding**

Investigate:
- Application startup logs.
- Spring bean initialization.
- Database connection delays.
- DNS and network delays.
- External service calls during startup.
- Classpath scanning.
- Large dependency initialization.
- JVM warm-up.
- Resource throttling.
- Container memory and CPU limits.

Use Spring Boot Actuator health endpoints where appropriate.

Probe semantics:

- Startup probe: protects slow-starting containers from premature liveness checks.
- Readiness probe: determines whether the pod should receive traffic.
- Liveness probe: detects a container that needs restarting.

Do not make liveness depend on every downstream service. A temporary database outage should not necessarily restart every application pod and amplify the incident.

**Follow-up questions**

1. Should readiness fail when PostgreSQL is unavailable? It depends on whether the application can safely serve any traffic without PostgreSQL.
2. What is the difference between a startup and liveness probe? Startup handles initialization; liveness handles ongoing process health.
3. How do you optimize Spring Boot startup? Profile startup, remove unnecessary work, optimize bean initialization, and defer nonessential initialization where appropriate.

</details>

# Final Review — 32 Additional Interview Prompts

## Coding and collections

1. Factorial using BigInteger.
2. Middle of linked list in one traversal.
3. Parse currency-like strings.
4. Balanced brackets.
5. Binary conversion and consecutive zeros.
6. Nearest common superclass.
7. Java collection selection.
8. Strategy pattern for region-specific scheduling.

## JVM and concurrency

9. Deadlock in account transfers.
10. Four-thread ordered printing.
11. Spring Boot multithreading.
12. JVM architecture and memory.
29. ThreadPoolExecutor with unbounded queue.
30. CompletableFuture common pool.
31. SimpleDateFormat thread safety.

## Spring and databases

13. Caught exceptions in @Transactional.
14. Checked-exception rollback.
15. @Value constructor initialization.
16. Circular dependencies after Spring Boot upgrade.
17. PostgreSQL connection exhaustion.
18. Hibernate batching.
19. LazyInitializationException.

## Kafka and Redis

20. Kafka ordering after partition expansion.
21. Kafka delivery semantics.
22. Redis maxmemory.
23. Redis Cluster hot node.

## Security and language behavior

24. JWT logout and revocation.
25. Stream.toList immutability.
26. Long comparison with ==.
27. ConcurrentModificationException.
28. Suppressed exceptions in try-with-resources.
32. Spring Boot startup and Kubernetes restarts.

---

# Interview Preparation Strategy

For these questions, focus on explaining the mechanism rather than memorizing the answer.

For every coding question, be able to:
- Explain the naive solution.
- Explain the optimized solution.
- State time and space complexity.
- Identify edge cases.
- Write clean Java 21 code.
- Explain why the solution works.

For production questions, be able to:
- Identify the failure mode.
- Explain the underlying framework or JVM behavior.
- Propose a safe fix.
- Discuss concurrency and failure recovery.
- Explain monitoring and prevention.

**Important:** Questions 9–12, 13–23, and 29–32 are especially valuable for senior backend interviews because they test interactions between Java internals, Spring behavior, infrastructure, and distributed systems.
