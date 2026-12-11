# 19 — Python for Backend & Data Engineering

**Filename:** `19-python-backend-data.md`

**Scope:** 12 senior-level interview topics

---

## Q1. Explain the Python GIL. How does it affect concurrency?

<details>
<summary>Q1. Explain the Python GIL. How does it affect concurrency?</summary>

### 1. Interview-ready answer

The Global Interpreter Lock (GIL) is a mechanism in traditional CPython builds that allows only one thread at a time to execute Python bytecode within an interpreter.

It simplifies memory management and protects internal interpreter state, but limits CPU-bound parallel execution using multiple Python threads.

The GIL does not mean Python cannot perform concurrent I/O operations. Threads can be useful for network requests, file operations, and other I/O-bound tasks because the interpreter can release the GIL while waiting.

Python 3.13 introduced an optional free-threaded build that can run without the GIL, but it is not the default configuration and has compatibility and performance considerations.

### 2. Simple explanation

Imagine four workers sharing one keyboard.

Only one worker can type Python instructions at a time, but while one worker waits for a network response, another worker can use the keyboard.

That is why threads help with I/O-bound workloads but generally do not speed up CPU-bound Python code in traditional CPython.

### 3. Technical deep dive

**CPU-bound example**

```python
import threading

def calculate():
    total = 0
    for i in range(10_000_000):
        total += i

threads = [
    threading.Thread(target=calculate)
    for _ in range(4)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()
```

On a traditional GIL-enabled CPython build, these threads generally do not execute Python bytecode in parallel across CPU cores.

**I/O-bound example**

```python
import threading
import requests

def fetch(url):
    response = requests.get(url, timeout=10)
    print(response.status_code)

urls = [
    "https://example.com",
    "https://python.org",
]

threads = [
    threading.Thread(target=fetch, args=(url,))
    for url in urls
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()
```

While one thread waits for network I/O, another can make progress.

### 4. Production considerations

- Use threads for I/O-bound workloads.
- Use multiprocessing for CPU-bound parallelism when appropriate.
- Use asyncio for high-concurrency I/O with compatible libraries.
- Native extensions may release the GIL during computation.
- Do not assume that removing the GIL automatically makes shared mutable data safe.
- Benchmark the actual workload and Python build.

### 5. Follow-up questions

1. **Does the GIL prevent multiple threads from existing?** No. Multiple threads can run, but traditional CPython serializes Python bytecode execution.
2. **Does the GIL affect Java?** Java does not have an equivalent global interpreter lock; Java threads can execute concurrently across CPU cores.
3. **Can Python use multiple cores?** Yes, through multiprocessing, native libraries that release the GIL, and supported free-threaded builds.

</details>

---

## Q2. Compare Python threading, multiprocessing, and asyncio.

<details>
<summary>Q2. Compare Python threading, multiprocessing, and asyncio.</summary>

### 1. Interview-ready answer

Python provides different concurrency models for different workloads:

- **Threading:** Multiple threads within one process; useful for I/O-bound operations.
- **Multiprocessing:** Multiple processes with separate memory spaces; useful for CPU-bound parallelism.
- **Asyncio:** Cooperative concurrency using an event loop and awaitable operations; useful for high-concurrency I/O workloads.

The correct choice depends on workload characteristics and library compatibility.

### 2. Simple explanation

Imagine processing 1,000 requests:

- Threads: Assign requests to multiple workers.
- Multiprocessing: Start multiple independent Python processes.
- Asyncio: One event loop switches between tasks while they wait for I/O.

### 3. Technical deep dive

**Threading**

```python
from concurrent.futures import ThreadPoolExecutor

def fetch_customer(customer_id):
    # Simulate a blocking I/O operation.
    return f"customer-{customer_id}"

with ThreadPoolExecutor(max_workers=10) as executor:
    results = list(
        executor.map(fetch_customer, range(100))
    )
```

**Multiprocessing**

```python
from concurrent.futures import ProcessPoolExecutor

def calculate(value):
    return value * value

if __name__ == "__main__":
    with ProcessPoolExecutor(max_workers=4) as executor:
        results = list(
            executor.map(calculate, range(100))
        )
```

The `if __name__ == "__main__"` guard is particularly important for multiprocessing on platforms that use process spawning.

