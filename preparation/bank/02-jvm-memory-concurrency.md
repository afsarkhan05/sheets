# 02 — JVM, Memory, Garbage Collection & Concurrency

## 1. JVM Architecture and Runtime

<details>
<summary><strong>Q1. Explain JVM architecture and its major components.</strong></summary>

### 1. Naive explanation

Java source code is compiled into bytecode. The JVM executes that bytecode.

The JVM provides an execution environment that allows Java applications to run on different operating systems without recompiling the application for each platform.

Think of the JVM as a runtime engine that loads classes, manages memory and executes instructions.
l
### 2. Interview-ready answer

The JVM consists of several major components:

1. Class Loader Subsystem
2. Runtime Data Areas
3. Execution Engine
4. Garbage Collector
5. Java Native Interface (JNI)
6. Native Method Libraries

The class loader loads class definitions. Runtime data areas provide memory for execution. The execution engine interprets or compiles bytecode into machine instructions. Garbage collection automatically reclaims unreachable heap objects.

### 3. Deep technical understanding

```text
             Java Source Code
                    |
                    v
                javac
                    |
                    v
               Bytecode
                 (.class)
                    |
                    v
             +-------------+
             | JVM         |
             |             |
             | Class       |
             | Loader      |
             |             |
             | Runtime     |
             | Data Areas  |
             |             |
             | Execution   |
             | Engine      |
             |             |
             | Garbage     |
             | Collector   |
             |             |
             | JNI         |
             +-------------+
                    |
                    v
             Operating System
```

**Class Loader Subsystem**

Loads class definitions into the JVM.

**Runtime Data Areas**

Provides memory for objects, method execution, class metadata and thread-specific execution state.

**Execution Engine**

Executes bytecode through interpretation and Just-In-Time compilation.

**Garbage Collector**

Reclaims heap memory occupied by objects that are no longer reachable.

**JNI**

Allows Java code to interact with native code written in languages such as C or C++.

### 4. Practical example

When a Spring Boot application starts:

1. The JVM starts.
2. Spring Boot classes and application classes are loaded.
3. Spring creates the application context and beans.
4. Objects are allocated in JVM-managed memory.
5. Request-processing code executes on application threads.
6. The garbage collector reclaims unreachable objects.

### Follow-up questions

**Q: Is JVM platform-independent?**

The Java bytecode is portable, but the JVM implementation is platform-specific.

**Q: What is the difference between JDK, JRE and JVM?**

- JVM: Executes bytecode.
- JRE: Conceptually provides the JVM and runtime libraries needed to run Java applications.
- JDK: Provides development tools such as the compiler and runtime components.

Modern JDK distributions package these components differently, and a separate JRE installation is not always provided.

**Q: Does the JVM only interpret bytecode?**

No. It can interpret bytecode and compile frequently executed code into native machine code using JIT compilation.

</details>

<details>
<summary><strong>Q2. Explain the Java class loading process.</strong></summary>

### 1. Naive explanation

Before Java can execute a class, the JVM must load its definition.

The class-loading process makes the class available to the JVM and prepares it for execution.

### 2. Interview-ready answer

Class loading consists of three major phases:

1. Loading
2. Linking
3. Initialization

Linking itself contains:

- Verification
- Preparation
- Resolution

### 3. Deep technical understanding

```text
             Loading
                |
                v
             Linking
                |
       +--------+--------+
       |        |        |
       v        v        v
  Verification Preparation Resolution
                |
                v
          Initialization
```

**Loading**

The JVM finds the binary representation of a class and creates its runtime representation.

**Verification**

Checks that the class file is structurally and semantically valid and satisfies JVM verification constraints.

**Preparation**

Allocates storage for static fields and initializes them to default values. Certain static constant variables receive their constant values during this phase.

**Resolution**

Converts symbolic references into direct references as required by the JVM.

**Initialization**

Executes class initialization logic, including static field initializers and static initializer blocks.

### 4. Practical example

```java
public class DatabaseConfig {

    static String url = "jdbc:postgresql://localhost/db";

    static {
        System.out.println("Class initialized");
    }
}
```

The static initialization runs when the class is initialized, not simply every time an instance is created.

### Follow-up questions

**Q: Does loading mean initialization has happened?**

No. Loading, linking and initialization are distinct phases.

**Q: When does static initialization happen?**

Typically on the first active use of the class, subject to JVM initialization rules.

**Q: Can class initialization fail?**

Yes. An exception during initialization can cause ExceptionInInitializerError. Later attempts to use a class that failed initialization can result in NoClassDefFoundError.

</details>

<details>
<summary><strong>Q3. Explain Java class loaders and parent delegation.</strong></summary>

### 1. Naive explanation

Class loaders load Java classes.

Java uses a hierarchy of class loaders so that standard platform classes are loaded by trusted parent loaders before application-specific loaders are considered.

### 2. Interview-ready answer

The standard class loader hierarchy includes:

- Bootstrap Class Loader
- Platform Class Loader
- Application Class Loader

Java uses parent delegation: a class loader normally asks its parent to load a class before attempting to load it itself.

This helps avoid duplicate loading of core Java classes and improves consistency and security.

### 3. Deep technical understanding

```text
       Bootstrap Class Loader
                  |
                  v
        Platform Class Loader
                  |
                  v
       Application Class Loader
                  |
                  v
       Custom Class Loaders
```

**Bootstrap Class Loader**

Loads fundamental Java runtime classes.

**Platform Class Loader**

Loads platform classes and modules.

**Application Class Loader**

Loads application classes from the configured class path or module path.

Custom class loaders can be used for plugin systems, application servers and dynamic class loading.

### 4. Practical example

```java
ClassLoader loader =
        MyService.class.getClassLoader();

System.out.println(loader);
System.out.println(
        String.class.getClassLoader()
);
```

`String.class.getClassLoader()` normally returns null because String is loaded by the bootstrap loader, which is represented as null through this API.

### Follow-up questions

**Q: Why is parent delegation useful?**

It prevents application classes from accidentally replacing core platform classes under normal delegation rules.

**Q: Can we override parent delegation?**

Yes. A custom class loader can implement a different delegation strategy, but doing so requires careful class identity and security considerations.

**Q: Can two class loaders load the same class name?**

Yes. Class identity depends on both the binary class name and the defining class loader.

</details>

<details>
<summary><strong>Q4. Explain JVM runtime memory areas.</strong></summary>

### 1. Naive explanation

The JVM divides memory into different areas for different purposes.

Some areas are shared between threads, while others belong to individual threads.

### 2. Interview-ready answer

The JVM runtime data areas include:

**Shared areas**
- Heap
- Method Area, whose runtime implementation commonly uses Metaspace for class metadata

**Per-thread areas**
- Java Virtual Machine Stack
- Program Counter Register
- Native Method Stack

### 3. Deep technical understanding

```text
                 JVM PROCESS
                      |
        +-------------+-------------+
        |                           |
        v                           v
   Shared Memory               Per-thread Memory
        |                           |
   +----+-----+              +------+------+
   |          |              |      |      |
   v          v              v      v      v
  Heap    Metaspace         Stack   PC   Native
                                   Reg   Stack
```

**Heap**

Stores objects and arrays. It is shared by application threads and managed by garbage collection.

**Metaspace**

Stores class metadata in native memory in modern HotSpot JVMs.

**Java Stack**

Each thread has its own stack, containing frames for method invocations. Frames hold local variables, operand stacks and other execution information.

**PC Register**

Each thread has its own program counter representing the current JVM instruction position, subject to JVM specification details.

**Native Method Stack**

Supports execution of native methods.

### Follow-up questions

**Q: Are local variables always stored on the stack?**

The conceptual model associates method-local variables with stack frames, but JIT optimizations may eliminate or transform allocations and storage.

**Q: Are objects always stored on the heap?**

The Java memory model describes objects in terms of their behavior, not a mandatory physical allocation location. JVM optimizations such as escape analysis can eliminate allocations or scalar-replace objects.

**Q: Is Metaspace part of the Java heap?**

No. HotSpot Metaspace uses native memory.

</details>

<details>
<summary><strong>Q5. What is the difference between Stack and Heap memory?</strong></summary>

### 1. Naive explanation

Stack memory manages method execution for individual threads.

Heap memory stores objects that can be shared between threads.

### 2. Interview-ready answer

Each thread has its own JVM stack. The heap is shared across application threads.

Stack frames are created for method calls and removed when those calls return.

Objects are generally allocated on the heap and reclaimed through garbage collection when they become unreachable.

### 3. Deep technical understanding

```java
public void process() {
    int count = 10;

    Customer customer = new Customer();
}
```

Conceptually:

```text
Thread Stack                    Heap
-------------                  -------------
process() frame
  count = 10
  customer -------------------> Customer object
```

The local variable `customer` is a reference. The object it references is conceptually in the heap.

The actual physical allocation can be optimized by the JIT compiler.

### 4. Practical implications

Stack memory issues:

- Deep recursion.
- Very large stack frames.
- Excessive nested method calls.

Heap memory issues:

- Large object graphs.
- Unbounded caches.
- Memory leaks.
- Excessive object creation.
- Large collections retained by long-lived objects.

### Follow-up questions

**Q: Which memory is shared?**

Heap and class metadata are shared; each thread has its own Java stack and PC register.

**Q: Can stack memory cause OutOfMemoryError?**

Yes. A thread may be unable to create or expand its stack.

**Q: Does garbage collection clean the Java stack?**

Stack frames are removed as methods return. Garbage collection primarily manages heap objects and associated references.

</details>

<details>
<summary><strong>Q6. What is the difference between StackOverflowError and OutOfMemoryError?</strong></summary>

### 1. Naive explanation

StackOverflowError happens when a thread runs out of stack space.

