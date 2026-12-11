# 05 — Hibernate, JPA, SQL & PostgreSQL

**Filename:** `05-hibernate-jpa-sql-postgresql.md`  
**Scope:** Hibernate, JPA, SQL, PostgreSQL internals, query optimization, transactions, and database production engineering.

---

# Section 1 — Hibernate & JPA

<details>
<summary><strong>Q1. What is the difference between JPA, Hibernate, and Spring Data JPA?</strong></summary>

### 1. Interview-ready answer

JPA (Jakarta Persistence) is a Java specification that defines APIs and contracts for object-relational mapping.

Hibernate is an ORM framework and one of the most widely used implementations of the JPA specification. It handles entity mapping, SQL generation, persistence context management, dirty checking, and database interactions.

Spring Data JPA is an abstraction built on top of JPA. It simplifies data-access code through repository interfaces, derived query methods, pagination, sorting, and query abstractions.

### 2. Simple explanation

- **JPA:** The rules and contract.
- **Hibernate:** The engine that implements those rules.
- **Spring Data JPA:** The convenience layer that reduces repository boilerplate.

### 3. Technical deep dive

A typical Spring Boot persistence call follows this path:

`Service → Spring Data Repository Proxy → EntityManager → Hibernate → JDBC → Database`

Spring Data creates repository implementations at runtime. The JPA `EntityManager` delegates persistence operations to the configured provider, commonly Hibernate.

JPA is not itself a database driver or ORM implementation. Hibernate can also be used directly without Spring Data JPA.

### 4. Practical example

```java
public interface OrderRepository
        extends JpaRepository<Order, UUID> {

    List<Order> findByStatus(OrderStatus status);
}
```

Spring Data derives the query from the method name and delegates execution through the JPA provider.

### 5. Follow-up questions

1. Can Hibernate be used without Spring Data JPA? **Yes.** Use `EntityManager` or Hibernate's native APIs.
2. Can JPA work with another provider? **Yes.** For example, EclipseLink.
3. What happens internally when `repository.save()` is called? Spring Data determines whether to persist or merge the entity, then delegates to the `EntityManager`.

**Common mistake:** Saying JPA and Hibernate are the same thing. One is a specification; the other is an implementation.

</details>

<details>
<summary><strong>Q2. Explain the Hibernate entity lifecycle: transient, persistent, detached, and removed.</strong></summary>

### 1. Interview-ready answer

A Hibernate entity moves through four major lifecycle states:

- **Transient:** A newly created Java object that is not associated with a persistence context.
- **Persistent/Managed:** An entity associated with an active persistence context. Hibernate tracks its changes.
- **Detached:** An entity that was previously managed but is no longer associated with the persistence context.
- **Removed:** A managed entity marked for deletion. The SQL DELETE is generally executed when the persistence context flushes.

### 2. Simple explanation

Think of the persistence context as Hibernate's tracking area:

- Create object → Transient.
- Save/manage object → Persistent.
- Close or clear context → Detached.
- Call remove → Removed.

### 3. Technical deep dive

```java
Order order = new Order(); // Transient

entityManager.persist(order); // Managed

order.setStatus(OrderStatus.SHIPPED);
// Dirty checking detects the change.

entityManager.detach(order); // Detached

// Alternatively:
entityManager.remove(managedOrder); // Removed
```

Important distinctions:

- `persist()` makes a new entity managed.
- `detach()` removes one entity from tracking.
- `clear()` detaches all managed entities.
- `merge()` copies state from a detached object into a managed instance; it does not necessarily reattach the original Java object.
- `remove()` marks a managed entity for deletion.

SQL execution can happen at flush time rather than exactly when the Java method is called.

### 4. Follow-up questions

1. What happens if a detached entity is modified? Hibernate does not automatically detect the change.
2. Does `merge()` return the same object? Not necessarily. Use the returned managed instance.
3. What is the difference between `detach()` and `clear()`? One detaches a specific entity; the other clears the entire persistence context.

**Common mistake:** Assuming `merge()` turns the original detached object into a managed object.

</details>

<details>
<summary><strong>Q3. What is the persistence context, and how does dirty checking work?</strong></summary>

### 1. Interview-ready answer

The persistence context is the set of managed entity instances maintained by a JPA `EntityManager`.

Hibernate tracks managed entities and their persistent state. During flush, it detects changes to managed entities and generates the necessary SQL UPDATE statements. This automatic change detection is called dirty checking.

### 2. Simple explanation

You load an order, change its status, and commit the transaction. You do not need to call an explicit update method. Hibernate detects the change and writes it to the database.

### 3. Technical deep dive

```java
@Transactional
public void shipOrder(UUID id) {
    Order order = orderRepository.findById(id)
            .orElseThrow();

    order.setStatus(OrderStatus.SHIPPED);
}
```

Conceptually:

1. Hibernate loads the entity.
2. The entity becomes managed.
3. Hibernate maintains information about its persistent state.
4. Application code changes the object.
5. At flush, Hibernate checks whether persistent state changed.
6. Hibernate generates an UPDATE statement.

The persistence context also provides identity guarantees: within the same persistence context, loading the same entity type and identifier normally returns the same managed instance.

Dirty checking has a performance cost. Managing thousands of entities in one long transaction can consume memory and increase flush-time work.

For bulk processing, consider periodic `flush()` and `clear()`, JDBC batching, or bulk JPQL operations where appropriate.

### 4. Follow-up questions

1. When does Hibernate flush? Before transaction commit and at certain query execution points, depending on flush mode.
2. Does dirty checking work for detached entities? No.
3. Can bulk JPQL updates bypass dirty checking? Yes. They operate directly against the database and can leave already-managed entities stale.

**Common mistake:** Keeping a persistence context open for an entire large batch without controlling memory usage.

</details>

<details>
<summary><strong>Q4. Explain first-level and second-level Hibernate caching.</strong></summary>

### 1. Interview-ready answer

Hibernate supports multiple cache levels.

**First-level cache** is associated with the persistence context and is enabled by default. It ensures that repeated loads of the same entity within one persistence context can reuse the same managed instance.

**Second-level cache** is associated with the SessionFactory and can be shared across multiple sessions. It is optional and requires explicit configuration and a cache provider.

A query cache is another optional feature that caches query result information, usually in conjunction with second-level entity caching.

### 2. Simple explanation

- First-level cache: One `EntityManager`/persistence context.
- Second-level cache: Shared across persistence contexts.
- Query cache: Stores query result information.

### 3. Technical deep dive

First-level cache example:

```java
@Transactional
public void example(UUID id) {
    Order first = entityManager.find(Order.class, id);
    Order second = entityManager.find(Order.class, id);

    // Normally the same managed instance.
    System.out.println(first == second);
}
```

The second lookup normally does not require another database read.

Second-level caching can reduce database reads for frequently accessed, relatively stable data. However, it introduces invalidation and consistency considerations.

Cache strategies include:

- Read-only.
- Read-write.
- Nonstrict read-write.
- Transactional, depending on provider and cache support.

Use caution when multiple applications or services modify the same tables outside Hibernate. Cache invalidation may not be coordinated.

### 4. Follow-up questions

1. Is first-level caching optional? No, it is part of normal persistence-context behavior.
2. Does second-level cache store every query result? No. Query caching is separate.
3. Should frequently changing financial records be cached? Usually not without a carefully designed consistency strategy.

**Common mistake:** Treating Hibernate caching as a replacement for application-level caching or Redis.

</details>

<details>
<summary><strong>Q5. What is the N+1 select problem, and how do you fix it?</strong></summary>

### 1. Interview-ready answer

The N+1 problem occurs when an application executes one query to load a collection of parent records and then executes an additional query for each parent to load associated data.

For example, loading 100 orders and then accessing each order's customer can result in 1 query for orders plus 100 customer queries.

Common solutions include:

- JPQL `JOIN FETCH`.
- JPA `@EntityGraph`.
- Hibernate batch fetching with `@BatchSize`.
- DTO projections.
- Carefully designed queries based on the actual use case.

