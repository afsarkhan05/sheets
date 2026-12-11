# 16 — Design Patterns & SOLID Principles

**Filename:** `16-design-patterns-solid.md`

**Scope:** 14 senior Java backend interview topics

---

## Q1. Explain the SOLID principles with Java examples.

<details>
<summary>Q1. Explain the SOLID principles with Java examples.</summary>

### 1. Interview-ready answer

SOLID is a set of five object-oriented design principles that help create software that is maintainable, extensible, testable, and less tightly coupled.

1. **S — Single Responsibility Principle:** A class should have one primary reason to change.
2. **O — Open/Closed Principle:** Software entities should be open for extension but closed for modification.
3. **L — Liskov Substitution Principle:** A subtype should be usable wherever its parent type is expected without breaking correctness.
4. **I — Interface Segregation Principle:** Clients should not depend on methods they do not use.
5. **D — Dependency Inversion Principle:** High-level modules should depend on abstractions rather than concrete low-level implementations.

### 2. Simple explanation

Imagine an order-processing application:

- OrderService handles order business logic, not email formatting.
- New payment methods should be added without rewriting OrderService.
- A CreditCardPayment implementation should honor the PaymentProcessor contract.
- A reporting client should not implement unrelated payment operations.
- OrderService should depend on a PaymentProcessor interface, not a specific payment provider.

### 3. Technical deep dive

**SRP — Single Responsibility**

Bad design:

```java
class OrderService {
    void createOrder() { }
    void sendEmail() { }
    void generateInvoice() { }
    void saveToDatabase() { }
}
```

Better separation:

```java
class OrderService {
    private final OrderRepository repository;
    private final NotificationService notificationService;

    OrderService(
            OrderRepository repository,
            NotificationService notificationService) {
        this.repository = repository;
        this.notificationService = notificationService;
    }

    void createOrder(Order order) {
        repository.save(order);
        notificationService.notifyCustomer(order);
    }
}
```

The service coordinates the use case; dedicated components own persistence and notification responsibilities.

**OCP — Open/Closed**

Instead of modifying a large switch statement every time a payment method is introduced, use polymorphism.

```java
interface PaymentProcessor {
    void pay(BigDecimal amount);
}

class CardPaymentProcessor implements PaymentProcessor {
    public void pay(BigDecimal amount) {
        // Card payment
    }
}

class BankPaymentProcessor implements PaymentProcessor {
    public void pay(BigDecimal amount) {
        // Bank payment
    }
}
```

**LSP — Liskov Substitution**

If a subclass strengthens preconditions, weakens postconditions, or violates the parent's expected behavior, it may violate LSP.

For example, a `ReadOnlyAccount` should not extend an `Account` contract that promises withdrawals if it cannot support them.

**ISP — Interface Segregation**

Bad:

```java
interface Worker {
    void work();
    void eat();
    void sleep();
}
```

A machine worker may not eat or sleep.

Better:

```java
interface Workable {
    void work();
}

interface Feedable {
    void eat();
}
```

**DIP — Dependency Inversion**

```java
class OrderService {
    private final PaymentProcessor processor;

    OrderService(PaymentProcessor processor) {
        this.processor = processor;
    }
}
```

The service depends on a contract. Spring can inject the appropriate implementation.

### 4. Production relevance

SOLID is particularly useful when:

- Payment providers change.
- New notification channels are introduced.
- Multiple teams own different capabilities.
- Business logic must be tested independently.
- Integrations need to be replaced without rewriting core workflows.

### 5. Follow-up questions

1. **Does SOLID mean creating one class per method?** No. SRP is about reasons to change, not class size.
2. **Can SOLID be overused?** Yes. Excessive abstraction creates unnecessary complexity.
3. **Which principles are most useful in Spring Boot?** DIP through constructor injection, OCP through strategy-based extensions, and SRP through focused services.

**Interview tip:** Explain the business problem first, then show how the principle improves the design. Avoid simply reciting definitions.

</details>

---

## Q2. How do you implement a thread-safe Singleton in Java? What are its pitfalls?

<details>
<summary>Q2. How do you implement a thread-safe Singleton in Java? What are its pitfalls?</summary>

### 1. Interview-ready answer

Singleton ensures that a class has one instance within its intended scope and provides a way to access it.

Common implementations include:

- Eager initialization.
- Synchronized lazy initialization.
- Double-checked locking.
- Initialization-on-demand holder.
- Enum Singleton.

For most Java applications, an enum or initialization-on-demand holder is a simple and safe option.

### 2. Simple explanation

Imagine a configuration registry that should have one shared instance inside a JVM.

Multiple threads requesting the registry should receive the same instance.