OutOfMemoryError happens when the JVM or an allocation subsystem cannot provide required memory.

### 2. Interview-ready answer

StackOverflowError is commonly caused by excessive recursion or deep call chains.

OutOfMemoryError has several possible causes, including heap exhaustion, Metaspace exhaustion, direct-buffer memory exhaustion or native memory pressure.

### 3. Deep technical understanding

StackOverflow example:

```java
public void recursiveCall() {
    recursiveCall();
}
```

Heap exhaustion example:

```java
List<byte[]> data = new ArrayList<>();

while (true) {
    data.add(new byte[1024 * 1024]);
}
```

The exact error depends on which memory resource is exhausted.

Examples include:

- Java heap space.
- GC overhead limit exceeded.
- Metaspace.
- Direct buffer memory.
- Unable to create native thread.

### Follow-up questions

**Q: How do you diagnose StackOverflowError?**

Inspect the stack trace for repeated method calls. Investigate recursion termination conditions and unexpectedly deep call chains.

**Q: How do you diagnose heap exhaustion?**

Inspect heap usage, GC logs, heap dumps and retained object graphs.

**Q: Can too many threads cause OutOfMemoryError?**

Yes. Native memory and operating-system thread limits can be exhausted.

</details>

## 2. Garbage Collection

<details>
<summary><strong>Q7. Explain Java Garbage Collection.</strong></summary>

### 1. Naive explanation

Java automatically identifies objects that the application can no longer reach and reclaims their memory.

This process is called garbage collection.

### 2. Interview-ready answer

Garbage collection is JVM-managed memory reclamation.

The JVM determines object reachability from GC roots and reclaims objects that are no longer reachable.

GC reduces manual memory-management errors, but it does not prevent memory leaks caused by retaining unnecessary references.

### 3. Deep technical understanding

Common GC roots include:

- References in active thread stacks.
- Static references.
- References from JNI handles.
- Certain JVM internal references.

An object is considered reachable if it can be reached through the object graph from a GC root under the collector's reachability rules.

```text
          GC Root
             |
             v
         Object A
          /    \
         v      v
     Object B  Object C

         Object D
         (unreachable)
```

Object D may be reclaimed because it is not reachable from the roots.

### Follow-up questions

**Q: Does an object become garbage immediately when its reference is set to null?**

Not necessarily. It becomes eligible for collection only if no other reachable references remain.

**Q: Can we force garbage collection?**

System.gc() requests garbage collection but does not guarantee that collection will occur immediately.

**Q: Does garbage collection prevent memory leaks?**

No. Unnecessary references can keep objects reachable indefinitely.

</details>

<details>
<summary><strong>Q8. Explain Young Generation and Old Generation.</strong></summary>

### 1. Naive explanation

Most objects are short-lived.

The JVM's generational GC designs take advantage of this by separating objects based on their lifetime and collection behavior.

### 2. Interview-ready answer

Traditional generational heap designs commonly divide the heap into:

- Young Generation
- Old Generation

The Young Generation contains newly allocated objects and often has Eden and Survivor regions.

Objects that survive enough collection cycles may be promoted to the Old Generation.

The exact layout and behavior depend on the selected garbage collector.

### 3. Deep technical understanding

```text
             Heap
               |
       +-------+-------+
       |               |
       v               v
  Young Generation  Old Generation
       |
   +---+---+
   |       |
 Eden   Survivor
         S0 / S1
```

Typical lifecycle:

1. New objects are allocated in Eden or an allocation region.
2. A young collection identifies live objects.
3. Live objects are copied or retained in survivor regions.
4. Objects surviving enough cycles may be promoted.
5. Old-generation collections reclaim unreachable older objects.

### Follow-up questions

**Q: What is object promotion?**

Moving or reclassifying surviving objects into the old generation.

**Q: Why are young collections often cheaper?**

They often process a smaller region containing many short-lived objects.

**Q: Are all garbage collectors required to use these exact regions?**

No. The Java specification does not mandate a particular heap layout.

</details>

<details>
<summary><strong>Q9. Explain Minor GC, Major GC and Full GC.</strong></summary>

### 1. Naive explanation

These terms describe different scopes of garbage collection.

They are often used in JVM discussions, but their exact meaning can depend on the collector and JVM implementation.

### 2. Interview-ready answer

Traditionally:

- Minor GC refers to collection of the young generation.
- Major GC often refers to old-generation collection.
- Full GC generally involves broader heap collection and may include class metadata-related work depending on the implementation.

The terminology is not fully standardized across all garbage collectors.

### 3. Deep technical understanding

Do not assume every GC cycle has the same behavior.

For example:

- G1 uses regions and may perform young, mixed and concurrent cycles.
- ZGC uses a different concurrent collection approach.
- Parallel GC has different pause and throughput characteristics.

When diagnosing production behavior, interpret the actual GC log events rather than relying only on labels such as Minor or Major.

### Follow-up questions

**Q: Is Full GC always bad?**