### 2. Simple explanation

Instead of asking the database for orders once and then asking separately for each customer's details, retrieve the required information in a more efficient query strategy.

### 3. Technical deep dive

Problematic example:

```java
List<Order> orders = orderRepository.findAll();

for (Order order : orders) {
    System.out.println(order.getCustomer().getName());
}
```

Depending on the mapping and fetch strategy, accessing each customer can trigger additional SQL.

Using fetch join:

```java
@Query("""
    select o
    from Order o
    join fetch o.customer
    """)
List<Order> findAllWithCustomer();
```

Using an entity graph:

```java
@EntityGraph(attributePaths = "customer")
List<Order> findByStatus(OrderStatus status);
```

Using batch fetching:

```java
@ManyToOne(fetch = FetchType.LAZY)
@BatchSize(size = 50)
private Customer customer;
```

Batch fetching reduces the number of queries by loading multiple associations together. It does not necessarily turn the operation into one query.

Be careful with collection fetch joins and pagination. Fetching multiple collections can produce duplicate rows or Cartesian-product-like result growth. For paginated endpoints, DTO projections or a two-step query strategy may be more appropriate.

### 4. Follow-up questions

1. Is `EAGER` a good solution to N+1? Not generally. It can cause excessive data loading and additional queries.
2. How do you detect N+1? Inspect generated SQL, Hibernate statistics, query logs, and APM traces.
3. Can `JOIN FETCH` be used with pagination? It is problematic for collection fetch joins; consider a two-query approach.

**Common mistake:** Changing every relationship to `EAGER` instead of designing the required fetch plan.

</details>

<details>
<summary><strong>Q6. Explain lazy loading, eager loading, and LazyInitializationException.</strong></summary>

### 1. Interview-ready answer

Lazy loading means an associated entity or collection is loaded when it is first accessed. Eager loading means it is requested as part of the initial entity-loading operation, although the provider may use different SQL strategies.

`LazyInitializationException` commonly occurs when application code accesses an uninitialized lazy association after the persistence context has been closed.

### 2. Simple explanation

A lazy relationship is like a document reference that is loaded only when needed. If the database session has already closed when you open that reference, Hibernate cannot load it.

### 3. Technical deep dive

```java
@ManyToOne(fetch = FetchType.LAZY)
private Customer customer;
```

Problematic service/controller boundary:

```java
Order order = orderService.findOrder(id);

// The persistence context may already be closed.
String customerName = order.getCustomer().getName();
```

Better approach: fetch the required association within the service transaction and return a DTO.

```java
@Transactional(readOnly = true)
public OrderResponse getOrder(UUID id) {
    Order order = repository.findWithCustomerById(id)
            .orElseThrow();

    return new OrderResponse(
            order.getId(),
            order.getCustomer().getName()
    );
}
```

Important points:

- `@ManyToOne` and `@OneToOne` default to eager fetching in JPA.
- `@OneToMany` and `@ManyToMany` default to lazy fetching.
- Prefer explicitly choosing fetch plans for each use case.
- Open Session in View can hide boundary problems by keeping persistence access available during web response processing, but it can also cause database access during serialization and unpredictable query counts.

### 4. Follow-up questions

1. Why prefer lazy relationships? They avoid loading unnecessary data.
2. How do you fix LazyInitializationException? Fetch the required data within a transaction or use a DTO/projection.
3. Does `@Transactional` on a controller solve the design problem? It may keep the context open, but it is generally better to keep transaction boundaries in the service layer.

**Common mistake:** Returning JPA entities directly from REST controllers and allowing JSON serialization to trigger database queries.

</details>

<details>
<summary><strong>Q7. Compare JOIN FETCH, @EntityGraph, and @BatchSize.</strong></summary>

### 1. Interview-ready answer

These are different techniques for controlling association loading.

- `JOIN FETCH` explicitly retrieves an association through a JPQL join.
- `@EntityGraph` declares which associations should be fetched for a repository operation.
- `@BatchSize` tells Hibernate to initialize multiple lazy associations in batches.

### 2. Simple explanation

- JOIN FETCH: Load related data in the query.
- EntityGraph: Declare the fetch plan separately from the query.
- BatchSize: Load multiple lazy relationships together instead of one at a time.

### 3. Technical deep dive

JPQL:

```java
@Query("""
    select o
    from Order o
    join fetch o.customer
    where o.status = :status
    """)
List<Order> findOrdersWithCustomer(OrderStatus status);
```

EntityGraph:

```java
@EntityGraph(attributePaths = {"customer", "items"})
Optional<Order> findWithDetailsById(UUID id);
```

Batch size:

```java
@OneToMany(mappedBy = "order")
@BatchSize(size = 30)
private List<OrderItem> items;
```

Choose based on the query and expected result size:

| Technique | Best suited for |
|---|---|
| JOIN FETCH | A known association needed immediately |
| EntityGraph | Reusable, declarative fetch plans |
| BatchSize | Loading multiple lazy associations efficiently |

Always verify actual SQL and execution plans. The best technique depends on cardinality, pagination, and the number of associations.

### 4. Follow-up questions

1. Can multiple collection fetch joins cause problems? Yes, they can create row multiplication and may be rejected or inefficient.
2. Does EntityGraph guarantee one SQL query? No. It specifies fetch requirements, not a guaranteed SQL shape.
3. Does BatchSize eliminate N+1 completely? It can significantly reduce it, but the result depends on access patterns and batch configuration.

**Common mistake:** Assuming all three mechanisms are interchangeable.

</details>

<details>
<summary><strong>Q8. Explain @OneToMany, @ManyToOne, and @ManyToMany relationships. What are their pitfalls?</strong></summary>

### 1. Interview-ready answer

JPA relationship annotations represent associations between entities:

- `@ManyToOne`: Many records reference one parent.
- `@OneToMany`: One parent is associated with many child records.
- `@ManyToMany`: Multiple records on both sides can be associated with multiple records on the other side.

In relational databases, `@ManyToOne` commonly maps to a foreign key in the child table. `@ManyToMany` commonly requires a join table.

### 2. Simple explanation

An order has many items, but each item belongs to one order:

- Order → OneToMany → OrderItem.
- OrderItem → ManyToOne → Order.

### 3. Technical deep dive

```java
@Entity
class Order {
    @OneToMany(
        mappedBy = "order",
        cascade = CascadeType.ALL,
        orphanRemoval = true
    )
    private List<OrderItem> items = new ArrayList<>();

    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);
    }
}

@Entity
class OrderItem {
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    private Order order;
}
```

Pitfalls:

- Maintaining both sides of a bidirectional relationship.
- Unexpected cascading deletes.
- Large collections being loaded unintentionally.
- Recursive `toString()`, `equals()`, and JSON serialization.
- Using `@ManyToMany` when the relationship has its own attributes.

For business relationships with fields such as `createdAt`, `role`, or `quantity`, model the join table as a separate entity.

### 4. Follow-up questions

1. Which side owns the foreign key? Usually the `@ManyToOne` side.
2. Should every relationship cascade all operations? No. Cascade should reflect actual aggregate ownership.
3. When should `@ManyToMany` be avoided? When the association has attributes, lifecycle, or independent business meaning.

**Common mistake:** Treating a bidirectional association as two independent relationships instead of two Java references representing one database association.

</details>

<details>
<summary><strong>Q9. Explain mappedBy, owning side, cascade, and orphanRemoval.</strong></summary>

### 1. Interview-ready answer

The owning side of a bidirectional JPA relationship controls the database relationship mapping, usually the foreign-key column or join table.

`mappedBy` identifies the inverse side and points to the relationship field on the owning entity.

Cascade propagates selected persistence operations from one entity to related entities. `orphanRemoval = true` removes a child entity when it is removed from the parent's relationship.

### 2. Simple explanation

The owning side controls the relationship in the database. The inverse side describes the other direction.

