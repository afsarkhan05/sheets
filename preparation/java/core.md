# Core

overriding vs overloading  
different class vs same class  
dynamic polymorphism (runtime decided which one to call) vs static polymorphism (compiler knows which method to call based on param, type etc)

overriding relies on checking the actual object on the heap at runtime

```java
public void calculate(int x) { ... }
public int calculate(int x) { ... } // ❌ COMPILER ERROR! Duplicate method signature.
```

overloading - if only changing return type, it will fail, must change the parameter or parameter type

### Exception vs Error

```text
     java.lang.Throwable
         /          \
java.lang.Error   java.lang.Exception
                        /          \
          (Checked Exceptions)   java.lang.RuntimeException
                                       \
                                  (Unchecked Exceptions)
```

exceptions represent conditions an application should anticipate and catch, while errors represent fatal, unrecoverable system issues

stackoverflow - when method keep calling itself, creating frames over frame and consume all the memory  
oom - when there is no more heap memory left on heap to create more object  
permgen - when metaspace memory is full due to loading classes more than memory available

### Pre-JDK 10 (or pre-8u191 without the backported flag), the JVM read host-level /proc/meminfo, completely ignoring the cgroup --memory limit. With no explicit -Xmx, the JVM auto-sizes max heap to ~1/4 of what it detects as available memory — so on a 64GB host, it might set -Xmx16g, even though the container is capped at 2GB by cgroups. The JVM itself never sees an OutOfMemoryError from the heap's perspective (it thinks it has 16GB to play with) — instead, once the container's total process memory (heap + metaspace + stacks + native) crosses the 2GB cgroup ceiling, the Linux kernel's OOM-killer sends SIGKILL to the process directly, bypassing the JVM entirely. Result: no heap dump, no Java stack trace, no OutOfMemoryError log — just the container exiting with code 137, which confused a LOT of engineers who went looking for a Java exception that was never thrown. Fix: -XX:+UseContainerSupport (default since JDK 10) makes the JVM read the actual cgroup limit instead.

### This is a great war-story to have ready if you've hit OOMKilled/exit 137 in production — interviewers love when you can explain why there's no stack trace.
