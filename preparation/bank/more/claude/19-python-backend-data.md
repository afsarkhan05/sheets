# 19 — Python for Backend & Data Services

<details>
<summary><strong>Q1. What is the GIL, and how does it affect concurrency?</strong></summary>

### 1. Naive explanation

In standard Python, only one thread can run Python code at any instant, even on a many-core machine. The lock that enforces this is the Global Interpreter Lock.

### 2. Deep technical understanding

- CPython uses reference counting for memory management, and the GIL protects it from races.
- Threads still help for I/O-bound work, because the GIL is released while waiting on network or disk.
- CPU-bound pure-Python work does not speed up with threads. Use `multiprocessing`, process pools, or native extensions (NumPy and many C libraries release the GIL).
- Recent Python versions include an experimental free-threaded build that removes the GIL, but it is optional and not yet the default.

### 3. Interview-ready answer

The GIL serializes Python bytecode execution per process. I use threads or `asyncio` for I/O-bound concurrency, and separate processes or native libraries for CPU-bound parallelism.

### Follow-up questions

**Q: Does the GIL make Python code thread-safe?**

Not fully. Individual bytecode operations are protected, but compound operations like `counter += 1` are not atomic, so shared state still needs locks.

</details>

<details>
<summary><strong>Q2. Threads versus multiprocessing versus asyncio.</strong></summary>

### 1. Naive explanation

Threads share memory and take turns. Processes are separate copies running truly in parallel. `asyncio` is a single thread that juggles many waiting tasks by switching at `await` points.

### 2. Deep technical understanding

| Model | Best for | Cost |
|---|---|---|
| Threads | Blocking I/O with simple code | Locks needed, GIL limits CPU work |
| Multiprocessing | CPU-bound work | Process startup, data must be serialized between processes |
| `asyncio` | Very many concurrent I/O operations | Everything in the path must be async |

- Calling a blocking function inside an async handler stalls the whole event loop. Offload it with `run_in_executor`.
- Mixing models is common: an async web server with a process pool for heavy computation.

### 3. Interview-ready answer

I pick by workload: `asyncio` for high-concurrency network I/O, threads for blocking libraries, and processes for CPU-heavy tasks.

### Follow-up questions

**Q: What happens if you call `time.sleep()` in an async function?**

It blocks the event loop, freezing all other tasks. Use `await asyncio.sleep()`.

</details>

<details>
<summary><strong>Q3. Explain generators and iterators, and why they save memory.</strong></summary>

### 1. Naive explanation

A generator hands out one item at a time instead of building the whole list first, like reading a file line by line rather than loading it all.

### 2. Deep technical understanding

- Iterator protocol: an object with `__iter__` and `__next__`.
- A function with `yield` becomes a generator, which pauses and resumes keeping its local state.
- Generator expressions use parentheses, for example `(x * x for x in range(10**7))`.
- Memory stays constant regardless of data size. Generators are single-pass.
- Ideal for streaming large files, database cursors, and pipelines of transformations.

### 3. Interview-ready answer

Generators produce values lazily, so I can process large or unbounded data with constant memory and compose them into streaming pipelines.

### 4. Practical example

```python
def read_lines(path):
    with open(path) as f:
        for line in f:
            yield line.strip()

total = sum(1 for line in read_lines("big.log") if "ERROR" in line)
```

### Follow-up questions

**Q: Can you reuse a generator after it is exhausted?**

No. You must create a new one.

</details>

<details>
<summary><strong>Q4. How do decorators and context managers work?</strong></summary>

### 1. Naive explanation

A decorator wraps a function to add behavior around it. A context manager guarantees setup and cleanup around a block with `with`.

### 2. Deep technical understanding

- A decorator is a function that takes a function and returns a function, using a closure. Use `functools.wraps` to preserve the original name and docstring.
- Common uses: timing, retries, authentication checks, caching.
- Context managers implement `__enter__` and `__exit__`, or use `contextlib.contextmanager`. They ensure resources like files, locks and transactions are released even on exceptions.

### 3. Interview-ready answer

Decorators add cross-cutting behavior without changing the function body, and context managers make cleanup reliable through `with`.

### 4. Practical example

```python
import functools, time

def timed(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            print(fn.__name__, time.perf_counter() - start)
    return wrapper
```

### Follow-up questions

**Q: Why use `functools.wraps`?**

Without it, the wrapped function loses its metadata, which breaks introspection and debugging.

</details>

<details>
<summary><strong>Q5. Compare list, tuple, set and dict, including complexity.</strong></summary>