Not necessarily, but frequent full collections or long pauses can indicate memory pressure or unsuitable configuration.

**Q: Does a young collection stop all application threads?**

Common HotSpot collectors may perform stop-the-world young collection phases, but exact behavior depends on the collector.

**Q: What is a mixed collection in G1?**

It collects young regions and selected old regions during the mixed collection phase.

</details>

<details>
<summary><strong>Q10. Explain G1 Garbage Collector.</strong></summary>

### 1. Naive explanation

G1 divides the heap into many smaller regions rather than relying on one fixed contiguous young and old layout.

It attempts to meet pause-time goals while reclaiming regions with substantial garbage.

### 2. Interview-ready answer

G1, or Garbage-First Garbage Collector, is a generational, region-based collector in modern HotSpot JVMs.

It prioritizes regions with high reclaimable space and tries to balance throughput and pause-time targets.

It is commonly used as a general-purpose collector for server applications.

### 3. Deep technical understanding

G1 divides the heap into regions that can serve different roles:

- Eden
- Survivor
- Old
- Humongous

It performs young collections and concurrent marking cycles, followed by mixed collections that reclaim selected old regions.

Humongous objects are objects larger than half a G1 region.

### 4. Practical configuration

```bash
java \
  -XX:+UseG1GC \
  -Xms2g \
  -Xmx2g \
  -XX:MaxGCPauseMillis=200 \
  -jar application.jar
```

`MaxGCPauseMillis` is a target, not a guarantee.

### Follow-up questions

**Q: Is G1 a real-time garbage collector?**

No. It provides pause-time goals, not hard real-time guarantees.

**Q: What is a humongous object?**

An object larger than half a G1 region, which receives special allocation treatment.

**Q: When would you evaluate ZGC?**

When low-latency requirements and large heaps justify evaluating a low-pause collector, while considering throughput, CPU and operational trade-offs.

</details>

<details>
<summary><strong>Q11. What is a memory leak in Java?</strong></summary>

### 1. Naive explanation

A memory leak occurs when an application keeps references to objects it no longer needs.

Because those objects remain reachable, the garbage collector cannot reclaim them.

### 2. Interview-ready answer

Java memory leaks are generally caused by unnecessary object retention rather than failure to manually free memory.

Common causes include:

- Static collections that grow indefinitely.
- Unbounded caches.
- Unremoved listeners.
- Incorrect ThreadLocal usage.
- Retained sessions or request objects.
- Class-loader retention.

### 3. Deep technical understanding

Example:

```java
public class EventRegistry {

    private static final List<Object> events =
            new ArrayList<>();

    public static void register(Object event) {
        events.add(event);
    }
}
```

If events are never removed, the static collection retains them for the application's lifetime.

### 4. Production diagnosis

Look for:

- Increasing post-GC heap usage.
- Growing retained object counts.
- Large collections.
- Unexpected object references.
- GC activity increasing without meaningful memory reclamation.

Tools:

- Heap dumps.
- Eclipse MAT.
- JFR.
- `jcmd`.
- GC logs.

### Follow-up questions

**Q: Can a Java application have a memory leak even with garbage collection?**

Yes. Garbage collection only reclaims unreachable objects.

**Q: What is a retained heap?**

The amount of memory that would become reclaimable if a particular object or object group became unreachable.

**Q: How do you fix a static collection leak?**

Introduce appropriate lifecycle management, eviction, bounded capacity or explicit removal.

</details>

<details>
<summary><strong>Q12. How do you troubleshoot high memory usage in a Java production application?</strong></summary>

### 1. Naive explanation

First identify whether the problem is heap memory, native memory, thread stacks or another memory resource.

Then inspect the data to identify what is consuming memory.

### 2. Interview-ready answer

My troubleshooting approach is:

1. Check container and process memory.
2. Inspect heap usage and GC behavior.
3. Identify whether memory is increasing after garbage collection.
4. Capture a heap dump if appropriate.
5. Analyze dominator trees and retained heap.
6. Inspect native memory and thread counts if heap usage does not explain the problem.
7. Identify the retaining references and fix the underlying cause.

### 3. Deep technical understanding

Useful commands:

```bash
jcmd <pid> GC.heap_info

jcmd <pid> GC.heap_dump /tmp/heap.hprof

jcmd <pid> Thread.print

jcmd <pid> JFR.start
```

Additional investigation:

- GC logs.
- JFR allocation profiles.
- Thread dumps.
- Native Memory Tracking when enabled.
- Container memory limits.
- Direct buffer usage.
- Number of live threads.
- Class-loader and Metaspace growth.

### 4. Production scenario

A Spring Boot application gradually increases from 1 GB to 3 GB of memory.

Possible causes:

- An unbounded in-memory cache.
- Request objects retained by a singleton bean.
- ThreadLocal values not removed.
- Excessive buffering of Kafka messages.
- Large database result sets.
- Direct-buffer usage.

Do not automatically increase `-Xmx` before understanding the memory growth.