### 3. Technical deep dive

**Eager initialization**

```java
public final class AppConfig {
    private static final AppConfig INSTANCE =
            new AppConfig();

    private AppConfig() {}

    public static AppConfig getInstance() {
        return INSTANCE;
    }
}
```

Simple and thread-safe due to class initialization guarantees, but the object is created even if never used.

**Initialization-on-demand holder**

```java
public final class AppConfig {
    private AppConfig() {}

    private static class Holder {
        private static final AppConfig INSTANCE =
                new AppConfig();
    }

    public static AppConfig getInstance() {
        return Holder.INSTANCE;
    }
}
```

The holder class is initialized only when `getInstance()` is first called.

**Double-checked locking**

```java
public final class AppConfig {
    private static volatile AppConfig instance;

    private AppConfig() {}

    public static AppConfig getInstance() {
        if (instance == null) {
            synchronized (AppConfig.class) {
                if (instance == null) {
                    instance = new AppConfig();
                }
            }
        }
        return instance;
    }
}
```

`volatile` is essential. It prevents unsafe publication caused by instruction reordering and establishes the required visibility guarantees.

**Enum Singleton**

```java
public enum Registry {
    INSTANCE;

    public void register(String key) {
        // Registration logic
    }
}
```

Enum serialization and standard enum handling provide strong protection against common Singleton problems.

### 4. Important production pitfalls

- A Singleton is generally one instance per class loader, not necessarily one instance across an entire distributed system.
- In Kubernetes, each application pod has its own JVM and therefore its own Singleton.
- Mutable Singleton state can introduce concurrency bugs.
- Serialization and reflection can complicate ordinary Singleton implementations.
- Singleton can become a global-state dependency that makes unit testing harder.

**Spring nuance:** A Spring bean is singleton-scoped by default, but this means one bean instance per Spring application context. It is not automatically thread-safe.

### 5. Follow-up questions

1. **Is a Spring singleton bean thread-safe?** No. Spring controls its lifecycle and scope, not the safety of mutable shared state.
2. **Does Singleton work across multiple pods?** No. Use a distributed coordination mechanism when global coordination is required.
3. **Why is volatile needed in double-checked locking?** To ensure correct visibility and safe publication under the Java Memory Model.

</details>

---

## Q3. What is the difference between Factory Method and Abstract Factory?

<details>
<summary>Q3. What is the difference between Factory Method and Abstract Factory?</summary>

### 1. Interview-ready answer

Both patterns encapsulate object creation, but they solve different problems.

- **Factory Method** provides a method for creating an object while allowing subclasses or implementations to decide which concrete product to create.
- **Abstract Factory** provides an interface for creating families of related objects without exposing their concrete classes.

### 2. Simple explanation

Factory Method: Choose which payment processor to create.

Abstract Factory: Choose an entire family of infrastructure components, such as AWS storage, messaging, and monitoring implementations.

### 3. Technical deep dive

**Factory Method**

```java
interface Notification {
    void send(String message);
}

class EmailNotification implements Notification {
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

class SmsNotification implements Notification {
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

class NotificationFactory {
    Notification create(String type) {
        return switch (type) {
            case "EMAIL" -> new EmailNotification();
            case "SMS" -> new SmsNotification();
            default -> throw new IllegalArgumentException(type);
        };
    }
}
```

This is a simple factory-style implementation. A strict GoF Factory Method typically uses an overridable creation method in a creator hierarchy.

**Abstract Factory**

```java
interface Storage {
    void save(String key, byte[] data);
}

interface MessagePublisher {
    void publish(String message);
}

interface CloudFactory {
    Storage createStorage();
    MessagePublisher createPublisher();
}
```

An AWS factory could return S3 storage and an SNS/SQS publisher; another factory could return the equivalent Azure implementations.

### 4. Production relevance

Abstract Factory is useful when components must remain compatible as a family.

For example:

- AWS deployment: S3 + SQS.
- Azure deployment: Blob Storage + Service Bus.
- Local testing: filesystem + in-memory message publisher.

Avoid introducing an Abstract Factory if only one object needs to be created.

### 5. Follow-up questions

1. **Is a factory the same as dependency injection?** No. A factory creates objects; dependency injection supplies dependencies to consumers.
2. **Can Spring replace factories?** Spring bean configuration and conditional beans can handle many object-selection scenarios.
3. **When would you choose Abstract Factory?** When multiple related objects must be created consistently as a compatible family.

</details>

---

## Q4. Explain the Builder pattern. How does it support immutability?

<details> <summary>Q4. Explain the Builder pattern. How does it support immutability?</summary>

### 1. Interview-ready answer

