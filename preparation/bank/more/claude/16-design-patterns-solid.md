# 16 — Design Patterns & SOLID

<details>
<summary><strong>Q1. Explain each SOLID principle with a Java example.</strong></summary>

### 1. Naive explanation

SOLID is five habits that keep code easy to change: each class does one job, you extend instead of editing, subclasses behave like their parents, interfaces stay small, and high-level code depends on abstractions.

### 2. Deep technical understanding

| Principle | Meaning | Violation smell |
|---|---|---|
| Single Responsibility | One reason to change | A service that validates, persists, emails and formats |
| Open/Closed | Open for extension, closed for modification | Growing `if/else` or `switch` on type |
| Liskov Substitution | Subtypes must honor the parent's contract | `Square extends Rectangle` breaking width/height assumptions |
| Interface Segregation | Small, focused interfaces | A fat interface forcing empty or throwing methods |
| Dependency Inversion | Depend on abstractions, not concrete classes | `new MySqlRepository()` inside business logic |

### 3. Interview-ready answer

I apply SOLID pragmatically: split responsibilities, replace type switches with polymorphism, keep interfaces small, and inject abstractions. I avoid creating abstractions before there is a real second use.

### 4. Practical example

```java
public class OrderService {
    private final PaymentGateway gateway;           // abstraction
    public OrderService(PaymentGateway gateway) { this.gateway = gateway; }
}
```

### Follow-up questions

**Q: Give a real Liskov violation.**

A subclass that throws `UnsupportedOperationException` for an inherited method, or strengthens preconditions, so callers using the base type break.

**Q: Can SOLID be overdone?**

Yes. Excess interfaces and layers for a single implementation add indirection without benefit.

</details>

<details>
<summary><strong>Q2. How do you implement a thread-safe Singleton, and what are the pitfalls?</strong></summary>

### 1. Naive explanation

A singleton guarantees there is only one instance of a class in the application.

### 2. Deep technical understanding

- Eager: `private static final Foo INSTANCE = new Foo();` simple and thread-safe.
- Initialization-on-demand holder: a static inner class holds the instance, giving lazy and thread-safe creation without locking.
- Double-checked locking requires the field to be `volatile`, otherwise a partially constructed object may be visible.
- Enum singleton: safest against reflection and serialization attacks.
- Pitfalls: reflection can call a private constructor, deserialization can create a new instance (implement `readResolve`), multiple class loaders create multiple instances, and global state hurts testing.
- In Spring, singleton scope means one instance per container, not per JVM, and the container manages it.

### 3. Interview-ready answer

I prefer letting the DI container manage single instances. When I need a manual one, I use the holder idiom or an enum, and I avoid mutable global state.

### 4. Practical example

```java
public final class Config {
    private Config() {}
    private static class Holder { static final Config INSTANCE = new Config(); }
    public static Config get() { return Holder.INSTANCE; }
}
```

### Follow-up questions

**Q: Why must the field be `volatile` in double-checked locking?**

Without it, instruction reordering may publish a reference before the constructor finishes.

</details>

<details>
<summary><strong>Q3. Factory Method versus Abstract Factory.</strong></summary>

### 1. Naive explanation

A factory decides which concrete class to create so the caller does not. An abstract factory creates whole families of related objects.

### 2. Deep technical understanding

- Factory Method: one method (or a subclass override) returns a product interface, for example `NotificationFactory.create(type)`.
- Abstract Factory: an interface with several creation methods producing a consistent family, for example a `CloudProvider` factory creating storage, queue and compute clients.
- In Spring, a `Map` of beans keyed by type often replaces a hand-written factory.
- Benefit: callers depend on interfaces and new types are added without changing callers.

### 3. Interview-ready answer

Factory Method hides which implementation is created. Abstract Factory ensures related objects belong to the same family. With Spring I usually inject a map of strategies or use bean qualifiers.

### Follow-up questions

**Q: When is a factory unnecessary?**

When there is a single implementation and no variation, direct injection is enough.

</details>

<details>
<summary><strong>Q4. Builder pattern and immutability.</strong></summary>

### 1. Naive explanation

A builder lets you assemble an object step by step with named values, then produces the finished, unchangeable result.

### 2. Deep technical understanding

- Solves long constructors with many optional parameters (the telescoping constructor problem).
- The product can be immutable: final fields, no setters, defensive copies for collections.
- Validation happens in `build()`, so invalid objects cannot exist.
- Java `record` handles simple immutable data. Builders still help for many optional fields.
- Lombok `@Builder` generates one, but check how it handles collections and defaults.

### 3. Interview-ready answer

I use builders for objects with many optional fields, validate in `build()`, and make the result immutable, which also makes it thread-safe.

### 4. Practical example

```java
Order order = Order.builder()
    .customerId(42L)
    .item("sku-1", 2)
    .build();
```

### Follow-up questions

**Q: Builder or constructor for three required fields?**

A plain constructor or a record is simpler and clearer.

</details>

<details>
<summary><strong>Q5. Strategy pattern and replacing if/else chains.</strong></summary>