### Follow-up questions

**Q: What is the difference between heap memory and process RSS?**

Heap is the JVM-managed Java object area. RSS measures resident physical memory used by the process and includes more than the Java heap.

**Q: Why might container memory exceed Xmx?**

Metaspace, thread stacks, code cache, direct buffers, native libraries and other native allocations consume memory outside the Java heap.

**Q: What is a dominator tree?**

A heap-analysis structure that helps identify objects retaining large amounts of memory.

</details>

## 3. Threads and Concurrency

<details>
<summary><strong>Q13. Explain the difference between process and thread.</strong></summary>

### 1. Naive explanation

A process is a running application.

A thread is an execution path inside a process.

One process can contain multiple threads.

### 2. Interview-ready answer

A process has its own operating-system resources and address space.

Threads within a process share the process's memory and resources but have individual execution stacks and scheduling state.

### 3. Deep technical understanding

In a Spring Boot application:

- The JVM process hosts the application.
- Multiple request threads process HTTP requests.
- Threads share application objects and heap memory.
- Each thread maintains its own stack.

### Follow-up questions

**Q: Can threads communicate directly?**

Yes, through shared memory and synchronization mechanisms.

**Q: Why is thread synchronization needed?**

To coordinate access to shared mutable state and establish visibility and ordering.

</details>

<details>
<summary><strong>Q14. Explain the Java thread lifecycle.</strong></summary>

### 1. Naive explanation

A Java thread moves through different states as it is created, scheduled, waits and completes.

### 2. Interview-ready answer

The Java Thread.State enum includes:

- NEW
- RUNNABLE
- BLOCKED
- WAITING
- TIMED_WAITING
- TERMINATED

### 3. Deep technical understanding

```text
           NEW
            |
          start()
            |
            v
         RUNNABLE
        /   |    \
       v    v     v
   BLOCKED WAITING TIMED_WAITING
       \     |      /
        \    |     /
          RUNNABLE
              |
           Complete
              |
              v
          TERMINATED
```

Important distinctions:

- BLOCKED: waiting to acquire a monitor lock.
- WAITING: waiting indefinitely for another action.
- TIMED_WAITING: waiting for a specified time.
- RUNNABLE: eligible to run or running; the JVM state does not distinguish these two OS scheduling conditions.

### Follow-up questions

**Q: Does calling run() start a new thread?**

No. Calling start() requests a new thread of execution. Calling run() directly executes it like an ordinary method.

**Q: Can a terminated thread be restarted?**

No. A Thread instance can be started only once.

</details>

<details>
<summary><strong>Q15. What is the difference between wait(), notify() and sleep()?</strong></summary>

### 1. Naive explanation

sleep() pauses the current thread for a period.

wait() makes a thread wait for another thread to signal it through the same monitor.

notify() wakes one thread waiting on that monitor.

### 2. Interview-ready answer

wait(), notify() and notifyAll() are methods of Object and must be called while holding the object's monitor.

wait() releases that monitor while waiting.

Thread.sleep() pauses the current thread but does not release locks it already holds.

### 3. Deep technical understanding

```java
synchronized (lock) {
    while (!condition) {
        lock.wait();
    }

    process();
}
```

The condition should be checked in a loop because of spurious wakeups and because another thread may change the condition before the awakened thread reacquires the lock.

### Follow-up questions

**Q: Does sleep() release a synchronized lock?**

No.

**Q: Why use a while loop around wait()?**

To re-check the condition after waking.

**Q: Difference between notify() and notifyAll()?**

notify() wakes one waiting thread; notifyAll() wakes all threads waiting on that monitor.

</details>

<details>
<summary><strong>Q16. What is deadlock? How do you prevent and diagnose it?</strong></summary>

### 1. Naive explanation

Deadlock happens when two or more threads wait forever for resources held by one another.

### 2. Interview-ready answer

Deadlock commonly requires four conditions:

1. Mutual exclusion.
2. Hold and wait.
3. No preemption.
4. Circular wait.

A common prevention strategy is to acquire locks in a consistent global order.

### 3. Deep technical understanding

Example:

```text
Thread 1:
  Holds Lock A
  Waits for Lock B

Thread 2:
  Holds Lock B
  Waits for Lock A
```

Neither can proceed.

### 4. Prevention

- Use consistent lock ordering.
- Minimize synchronized sections.
- Avoid nested locks where possible.
- Use timed tryLock() where appropriate.
- Avoid holding locks during network calls or database operations.

### 5. Production diagnosis

```bash
jcmd <pid> Thread.print
```

or:

```bash
jstack <pid>
```

Inspect:

- BLOCKED threads.
- Lock ownership.
- Deadlock reports.
- Repeating stack traces.
- Application request timeouts.

### Follow-up questions

**Q: Difference between deadlock and starvation?**

Deadlock is circular waiting that prevents progress. Starvation occurs when a thread repeatedly fails to obtain resources or CPU time.

**Q: Can a database cause deadlocks?**