**Asyncio**

```python
import asyncio

async def fetch_customer(customer_id):
    await asyncio.sleep(1)
    return f"customer-{customer_id}"

async def main():
    results = await asyncio.gather(
        *(fetch_customer(i) for i in range(10))
    )
    print(results)

asyncio.run(main())
```

`asyncio.gather()` schedules multiple coroutines and waits for their results.

### 4. Comparison

| Dimension | Threading | Multiprocessing | Asyncio |
|---|---|---|---|
| Execution unit | Thread | Process | Coroutine/task |
| Memory | Shared process memory | Separate process memory | Shared event-loop process |
| CPU-bound Python | Limited by traditional GIL | Good parallelism | Not inherently parallel |
| I/O concurrency | Good | Possible, often heavier | Excellent with compatible libraries |
| Overhead | Moderate | Higher | Usually low |
| Coordination | Locks, queues | IPC, queues, pipes | Async synchronization primitives |

### 5. Follow-up questions

1. **Can asyncio use multiple CPU cores?** Not by itself. CPU-heavy work can be delegated to process pools or native code.
2. **Can threads share data?** Yes, which introduces race conditions and synchronization requirements.
3. **When would you use multiprocessing in a data pipeline?** For CPU-heavy independent processing tasks when the overhead of process creation and data transfer is justified.

</details>

---

## Q3. What are Python generators and iterators? How do they improve memory efficiency?

<details>
<summary>Q3. What are Python generators and iterators? How do they improve memory efficiency?</summary>

### 1. Interview-ready answer

An iterator is an object that provides values one at a time through the iterator protocol, using `__iter__()` and `__next__()`.

A generator is a convenient way to create an iterator using a function with `yield` or a generator expression.

Generators are memory-efficient because they produce values lazily instead of materializing the entire result in memory.

### 2. Simple explanation

A list creates all results immediately.

A generator produces the next result only when requested.

For processing millions of records, this can significantly reduce memory usage.

### 3. Technical deep dive

**List**

```python
numbers = [x * x for x in range(1_000_000)]
```

All one million values are stored in memory.

**Generator expression**

```python
numbers = (x * x for x in range(1_000_000))

for number in numbers:
    process(number)
```

Values are generated as iteration proceeds.

**Generator function**

```python
def read_large_file(path):
    with open(path, encoding="utf-8") as file:
        for line in file:
            yield line.strip()

for line in read_large_file("large-file.txt"):
    process(line)
```

The generator maintains its execution state between yields.

### 4. Production considerations

Generators are useful for:

- Large file processing.
- Streaming data transformations.
- Database result iteration.
- ETL pipelines.
- Processing API pagination.

Important limitations:

- A generator is usually exhausted after iteration.
- It does not automatically make the underlying source efficient.
- Database drivers may still buffer results.
- Exceptions can occur during iteration, not only when creating the generator.
- Resource ownership must be handled carefully.

### 5. Follow-up questions

1. **Generator vs list?** A list materializes values; a generator produces them lazily.
2. **Can a generator be reused?** Usually not after exhaustion. Create a new generator to iterate again.
3. **What is `yield`?** It returns a value while preserving the generator's execution state for the next iteration.

</details>

---

## Q4. Explain decorators and context managers in Python.

<details>
<summary>Q4. Explain decorators and context managers in Python.</summary>

### 1. Interview-ready answer

A decorator is a function or callable that wraps another function or class to extend its behavior without modifying the original implementation.

A context manager manages resource setup and cleanup, commonly through the `with` statement.

Decorators are useful for logging, timing, authorization, caching, and retries. Context managers are useful for files, database transactions, locks, and other resources.

### 2. Simple explanation

Decorator: Add logging around a function.

Context manager: Open a file, use it, and ensure it closes even if an exception occurs.

### 3. Technical deep dive

**Decorator**

```python
from functools import wraps
import time

def measure_time(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()

        try:
            return function(*args, **kwargs)
        finally:
            elapsed = time.perf_counter() - start
            print(f"{function.__name__}: {elapsed:.4f}s")

    return wrapper

@measure_time
def calculate():
    return sum(range(1_000_000))
```

`@wraps` preserves important metadata from the original function.

**Context manager**

