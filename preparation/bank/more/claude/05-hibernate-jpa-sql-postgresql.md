# 05 — Hibernate, JPA, SQL & PostgreSQL

<details>
<summary><strong>Q1. What is the difference between JPA, Hibernate and Spring Data JPA?</strong></summary>

### 1. Naive explanation

JPA is the rulebook. Hibernate is a company that follows the rulebook and does the actual work. Spring Data JPA is a helper that writes the boring repetitive code on top of both.

### 2. Deep technical understanding

| Layer | What it is | Example |
|---|---|---|
| JPA (Jakarta Persistence) | Specification: annotations, `EntityManager`, JPQL | `@Entity`, `@Id`, `persist()` |
| Hibernate | Most common JPA implementation, plus extras (`@BatchSize`, `@Formula`, filters, L2 cache) | `Session`, `SessionFactory` |
| Spring Data JPA | Repository abstraction that generates implementations over `EntityManager` | `JpaRepository`, derived queries |

Spring Data JPA does not replace Hibernate. It calls the JPA API, and Hibernate executes the SQL.

### 3. Interview-ready answer

JPA is a specification, Hibernate is the implementation that generates SQL and manages the persistence context, and Spring Data JPA is a repository layer that removes boilerplate DAO code. In a Spring Boot application all three are normally present together.