Builder is a creational design pattern that separates the construction of a complex object from its representation.

It is useful when an object has many optional parameters, complex validation rules, or multiple construction steps.

It supports immutability by allowing all values to be collected before constructing the final object, whose fields can then be final and have no setters.

### 2. Simple explanation

Instead of passing ten constructor arguments, build an object step by step and create it when ready.

### 3. Technical deep dive

```java
public final class Customer {
    private final String name;
    private final String email;
    private final String phone;

    private Customer(Builder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.phone = builder.phone;
    }

    public static class Builder {
        private final String name;
        private String email;
        private String phone;

        public Builder(String name) {
            this.name = Objects.requireNonNull(name);
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public Builder phone(String phone) {
            this.phone = phone;
            return this;
        }

        public Customer build() {
            return new Customer(this);
        }
    }
}
```

Usage:

```java
Customer customer = new Customer.Builder("Alex")
        .email("alex@example.com")
        .phone("123456789")
        .build();
```

**Java 21 alternative:** Records are useful for concise immutable data carriers:

```java
public record CustomerRequest(
        String name,
        String email,
        String phone) {}
```

Records do not automatically provide a Builder, and immutability is shallow if their components reference mutable objects.

### 4. Production considerations

- Validate mandatory fields in `build()`.
- Defensively copy mutable collections and arrays.
- Do not expose mutable internal references.
- Use records for simple data carriers; use Builder for complex construction.
- Avoid generating builders for every trivial class.

### 5. Follow-up questions

1. **Are records deeply immutable?** No. Their component references are final, but referenced objects can still be mutable.
2. **Builder vs telescoping constructors?** Builder is easier to read and maintain when many optional parameters exist.
3. **Can Lombok generate builders?** Yes, `@Builder` can reduce boilerplate, but validation and immutability still need deliberate design.

</details>

---

## Q5. Explain the Strategy pattern. How can it replace large if/else or switch statements?

<details> <summary>Q5. Explain the Strategy pattern. How can it replace large if/else or switch statements?</summary>

### 1. Interview-ready answer

Strategy is a behavioral design pattern that defines a family of interchangeable algorithms, encapsulates each algorithm, and allows the application to select one at runtime.

It reduces conditional complexity and supports the Open/Closed Principle.

### 2. Simple explanation

Different customers may have different discount rules. Instead of putting every rule inside one large method, create a separate strategy for each rule.

### 3. Technical deep dive

```java
interface DiscountStrategy {
    BigDecimal apply(BigDecimal amount);
}

class RegularDiscount implements DiscountStrategy {
    public BigDecimal apply(BigDecimal amount) {
        return amount.multiply(new BigDecimal("0.95"));
    }
}

class PremiumDiscount implements DiscountStrategy {
    public BigDecimal apply(BigDecimal amount) {
        return amount.multiply(new BigDecimal("0.85"));
    }
}
```

A service can select the strategy:

```java
class DiscountService {
    private final Map<CustomerType, DiscountStrategy> strategies;

    DiscountService(List<DiscountStrategy> implementations) {
        // In a real application, register each strategy
        // with its corresponding customer type.
        this.strategies = Map.of(
            CustomerType.REGULAR, new RegularDiscount(),
            CustomerType.PREMIUM, new PremiumDiscount()
        );
    }

    BigDecimal calculate(
            CustomerType type,
            BigDecimal amount) {
        var strategy = strategies.get(type);

        if (strategy == null) {
            throw new IllegalArgumentException("Unsupported type");
        }

        return strategy.apply(amount);
    }
}
```

In Spring Boot, inject a collection of strategy beans and build a registry. A qualifier or explicit key method can be used to avoid relying on class names.

### 4. Production example

A region-specific scheduler:

- US scheduling strategy.
- Europe scheduling strategy.
- Asia scheduling strategy.

A registry maps region to strategy. Adding a new region does not require modifying a giant conditional statement.

### 5. Follow-up questions

1. **Strategy vs Factory?** Strategy selects or encapsulates behavior; Factory encapsulates object creation.
2. **Strategy vs State?** Strategy selects an algorithm; State changes behavior based on an object's internal state and transitions.
3. **Is switch always bad?** No. A small, stable switch can be clearer. Use Strategy when behavior varies independently or keeps growing.

</details>

---

## Q6. Explain the Observer pattern and its relationship to event-driven architecture.

<details> <summary>Q6. Explain the Observer pattern and its relationship to event-driven architecture.</summary>

### 1. Interview-ready answer

Observer defines a one-to-many relationship between objects. When the subject changes state or publishes an event, registered observers are notified.

It supports loose coupling between event producers and consumers.

### 2. Simple explanation