```python
with open("data.txt", encoding="utf-8") as file:
    content = file.read()
```

The file is closed automatically when execution leaves the block.

A custom context manager:

```python
from contextlib import contextmanager

@contextmanager
def managed_resource():
    print("Acquire resource")
    try:
        yield "resource"
    finally:
        print("Release resource")

with managed_resource() as resource:
    print(resource)
```

### 4. Production considerations

Decorators can implement cross-cutting behavior, but avoid hiding important business logic.

Context managers are valuable for ensuring cleanup in the presence of exceptions.

For database transactions, use a transaction-aware context manager or framework-managed transaction rather than implementing incomplete commit/rollback behavior yourself.

### 5. Follow-up questions

1. **Why use `functools.wraps`?** It preserves the wrapped function's metadata and improves debugging and introspection.
2. **What happens if an exception occurs inside a `with` block?** The context manager gets an opportunity to clean up the resource.
3. **Can decorators accept parameters?** Yes. A decorator factory returns the actual decorator.

</details>

---

## Q5. Explain Python list, tuple, set, and dict internals.

<details>
<summary>Q5. Explain Python list, tuple, set, and dict internals.</summary>

### 1. Interview-ready answer

Python provides four commonly used collection types:

- **List:** Ordered, mutable sequence that supports duplicates.
- **Tuple:** Ordered, immutable sequence that supports duplicates.
- **Set:** Unordered collection of unique hashable elements.
- **Dictionary:** Key-value mapping with unique hashable keys.

Lists and tuples are sequence types. Sets and dictionaries are hash-based collections.

### 2. Simple explanation

| Collection | Example | Main purpose |
|---|---|---|
| List | `[1, 2, 2]` | Ordered collection |
| Tuple | `(1, 2, 2)` | Fixed sequence |
| Set | `{1, 2}` | Uniqueness and membership |
| Dict | `{"id": 1}` | Key-value lookup |

### 3. Technical deep dive

**List**

Python lists are dynamic arrays of object references. They support efficient indexed access and amortized efficient append operations.

```python
items = [10, 20, 30]
items.append(40)
```

**Tuple**

Tuples are immutable sequences.

```python
coordinates = (10.5, 20.5)
```

Immutability means the tuple's references cannot be reassigned. A tuple containing a mutable object is not deeply immutable.

**Set**

Sets use hashing to provide efficient average-case membership checks.

```python
users = {"alice", "bob", "charlie"}

print("alice" in users)
```

**Dictionary**

Dictionaries are hash-table-based mappings.

```python
customer = {
    "id": 101,
    "name": "Alex"
}

print(customer["name"])
```

Dictionary insertion order is guaranteed in modern Python.

### 4. Complexity overview

| Operation | List | Set / Dict |
|---|---:|---:|
| Indexed access | O(1) | Not applicable |
| Search by value/key | O(n) | Average O(1) |
| Append / insert | Append amortized O(1) | Average O(1) |
| Remove | O(n) in common list cases | Average O(1) by key/value |
| Iteration | O(n) | O(n) |

Hash-based operations can degrade in pathological collision scenarios.

### 5. Follow-up questions

1. **Why must dictionary keys be hashable?** The dictionary needs a stable hash to locate the key.
2. **Can a list be a dictionary key?** No, because lists are mutable and unhashable.
3. **Can a tuple be a dictionary key?** Yes, if all its elements are hashable.

</details>

---

## Q6. What are mutable default arguments in Python? Why are they dangerous?

<details>
<summary>Q6. What are mutable default arguments in Python? Why are they dangerous?</summary>

### 1. Interview-ready answer

Python evaluates default argument expressions when a function is defined, not every time the function is called.

If a mutable object such as a list or dictionary is used as a default argument, that same object is reused across calls.

This can create unexpected shared state.

### 2. Simple explanation

The following function looks like it creates a new list every time, but it does not:

```python
def add_item(item, items=[]):
    items.append(item)
    return items
```

Calls to this function share the same default list.

### 3. Technical deep dive

Problem:

```python
print(add_item("A"))  # ['A']
print(add_item("B"))  # ['A', 'B']
```

Correct implementation:

```python
def add_item(item, items=None):
    if items is None:
        items = []

    items.append(item)
    return items
```