### 4. Practical example

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByStatusAndCreatedAtAfter(String status, Instant since);
}
```

Spring generates the implementation, JPA translates the call to JPQL, and Hibernate emits the SQL.

### Follow-up questions

**Q: Can you use JPA without Hibernate?**

Yes. EclipseLink and OpenJPA are other implementations, but Hibernate is the Spring Boot default.

**Q: When would you bypass Spring Data JPA?**

For complex reporting queries, bulk operations or performance-critical paths, where native SQL, `JdbcTemplate` or jOOQ gives more control.

**Q: Where does Hibernate-specific behavior leak into your code?**

Annotations such as `@BatchSize`, `@Where`, `@Formula` and `@Cache` are Hibernate-only and tie you to it.

</details>

<details>
<summary><strong>Q2. Explain entity lifecycle states: transient, persistent, detached and removed.</strong></summary>

### 1. Naive explanation

A transient entity is a Java object the database has never heard of. A persistent entity is one the persistence context is actively watching. A detached entity was being watched but the session closed. A removed entity is marked for deletion.

### 2. Deep technical understanding

| State | In persistence context? | Has DB row? | How you get there |
|---|---|---|---|
| Transient (new) | No | No | `new Order()` |
| Managed (persistent) | Yes | Yes or pending | `persist()`, `find()`, query result |
| Detached | No | Yes | `detach()`, `clear()`, session closed |
| Removed | Yes (scheduled) | Deleted at flush | `remove()` |

- `persist()` makes a transient instance managed.
- `merge()` copies state of a detached instance onto a managed instance and returns the managed one. The argument itself does not become managed.
- Changes to managed entities are written at flush without calling `save()`.

### 3. Interview-ready answer

Entities move between transient, managed, detached and removed. Only managed entities get automatic dirty checking and flush. `merge()` returns a new managed copy rather than reattaching the object you passed.

### Follow-up questions

**Q: Why does modifying a detached entity not update the database?**

It is not tracked by any persistence context. You must `merge()` it or load it again inside a transaction.

**Q: Does `persist()` execute an INSERT immediately?**

Not necessarily. With `SEQUENCE` ids the insert is deferred to flush. With `IDENTITY` ids Hibernate must insert immediately to obtain the id.

</details>

<details>
<summary><strong>Q3. What is the persistence context, and how does dirty checking work?</strong></summary>

### 1. Naive explanation

It is a notebook the session keeps. When you read a row it writes down a photocopy of it. At commit it compares your object against the photocopy and writes only what changed.

### 2. Deep technical understanding

- The persistence context is the first-level cache and identity map: one managed instance per entity id per context.
- On load Hibernate stores a snapshot (loaded state) of each entity.
- At flush it compares current state against the snapshot and issues `UPDATE` for differences.
- Flush occurs at commit, before a query that might be affected (`FlushModeType.AUTO`), or on explicit `flush()`.
- A very large persistence context makes flush slow because every managed entity is compared.

### 3. Interview-ready answer

The persistence context tracks managed entities and their loaded snapshots. At flush Hibernate detects changes by comparing state, so updates need no explicit save call. For bulk work you flush and clear periodically to keep it small.

### 4. Practical example

```java
@Transactional
public void rename(Long id, String name) {
    Customer c = repo.findById(id).orElseThrow();
    c.setName(name); // no save() needed, UPDATE issued at commit
}
```

### Follow-up questions

**Q: Why can loading 100,000 entities in one transaction be slow?**

Each is snapshotted and compared at flush, and memory grows. Use streaming, pagination with clear(), or a DTO projection.

**Q: Does a JPQL bulk `UPDATE` go through dirty checking?**

No. It bypasses the persistence context, so already loaded entities can be stale until refreshed or cleared.

</details>

<details>
<summary><strong>Q4. Explain first-level and second-level cache in Hibernate.</strong></summary>

### 1. Naive explanation

The first-level cache is a sticky note on your desk for one task. The second-level cache is a shared shelf the whole office can read.

### 2. Deep technical understanding

| | L1 cache | L2 cache |
|---|---|---|
| Scope | One `Session`/`EntityManager` | Whole `SessionFactory` (all sessions) |
| Default | Always on | Off, must be enabled |
| Provider | Built in | Ehcache, Infinispan, JCache providers |
| Strategies | n/a | read-only, nonstrict-read-write, read-write, transactional |

- L2 caches entity state by id, and optionally collections and query results.
- A multi-node deployment needs a distributed or invalidating L2 cache, otherwise nodes serve stale data.
- Native SQL and bulk updates can bypass cache invalidation.

### 3. Interview-ready answer

L1 is per-session and automatic. L2 is shared across sessions, optional, and suitable for read-mostly reference data. I would use it carefully because of staleness and invalidation in clustered deployments, and often prefer an explicit application cache such as Redis.

### Follow-up questions

**Q: Does `findById` hit the database twice in the same transaction?**

No. The second call returns the instance from L1.

**Q: Why is the query cache rarely recommended?**

It is invalidated whenever any involved table changes, so it helps only for stable data.

</details>

<details>
<summary><strong>Q5. What is the N+1 select problem, and how do you fix it?</strong></summary>

### 1. Naive explanation

You ask for 100 orders with one query, then ask the database 100 more times, once per order, for its items. One plus N trips instead of one or two.

### 2. Deep technical understanding

- It occurs when a lazy association is touched in a loop after loading a list of parents.
- Detection: enable SQL logging or Hibernate statistics and count statements per request.
- Fixes:
  - `JOIN FETCH` in JPQL.
  - `@EntityGraph` on repository methods.
  - `@BatchSize` or `hibernate.default_batch_fetch_size` to load children in groups with `IN (...)`.
  - DTO projections selecting only needed columns.
- Pitfalls: `JOIN FETCH` on a collection combined with pagination forces in-memory pagination (warning HHH000104). Fetching two `List` collections at once throws `MultipleBagFetchException`.

### 3. Interview-ready answer

N+1 is one query for parents plus one per parent for lazy children. I fix it with fetch joins, entity graphs or batch fetching, and use DTO projections for read endpoints. For paged collections I fetch ids first, then fetch the children with `IN`.

### 4. Practical example

```java
@Query("select o from Order o join fetch o.items where o.status = :s")
List<Order> findWithItems(@Param("s") String status);
```

### Follow-up questions

**Q: Why is `JOIN FETCH` with pagination dangerous?**

Rows multiply by the child count, so Hibernate cannot apply `LIMIT` in SQL and paginates in memory.

**Q: Is switching to `EAGER` a fix?**

No. It loads data even when not needed and can still produce N+1 with some query styles.

**Q: How do you catch it in tests?**

Assert the statement count with Hibernate statistics or a datasource proxy library.

</details>

<details>
<summary><strong>Q6. Lazy versus eager loading. What causes LazyInitializationException?</strong></summary>

### 1. Naive explanation

Lazy means "fetch it only when someone asks". The exception happens when someone asks after the database connection has been handed back.

### 2. Deep technical understanding

- Defaults: `@ManyToOne` and `@OneToOne` are `EAGER`. `@OneToMany` and `@ManyToMany` are `LAZY`.
- A lazy association is a proxy or `PersistentCollection`. Touching it outside an open session throws `LazyInitializationException`.
- Fixes: fetch what you need in the query, map to DTOs inside the transaction, or use `@EntityGraph`.
- Poor fixes: `EAGER` everywhere, or `open-in-view` as a crutch.

### 3. Interview-ready answer

Collections are lazy by default. The exception means a lazy association was accessed after the session closed. I solve it by fetching explicitly in the query or by returning DTOs from the service layer, and I set `@ManyToOne` to `LAZY` explicitly.

### Follow-up questions

**Q: Why set `@ManyToOne(fetch = LAZY)` explicitly?**

Its default is eager, which silently loads parents on every child query.

**Q: Does `Hibernate.initialize()` solve it?**

It loads one association, but it does not prevent N+1 when called in a loop.

</details>

<details>
<summary><strong>Q7. When do you use JOIN FETCH, @EntityGraph and @BatchSize?</strong></summary>

### 1. Naive explanation

All three decide how much related data comes back and when. They differ in how they are written and which queries they suit.

### 2. Deep technical understanding

| Tool | Where | Best for | Limit |
|---|---|---|---|
| `JOIN FETCH` | JPQL | One specific query | Pagination issue with collections |
| `@EntityGraph` | Repository method | Reusable fetch plans without editing JPQL | Same collection/pagination limits |
| `@BatchSize` / batch fetch size | Entity or global | Lazy loading in groups, safe with paging | Still extra queries |

### 3. Interview-ready answer

For a single-valued association I use fetch join or entity graph. For collections with pagination I page the parent ids first and rely on batch fetching for children. DTO projections are my default for read-only endpoints.

### Follow-up questions

**Q: Can you combine entity graph with pagination?**

Only safely for single-valued associations. For collections you still hit the in-memory pagination problem.

</details>

<details>
<summary><strong>Q8. Explain @OneToMany, @ManyToOne and @ManyToMany mapping pitfalls.</strong></summary>

### 1. Naive explanation

Relationships look easy on paper, but the way you map them decides how many extra SQL statements and surprises you get.

### 2. Deep technical understanding

- Prefer bidirectional `@OneToMany(mappedBy=...)` with `@ManyToOne(fetch = LAZY)` owning the foreign key.
- A unidirectional `@OneToMany` without `@JoinColumn` creates a join table and extra statements.
- Keep both sides in sync with helper methods (`addItem`, `removeItem`).
- `@ManyToMany` with a `List` removes and re-inserts all join rows on change. Use a `Set`, or better, model the join as its own entity.
- Avoid `CascadeType.REMOVE` and `ALL` on `@ManyToMany`: it can delete shared rows.

### 3. Interview-ready answer

I make the many side own the relation, keep it lazy, synchronize both sides in helper methods, use sets for many-to-many, and prefer an explicit join entity when the relation has its own attributes.

### Follow-up questions

**Q: Why use an explicit join entity?**

The relation usually gains columns later (created date, role), and it avoids delete-all-reinsert behavior.

</details>

<details>
<summary><strong>Q9. Explain mappedBy, the owning side, cascade and orphanRemoval.</strong></summary>

### 1. Naive explanation

The owning side is the one that holds the foreign key column and is the only side Hibernate reads to write it. Cascade says "do to the children what I do to myself". Orphan removal says "a child I drop from my list should be deleted".

### 2. Deep technical understanding

- `mappedBy` marks the inverse side. Changes made only on the inverse side are not persisted.
- `cascade` propagates `PERSIST`, `MERGE`, `REMOVE`, `REFRESH`, `DETACH`.
- `orphanRemoval = true` deletes a child when it is removed from the parent collection, even without calling `remove` on the child.
- Use cascade only for true parent-child ownership (order and its lines), not for shared entities.

### 3. Interview-ready answer

The foreign key owner is the side without `mappedBy`. I cascade only within aggregate boundaries and use `orphanRemoval` for composition relations where the child cannot exist without the parent.

### Follow-up questions

**Q: What happens if you add a child only to the parent's list and the child's back-reference is not set?**

The foreign key is not written, because the owning side was not updated.

</details>

<details>
<summary><strong>Q10. Explain optimistic and pessimistic locking, and how @Version works.</strong></summary>

### 1. Naive explanation

Optimistic: assume nobody else is editing and check at the end. Pessimistic: lock the row first so nobody else can touch it.

### 2. Deep technical understanding

- `@Version` adds a counter or timestamp. Hibernate issues `UPDATE ... WHERE id = ? AND version = ?`. Zero rows updated means a conflict, so an optimistic lock exception is thrown.
- Pessimistic locks use `SELECT ... FOR UPDATE` (`LockModeType.PESSIMISTIC_WRITE`) and hold the row until the transaction ends.
- Optimistic suits low contention and long user think-time. Pessimistic suits high contention on short critical sections.
- Always set a lock timeout hint for pessimistic locks.

### 3. Interview-ready answer

I use optimistic locking with `@Version` by default and retry on conflict. I switch to pessimistic locking only for hot rows with high contention, keeping the transaction very short.

### 4. Practical example

```java
@Entity
public class Account {
    @Id Long id;
    @Version Long version;
    BigDecimal balance;
}
```

### Follow-up questions

**Q: How do you handle an optimistic lock failure in an API?**

Retry a bounded number of times for server-side operations, or return a conflict response (HTTP 409) so the client can reload.

**Q: Does `@Version` protect against bulk JPQL updates?**

No, unless the query increments the version explicitly.

</details>

<details>
<summary><strong>Q11. What is the difference between save(), saveAndFlush(), persist() and merge()?</strong></summary>

### 1. Naive explanation

`persist` says "this is a new thing, manage it". `merge` says "here is a copy of something, apply its state". `save` is Spring's smart wrapper that chooses between them. `flush` is separate: it forces pending SQL out now.

### 2. Deep technical understanding

- Spring Data `save()` calls `persist()` when `isNew()` (no id or no version) and `merge()` otherwise.
- `merge()` on an entity with an assigned id often triggers an extra `SELECT` first.
- `saveAndFlush()` also flushes immediately, forcing SQL to the database within the transaction (not a commit).
- `persist()` returns void and makes the same instance managed. `merge()` returns a different managed instance.

### 3. Interview-ready answer

`save` decides persist versus merge based on whether the entity is new. `flush` only synchronizes SQL, it does not commit. I use the returned instance from `save()` and avoid `saveAndFlush` unless I need the database state immediately.

### Follow-up questions

**Q: Why does `save()` sometimes run a SELECT before INSERT?**

When ids are assigned manually, Spring treats the entity as not new, calls `merge()`, and Hibernate checks whether the row exists.

</details>

<details>
<summary><strong>Q12. How do you do batch inserts and updates in Hibernate?</strong></summary>

### 1. Naive explanation

Instead of sending 1,000 separate INSERT statements, you hand the database groups of statements in one trip.

### 2. Deep technical understanding

- Set `hibernate.jdbc.batch_size` (for example 50), plus `hibernate.order_inserts` and `hibernate.order_updates`.
- `IDENTITY` id generation disables insert batching. Use `SEQUENCE` with a pooled optimizer and a matching `allocationSize`.
- Flush and clear the persistence context every batch to limit memory.
- With PostgreSQL JDBC, `reWriteBatchedInserts=true` rewrites batches into multi-row inserts.
- For very large loads use `JdbcTemplate.batchUpdate` or PostgreSQL `COPY`.

### 3. Interview-ready answer

I enable JDBC batching, use sequence-based ids, flush and clear periodically, and turn on the PostgreSQL rewrite option. For bulk volumes I bypass the ORM.

### Follow-up questions

**Q: How do you confirm batching is actually working?**

Check the driver or proxy logs for batch execution counts, not just statement text.

</details>

<details>
<summary><strong>Q13. How do equals(), hashCode() and Lombok interact badly with entities?</strong></summary>

### 1. Naive explanation

If two objects claim to be equal but one of them changes its fingerprint after being saved, collections lose track of it.

### 2. Deep technical understanding

- Generated ids are `null` before persist, so an id-based `hashCode` changes after save, breaking `HashSet` membership.
- Lombok `@Data` and `@EqualsAndHashCode` include all fields, including lazy collections, which triggers loading or `LazyInitializationException`.
- `@ToString` on bidirectional relations causes infinite recursion.
- Hibernate proxies are subclasses, so `getClass()`-based equality can fail.
- Safer options: equality on a stable business key, or an id-based `equals` with a constant `hashCode`.

### 3. Interview-ready answer

I avoid `@Data` on entities, exclude associations from `toString`, and base equality on a business key or use a carefully implemented id-based pattern that is proxy-safe.

### Follow-up questions

**Q: Is a constant `hashCode` acceptable?**

It is correct but degrades hash collections to linear scans. It is tolerable for small per-parent collections.

</details>

<details>
<summary><strong>Q14. Entity versus DTO versus projection: when do you use which?</strong></summary>

### 1. Naive explanation

Entities are the live, tracked records for changing data. DTOs and projections are read-only snapshots shaped for a specific screen or API.

### 2. Deep technical understanding

- Entities are for write paths and aggregate logic.
- Interface projections and class (constructor) projections fetch only listed columns and skip the persistence context.
- Returning entities from controllers risks lazy-loading during serialization, over-exposing fields, and coupling the API to the schema.
- MapStruct or manual mappers convert entities to API DTOs.

### 3. Interview-ready answer

Entities for commands that change state, projections or DTOs for queries and API responses. It reduces payload, prevents lazy loading surprises, and decouples the API contract from the database.

### 4. Practical example

```java
public interface OrderSummary {
    Long getId();
    String getStatus();
    BigDecimal getTotal();
}
List<OrderSummary> findByCustomerId(Long customerId);
```

### Follow-up questions

**Q: Are projections always faster?**

They reduce columns and skip tracking, so typically yes for reads. For tiny result sets the difference may be negligible.

</details>

<details>
<summary><strong>Q15. How do @Transactional boundaries work with Hibernate, and what is the open-in-view anti-pattern?</strong></summary>

### 1. Naive explanation

A transaction is the window where Hibernate may read and write. Open-in-view keeps that window propped open while the web page is being built, which hides problems and holds database connections too long.

### 2. Deep technical understanding

- Spring creates a proxy that begins and commits the transaction around the public method call.
- `spring.jpa.open-in-view` defaults to `true` in Spring Boot. It keeps the `EntityManager` open through view rendering, so lazy loads work in controllers, and Boot logs a warning about it.
- Costs: connections held longer, hidden N+1 queries, data access outside the service layer.
- Best practice: set it to `false`, fetch what the use case needs inside the service transaction, return DTOs.
- Keep transactions short and avoid remote calls inside them. `readOnly = true` can skip flush work.
- Self-invocation inside the same class bypasses the proxy, so `@Transactional` has no effect there.

### 3. Interview-ready answer

I disable open-in-view, define transactions at the service layer, keep them short, and ensure all lazy data needed by the response is fetched or mapped before returning.

### Follow-up questions

**Q: Why does a `@Transactional` method called from another method in the same class not work?**

The call does not go through the Spring proxy, so no transaction advice runs.

**Q: What does `readOnly = true` really do?**

It is a hint: Hibernate may skip dirty checking, and some drivers or routing setups send the query to a replica.

</details>

<details>
<summary><strong>Q16. Explain the types of SQL joins with examples.</strong></summary>

### 1. Naive explanation

A join lines up rows from two tables by a matching value. The type decides what happens to rows that find no partner.

### 2. Deep technical understanding

| Join | Returns |
|---|---|
| `INNER JOIN` | Only rows with a match in both tables |
| `LEFT JOIN` | All left rows, matched right rows or `NULL` |
| `RIGHT JOIN` | All right rows, matched left rows or `NULL` |
| `FULL JOIN` | All rows from both, `NULL` where unmatched |
| `CROSS JOIN` | Every combination (Cartesian product) |
| Self join | A table joined to itself (employee and manager) |

Anti-join pattern: customers with no orders.

```sql
SELECT c.id
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;
```

`NOT EXISTS` is usually safer than `NOT IN`, because `NOT IN` returns no rows if the subquery contains a `NULL`.

### 3. Interview-ready answer

Inner returns matches only, left keeps all left rows, full keeps all rows from both, cross multiplies. For "find missing" problems I use `LEFT JOIN ... IS NULL` or `NOT EXISTS`.

### Follow-up questions

**Q: Why can a condition in `WHERE` break a left join?**

Filtering on a right-table column in `WHERE` removes the `NULL` rows and effectively turns it into an inner join. Put the condition in `ON` instead.

**Q: What join algorithms does PostgreSQL use?**

Nested loop, hash join and merge join, chosen by the planner from statistics.

</details>

<details>
<summary><strong>Q17. Find the second-highest salary. Show several ways.</strong></summary>

### 1. Naive explanation

Sort salaries from the top, skip the highest one, take the next. Ties are the trap.

### 2. Deep technical understanding

```sql
-- 1. OFFSET (distinct handles ties)
SELECT DISTINCT salary FROM employee ORDER BY salary DESC OFFSET 1 LIMIT 1;

