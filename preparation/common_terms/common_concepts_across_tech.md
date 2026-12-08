# Common Ideas Across Technologies

Many tools look different but solve the same problem at a different layer. Learn the pattern once, then map each tool onto it.

## Contents

1. [Interface, implementation and driver layers](#1-interface-implementation-and-driver-layers)
2. [Proxy-based cross-cutting behavior](#2-proxy-based-cross-cutting-behavior)
3. [Who schedules the work (concurrency models)](#3-who-schedules-the-work-concurrency-models)
4. [Columnar and analytics storage](#4-columnar-and-analytics-storage)
5. [Partitioning by key](#5-partitioning-by-key)
6. [Caching layers](#6-caching-layers)
7. [Messaging semantics](#7-messaging-semantics)
8. [Resilience patterns](#8-resilience-patterns)
9. [Concurrency control and consistency](#9-concurrency-control-and-consistency)
10. [Scheduling and orchestration](#10-scheduling-and-orchestration)
11. [Index structures: avoid scanning everything](#11-index-structures-avoid-scanning-everything)
12. [Observability](#12-observability)
13. [Python vs Java memory mapping](#13-python-vs-java-memory-mapping)
14. [Java memory areas](#14-java-memory-areas)

---

## 1. Interface, implementation and driver layers

**Idea:** code against a stable interface and swap the engine underneath.

| Interface or facade | Implementation | Lower layer |
|---|---|---|
| SLF4J | Logback, Log4j2 | Appenders (file, console) |
| Spring Data JPA (repositories) | JPA (spec, `EntityManager`) -> Hibernate (provider) | JDBC -> PostgreSQL driver |
| Spring Cache (`@Cacheable`) | Caffeine, Redis | Redis client (Lettuce) |
| Micrometer | Prometheus, Datadog, Cloud Monitoring | Metrics registry |
| Spring Cloud Stream | Kafka binder, Pub/Sub binder | Client libraries |
| Servlet API | Tomcat, Jetty | Sockets |
| Python: SQLAlchemy | ORM -> Core | DB-API -> `psycopg2` |

**Persistence chain:**

```
Spring Data JPA -> JPA (spec) -> Hibernate (provider) -> JDBC -> driver -> PostgreSQL
```

Each layer wraps the one below it. Spring Data JPA wraps JPA, not Hibernate directly.

---

## 2. Proxy-based cross-cutting behavior

**Idea:** the framework wraps your bean in a proxy that adds behavior before and after your method.

| Feature | What the proxy adds                                                   |
|---|-----------------------------------------------------------------------|
| `@Transactional` | Begin, commit or roll back                                            |
| `@Cacheable` | Check cache before calling                                            |
| `@Async` | Run on another thread                                                 |
| `@Retryable` / Resilience4j | Retry, circuit breaker                                                |
| `@PreAuthorize` | Security check                                                        |
| `@Timed` | Metrics                                                               |
| Python decorators | Same idea, implemented by wrapping a function decorators are like aop |

`@Transactional` is an aspect, implemented with Spring AOP.

**Shared pitfalls:**

| Pitfall | Effect |
|---|---|
| Self-invocation (`this.method()`) | Bypasses the proxy, so the behavior does not run |
| `private` or `final` methods (CGLIB) | Cannot be proxied |
| Exception handling | `@Transactional` rolls back only on unchecked exceptions by default |

---

## 3. Who schedules the work (concurrency models)

**Idea:** a unit of work, a scheduler, and a limit on concurrency.

| Option | Unit of work | Scheduler | Best for |
|---|---|---|---|
| Thread | Platform thread | OS | Few, long-lived tasks |
| ExecutorService | Task on a pooled thread | Your pool | Bounded concurrency |
| ForkJoin / parallel streams | Split tasks | Work-stealing pool | CPU-bound work |
| CompletableFuture | Async pipeline stage | An executor | Composing async calls |
| Virtual thread (Java 21) | Cheap thread | JVM, on carrier threads | Many blocking I/O tasks |
| Reactor / WebFlux | Event callback | Event loop | Non-blocking I/O |
| Python threads | Thread (GIL applies) | OS | I/O-bound |
| Python processes | Process | OS | CPU-bound |
| Python asyncio | Coroutine | Event loop | Many I/O calls |
| Kafka consumer group | Partition | Group coordinator | Scaling across instances |

**Rule of thumb:** I/O-bound uses threads, virtual threads or async. CPU-bound uses processes (Python) or a sized pool (Java).

---

## 4. Columnar and analytics storage

**Idea:** store by column, so reads touch only the columns and data chunks you need.

| | pandas DataFrame | Parquet file | BigQuery table |
|---|---|---|---|
| What it is | In-memory data structure and compute library | On-disk file format | Managed warehouse (storage and query engine) |
| Where it lives | RAM of one machine | Files (local, GCS, S3) | Google-managed storage |
| Columnar | In memory, as NumPy blocks | On disk, compressed | Internally (Capacitor) |
| Scales to | What fits in memory | Large (partitioned files) | Petabytes |
| Who computes | Your Python process | Nobody (storage only) | BigQuery workers |
| Mutability | Mutable | Immutable files | DML supported, built for analytics |
| Cost model | RAM | Storage | Bytes scanned (on-demand) |

Other members of the family: Snowflake, Spark DataFrames, Polars, DuckDB. Row-oriented counterparts: PostgreSQL tables, CSV, Kafka messages.

**Shared benefits:** column pruning, better compression, vectorized aggregates, skipping data using min/max statistics.

**Rule of thumb:** Parquet stores data, pandas works on data that fits in memory, BigQuery processes data too big for one machine. Push filtering and aggregation into the warehouse and pull only the small result into pandas.

### How NumPy and pandas relate

| | NumPy | pandas |
|---|---|---|
| Core structure | `ndarray`: raw buffer + dtype + shape + strides | DataFrame: manager over NumPy-backed blocks |
| Dimensions | N-dimensional | 2D table with labels |
| Types | One dtype per array | Different dtype per column |
| Adds | Fast vector math | Labels, groupby, merge, missing values, I/O |

**Blocks:** pandas groups same-dtype columns into one 2D NumPy block. Built at once, 3 `int64` columns become 1 block. Added one by one, they can become 3 blocks until consolidated (for example by `copy()`). `df["col"]` is a view into its block.

**Memory behavior:** each column's values are contiguous, so column operations are fast and `apply(axis=1)` is slow. String columns with `object` dtype hold pointers to scattered Python objects.

### pandas merge and memory

| Question | Answer |
|---|---|
| Does `merge` create a new DataFrame? | Yes, generally new memory |
| Peak memory | About `left + right + temporary indexers + result` |
| When are inputs freed? | When no references remain (`del left, right` or reassignment) |
| Many-to-many keys | Rows multiply (1000 x 1000 with the same key gives 1,000,000 rows) |

Ways to reduce memory: select needed columns first, downcast dtypes, use `category`, filter early, `validate="one_to_one"`, drop inputs after the merge, or move the join to BigQuery or DuckDB.

---

## 5. Partitioning by key

**Idea:** split data by a key so work spreads out and irrelevant parts can be skipped.

| Technology | Partitioning unit |
|---|---|
| Kafka | Topic partitions |
| BigQuery | Partitioned and clustered tables |
| Parquet | `date=...` folders |
| Snowflake | Micro-partitions |
| Redis Cluster | Hash slots |
| PostgreSQL | Table partitions |
| Spark | Partitions |
| Pub/Sub | Ordering keys |

**Shared traps:** hot partitions from a skewed key, and ordering guaranteed only within a partition.

---

## 6. Caching layers

**Idea:** keep hot data closer, and handle eviction and invalidation.

| Layer | Example |
|---|---|
| CPU | L1/L2/L3 caches |
| ORM | Hibernate L1 (session) and L2 |
| Application | Spring Cache, Caffeine |
| Distributed | Redis, Memorystore |
| Database | PostgreSQL shared buffers |
| OS | Page cache (part of why Kafka is fast) |
| Warehouse | BigQuery result cache |

**Shared concerns:** TTL, eviction policy, invalidation, cache stampede, stale data.

---

## 7. Messaging semantics

**Idea:** delivery is usually at-least-once, so consumers must tolerate duplicates.

| Concern | Kafka | Pub/Sub |
|---|---|---|
| Progress tracking | Consumer offsets | Per-message acks |
| Ordering | Within a partition | With ordering keys |
| Failed messages | Retry and DLQ topics | Dead-letter topic, retry policy |
| Duplicates | Idempotent producer, transactions | At-least-once, make consumers idempotent |
| Scaling consumers | Consumer groups, limited by partitions | Subscriptions, scale subscribers |

Same family: RabbitMQ and SQS. Shared needs: idempotent consumers, retries, DLQ, lag monitoring.

---

## 8. Resilience patterns

**Idea:** protect a service from failing dependencies.

| Pattern | Purpose | Where you see it |
|---|---|---|
| Timeout | Do not wait forever | HTTP clients, JDBC, gRPC |
| Retry with backoff | Handle transient failures | Resilience4j, Kafka retry topics, Pub/Sub retry policy |
| Circuit breaker | Stop calling a failing dependency | Resilience4j, Istio |
| Bulkhead | Isolate resource pools | Separate thread pools, connection pools |
| Rate limiter | Protect capacity | API gateway, Resilience4j |
| Health probes | Restart or remove unhealthy instances | Kubernetes liveness and readiness |

---

## 9. Concurrency control and consistency

**Idea:** prevent lost updates when several writers collide.

| Mechanism | Where |
|---|---|
| ACID transactions and isolation levels | PostgreSQL, `@Transactional` |
| Optimistic locking | JPA `@Version`, HTTP ETag, Redis `WATCH` |
| Pessimistic locking | `SELECT ... FOR UPDATE`, distributed locks |
| Saga and outbox | Microservices |
| Snapshots and time travel | BigQuery, Snowflake |

---

## 10. Scheduling and orchestration

**Idea:** run jobs on a schedule or by dependency, safely.

| Tool | Level |
|---|---|
| cron | OS |
| Spring `@Scheduled`, Quartz | Application |
| Kubernetes CronJob | Cluster |
| Airflow / Cloud Composer | DAG with dependencies |
| Cloud Scheduler | Managed trigger |

**Shared concerns:** idempotency, retries, backfills, overlapping runs.

---

## 11. Index structures: avoid scanning everything

**Idea:** trade extra storage and write cost for faster lookup.

| Structure | Where |
|---|---|
| B-tree | PostgreSQL default index |
| GIN | PostgreSQL JSONB, arrays, full text |
| HNSW | Qdrant vector search |
| Min/max statistics | Parquet, BigQuery |
| Clustering | BigQuery |
| Sorted sets | Redis |

---

## 12. Observability

| Signal | Java and Spring | GCP |
|---|---|---|
| Logs | SLF4J + MDC | Cloud Logging |
| Metrics | Micrometer, Prometheus | Cloud Monitoring |
| Traces | OpenTelemetry | Cloud Trace |

Shared practice: correlation IDs across services.

---

## 13. Python vs Java memory mapping

This applies to CPython.

| Purpose | Java (JVM) | Python (CPython) |
|---|---|---|
| Where objects live | Heap: Young (Eden, Survivor) and Old | One private heap, GC tracks 3 generations |
| Small-object allocation | Bump-pointer in Eden | pymalloc: arenas -> pools -> blocks (up to 512 bytes) |
| Large allocations | Heap | System `malloc` (big lists, NumPy buffers) |
| Class and code metadata | Metaspace | Ordinary heap objects (classes, functions, code objects) |
| Static and global variables | Static fields in the `Class` object | Module `__dict__` entries |
| Method call data | Thread stack frames | Interpreter frames per call, plus the C stack |
| Primitives | Stack or inline in objects | None, every `int` is a heap object |
| Cached values | String pool, `Integer` cache (-128 to 127) | Small-int cache (-5 to 256), interned strings |
| Off-heap | Direct `ByteBuffer` | NumPy buffers, C extensions, `mmap` |
| Compiled code | JIT code cache | None in standard CPython (bytecode only) |
| Memory limit | `-Xmx` / `-Xms` | No heap flag, bounded by OS or container |

| | CPython | JVM |
|---|---|---|
| Reclamation | Reference count in each object, freed at 0 | Tracing GC from roots |
| Timing | Immediate, deterministic | When GC runs |
| Cycles | Extra cyclic GC needed | Handled naturally |
| Object movement | Objects never move | Objects are moved and compacted |

**Reference counting:** the count lives in the object header (`ob_refcnt`). The interpreter increments and decrements it automatically. At zero, the destructor runs immediately and cascades to referenced objects. `sys.getrefcount(x)` shows the count (it adds 1 for its own argument).

**Things that keep objects alive:** other variables, containers, closures, globals, Jupyter `Out[...]` history, stored tracebacks, and views that share a buffer (`v.base`).

**Inspection tools:**

| Task | Java | Python |
|---|---|---|
| Object size | JOL, heap dumps | `sys.getsizeof(obj)` (shallow) |
| Find leaks | VisualVM, MAT, `jmap` | `tracemalloc`, `objgraph`, `memory_profiler` |
| Heap view | `jcmd GC.heap_info` | `tracemalloc.take_snapshot()` |
| GC tuning | `-XX:+UseG1GC`, heap sizes | `gc.set_threshold()`, `gc.freeze()` |

---

## 14. Java memory areas

### Shared vs per thread

| Area | Scope | Holds |
|---|---|---|
| Heap | Shared | Objects, arrays, String pool, `Class` objects (with static fields) |
| Metaspace | Shared | Class metadata, method bytecode, runtime constant pool |
| Code cache | Shared | JIT-compiled machine code |
| Thread stack | Per thread | Frames: local variables, parameters, operand stack |
| PC register, native method stack | Per thread | Current instruction, JNI frames |
| Direct (off-heap) memory | Shared | `ByteBuffer.allocateDirect`, NIO, native libraries |

### Where each thing lives

| Thing | Stored in | Notes |
|---|---|---|
| Your code (bytecode) | Metaspace | Loaded by the class loader |
| JIT-compiled code | Code cache | Hot methods |
| Class metadata | Metaspace | Native memory, replaced PermGen in Java 8 |
| `Class` object (`Foo.class`) | Heap | Java-visible mirror of the metadata |
| Static variables | Heap, inside the `Class` object | Static objects are references to heap objects |
| Local primitives | Thread stack | Gone when the method returns |
| Local object references | Thread stack | The object itself is on the heap |
| Method parameters | Thread stack | Same rules as locals |
| Objects (`new User()`) | Heap | Eden first, promoted to Old if they survive |
| Instance fields | Heap, inside the object | Primitives inline, objects as references |
| Arrays | Heap | Even `int[]` |
| String literals, interned strings | Heap (String pool) | Heap since Java 7 |
| `ThreadLocal` values | Heap, referenced from the `Thread` object | Call `remove()` in thread pools |
| Direct buffers | Off-heap | Not counted in `-Xmx` |

### Annotated example

```java
class Order {
    static int count = 0;                              // Heap, inside the Order.class object
    static final List<Order> ALL = new ArrayList<>();  // reference in Class object, list on heap
    int qty;                                           // Heap, inside each Order object
    String name;                                       // reference inside Order, String on heap

    void process(int times) {      // 'times': stack frame
        Order o = new Order();     // 'o': stack, new Order(): heap
        int[] a = new int[3];      // 'a': stack, the array: heap
    }                              // frame popped, unreferenced objects become garbage
}                                  // bytecode and method table: Metaspace
```

### ThreadLocal

```
Thread object (heap)
  -> threadLocals: ThreadLocalMap (heap)
       -> entry: key = weak ref to the ThreadLocal, value = strong ref to your object
```

In thread pools, threads live long, so a value that is not removed stays reachable and leaks. Always call `threadLocal.remove()` in a `finally` block.

### Virtual threads (Java 21)

A platform thread has a fixed native stack. A virtual thread's stack frames are stored as heap objects while it is unmounted, which is why millions can exist.

### Which error means which area

| Error | Area that is full |
|---|---|
| `OutOfMemoryError: Java heap space` | Heap (`-Xmx`) |
| `OutOfMemoryError: Metaspace` | Metaspace (`-XX:MaxMetaspaceSize`) |
| `StackOverflowError` | A thread stack (deep recursion, `-Xss`) |
| `OutOfMemoryError: unable to create native thread` | OS or native memory for thread stacks |
| `OutOfMemoryError: Direct buffer memory` | Off-heap (`-XX:MaxDirectMemorySize`) |
| `OutOfMemoryError: GC overhead limit exceeded` | Heap nearly full, GC thrashing |

---

## Python concurrency quick reference

| Case | Choice | Why |
|---|---|---|
| Thousands of I/O calls (for example embedding API) | `asyncio` + `Semaphore` + batching | Cheap tasks, respects rate limits |
| I/O with blocking libraries | `ThreadPoolExecutor` | GIL is released during blocking I/O |
| CPU-bound (PDF parsing, chunking) | `ProcessPoolExecutor` | One GIL per process |
| Blocking call inside `async def` | `asyncio.to_thread(...)` | Otherwise it freezes the event loop |

**GIL:** a CPython mutex that lets one thread run bytecode at a time. It protects reference counts. It is released during blocking I/O and in many C extensions (NumPy, hashlib).

---

## Interview one-liners

- **DataFrame:** a manager over NumPy-backed blocks, usually grouped by dtype, so column operations are cache-friendly and vectorized while row access and `object` columns are slow.
- **merge:** returns a new DataFrame and generally allocates new memory, with a temporary spike. Trim columns, downcast, validate keys and drop inputs, or move the join to BigQuery.
- **Java vs CPython memory:** Java has stack, heap (young/old), metaspace and off-heap with compacting tracing GC. CPython has one private heap on pymalloc, stores everything as heap objects, uses reference counting plus a cyclic GC, and never moves objects.
- **`@Transactional`:** an AOP proxy that adds transaction handling. Self-invocation bypasses it.
