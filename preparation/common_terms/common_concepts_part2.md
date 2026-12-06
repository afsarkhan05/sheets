# Common Ideas Across Technologies (Part 2)

Continuation of `common_concepts_across_tech.md`. Same approach: learn the pattern once, then map each tool onto it.

> Cloud product names change often (for example Azure Synapse is being folded into Microsoft Fabric, and Azure Cache for Redis is moving to Azure Managed Redis). Treat the cloud tables as a starting map and verify names in current docs.

## Contents

15. [Cloud service equivalents: GCP, AWS, Azure](#15-cloud-service-equivalents-gcp-aws-azure)
16. [Networking: TCP/IP, TCP vs UDP, DNS, HTTP](#16-networking-tcpip-tcp-vs-udp-dns-http)
17. [TLS, HTTPS and certificates](#17-tls-https-and-certificates)
18. [Encoding vs encryption vs hashing vs signing](#18-encoding-vs-encryption-vs-hashing-vs-signing)
19. [Authentication and authorization](#19-authentication-and-authorization)
20. [Common web security issues](#20-common-web-security-issues)
21. [Data formats and API styles](#21-data-formats-and-api-styles)
22. [Distributed systems building blocks](#22-distributed-systems-building-blocks)
23. [Warehouse comparison: BigQuery vs Snowflake](#23-warehouse-comparison-bigquery-vs-snowflake)
24. [Kubernetes objects mapped to familiar concepts](#24-kubernetes-objects-mapped-to-familiar-concepts)
25. [Deployment strategies and CI/CD](#25-deployment-strategies-and-cicd)
26. [RAG pipeline mapped to classic data engineering](#26-rag-pipeline-mapped-to-classic-data-engineering)
27. [Java and Spring vs Python equivalents](#27-java-and-spring-vs-python-equivalents)

---

## 15. Cloud service equivalents: GCP, AWS, Azure

**Idea:** every cloud offers the same building blocks under different names.

### Compute and containers

| Need | GCP | AWS | Azure |
|---|---|---|---|
| Virtual machines | Compute Engine | EC2 | Virtual Machines |
| Managed Kubernetes | GKE | EKS | AKS |
| Serverless containers | Cloud Run | Fargate (ECS), App Runner | Container Apps |
| Functions | Cloud Functions | Lambda | Azure Functions |
| Container registry | Artifact Registry | ECR | ACR |

### Storage and databases

| Need | GCP | AWS | Azure |
|---|---|---|---|
| Object storage | Cloud Storage (GCS) | S3 | Blob Storage |
| Managed PostgreSQL / MySQL | Cloud SQL, AlloyDB | RDS, Aurora | Azure Database for PostgreSQL / MySQL |
| Document NoSQL | Firestore | DynamoDB | Cosmos DB |
| Managed Redis | Memorystore | ElastiCache | Azure Cache for Redis |
| Warehouse | BigQuery | Redshift | Synapse / Fabric |
| Snowflake | Runs on all three clouds | Same | Same |

### Messaging, streaming and data processing

| Need | GCP | AWS | Azure |
|---|---|---|---|
| Pub/sub messaging | Pub/Sub | SNS + SQS | Service Bus, Event Grid |
| Kafka-style streaming | Managed Service for Apache Kafka (or Pub/Sub) | MSK, Kinesis | Event Hubs (Kafka-compatible endpoint) |
| Managed Spark / Hadoop | Dataproc | EMR | HDInsight, Databricks, Synapse Spark |
| Serverless batch and stream pipelines | Dataflow (Apache Beam) | Glue, Managed Service for Apache Flink | Data Factory, Stream Analytics |
| Workflow orchestration (Airflow) | Cloud Composer | MWAA | Data Factory (managed Airflow) |

### Security, networking and operations

| Need | GCP | AWS | Azure |
|---|---|---|---|
| Identity and access | IAM | IAM | Entra ID + RBAC |
| Secrets | Secret Manager | Secrets Manager | Key Vault |
| Encryption keys | Cloud KMS | KMS | Key Vault |
| Private network | VPC | VPC | VNet |
| Load balancer | Cloud Load Balancing | ALB / NLB | Load Balancer, Application Gateway |
| API gateway | API Gateway, Apigee | API Gateway | API Management |
| DNS | Cloud DNS | Route 53 | Azure DNS |
| CDN | Cloud CDN | CloudFront | Front Door, Azure CDN |
| Logging and metrics | Cloud Logging, Cloud Monitoring | CloudWatch | Azure Monitor |
| Tracing | Cloud Trace | X-Ray | Application Insights |
| CI/CD | Cloud Build | CodeBuild, CodePipeline | Azure DevOps, GitHub Actions |
| ML / LLM platform | Vertex AI | Bedrock, SageMaker | Azure OpenAI, Azure ML |

### Choosing between similar services (GCP examples)

| Question | Option A | Option B |
|---|---|---|
| Run containers without managing a cluster | Cloud Run | GKE (more control, more operations) |
| Spark jobs | Dataproc (you tune clusters) | Dataflow is Beam, not Spark, and is fully serverless |
| Messaging | Pub/Sub (global, no partitions to manage) | Kafka (ordering per partition, replay by offset, ecosystem) |
| Relational | Cloud SQL (standard engines) | AlloyDB or Spanner (higher scale, more cost) |

---

## 16. Networking: TCP/IP, TCP vs UDP, DNS, HTTP

### Layers

| OSI layer | TCP/IP layer | Examples |
|---|---|---|
| 7 Application, 6 Presentation, 5 Session | Application | HTTP, gRPC, DNS, SMTP, TLS (between 4 and 7) |
| 4 Transport | Transport | TCP, UDP, QUIC |
| 3 Network | Internet | IP, ICMP |
| 2 Data link, 1 Physical | Link | Ethernet, Wi-Fi |

### TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Acks, retransmission, ordered delivery | None, best effort |
| Flow and congestion control | Yes | No |
| Overhead and latency | Higher | Lower |
| Used by | HTTP/1.1, HTTP/2, databases, Kafka, SSH | DNS (mostly), video and voice, games, QUIC (HTTP/3) |

**TCP handshake:** SYN -> SYN-ACK -> ACK. Closing uses FIN. A connection costs round trips, which is why **connection pooling** and **keep-alive** matter (JDBC pools, HTTP client pools, Redis clients).

### HTTP versions

| Version | Transport | Key features |
|---|---|---|
| HTTP/1.1 | TCP | Keep-alive, one request at a time per connection |
| HTTP/2 | TCP | Multiplexing many requests on one connection, header compression |
| HTTP/3 | QUIC (over UDP) | Avoids TCP head-of-line blocking, faster connection setup |

### HTTP methods

| Method | Safe (no state change) | Idempotent |
|---|---|---|
| GET, HEAD, OPTIONS | Yes | Yes |
| PUT, DELETE | No | Yes |
| POST | No | No |
| PATCH | No | Not guaranteed |

Idempotent means repeating the request leaves the same final state. This is why retries are safe for PUT and DELETE, and why POST needs an idempotency key.

### Common status codes

| Code | Meaning |
|---|---|
| 200, 201, 204 | OK, Created, No Content |
| 301, 302, 304 | Moved permanently, Found (redirect), Not modified |
| 400, 401, 403, 404, 409 | Bad request, Unauthenticated, Forbidden, Not found, Conflict |
| 429 | Too many requests (rate limited) |
| 500, 502, 503, 504 | Server error, Bad gateway, Unavailable, Gateway timeout |

### DNS and load balancing

| Topic | Notes |
|---|---|
| DNS | Resolves names to IPs. Records: A (IPv4), AAAA (IPv6), CNAME (alias), TXT, MX. TTL controls caching |
| L4 load balancer | Routes by IP and port (TCP/UDP), fast, no HTTP awareness |
| L7 load balancer | Routes by host, path, headers, can terminate TLS |
| Kubernetes | Service gives a stable address, Ingress or Gateway does L7 routing |

---

## 17. TLS, HTTPS and certificates

**HTTPS = HTTP over TLS.** TLS is the modern name. SSL is the obsolete predecessor.

### What TLS provides

| Property | How |
|---|---|
| Confidentiality | Symmetric encryption of traffic (AES-GCM, ChaCha20) |
| Integrity | Authenticated encryption detects tampering |
| Authentication | Server certificate (and optionally client certificate) |

### Handshake in simple steps (TLS 1.3)

| Step | What happens |
|---|---|
| 1 | Client sends supported ciphers, a key share, and the server name (SNI) |
| 2 | Server replies with its key share and certificate |
| 3 | Client verifies the certificate chain, hostname and expiry |
| 4 | Both derive the same session key (ephemeral key exchange, for example ECDHE) |
| 5 | Traffic is encrypted with the fast symmetric session key |

**Key idea:** asymmetric cryptography is used briefly to agree on a key, then symmetric encryption does the bulk work because it is much faster. TLS 1.3 needs one round trip. TLS 1.2 needs two.

### Certificates

| Term | Meaning |
|---|---|
| Certificate | Binds a public key to a domain name, signed by a CA |
| Chain of trust | Server cert -> intermediate CA -> root CA (trusted by the OS or browser) |
| Truststore / keystore (Java) | Truststore holds CAs you trust, keystore holds your own keys and certs |
| TLS termination | Load balancer or ingress decrypts, backend may use plain HTTP or re-encrypt |
| mTLS | Both sides present certificates, used for service-to-service trust (service mesh) |

### Common problems

| Symptom | Usual cause |
|---|---|
| `PKIX path building failed` (Java) | Certificate or its CA is not in the JVM truststore |
| Certificate expired | Renewal not automated (use cert-manager or managed certs) |
| Hostname mismatch | Cert does not cover the name used |

---

## 18. Encoding vs encryption vs hashing vs signing

These are often confused. Only encryption and signing involve keys in a security sense.

| | Encoding | Encryption | Hashing | Signing |
|---|---|---|---|---|
| Purpose | Represent data in another format | Hide data | Fingerprint or verify data | Prove origin and integrity |
| Reversible | Yes, by anyone | Yes, with the key | No (one-way) | Verify only |
| Needs a key | No | Yes | No (HMAC uses one) | Yes (private key signs, public key verifies) |
| Secure | No | Yes | Depends on the algorithm | Yes |
| Examples | Base64, URL encoding, UTF-8, hex | AES, RSA, ChaCha20 | SHA-256, bcrypt, Argon2 | RSA or ECDSA signatures, JWT signature |

### Encryption types

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret key | Public and private key pair |
| Speed | Fast | Slow |
| Examples | AES-256-GCM | RSA, ECC |
| Use | Bulk data, disk encryption | Key exchange, signatures, certificates |

### Hashing: pick the right one

| Use case | Use | Why |
|---|---|---|
| File checksum, deduplication | SHA-256 | Fast, collision resistant |
| Passwords | bcrypt, scrypt, Argon2 (salted) | Deliberately slow to resist brute force |
| Message authenticity | HMAC-SHA256 | Hash combined with a secret key |
| Avoid for security | MD5, SHA-1 | Broken for collision resistance |

Hashing passwords with plain SHA-256 is wrong because it is too fast to attack. A **salt** is random data added per password so identical passwords hash differently.

### Related ideas

| Concept | Notes |
|---|---|
| Base64 | Increases size by about 33%. It is encoding, not security |
| Encryption at rest vs in transit | Disk or database encryption vs TLS |
| Envelope encryption | A data key (DEK) encrypts the data, a master key in KMS encrypts the data key |
| Consistent hashing | A different use of hashing: distributing keys across nodes |

---

## 19. Authentication and authorization

| Term | Question it answers |
|---|---|
| Authentication (authn) | Who are you? |
| Authorization (authz) | What are you allowed to do? |

### Mechanisms

| Mechanism | How it works | Notes |
|---|---|---|
| Session cookie | Server stores session, client sends an ID | Stateful, needs a shared session store when scaled |
| API key | Static secret in a header | Simple, weak identity, rotate regularly |
| JWT | Signed token with claims, sent as a bearer token | Stateless, hard to revoke before expiry |
| OAuth 2.0 | Delegated authorization with access tokens | Not authentication by itself |
| OpenID Connect (OIDC) | Authentication layer on top of OAuth 2.0, adds an ID token | "Login with Google" |
| mTLS | Client certificate proves identity | Service-to-service |

### JWT essentials

| Part | Content |
|---|---|
| Header | Algorithm (for example RS256) |
| Payload | Claims: `sub`, `iss`, `aud`, `exp`, roles |
| Signature | Proves it was not modified |

A JWT is signed, not encrypted by default, so anyone can read the payload. Always verify the signature, `exp`, `iss` and `aud`. HS256 uses a shared secret. RS256 uses a private key to sign and a public key to verify.

### OAuth 2.0 flows

| Flow | Used for |
|---|---|
| Authorization code + PKCE | Users logging in through browsers and mobile apps |
| Client credentials | Service-to-service, no user involved |
| Refresh token | Getting new access tokens without logging in again |

### Spring and cloud mapping

| Concept | Spring | Cloud |
|---|---|---|
| Request security | Spring Security filter chain | API gateway, Identity-Aware Proxy |
| Token validation | Resource server (JWT decoder) | Gateway-level validation |
| Role checks | `@PreAuthorize`, method security | IAM roles and policies |
| Service identity | Client credentials, mTLS | Workload identity, service accounts |

---

## 20. Common web security issues

| Issue | What it is | Defense |
|---|---|---|
| SQL injection | User input becomes part of a query | Parameterized queries, JPA parameters |
| XSS | Attacker script runs in a victim's browser | Output encoding, Content Security Policy |
| CSRF | A site tricks a logged-in browser into sending a request | CSRF tokens, SameSite cookies |
| SSRF | Server is tricked into calling internal URLs | Allowlists, block metadata endpoints |
| Broken access control | User reaches data they should not | Check authorization on every request, server side |
| Secrets in code or logs | Credentials leaked | Secret Manager, no secrets in git, mask logs |
| Vulnerable dependencies | Known CVEs in libraries | Dependency scanning, updates |

CORS is enforced by the browser only. It controls which web origins may call your API from a page. It is not server-side access control.

---

## 21. Data formats and API styles

### Serialization formats

| Format | Layout | Schema | Typical use |
|---|---|---|---|
| JSON | Text | Optional | REST APIs, config |
| CSV | Text, row-based | None | Simple exchange |
| Avro | Binary, row-based | Required, embedded or in a registry | Kafka messages |
| Protobuf | Binary, compact | Required (`.proto`) | gRPC, events |
| Parquet | Binary, columnar | Embedded | Analytics, data lakes |
| ORC | Binary, columnar | Embedded | Hadoop and Hive ecosystem |

**Schema evolution:** adding an optional field with a default is usually safe. Removing or renaming fields or changing types can break consumers. A **schema registry** enforces compatibility rules for Kafka (backward, forward, full).

### API styles

| Style | Strengths | Trade-offs |
|---|---|---|
| REST over HTTP/JSON | Simple, cacheable, universal | Over- or under-fetching, loose contracts |
| gRPC | Fast, typed contracts, streaming (HTTP/2 + Protobuf) | Harder to debug, limited browser support |
| GraphQL | Client picks fields | Complex caching and query cost control |
| Async messaging (Kafka, Pub/Sub) | Decoupling, buffering, replay | Eventual consistency, harder tracing |

---

## 22. Distributed systems building blocks

| Concept | Meaning | Where you see it |
|---|---|---|
| Replication | Copies for availability and read scale | PostgreSQL replicas, Kafka replicas, Redis replicas |
| Sharding | Splitting data across nodes | Redis Cluster, Kafka partitions, BigQuery |
| Consistent hashing | Spreads keys with minimal movement when nodes change | Cassandra, caches. Redis Cluster uses 16384 fixed hash slots |
| Leader election and consensus | Agree on one leader or one value (Raft, Paxos) | Kafka (KRaft in newer versions), etcd in Kubernetes |
| CAP theorem | During a network partition you choose consistency or availability | Databases and caches, by design |
| Eventual consistency | Replicas converge over time | Async replication, caches, messaging |
| Idempotency | Repeating an operation has the same effect | Retries, consumers, payment APIs |
| Backpressure | Slow down producers when consumers lag | Reactive streams, bounded queues, Kafka lag |
| Exactly-once | Usually achieved as at-least-once plus idempotent processing | Kafka transactions, outbox pattern |

### Rate limiting algorithms

| Algorithm | Idea | Trade-off |
|---|---|---|
| Fixed window | Count per time window | Bursts at window edges |
| Sliding window | Count over a moving window | More memory and cost |
| Token bucket | Tokens refill at a steady rate, requests spend tokens | Allows controlled bursts |
| Leaky bucket | Requests drain at a constant rate | Smooths traffic |

A distributed rate limiter commonly stores counters in Redis.

### OLTP vs OLAP

| | OLTP | OLAP |
|---|---|---|
| Workload | Many small reads and writes | Large scans and aggregates |
| Storage | Row-oriented | Column-oriented |
| Examples | PostgreSQL, MySQL | BigQuery, Snowflake, Parquet |
| Consistency | ACID transactions | Eventual loads, batch or streaming |

---

## 23. Warehouse comparison: BigQuery vs Snowflake

| Aspect | BigQuery | Snowflake |
|---|---|---|
| Architecture | Serverless, storage and compute separated | Storage and compute separated, you size virtual warehouses |
| Compute unit | Slots (shared or reserved) | Virtual warehouse (T-shirt sizes) |
| Billing (typical) | Bytes scanned on demand, or slot capacity | Credits per second of warehouse runtime, plus storage |
| Data organization | Partitioning and clustering | Micro-partitions with automatic clustering, optional cluster keys |
| Cost control habit | Select only needed columns, filter on the partition column | Auto-suspend warehouses, right-size, resource monitors |
| Time travel | Yes, limited window | Yes, configurable by edition |
| Clouds | GCP | AWS, Azure and GCP |
| Concurrency scaling | Handled by the service | Multi-cluster warehouses |

`LIMIT` does not reduce bytes scanned in BigQuery.

---

## 24. Kubernetes objects mapped to familiar concepts

| Kubernetes object | What it does | Familiar analogy |
|---|---|---|
| Pod | One or more containers running together | A running app instance |
| Deployment | Keeps N replicas running, handles rollouts | Instance group with rolling updates |
| Service | Stable name and virtual IP that load-balances pods | Internal load balancer and DNS |
| Ingress / Gateway | HTTP routing and TLS termination into the cluster | API gateway or reverse proxy |
| ConfigMap | Non-secret configuration | `application.properties` |
| Secret | Sensitive configuration | Secret Manager values (encoded, not encrypted by default) |
| HPA | Scales replicas on CPU, memory or custom metrics | Autoscaling group |
| Liveness probe | Restart the container if unhealthy | Spring Boot Actuator liveness |
| Readiness probe | Send traffic only when ready | Actuator readiness |
| StatefulSet | Stable identity and storage per pod | Databases, Kafka brokers |
| Job / CronJob | Run to completion, run on a schedule | Batch job, cron |
| PV / PVC | Persistent storage and a claim on it | Mounted disk |
| Requests and limits | Scheduling guarantee vs hard cap | Container resource sizing |

**JVM in containers:** use `-XX:MaxRAMPercentage` (or set `-Xmx` deliberately) so the heap respects the container limit. Remember heap is not the only memory: metaspace, thread stacks and direct buffers count toward the limit.

### Debugging checklist

| Symptom | First checks |
|---|---|
| `CrashLoopBackOff` | `kubectl logs --previous`, startup errors, failing probes, OOMKilled |
| `OOMKilled` | Memory limit too low, JVM heap vs limit, leaks |
| `ImagePullBackOff` | Image name, registry credentials |
| `Pending` | Insufficient resources, node selectors, unbound PVC |
| Service not reachable | Label selectors match, port names, readiness state |

---

## 25. Deployment strategies and CI/CD

| Strategy | How it works | Pros | Cons |
|---|---|---|---|
| Rolling update | Replace instances gradually | Default, no extra capacity | Mixed versions run together |
| Blue/green | Two full environments, switch traffic | Instant rollback | Double capacity |
| Canary | Send a small share of traffic to the new version | Limits blast radius | Needs good metrics |
| Recreate | Stop old, start new | Simple | Downtime |

| Stage | Typical tools |
|---|---|
| Build and test | Maven or Gradle, pytest, GitHub Actions, Cloud Build |
| Package | Docker image to a registry (multi-stage, non-root, small base image) |
| Deploy | Helm, Kustomize, Argo CD |
| Infrastructure as code | Terraform |
| Quality gates | Unit, integration (Testcontainers), contract tests, dependency scans |

---

## 26. RAG pipeline mapped to classic data engineering

A RAG service is an ETL pipeline plus a search index plus an LLM call.

| RAG stage | Classic equivalent | Key decisions |
|---|---|---|
| Load documents | Extract | Parsers per format, incremental ingestion |
| Chunk text | Transform | Chunk size and overlap, respect structure (headings, paragraphs) |
| Embed chunks | Transform | Embedding model and dimension, batching, rate limits |
| Store in Qdrant | Load into an index | Collection vector size must match the model, distance metric, payload fields |
| Query embedding + search | Index lookup | Top-k, payload filters, score threshold |
| Rerank (optional) | Second-stage ranking | Cross-encoder reranker on top-k |
| Build prompt and call LLM | Application logic | Context window budget, citations |
| Evaluate | Testing | Recall@k, answer quality, regression sets |

### Search approaches

| Approach | Index | Finds | Weakness |
|---|---|---|---|
| Keyword (BM25) | Inverted index (Elasticsearch, PostgreSQL full text) | Exact terms | Misses synonyms and paraphrases |
| Dense vector | HNSW (Qdrant, pgvector) | Semantic similarity | Can miss exact identifiers |
| Hybrid | Both, with score fusion | Best of both | More moving parts |

### Distance metrics

| Metric | Notes |
|---|---|
| Cosine | Compares direction, most common for text embeddings |
| Dot product | Same as cosine for normalized vectors, faster |
| Euclidean | Compares distance in space |

Use the metric the embedding model was trained for.

### Reliability concerns (same as any pipeline)

| Concern | Practice |
|---|---|
| Idempotent ingestion | Deterministic point IDs (for example hash of document and chunk position) so re-runs overwrite |
| Re-embedding | Changing the embedding model requires re-indexing everything |
| Batching and rate limits | Batch embedding calls, bounded concurrency, retries with backoff |
| Caching | Cache embeddings or query results in Redis |
| Observability | Log retrieval scores, latency per stage, empty-result rate |

---

## 27. Java and Spring vs Python equivalents

| Need | Java and Spring | Python |
|---|---|---|
| Build and dependencies | Maven, Gradle | `uv`, Poetry, pip + `pyproject.toml` |
| Virtual environment | Per-project dependency scope | `venv` |
| Web framework | Spring MVC, WebFlux | FastAPI, Flask, Django |
| Dependency injection | Spring `@Autowired` | FastAPI `Depends()` |
| Validation and mapping | Jackson, Bean Validation | Pydantic |
| Value objects | `record`, Lombok | `@dataclass(frozen=True)` |
| Interfaces | `interface` | `Protocol`, abstract base classes |
| ORM | Hibernate, Spring Data JPA | SQLAlchemy, Django ORM |
| Testing | JUnit | pytest |
| Mocking | Mockito | `unittest.mock`, `monkeypatch` |
| Integration testing | Testcontainers | `testcontainers-python` |
| Logging | SLF4J + Logback | `logging` |
| AOP and annotations | Spring AOP | Decorators |
| Resource cleanup | try-with-resources | `with` (context managers) |
| Streams and lazy sequences | Stream API | Generators, iterators |
| Concurrency | Executors, virtual threads | `asyncio`, threads, processes |
| Scheduling | `@Scheduled`, Quartz | APScheduler, Celery, Airflow |
| HTTP client | `WebClient`, `RestClient` | `httpx`, `requests` |
| Kafka client | Spring Kafka | `confluent-kafka`, `aiokafka` |
| Config | `application.yml`, profiles | Environment variables, Pydantic Settings |
| Health and metrics | Actuator, Micrometer | Prometheus client, OpenTelemetry |

---

## Interview one-liners

- **TLS:** asymmetric cryptography authenticates the server and agrees on a key, then fast symmetric encryption protects the traffic.
- **Encoding vs encryption vs hashing:** encoding is reversible by anyone, encryption is reversible with a key, hashing is one-way.
- **Passwords:** store a slow, salted hash (bcrypt, scrypt or Argon2), never encrypted or fast-hashed passwords.
- **TCP vs UDP:** TCP gives reliable ordered delivery at the cost of latency, UDP is lightweight with no guarantees, and HTTP/3 builds its own reliability on top of UDP (QUIC).
- **JWT:** signed, not encrypted. Verify signature, expiry, issuer and audience.
- **OAuth 2.0 vs OIDC:** OAuth 2.0 is for authorization, OIDC adds authentication on top.
- **Idempotency:** the reason PUT and DELETE are safe to retry and POST needs an idempotency key.
- **RAG:** an ETL pipeline (load, chunk, embed) into a vector index, then retrieve, optionally rerank, and generate.