Cascade means "apply this operation to related entities." Orphan removal means "delete a child that is no longer part of its parent's collection."

### 3. Technical deep dive

```java
@Entity
class Order {
    @OneToMany(mappedBy = "order")
    private List<OrderItem> items = new ArrayList<>();
}

@Entity
class OrderItem {
    @ManyToOne
    @JoinColumn(name = "order_id")
    private Order order;
}
```

Here, `OrderItem.order` owns the relationship.

Changing only `Order.items` may not update the foreign key. Both sides should be maintained in application code.

Cascade options include:

- `PERSIST`
- `MERGE`
- `REMOVE`
- `REFRESH`
- `DETACH`
- `ALL`

`orphanRemoval` is useful when a child cannot exist independently of its parent, such as an order line.

Do not use `CascadeType.REMOVE` casually on shared entities such as customers or products.

### 4. Follow-up questions

1. Is `mappedBy` placed on the owning side? No, it belongs on the inverse side.
2. Is cascade the same as orphan removal? No. They have different triggers and semantics.
3. Can a child be removed from a collection without deleting it? Yes, if orphan removal is not enabled and the relationship is updated appropriately.

**Common mistake:** Applying `CascadeType.ALL` to every association without considering entity ownership.

</details>

<details>
<summary><strong>Q10. Compare optimistic and pessimistic locking. Explain @Version.</strong></summary>

### 1. Interview-ready answer

Optimistic locking assumes conflicts are relatively uncommon. It uses a version column to detect concurrent updates. If another transaction changes the row first, the later transaction fails with an optimistic locking conflict.

Pessimistic locking acquires a database lock to prevent conflicting operations while a transaction is working.

Optimistic locking is often suitable for read-heavy workloads with occasional updates. Pessimistic locking is useful when contention is high and transactions must coordinate access carefully.

### 2. Simple explanation

- Optimistic: Let transactions proceed, then detect conflicts.
- Pessimistic: Lock the record so conflicting transactions must wait or fail.

### 3. Technical deep dive

Optimistic locking:

```java
@Entity
class Inventory {
    @Id
    private Long id;

    private int quantity;

    @Version
    private Long version;
}
```

Hibernate performs an update conceptually similar to:

```sql
UPDATE inventory
SET quantity = ?, version = version + 1
WHERE id = ? AND version = ?;
```

If no row is updated, the version has changed and Hibernate detects a conflict.

Pessimistic locking:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select i from Inventory i where i.id = :id")
Optional<Inventory> findForUpdate(Long id);
```

The database typically uses a row-level lock, such as `SELECT ... FOR UPDATE`.

Keep pessimistic-lock transactions short. Locks can cause blocking and deadlocks.

### 4. Follow-up questions

1. Does optimistic locking prevent every lost update? It detects version conflicts for properly versioned writes.
2. Can optimistic locking be retried? Yes, if the business operation is safe to repeat.
3. Does pessimistic locking guarantee no deadlocks? No. Different lock acquisition orders can still deadlock.

**Common mistake:** Treating `@Version` as a lock held throughout the transaction. It is primarily a conflict-detection mechanism.

</details>

<details>
<summary><strong>Q11. Compare save(), saveAndFlush(), persist(), and merge().</strong></summary>

### 1. Interview-ready answer

`save()` and `saveAndFlush()` are Spring Data JPA repository methods. `persist()` and `merge()` are JPA `EntityManager` operations.

- `save()` delegates to `persist()` or `merge()` depending on whether Spring Data considers the entity new.
- `saveAndFlush()` saves and explicitly flushes pending persistence-context changes.
- `persist()` makes a new entity managed.
- `merge()` copies state into a managed entity and returns that managed instance.

### 2. Simple explanation

`save()` asks Spring Data to save. `flush()` synchronizes pending changes with the database. `persist()` manages a new entity. `merge()` copies an entity's state into a managed entity.

### 3. Technical deep dive

```java
Order saved = orderRepository.save(order);
```

Spring Data uses entity-state detection to determine whether to call `persist()` or `merge()`.

```java
entityManager.persist(newOrder);

Order managed = entityManager.merge(detachedOrder);
```

Important details:

- Flush does not mean commit.
- A flush sends pending SQL to the database but does not independently commit the transaction.
- `merge()` may return a different Java object from the supplied object.
- An insert may still be deferred until flush or commit, depending on identifier generation and provider behavior.

### 4. Follow-up questions

1. Does `saveAndFlush()` commit? No.
2. Should `merge()` be used for every update? No. Updating a managed entity inside a transaction is usually simpler.
3. Why capture the return value from `merge()`? Because the returned instance is the managed one.

**Common mistake:** Assuming `save()` always generates an INSERT or that flush means commit.

</details>

<details>
<summary><strong>Q12. How do you implement batch inserts and updates in Hibernate?</strong></summary>

### 1. Interview-ready answer

Hibernate batching groups multiple SQL statements into JDBC batches, reducing database round trips.

Typical configuration includes enabling JDBC batching and using periodic flush and clear operations for large workloads. Identifier generation strategy also matters because some strategies can prevent insert batching.

### 2. Simple explanation

Instead of sending 10,000 individual database requests, group compatible statements into batches.

### 3. Technical deep dive

Example configuration:

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

Processing a large collection:

```java
@Transactional
public void importOrders(List<Order> orders) {
    int batchSize = 50;

    for (int i = 0; i < orders.size(); i++) {
        entityManager.persist(orders.get(i));

        if ((i + 1) % batchSize == 0) {
            entityManager.flush();
            entityManager.clear();
        }
    }
}
```

Why both operations?

- `flush()` sends pending SQL.
- `clear()` detaches managed entities and releases persistence-context tracking overhead.

Additional considerations:

- JDBC driver support and database behavior.
- `IDENTITY` identifier generation can inhibit insert batching.
- Transaction size and rollback cost.
- Database parameter limits.
- Memory consumption.
- Whether JDBC batch updates are more appropriate for bulk operations.

Measure the actual number of SQL statements and batch executions rather than assuming configuration alone guarantees batching.

### 4. Follow-up questions

1. Why use `flush()` and `clear()` together? To execute pending statements and avoid retaining all managed entities.
2. Does increasing batch size always improve performance? No. Very large batches can increase memory, lock duration, and resource pressure.
3. Why might Hibernate still execute individual inserts? Identifier strategy, statement differences, configuration, or driver behavior.

**Common mistake:** Loading thousands of entities into one persistence context without clearing it.

</details>

<details>
<summary><strong>Q13. Why are equals() and hashCode() tricky for JPA entities? What are Lombok pitfalls?</strong></summary>

### 1. Interview-ready answer

JPA entities have database identity, but their Java identity can change during their lifecycle. Generated IDs may be null before persistence and assigned later.

An incorrect `equals()` or `hashCode()` implementation can break `HashSet`, `HashMap`, and entity collection behavior.

Lombok's `@Data` is risky for entities because it generates methods using fields that may include mutable state, lazy associations, and bidirectional relationships.

### 2. Simple explanation

An entity should not suddenly change its hash code after being added to a `HashSet`. Otherwise, the set may no longer find it in the expected bucket.

### 3. Technical deep dive

Potentially dangerous:

```java
@Entity
@Data
class Order {
    @Id
    @GeneratedValue
    private Long id;

    private String status;