Yes. Transactions can acquire row or table locks in conflicting orders.

**Q: How would you fix a money-transfer deadlock?**

Acquire account locks in a consistent order, such as ascending account ID, and keep transactions short.

</details>

<details>
<summary><strong>Q17. What is race condition? How do you prevent it?</strong></summary>

### 1. Naive explanation

A race condition occurs when the result depends on the unpredictable timing of concurrent operations.

### 2. Interview-ready answer

A race condition occurs when multiple threads access shared state and the correctness of the result depends on execution order.

Use synchronization, atomic variables, locks, immutable state or thread-safe data structures to prevent it.

### 3. Deep technical understanding

Unsafe example:

```java
count++;
```

This is a read-modify-write operation.

Two threads can read the same value and overwrite each other's updates.

Safer alternative:

```java
AtomicInteger count = new AtomicInteger();

count.incrementAndGet();
```

### Follow-up questions

**Q: Is volatile sufficient to fix count++?**

No. volatile does not make the increment atomic.

**Q: Is synchronized always the solution?**

No. Choose the simplest correct mechanism for the required consistency and workload.

</details>

<details>
<summary><strong>Q18. Explain ThreadLocal and its production risks.</strong></summary>

### 1. Naive explanation

ThreadLocal provides a separate value for each thread.

It is useful when each thread needs its own context.

### 2. Interview-ready answer

ThreadLocal associates a value with the current thread rather than sharing one value across all threads.

It can be used for request context, correlation IDs or legacy APIs that rely on thread-associated state.

In thread pools, thread reuse makes cleanup important. Values can remain associated with a worker thread after a request completes.

### 3. Deep technical understanding

```java
private static final ThreadLocal<String> REQUEST_ID =
        new ThreadLocal<>();

public void process(String requestId) {
    try {
        REQUEST_ID.set(requestId);
        handleRequest();
    } finally {
        REQUEST_ID.remove();
    }
}
```

The finally block prevents stale request data from remaining attached to a pooled worker thread.

ThreadLocal does not automatically propagate values to arbitrary asynchronous tasks or virtual threads.

### Follow-up questions

**Q: Why can ThreadLocal cause memory leaks?**

Long-lived worker threads may retain values through their ThreadLocal maps.

**Q: Does ThreadLocal work automatically with CompletableFuture?**

No. Context propagation must be designed explicitly or provided by suitable frameworks.

**Q: Is ThreadLocal useful with virtual threads?**

It can work, but creating very large numbers of virtual threads with large ThreadLocal values can increase memory usage. Scoped values are a useful alternative for suitable immutable context propagation patterns in newer Java versions.

</details>

<details>
<summary><strong>Q19. Explain synchronized collections versus concurrent collections.</strong></summary>

### 1. Naive explanation

Both are designed to support concurrent access, but they use different coordination strategies.

### 2. Interview-ready answer

Collections such as Collections.synchronizedMap() synchronize access through a wrapper lock.

ConcurrentHashMap is designed for finer-grained concurrent operations and usually offers better concurrency under parallel workloads.

### 3. Deep technical understanding

Synchronized wrapper:

```java
Map<String, Integer> map =
        Collections.synchronizedMap(new HashMap<>());
```

When iterating, external synchronization is required:

```java
synchronized (map) {
    for (var entry : map.entrySet()) {
        System.out.println(entry);
    }
}
```

Concurrent alternative:

```java
Map<String, Integer> map =
        new ConcurrentHashMap<>();
```

ConcurrentHashMap supports weakly consistent iteration and atomic per-key operations such as compute() and merge().

### Follow-up questions

**Q: Is Collections.synchronizedMap() thread-safe?**

Individual wrapper operations are synchronized, but compound operations and iteration require additional coordination.

**Q: Is ConcurrentHashMap suitable for all concurrent workflows?**

No. If multiple keys must change atomically as one transaction, additional synchronization or a different data model is required.

</details>

<details>
<summary><strong>Q20. Explain platform threads versus virtual threads.</strong></summary>

### 1. Naive explanation

Platform threads are conventional Java threads associated with operating-system threads.

Virtual threads are lightweight JVM-managed threads.

### 2. Interview-ready answer

Java 21 finalized virtual threads.

They are useful for applications with many concurrent tasks that spend significant time waiting on I/O.

They simplify the thread-per-request programming model but do not increase the CPU capacity of the machine or the capacity of downstream systems.

### 3. Deep technical understanding

| Aspect | Platform Thread | Virtual Thread |
|---|---|---|
| Scheduling | OS scheduling | JVM scheduling |
| Resource cost | Relatively high | Relatively low |
| Large thread counts | More expensive | More practical |
| CPU-intensive work | Suitable | No inherent speed advantage |
| Blocking I/O | Can occupy OS thread | Often releases carrier while blocked |
| Database connections | Limited by pool | Still limited by pool |

Example:

```java
try (var executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 10_000; i++) {
        executor.submit(() -> {
            callExternalService();
            return null;
        });
    }
}
```

