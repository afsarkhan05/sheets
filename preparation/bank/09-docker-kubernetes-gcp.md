# 09 — Docker, Kubernetes & GCP

## Part I — Docker and Containerization

<details>
<summary><strong>1. What is Docker, and why do we need it?</strong></summary>

### Interview-ready answer

Docker is a containerization platform that packages an application and its dependencies into a portable image.

A container runs an isolated process using the host operating system's kernel.

It helps solve the problem of inconsistent environments between development, testing, and production.

### Four-part understanding

**Naive explanation**

Without containers:

```text
Developer machine:
Java 21
Library version A
Configuration X

Production:
Java 17
Library version B
Configuration Y

Result: Application behaves differently.
```

With Docker:

```text
Application
   +
Java runtime
   +
Dependencies
   +
Application configuration
   |
   v
Docker Image
   |
   v
Consistent container execution
```

**Expert explanation**

Docker provides:
- Image packaging.
- Container lifecycle management.
- Process isolation.
- Filesystem isolation.
- Network isolation.
- Resource constraints.
- Portable application deployment.

**Deep technical understanding**

Containers are not full virtual machines.

They rely on operating-system capabilities:

- Namespaces: isolate process IDs, networking, mounts, users, and other resources.
- Control groups (cgroups): limit and account for CPU and memory.
- Union or layered filesystems: allow reusable image layers.

A virtual machine typically includes its own guest operating system and kernel. A container shares the host kernel.

### Follow-up questions

1. Docker container vs virtual machine?
    - A VM virtualizes hardware and runs a guest OS; a container isolates processes while sharing the host kernel.
2. Is a container completely isolated?
    - No. It has isolation boundaries, but the host kernel is shared.
3. Can a container run without Docker Engine?
    - Yes. Other OCI-compatible runtimes and container platforms can run containers.

</details>

<details>
<summary><strong>2. Docker image vs container</strong></summary>

### Interview-ready answer

An image is an immutable template used to create containers.

A container is a running or stopped instance created from an image.

### Visual example

```text
             Docker Image
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Container Container Container
          1       2       3
```

One image can create multiple containers.

### Deep dive

A container typically has:
- Read-only image layers.
- A writable container layer.
- A configured process.
- Network and filesystem namespaces.
- Resource constraints.

Changes made inside a container's writable layer generally disappear when that container is removed.

Persistent application data should use volumes or external storage.

### Follow-up questions

1. Can two containers use the same image?
    - Yes.
2. Are image layers writable?
    - Image layers are read-only; a container gets a writable layer on top.
3. How do you persist database data?
    - Use persistent volumes or managed external storage, not only the container's writable layer.

</details>

<details>
<summary><strong>3. Dockerfile and image creation</strong></summary>

### Interview-ready answer

A Dockerfile defines instructions to build an image.

Example for a Java 21 Spring Boot application:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/task-api.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build:

```bash
docker build -t task-api:1.0 .
```

Run:

```bash
docker run -d \
  --name task-api \
  -p 8080:8080 \
  task-api:1.0
```

### Four-part understanding

**Naive:** A Dockerfile is a recipe. Docker follows the instructions to produce an image.

**Expert:** Good Dockerfiles should be reproducible, secure, small, and efficient to rebuild.

**Deep dive**

A multi-stage build separates compilation from runtime.

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

USER 10001

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Benefits:
- Build tools are excluded from the runtime image.
- Smaller attack surface.
- Better layer caching.
- Cleaner separation of build and execution.

For production, pin image versions or digests and regularly update base images.

### Follow-up questions

1. CMD vs ENTRYPOINT?
    - ENTRYPOINT defines the main executable; CMD provides default arguments or a default command.
2. Why use multi-stage builds?
    - To separate build dependencies from runtime dependencies.
3. Why avoid running as root?
    - It reduces the impact of a compromised application.

</details>

<details>
<summary><strong>4. Docker networking</strong></summary>

### Interview-ready answer

Docker networking enables communication between containers and external systems.

Common network types:
- Bridge.
- Host.
- None.
- Overlay.

### Example

```bash
docker network create app-network

docker run -d \
  --name postgres \
  --network app-network \
  postgres:17

docker run -d \
  --name task-api \
  --network app-network \
  task-api:1.0
```

The application can connect to PostgreSQL using the container DNS name:

```text
postgres:5432
```

### Deep dive

A container's `localhost` refers to that container's own network namespace.

It does not refer to another container or automatically to the host machine.

Port publishing:

```bash
docker run -p 8080:8080 task-api:1.0
```

This maps host port 8080 to container port 8080.

### Follow-up questions

1. Why can one container not access another using localhost?
    - Each container has its own network namespace.
2. Bridge vs host network?
    - Bridge provides an isolated virtual network; host networking uses the host network namespace.
3. How do containers discover each other?
    - User-defined Docker networks provide DNS-based service discovery.

</details>

<details>
<summary><strong>5. Docker volumes and persistent storage</strong></summary>

### Interview-ready answer

Containers are disposable. Volumes provide persistent storage independently of a container's lifecycle.

Example:

```bash
docker volume create postgres-data

docker run -d \
  --name postgres \
  -e POSTGRES_PASSWORD=secret \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

### Four-part understanding

**Naive:** A container can be deleted, but its database files should remain.

**Expert:** Use volumes for persistent data and external managed storage for production stateful workloads where appropriate.

**Deep dive**

Types:
- Named volumes.
- Anonymous volumes.
- Bind mounts.
- Temporary filesystems such as tmpfs.

A bind mount maps a host path into the container.

A named volume is managed by the container runtime.

In Kubernetes, persistent storage is typically managed using PersistentVolumes and PersistentVolumeClaims.

### Follow-up questions

1. Volume vs bind mount?
    - A volume is runtime-managed; a bind mount references a specific host path.
2. Should production databases run inside ordinary application containers?
    - Usually use managed database services or properly operated stateful infrastructure.
3. What happens when a container restarts?
    - A mounted persistent volume remains available according to its storage lifecycle.

</details>

<details>
<summary><strong>6. Docker image optimization and security</strong></summary>

### Interview-ready answer

Production images should be small, reproducible, secure, and free from unnecessary tools and secrets.

Important practices:
- Multi-stage builds.
- Minimal trusted base images.
- Non-root execution.
- Image vulnerability scanning.
- Image signing and provenance.
- Dependency updates.
- No secrets embedded in images.
- Immutable versioned tags.

### Deep dive

Avoid:

```dockerfile
ENV DB_PASSWORD=my-secret-password
```

Instead, inject secrets at runtime through a secret-management mechanism.

Also avoid relying on mutable tags such as `latest` for controlled production deployments.

### Follow-up questions

1. What is an image layer?
    - A filesystem layer produced by image build instructions.
2. Why should secrets not be copied into an image?
    - They can remain in image layers and registries even if later deleted.
3. How do you scan images?
    - Use image vulnerability scanners in CI/CD and registry workflows.

</details>

# Part II — Kubernetes

<details>
<summary><strong>7. What is Kubernetes?</strong></summary>

### Interview-ready answer

Kubernetes is a container orchestration platform that automates deployment, scaling, scheduling, networking, and lifecycle management of containerized applications.

### Four-part understanding

**Naive:** Docker runs containers. Kubernetes manages containers across multiple machines.

**Expert:** Kubernetes continuously compares the actual cluster state with the desired state declared by the user.

**Deep dive**

For example, if a Deployment requests three replicas:

```yaml
spec:
  replicas: 3
```

Kubernetes attempts to maintain three available Pod replicas.

If a Pod fails, the controller creates a replacement according to the workload configuration.

### Architecture

```text
              Kubernetes Cluster
                       |
             +---------+---------+
             |                   |
             v                   v
        Control Plane         Worker Nodes
             |                   |
      +------+-------+        +--+---------+
      |      |       |        |            |
      v      v       v        v            v
   API     Scheduler Controller Pods     Kubelet
  Server             Manager               |
                                          Runtime
```

### Follow-up questions

1. Docker vs Kubernetes?
    - Docker is commonly used to build and run containers; Kubernetes orchestrates workloads across a cluster.
2. What happens when a Pod crashes?
    - The relevant controller attempts to restore the desired number of replicas.
3. Is Kubernetes mandatory for every application?
    - No. It adds operational complexity and should be justified by workload and organizational needs.

</details>

<details>
<summary><strong>8. Kubernetes control plane components</strong></summary>

### Interview-ready answer

The control plane manages the cluster's desired and observed state.

Major components:

| Component | Responsibility |
|---|---|
| API Server | Exposes the Kubernetes API |
| etcd | Stores cluster state |
| Scheduler | Assigns unscheduled Pods to nodes |
| Controller Manager | Runs reconciliation controllers |
| Cloud Controller Manager | Integrates with cloud infrastructure where applicable |

### Four-part understanding

**Naive:** The control plane is the management layer of Kubernetes.

**Expert:** Controllers continuously reconcile actual cluster state with declared desired state.

**Deep dive**

Example:

```text
Desired replicas = 3
Actual replicas  = 2

Deployment Controller
        |
        v
Creates replacement Pod
        |
        v
Actual replicas = 3
```

The scheduler chooses a suitable node based on resource availability, constraints, affinity, taints, tolerations, and other scheduling policies.

etcd is a critical distributed key-value store for Kubernetes cluster state. It requires reliable storage and backups.

### Follow-up questions

1. What happens if the API Server is unavailable?
    - Existing workloads may continue running, but management operations and reconciliation can be affected.
2. What is etcd?
    - The key-value store holding Kubernetes cluster state.
3. What does the scheduler do?
    - Selects a suitable node for a Pod that has not yet been scheduled.

</details>

<details>
<summary><strong>9. Pod, ReplicaSet and Deployment</strong></summary>

### Interview-ready answer

- Pod: Smallest deployable Kubernetes unit, containing one or more tightly coupled containers.
- ReplicaSet: Maintains a specified number of matching Pods.
- Deployment: Manages ReplicaSets and supports declarative application updates and rollbacks.

### Visual example

```text
Deployment
    |
    v
ReplicaSet
    |
    +------ Pod 1
    |
    +------ Pod 2
    |
    +------ Pod 3
```

### Example Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: task-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: task-api
  template:
    metadata:
      labels:
        app: task-api
    spec:
      containers:
        - name: task-api
          image: task-api:1.0
          ports:
            - containerPort: 8080
```

### Follow-up questions

1. Can a Pod contain multiple containers?
    - Yes, for tightly coupled containers such as an application and a sidecar.
2. Why use a Deployment instead of creating Pods manually?
    - Deployment manages replica state, rolling updates, and rollback.