    @OneToMany(mappedBy = "order")
    private List<OrderItem> items;
}
```

Problems:

- Hash code can change when the generated ID is assigned.
- Mutable fields can change equality.
- Bidirectional associations can cause recursion.
- Accessing associations in generated methods may trigger lazy loading.

There is no universally perfect equality strategy for every entity model. Common approaches include:

- Use an immutable, application-assigned identifier where practical.
- Use a carefully implemented identifier-based equality strategy.
- Avoid including mutable fields and relationships in equality.
- Consider proxy compatibility when implementing equality for Hibernate entities.

### 4. Follow-up questions

1. Should every entity use Lombok `@Data`? No.
2. Can business keys be used? Yes, if they are truly immutable and unique.
3. Why is `getClass()` sometimes problematic? Hibernate proxies can use generated subclasses; proxy-aware equality needs careful implementation.

**Common mistake:** Using every entity field in `equals()` and `hashCode()`.

</details>

<details>
<summary><strong>Q14. Compare Entity, DTO, and Projection in Spring Data JPA.</strong></summary>

### 1. Interview-ready answer

An entity represents a persistent domain object mapped to a database table.

A DTO (Data Transfer Object) represents data transferred across application boundaries, such as REST APIs.

A projection retrieves a subset or transformed view of data from a repository query without necessarily loading the complete entity.

### 2. Simple explanation

- Entity: Database-oriented representation.
- DTO: API or application communication representation.
- Projection: Query-specific view of selected data.

### 3. Technical deep dive

Entity:

```java
@Entity
class Customer {
    @Id
    private UUID id;
    private String name;
    private String email;
}
```

DTO:

```java
public record CustomerResponse(
        UUID id,
        String name
) {}
```

Interface projection:

```java
public interface CustomerSummary {
    UUID getId();
    String getName();
}
```

JPQL DTO projection:

```java
@Query("""
    select new com.example.CustomerResponse(c.id, c.name)
    from Customer c
    where c.id = :id
    """)
Optional<CustomerResponse> findResponseById(UUID id);
```

Benefits include reduced data transfer, avoiding accidental exposure of sensitive columns, and avoiding unnecessary association loading.

### 4. Follow-up questions

1. Why not return entities directly from REST controllers? It couples the API to persistence and can expose internal fields or trigger lazy loading.
2. Are projections always faster? Not necessarily; inspect generated SQL and query plans.
3. When should an entity be used? Inside persistence and domain logic where entity lifecycle behavior is required.

**Common mistake:** Treating DTOs as a replacement for entities or putting persistence concerns into API response models.

</details>

<details>
<summary><strong>Q15. Explain Hibernate and @Transactional boundaries. Is Open Session in View an anti-pattern?</strong></summary>

### 1. Interview-ready answer

`@Transactional` defines a transaction boundary, commonly at the service layer. It provides a consistent unit of work for database operations and normally controls when the persistence context is flushed and the transaction is committed or rolled back.

Open Session in View (OSIV) keeps the persistence context available during web response rendering. It can prevent some lazy-loading exceptions, but it can also cause SQL execution outside the service layer, unexpected database access during serialization, and difficult performance diagnosis.

### 2. Simple explanation

The service layer should decide what database work belongs to one business operation. The controller should generally receive a fully prepared response, not trigger additional database queries.

### 3. Technical deep dive

```java
@Service
class OrderService {
    @Transactional(readOnly = true)
    public OrderResponse getOrder(UUID id) {
        Order order = repository.findWithCustomerById(id)
                .orElseThrow();

        return OrderResponse.from(order);
    }
}
```

Important Spring behavior:

- Transactional behavior is commonly implemented through proxies.
- Self-invocation can bypass proxy-based transaction interception.
- Transactions are generally thread-bound in imperative Spring applications.
- A transaction does not automatically propagate to a newly created thread.
- Default rollback behavior generally applies to unchecked exceptions and `Error`, not checked exceptions.
- `readOnly = true` is often a hint and optimization opportunity, not a universal guarantee that writes are impossible.

OSIV can be disabled with:

```properties
spring.jpa.open-in-view=false
```

Then make sure service methods fetch what they need and return DTOs.

### 4. Follow-up questions

1. Does `@Transactional` work on private methods? Typically not with proxy-based Spring transaction management.
2. Does a transaction propagate to `CompletableFuture` work? Not automatically.
3. Does `readOnly = true` guarantee no UPDATE? No; behavior depends on transaction manager and provider.

**Common mistake:** Assuming that adding `@Transactional` everywhere automatically produces correct transaction boundaries.

</details>

---

# Section 2 — SQL Fundamentals

<details>
<summary><strong>Q16. Explain SQL joins with a practical example.</strong></summary>

### 1. Interview-ready answer

A SQL join combines rows from multiple tables based on a related column.

Common joins:

- `INNER JOIN`: Only matching rows.
- `LEFT JOIN`: All rows from the left table and matching rows from the right.
- `RIGHT JOIN`: All rows from the right table and matching rows from the left.
- `FULL OUTER JOIN`: All rows from both sides, matching where possible.
- `CROSS JOIN`: Cartesian product.
- Self join: A table joined to itself.

### 2. Simple explanation

Suppose we have:

**customers**

| id | name |
|---|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Carol |

**orders**

| id | customer_id | amount |
|---|---|---|
| 101 | 1 | 100 |
| 102 | 1 | 200 |
| 103 | 2 | 150 |

An INNER JOIN returns Alice's and Bob's orders. A LEFT JOIN also returns Carol, with NULL order columns.

### 3. Technical deep dive

```sql
SELECT c.name, o.id, o.amount
FROM customers c
INNER JOIN orders o
    ON o.customer_id = c.id;
```

Find all customers, including those without orders:

```sql
SELECT c.name, o.id
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.id;
```

Find customers without orders:

```sql
SELECT c.*
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.id
WHERE o.id IS NULL;
```

Be careful when applying filters to the right-side table of a LEFT JOIN.

For example, placing `o.status = 'PAID'` in the WHERE clause can eliminate NULL rows and effectively change the result to inner-join-like behavior. If you want to retain customers without paid orders, put that condition in the `ON` clause.

### 4. Follow-up questions

1. What is the difference between ON and WHERE? ON controls matching; WHERE filters the resulting rows.
2. Can a table join itself? Yes, using aliases.
3. What is a Cartesian product? Every row from one table paired with every row from the other.

**Common mistake:** Forgetting that joins can multiply rows when one parent has multiple matching children.

</details>

<details>
<summary><strong>Q17. Find the second-highest salary in SQL using different approaches.</strong></summary>

### 1. Interview-ready answer

There are several valid approaches, depending on whether the requirement means the second-highest distinct salary or the second row after sorting.

For the second-highest distinct salary, `DENSE_RANK()` is a clear and extensible solution.

### 2. Simple explanation

Suppose salaries are:

`100000, 90000, 90000, 80000`

The second-highest distinct salary is `90000`, not `80000`.

### 3. Technical deep dive

**Approach 1 — MAX with subquery**

```sql
SELECT MAX(salary) AS second_highest
FROM employee
WHERE salary < (
    SELECT MAX(salary)
    FROM employee
);
```

**Approach 2 — DENSE_RANK**

```sql
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS salary_rank
    FROM employee
) ranked
WHERE salary_rank = 2;
```

**Approach 3 — DISTINCT with OFFSET**

```sql
SELECT DISTINCT salary
FROM employee
ORDER BY salary DESC
OFFSET 1 LIMIT 1;
```

The window-function approach is particularly useful when you need employee details and ranking.

```sql
SELECT id, name, salary
FROM (
    SELECT id, name, salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS rnk
    FROM employee
) ranked
WHERE rnk = 2;
```

### 4. Follow-up questions

1. What if all employees have the same salary? There is no second distinct salary.
2. Difference between `ROW_NUMBER()` and `DENSE_RANK()`? ROW_NUMBER assigns unique row positions; DENSE_RANK gives equal values the same rank without gaps.
3. What if the interviewer wants the second employee by salary? Clarify tie-handling and use ROW_NUMBER with a deterministic secondary ordering.

**Common mistake:** Not clarifying whether the question asks for the second row or second distinct value.

</details>

<details>
<summary><strong>Q18. Explain ROW_NUMBER(), RANK(), DENSE_RANK(), LAG(), and LEAD().</strong></summary>

### 1. Interview-ready answer

These are SQL window functions that calculate values across a related set of rows without collapsing the result into one row per group.

- `ROW_NUMBER()`: Assigns a unique sequential number.
- `RANK()`: Assigns equal values the same rank, leaving gaps.
- `DENSE_RANK()`: Assigns equal values the same rank without gaps.
- `LAG()`: Reads a value from a previous row.
- `LEAD()`: Reads a value from a subsequent row.

### 2. Simple explanation

For salaries `100, 100, 90, 80`:

| Salary | ROW_NUMBER | RANK | DENSE_RANK |
|---:|---:|---:|---:|
| 100 | 1 | 1 | 1 |
| 100 | 2 | 1 | 1 |
| 90 | 3 | 3 | 2 |
| 80 | 4 | 4 | 3 |

### 3. Technical deep dive

```sql
SELECT employee_id,
       salary,
       ROW_NUMBER() OVER (
           ORDER BY salary DESC, employee_id
       ) AS row_num,
       RANK() OVER (
           ORDER BY salary DESC
       ) AS salary_rank,
       DENSE_RANK() OVER (
           ORDER BY salary DESC
       ) AS dense_rank
