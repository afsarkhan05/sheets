# 18 — Data Platform: Snowflake, BigQuery, Dataproc & Pub/Sub

<details>
<summary><strong>Q1. Explain Snowflake architecture: storage, compute and cloud services.</strong></summary>

### 1. Naive explanation

Snowflake keeps your data in one shared storage area and lets you spin up as many independent compute clusters as you want to read it, with a brain on top that coordinates everything.

### 2. Deep technical understanding

| Layer | Role |
|---|---|
| Storage | Data stored in compressed columnar micro-partitions in cloud object storage |
| Compute | Virtual warehouses that run queries, independent from each other |
| Cloud services | Metadata, query optimizer, authentication, access control, transaction management |

- Storage and compute scale and are billed separately.
- Multiple warehouses can query the same data without contending for resources.
- Warehouses can suspend when idle, so compute cost stops.

### 3. Interview-ready answer

Snowflake separates storage, compute and services. That lets teams isolate workloads on separate warehouses, scale compute independently, and pay for compute only while it runs.

### Follow-up questions

**Q: What is the benefit of separating compute from storage?**

Workloads (ETL, BI, data science) can run concurrently without slowing each other, and each can be sized and paused independently.

</details>

<details>
<summary><strong>Q2. Virtual warehouses: sizing, scaling and cost control.</strong></summary>

### 1. Naive explanation

A warehouse is a rented set of compute machines. Bigger ones finish heavy queries faster, more of them handle more users at once, and you pay while they run.

### 2. Deep technical understanding

- Sizes (XS, S, M, L ...) roughly double compute and credit consumption at each step.
- Scale up (larger size) helps complex or large queries. Scale out (multi-cluster warehouse) helps many concurrent queries.
- Auto-suspend and auto-resume avoid paying for idle time. Set a short auto-suspend, balanced against cache loss on resume.
- Result cache returns identical repeated queries without using compute for a limited period, and a warehouse's local cache speeds repeated scans.
- Cost controls: resource monitors, separate warehouses per workload, right-sizing, and query tagging.

### 3. Interview-ready answer

I size by workload, scale up for heavy queries and out for concurrency, keep auto-suspend short, separate workloads by warehouse, and use resource monitors for guardrails.

### Follow-up questions

**Q: Query is slow, should you always upsize the warehouse?**

No. First check pruning, spilling to disk, and query design. Upsizing helps only if the query is compute bound.

</details>

<details>
<summary><strong>Q3. What are micro-partitions, pruning and clustering keys in Snowflake?</strong></summary>

### 1. Naive explanation

Snowflake cuts tables into many small blocks and remembers the minimum and maximum value in each block, so a query can skip blocks that cannot contain what it wants.

### 2. Deep technical understanding

- Data is automatically divided into contiguous micro-partitions, with per-column metadata such as min and max.
- Pruning skips partitions that cannot match a filter. Good pruning means scanning a small fraction of partitions.
- Natural ordering (for example by load date) already gives good pruning on that column.
- For large tables where filters hit poorly ordered columns, define a clustering key. Automatic clustering maintains it and consumes credits.
- Inspect with clustering information functions and the query profile (partitions scanned versus total).

### 3. Interview-ready answer

Performance depends on pruning. I check partitions scanned in the query profile and add a clustering key only on large tables with selective filters where pruning is poor, weighing the maintenance cost.

### Follow-up questions

**Q: Why not cluster every table?**

Reclustering costs credits and only pays off on large tables with consistent, selective filter columns.

</details>

<details>
<summary><strong>Q4. Time Travel, zero-copy cloning, Streams and Tasks.</strong></summary>

### 1. Naive explanation

Time Travel lets you query or restore data as it was earlier. Cloning copies a table instantly without duplicating storage. Streams record what changed, and Tasks run SQL on a schedule.

### 2. Deep technical understanding