3. What is a sidecar?
    - A supporting container running alongside the primary application container.

</details>

<details>
<summary><strong>10. Kubernetes Service types</strong></summary>

### Interview-ready answer

A Kubernetes Service provides a stable network endpoint for a changing set of Pods.

Common types:

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster access |
| NodePort | Exposes a port on cluster nodes |
| LoadBalancer | Requests an external load balancer integration |
| ExternalName | Maps a service name to an external DNS name |

### Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: task-api-service
spec:
  type: ClusterIP
  selector:
    app: task-api
  ports:
    - port: 80
      targetPort: 8080
```

### Visual example

```text
Client
  |
  v
Service: task-api-service
  |
  +---- Pod 1
  |
  +---- Pod 2
  |
  +---- Pod 3
```

The Service selects Pods using labels.

### Follow-up questions

1. Why is a Service required?
    - Pod IP addresses can change; the Service provides a stable endpoint.
2. ClusterIP vs LoadBalancer?
    - ClusterIP is internal; LoadBalancer exposes the service through an external load-balancing integration.
3. What is Ingress?
    - A resource describing HTTP(S) routing rules, implemented by an Ingress controller. Gateway API is another increasingly used option.

</details>

<details>
<summary><strong>11. ConfigMap and Secret</strong></summary>

### Interview-ready answer

ConfigMaps store non-sensitive configuration. Secrets store sensitive values such as passwords, tokens, and certificates.

Example ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: task-api-config
data:
  SPRING_PROFILES_ACTIVE: prod
  SERVER_PORT: "8080"
```

Example Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: task-api-secret
type: Opaque
stringData:
  DB_PASSWORD: example-password
```

### Deep dive

Mount them as:
- Environment variables.
- Files in a volume.

Important security considerations:
- Kubernetes Secret data is not automatically encrypted merely because it is Base64-encoded.
- Configure encryption at rest.
- Restrict access through RBAC.
- Avoid exposing secrets in logs.
- Consider external secret managers.

For GCP, Secret Manager is often preferable for centralized secret management.

### Follow-up questions

1. Is Base64 encryption?
    - No. It is an encoding.
2. How do you rotate secrets?
    - Use a controlled secret rotation workflow and ensure applications reload or restart appropriately.
3. Should passwords be stored in ConfigMaps?
    - No. Use an appropriate secret-management mechanism.

</details>

<details>
<summary><strong>12. Kubernetes resource requests and limits</strong></summary>

### Interview-ready answer

Requests specify the resources Kubernetes uses when scheduling a Pod.

Limits define resource consumption constraints enforced by the runtime and node.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

### Four-part understanding

**Naive:** Requests are what the application asks for; limits are the maximum allowed.

**Expert:** Poor resource settings can cause scheduling problems, throttling, memory termination, and unstable latency.

**Deep dive**

CPU:
- `500m` means half a CPU core.
- CPU limits can lead to throttling.

Memory:
- Memory limits are enforced differently from CPU limits.
- Exceeding a container's memory limit can cause an OOM kill.

A Java application also needs to account for non-heap memory:
- Metaspace.
- Thread stacks.
- Direct buffers.
- Native libraries.
- JVM overhead.

Do not set `-Xmx` equal to the entire container memory limit.

### Follow-up questions

1. What is CPU throttling?
    - The container is prevented from consuming CPU beyond its configured limit over the enforcement period.
2. What is OOMKilled?
    - The container was terminated due to memory pressure or exceeding its memory limit.
3. How do you tune Java memory in Kubernetes?
    - Measure actual heap and native memory, account for the container budget, and tune JVM flags using production-like tests.

</details>

<details>
<summary><strong>13. Kubernetes liveness, readiness and startup probes</strong></summary>

### Interview-ready answer

These probes serve different purposes.

| Probe | Meaning | Failure behavior |
|---|---|---|
| Liveness | Is the application alive? | Container may be restarted |
| Readiness | Can it receive traffic? | Pod removed from ready endpoints |
| Startup | Has initialization completed? | Protects slow startup from premature probe failures |

### Example

```yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  failureThreshold: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  periodSeconds: 20
```

### Deep dive

For Spring Boot, configure Actuator health groups correctly.

Avoid making liveness depend on every downstream dependency.

For example, if PostgreSQL becomes temporarily unavailable, restarting every application instance may worsen the outage.

Readiness can reflect whether the application can safely serve traffic. Liveness should detect an application that is genuinely unable to recover.

### Follow-up questions

1. Why not use the same endpoint for all probes?
    - Their purposes and failure consequences are different.
2. What happens if readiness fails?
    - The Pod stops receiving normal Service traffic while it is not ready.
3. What if startup takes 90 seconds?
    - Configure a startup probe with a suitable failure threshold and period.

</details>

<details>
<summary><strong>14. Horizontal Pod Autoscaler (HPA)</strong></summary>

### Interview-ready answer

HPA automatically changes the number of Pod replicas based on observed metrics.

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: task-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: task-api
  minReplicas: 3
  maxReplicas: 15
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Four-part understanding

**Naive:** More traffic means Kubernetes can add more application Pods.

**Expert:** HPA uses metrics to adjust replica counts. CPU and memory are common metrics; custom metrics can represent queue depth or request rates.

**Deep dive**

Scaling requires:
- Metrics availability.
- Resource requests.
- Adequate cluster capacity.
- Application startup time.
- Downstream capacity.
- Proper scale-down behavior.

Adding Pods does not automatically add database capacity.

Example:

```text
5 Pods × 20 DB connections = 100 connections