Now a fresh list is created for each call where `items` is omitted.

The same issue applies to dictionaries, sets, and other mutable objects.

### 4. Production considerations

This bug can create:

- Cross-request state leakage.
- Unexpected data accumulation.
- Difficult-to-reproduce tests.
- Thread-safety problems if shared state is accessed concurrently.

In a web service, never use a mutable function default as a request-specific collection.

### 5. Follow-up questions

1. **Why does Python behave this way?** Default expressions are evaluated when the function definition executes.
2. **Are immutable defaults safe?** Immutable defaults such as `None`, integers, and strings are generally safe.
3. **What if I intentionally want shared state?** Use an explicit module-level or object-level state holder so the shared behavior is visible and deliberate.

</details>

---

## Q7. Explain Python type hints and Pydantic.

<details>
<summary>Q7. Explain Python type hints and Pydantic.</summary>

### 1. Interview-ready answer

Python type hints provide metadata about expected variable, parameter, and return types.

They improve readability, IDE support, static analysis, and maintainability, but Python does not enforce most type hints at runtime.

Pydantic uses Python type annotations to validate, parse, and serialize data at runtime.

### 2. Simple explanation

A type hint says what type a function expects.

Pydantic can actually validate incoming JSON and reject invalid values.

### 3. Technical deep dive

**Type hints**

```python
def calculate_total(
    price: float,
    quantity: int
) -> float:
    return price * quantity
```

Static analysis tools such as mypy and Pyright can detect type inconsistencies.

**Pydantic model**

```python
from pydantic import BaseModel, Field

class CreateOrderRequest(BaseModel):
    customer_id: str
    quantity: int = Field(gt=0)
    amount: float = Field(gt=0)
```

Validation:

```python
request = CreateOrderRequest(
    customer_id="C123",
    quantity=2,
    amount=99.50
)
```

Invalid values produce a validation error.

For monetary applications, prefer `Decimal` over `float` to avoid binary floating-point precision issues.

### 4. Production considerations

- Use type hints consistently.
- Run static type checking in CI.
- Validate untrusted external input at application boundaries.
- Use Pydantic for request models and configuration validation.
- Avoid assuming type hints alone provide runtime validation.
- Avoid unnecessary coercion where strict validation is required.

### 5. Follow-up questions

1. **Are type hints enforced by Python?** Generally no; they are primarily metadata for tooling unless a runtime framework uses them.
2. **Pydantic vs dataclass?** Dataclasses primarily generate convenient data-container behavior; Pydantic adds runtime validation and parsing.
3. **Why use Decimal for money?** It supports decimal arithmetic suitable for financial precision requirements.

</details>

---

## Q8. Compare FastAPI, Flask, and Django.

<details>
<summary>Q8. Compare FastAPI, Flask, and Django.</summary>

### 1. Interview-ready answer

These are Python web frameworks with different levels of abstraction and built-in functionality.

- **FastAPI:** Modern API framework built around type hints, Pydantic validation, and ASGI.
- **Flask:** Lightweight WSGI framework with a minimal core and an extension ecosystem.
- **Django:** Full-featured framework with ORM, authentication, administration, and many built-in application capabilities.

### 2. Simple explanation

- FastAPI: Build modern APIs quickly with validation and API documentation.
- Flask: Start small and choose the components you need.
- Django: Build a feature-rich web application with many capabilities included.

### 3. Technical deep dive

**FastAPI**

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/customers/{customer_id}")
async def get_customer(customer_id: int):
    return {"customer_id": customer_id}
```

FastAPI provides:
- Request validation.
- Dependency injection.
- OpenAPI documentation.
- Async endpoint support.

**Flask**

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.get("/health")
def health():
    return jsonify(status="UP")
```

Flask provides a minimal routing and request-handling foundation.

**Django**

```python
from django.http import JsonResponse

def health(request):
    return JsonResponse({"status": "UP"})
```

Django includes a broader application framework, including ORM, authentication, migrations, and admin tooling.

### 4. Comparison