When an order is placed, multiple interested components may react:

- Send confirmation email.
- Update analytics.
- Reserve inventory.
- Notify a shipping system.

The order service should not need to know every consumer's implementation.

### 3. Technical deep dive

A basic in-process example:

```java
interface OrderListener {
    void onOrderCreated(Order order);
}

class EmailListener implements OrderListener {
    public void onOrderCreated(Order order) {
        // Send email
    }
}

class OrderPublisher {
    private final List<OrderListener> listeners;

    OrderPublisher(List<OrderListener> listeners) {
        this.listeners = listeners;
    }

    void publish(Order order) {
        listeners.forEach(
            listener -> listener.onOrderCreated(order)
        );
    }
}
```

This is synchronous and in-process. If one listener fails or blocks, it can affect the publisher.

**Distributed Observer-style architecture:**

```text
Order Service
     |
     | OrderCreated event
     v
   Kafka
     |
     +----> Email Consumer
     |
     +----> Inventory Consumer
     |
     +----> Analytics Consumer
```

Kafka provides durable, asynchronous event distribution. It is not simply the GoF Observer pattern; it introduces distributed delivery, partitions, offsets, retries, and consumer-group semantics.

### 4. Production considerations

- Avoid coupling event publication to every consumer's availability.
- Use the transactional outbox when database updates and event publication must be coordinated.
- Consumers should be idempotent.
- Define event schemas and compatibility rules.
- Handle retries, dead-letter topics, ordering, and duplicate delivery.
- Avoid publishing sensitive data unnecessarily.

### 5. Follow-up questions

1. **Observer vs Pub/Sub?** Observer is commonly in-process and direct; Pub/Sub usually introduces a broker or intermediary.
2. **Can Kafka guarantee exactly-once business processing?** Not automatically. Idempotency and transaction boundaries still matter.
3. **What happens if a listener fails?** Define whether to retry, isolate the failure, or persist the event for later processing.

</details>

---

## Q7. Explain Decorator vs Proxy. How does Spring AOP use proxies?

<details> <summary>Q7. Explain Decorator vs Proxy. How does Spring AOP use proxies?</summary>

### 1. Interview-ready answer

Both Decorator and Proxy wrap another object and expose a similar interface, but their intent differs.

- **Decorator:** Adds behavior or responsibilities dynamically.
- **Proxy:** Controls access to an object, often for security, lazy loading, remote access, or lifecycle management.

Spring AOP commonly uses proxies to apply cross-cutting behavior such as transactions, method security, and caching.

### 2. Simple explanation

- Decorator: Add logging, compression, or metrics around an operation.
- Proxy: Intercept a call before it reaches the actual object, for example to check authorization.

### 3. Technical deep dive

**Decorator example**

```java
interface DataSource {
    String read();
}

class FileDataSource implements DataSource {
    public String read() {
        return "data";
    }
}

class LoggingDataSource implements DataSource {
    private final DataSource delegate;

    LoggingDataSource(DataSource delegate) {
        this.delegate = delegate;
    }

    public String read() {
        System.out.println("Reading data");
        return delegate.read();
    }
}
```

**Spring AOP proxy**

```java
@Service
class PaymentService {

    @Transactional
    public void processPayment() {
        // Database work
    }
}
```

Spring can create a proxy around `PaymentService`. The proxy starts or joins a transaction, invokes the target method, then commits or rolls back according to the transaction rules.

Spring uses JDK dynamic proxies when appropriate for interface-based proxying, or class-based proxies through CGLIB.

### 4. Critical Spring pitfalls

- Self-invocation usually bypasses proxy interception: calling another `@Transactional` method using `this` does not go through the proxy.
- Private methods generally cannot be intercepted through standard proxy-based transaction management.
- Final classes/methods create limitations for class-based proxying.
- Proxy-based behavior requires calls to pass through the proxy.
- An annotation alone does not guarantee that the expected advice is applied.

### 5. Follow-up questions

1. **JDK proxy vs CGLIB?** JDK proxies implement interfaces; CGLIB creates subclasses for class-based proxying.
2. **Why does self-invocation break `@Transactional`?** The internal call does not pass through the Spring proxy.
3. **Is Spring AOP the same as AspectJ?** No. Spring AOP is primarily proxy-based; AspectJ can weave aspects into bytecode.

</details>

---

## Q8. Explain Adapter and Facade patterns. What problem does each solve?

<details> <summary>Q8. Explain Adapter and Facade patterns. What problem does each solve?</summary>

### 1. Interview-ready answer

- **Adapter:** Converts one interface into another interface expected by a client.
- **Facade:** Provides a simplified interface over a complex subsystem.