20 Pods × 20 DB connections = 400 connections
```

This can exhaust the database connection budget.

### Follow-up questions

1. HPA vs Cluster Autoscaler?
    - HPA changes Pod replicas; Cluster Autoscaler changes node capacity where supported.
2. Can HPA scale on Kafka lag?
    - Yes, with suitable external or custom metrics integration.
3. Why might scaling fail?
    - Insufficient node capacity, missing metrics, scheduling constraints, or downstream bottlenecks.

</details>

<details>
<summary><strong>15. StatefulSet vs Deployment</strong></summary>

### Interview-ready answer

Deployment is intended primarily for interchangeable, stateless replicas.

StatefulSet is designed for workloads requiring stable identity, ordered operations, and persistent storage association.

### Comparison

| Deployment | StatefulSet |
|---|---|
| Interchangeable Pods | Stable Pod identities |
| General stateless applications | Stateful workloads |
| Flexible replica replacement | Ordered lifecycle options |
| PVC usage possible | Stable storage association |

Example StatefulSet Pod identities:

```text
postgres-0
postgres-1
postgres-2
```

### Follow-up questions

1. Should every database use StatefulSet?
    - No. Managed database services may be operationally safer.
2. Can Deployment use persistent storage?
    - Yes, but stable per-replica identity and storage association are important StatefulSet use cases.
3. What is a PersistentVolumeClaim?
    - A request for storage made by a workload.

</details>

<details>
<summary><strong>16. Kubernetes rolling updates and rollback</strong></summary>

### Interview-ready answer

A rolling update gradually replaces old Pods with new Pods while attempting to maintain availability.

Example:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

### Deep dive

- `maxSurge`: additional Pods allowed above desired replicas during an update.
- `maxUnavailable`: maximum Pods allowed to be unavailable during the update.

Commands:

```bash
kubectl rollout status deployment/task-api

kubectl rollout history deployment/task-api

kubectl rollout undo deployment/task-api
```

### Follow-up questions

1. Rolling vs blue-green?
    - Rolling gradually replaces instances; blue-green switches traffic between two environments.
2. What if the new release is defective?
    - Roll back or halt rollout based on health and error-rate signals.
3. Does Kubernetes rollback fix database schema incompatibility?
    - No. Database migrations need backward-compatible rollout planning.

</details>

<details>
<summary><strong>17. Kubernetes troubleshooting</strong></summary>

### Important commands

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl describe pod task-api-abc
kubectl logs task-api-abc
kubectl logs task-api-abc --previous
kubectl exec -it task-api-abc -- sh
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl top pods
kubectl top nodes
```

### Common Pod states

| State | Possible meaning |
|---|---|
| Pending | Cannot be scheduled or is waiting for resources |
| ImagePullBackOff | Image cannot be pulled |
| CrashLoopBackOff | Container repeatedly crashes |
| OOMKilled | Container was terminated due to memory pressure |
| Running but not Ready | Process runs but readiness check fails |

### Production troubleshooting sequence

1. Check Pod status.
2. Describe the Pod.
3. Inspect current and previous logs.
4. Inspect recent events.
5. Check CPU and memory.
6. Check readiness and liveness probes.
7. Check configuration and secrets.
8. Check network connectivity.
9. Check downstream dependencies.
10. Correlate with deployment and infrastructure changes.

### Follow-up questions

1. What is CrashLoopBackOff?
    - Kubernetes repeatedly attempts to restart a container that exits unsuccessfully.
2. Why use `--previous`?
    - To inspect logs from the previous terminated container instance.
3. What if a Pod is Running but unavailable?
    - Check readiness, service selectors, endpoints, application health, and network policies.

</details>

# Part III — Google Cloud Platform

<details>
<summary><strong>18. Compute Engine vs GKE vs Cloud Run</strong></summary>

### Interview-ready answer

These services provide different compute models.

| Service | Model | Best suited for |
|---|---|---|
| Compute Engine | Virtual machines | OS-level control and custom infrastructure |
| GKE | Managed Kubernetes | Container orchestration and complex workloads |
| Cloud Run | Managed container platform | Stateless HTTP services and event-driven workloads |

### Four-part understanding

**Naive:** Compute Engine gives you a machine; GKE manages container workloads; Cloud Run runs containers without requiring you to manage a Kubernetes cluster.

**Expert:** Select based on operational control, scaling behavior, workload characteristics, and team expertise.

**Deep dive**

Cloud Run:
- Managed container execution.
- Request-driven autoscaling.
- Configurable concurrency.
- Revision-based deployment.
- Supports HTTP and event-driven workloads.

GKE:
- Kubernetes APIs.
- Greater orchestration flexibility.
- Workload and node-pool control.
- More operational responsibilities than Cloud Run.

Compute Engine:
- VM-level control.
- Custom OS and runtime configuration.
- More infrastructure management.

### Follow-up questions

1. Why choose GKE over Cloud Run?
    - Kubernetes-specific capabilities, complex workloads, cluster-level control, or organizational platform requirements.
2. Why choose Cloud Run?
    - Simpler operations for suitable stateless containerized services.
3. Is Cloud Run always cheaper?
    - No. Traffic shape, minimum instances, CPU allocation, concurrency, and execution duration matter.

