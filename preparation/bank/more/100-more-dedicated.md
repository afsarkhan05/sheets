# 21 — Highly Curated Interview Questions

**Filename:** `100-more-dedicated.md`

## Q1. CPU, Core, Thread and Virtual Thread understanding

<details>
<summary>Q1. CPU, Core, Thread and Virtual Thread understanding</summary>

### 1. Interview-ready answer

so each cpu core can max run 2 thread (possibly each process is a thread like browser tabs, other app, java app) so OS can practically can 100s of threads with their assigned memory probably 1MB so we have limit to create thread (process/apps) up to RAM (max)

But on 4 cpu core max 8 thread will be actively running and on I/O those which be switch in status from running to block/waiting by CPU scheduler

What i understood, java process is also a thread so vts are created by java and 1 vm task is currently on thread so instead cpu scheduler do the context switching on I/O operation, JVM mount/unmount other vt so the thread continues working other java task instead of thread suddenly given to other apps like browser tab etc by cpu scheduler?

Thread scheduling by the OS: Yes—OS threads (including Java platform threads and virtual-thread carrier threads) are scheduled onto CPU cores by the OS kernel scheduler, taking turns across cores and across other apps on the machine.

"VM" vs. "VT": In Java concurrency, "VT" stands for Virtual Thread (Java 21+), and "VM" stands for Virtual Machine (the JVM process that runs your bytecode and schedules virtual threads onto OS carrier threads). A "VM" isn't a tiny task mounted onto a thread—the JVM is the runtime environment inside the OS process, while virtual threads (VTs) are the lightweight tasks mounted and unmounted onto OS carrier threads.

Quick Check of What You Have Nailed
Process vs. Thread vs. Core: A process holds isolated memory/resources, threads inside it share heap memory, and CPU cores execute instructions.

Memory & Core Limits: Platform threads carry stack memory overhead and compete on a bounded number of CPU cores (with SMT/hyper-threading allowing up to 2 hardware threads per physical core where supported, not extra cores).

Two Layers of Multiplexing (when using Virtual Threads): The JVM mounts/unmounts virtual threads (VTs) onto OS carrier threads during blocking I/O, while the OS scheduler still time-slices those OS threads across CPU cores alongside other processes.