### 1. Naive explanation

Instead of one method full of `if type == A ... else if type == B`, you put each behavior in its own class and pick the right one.

### 2. Deep technical understanding

- Define an interface, implement one class per behavior, and select by key.
- Spring can inject all implementations as a map keyed by bean name.
- New behavior means a new class with no edit to existing code, which satisfies Open/Closed.
- Related: the Region-specific scheduler or payment-method routing examples.

### 3. Interview-ready answer

Strategy removes conditional chains by encapsulating each algorithm behind an interface and selecting it through a map or factory. It keeps the code open for extension.

### 4. Practical example

```java
public interface FeeStrategy { BigDecimal fee(BigDecimal amount); }

@Service
public class FeeService {
    private final Map<String, FeeStrategy> strategies;
    public FeeService(Map<String, FeeStrategy> strategies) { this.strategies = strategies; }
    public BigDecimal fee(String region, BigDecimal amount) {
        return strategies.get(region).fee(amount);
    }
}
```

### Follow-up questions

**Q: What if the key is missing?**

Fail fast with a clear exception or define an explicit default strategy.

</details>

<details>
<summary><strong>Q6. Observer pattern and event-driven design in Spring.</strong></summary>

### 1. Naive explanation

A publisher announces something happened, and any interested listeners react, without the publisher knowing who they are.

### 2. Deep technical understanding

- The old `java.util.Observable` is deprecated. Use listeners, `PropertyChangeListener`, or Spring events.
- Spring: `ApplicationEventPublisher.publishEvent(...)` and `@EventListener`.
- `@TransactionalEventListener(phase = AFTER_COMMIT)` runs the listener only after a successful commit, which avoids acting on rolled-back data.
- By default listeners run synchronously in the publisher's thread. `@Async` changes that but loses transaction context.
- In-process events are not durable. For reliable cross-service events use Kafka with an outbox.

### 3. Interview-ready answer

Observer decouples producers from consumers. In Spring I use application events, with `AFTER_COMMIT` for side effects, and use a broker with outbox for anything that must not be lost.

### Follow-up questions

**Q: Why might a listener not see data just saved?**

It may run inside the same transaction before commit, or on another thread before the commit completes.

</details>

<details>
<summary><strong>Q7. Decorator versus Proxy, and how Spring AOP uses proxies.</strong></summary>

### 1. Naive explanation

Both wrap an object with the same interface. A decorator adds behavior. A proxy controls access to the object.

### 2. Deep technical understanding

- Decorator: stackable wrappers (for example buffered, then compressed streams).
- Proxy: stands in for the real object to add lazy loading, security, caching or transactions.
- Spring AOP wraps beans in proxies: JDK dynamic proxies when the bean implements an interface, CGLIB subclass proxies otherwise.
- `@Transactional`, `@Cacheable` and `@Async` work through proxies, so self-invocation within the same class bypasses them.
- Final classes and methods cannot be proxied by CGLIB.

### 3. Interview-ready answer

Decorators layer extra behavior, proxies intercept access. Spring uses proxies to apply cross-cutting concerns, which explains why internal method calls do not trigger them.

### Follow-up questions

**Q: How do you make a self-invoked method transactional?**

Move it to another bean, inject the proxy, or use AspectJ weaving.

</details>

<details>
<summary><strong>Q8. Adapter and Facade patterns.</strong></summary>

### 1. Naive explanation

An adapter makes one interface look like another. A facade gives one simple entry point to a complicated subsystem.

### 2. Deep technical understanding

- Adapter: wraps a third-party or legacy API behind your own interface, so you can swap providers.
- Facade: a high-level service coordinating several lower-level services (payment, inventory, shipping) behind one method.
- Adapters protect the domain from external change, which is central to hexagonal architecture.
- Risk of facade: becoming a God class if it accumulates logic.

### 3. Interview-ready answer

I use adapters at integration boundaries to isolate vendor APIs, and facades to expose a simple use-case API over several collaborators.

### Follow-up questions

**Q: How does an anti-corruption layer relate to Adapter?**

It is a larger adapter that translates an external model into your domain model to keep it clean.

</details>

<details>
<summary><strong>Q9. Template Method and Chain of Responsibility.</strong></summary>

### 1. Naive explanation

Template Method fixes the steps of an algorithm and lets subclasses fill in certain steps. Chain of Responsibility passes a request along a line of handlers until one deals with it.

### 2. Deep technical understanding

- Template Method: base class defines the skeleton, subclasses override hooks. Spring's `JdbcTemplate` uses the related callback form.
- Chain of Responsibility: servlet filters and the Spring Security filter chain, where each handler can process, modify or stop the request.
- Prefer composition and callbacks over deep inheritance when possible.

### 3. Interview-ready answer

Template Method standardizes a workflow with customizable steps. Chain of Responsibility decouples handlers so they can be added, removed or reordered, as in filter chains.

### Follow-up questions

**Q: What is the downside of Template Method?**