-- 2. Subquery
SELECT MAX(salary) FROM employee WHERE salary < (SELECT MAX(salary) FROM employee);

-- 3. Window function
SELECT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM employee
) t WHERE r = 2 LIMIT 1;
```

- `DENSE_RANK` is the general solution for the Nth highest.
- If there is no second value, approach 1 returns no row while approach 2 returns `NULL`.

### 3. Interview-ready answer

I would use `DENSE_RANK` for correctness with ties and generalization to Nth, and mention the subquery and offset variants with their edge cases.

### Follow-up questions

**Q: Second-highest salary per department?**

Add `PARTITION BY department_id` in the window function.

</details>

<details>
<summary><strong>Q18. Explain window functions: ROW_NUMBER, RANK, DENSE_RANK, LAG and LEAD.</strong></summary>

### 1. Naive explanation

A window function looks at neighboring rows to compute a value for each row, without collapsing rows the way `GROUP BY` does.

### 2. Deep technical understanding

| Function | Behavior with ties (10, 10, 8) |
|---|---|
| `ROW_NUMBER()` | 1, 2, 3 (unique) |
| `RANK()` | 1, 1, 3 (gap) |
| `DENSE_RANK()` | 1, 1, 2 (no gap) |

- `LAG(col, n)` reads a previous row, `LEAD(col, n)` a following row.
- `SUM(x) OVER (PARTITION BY k ORDER BY d)` gives running totals.
- Top N per group:

```sql
SELECT * FROM (
  SELECT e.*, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) rn
  FROM employee e
) t WHERE rn <= 3;
```

### 3. Interview-ready answer

Window functions compute per-row aggregates and rankings over a partition and order. I use `ROW_NUMBER` for top-N and deduplication, and `LAG` for change detection and running totals.

### Follow-up questions

**Q: Can you use a window function in `WHERE`?**

No. Windows are evaluated after `WHERE`, so wrap the query in a subquery or CTE and filter outside.

</details>

<details>
<summary><strong>Q19. GROUP BY versus HAVING versus WHERE.</strong></summary>

### 1. Naive explanation

`WHERE` filters rows before they are grouped. `HAVING` filters groups after they are formed.

### 2. Deep technical understanding

Logical order: `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`.

```sql
SELECT dept_id, COUNT(*) 
FROM employee
WHERE active = true
GROUP BY dept_id
HAVING COUNT(*) > 5;
```

- Aggregates cannot appear in `WHERE`.
- Filter early with `WHERE` whenever possible: it reduces rows the aggregation must process.

### 3. Interview-ready answer

`WHERE` restricts input rows, `GROUP BY` forms groups, `HAVING` restricts groups based on aggregates. Anything that does not depend on an aggregate belongs in `WHERE`.

### Follow-up questions

**Q: Why can't a column alias from `SELECT` be used in `WHERE`?**

`WHERE` runs before `SELECT`, so the alias does not exist yet.

</details>

<details>
<summary><strong>Q20. How do you find and delete duplicate rows?</strong></summary>

### 1. Naive explanation

Group by the columns that define "same", find groups bigger than one, then keep one row per group and delete the rest.

### 2. Deep technical understanding

```sql
-- Find
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;