This example demonstrates task creation, not a recommendation to submit unlimited production work without admission control.

### Follow-up questions

**Q: Can virtual threads improve throughput?**

They can improve scalability for workloads constrained by thread-per-task overhead, particularly blocking I/O workloads.

**Q: Do virtual threads eliminate connection pools?**

No. Database connections remain limited resources and must still be managed.

**Q: Should virtual threads be pooled?**

Generally, virtual threads are cheap enough to create per task. Pooling them is not normally recommended.

</details>

# 4. Production Troubleshooting Scenarios

<details>
<summary><strong>Scenario 1. ThreadPoolExecutor has corePoolSize = 10, maximumPoolSize = 50 and an unbounded queue. Traffic increases 10 times. What happens?</strong></summary>

### Answer

The pool generally creates workers up to the core size and then queues subsequent tasks.

Because the queue is unbounded, it normally never becomes full. Therefore, the pool may never grow toward 50 workers.

As incoming work exceeds processing capacity:

- Queue depth grows.
- Request latency increases.
- Memory consumption grows.
- Requests may time out.
- The application can eventually experience resource exhaustion.

### Better design

Use a bounded queue, explicit rejection behavior, appropriate pool sizing and admission control.

Follow-up: Why can CallerRunsPolicy provide backpressure?

Because the submitting thread executes the rejected task, slowing further task submission. This must be evaluated carefully because it can block request-processing threads.

</details>

<details>
<summary><strong>Scenario 2. Two account-transfer threads cause a deadlock. How do you diagnose and fix it?</strong></summary>

### Answer

Thread 1 locks Account A and then waits for Account B.

Thread 2 locks Account B and then waits for Account A.

Capture a thread dump and inspect monitor ownership.

Fix by enforcing consistent lock ordering:

```java
Account first = a.id() < b.id() ? a : b;
Account second = first == a ? b : a;

synchronized (first) {
    synchronized (second) {
        transfer(a, b, amount);
    }
}
```

For a database transfer, use transactional row locking with consistent ordering and proper transaction boundaries.

</details>

<details>
<summary><strong>Scenario 3. CompletableFuture.supplyAsync() is used without an explicit executor. What are the risks?</strong></summary>

### Answer

Many asynchronous CompletableFuture methods use ForkJoinPool.commonPool() by default.

Risks include:

- Blocking I/O occupying common-pool workers.
- Contention with unrelated tasks.
- Poor isolation between workloads.
- Unpredictable latency under load.

For blocking calls, consider a dedicated bounded executor or virtual threads, with limits around downstream resources.

</details>

<details>
<summary><strong>Scenario 4. A shared static SimpleDateFormat produces incorrect dates under load. Why?</strong></summary>

### Answer

SimpleDateFormat is mutable and not thread-safe.

Multiple threads sharing the same instance can corrupt its internal parsing or formatting state.

Better alternatives:

```java
private static final DateTimeFormatter FORMATTER =
        DateTimeFormatter.ISO_LOCAL_DATE;
```

DateTimeFormatter is immutable and thread-safe.

</details>

<details>
<summary><strong>Scenario 5. Spring @Transactional catches and logs an exception, but partial writes are committed. Why?</strong></summary>

### Answer

Spring's default rollback behavior is triggered by unchecked exceptions and Error, not checked exceptions.

If an exception is caught and swallowed inside the transactional method, the transaction interceptor may see a normal method return and commit.

Example:

```java
@Transactional
public void process() {
    repository.save(first);

    try {
        repository.save(second);
        callExternalService();
    } catch (Exception ex) {
        log.error("Processing failed", ex);
    }
}
```

Possible fixes:

- Rethrow an appropriate exception.
- Configure `rollbackFor`.
- Mark the transaction rollback-only when appropriate.
- Avoid swallowing failures that should abort the transaction.

Also understand proxy boundaries and transaction propagation.

</details>

<details>
<summary><strong>Scenario 6. A checked exception occurs inside @Transactional. Will Spring roll back?</strong></summary>

### Answer

By default, Spring rolls back for RuntimeException and Error, not checked exceptions.

Use:

```java
@Transactional(rollbackFor = Exception.class)
```

when checked exceptions should trigger rollback.

Recent Spring versions also offer global rollback configuration options. Verify the behavior against the application's actual Spring version and transaction configuration.

</details>

<details>
<summary><strong>Scenario 7. Why is an @Value field null inside a constructor?</strong></summary>

### Answer

Field injection occurs after object construction.

Therefore, the constructor runs before field injection has completed.

Prefer constructor injection:

```java
@Service
public class PaymentService {

    private final String currency;

    public PaymentService(
            @Value("${payment.currency}") String currency) {
        this.currency = currency;
    }
}
```

For multiple configuration values, use `@ConfigurationProperties`.

</details>

<details>
<summary><strong>Scenario 8. A Spring Boot upgrade causes a circular dependency that previously worked. How do you address it?</strong></summary>