</details>

<details>
<summary><strong>19. GKE architecture</strong></summary>

### Interview-ready answer

Google Kubernetes Engine is Google's managed Kubernetes service.

It provides Kubernetes control-plane management and integrates with GCP networking, IAM, logging, monitoring, and infrastructure.

### Architecture

```text
             GCP Project
                  |
                  v
               GKE
                  |
         +--------+--------+
         |                 |
         v                 v
     Control Plane      Node Pool
                           |
                   +-------+-------+
                   |       |       |
                   v       v       v
                  Pod     Pod     Pod
```

### Deep dive

Important GKE concepts:
- Standard vs Autopilot.
- Node pools.
- Workload Identity Federation for GKE.
- Cluster networking.
- Persistent storage.
- Autoscaling.
- Cloud Logging and Monitoring.
- Network policies.

Autopilot reduces node-management responsibilities. Standard provides more direct control over nodes and cluster configuration.

### Follow-up questions

1. GKE Standard vs Autopilot?
    - Standard offers more node-level control; Autopilot manages more infrastructure and operational details.
2. How do Pods access GCP services securely?
    - Use Workload Identity Federation for GKE rather than embedding long-lived service-account keys.
3. How do you expose a GKE application externally?
    - Through an appropriate LoadBalancer Service, Ingress, or Gateway API implementation.

</details>

<details>
<summary><strong>20. Google Cloud Load Balancing</strong></summary>

### Interview-ready answer

Cloud Load Balancing distributes traffic across backend services and supports different protocols and network layers.

Common use cases:
- External HTTP(S) traffic.
- Internal service traffic.
- TCP and other network-level traffic.
- Global or regional routing depending on load balancer type.

### Architecture

```text
          Internet
              |
              v
      Cloud Load Balancer
              |
        +-----+-----+
        |           |
        v           v
      GKE         Cloud Run
     Backend       Backend
```

### Follow-up questions

1. Why use a load balancer?
    - Traffic distribution, health checks, availability, and routing.
2. Is a load balancer the same as an API Gateway?
    - No. There is overlap, but gateways provide API-specific policies such as quotas, authentication, and API management.
3. Can one backend service use a load balancer?
    - Yes, if the routing, security, availability, or infrastructure requirements justify it.

</details>

<details>
<summary><strong>21. GCP IAM and service accounts</strong></summary>

### Interview-ready answer

IAM controls who can access which resources and what actions they can perform.

Core concepts:
- Principal.
- Role.
- Permission.
- Resource.
- Policy.

Service accounts provide identities for applications and workloads.

### Deep dive

Use least privilege.

For a GKE workload that accesses BigQuery:
1. Give the workload an appropriate Google Cloud identity.
2. Bind only the necessary BigQuery permissions.
3. Configure Workload Identity Federation for GKE.
4. Avoid embedding service-account JSON keys.

### Follow-up questions

1. Role vs permission?
    - A permission represents an action; a role is a collection of permissions.
2. Why avoid service-account keys?
    - Long-lived credentials can leak and are harder to rotate safely.
3. What is least privilege?
    - Grant only the permissions necessary for the workload.

</details>

<details>
<summary><strong>22. BigQuery</strong></summary>

### Interview-ready answer

BigQuery is a fully managed, serverless analytical data warehouse designed for large-scale analytical queries.

It is optimized for OLAP workloads rather than typical transactional application workloads.

### Architecture

```text
Operational Systems
        |
        v
 Data Ingestion
        |
        v
    BigQuery
        |
   +----+----+
   |         |
   v         v
Reports   Analytics
```

### Deep dive

Important concepts:
- Datasets.
- Tables.
- Partitioning.
- Clustering.
- External tables.
- Materialized views.
- Slots and query execution.
- Cost optimization.

Partitioning example:

```sql
CREATE TABLE analytics.orders
PARTITION BY DATE(created_at)
CLUSTER BY customer_id
AS
SELECT * FROM staging.orders;
```

Partitioning reduces scanned data when queries filter on the partition column.

Clustering organizes data to improve relevant filtering and query efficiency.

### Follow-up questions

1. BigQuery vs PostgreSQL?
    - BigQuery is designed for analytics; PostgreSQL is commonly used for transactional workloads.
2. Partitioning vs clustering?
    - Partitioning divides data into partitions; clustering organizes data within partitions or tables around selected columns.
3. How do you reduce BigQuery cost?
    - Filter partitions, select only required columns, avoid unnecessary scans, and use appropriate materialization.

</details>

<details>
<summary><strong>23. Cloud Storage</strong></summary>

### Interview-ready answer

Google Cloud Storage is an object storage service used for files, backups, media, data lakes, and unstructured data.

### Deep dive

Important concepts:
- Buckets.
- Objects.
- Object generations.
- Storage classes.
- Lifecycle rules.
- IAM and access controls.
- Retention policies.
- Versioning.

Common storage classes:
- Standard.
- Nearline.
- Coldline.
- Archive.

Select a class based on access frequency, retention, retrieval cost, and operational requirements.

### Follow-up questions

1. Cloud Storage vs Persistent Disk?
    - Cloud Storage is object storage; Persistent Disk is block storage.
2. How do you protect objects?
    - IAM, uniform bucket-level access, retention controls, versioning, and encryption.
3. How do you reduce storage costs?
    - Lifecycle policies and suitable storage classes.

</details>