-- Delete, keep the lowest id
DELETE FROM users u
USING (
  SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) rn FROM users
) d
WHERE u.id = d.id AND d.rn > 1;
```

- PostgreSQL alternative without a surrogate id: use `ctid`.
- Prevent recurrence with a unique constraint or unique index (and normalize case if needed).
- On large tables, delete in batches to avoid long locks and bloat.

### 3. Interview-ready answer

Identify duplicates with `GROUP BY ... HAVING`, delete using `ROW_NUMBER` keeping one row, and then add a unique constraint so the problem cannot return.

### Follow-up questions

**Q: How do you do this safely in production?**

Take a backup or work in a transaction, delete in batches, then create the unique index concurrently.

</details>

<details>
<summary><strong>Q21. CTEs versus subqueries versus temp tables.</strong></summary>

### 1. Naive explanation

A CTE is a named step in a query. A subquery is the same idea inline. A temp table is a real scratch table you can index and reuse.

### 2. Deep technical understanding

- Since PostgreSQL 12, non-recursive CTEs referenced once are inlined like subqueries. Use `MATERIALIZED` or `NOT MATERIALIZED` to control it.
- Recursive CTEs handle hierarchies (org charts, category trees).
- Temp tables are materialized, can be indexed and analyzed, and persist for the session. Good for reuse across several statements.
- CTEs improve readability. They are not automatically faster.

### 3. Interview-ready answer

I use CTEs for readability and recursion, subqueries for simple filters, and temp tables when an intermediate result is large, reused, or needs an index.

### Follow-up questions

**Q: When is a CTE a performance trap?**

On older PostgreSQL versions where CTEs always materialized, or when a materialized CTE prevents pushing filters down.

</details>

<details>
<summary><strong>Q22. Explain transaction isolation levels and how they map to PostgreSQL.</strong></summary>

### 1. Naive explanation

Isolation says how much of other people's in-progress work you are allowed to see. Stricter means fewer surprises but more conflicts.

### 2. Deep technical understanding

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| Read Uncommitted | Possible (standard) | Possible | Possible |
| Read Committed | No | Possible | Possible |
| Repeatable Read | No | No | Possible (standard) |
| Serializable | No | No | No |

PostgreSQL specifics:
- Default is Read Committed. Each statement sees a fresh snapshot.
- Read Uncommitted behaves like Read Committed.
- Repeatable Read uses one snapshot per transaction and also prevents phantoms in practice, but can raise serialization failures.
- Serializable uses Serializable Snapshot Isolation and may abort transactions with SQLSTATE `40001`, so the application must retry.

### 3. Interview-ready answer

PostgreSQL defaults to Read Committed, which is fine for most workloads. For invariants spanning multiple rows I use Serializable with retry logic, or explicit locking.

### Follow-up questions

**Q: What is write skew?**

Two transactions read overlapping data, each updates a different row based on that read, and together they violate an invariant. Serializable prevents it.

</details>

<details>
<summary><strong>Q23. How does MVCC work in PostgreSQL?</strong></summary>

### 1. Naive explanation

Instead of overwriting a row, PostgreSQL keeps the old version and adds a new one. Each transaction sees whichever version was valid when its snapshot was taken.

### 2. Deep technical understanding

- Each tuple has `xmin` (creating transaction id) and `xmax` (deleting or updating transaction id).
- An `UPDATE` writes a new tuple version and marks the old one with `xmax`.
- Visibility rules compare tuple ids to the transaction snapshot.
- Readers do not block writers and writers do not block readers.
- Old versions become dead tuples and are reclaimed by vacuum.
- HOT updates can avoid index changes when no indexed column changes and space is available on the page.

### 3. Interview-ready answer

PostgreSQL uses multi-version concurrency control: updates create new row versions, snapshots decide visibility, and vacuum later cleans dead versions. That gives high read concurrency at the cost of bloat management.

### Follow-up questions

**Q: Why can frequent updates hurt performance?**

They create many dead tuples and index churn. Without timely vacuum, tables and indexes bloat.

</details>

<details>
<summary><strong>Q24. What does VACUUM or autovacuum do, and what is table bloat?</strong></summary>

### 1. Naive explanation

Old row versions pile up like unrecycled paper. Vacuum marks that space reusable so the table does not keep growing.

### 2. Deep technical understanding

- Vacuum removes dead tuples, updates the visibility map and free space map, and freezes old transaction ids to avoid wraparound.
- `VACUUM FULL` rewrites the table and takes an exclusive lock. Prefer `pg_repack` for online rebuilds.
- Long-running or idle-in-transaction sessions hold back cleanup.
- Tune per table: `autovacuum_vacuum_scale_factor`, `autovacuum_vacuum_cost_limit`.
- Monitor `n_dead_tup` in `pg_stat_user_tables` and the oldest transaction age.

### 3. Interview-ready answer

Autovacuum reclaims dead tuples and prevents transaction id wraparound. If bloat appears I look first for long transactions, tune autovacuum on hot tables, and rebuild online if needed.

### Follow-up questions

**Q: What is transaction id wraparound?**

Transaction ids are 32-bit and finite. If old rows are not frozen in time, PostgreSQL will force protective shutdown behavior, so freezing must keep up.

</details>

<details>
<summary><strong>Q25. B-tree, GIN, GiST and BRIN indexes: when do you use each?</strong></summary>

### 1. Naive explanation

Different data needs different lookup structures, the way a phone book, a keyword index and a map each serve a different search.

### 2. Deep technical understanding

| Index | Best for |
|---|---|
| B-tree (default) | Equality, ranges, sorting, `ORDER BY` |
| Hash | Equality only |
| GIN | `jsonb`, arrays, full-text search, `pg_trgm` for `LIKE '%x%'` |
| GiST | Geometric data, ranges, nearest-neighbor, trigram |
| BRIN | Very large append-only tables with naturally ordered data (timestamps) |

### 3. Interview-ready answer

B-tree covers most cases. I use GIN for `jsonb` and text search, GiST for spatial or range types, and BRIN for huge time-ordered tables where a tiny index is enough.

### Follow-up questions

**Q: Why doesn't a B-tree help `LIKE '%abc'`?**

A leading wildcard prevents ordered prefix lookup. Use a trigram GIN or GiST index.

</details>

<details>
<summary><strong>Q26. Explain composite, partial and covering indexes.</strong></summary>

### 1. Naive explanation

A composite index covers several columns in a defined order. A partial index covers only some rows. A covering index stores extra columns so the table need not be read at all.

### 2. Deep technical understanding

- Composite follows the leftmost-prefix rule: an index on `(a, b)` helps filters on `a` or `a, b`, not `b` alone.
- Put equality columns first, then range or sort columns.
- Partial: `CREATE INDEX ... WHERE status = 'ACTIVE'` is smaller and faster for that subset.
- Covering: `CREATE INDEX ... (a) INCLUDE (b)` enables index-only scans, which also depend on the visibility map being current.
- Expression indexes: `(lower(email))`.
- Every index slows writes and uses space.

### 3. Interview-ready answer

I design composite indexes from the actual query predicates, use partial indexes for hot subsets, and add `INCLUDE` columns when index-only scans pay off, while watching write cost.

### Follow-up questions

**Q: Does column order in a composite index matter?**

Yes. It determines which predicates can use the index efficiently.

</details>

<details>
<summary><strong>Q27. How do you read EXPLAIN ANALYZE?</strong></summary>

### 1. Naive explanation

`EXPLAIN` shows the route the database plans to take. `ANALYZE` actually runs the query and shows how the trip really went.

### 2. Deep technical understanding

- Look for scan types: `Seq Scan`, `Index Scan`, `Index Only Scan`, `Bitmap Heap Scan`.
- Compare estimated versus actual rows. Large gaps suggest stale statistics or correlated columns.
- Check join types (nested loop, hash, merge) and where most time is spent.
- Add `BUFFERS` to see cache hits versus reads.
- `EXPLAIN ANALYZE` executes the statement, so wrap `INSERT/UPDATE/DELETE` in a transaction and roll back.
- A sequential scan is not always bad: for small tables or large result fractions it is optimal.

### 3. Interview-ready answer

I read plans bottom-up, compare estimates to actuals, find the node with the highest time, then fix statistics, indexes or the query shape accordingly.

### Follow-up questions

**Q: Estimated 10 rows but actual 500,000. What do you do?**

Run `ANALYZE`, check statistics targets, consider extended statistics for correlated columns, and review the query predicates.

</details>

<details>
<summary><strong>Q28. A query suddenly became slow. How do you diagnose it?</strong></summary>

### 1. Naive explanation

Find out what changed: the data, the plan, the load, or locks. Then confirm with evidence instead of guessing.

### 2. Deep technical understanding

1. Identify the query: `pg_stat_statements`, slow query log (`log_min_duration_statement`), `auto_explain`.
2. Get the current plan with `EXPLAIN (ANALYZE, BUFFERS)` and compare with a previous good plan.
3. Check statistics freshness (`ANALYZE`) and bloat.
4. Check for lock waits in `pg_stat_activity` and `pg_locks`.
5. Check resource saturation: CPU, I/O, connection count, memory.
6. For ORM code, check for N+1 or a changed parameter type causing an index to be skipped.

### 3. Interview-ready answer

I first isolate the query and its plan, compare against the previous behavior, then check statistics, locks and resource pressure. I fix the root cause (index, statistics, query rewrite) and add monitoring so it is caught earlier next time.

### Follow-up questions

**Q: Why might a plan flip after a deployment?**

Different parameter values, stale statistics, a generic versus custom prepared-statement plan, or a new data distribution.

</details>

<details>
<summary><strong>Q29. Partitioning versus sharding.</strong></summary>

### 1. Naive explanation

Partitioning splits one big table into pieces inside one database. Sharding splits data across different database servers.

### 2. Deep technical understanding

- Declarative partitioning in PostgreSQL: range, list, hash.
- Benefits: partition pruning, faster retention (drop old partitions), smaller indexes, easier maintenance.
- Sharding scales writes and storage beyond one node but adds routing, cross-shard queries and rebalancing complexity. Tools include Citus or application-level sharding.
- Partitioning does not by itself add horizontal write scale.

### 3. Interview-ready answer

I partition first, typically by time, for manageability and pruning. I consider sharding only when a single node's write throughput or storage limit is reached, because of its operational cost.

### Follow-up questions

**Q: What makes a good partition key?**

One that appears in most query filters and distributes data and retention naturally, such as created date.

</details>

<details>
<summary><strong>Q30. How do you tune and size connection pools (HikariCP)?</strong></summary>

### 1. Naive explanation

A pool is a limited set of reusable database connections. Too few and requests queue. Too many and the database drowns.

### 2. Deep technical understanding

- Database connections are costly. A small pool often outperforms a large one. A common starting heuristic from the HikariCP documentation is about `(cores * 2) + effective spindle count`, then measure.
- Total connections equals pods multiplied by `maximumPoolSize`, and must stay under the database's `max_connections`.
- Important settings: `maximumPoolSize`, `connectionTimeout`, `maxLifetime` (shorter than any network or database idle timeout), `leakDetectionThreshold`.
- Use PgBouncer when many instances would otherwise exceed the limit.
- Long transactions and remote calls inside transactions starve the pool.

### 3. Interview-ready answer

I size pools small and based on measurement, compute the total across all replicas against database limits, keep transactions short, and use a connection pooler such as PgBouncer when scaling out.

### Follow-up questions

**Q: Pods scale from 5 to 20 and connections are exhausted. Why?**

Each new pod brings its own full pool, so total connections multiply. Reduce per-pod pool size, add PgBouncer, or cap autoscaling.

**Q: How do you detect connection leaks?**

Enable `leakDetectionThreshold`, which logs stack traces for connections held too long.

</details>

<details>
<summary><strong>Q31. How do deadlocks occur in PostgreSQL, and how do you avoid them?</strong></summary>

### 1. Naive explanation

Two transactions each hold a lock the other needs, and both wait forever, so the database aborts one.

### 2. Deep technical understanding

- Transaction A locks row 1 then wants row 2, while B locks row 2 then wants row 1.
- PostgreSQL detects the cycle after `deadlock_timeout` (default 1 second), aborts one transaction, and returns error `40P01`.
- Avoidance: acquire locks in a consistent order (for example by ascending id), keep transactions short, avoid user interaction inside transactions.
- Diagnose with the server log and `pg_locks`/`pg_stat_activity`.
- Applications should retry the aborted transaction.

### 3. Interview-ready answer

I prevent deadlocks with consistent lock ordering and short transactions, and handle the rare remaining ones with a bounded retry.

### Follow-up questions

**Q: How do you lock multiple rows safely?**

Select them in a deterministic order with `SELECT ... FOR UPDATE ORDER BY id`.

</details>

<details>
<summary><strong>Q32. How do you run zero-downtime schema migrations with Flyway or Liquibase?</strong></summary>

### 1. Naive explanation

Change the database in small, backward-compatible steps so old and new application versions both keep working during the rollout.

### 2. Deep technical understanding

- Expand and contract: add new column or table first, deploy code that writes both, backfill, switch reads, then remove the old structure later.
- Add columns as nullable. In PostgreSQL 11+ adding a column with a constant default is fast.
- Backfill in batches, never in one giant update.
- `CREATE INDEX CONCURRENTLY` avoids blocking writes (cannot run inside a transaction block).
- Add constraints as `NOT VALID`, then `VALIDATE CONSTRAINT` to avoid long locks.
- Set `lock_timeout` so a migration fails instead of queueing behind long transactions.
- Never edit an already-applied migration: Flyway checksums will fail. Add a new version.

### 3. Interview-ready answer

I make schema changes backward compatible in several releases, avoid long exclusive locks, backfill in batches, create indexes concurrently, and treat applied migrations as immutable.

### Follow-up questions

**Q: How do you roll back a failed migration?**

Prefer forward fixes. Rollback scripts are risky for data changes, so keep migrations small and reversible where practical.

</details>

<details>
<summary><strong>Q33. Explain replication, read replicas and replication lag.</strong></summary>

### 1. Naive explanation

Replicas are copies of the primary database that follow along a little behind. Reading from them spreads load, but they may show slightly older data.

### 2. Deep technical understanding

- Streaming (physical) replication ships WAL to standbys. Logical replication replicates selected tables and can feed other systems.
- Asynchronous replication has lag. Synchronous replication waits for standby acknowledgement at a latency cost.
- Read-your-writes problem: a user writes, then reads from a lagging replica and does not see the change.
- Mitigations: route recent-writer reads to the primary, use session stickiness, wait for a replay position, or use `synchronous_commit = remote_apply` for critical flows.
- Monitor lag via `pg_stat_replication`.

### 3. Interview-ready answer

Replicas scale reads and provide failover, but async lag means reads can be stale. I route latency-tolerant reads to replicas and read-after-write paths to the primary.

### Follow-up questions

**Q: What can make lag grow?**

Heavy write bursts, long-running queries on the standby conflicting with replay, or slow network and disk.

</details>

<details>
<summary><strong>Q34. How do you use SELECT ... FOR UPDATE SKIP LOCKED for queue-style tables?</strong></summary>

### 1. Naive explanation

Several workers grab jobs from one table. Each worker skips jobs already grabbed by someone else instead of waiting.

### 2. Deep technical understanding

```sql
WITH next AS (
  SELECT id FROM job
  WHERE status = 'PENDING'
  ORDER BY created_at
  LIMIT 10
  FOR UPDATE SKIP LOCKED
)
UPDATE job SET status = 'PROCESSING'
FROM next WHERE job.id = next.id
RETURNING job.*;
```

- Locks are held until the transaction ends, so a crashed worker releases its jobs automatically.
- Add a processing timeout and retry count to handle stuck jobs.
- Works well for moderate throughput job queues and the transactional outbox pattern.
- At very high volume or when ordering and replay matter, a broker like Kafka is a better fit.

### 3. Interview-ready answer

`SKIP LOCKED` lets many workers claim distinct rows concurrently without blocking each other. It is a pragmatic queue for moderate scale and fits the outbox pattern.

### Follow-up questions

**Q: Does it guarantee strict ordering?**

No. Skipped locked rows mean later rows can be processed first.

</details>