### Answer

Identify the dependency cycle.

For example:

```text
OrderService -> PaymentService
PaymentService -> NotificationService
NotificationService -> OrderService
```

Do not rely on circular-reference workarounds as the default solution.

Redesign responsibilities:

- Extract shared functionality into a separate service.
- Use domain events.
- Introduce an application service or orchestrator.
- Invert dependencies through interfaces where appropriate.

The goal is a clearer dependency graph.

</details>

<details>
<summary><strong>Scenario 9. Kubernetes pods increase from 5 to 20 and PostgreSQL connections become exhausted.</strong></summary>

### Answer

Suppose each pod has a connection pool maximum of 30.

Before scaling:

5 × 30 = 150 possible connections.

After scaling:

20 × 30 = 600 possible connections.

If PostgreSQL supports fewer connections than the total demand, connection exhaustion occurs.

Solution:

- Calculate total connection budgets across all pods.
- Reduce per-pod pool sizes.
- Use connection pooling infrastructure such as PgBouncer where appropriate.
- Set connection acquisition timeouts.
- Monitor active, idle and pending connections.
- Avoid unnecessary connection retention.

Remember that autoscaling application pods without database capacity planning can make the incident worse.

</details>

<details>
<summary><strong>Scenario 10. Spring Boot startup takes 90 seconds and Kubernetes repeatedly restarts the application.</strong></summary>

### Answer

First determine whether the application is actually failing or simply taking longer to initialize.

Investigate:

- Bean initialization.
- Database connection attempts.
- External service calls during startup.
- Classpath scanning.
- Hibernate schema validation.
- Expensive configuration loading.
- JVM warm-up and resource constraints.

Configure Kubernetes probes appropriately:

- Startup probe: allows time for application initialization.
- Readiness probe: controls whether the pod receives traffic.
- Liveness probe: detects an application that is unable to recover.

Do not use liveness probes to repeatedly kill a healthy application merely because startup is slow.

</details>

# 5. Additional Follow-up Topics to Master

These questions connect JVM knowledge with real production engineering.

1. What is JIT compilation?
2. What is escape analysis?
3. What is object allocation and TLAB?
4. What is stop-the-world GC?
5. What is G1 mixed collection?
6. How does ZGC differ from G1?
7. What is the difference between heap and native memory?
8. What is direct-buffer memory?
9. How does ThreadLocal work internally?
10. What is false sharing?
11. What are CPU-bound and I/O-bound workloads?
12. How do you size a thread pool?
13. How do you identify thread starvation?
14. How do you investigate high CPU in a Java application?
15. How do you analyze a heap dump?
16. How do you use Java Flight Recorder?
17. What is structured concurrency?
18. What are scoped values?
19. How do virtual threads interact with synchronized blocks?
20. How do you design safe concurrency in a Spring Boot microservice?

# 6. Interview Revision Checklist

- [ ] Q1 JVM architecture
- [ ] Q2 Class loading process
- [ ] Q3 Class loaders and parent delegation
- [ ] Q4 JVM runtime memory areas
- [ ] Q5 Stack vs Heap
- [ ] Q6 StackOverflowError vs OutOfMemoryError
- [ ] Q7 Garbage Collection
- [ ] Q8 Young vs Old Generation
- [ ] Q9 Minor, Major and Full GC
- [ ] Q10 G1 Garbage Collector
- [ ] Q11 Java memory leaks
- [ ] Q12 Production memory troubleshooting
- [ ] Q13 Process vs Thread
- [ ] Q14 Thread lifecycle
- [ ] Q15 wait(), notify() and sleep()
- [ ] Q16 Deadlock
- [ ] Q17 Race conditions
- [ ] Q18 ThreadLocal
- [ ] Q19 Synchronized vs concurrent collections
- [ ] Q20 Platform vs Virtual Threads
- [ ] Scenario 1 ThreadPoolExecutor queue growth
- [ ] Scenario 2 Account-transfer deadlock
- [ ] Scenario 3 CompletableFuture executor
- [ ] Scenario 4 SimpleDateFormat thread safety
- [ ] Scenario 5 Transaction rollback after caught exception
- [ ] Scenario 6 Checked-exception rollback
- [ ] Scenario 7 Constructor injection
- [ ] Scenario 8 Circular dependencies
- [ ] Scenario 9 PostgreSQL connection exhaustion
- [ ] Scenario 10 Kubernetes startup and probes

---

## 7. Important interview takeaway

A senior Java engineer should not merely say:

"Java has garbage collection and manages memory automatically."

A stronger answer is:

"Java provides automatic memory management, but production applications can still experience memory leaks through unintended object retention. I would investigate post-GC heap trends, object allocation, retained heap, GC pauses, thread counts and native memory. I would use GC logs, JFR, heap dumps and thread dumps to identify the actual resource bottleneck before changing JVM settings."

That distinction demonstrates practical JVM understanding rather than textbook memorization.