<details>
<summary><strong>24. Pub/Sub</strong></summary>

### Interview-ready answer

Google Cloud Pub/Sub is a managed messaging service for asynchronous event distribution.

Publishers send messages to topics. Subscribers receive messages through subscriptions.

### Architecture

```text
Producer
   |
   v
 Pub/Sub Topic
   |
   +---------+
   |         |
   v         v
Subscription A  Subscription B
   |                |
   v                v
Consumer A       Consumer B
```

### Deep dive

Important concepts:
- Topics.
- Subscriptions.
- Push and pull delivery.
- Acknowledgment deadlines.
- Redelivery.
- Dead-letter topics.
- Ordering keys.
- Retention.
- Exactly-once delivery options and their limitations.

A subscriber should acknowledge only after required processing is complete.

Even with stronger delivery guarantees, application-level idempotency remains important.

### Follow-up questions

1. Pub/Sub vs Kafka?
    - Pub/Sub is a managed cloud messaging service; Kafka offers a log-based event streaming platform with explicit partitions, offsets, and retention controls.
2. What happens if a subscriber does not acknowledge?
    - The message can be redelivered after the acknowledgment deadline.
3. How do you handle duplicates?
    - Use event IDs, idempotent processing, and durable deduplication.

</details>

<details>
<summary><strong>25. Cloud SQL</strong></summary>

### Interview-ready answer

Cloud SQL is a managed relational database service supporting engines such as PostgreSQL, MySQL, and SQL Server.

It handles much of the operational work involved in database hosting.

### Deep dive

Important considerations:
- Instance sizing.
- High availability.
- Automated backups.
- Read replicas.
- Private IP connectivity.
- Connection limits.
- Maintenance.
- Disaster recovery.

For a Spring Boot service, connection pools must be sized against the total connection budget across all replicas.

Example:

```text
Application replicas = 10
Hikari maximum pool  = 20

Potential application connections = 200
```

Do not assume the database can safely support this number without checking its capacity and other clients.

### Follow-up questions

1. Cloud SQL vs BigQuery?
    - Cloud SQL is relational transactional storage; BigQuery is analytical data warehousing.
2. How do you handle database failover?
    - Use HA configuration, application retry/reconnection, and transaction-safe recovery.
3. How do you avoid connection exhaustion?
    - Pool tuning, workload limits, query optimization, and connection proxies where appropriate.

</details>

<details>
<summary><strong>26. Cloud Composer and Airflow</strong></summary>

### Interview-ready answer

Cloud Composer is a managed Apache Airflow service used to orchestrate workflows.

Airflow uses DAGs to represent task dependencies and execution order.

### Example DAG concept

```text
Extract Data
     |
     v
Validate Data
     |
     v
Transform Data
     |
     v
Load BigQuery
     |
     v
Generate Report
```

### Deep dive

Important concepts:
- DAG.
- Task.
- Operator.
- Sensor.
- Scheduler.
- Executor.
- Worker.
- XCom.
- Retries.
- Backfill.
- Catchup.

Airflow orchestrates tasks; it is not generally the best tool for processing every individual streaming event.

For large-scale data processing, delegate actual computation to services such as Dataflow, Dataproc, or BigQuery.

### Follow-up questions

1. Airflow vs Kafka?
    - Airflow orchestrates workflows; Kafka transports and retains event streams.
2. What is a DAG?
    - A directed acyclic graph defining task dependencies.
3. How do you make tasks reliable?
    - Idempotent task design, retries, clear dependency handling, and monitoring.

</details>

<details>
<summary><strong>27. Dataproc</strong></summary>

### Interview-ready answer

Google Cloud Dataproc is a managed service for running open-source data processing frameworks such as Apache Spark and Hadoop.

It is useful when an organization needs managed Spark or Hadoop processing.

### Architecture

```text
Cloud Storage
      |
      v
  Dataproc
      |
      v
 Spark Processing
      |
      v
BigQuery / Cloud Storage
```

### Deep dive

Use Dataproc for:
- PySpark batch jobs.
- ETL.
- Existing Hadoop workloads.
- Spark-based transformations.

Compare it with Dataflow:
- Dataproc is useful for Spark/Hadoop workloads.
- Dataflow is a managed Apache Beam execution service for batch and streaming pipelines.

### Follow-up questions

1. Dataproc vs BigQuery?
    - Dataproc runs distributed processing frameworks; BigQuery provides managed analytical SQL processing.
2. Dataproc vs Dataflow?
    - They serve different processing models and operational needs.
3. How do you optimize Spark?
    - Partitioning, avoiding skew, appropriate shuffle behavior, memory tuning, and efficient file formats.

</details>

<details>
<summary><strong>28. Dataflow</strong></summary>

### Interview-ready answer

Dataflow is Google's managed service for executing Apache Beam pipelines for batch and streaming processing.

### Deep dive

Important concepts:
- Pipeline.
- PCollection.
- Transform.
- Windowing.
- Watermarks.
- Triggers.
- Event time.
- Processing time.
- State and timers.

Example:

```text
Pub/Sub
   |
   v
Dataflow
   |
   +-- Parse
   |
   +-- Validate
   |
   +-- Transform
   |
   v
BigQuery
```

### Follow-up questions

1. Dataflow vs Dataproc?
    - Dataflow executes Apache Beam pipelines; Dataproc provides managed Spark/Hadoop environments.