FROM employee;
```

Compare each month's revenue with the previous month:

```sql
SELECT month,
       revenue,
       LAG(revenue) OVER (
           ORDER BY month
       ) AS previous_revenue,
       revenue - LAG(revenue) OVER (
           ORDER BY month
       ) AS revenue_change
FROM monthly_revenue;
```

Use `PARTITION BY` to restart calculations per group:

```sql
DENSE_RANK() OVER (
    PARTITION BY department_id
    ORDER BY salary DESC
)
```

### 4. Follow-up questions

1. What does PARTITION BY do? Divides rows into independent window groups.
2. Do window functions collapse rows like GROUP BY? No.
3. Why include a tie-breaker in ROW_NUMBER? To make row ordering deterministic.

**Common mistake:** Using GROUP BY when you need row-level output with ranking or previous/next-row comparisons.

</details>

<details>
<summary><strong>Q19. Explain WHERE vs GROUP BY vs HAVING.</strong></summary>

### 1. Interview-ready answer

`WHERE` filters individual rows before grouping. `GROUP BY` groups rows for aggregation. `HAVING` filters groups after aggregation.

### 2. Simple explanation

- WHERE: Select the rows you want.
- GROUP BY: Group those rows.
- HAVING: Keep only groups that satisfy an aggregate condition.

### 3. Technical deep dive

Find departments with more than five employees earning over 100,000:

```sql
SELECT department_id,
       COUNT(*) AS employee_count,
       AVG(salary) AS average_salary
FROM employee
WHERE salary > 100000
GROUP BY department_id
HAVING COUNT(*) > 5;
```

Conceptual processing order:

`FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

This is a logical model; the query optimizer can choose a different physical execution strategy.

### 4. Follow-up questions

1. Can aggregate functions normally be used in WHERE? No, because WHERE filters before aggregation.
2. Can HAVING be used without GROUP BY? Yes, in some SQL dialects and cases, but it is less common.
3. Can WHERE improve performance? Often, because it can reduce rows before aggregation, subject to optimizer decisions.

**Common mistake:** Putting `COUNT(*) > 5` in WHERE instead of HAVING.

</details>

<details>
<summary><strong>Q20. How do you find and delete duplicate rows in SQL?</strong></summary>

### 1. Interview-ready answer

Use `GROUP BY` with `HAVING COUNT(*) > 1` to identify duplicate business keys. Use `ROW_NUMBER()` to identify individual duplicate rows and retain one record.

Before deleting anything, define what makes a row duplicate and which record should be retained.

### 2. Simple explanation

If two customer records have the same email, decide which one to keep and remove the others.

### 3. Technical deep dive

Find duplicate emails:

```sql
SELECT email, COUNT(*)
FROM customer
GROUP BY email
HAVING COUNT(*) > 1;
```

Identify duplicates:

```sql
SELECT id,
       email,
       ROW_NUMBER() OVER (
           PARTITION BY email
           ORDER BY created_at, id
       ) AS rn
FROM customer;
```

Delete duplicates in PostgreSQL, keeping the earliest row according to the chosen ordering:

```sql
WITH ranked AS (
    SELECT id,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY created_at, id
           ) AS rn
    FROM customer
)
DELETE FROM customer c
USING ranked r
WHERE c.id = r.id
  AND r.rn > 1;
```

Run a SELECT first, verify the rows, and execute the deletion in a controlled transaction or migration process.

Prevent recurrence with a unique constraint where the business rules require uniqueness:

```sql
ALTER TABLE customer
ADD CONSTRAINT uk_customer_email UNIQUE (email);
```

### 4. Follow-up questions

1. What if NULL values exist? Understand the database's unique-constraint NULL semantics and define the desired rule.
2. How do you prevent concurrent duplicate inserts? Enforce uniqueness in the database and handle conflicts.
3. What if email comparison should be case-insensitive? Consider normalized values or a suitable unique index.

**Common mistake:** Deleting duplicates without a deterministic rule for which record survives.

</details>

<details>
<summary><strong>Q21. Compare CTEs, subqueries, and temporary tables.</strong></summary>

### 1. Interview-ready answer

A subquery is a query nested inside another SQL statement. A Common Table Expression (CTE) is a named query expression introduced using `WITH`. A temporary table is a database object that stores intermediate results for a session or transaction, depending on configuration.

Use CTEs to improve readability and express recursive queries. Use subqueries for compact, localized logic. Use temporary tables when intermediate results need to be stored and reused across multiple statements.

### 2. Simple explanation

- Subquery: A query inside another query.
- CTE: A named query block.
- Temporary table: A stored intermediate result.

### 3. Technical deep dive

Subquery:

```sql
SELECT *
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
```

CTE:

```sql
WITH department_average AS (
    SELECT department_id,
           AVG(salary) AS avg_salary
    FROM employee
    GROUP BY department_id
)
SELECT e.*
FROM employee e
JOIN department_average d
  ON d.department_id = e.department_id
WHERE e.salary > d.avg_salary;
```

Temporary table:

```sql
CREATE TEMP TABLE high_salary_employees AS
SELECT *
FROM employee
WHERE salary > 100000;
```

PostgreSQL supports recursive CTEs and CTE materialization controls. A CTE is not automatically faster than a subquery. The optimizer's behavior depends on query structure and PostgreSQL version.

### 4. Follow-up questions

1. Can a CTE be recursive? Yes, using `WITH RECURSIVE`.
2. Does a CTE always materialize in PostgreSQL? No.
3. When is a temporary table useful? When an intermediate result is reused or needs its own indexes/statistics.

**Common mistake:** Assuming a CTE is always a performance optimization rather than primarily a query-structuring tool.

</details>

---

# Section 3 — PostgreSQL Internals & Performance

<details>
<summary><strong>Q22. Explain transaction isolation levels and how PostgreSQL implements them.</strong></summary>

### 1. Interview-ready answer

Transaction isolation controls how concurrent transactions observe one another's changes.

The standard isolation levels are:

- Read Uncommitted.
- Read Committed.
- Repeatable Read.
- Serializable.

PostgreSQL uses MVCC. Its default isolation level is Read Committed. PostgreSQL treats Read Uncommitted as Read Committed.

At Read Committed, each statement gets a new snapshot. At Repeatable Read, the transaction uses a stable snapshot. PostgreSQL's Serializable level uses Serializable Snapshot Isolation and may abort transactions that could otherwise produce serialization anomalies.

### 2. Simple explanation

Isolation controls how much one transaction can observe changes made by another transaction while both are running.

### 3. Technical deep dive

| Level | PostgreSQL behavior |
|---|---|
| Read Uncommitted | Behaves as Read Committed |
| Read Committed | New snapshot per statement |
| Repeatable Read | Stable transaction snapshot |
| Serializable | Prevents serialization anomalies; transactions may need retry |

Example:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT balance
FROM account
WHERE id = 1;

-- Other transaction updates and commits.