- Time Travel: query or restore past data within a retention period (default one day, longer on higher editions). After it comes Fail-safe, a recovery period handled by Snowflake, not for user queries.
- Zero-copy clone: a metadata operation. Storage grows only as the clone or source changes.
- Stream: tracks inserts, updates and deletes on a table (change data capture) with an offset consumed by the next DML.
- Task: scheduled or dependent SQL, often triggered when a stream has data.
- Dynamic tables are a declarative alternative for incremental transformations.

### 3. Interview-ready answer

I use Time Travel for recovery from mistakes, cloning for dev and test copies, and Streams with Tasks (or dynamic tables) for incremental pipelines.

### Follow-up questions

**Q: Does cloning double the storage cost?**

No. Clones share the underlying micro-partitions until data diverges.

</details>

<details>
<summary><strong>Q5. How do you load data into Snowflake: COPY, Snowpipe and handling failures?</strong></summary>

### 1. Naive explanation

You put files in a staging area and tell Snowflake to load them, either in a batch or automatically as files arrive.

### 2. Deep technical understanding

- Bulk: `COPY INTO table FROM @stage` using a warehouse. Files around 100–250 MB compressed load efficiently, so avoid tiny files.
- Snowpipe: continuous, serverless loading triggered by cloud storage events. Snowpipe Streaming ingests rows with lower latency.
- Load metadata prevents reloading the same file within the tracking window.
- Error handling: `ON_ERROR` options (`ABORT_STATEMENT`, `CONTINUE`, `SKIP_FILE`), `VALIDATE`, and copy history views for diagnosis.
- Design loads to be idempotent and keep raw data before transformation.

### 3. Interview-ready answer

I use COPY for scheduled batches and Snowpipe for continuous arrival, size files sensibly, choose an explicit error policy, and monitor load history so failures are visible.

### Follow-up questions

**Q: What happens if the same file is delivered twice?**

Load metadata normally skips it, but renamed or re-exported files can load again, so keep a business-key dedupe step.

</details>

<details>
<summary><strong>Q6. Explain BigQuery architecture and its pricing models.</strong></summary>

### 1. Naive explanation

BigQuery is a serverless warehouse: you submit SQL, Google spreads the work across a huge pool of machines, and you do not manage clusters.

### 2. Deep technical understanding

- Storage is columnar (Capacitor format) on Google's distributed file system. Compute runs on a distributed engine (Dremel) using slots.
- Storage and compute are separate, and a fast internal network shuffles data between stages.
- Pricing: on-demand (billed by bytes scanned) or capacity-based (reserved slots through editions). Storage is billed separately.
- Because cost depends on bytes scanned, query design directly drives cost.

### 3. Interview-ready answer

BigQuery is serverless with separated storage and compute. I control cost and speed by scanning fewer bytes: select only needed columns, filter on partitions, and consider slot reservations for predictable heavy workloads.

### Follow-up questions

**Q: How do you estimate the cost of a query before running it?**

Use a dry run, which reports bytes that would be processed.

</details>

<details>
<summary><strong>Q7. BigQuery partitioning versus clustering, and cost optimization.</strong></summary>

### 1. Naive explanation

Partitioning splits the table into labeled folders, usually by date, so a query reads only the relevant folders. Clustering sorts data inside them so even less is read.

### 2. Deep technical understanding

- Partition by a date or timestamp column, ingestion time, or an integer range. Filtering on the partition column prunes partitions and the cost is known up front.
- Clustering sorts storage by up to four columns, improving filters and aggregations on those columns.
- Use both together: partition by date, cluster by commonly filtered columns.
- Require a partition filter on large tables to prevent accidental full scans.
- Avoid `SELECT *`. Use materialized views or summary tables for repeated heavy queries.
- Too many tiny partitions hurts. Choose partition granularity to match data volume.

### 3. Interview-ready answer

I partition by time, cluster by frequent filter columns, enforce partition filters, select only needed columns, and precompute repeated aggregations.

### Follow-up questions

**Q: Does `LIMIT` reduce cost?**

Not for on-demand billing on non-clustered scans, because the bytes read are still charged.

</details>