| Area | FastAPI | Flask | Django |
|---|---|---|---|
| Main focus | APIs | Lightweight web apps | Full web applications |
| Async support | Native ASGI design | Depends on deployment and extensions | Async support available, with sync/async boundaries |
| Validation | Pydantic integration | Extensions/manual | Forms and serializers via ecosystem |
| ORM | External choice | External choice | Built-in ORM |
| Documentation | Automatic OpenAPI | Extensions | Additional packages |
| Best fit | Modern API and ML services | Small services and flexible apps | Feature-rich applications |

### 5. Follow-up questions

1. **Why choose FastAPI for an RAG service?** It offers typed request validation, asynchronous endpoints, and automatic API documentation.
2. **Is FastAPI always faster than Flask?** Performance depends on workload, libraries, deployment, and implementation.
3. **Can Django be used for APIs?** Yes. Django REST Framework is widely used for that purpose.

</details>

---

## Q9. How would you structure a Python RAG service using embeddings and Qdrant?

<details>
<summary>Q9. How would you structure a Python RAG service using embeddings and Qdrant?</summary>

### 1. Interview-ready answer

A Python RAG service typically separates document ingestion, embedding generation, vector retrieval, and answer generation.

A clean architecture might contain:

- API layer using FastAPI.
- Ingestion service for document extraction and chunking.
- Embedding service.
- Qdrant vector database client.
- Retrieval and reranking service.
- LLM integration.
- Configuration, logging, and observability.

### 2. Simple explanation

A user asks a question.

1. Convert the question into an embedding.
2. Search Qdrant for relevant document chunks.
3. Pass those chunks and the question to the LLM.
4. Return an answer grounded in the retrieved content.

### 3. Technical deep dive

```text
              FastAPI
                 |
          User Question
                 |
                 v
          Embedding Model
                 |
                 v
              Qdrant
                 |
          Relevant Chunks
                 |
          Optional Reranker
                 |
                 v
           Prompt Builder
                 |
                 v
             LLM API
                 |
                 v
           Grounded Answer
```

Possible project structure:

```text
rag-service/
  app/
    main.py
    api/
      routes.py
    services/
      ingestion.py
      embedding.py
      retrieval.py
      generation.py
    repositories/
      qdrant_repository.py
    models/
      request.py
      response.py
    core/
      config.py
      logging.py
  tests/
  pyproject.toml
```

Illustrative Qdrant client usage:

```python
from qdrant_client import QdrantClient

client = QdrantClient(url="http://localhost:6333")

results = client.query_points(
    collection_name="documents",
    query=query_embedding,
    limit=5,
    with_payload=True
)
```

The embedding dimensions and distance metric must match the collection configuration and embedding model.

### 4. Production considerations

- Keep ingestion separate from online query handling.
- Use batch embedding for large ingestion jobs.
- Handle model timeouts and rate limits.
- Validate vector dimensions and metadata.
- Apply tenant-level filtering and authorization.
- Treat retrieved document content as untrusted input.
- Add citations and grounding checks.
- Use bounded retries and request timeouts.
- Track retrieval quality separately from answer quality.
- Protect against duplicate document ingestion.

A vector search result is not automatically a correct answer. Retrieval and generation both require evaluation.

### 5. Follow-up questions

1. **Why use Qdrant?** It provides vector similarity search with metadata filtering and collection management.
2. **Why separate ingestion and query services?** They have different resource profiles, scaling needs, and failure characteristics.
3. **How do you reduce hallucinations?** Improve retrieval, use grounded prompts, require citations, apply confidence thresholds, and abstain when evidence is insufficient.

</details>

---

## Q10. Explain Python virtual environments and dependency management: venv, Poetry, and pip-tools.

<details>
<summary>Q10. Explain Python virtual environments and dependency management: venv, Poetry, and pip-tools.</summary>

### 1. Interview-ready answer

A Python virtual environment isolates a project's installed packages from the system Python installation and other projects.

Dependency-management tools help define, resolve, lock, and reproduce package versions.

- `venv`: Built-in virtual environment support.
- `pip`: Package installation.
- `pip-tools`: Generates pinned requirements from declared dependencies.
- Poetry: Project and dependency management with lock-file support.

### 2. Simple explanation

Project A may require one version of a library while Project B needs another.

A virtual environment keeps their dependencies separate.