Adapter focuses on compatibility; Facade focuses on simplification.

### 2. Simple explanation

Adapter: Your application expects `PaymentGateway`, but a third-party provider exposes a different API. The adapter translates between them.

Facade: Your checkout process needs inventory, payment, and shipping. A facade exposes one simple checkout operation that coordinates those systems.

### 3. Technical deep dive

**Adapter**

```java
interface PaymentGateway {
    void charge(BigDecimal amount);
}

class ExternalProvider {
    void makePayment(double amount) {
        // Third-party API
    }
}

class PaymentAdapter implements PaymentGateway {
    private final ExternalProvider provider;

    PaymentAdapter(ExternalProvider provider) {
        this.provider = provider;
    }

    public void charge(BigDecimal amount) {
        provider.makePayment(amount.doubleValue());
    }
}
```

For real payment integrations, avoid converting monetary values to `double`; use the provider's decimal or minor-unit representation.

**Facade**

```java
class CheckoutFacade {
    private final InventoryService inventory;
    private final PaymentService payment;
    private final ShippingService shipping;

    void checkout(Order order) {
        inventory.reserve(order);
        payment.charge(order);
        shipping.createShipment(order);
    }
}
```

This is a simplified illustration. Real checkout workflows need durable state, failure handling, idempotency, and possibly Saga orchestration.

### 4. Production relevance

- Adapter: Integrate a legacy API or third-party provider without spreading its contract throughout the codebase.
- Facade: Provide a simplified application-level use case over several internal services.

### 5. Follow-up questions

1. **Adapter vs Facade?** Adapter translates interfaces; Facade simplifies a subsystem.
2. **Can a Facade call multiple microservices?** Yes, but it must manage timeouts, partial failures, and distributed consistency.
3. **Is an API Gateway a Facade?** It can serve a similar simplification role, but an API Gateway also handles routing, authentication, throttling, and other edge concerns.

</details>

---

## Q9. Explain Template Method and Chain of Responsibility patterns.

<details> <summary>Q9. Explain Template Method and Chain of Responsibility patterns.</summary>

### 1. Interview-ready answer

**Template Method** defines the skeleton of an algorithm in a base class while allowing subclasses to customize selected steps.

**Chain of Responsibility** passes a request through a sequence of handlers. Each handler can process the request, reject it, or pass it to the next handler.

### 2. Simple explanation

Template Method: Every report follows the same overall process, but each report type implements its own data extraction.

Chain of Responsibility: An HTTP request passes through authentication, authorization, validation, and rate-limiting handlers.

### 3. Technical deep dive

**Template Method**

```java
abstract class ReportGenerator {

    public final void generate() {
        fetchData();
        transform();
        export();
    }

    protected abstract void fetchData();

    protected void transform() {
        // Common transformation
    }

    protected abstract void export();
}
```

The `final` method protects the overall algorithm structure while allowing selected steps to vary.

**Chain of Responsibility**

```java
interface Handler {
    void handle(Request request, Handler next);
}
```

A practical Spring Boot example is the servlet filter chain or Spring Security filter chain. Each filter can perform work and decide whether to continue.

### 4. Production relevance

Template Method works when the workflow is stable but some steps vary.

Chain of Responsibility works when handlers need to be composed, reordered, enabled, or extended independently.

Be careful with:

- Hidden execution order.
- Handlers silently skipping required work.
- Excessively long chains.
- Error handling that becomes difficult to trace.

### 5. Follow-up questions

1. **Template Method vs Strategy?** Template Method uses inheritance to vary steps; Strategy uses composition to replace an algorithm.
2. **Is Spring Security a Chain of Responsibility?** Its filter processing is a common practical example of a filter chain.
3. **Can handlers be asynchronous?** Yes, but ordering, context propagation, and failure semantics must be designed explicitly.

</details>

---

## Q10. Explain Dependency Inversion Principle vs Dependency Injection.

<details> <summary>Q10. Explain Dependency Inversion Principle vs Dependency Injection.</summary>

### 1. Interview-ready answer

Dependency Inversion Principle is a design principle: high-level business logic should depend on abstractions rather than concrete low-level implementations.

Dependency Injection is a technique for supplying an object's dependencies from outside rather than having the object construct them itself.

DI is one way to implement DIP, but the two concepts are not interchangeable.

### 2. Simple explanation

DIP says: "Depend on a contract."

DI says: "Let someone else provide the implementation."

### 3. Technical deep dive

Without DIP:

```java
class OrderService {
    private final MySqlOrderRepository repository =
            new MySqlOrderRepository();
}
```

The business service is tightly coupled to a specific database implementation.

With DIP:

```java
interface OrderRepository {
    void save(Order order);
}

class OrderService {
    private final OrderRepository repository;

    OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
```

Spring configuration:

```java
@Repository
class JpaOrderRepository implements OrderRepository {
    public void save(Order order) {
        // Persist through JPA
    }
}

@Service
class OrderService {
    private final OrderRepository repository;

    OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
```

Spring resolves the dependency and injects the matching bean.

### 4. Production considerations

- Prefer constructor injection for required dependencies.
- Avoid field injection because it hides dependencies and complicates unit testing.
- Keep interfaces meaningful; do not create an interface for every class without a reason.
- Use qualifiers or explicit configuration when multiple implementations exist.

### 5. Follow-up questions

1. **Is DI always necessary?** No. Simple value objects and local helper objects can be constructed directly.
2. **Why constructor injection?** It makes required dependencies explicit and supports immutability.
3. **Can DIP exist without a DI framework?** Yes. Dependencies can be supplied manually through constructors or factories.

</details>

---

## Q11. Explain Hexagonal Architecture and Clean Architecture.

<details>
<summary>Q11. Explain Hexagonal Architecture and Clean Architecture.</summary>

### 1. Interview-ready answer

Both architectures aim to isolate business logic from infrastructure details.

**Hexagonal Architecture**, also known as Ports and Adapters, defines application ports and external adapters. The domain and application logic should not depend on external technologies.

**Clean Architecture** organizes code into layers with a dependency rule: source-code dependencies point inward toward business rules.

### 2. Simple explanation

The business should not care whether an order is stored in PostgreSQL, MongoDB, or an in-memory database.

The business should also not care whether an incoming request came from REST, Kafka, or a scheduled job.

### 3. Technical deep dive

Example structure:

```text
order-service/
  domain/
    Order.java
    OrderRepository.java
  application/
    CreateOrderUseCase.java
  adapters/
    in/
      OrderRestController.java
      OrderKafkaConsumer.java
    out/
      JpaOrderRepository.java
  infrastructure/
    configuration/
```

The application defines a port:

```java
public interface OrderRepository {
    void save(Order order);
}
```

The infrastructure adapter implements it:

```java
@Repository
class JpaOrderRepositoryAdapter
        implements OrderRepository {
    // Translate domain operations into JPA operations
}
```

The direction of dependency matters:

```text
REST Controller ----\
Kafka Consumer ------> Application Use Case ---> Domain
Scheduled Job ------/           |
                                v
                         Repository Port
                                ^
                                |
                         JPA Adapter
```

### 4. Production trade-offs

Benefits:

- Easier unit testing.
- Infrastructure can change with less impact on business logic.
- Multiple entry points can reuse the same use case.
- Clearer ownership of business rules.

Costs:

- More interfaces and mapping code.
- Potential over-abstraction for simple CRUD applications.
- Requires discipline to prevent domain objects from depending on framework classes.

### 5. Follow-up questions

1. **Is Hexagonal Architecture the same as Clean Architecture?** They share dependency inversion goals but use different conceptual structures and terminology.
2. **Should JPA entities be domain entities?** They can be, but separating persistence models from domain models may help when persistence concerns distort business rules.
3. **Where should transaction boundaries live?** Usually around application use cases, with infrastructure/framework support.

</details>

---

## Q12. Explain DDD basics: Aggregates, Entities and Value Objects.

<details>
<summary>Q12. Explain DDD basics: Aggregates, Entities and Value Objects.</summary>

### 1. Interview-ready answer

Domain-Driven Design is an approach to software design that focuses on modeling complex business domains and aligning software concepts with business language.

Important concepts include:

- **Entity:** An object identified by its identity, which remains meaningful even when its attributes change.
- **Value Object:** An object defined by its values, generally immutable and without independent identity.
- **Aggregate:** A cluster of domain objects treated as a consistency boundary.
- **Aggregate Root:** The entry point through which external code accesses and modifies the aggregate.
- **Bounded Context:** A boundary within which a particular domain model and language have a defined meaning.

### 2. Simple explanation

In an order system:

- Order is an entity.
- Money is a value object.
- Order contains line items.
- Order is the aggregate root that protects order-level business rules.

### 3. Technical deep dive

**Value Object**

```java
public record Money(
        BigDecimal amount,
        Currency currency) {

    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);

        if (amount.signum() < 0) {
            throw new IllegalArgumentException(
                    "Amount cannot be negative");
        }
    }
}
```

**Entity**

```java
class Order {
    private final UUID id;
    private OrderStatus status;

    Order(UUID id) {
        this.id = id;
        this.status = OrderStatus.CREATED;
    }

    void confirm() {
        if (status != OrderStatus.CREATED) {
            throw new IllegalStateException(
                    "Order cannot be confirmed");
        }
        status = OrderStatus.CONFIRMED;
    }
}
```