### 1. Naive explanation

A list is an ordered, changeable sequence. A tuple is an ordered, fixed one. A set is a collection of unique items. A dict maps keys to values.

### 2. Deep technical understanding

| Type | Ordered | Mutable | Lookup |
|---|---|---|---|
| list | Yes | Yes | `x in list` is O(n), index O(1), append amortized O(1) |
| tuple | Yes | No | Same as list for reads |
| set | No | Yes | Average O(1) membership |
| dict | Insertion-ordered | Yes | Average O(1) by key |

- Dict keys and set members must be hashable, which usually means immutable.
- Tuples are hashable if all their elements are.
- Replacing repeated `in list` checks with a set is a classic speedup.

### 3. Interview-ready answer

I pick the structure by access pattern: lists for ordered data, sets for membership and uniqueness, dicts for keyed lookup, tuples for fixed records.

### Follow-up questions

**Q: Why can't a list be a dict key?**

It is mutable, so its hash could change and break lookup.

</details>

<details>
<summary><strong>Q6. What are common Python traps: mutable defaults, late binding and shallow copies?</strong></summary>

### 1. Naive explanation

Some Python behaviors surprise newcomers because defaults and closures are evaluated at specific moments.

### 2. Deep technical understanding

- Mutable default argument: `def add(x, items=[])` shares one list across calls. Use `None` and create inside.
- Late binding closures: lambdas created in a loop all see the final loop value unless you bind it, for example `lambda i=i: i`.
- `is` checks identity and `==` checks equality. Do not use `is` for numbers or strings.
- Shallow copy (`list.copy()`, `copy.copy`) shares nested objects. Use `copy.deepcopy` when needed.
- Modifying a list while iterating over it skips or repeats elements.

### 3. Interview-ready answer

I avoid mutable defaults, bind loop variables in closures, compare with `==` unless testing identity, and copy deeply when nested data must not be shared.

### 4. Practical example

```python
def add(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

### Follow-up questions

**Q: Why does the mutable default bug happen?**

Default values are evaluated once, when the function is defined, not on each call.

</details>

<details>
<summary><strong>Q7. Type hints and Pydantic: what do they do at runtime?</strong></summary>

### 1. Naive explanation

Type hints describe what types you intend. Python ignores them when running, but tools check them. Pydantic goes further and actually validates data at runtime.

### 2. Deep technical understanding

- Type hints are checked statically by tools such as mypy or pyright and help editors and refactoring.
- Pydantic models parse and validate incoming data (for example JSON), converting types and raising clear errors.
- FastAPI uses Pydantic for request and response models and generates OpenAPI documentation from them.
- `pydantic-settings` loads typed configuration from environment variables.
- Validate at boundaries (API input, configuration, external data) and keep internals simple.

### 3. Interview-ready answer

Type hints give static safety, and Pydantic enforces schemas at runtime on untrusted input, so I use both: hints throughout and Pydantic at system boundaries.

### Follow-up questions

**Q: Does a wrong type hint raise an error?**

Not at runtime. Only a static checker or a validation library will catch it.

</details>

<details>
<summary><strong>Q8. FastAPI versus Flask versus Django.</strong></summary>

### 1. Naive explanation

Flask is a small toolkit you assemble yourself. Django is a full kit with an ORM, admin and authentication included. FastAPI is a modern API framework built around type hints and async.

### 2. Deep technical understanding

| Framework | Style | Strengths |
|---|---|---|
| FastAPI | ASGI, async-first | Type-hint validation, automatic OpenAPI docs, high performance for I/O |
| Flask | WSGI micro-framework | Simplicity, flexibility, large ecosystem |
| Django | Batteries included | ORM, admin, auth, migrations |

- FastAPI is a natural fit for ML and RAG services exposing APIs.
- Django suits content-heavy or admin-driven applications.
- Async only helps when the full path (drivers, clients) is async.

### 3. Interview-ready answer

I choose FastAPI for API-first and ML or RAG services, Django when I need its built-in admin and ORM, and Flask for small or highly customized services.

### Follow-up questions

**Q: Is FastAPI always faster than Flask?**

Only for I/O-heavy workloads using async properly. CPU-bound handlers gain little.

</details>

<details>
<summary><strong>Q9. How would you structure a Python RAG service with embeddings and Qdrant?</strong></summary>

### 1. Naive explanation

One part prepares your documents and stores their meaning as vectors. Another part takes a question, finds the closest pieces, and gives them to a language model to answer.

### 2. Deep technical understanding

Ingestion pipeline:
1. Load and clean documents.
2. Chunk with overlap and keep metadata (source, section, timestamp).
3. Embed in batches.
4. Upsert into Qdrant with deterministic ids, so re-ingestion updates rather than duplicates.

Query pipeline:
1. Embed the query with the same model.
2. Search top-k with payload filters.
3. Optionally rerank.
4. Build a prompt from retrieved context with source references, and call the LLM.

Cross-cutting: timeouts and retries on external calls, async clients, configuration through typed settings, logging of retrieved ids, and an evaluation set to track retrieval quality.

### 3. Interview-ready answer

I separate ingestion from query, keep embeddings consistent, make ingestion idempotent through stable ids, filter with metadata, and measure retrieval quality before tuning the LLM prompt.

### 4. Practical example

```python
from qdrant_client import QdrantClient
from qdrant_client.models import PointStruct