### 3. Technical deep dive

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Linux/macOS:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install fastapi qdrant-client
```

Freeze installed packages:

```bash
python -m pip freeze > requirements.txt
```

For a more controlled workflow, use Poetry or pip-tools and commit the lock or pinned dependency files.

Example pip-tools workflow:

```bash
pip install pip-tools
pip-compile requirements.in
pip-sync requirements.txt
```

### 4. Production considerations

- Pin dependency versions for reproducible deployments.
- Commit the appropriate lock files.
- Use a controlled Python version.
- Scan dependencies for vulnerabilities.
- Avoid installing dependencies globally.
- Use separate development and production dependency groups.
- Rebuild containers from known dependency definitions.

### 5. Follow-up questions

1. **Why not use the system Python?** It can create dependency conflicts and interfere with operating-system-managed packages.
2. **What is a lock file?** It records resolved dependency versions for reproducible installations.
3. **pip vs Poetry?** pip installs packages; Poetry provides broader project and dependency-management workflows.

</details>

---

## Q11. Explain pytest and fixtures.

<details>
<summary>Q11. Explain pytest and fixtures.</summary>

### 1. Interview-ready answer

pytest is a Python testing framework that provides concise test syntax, fixtures, parametrization, and a large plugin ecosystem.

Fixtures provide reusable setup and teardown logic for tests.

They help keep tests isolated and reduce duplicated preparation code.

### 2. Simple explanation

Suppose multiple tests need a database client.

Instead of creating the client manually in every test, define a fixture that provides it.

### 3. Technical deep dive

Basic test:

```python
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
```

Fixture:

```python
import pytest

@pytest.fixture
def customer():
    return {
        "id": "C123",
        "name": "Alex"
    }

def test_customer_id(customer):
    assert customer["id"] == "C123"
```

Fixture with teardown:

```python
@pytest.fixture
def temporary_resource():
    resource = create_resource()

    yield resource

    resource.close()
```

Parametrized tests:

```python
import pytest

@pytest.mark.parametrize(
    "a,b,expected",
    [
        (1, 2, 3),
        (5, 5, 10),
        (-1, 1, 0),
    ]
)
def test_add(a, b, expected):
    assert add(a, b) == expected
```

### 4. Production considerations

- Keep fixtures focused.
- Choose fixture scope carefully: function, class, module, or session.
- Avoid global shared mutable test state.
- Use parametrization for boundary conditions.
- Mock external dependencies in unit tests.
- Use real infrastructure in appropriate integration tests.

### 5. Follow-up questions

1. **What does `yield` do in a fixture?** It separates setup from teardown.
2. **Fixture scope: function vs session?** Function creates a fresh fixture per test; session shares it across the test run.
3. **How do you test async FastAPI endpoints?** Use supported async test clients and pytest async support, with dependency overrides where needed.

</details>

---

## Q12. How do you profile and optimize slow Python code?

<details>
<summary>Q12. How do you profile and optimize slow Python code?</summary>

### 1. Interview-ready answer

Python performance optimization should begin with measurement rather than assumptions.

A useful approach is:

1. Reproduce the slow workload.
2. Measure end-to-end latency.
3. Profile CPU and memory.
4. Identify the bottleneck.
5. Optimize the relevant algorithm or I/O path.
6. Benchmark again to verify the improvement.

### 2. Simple explanation

If an API takes five seconds, don't immediately rewrite it using asyncio.

First find out whether the delay comes from:
- CPU-heavy processing.
- Database queries.
- Network calls.
- Large memory allocations.
- Inefficient algorithms.

### 3. Technical deep dive

**Measure elapsed time**

```python
import time

start = time.perf_counter()

run_job()

elapsed = time.perf_counter() - start
print(f"Elapsed: {elapsed:.3f}s")
```

**CPU profiling**

```bash
python -m cProfile -s cumulative app.py
```

**Memory profiling**

Use tools such as:
- `tracemalloc` for Python allocation tracking.
- `memory_profiler` for line-oriented memory analysis.
- Operating-system/container metrics for total process memory.

Example:

```python
import tracemalloc

tracemalloc.start()

run_job()

snapshot = tracemalloc.take_snapshot()

for statistic in snapshot.statistics("lineno")[:10]:
    print(statistic)
