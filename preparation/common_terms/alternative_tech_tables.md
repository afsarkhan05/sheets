# Alternative Tech (Tables)

Table version of `common_terms/alternative_tech.md`, with corrections and extra alternatives. Sections follow the original order. Section 14 onward is new material you can append.

**Pattern used throughout:** an API or specification on top, several interchangeable implementations underneath. This is the same "interface, implementation, driver" idea from the common-concepts notes.

## Contents

1. [Unit testing and mocking](#1-unit-testing-and-mocking)
2. [JPA API](#2-jpa-api)
3. [SLF4J API](#3-slf4j-api)
4. [Docker-like tools](#4-docker-like-tools)
5. [Local Kubernetes](#5-local-kubernetes)
6. [Orchestration frameworks](#6-orchestration-frameworks)
7. [Load balancers and ingress](#7-load-balancers-and-ingress)
8. [Container runtimes](#8-container-runtimes)
9. [Database migration scripts](#9-database-migration-scripts)
10. [Spring Cloud Circuit Breaker](#10-spring-cloud-circuit-breaker)
11. [Spring Cloud Service Discovery](#11-spring-cloud-service-discovery)
12. [JAX-RS vs Spring Boot](#12-jax-rs-vs-spring-boot)
13. [Corrections to the original notes](#13-corrections-to-the-original-notes)
14. [More alternatives to add](#14-more-alternatives-to-add)

---

## 1. Unit testing and mocking

These are different kinds of tools, not alternatives to each other.

| Tool                | Role                                  | Notes                                                      |
|---------------------|---------------------------------------|------------------------------------------------------------|
| JUnit 5             | Test framework                        | Default in Spring Boot                                     |
| TestNG              | Test framework                        | Alternative to JUnit, strong parameterization and grouping |
| Mockito             | Mocking library                       | Works with both JUnit and TestNG                           |
| AssertJ, Hamcrest   | Assertion libraries                   | Readable assertions                                        |
| Cucumber            | BDD framework                         | Tests written in Gherkin (Given, When, Then)               |
| Selenium            | Browser UI automation                 | Not a unit test tool, used for end-to-end tests            |
| Playwright          | Browser UI automation                 | Modern alternative to Selenium                             |
| Testcontainers      | Real dependencies in Docker for tests | PostgreSQL, Kafka, Redis in integration tests              |
| WireMock            | Mock HTTP services                    | Stub external APIs                                         |
| REST Assured        | API testing DSL                       | Fluent HTTP assertions                                     |
 | Python Decorator    | Spring AOP                            | both hides other feature around original function          |
 | *args in python     | Object... args in java                | any number of arguments like tuple                         |
| **kwargs in python  | Map<String, Object> in java           | any number of dictionary argumane like name=ak             |
 | with open("data.txt", "r") as file: | try-with-resources     | Python with is like java try with resource which closes them |

| Python equivalent | Role |
|---|---|
| pytest | Test framework |
| `unittest.mock` | Mocking |
| testcontainers-python | Real dependencies in Docker |

---

## 2. JPA API

| Layer | Examples |
|---|---|
| Specification | JPA (Jakarta Persistence) |
| Implementations (providers) | Hibernate (most common), EclipseLink, OpenJPA, DataNucleus |
| Abstraction on top | Spring Data JPA (repositories) |
| Below | JDBC, then the database driver |

Spring Boot uses Hibernate as the default JPA provider.

---

## 3. SLF4J API

| Layer | Examples |
|---|---|
| Facade (API) | SLF4J |
| Implementations | Logback (Spring Boot default), Log4j2, `java.util.logging` (JUL) |
| Bridges | Route Log4j 1, JUL or Commons Logging calls into SLF4J |

Log4j 1.x is end of life. Use Log4j2 or Logback.

---

## 4. Docker-like tools

| Tool | What it is |
|---|---|
| Docker (Engine, Desktop) | Build and run containers |
| Podman | Daemonless, rootless-friendly Docker alternative |
| Rancher Desktop | Desktop app with containerd or Docker, plus local Kubernetes |
| Colima | Lightweight container runtime for macOS and Linux |
| nerdctl | Docker-compatible CLI for containerd |
| Buildah, BuildKit, Kaniko | Image builders, often used in CI |

Minikube is not a Docker alternative. See the next section.

---

## 5. Local Kubernetes

| Tool | Notes |
|---|---|
| Minikube | Single-node local cluster, many drivers |
| kind | Kubernetes in Docker, popular for CI |
| k3s / k3d | Lightweight Kubernetes (k3d runs k3s in Docker) |
| Docker Desktop Kubernetes | Built-in single-node cluster |
| Rancher Desktop | Includes k3s |

---

## 6. Orchestration frameworks

| Tool | Type |
|---|---|
| Kubernetes | The standard orchestrator |
| OpenShift | Red Hat Kubernetes distribution with extra tooling |
| GKE, EKS, AKS | Managed Kubernetes on GCP, AWS and Azure |
| Docker Swarm | Simpler orchestrator, much less used today |
| HashiCorp Nomad | Orchestrator for containers and non-containers |
| AWS ECS | AWS-native container orchestration |
| Cloud Run, Fargate, Container Apps | Serverless containers, no cluster to manage |

---

## 7. Load balancers and ingress

| Tool | Where it fits |
|---|---|
| ELB (ALB, NLB) | AWS managed load balancers |
| Cloud Load Balancing | GCP managed |
| Azure Load Balancer, Application Gateway | Azure managed |
| NGINX | Reverse proxy, load balancer, and Kubernetes ingress controller |
| Traefik | Dynamic reverse proxy, popular ingress controller |
| HAProxy | High-performance L4 and L7 load balancer |
| Envoy | Proxy used by Istio and many gateways |
| Gateway API | Newer Kubernetes standard that complements Ingress |

| Level | Routes by |
|---|---|
| L4 | IP address and port |
| L7 | Host, path, headers (HTTP aware) |

---

## 8. Container runtimes

Kubernetes talks to runtimes through a standard interface, the **CRI** (Container Runtime Interface). The same API and implementation pattern applies.

| Layer | Examples |
|---|---|
| Interface | CRI (Kubernetes), OCI (image and runtime specs) |
| High-level runtimes | containerd, CRI-O |
| Low-level runtimes | runc, crun |
| Docker Engine | Uses containerd underneath. Kubernetes removed its built-in Docker support (dockershim) in version 1.24 |

Docker-built images still run everywhere because they follow the OCI image standard.

---

## 9. Database migration scripts

| Tool | Style | Notes |
|---|---|---|
| Flyway | Versioned SQL files (`V1__init.sql`) | Simple, SQL-first |
| Liquibase | Changelogs in XML, YAML, JSON or SQL | Richer features such as rollback and contexts |
| Alembic (Python) | Migration scripts for SQLAlchemy | Python equivalent |
| Django migrations | Built into Django | Python equivalent |

Spring Boot auto-runs Flyway or Liquibase at startup when they are on the classpath.

---

## 10. Spring Cloud Circuit Breaker

| Layer | Examples |
|---|---|
| API | Spring Cloud Circuit Breaker |
| Implementations | Resilience4j (most common), Sentinel, Spring Retry |
| Legacy | Hystrix (removed from Spring Cloud, no longer maintained) |

Spring Retry is mainly a retry library, so check what each implementation actually provides.

| Resilience pattern | Resilience4j module |
|---|---|
| Circuit breaker | CircuitBreaker |
| Retry with backoff | Retry |
| Rate limiting | RateLimiter |
| Bulkhead (isolation) | Bulkhead, ThreadPoolBulkhead |
| Timeout | TimeLimiter |

---

## 11. Spring Cloud Service Discovery

| Layer | Examples |
|---|---|
| API | Spring Cloud Commons `DiscoveryClient` |
| Implementations | Eureka (Netflix), HashiCorp Consul, ZooKeeper |
| Kubernetes native | Kubernetes Services and DNS, `spring-cloud-kubernetes` |

Traefik and Docker are not registries. Traefik discovers backends from providers such as Docker and Kubernetes. On Kubernetes, a Service plus DNS usually replaces Eureka.

| Discovery style | How it works |
|---|---|
| Client-side | The client asks a registry and picks an instance (Eureka, Consul) |
| Server-side | A load balancer or Service hides the instances (Kubernetes, cloud load balancers) |

---

## 12. JAX-RS vs Spring Boot

| | JAX-RS (Jakarta RESTful Web Services) | Spring Boot (Spring MVC) |
|---|---|---|
| What it is | A specification | A framework |
| Implementations | Jersey, RESTEasy, Apache CXF | Spring itself |
| Packaging | Often WAR or EAR on an application server | Executable JAR with an embedded server |
| Servers | WildFly, JBoss, Payara, Open Liberty, or plain Tomcat or Jetty | Embedded Tomcat (default), Jetty, Undertow |
| Configuration | More explicit, resource registration via an `Application` class | Auto-configuration and component scanning |
| Ecosystem | Jakarta EE | Spring (Data, Security, Cloud) |

Modern alternatives that run on JAX-RS or similar models: Quarkus, Micronaut, Helidon.

---

## 13. Corrections to the original notes

| Original | Correction |
|---|---|
| "Hibernate, Eclipse" | The JPA provider is **EclipseLink**, not "Eclipse" |
| "Selenium" under unit tests | Selenium is browser automation for end-to-end tests |
| "Minikube" under Docker-like tools | Minikube runs a local Kubernetes cluster, it does not replace Docker |
| "docker-desktp" | `docker-desktop` (typo) |
| "CRO-I" | **CRI-O** |
| "Sentinal" | **Sentinel** |
| "Hystrix" as a current option | Hystrix is deprecated and removed from Spring Cloud |
| "Spring Retry" as a circuit breaker | Mainly retry logic, not a full circuit breaker |
| "Docker, Traefik" as discovery implementations | They are not service registries (Traefik discovers from providers) |
| "JAX-RS needs WildFly or JBoss" | Not strictly. JAX-RS implementations also run on Tomcat or Jetty. Full Jakarta EE servers just bundle them |
| "war/ear extra overhead" | Spring Boot's executable JAR with an embedded server avoids the separate server install |
| "Java Logging Framework" | `java.util.logging` (JUL) |

---

## 14. More alternatives to add

### Persistence

| Need | Options |
|---|---|
| ORM | Hibernate (JPA), jOOQ (type-safe SQL), MyBatis (SQL mapping), JDBI |
| Simple SQL access | Spring `JdbcTemplate`, `JdbcClient` |
| Connection pool | HikariCP (Spring Boot default), c3p0, DBCP |
| Python ORM | SQLAlchemy, Django ORM |

### Web, HTTP and API

| Need | Options |
|---|---|
| Embedded web server | Tomcat, Jetty, Undertow, Netty (WebFlux) |
| Reactive web | Spring WebFlux (Reactor), Vert.x |
| HTTP client | `RestClient`, `WebClient`, OpenFeign, OkHttp, Java `HttpClient` |
| API documentation | springdoc-openapi (Swagger UI), Springfox (legacy) |
| API gateway | Spring Cloud Gateway, Kong, Apigee, NGINX (Zuul is retired) |

### Cross-cutting libraries

| Need | Options |
|---|---|
| JSON | Jackson, Gson |
| Object mapping | MapStruct, ModelMapper |
| Boilerplate | Lombok, Java records |
| Validation | Jakarta Bean Validation (Hibernate Validator) |
| Config | `application.yml`, Spring Cloud Config, Consul, Kubernetes ConfigMaps and Secrets, Vault |

### Messaging and caching

| Need | Options |
|---|---|
| Messaging | Kafka, RabbitMQ, ActiveMQ, Pub/Sub, SQS |
| Messaging abstraction | Spring Cloud Stream, Spring Kafka |
| Cache abstraction | Spring Cache with Caffeine, Redis, Ehcache |
| Distributed lock | Redis (Redisson), ZooKeeper, database locks |

### Security and observability

| Need | Options |
|---|---|
| Authentication | Spring Security, Keycloak, Auth0, Okta |
| Tracing | OpenTelemetry, Zipkin, Jaeger (Micrometer Tracing in Spring Boot 3) |
| Metrics | Micrometer with Prometheus, Grafana |
| Logging backend | ELK/OpenSearch, Loki, Cloud Logging |

### Build and delivery

| Need | Options |
|---|---|
| Build | Maven, Gradle |
| Package and deploy | Helm, Kustomize, Argo CD |
| CI | GitHub Actions, Jenkins, GitLab CI, Cloud Build |
| Native images | GraalVM native image (Spring Boot AOT), Quarkus |

### Service mesh

| Tool | Notes |
|---|---|
| Istio | Feature-rich, uses Envoy sidecars |
| Linkerd | Lightweight, simpler |
| Consul Connect | Mesh from HashiCorp |

A mesh can take over service discovery, mTLS, retries and circuit breaking from application libraries.

---

## Quick comparisons

| Question | Short answer |
|---|---|
| JUnit vs TestNG | Both are test frameworks. JUnit 5 is the Spring Boot default. TestNG has stronger built-in grouping and parameterization |
| Flyway vs Liquibase | Flyway is SQL-first and simple. Liquibase is more flexible with richer changelog features |
| Eureka vs Kubernetes discovery | On Kubernetes, Services and DNS usually make Eureka unnecessary |
| Resilience4j vs a service mesh | Library-level (per language) vs infrastructure-level (all services) |
| JAX-RS vs Spring MVC | A specification with several implementations vs a single opinionated framework |
| Docker vs Podman | Podman is daemonless and rootless-friendly. Both run OCI images |
| containerd vs CRI-O | Both are CRI runtimes. containerd is more widely used, CRI-O is Kubernetes-focused |