<details>
<summary><strong>Q8. Batch versus streaming ingestion into BigQuery.</strong></summary>

### 1. Naive explanation

Batch loads files periodically in big chunks. Streaming sends rows continuously so they are queryable within seconds.

### 2. Deep technical understanding

- Load jobs from Cloud Storage are efficient for batches and typically have no ingestion charge.
- The Storage Write API is the recommended streaming path, with options for exactly-once semantics.
- Pub/Sub BigQuery subscriptions can write messages directly without custom code.
- Streaming costs more and data in the streaming buffer has some limitations for modification.
- Choose by freshness need. Many "real-time" dashboards are fine with micro-batches.

### 3. Interview-ready answer

I default to batch loads for cost and simplicity, and use the Storage Write API or Pub/Sub subscriptions where seconds-level freshness is a real requirement, designing for deduplication either way.

### Follow-up questions

**Q: How do you handle duplicates in streaming?**

Include a unique event id and deduplicate in a downstream query or merge step, since delivery upstream is at-least-once.

</details>

<details>
<summary><strong>Q9. Dataproc and Spark: partitions, shuffles and data skew.</strong></summary>

### 1. Naive explanation

Spark splits data into pieces processed in parallel. Moving data between machines (a shuffle) is expensive, and one oversized piece can hold up the whole job.

### 2. Deep technical understanding

- Dataproc runs managed Spark and Hadoop. Prefer ephemeral job-scoped clusters, autoscaling, or Dataproc Serverless, and keep data in Cloud Storage rather than HDFS.
- Partitions: aim for moderately sized partitions (often around 100–200 MB), tuned with `repartition` or `coalesce`.
- Shuffles occur on joins, groupBy and repartition. Minimize them and broadcast small tables in joins.
- Skew: a few keys hold most data. Mitigate with salting, broadcast joins, filtering hot keys, or adaptive query execution.
- Use cheaper preemptible or spot workers for fault-tolerant stages.

### 3. Interview-ready answer

I reduce shuffles, size partitions sensibly, handle skewed keys with salting or broadcast, and run ephemeral right-sized clusters with data in object storage.

### Follow-up questions

**Q: A Spark job has one task running much longer than the rest. What is it?**

Likely data skew on a key, so one partition is far larger than the others.

</details>

<details>
<summary><strong>Q10. Pub/Sub versus Kafka.</strong></summary>

### 1. Naive explanation

Both move messages between systems. Pub/Sub is a fully managed service with little to tune. Kafka is a log you control closely, with partitions and offsets.

### 2. Deep technical understanding

| | Pub/Sub | Kafka |
|---|---|---|
| Model | Topics and subscriptions, per-message ack | Partitioned log, consumer offsets |
| Ordering | Ordering keys (optional) | Per partition |
| Replay | Seek by time, snapshots, retention | Re-read from any offset within retention |
| Operations | Fully managed, global | Self-managed or managed distributions |
| Control | Less tuning | More control over partitions, throughput, consumers |

- Pub/Sub delivery is at-least-once by default, with an exactly-once option for pull subscriptions in a region. Make consumers idempotent regardless.
- Dead-letter topics and acknowledgement deadlines handle failures.

### 3. Interview-ready answer

I choose Pub/Sub for managed, elastic messaging inside GCP with low operational effort, and Kafka when I need partition-level ordering, replay semantics, a rich ecosystem or fine-grained control.

### Follow-up questions

**Q: How do you get ordering in Pub/Sub?**

Publish with an ordering key and enable message ordering on the subscription. Ordering applies per key.

</details>

<details>
<summary><strong>Q11. How do you make data pipelines idempotent and handle backfills?</strong></summary>

### 1. Naive explanation

A pipeline is idempotent if running it twice leaves the same result as running it once. That makes retries and reruns safe.

### 2. Deep technical understanding