It relies on inheritance, which creates tight coupling to the base class.

</details>

<details>
<summary><strong>Q10. Dependency Inversion versus Dependency Injection versus Inversion of Control.</strong></summary>

### 1. Naive explanation

Dependency Inversion is a design rule. Inversion of Control is the idea that a framework calls you. Dependency Injection is a technique to supply dependencies from outside.

### 2. Deep technical understanding

- Dependency Inversion Principle: high-level modules should depend on abstractions, and details depend on those abstractions.
- IoC: control of object creation and flow moves to a container.
- DI: the container passes collaborators through a constructor, setter or field.
- Constructor injection is preferred: immutable dependencies, required collaborators are explicit, easy to test, and cycles surface early.

### 3. Interview-ready answer

DIP is the principle, IoC the broader inversion of flow, and DI the mechanism that implements it. I use constructor injection by default.

### Follow-up questions

**Q: Is using DI the same as following DIP?**

No. Injecting a concrete class everywhere still violates DIP, because the high-level code depends on a detail.

</details>

<details>
<summary><strong>Q11. Explain Hexagonal (Ports and Adapters) and Clean Architecture.</strong></summary>

### 1. Naive explanation

Keep the business rules in the middle and make everything else (web, database, messaging) a plug that connects through interfaces.

### 2. Deep technical understanding

- Core: domain model and use cases, with no framework or I/O dependencies.
- Ports: interfaces the core defines (inbound for use cases, outbound for persistence or messaging).
- Adapters: implementations such as REST controllers, JPA repositories and Kafka publishers.
- Dependency rule: source dependencies point inward only.
- Benefits: testable core, replaceable infrastructure. Cost: more classes and mapping code, which is not worth it for simple CRUD.

### 3. Interview-ready answer

I isolate domain logic behind ports so frameworks and databases are replaceable and the core is unit-testable. I apply it where domain complexity justifies the extra structure.

### Follow-up questions

**Q: How would you test the domain in this style?**

Plain unit tests with fake or in-memory adapters, with no Spring context.

</details>

<details>
<summary><strong>Q12. DDD basics: entities, value objects, aggregates and bounded contexts.</strong></summary>

### 1. Naive explanation

Domain-driven design means modeling the software in the language of the business and drawing clear borders around each part of the model.

### 2. Deep technical understanding

- Entity: has identity that persists over time (`Order`).
- Value object: defined by its values, immutable (`Money`, `Address`).
- Aggregate: a cluster treated as one consistency unit, with an aggregate root as its only entry point.
- Keep aggregates small, reference other aggregates by id, and change one aggregate per transaction.
- Domain events announce facts. Repositories load and save aggregates.
- Bounded context: a boundary inside which a model and its language are consistent. It often maps to a microservice.

### 3. Interview-ready answer

I use DDD to put invariants inside aggregates, model concepts like money as value objects, and align service boundaries with bounded contexts.

### Follow-up questions

**Q: Why reference other aggregates by id?**

It keeps aggregates independent, avoids loading large graphs, and supports separate transactions.

</details>

<details>
<summary><strong>Q13. CQRS and event sourcing: what are they and when do you avoid them?</strong></summary>

### 1. Naive explanation

CQRS separates the model for changing data from the model for reading it. Event sourcing stores the history of changes instead of only the current state.

### 2. Deep technical understanding

- CQRS: commands update a write model, queries read from a model optimized for reads, often updated asynchronously. This implies eventual consistency.
- Event sourcing: state is rebuilt by replaying events. Benefits include a full audit trail and time travel. Costs include versioning events, replay complexity and snapshotting.
- They are independent: you can use CQRS without event sourcing.
- Avoid them for simple CRUD or when the team cannot support the operational complexity.

### 3. Interview-ready answer

I use CQRS when read and write needs differ greatly and eventual consistency is acceptable, and event sourcing only when the history itself has business value.

### Follow-up questions

**Q: How do you handle a user who reads right after writing in CQRS?**

Return the result from the command, read from the write side for that case, or wait for the projection to catch up.

</details>

<details>
<summary><strong>Q14. What are common anti-patterns in backend design?</strong></summary>

### 1. Naive explanation

These are tempting shortcuts that look fine at first and make the system painful later.

### 2. Deep technical understanding

- God class: one class knows and does everything.
- Anemic domain model: entities are just data, and all logic lives in services.
- Shotgun surgery: one change requires edits in many places.
- Premature abstraction: interfaces and layers with only one implementation and no reason.
- Distributed monolith: microservices that must deploy and change together.
- Shared database between services: hidden coupling.
- Golden hammer: using one tool for every problem.
- Catching and swallowing exceptions, and logging and rethrowing repeatedly.

### 3. Interview-ready answer

I watch for responsibilities concentrating in one class, logic divorced from data, and coupling disguised as modularity. I refactor toward cohesive modules and add abstractions only when change demands them.

### Follow-up questions

**Q: How do you spot a distributed monolith?**

Services share a database, release together, or cannot function when any neighbor is down.

</details>