SELECT balance
FROM account
WHERE id = 1;

COMMIT;
```

Under PostgreSQL Repeatable Read, the second query sees the transaction's original snapshot.

Serializable transactions can fail with a serialization error. Applications must be prepared to retry the complete transaction safely.

### 4. Follow-up questions

1. Does PostgreSQL allow dirty reads? No.
2. Can Repeatable Read still have serialization anomalies in PostgreSQL? PostgreSQL's implementation prevents the classic phantom-read behavior, but it does not provide full serializability.
3. What should an application do after a serialization failure? Retry the entire transaction with bounded retries.

**Common mistake:** Assuming isolation levels behave identically in every database engine.

</details>

<details>
<summary><strong>Q23. What is MVCC in PostgreSQL?</strong></summary>

### 1. Interview-ready answer

MVCC stands for Multi-Version Concurrency Control. PostgreSQL maintains multiple row versions so that readers can access a consistent snapshot without generally blocking writers.

When a transaction updates a row, PostgreSQL creates a new row version rather than simply overwriting the old version in place. Old versions remain until they are no longer visible to active transactions and can be reclaimed.

### 2. Simple explanation

Instead of forcing every reader to wait for a writer, PostgreSQL can let readers see an older committed version while the writer creates a newer version.

### 3. Technical deep dive

Important concepts:

- Each row version contains transaction visibility information.
- A transaction snapshot determines which versions are visible.
- `xmin` and `xmax` are system columns related to transaction visibility.
- Old row versions become dead tuples when no active snapshot needs them.
- VACUUM reclaims space for reuse and maintains visibility information.

MVCC improves concurrency, but it creates maintenance requirements. Long-running transactions can prevent old row versions from being reclaimed and contribute to table bloat.

### 4. Follow-up questions

1. Does MVCC mean PostgreSQL never locks rows? No. Writes and explicit locking operations still use locks.
2. Why can long transactions be harmful? They can hold old snapshots and delay cleanup.
3. Is VACUUM the same as DELETE? No. VACUUM is maintenance that reclaims or makes dead-tuple space reusable.

**Common mistake:** Describing MVCC as "no locking." It reduces reader-writer blocking; it does not eliminate locks.

</details>

<details>
<summary><strong>Q24. What are VACUUM, autovacuum, and table bloat in PostgreSQL?</strong></summary>

### 1. Interview-ready answer

PostgreSQL uses MVCC, so UPDATE and DELETE operations can leave obsolete row versions, called dead tuples.

VACUUM marks space occupied by dead tuples as reusable and performs other maintenance, including visibility-map updates. Autovacuum automatically triggers vacuum and analyze operations based on configured thresholds.

Table bloat occurs when tables or indexes occupy more space than necessary, often due to accumulated dead tuples, update patterns, and maintenance limitations.

### 2. Simple explanation

PostgreSQL does not immediately erase every old row version after an update. VACUUM performs cleanup so the database can reuse space.

### 3. Technical deep dive

Useful commands:

```sql
VACUUM (VERBOSE, ANALYZE) orders;
```

Inspect table statistics:

```sql
SELECT relname,
       n_live_tup,
       n_dead_tup,
       last_vacuum,
       last_autovacuum,
       last_analyze,
       last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

Important distinctions:

- `VACUUM`: Makes dead-tuple space reusable; normally does not return all space to the operating system.
- `VACUUM FULL`: Rewrites the table and requires a stronger lock; use cautiously.
- `ANALYZE`: Updates planner statistics.
- Autovacuum: Background maintenance based on thresholds and configuration.

Production diagnosis should include long-running transactions, replication slots, vacuum progress, table growth, index growth, and autovacuum settings.

### 4. Follow-up questions

1. Does VACUUM FULL run without blocking normal table access? No, it requires an access-exclusive lock.
2. Can replication slots cause bloat? Yes, retained WAL and old row versions can be affected by replication retention and snapshot requirements.
3. Does autovacuum always keep up? No. High-churn tables may need tuning.

**Common mistake:** Running VACUUM FULL as the first response to every disk-space problem.

</details>

<details>
<summary><strong>Q25. Explain B-tree, GIN, GiST, and BRIN indexes in PostgreSQL.</strong></summary>

### 1. Interview-ready answer

PostgreSQL supports several index types for different access patterns.

- **B-tree:** General-purpose index for equality, range comparisons, and ordered retrieval.
- **GIN:** Inverted index suitable for composite values such as arrays, JSONB, and full-text search.
- **GiST:** Extensible index framework used for spatial, geometric, range, and similarity-related searches.
- **BRIN:** Block Range Index summarizing values across physical table block ranges. Useful for very large tables where values correlate with physical row order.

### 2. Simple explanation

Choose an index based on the way you search, not simply because an index is available.

### 3. Technical deep dive

B-tree:

```sql
CREATE INDEX idx_orders_customer
ON orders(customer_id);
```

GIN on JSONB:

```sql
CREATE INDEX idx_events_payload
ON events USING GIN(payload);
```

BRIN on time-correlated data:

```sql
CREATE INDEX idx_events_created
ON events USING BRIN(created_at);
```

GiST example for spatial data:

```sql
CREATE INDEX idx_locations_geo
ON locations USING GIST(geo_point);
```

Trade-offs:

- Indexes consume disk space.
- Writes must maintain indexes.
- Too many indexes slow inserts and updates.
- The planner may prefer a sequential scan when many rows qualify.
- Index effectiveness depends on selectivity, statistics, query shape, and table size.

### 4. Follow-up questions

1. Is B-tree always the best index? No.
2. Why is BRIN small? It stores summaries for ranges of physical blocks rather than entries for every row.
3. Can GIN improve JSONB queries? Yes, for supported operators and suitable query patterns.

**Common mistake:** Adding indexes without examining the actual query plan or write overhead.

</details>

<details>
<summary><strong>Q26. Explain composite, partial, and covering indexes.</strong></summary>

### 1. Interview-ready answer

A composite index contains multiple columns. A partial index includes only rows that satisfy a predicate. A covering index contains all columns required by a query, potentially allowing an index-only scan.

### 2. Simple explanation

- Composite: Index multiple columns together.
- Partial: Index only the rows you frequently query.
- Covering: Include the data a query needs in the index.

### 3. Technical deep dive

Composite index:

```sql
CREATE INDEX idx_orders_status_created
ON orders(status, created_at);
```

This is useful for queries filtering by `status` and possibly by `created_at`. Column order matters, especially for leading-column conditions and range predicates.

Partial index:

```sql
CREATE INDEX idx_pending_orders
ON orders(created_at)
WHERE status = 'PENDING';
```

Covering index:

```sql
CREATE INDEX idx_orders_customer_cover
ON orders(customer_id)
INCLUDE (status, total_amount);
```

PostgreSQL can use an index-only scan when the index contains required values and visibility information allows heap access to be avoided.

### 4. Follow-up questions

1. Does `(a, b)` behave exactly like separate indexes on `a` and `b`? No.
2. Can a partial index help a query that does not imply its predicate? Usually not.
3. Does INCLUDE guarantee an index-only scan? No. Visibility-map state and query conditions matter.

**Common mistake:** Designing composite indexes without considering real WHERE, JOIN, and ORDER BY patterns.

</details>

<details>
<summary><strong>Q27. How do you read EXPLAIN ANALYZE in PostgreSQL?</strong></summary>

### 1. Interview-ready answer

`EXPLAIN` displays the query execution plan chosen by PostgreSQL. `EXPLAIN ANALYZE` executes the query and reports actual runtime statistics, including actual rows, loops, and execution time.

It helps identify sequential scans, index scans, join strategies, row-estimation errors, sorts, and expensive plan nodes.

### 2. Simple explanation

EXPLAIN tells you what PostgreSQL plans to do. EXPLAIN ANALYZE shows what happened when the query actually ran.