```

### 4. Optimization techniques

- Improve algorithmic complexity.
- Use generators for large streaming workloads.
- Avoid repeated database queries.
- Batch database and network operations.
- Add appropriate indexes.
- Cache expensive reusable results.
- Use vectorized operations in suitable data libraries.
- Use multiprocessing or native code for CPU-heavy work when justified.
- Use async I/O for high-concurrency network workloads.
- Reduce serialization and copying overhead.

### 5. Production considerations

- Benchmark with realistic data.
- Track P50, P95, and P99 latency.
- Measure memory and CPU in the deployment container.
- Watch for connection-pool exhaustion.
- Profile before and after changes.
- Ensure performance improvements do not break correctness.

### 6. Follow-up questions

1. **cProfile vs tracemalloc?** cProfile identifies execution-time hotspots; tracemalloc tracks Python memory allocations.
2. **Why not optimize everything?** Optimization adds complexity. Focus on measured bottlenecks.
3. **How do you optimize a slow FastAPI endpoint?** Trace the request, measure database and external calls, inspect CPU/memory, then optimize the actual bottleneck.

</details>

---

# Document 19 — Senior Interview Review

## 1. Java vs Python: useful comparison

| Concept | Java | Python |
|---|---|---|
| Type system | Static, strongly typed | Dynamic, optional type hints |
| Runtime | JVM | Python interpreter |
| Concurrency | JVM threads | Threads, processes, asyncio |
| CPU parallelism | Threads can execute on multiple cores | Traditional CPython GIL limits Python-bytecode parallelism |
| Data classes | Records | Dataclasses / Pydantic models |
| Dependency management | Maven / Gradle | pip / Poetry / pip-tools |
| API frameworks | Spring Boot | FastAPI / Flask / Django |
| Testing | JUnit / Mockito | pytest / unittest |
| Memory management | Garbage collection | Reference counting plus cyclic GC in CPython |

## 2. Practical Python RAG service architecture

```text
                 FastAPI
                    |
             Authentication
                    |
             Request Validation
                    |
                    v
             Retrieval Service
                    |
             Embedding Model
                    |
                    v
                 Qdrant
                    |
              Relevant Chunks
                    |
              Prompt Builder
                    |
                    v
                  LLM
                    |
             Grounding Checks
                    |
                    v
               API Response

Document Ingestion:
Files -> Extraction -> Chunking -> Embeddings -> Qdrant
```

## 3. Senior-level scenario questions

1. Your FastAPI service has 500 concurrent requests and latency increases. How do you determine whether the problem is the event loop, database, or external API?
2. A Python service consumes too much memory when processing a 10 GB file. How would you redesign the processing flow?
3. A CPU-heavy embedding operation blocks your async API. What would you change?
4. Two Python threads update shared state and occasionally lose updates. How would you diagnose and fix it?
5. A RAG ingestion job processes the same document twice. How would you make ingestion idempotent?
6. A Python dependency upgrade breaks production. How would you improve dependency management and release safety?

## 4. Readiness checklist

- [ ] Explain the GIL and its limitations.
- [ ] Choose between threading, multiprocessing, and asyncio.
- [ ] Explain generators and lazy evaluation.
- [ ] Implement decorators and context managers.
- [ ] Understand list, tuple, set, and dictionary behavior.
- [ ] Identify mutable default argument bugs.
- [ ] Use type hints and Pydantic validation.
- [ ] Compare FastAPI, Flask, and Django.
- [ ] Design a modular Python RAG service with Qdrant.
- [ ] Manage dependencies and virtual environments.
- [ ] Write pytest tests and fixtures.
- [ ] Profile CPU and memory bottlenecks.

## 5. Practical exercise

Build a small Python 3.12+ FastAPI RAG API:

1. Create a virtual environment and dependency lock.
2. Add a Pydantic request model.
3. Implement a `/health` endpoint.
4. Implement a document-ingestion endpoint.
5. Generate embeddings and store them in Qdrant.
6. Implement a question-answering endpoint.
7. Add timeout and retry handling for external model calls.
8. Add pytest unit tests and integration tests.
9. Profile a large-document ingestion workload.
10. Add structured logging and request correlation IDs.

**Key senior-engineer principle:** Python is not simply a scripting language in a backend architecture. It can be a production API and data-processing platform, but concurrency, memory, dependency management, observability, and failure recovery must be designed deliberately.