2. What is a watermark?
    - A signal estimating the progress of event-time processing.
3. What is windowing?
    - Grouping streaming events into time-based or other logical windows.

</details>

<details>
<summary><strong>29. Memorystore</strong></summary>

### Interview-ready answer

Google Cloud Memorystore provides managed in-memory data stores, including Redis-compatible and Valkey offerings depending on product configuration.

It can be used for:
- Caching.
- Session data.
- Rate limiting.
- Frequently accessed application state.
- Certain transient coordination use cases.

### Deep dive

Important considerations:
- Availability and replication.
- Network connectivity.
- Memory sizing.
- Eviction policies.
- TTL.
- Hot keys.
- Failover.
- Persistence characteristics of the selected offering.

Do not treat a cache as the sole authoritative store for critical business data unless the service and persistence design explicitly support that requirement.

### Follow-up questions

1. Memorystore vs Cloud SQL?
    - In-memory access vs relational persistence.
2. What if the cache is unavailable?
    - Fallback carefully and protect the database from a sudden cache-miss storm.
3. How do you handle hot keys?
    - Replication or partitioning strategies, request coalescing, and caching at multiple levels where appropriate.

</details>

<details>
<summary><strong>30. GCP networking</strong></summary>

### Interview-ready answer

Google Cloud networking provides connectivity and traffic control between cloud resources and external systems.

Important concepts:
- VPC.
- Subnets.
- Routes.
- Firewall rules.
- Cloud NAT.
- Private Service Connect.
- VPN.
- Cloud Interconnect.
- DNS.
- Load balancing.

### Deep dive

A VPC is a logically isolated network in Google Cloud.

Subnets are regional resources.

Private connectivity allows services to communicate without exposing everything publicly.

For a production architecture:
- Keep databases on private networking.
- Restrict inbound and outbound access.
- Use appropriate service identities.
- Apply firewall rules and network policies.
- Monitor network flow and latency.

### Follow-up questions

1. VPC vs subnet?
    - A VPC is the network boundary; subnets provide IP ranges within it.
2. Why use Cloud NAT?
    - To allow private resources to initiate outbound internet connections without requiring public IPs.
3. Why use Private Service Connect?
    - To access supported services privately through controlled endpoints.

</details>

<details>
<summary><strong>31. Cloud Logging and Monitoring</strong></summary>

### Interview-ready answer

Cloud Logging collects logs, while Cloud Monitoring provides metrics, dashboards, and alerting.

They help observe application and infrastructure behavior.

### Deep dive

For a Spring Boot service, monitor:
- Request rate.
- Error rate.
- Latency percentiles.
- JVM heap.
- Garbage collection.
- Thread pools.
- Database pool usage.
- Kafka lag.
- Pod restarts.
- CPU and memory.
- Dependency availability.

Use distributed tracing to correlate requests across services.

A useful production dashboard should connect symptoms to likely causes.

### Follow-up questions

1. Logs vs metrics vs traces?
    - Logs describe events, metrics quantify behavior, traces show request paths across components.
2. What is an SLO?
    - A measurable target for service reliability or performance.
3. How do you reduce alert fatigue?
    - Alert on user-impacting symptoms, use actionable thresholds, and group correlated alerts.

</details>

## Part IV — Production Scenarios

<details>
<summary><strong>32. Application works locally but fails in Kubernetes</strong></summary>

### Possible causes

- Incorrect environment variables.
- Missing ConfigMap or Secret.
- Wrong image architecture.
- Port mismatch.
- Readiness probe failure.
- Insufficient CPU or memory.
- DNS or network restrictions.
- Incorrect database connectivity.
- Different runtime profile.

### Troubleshooting approach

```text
Pod Status
    |
    v
Container Logs
    |
    v
Configuration
    |
    v
Network Connectivity
    |
    v
Resource Limits
    |
    v
Health Probes
    |
    v
Dependency Health
```

Senior-level answer: compare the runtime environment, image, configuration, resource constraints, and network policies rather than assuming the code is defective.

</details>

<details>
<summary><strong>33. Kubernetes scales from 5 Pods to 20 Pods, but PostgreSQL fails</strong></summary>

### Problem

Each Pod has a connection pool of 20.

```text
5 Pods  × 20 = 100 connections
20 Pods × 20 = 400 connections
```

The database may exhaust its connection capacity.

### Solution

- Set a realistic connection budget.
- Reduce per-Pod pool sizes.
- Use connection pooling or a proxy where appropriate.
- Optimize slow queries.
- Apply backpressure.
- Scale database capacity where necessary.
- Monitor active, idle, and waiting connections.

Do not blindly increase the database connection limit.

</details>

<details>
<summary><strong>34. Java container repeatedly gets OOMKilled</strong></summary>

### Possible causes

- Heap too large.
- Native memory growth.
- Excessive thread creation.
- Direct-buffer usage.
- Memory leak.
- Large temporary allocations.

### Investigation

```bash
kubectl describe pod task-api-abc

kubectl logs task-api-abc --previous
```

Inside an accessible running container:

```bash
jcmd <pid> VM.flags
jcmd <pid> GC.heap_info
jcmd <pid> Thread.print
```

Use heap dumps, JFR, GC logs, and native-memory diagnostics where supported.

Ensure:

```text
JVM heap
+ Metaspace
+ Thread stacks
+ Direct buffers
+ Native libraries
+ Other process memory
< Container memory budget
```

</details>