- Process by partition or time window and overwrite that window deterministically, or use `MERGE` on a business key.
- Keep an immutable raw layer so any derived layer can be rebuilt.
- Track checkpoints or watermarks, and handle late-arriving data with a lookback window.
- Deduplicate on a stable key.
- Backfills run as separate parameterized runs over a date range, throttled so they do not starve regular loads.
- Avoid appending without a uniqueness guard.

### 3. Interview-ready answer

I design each step to be deterministic for a given input window, use merge or partition overwrite, retain raw data, and run backfills as bounded, parameterized reruns.

### Follow-up questions

**Q: How do you handle late data?**

Reprocess a trailing window (for example the last few days) on each run, or use event-time windows with allowed lateness.

</details>

<details>
<summary><strong>Q12. Snowflake versus BigQuery: when would you pick which?</strong></summary>

### 1. Naive explanation

Both are cloud data warehouses. The choice usually depends on your cloud, workload pattern and how much tuning control you want.

### 2. Deep technical understanding

- Cost model: Snowflake bills warehouse compute time plus storage. BigQuery bills bytes scanned or reserved slots plus storage.
- Operations: BigQuery is serverless with fewer knobs. Snowflake gives explicit warehouse sizing and isolation.
- Cloud: BigQuery is GCP-native and integrates with Pub/Sub, Dataflow and Looker. Snowflake runs across major clouds.
- Both support semi-structured data, data sharing and strong security features.
- Choose based on existing cloud footprint, concurrency isolation needs, cost predictability and team skills, then test with representative queries.

### 3. Interview-ready answer

There is no universal winner. I decide from the cloud ecosystem, workload mix, cost model fit and governance needs, and validate with a proof of concept on real queries.

### Follow-up questions

**Q: Which is cheaper?**

It depends on usage patterns. Spiky ad hoc scans may favor one model, steady heavy workloads another, so measure.

</details>

<details>
<summary><strong>Q13. Data modelling: star versus snowflake schema, and slowly changing dimensions.</strong></summary>

### 1. Naive explanation

A star schema has a central table of facts (events, amounts) surrounded by descriptive dimension tables (customer, product, date). SCDs describe how to keep history when dimension values change.

### 2. Deep technical understanding

- Fact table grain must be defined first, for example one row per order line.
- Star: denormalized dimensions, simpler and fast joins. Snowflake schema: normalized dimensions, less duplication but more joins.
- Surrogate keys decouple the warehouse from source keys.
- SCD Type 1 overwrites. Type 2 adds a new row with effective dates and a current flag, preserving history. Type 3 keeps a previous-value column.
- Columnar warehouses tolerate wide denormalized tables, and BigQuery supports nested and repeated fields.

### 3. Interview-ready answer

I define the grain, build star schemas for analytics, use surrogate keys, and apply SCD Type 2 where historical accuracy matters.

### Follow-up questions

**Q: When is Type 2 required?**

When reports must reflect attribute values as they were at the time of the event, such as a customer's region at purchase.

</details>

<details>
<summary><strong>Q14. How do you handle failures in Cloud Composer and Airflow DAGs?</strong></summary>

### 1. Naive explanation

Make each task safe to retry, notify someone when it really fails, and make sure rerunning an old date does not corrupt data.

### 2. Deep technical understanding

- Composer is managed Apache Airflow on GCP.
- Configure `retries`, `retry_delay` and exponential backoff, and `on_failure_callback` or alerting for terminal failures.
- Tasks must be idempotent, parameterized by the logical date.
- Sensors should use timeouts and reschedule mode to avoid holding worker slots.
- Keep top-level DAG code light, because the scheduler parses it constantly.
- Pass only small values through XCom, and data through storage.
- Use pools to limit concurrency against a fragile system, and control `catchup` and backfills deliberately.

### 3. Interview-ready answer

I build idempotent, date-parameterized tasks with bounded retries and backoff, alert on final failure, and control concurrency with pools and sensor timeouts.

### Follow-up questions

**Q: Why is heavy code at the top level of a DAG file a problem?**

The scheduler imports it repeatedly, slowing scheduling and potentially hammering external systems.

</details>