### 3. Technical deep dive

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 100;
```

Important fields:

- `cost`: Planner's estimated cost, not milliseconds.
- `rows`: Estimated output rows.
- `actual rows`: Actual output rows.
- `loops`: Number of executions of the plan node.
- `Buffers`: Shared/local/temp buffer activity.
- `Planning Time`: Time spent planning.
- `Execution Time`: Reported execution duration.

Compare estimated and actual rows. Large differences can indicate stale or insufficient statistics, data skew, or correlated columns.

Be cautious: `EXPLAIN ANALYZE` actually runs the statement. For UPDATE/DELETE, use a safe test environment or an explicit transaction that you roll back, understanding that triggers and external side effects may still matter.

### 4. Follow-up questions

1. Is a sequential scan always bad? No. It may be optimal when a large portion of the table is needed.
2. What does a high loop count suggest? A plan node is being executed repeatedly, potentially indicating expensive nested-loop behavior.
3. What does BUFFERS help identify? Cache hits, disk reads, and temporary I/O.

**Common mistake:** Treating planner cost as actual execution time.

</details>

<details>
<summary><strong>Q28. A PostgreSQL query that was fast yesterday is suddenly slow. How do you diagnose it?</strong></summary>

### 1. Interview-ready answer

I would first establish whether the problem is isolated to one query or part of a broader database performance issue.

I would compare current and previous execution plans, inspect query latency and wait events, check database load and connection saturation, review recent deployments or data changes, and examine locks, I/O, and statistics.

Then I would identify the bottleneck before changing indexes or configuration.

### 2. Simple explanation

First determine whether the database is slow, the query is inefficient, the application is waiting for a connection, or the database is blocked by another transaction.

### 3. Technical deep dive

A practical checklist:

**Step 1 — Query-level evidence**

- Query duration and frequency.
- `pg_stat_statements`, if enabled.
- Current execution plan with `EXPLAIN (ANALYZE, BUFFERS)`.

**Step 2 — Database health**

- CPU and memory.
- Disk latency and IOPS.
- Active connections.
- Cache hit ratios and temporary file activity.
- Replication lag.

**Step 3 — Locking and waits**

```sql
SELECT pid,
       wait_event_type,
       wait_event,
       state,
       query