**Aggregate design**

The Order aggregate should enforce rules such as:

- A cancelled order cannot be shipped.
- A completed order cannot be modified.
- Order lines must satisfy quantity and pricing rules.

External components should not bypass the aggregate root to modify internal state.

### 4. Production considerations

- Keep aggregates small enough to avoid unnecessary contention.
- Design around business invariants, not just database relationships.
- A bounded context may have its own representation of a shared concept.
- Do not assume one database table equals one aggregate.
- Cross-aggregate workflows often require eventual consistency or a Saga.

### 5. Follow-up questions

1. **Entity vs Value Object?** Entity has identity; Value Object is defined by its values.
2. **Can an aggregate contain multiple entities?** Yes, but external access should normally go through its root.
3. **Can an aggregate span multiple microservices?** Usually avoid it. A service should own its consistency boundary; cross-service workflows need distributed coordination.

</details>

---

## Q13. Explain CQRS and Event Sourcing. Are they the same?

<details>
<summary>Q13. Explain CQRS and Event Sourcing. Are they the same?</summary>

### 1. Interview-ready answer

**CQRS (Command Query Responsibility Segregation)** separates the model used to change data from the model used to read data.

**Event Sourcing** stores state changes as a sequence of events rather than storing only the latest state.

They are complementary but independent patterns. CQRS does not require Event Sourcing, and Event Sourcing does not automatically require separate read and write models.

### 2. Simple explanation

Traditional model:

```text
Order table:
id | status
1  | SHIPPED
```

Event Sourcing:

```text
OrderCreated
PaymentAuthorized
OrderPacked
OrderShipped
```

The current order state can be reconstructed by applying the events.

### 3. Technical deep dive

**CQRS architecture**

```text
             Commands
                |
                v
          Command Model
                |
             Database
                |
          Events / Updates
                |
                v
             Read Model
                |
                v
              Queries
```

The write model validates business rules. The read model can be denormalized and optimized for specific queries.

**Event Sourcing**

```text
OrderCreated
      |
PaymentAuthorized
      |
OrderPacked
      |
OrderShipped
```

The event stream is the historical source of truth. Projections build current views.

Important concepts:

- Event schema evolution.
- Event versioning.
- Optimistic concurrency.
- Replay and projection rebuilding.
- Snapshotting for long event streams.
- Idempotent event handlers.
- Outbox or reliable event publication.

### 4. Production trade-offs

Benefits:

- Full audit history.
- Ability to rebuild projections.
- Separate read optimization.
- Historical reconstruction.

Costs:

- More complex operations and debugging.
- Event schema evolution.
- Eventual consistency in projections.
- Replay and duplicate-handling complexity.
- Data retention and privacy requirements.

Use these patterns when the business needs justify the complexity, not merely because they are fashionable.

### 5. Follow-up questions

1. **Does CQRS require Kafka?** No. CQRS is a model separation pattern, not a broker requirement.
2. **How do you handle stale read models?** Define consistency expectations, monitor projection lag, and provide read-your-writes behavior where necessary.
3. **How do you correct a bad event?** Usually append a compensating or corrective event rather than silently modifying historical events.

</details>

---

## Q14. Explain common design anti-patterns: God Class, Anemic Domain Model and Over-Engineering.

<details>
<summary>Q14. Explain common design anti-patterns: God Class, Anemic Domain Model and Over-Engineering.</summary>

### 1. Interview-ready answer

Design anti-patterns are recurring design choices that make software harder to understand, maintain, test, or extend.

Three common examples are:

- **God Class:** One class owns too many responsibilities.
- **Anemic Domain Model:** Domain objects contain mostly data while business rules are placed in unrelated services.
- **Over-Engineering:** Introducing abstractions, frameworks, or complexity beyond the actual requirements.

### 2. Simple explanation

Imagine an OrderService that handles:

- Order validation.
- Payment.
- Inventory.
- Email.
- Reporting.
- Database access.
- Shipping.
- Retry management.

It becomes difficult to test and risky to change.

### 3. Technical deep dive

**God Class**

Symptoms:

- Too many unrelated methods.
- Many dependencies.
- High change frequency.
- Difficult unit tests.
- Multiple reasons to change.

Improve by identifying cohesive responsibilities and extracting focused components.

**Anemic Domain Model**

Example:

```java
class BankAccount {
    BigDecimal balance;
}

class AccountService {
    void withdraw(BankAccount account, BigDecimal amount) {
        account.balance =
                account.balance.subtract(amount);
    }
}
```