client = QdrantClient(url="http://localhost:6333")

client.upsert(
    collection_name="docs",
    points=[PointStruct(id=chunk_id, vector=vector, payload={"source": src, "text": text})],
)

hits = client.query_points(
    collection_name="docs", query=query_vector, limit=5
).points
```

### Follow-up questions

**Q: What breaks retrieval silently?**

Changing the embedding model for queries but not for stored vectors, since the vector spaces no longer match.

**Q: How do you prevent duplicate chunks on re-ingestion?**

Derive the point id from a hash of source and chunk content, so identical chunks overwrite instead of duplicating.

</details>

<details>
<summary><strong>Q10. How do you manage virtual environments and dependencies?</strong></summary>

### 1. Naive explanation

Each project gets its own isolated set of packages with exact versions, so projects do not break each other.

### 2. Deep technical understanding

- `venv` isolates packages per project. Never install into the global interpreter.
- Tools: `pip` with `requirements.txt`, `pip-tools` for compiled pinned files, Poetry or uv for dependency resolution plus lock files.
- Lock files give reproducible builds. Separate runtime from dev dependencies.
- In Docker: install pinned dependencies in an early layer for caching, use a slim base image, and run as a non-root user.
- Pin versions and update deliberately, with automated dependency updates and scans.

### 3. Interview-ready answer

I use an isolated environment per project, a lock file for reproducible installs, separate dev dependencies, and cache dependency layers in Docker builds.

### Follow-up questions

**Q: Why commit the lock file?**

So every developer and CI build installs exactly the same versions.

</details>

<details>
<summary><strong>Q11. How do you write tests with pytest and fixtures?</strong></summary>

### 1. Naive explanation

Pytest finds functions that start with `test_`, runs them, and fixtures supply reusable setup like a database connection or sample data.

### 2. Deep technical understanding

- Plain `assert` statements with rich failure output.
- Fixtures: functions marked with `@pytest.fixture`, with scopes (`function`, `module`, `session`) and teardown via `yield`. Shared fixtures live in `conftest.py`.
- `@pytest.mark.parametrize` runs one test over many inputs.
- `monkeypatch` and `unittest.mock` replace dependencies. `tmp_path` provides temporary files.
- `pytest-asyncio` supports async tests.
- Use real services via containers for integration tests where practical.

### 3. Interview-ready answer

I use fixtures for setup, parametrization for input variety, mocks at external boundaries, and keep unit tests fast with integration tests against real dependencies.

### Follow-up questions

**Q: How do you share a database fixture across many tests safely?**

Use a session-scoped connection with function-scoped transactions that roll back after each test.

</details>

<details>
<summary><strong>Q12. How do you profile and optimize slow Python code?</strong></summary>

### 1. Naive explanation

Measure where the time goes first. Then fix the biggest cost, instead of guessing.

### 2. Deep technical understanding

- Tools: `cProfile` for function-level time, `py-spy` for sampling a running process without code changes, `line_profiler` for hot lines, and `tracemalloc` for memory.
- Typical fixes: better algorithm or data structure (set instead of list lookups), `functools.lru_cache`, batching database or network calls, avoiding repeated work in loops, and generators for memory.
- Vectorize numeric work with NumPy or pandas, or move hot loops to native code.
- For I/O-bound slowness, add concurrency with `asyncio` or threads.

### 3. Interview-ready answer

I profile first, fix the dominant bottleneck, usually algorithmic or I/O related, and re-measure to confirm the improvement.

### Follow-up questions

**Q: How do you profile a slow production process safely?**

Use a sampling profiler like `py-spy` attached to the running process, which adds little overhead and needs no restart.

</details>