FROM pg_stat_activity
WHERE state <> 'idle';
```

**Step 4 — Statistics and data changes**

- Recent growth in table size.
- Dead tuples and autovacuum.
- ANALYZE statistics.
- Data skew.
- Parameter-sensitive plan behavior.

**Step 5 — Application layer**

- Connection-pool saturation.
- Increased request concurrency.
- N+1 queries.
- Recent code or ORM changes.
- Transaction duration.

Fix the demonstrated bottleneck. Possible remedies include statistics updates, index changes, query rewrites, reducing lock contention, or tuning pool/concurrency limits.

### 4. Follow-up questions

1. What if the query plan changed? Compare row estimates, statistics, parameters, and plan nodes.
2. What if the query is waiting on a lock? Identify the blocking transaction and address the underlying transaction behavior.
3. What if the query is fast in psql but slow in the application? Check pool acquisition, network latency, ORM-generated SQL, serialization, and transaction boundaries.

**Common mistake:** Immediately adding an index without identifying the cause.

</details>

<details>
<summary><strong>Q29. Compare database partitioning and sharding.</strong></summary>

### 1. Interview-ready answer

Partitioning divides one logical table into smaller physical pieces, usually within the same database system. PostgreSQL supports declarative partitioning by range, list, and hash.

Sharding distributes data across multiple database instances or nodes. It can increase horizontal scalability but introduces routing, cross-shard queries, distributed transaction, and operational complexity.

### 2. Simple explanation

- Partitioning: Divide a large table into manageable pieces.
- Sharding: Distribute data across multiple database servers.

### 3. Technical deep dive

Range partitioning example:

```sql
CREATE TABLE events (
    id BIGINT,
    created_at TIMESTAMP NOT NULL,
    payload JSONB
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2026_12
PARTITION OF events
FOR VALUES FROM ('2026-12-01')
TO ('2027-01-01');
```

Benefits of partitioning:

- Partition pruning.
- Easier retention and archival.
- Smaller indexes per partition in suitable designs.
- Better management of large time-based tables.

Sharding requires a shard key and routing strategy. Poor shard-key choice creates hot shards and cross-shard queries.

### 4. Follow-up questions

1. Does partitioning automatically improve every query? No. Queries must benefit from partition pruning or maintenance characteristics.
2. Can PostgreSQL partitioning distribute data across independent servers? Native table partitioning is not the same as distributed sharding.
3. What makes a good shard key? High cardinality, even distribution, and alignment with access patterns.

**Common mistake:** Introducing sharding before exhausting query optimization, indexing, partitioning, and capacity improvements.

</details>

<details>
<summary><strong>Q30. How do you tune HikariCP connection pools and calculate pool size?</strong></summary>

### 1. Interview-ready answer

HikariCP manages a reusable pool of database connections. Pool sizing should be based on database capacity, query execution time, application concurrency, and the number of application instances.

A larger pool does not necessarily improve throughput. Excessive concurrent database work can increase contention and reduce performance.

### 2. Simple explanation

A connection pool is a limited number of reusable database connections. More connections are not automatically better.

### 3. Technical deep dive

Configuration example:

```properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1800000
```

A useful capacity calculation:

`Total potential connections = pod count × pool maximum per pod`

If 20 pods each allow 20 connections, the application can potentially request 400 database connections.

The database connection budget must also reserve capacity for administration, migrations, background jobs, and other services.

HikariCP sizing should be measured under realistic load. A smaller pool can sometimes achieve higher throughput by reducing database contention.

Monitor:

- Active connections.
- Idle connections.
- Pending threads.
- Connection acquisition latency.
- Connection usage duration.
- Database CPU and wait events.

### 4. Follow-up questions

1. What happens when the pool is exhausted? Requests wait up to the connection timeout and may fail.
2. Should pool size equal the number of application threads? No.
3. What if scaling pods exhausts PostgreSQL? Recalculate the total connection budget and consider pooling/proxying, workload limits, and database capacity.

**Common mistake:** Increasing `maximumPoolSize` as the default solution to connection timeouts.

</details>

<details>
<summary><strong>Q31. How do you detect and prevent PostgreSQL deadlocks?</strong></summary>

### 1. Interview-ready answer

A deadlock occurs when transactions hold locks that the other transactions need, creating a cycle in the wait-for relationship.

PostgreSQL detects deadlocks and aborts one transaction to break the cycle. Applications should handle deadlock errors and may retry the entire transaction when the operation is safe.

Prevention includes consistent lock acquisition order, short transactions, appropriate indexes, and avoiding unnecessary locks.

### 2. Simple explanation

Transaction A locks account 1 and waits for account 2. Transaction B locks account 2 and waits for account 1. Neither can proceed.

### 3. Technical deep dive

Example:

```sql
-- Transaction A
BEGIN;
UPDATE account SET balance = balance - 10 WHERE id = 1;
UPDATE account SET balance = balance + 10 WHERE id = 2;
COMMIT;
```

```sql
-- Transaction B
BEGIN;
UPDATE account SET balance = balance - 20 WHERE id = 2;
UPDATE account SET balance = balance + 20 WHERE id = 1;
COMMIT;
```

Both transactions acquire locks in opposite order.

Prevention:

- Lock records in a consistent order, such as ascending account ID.
- Keep transactions short.
- Avoid waiting for external services while holding database locks.
- Add appropriate indexes so statements do not lock or scan unnecessarily large sets.
- Use explicit locking only when needed.

PostgreSQL diagnostic sources include server logs, `pg_stat_activity`, and lock inspection through `pg_locks`.

### 4. Follow-up questions

1. Does PostgreSQL resolve deadlocks automatically? It detects and aborts a transaction.
2. Should the application retry? It can, with bounded retries and jitter when the operation is safe.
3. Is a lock timeout the same as a deadlock? No. A lock timeout means a wait exceeded a configured limit; a deadlock involves a cycle.

**Common mistake:** Retrying individual SQL statements rather than the entire transaction.

</details>

<details>
<summary><strong>Q32. How do you perform zero-downtime database schema migrations using Flyway or Liquibase?</strong></summary>

### 1. Interview-ready answer

Zero-downtime migrations require backward-compatible database changes and application deployments that can coexist with both the old and new schema during rollout.

A common approach is expand-and-contract:

1. Add the new schema in a backward-compatible way.
2. Deploy application code that supports both old and new structures.
3. Backfill existing data.
4. Switch reads and writes to the new structure.
5. Remove old schema elements only after all old application versions are gone.

Flyway and Liquibase help version and execute database migrations in a controlled, repeatable process.

### 2. Simple explanation

Do not rename or remove a column while old application instances still depend on it. Introduce the replacement first, migrate gradually, then remove the old one.

### 3. Technical deep dive

Example:

**Release 1:** Add a new nullable column.

```sql
ALTER TABLE customer
ADD COLUMN full_name VARCHAR(200);
```

**Release 2:** Application writes both old and new fields.

**Backfill:** Populate the new field in controlled batches.

**Release 3:** Read from the new field.

**Release 4:** Remove old field after confirming no old version uses it.

Important production considerations:

- Large table locks.
- Long-running index creation.
- `CREATE INDEX CONCURRENTLY` in PostgreSQL.
- Backfill load and transaction size.
- Rollback strategy.
- Application version compatibility.
- Migration ownership in multi-instance deployments.

### 4. Follow-up questions

1. Can every migration be rolled back safely? No. Some data transformations are irreversible without a backup or compensating migration.
2. How do you add a NOT NULL constraint safely? Use a staged validation approach, backfill data, and validate the constraint.
3. What is the expand-and-contract pattern? Add new structures first, migrate usage, then remove obsolete structures.

**Common mistake:** Combining a destructive schema change and application release into one deployment step.

</details>

<details>
<summary><strong>Q33. Explain PostgreSQL replication, read replicas, and replication lag.</strong></summary>

### 1. Interview-ready answer

PostgreSQL replication commonly uses Write-Ahead Log (WAL) records to propagate changes from a primary server to standby servers.

A read replica can serve read-only workloads, reducing pressure on the primary. Replication may be synchronous or asynchronous.

With asynchronous replication, a committed write on the primary may not yet be visible on a replica. This delay is replication lag.

### 2. Simple explanation

The primary handles writes. Replicas receive changes and can serve reads, but they may temporarily be behind.

### 3. Technical deep dive

Important concepts:

- WAL records capture database changes.
- Streaming replication sends WAL from primary to standby.
- Synchronous replication can wait for standby acknowledgement according to configuration.
- Asynchronous replication favors lower write latency but can lose recently acknowledged changes during certain failures.
- Replication lag can be measured by comparing WAL positions and replay progress.

Application design:

- Route writes to the primary.
- Route suitable read-only workloads to replicas.
- Use the primary for read-after-write consistency requirements unless the application has a stronger replica-consistency strategy.
- Monitor lag and stop routing freshness-sensitive reads to replicas that are too far behind.

### 4. Follow-up questions

1. Can a read replica accept writes? A standard physical standby is read-only while in recovery.
2. Does synchronous replication guarantee zero data loss? It depends on synchronous commit settings, acknowledgement level, and failure assumptions.
3. How do you handle read-after-write consistency? Read from the primary or wait until the replica has replayed the required WAL position.

**Common mistake:** Assuming that a successful write on the primary is immediately visible on every replica.

</details>

<details>
<summary><strong>Q34. Explain SELECT FOR UPDATE SKIP LOCKED and how to build a database-backed job queue.</strong></summary>

### 1. Interview-ready answer

`SELECT ... FOR UPDATE` locks selected rows so concurrent transactions cannot modify them in conflicting ways.

`SKIP LOCKED` tells PostgreSQL to skip rows that are already locked rather than waiting for them. This is useful for queue-like workloads where multiple workers claim independent jobs.

### 2. Simple explanation

Imagine multiple workers taking jobs from a shared table. If one worker has locked a job, another worker skips it and claims a different available job.

### 3. Technical deep dive

Example table:

```sql
CREATE TABLE job (
    id BIGSERIAL PRIMARY KEY,
    payload JSONB NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Claim a job:

```sql
BEGIN;

WITH next_job AS (
    SELECT id
    FROM job
    WHERE status = 'PENDING'
    ORDER BY created_at, id
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE job j
SET status = 'PROCESSING'
FROM next_job n
WHERE j.id = n.id
RETURNING j.*;

COMMIT;
```

The row is claimed and the transaction commits quickly. The worker then processes the job outside the database transaction.

Production concerns:

- A worker can crash after claiming a job.
- Add a lease or visibility timeout.
- Recover jobs whose processing lease expires.
- Use retry counters and dead-letter handling.
- Make job processing idempotent.
- Index the queue-selection predicate and ordering columns.
- Consider queue fairness and starvation.

`SKIP LOCKED` is not a general-purpose consistency solution. It deliberately provides an inconsistent view suitable for queue consumers.

### 4. Follow-up questions

1. Why not keep the transaction open while processing the job? Long-held locks and connections reduce throughput and increase contention.
2. What if a worker crashes? Use leases, retry/recovery logic, and idempotent processing.
3. Is this a replacement for Kafka? Not universally. A database queue can be appropriate for moderate workloads tightly coupled to database transactions; Kafka is better suited to durable distributed event streaming and high-throughput messaging patterns.

**Common mistake:** Assuming that claiming a job guarantees it will eventually finish. Recovery and retry behavior must be designed.

</details>

---

# Final Interview Preparation Checklist

Use this checklist to assess readiness for this topic.

- [ ] Explain JPA, Hibernate, and Spring Data JPA without mixing their responsibilities.
- [ ] Draw the entity lifecycle and explain persistence-context behavior.
- [ ] Explain dirty checking and flush versus commit.
- [ ] Diagnose N+1 queries using SQL logs and query plans.
- [ ] Choose between JOIN FETCH, EntityGraph, BatchSize, and DTO projections.
- [ ] Explain owning side, mappedBy, cascade, and orphan removal.
- [ ] Compare optimistic and pessimistic locking.
- [ ] Explain Hibernate batching and persistence-context memory management.
- [ ] Write joins, ranking queries, duplicate detection, and CTEs.
- [ ] Explain PostgreSQL MVCC, VACUUM, and isolation levels.
- [ ] Choose appropriate PostgreSQL index types and column order.
- [ ] Read EXPLAIN ANALYZE and identify expensive plan nodes.
- [ ] Diagnose connection-pool exhaustion, deadlocks, and slow queries.
- [ ] Explain partitioning versus sharding.
- [ ] Design backward-compatible schema migrations.
- [ ] Explain replication lag and read-after-write consistency.
- [ ] Design a safe database-backed job queue.

## Senior-level production scenarios to practise

1. An API becomes slow after a new entity relationship is added. Diagnose N+1 and fetch-plan problems.
2. A batch import of 500,000 records causes heap growth. Explain batching, flush, clear, and transaction sizing.
3. Two users update the same inventory record simultaneously. Compare optimistic and pessimistic locking.
4. PostgreSQL CPU increases after a release. Inspect query plans, indexes, statistics, and connection concurrency.
5. Kubernetes pod count increases and PostgreSQL connections are exhausted. Calculate the aggregate pool budget.
6. A database migration must run while old and new application versions are active. Design expand-and-contract.
7. A read replica is behind and users see stale order status. Design consistency-aware read routing.
8. Multiple workers claim jobs from PostgreSQL. Explain SKIP LOCKED, leases, retries, and idempotency.

---

**Interview principle:** A senior engineer should not stop at knowing an annotation or SQL command. Explain what happens in the database, how concurrency affects it, how to measure the behavior, and what trade-offs the design introduces.