<details>
<summary><strong>35. Deployment causes production errors</strong></summary>

### Response

1. Confirm user impact.
2. Check deployment timeline and metrics.
3. Compare the new and previous versions.
4. Inspect application logs and traces.
5. Roll back or disable the faulty feature if necessary.
6. Validate database migration compatibility.
7. Monitor recovery.
8. Perform root-cause analysis.

Avoid debugging a major outage while leaving users exposed to a known bad release when rollback is safe.

</details>

<details>
<summary><strong>36. Kafka consumer lag grows after a GKE deployment</strong></summary>

### Possible causes

- Consumer processing became slower.
- CPU throttling.
- Insufficient consumer replicas.
- Database bottleneck.
- Rebalance activity.
- Downstream API latency.
- Partition count limiting parallelism.

### Investigation

- Inspect consumer lag by partition.
- Check consumer throughput and processing latency.
- Inspect Pod CPU and memory.
- Check database connection pools.
- Review deployment changes.
- Check rebalance frequency.

Scaling consumers beyond the number of partitions does not increase active consumer parallelism for that consumer group.

</details>

<details>
<summary><strong>37. Spring Boot startup takes 90 seconds and Kubernetes restarts it</strong></summary>

### Possible causes

- Slow database initialization.
- Excessive dependency checks.
- Large classpath or initialization workload.
- Slow migrations.
- Incorrect liveness probe timing.
- Resource constraints.

### Solution

- Configure startup probes.
- Measure startup using application startup metrics.
- Identify expensive initialization.
- Avoid unnecessary synchronous startup calls.
- Ensure readiness is not reported prematurely.
- Tune resource requests and limits.

Do not simply increase liveness delays indefinitely; first understand why startup is slow.

</details>

# Part V — Senior-Level Interview Follow-ups

<details>
<summary><strong>38. How do you deploy a zero-downtime Spring Boot application?</strong></summary>

A reasonable approach:

1. Run multiple application replicas.
2. Use readiness checks.
3. Deploy a new version gradually.
4. Stop routing traffic to terminating Pods.
5. Allow in-flight requests to complete.
6. Use graceful shutdown.
7. Ensure database changes remain backward compatible.
8. Monitor error rate and latency during rollout.

Spring Boot supports graceful shutdown configuration:

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

Zero downtime is an end-to-end property, not something Kubernetes guarantees by itself.

</details>

<details>
<summary><strong>39. How do you secure a Kubernetes workload?</strong></summary>

- Run as non-root.
- Apply least-privilege RBAC.
- Use appropriate workload identities.
- Restrict network access.
- Use Secrets or an external secret manager.
- Scan container images.
- Keep base images patched.
- Apply Pod Security controls.
- Avoid privileged containers.
- Audit access and changes.

</details>

<details>
<summary><strong>40. How would you design a GCP architecture for a Spring Boot microservice?</strong></summary>

Example:

```text
               Users
                 |
                 v
        Cloud Load Balancing
                 |
                 v
          GKE / Cloud Run
                 |
        +--------+--------+
        |                 |
        v                 v
     Cloud SQL         Memorystore
        |
        v
   Transaction Data

Spring Boot Service
        |
        v
      Pub/Sub
        |
        v
  Async Consumers

Cloud Logging + Monitoring
        |
        v
   Dashboards / Alerts

Secret Manager
        |
        v
 Application Credentials
```

The exact choice between GKE and Cloud Run depends on workload characteristics and operational needs. This is a reference architecture, not a mandatory technology stack.

</details>

## 41. Senior-level mistakes to avoid

- Treating Docker as a virtual machine.
- Running containers as root without justification.
- Embedding credentials in images.
- Using Kubernetes for every small application.
- Confusing Deployment and StatefulSet.
- Confusing liveness and readiness.
- Setting Java heap equal to container memory.
- Ignoring database connections when scaling Pods.
- Assuming HPA automatically scales every dependency.
- Assuming Kubernetes provides application-level high availability by itself.
- Using service-account keys when workload identity is available.
- Treating BigQuery as a transactional replacement for PostgreSQL.
- Using Airflow as a streaming event processor.
- Treating Pub/Sub and Kafka as identical systems.

## 42. Final interview checklist

- [ ] Docker images, containers, and layers.
- [ ] Dockerfile and multi-stage builds.
- [ ] Container networking and volumes.
- [ ] Kubernetes architecture.
- [ ] Pods, ReplicaSets, Deployments.
- [ ] Services, Ingress, Gateway.
- [ ] ConfigMaps and Secrets.
- [ ] Requests and limits.
- [ ] Liveness, readiness, startup probes.
- [ ] HPA and cluster scaling.
- [ ] StatefulSet and persistent storage.
- [ ] Rolling updates and rollback.
- [ ] Kubernetes troubleshooting.
- [ ] Compute Engine vs GKE vs Cloud Run.
- [ ] GKE architecture and workload identity.
- [ ] GCP IAM and networking.
- [ ] BigQuery, Cloud Storage, Cloud SQL.
- [ ] Pub/Sub and Memorystore.
- [ ] Composer, Dataproc, and Dataflow.
- [ ] Cloud Logging and Monitoring.
- [ ] Production deployment and incident scenarios.

**Final principle:** A senior engineer should understand the complete lifecycle: build the application, package it, deploy it, secure it, scale it, observe it, troubleshoot it, and recover it when something fails.