A richer domain model can enforce its own invariants:

```java
class BankAccount {
    private BigDecimal balance;

    void withdraw(BigDecimal amount) {
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException();
        }

        if (balance.compareTo(amount) < 0) {
            throw new IllegalStateException(
                    "Insufficient funds");
        }

        balance = balance.subtract(amount);
    }
}
```

An anemic model is not always wrong. It can be perfectly reasonable for simple CRUD applications where business rules are minimal.

**Over-Engineering**

Examples:

- Creating five interfaces for a simple class with one implementation and no expected variation.
- Introducing microservices for a small application.
- Adding distributed caching without a demonstrated performance need.
- Applying CQRS and Event Sourcing to ordinary CRUD workflows.

### 4. Senior-level design judgment

A senior engineer should balance:

- Simplicity.
- Extensibility.
- Operational complexity.
- Team familiarity.
- Business requirements.
- Expected change.

The goal is not maximum abstraction. It is the simplest design that safely supports current requirements and plausible future changes.

### 5. Follow-up questions

1. **Is an anemic domain model always bad?** No. Transaction-script or CRUD-style applications may benefit from it.
2. **How do you identify a God Class?** Look for unrelated responsibilities, excessive dependencies, high change frequency, and poor testability.
3. **How do you avoid over-engineering?** Start with clear requirements, introduce abstractions when variation or complexity justifies them, and refactor as evidence emerges.

**Interview tip:** Demonstrate judgment. Explain why a pattern is appropriate, when it is unnecessary, and what operational cost it introduces.

</details>

---

# Document 16 — Senior Interview Review

## Pattern selection cheat sheet

| Problem                                    | Useful pattern                 |
| ------------------------------------------ | ------------------------------ |
| Multiple interchangeable algorithms        | Strategy                       |
| Complex object construction                | Builder                        |
| Object creation needs abstraction          | Factory Method                 |
| Create compatible families of objects      | Abstract Factory               |
| One-to-many event notification             | Observer                       |
| Add behavior around an object              | Decorator                      |
| Control access to an object                | Proxy                          |
| Convert incompatible interfaces            | Adapter                        |
| Simplify a complex subsystem               | Facade                         |
| Fixed algorithm with customizable steps    | Template Method                |
| Sequential request processing              | Chain of Responsibility        |
| Isolate business logic from infrastructure | Hexagonal / Clean Architecture |
| Model business consistency boundaries      | DDD Aggregates                 |
| Separate read and write models             | CQRS                           |
| Store state changes as events              | Event Sourcing                 |

## Important distinctions to remember

| Comparison                  | Key difference                                   |
| --------------------------- | ------------------------------------------------ |
| DIP vs DI                   | Principle vs implementation technique            |
| Factory vs Strategy         | Object creation vs interchangeable behavior      |
| Strategy vs State           | Select algorithm vs behavior driven by state     |
| Decorator vs Proxy          | Add responsibilities vs control access           |
| Adapter vs Facade           | Interface conversion vs subsystem simplification |
| Template Method vs Strategy | Inheritance vs composition                       |
| CQRS vs Event Sourcing      | Read/write separation vs event-based persistence |
| Entity vs Value Object      | Identity vs value-based equality                 |

## Senior-level scenario questions

1. A payment service has 15 payment types and a large switch statement. How would you redesign it?
2. A Spring singleton service contains a mutable `HashMap` accessed by multiple request threads. What can go wrong?
3. Your application supports AWS and Azure. How would you avoid cloud-specific code spreading throughout the business layer?
4. A domain object has 20 fields and 12 optional constructor parameters. What design would you use?
5. Your team wants to introduce Event Sourcing into a simple CRUD service. How would you evaluate the decision?
6. A `@Transactional` method calls another transactional method in the same class. Why might the inner transaction configuration not apply?
7. A service has become a God Class. How would you refactor it safely without disrupting production?

## Readiness checklist

- [ ] Explain all five SOLID principles with examples.
- [ ] Implement Strategy and Factory in Java.
- [ ] Explain Spring's singleton scope versus thread safety.
- [ ] Explain JDK dynamic proxies and CGLIB.
- [ ] Identify self-invocation limitations in Spring AOP.
- [ ] Explain Hexagonal Architecture and dependency direction.
- [ ] Model an aggregate and identify its invariants.
- [ ] Explain CQRS versus Event Sourcing.
- [ ] Justify when *not* to use a design pattern.
- [ ] Refactor a large conditional workflow into maintainable components.

**Suggested next document:** `17-testing.md` — Unit, Integration, Contract, Testcontainers, Kafka, concurrency, TDD/BDD, coverage, and performance testing.
