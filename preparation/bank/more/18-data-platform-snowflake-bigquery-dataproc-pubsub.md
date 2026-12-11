
# 18 — Data Platform: Snowflake, BigQuery, Dataproc & Pub/Sub

**Filename:** `18-data-platform-snowflake-bigquery-dataproc-pubsub.md`

**Scope:** 14 senior-level interview topics

---

## Q1. Explain Snowflake architecture: storage, compute, and cloud services.

<details>
<summary>Q1. Explain Snowflake architecture: storage, compute, and cloud services.</summary>

### 1. Interview-ready answer

Snowflake uses a cloud-native architecture with three major layers:

1. **Database storage:** Stores data in compressed, columnar micro-partitions.
2. **Compute:** Virtual warehouses execute queries and data-processing workloads.
3. **Cloud services:** Coordinate authentication, metadata management, query optimization, access control, and infrastructure operations.

The separation of storage and compute allows multiple workloads to access the same data while using independent compute resources.

### 2. Simple explanation

Think of a warehouse:

- Storage is where inventory is kept.
- Compute is the workforce processing orders.
- Cloud services coordinate the operation.

You can increase processing capacity without necessarily moving or duplicating the underlying data.

### 3. Technical deep dive

```text
                Applications / Users
                        |
                        v
               Cloud Services Layer
          Authentication, Metadata, Optimizer
                        |
             +----------+----------+
             |                     |
             v                     v
       Warehouse A           Warehouse B
       ETL workload          BI workload
             |                     |
             +----------+----------+
                        |
                        v
                Cloud Storage Layer
              Compressed Micro-partitions
```

**Storage layer**
- Data is stored in columnar format.
- Snowflake organizes tables into micro-partitions.
- Metadata about these partitions helps eliminate irrelevant data during queries.
- Storage is managed by Snowflake.

**Compute layer**
- Virtual warehouses execute SQL queries and other workloads.
- Warehouses can be independently sized, started, stopped, and scaled.
- Different workloads can use separate warehouses.

**Cloud services layer**
- Handles authentication and authorization.
- Maintains metadata.
- Coordinates query compilation and optimization.
- Manages transactions and infrastructure services.

### 4. Production considerations

- Separate ETL and BI workloads to reduce resource contention.
- Monitor warehouse usage and query history.
- Avoid unnecessarily large warehouses for small workloads.
- Understand that storage, compute, and some cloud-services costs have different billing characteristics.
- Design data retention and access policies deliberately.

### 5. Follow-up questions

1. **Does Snowflake separate storage and compute?** Yes. Independent virtual warehouses access shared managed storage.
2. **Can two warehouses query the same table?** Yes, without requiring separate copies of the table.
3. **Is Snowflake completely serverless?** It manages much of the infrastructure, but users still configure compute warehouses and workload policies.

</details>

---

## Q2. What are Snowflake Virtual Warehouses? How do you control scaling and cost?

<details>
<summary>Q2. What are Snowflake Virtual Warehouses? How do you control scaling and cost?</summary>

### 1. Interview-ready answer

A Snowflake Virtual Warehouse is a compute resource used to execute queries, load data, and perform data transformations.

Warehouse size determines available compute capacity. Snowflake supports scaling approaches such as resizing a warehouse and using multi-cluster warehouses to handle concurrency.

### 2. Simple explanation

A small warehouse is like a small team. A larger warehouse has more processing capacity.

If many users query simultaneously, a multi-cluster warehouse can add compute clusters to handle concurrency.

### 3. Technical deep dive

Two important scaling dimensions:

**Scale up — resize the warehouse**

Increase warehouse size to provide more compute resources for individual workloads.

**Scale out — multi-cluster warehouse**

Add clusters to handle more concurrent queries.

```text
                 BI Workload
                     |
              Multi-cluster WH
                /         \
           Cluster 1   Cluster 2
                \         /
                 Shared Data
```

Useful controls include:

- Auto-suspend: Stop an idle warehouse.
- Auto-resume: Start it when work arrives.
- Resource monitors: Monitor or restrict credit consumption.
- Workload-specific warehouses: Separate ingestion, transformation, and reporting.
- Query monitoring: Identify expensive or inefficient SQL.

### 4. Production considerations

A larger warehouse is not automatically the best solution for every slow query.

First investigate:
- Query plan and scan volume.
- Join strategy.
- Data pruning.
- Concurrency and queueing.
- Warehouse utilization.
- Whether the workload is CPU-, memory-, or I/O-intensive.

Use auto-suspend and appropriate warehouse sizes to avoid paying for idle compute.

### 5. Follow-up questions

1. **Scale up vs scale out?** Scale up increases compute capacity; scale out adds clusters for concurrency.
2. **Does a larger warehouse always reduce query cost?** No. It may finish faster but consume credits at a higher rate.
3. **How do you isolate ETL and BI?** Use separate warehouses with independent sizing and workload policies.

</details>

---

## Q3. Explain Snowflake micro-partitions, clustering, and partition pruning.

<details>
<summary>Q3. Explain Snowflake micro-partitions, clustering, and partition pruning.</summary>

### 1. Interview-ready answer

Snowflake automatically organizes table data into immutable, compressed micro-partitions.

Each micro-partition contains metadata such as minimum and maximum values for columns. Snowflake uses this metadata to eliminate partitions that cannot contain matching rows.

This optimization is called **micro-partition pruning**.

Clustering describes how closely related values are grouped across micro-partitions. A suitable clustering strategy can improve pruning for large tables with certain query patterns.

### 2. Simple explanation

Imagine a table containing ten years of orders.

If a query requests only orders from 2026, Snowflake should avoid scanning partitions that contain only older dates.

This is pruning.

### 3. Technical deep dive

```sql
SELECT *
FROM orders
WHERE order_date >= '2026-01-01'
  AND order_date <  '2027-01-01';
```

If micro-partition metadata indicates that a partition contains dates only from 2023, Snowflake can skip it.

**Clustering**

For a very large table frequently filtered by date and region, clustering can improve data organization.

```sql
ALTER TABLE orders
CLUSTER BY (order_date, region);
```

Snowflake can also automatically manage clustering in supported configurations.

### 4. Production considerations

- Do not add clustering keys to every table.
- Evaluate query patterns and table size first.
- Monitor clustering depth and query pruning.
- Consider the maintenance and compute cost of reclustering.
- Avoid unnecessary clustering on columns with poor filtering value.

The objective is not to minimize the number of partitions at any cost. It is to reduce unnecessary scanning for important workloads.

### 5. Follow-up questions

1. **Does Snowflake use traditional indexes like PostgreSQL?** Its core table-storage optimization relies heavily on micro-partition metadata and pruning rather than conventional user-managed B-tree indexes.
2. **What is clustering depth?** A measure used to assess how well data is clustered across micro-partitions.
3. **When should you cluster?** When a large table has recurring selective filters and automatic organization is not providing adequate pruning.

</details>

---

## Q4. Explain Snowflake Time Travel, zero-copy cloning, Streams, and Tasks.

<details>
<summary>Q4. Explain Snowflake Time Travel, zero-copy cloning, Streams, and Tasks.</summary>

### 1. Interview-ready answer

These Snowflake features support recovery, development, and data pipeline automation.

- **Time Travel:** Access historical data within the configured retention period.
- **Zero-copy cloning:** Create a logical clone of a database, schema, or table without immediately copying all underlying storage.
- **Streams:** Track change data between transactional states for incremental processing.
- **Tasks:** Schedule or trigger SQL operations and pipeline steps.

### 2. Simple explanation

- Time Travel: Look at an earlier version of a table.
- Clone: Create a working copy without initially duplicating all data.
- Stream: Identify what changed.
- Task: Run a transformation automatically.

### 3. Technical deep dive

**Time Travel**

```sql
SELECT *
FROM orders AT (
    TIMESTAMP => '2026-12-10 10:00:00'::TIMESTAMP
);
```

You can also use supported historical query references such as `BEFORE` and statement identifiers.

**Zero-copy clone**

```sql
CREATE TABLE orders_dev CLONE orders;
```

The clone initially references existing storage. As either object changes, additional storage is used for changed data.

**Streams**

```sql
CREATE STREAM orders_stream
ON TABLE orders;
```

A stream exposes change information for downstream processing. It is not simply a permanent copy of all historical changes; consumption and transaction semantics matter.

**Tasks**

```sql
CREATE TASK process_orders
  WAREHOUSE = ETL_WH
  SCHEDULE = '5 MINUTE'
AS
  INSERT INTO order_summary
  SELECT status, COUNT(*)
  FROM orders_stream
  GROUP BY status;
```

This is an illustrative pattern. Production tasks need appropriate stream-consumption and transaction design.

### 4. Production considerations

- Time Travel retention depends on edition and object configuration.
- Clones are useful for testing migrations and reproducing issues.
- Streams can become stale if their source change history is no longer available.
- Tasks need monitoring, failure handling, and operational ownership.
- Understand transaction boundaries when consuming streams.

### 5. Follow-up questions

1. **Does zero-copy cloning mean a clone uses no storage forever?** No. Storage is consumed as changes diverge.
2. **Is a Stream the same as Kafka?** No. Snowflake Streams track database changes; Kafka is a distributed event-streaming platform.
3. **Can Tasks be chained?** Yes. Snowflake supports task graphs with dependencies.

</details>

---

## Q5. How do you load data into Snowflake using COPY and Snowpipe? How do you handle failures?

<details>
<summary>Q5. How do you load data into Snowflake using COPY and Snowpipe? How do you handle failures?</summary>

### 1. Interview-ready answer

Snowflake supports bulk loading through the `COPY INTO` command and continuous or event-driven ingestion through Snowpipe.

A typical ingestion process is:

1. Land files in cloud object storage.
2. Define a file format and external stage.
3. Load files using COPY or configure Snowpipe.
4. Validate loaded records.
5. Handle rejected files and malformed rows.
6. Make downstream transformations restartable and idempotent.

### 2. Simple explanation

Suppose an application generates daily order files in cloud storage.

COPY loads a batch of files. Snowpipe automates ingestion as new files arrive.

### 3. Technical deep dive

Example bulk load:

```sql
COPY INTO orders
FROM @orders_stage
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1)
ON_ERROR = 'CONTINUE';
```

For a production pipeline, capture load results and inspect rejected records.

Snowpipe uses configured ingestion mechanisms to detect new files and initiate loading.

```text
Application
    |
    v
Cloud Storage
    |
    +----> COPY INTO (scheduled batch)
    |
    +----> Snowpipe (continuous ingestion)
                    |
                    v
              Snowflake Table
                    |
                    v
              Transformations
```

### 4. Production considerations

- Use stable file naming and immutable file delivery where possible.
- Track ingestion status and rejected records.
- Use a load-history strategy to avoid unintended duplicate processing.
- Design downstream transformations to tolerate retries.
- Validate schema changes and malformed records.
- Monitor ingestion latency and failed loads.
- Do not assume that successful file ingestion means the complete business pipeline succeeded.

### 5. Follow-up questions

1. **COPY vs Snowpipe?** COPY is commonly used for explicit bulk loading; Snowpipe automates continuous ingestion.
2. **How do you handle malformed records?** Configure error handling, capture load errors, quarantine bad data, and alert owners.
3. **How do you prevent duplicate business records?** Use source identifiers, deduplication, idempotent transformations, and appropriate merge logic.

</details>

---

## Q6. Explain BigQuery architecture: columnar storage and slots.

<details>
<summary>Q6. Explain BigQuery architecture: columnar storage and slots.</summary>

### 1. Interview-ready answer

BigQuery is Google Cloud's serverless, distributed analytical data warehouse.

Its architecture separates managed storage from query execution.

- Data is stored in a columnar format.
- Distributed query execution processes data across multiple workers.
- **Slots** represent units of computational capacity used to execute query stages.
- BigQuery manages much of the underlying infrastructure.

### 2. Simple explanation

If a table has 100 columns but a query reads only three, columnar storage can avoid reading the other columns.

Slots are compute capacity used by BigQuery to execute the query.

### 3. Technical deep dive

```text
             SQL Query
                 |
                 v
          Query Planner
                 |
                 v
         Distributed Execution
          /       |        \
       Worker   Worker    Worker
          \       |        /
                 |
                 v
          Columnar Storage
```

**Columnar storage**
- Stores values by column rather than storing every row together.
- Efficient for analytical queries that scan a subset of columns.
- Supports compression and analytical processing.

**Slots**
- Represent virtual compute capacity.
- Query execution uses slots across distributed stages.
- Available capacity and workload management affect execution and concurrency.

BigQuery offers on-demand and capacity-based pricing models, with details depending on the selected edition and configuration.

### 4. Production considerations

- Examine query execution details and slot utilization.
- Avoid repeatedly scanning large tables.
- Use partition filters.
- Select only required columns.
- Separate workloads where reservation and workload-management options are appropriate.
- Monitor bytes processed, slot consumption, and query latency.

### 5. Follow-up questions

1. **What is a slot?** A unit of BigQuery computational capacity used for query execution.
2. **Why is columnar storage useful?** Analytical queries often read only a small subset of columns across many rows.
3. **Is BigQuery fully serverless?** It is serverless from the infrastructure-management perspective, although users can configure capacity and workload controls.

</details>

---

## Q7. Explain BigQuery partitioning vs clustering. How do you optimize query cost?

<details>
<summary>Q7. Explain BigQuery partitioning vs clustering. How do you optimize query cost?</summary>

### 1. Interview-ready answer

Partitioning divides a table into separate partitions based on a partitioning column or ingestion time.

Clustering organizes data within storage blocks based on selected columns.

Both can reduce the amount of data scanned and improve query performance.

### 2. Simple explanation

For an orders table:

- Partition by order date to isolate a particular day or month.
- Cluster by customer ID or region to improve filtering within the selected partitions.

### 3. Technical deep dive

**Partitioned table**

```sql
CREATE TABLE analytics.orders (
    order_id STRING,
    order_date DATE,
    customer_id STRING,
    amount NUMERIC
)
PARTITION BY DATE_TRUNC(order_date, MONTH);
```

Query with a partition filter:

```sql
SELECT customer_id, SUM(amount)
FROM analytics.orders
WHERE order_date >= '2026-01-01'
  AND order_date < '2026-02-01'
GROUP BY customer_id;
```

**Clustered table**

```sql
CREATE TABLE analytics.orders_clustered
PARTITION BY DATE(order_timestamp)
CLUSTER BY customer_id, region
AS
SELECT * FROM analytics.orders_source;
```

Clustering helps organize data for queries filtering on those columns.

### 4. Cost optimization checklist

- Avoid `SELECT *` when only a few columns are required.
- Filter on partition columns.
- Use clustering where access patterns justify it.
- Pre-aggregate repeated expensive queries.
- Use materialized views when suitable.
- Inspect bytes processed before running expensive queries.
- Avoid unnecessary cross joins.
- Use approximate aggregation functions when business accuracy requirements permit.
- Set query cost controls and budgets.

### 5. Follow-up questions

1. **Partitioning vs clustering?** Partitioning divides data into partitions; clustering organizes data within storage blocks.
2. **Should every BigQuery table be partitioned?** No. Small tables may not benefit.
3. **Why can `SELECT *` be expensive?** It can scan unnecessary columns and increase bytes processed.

</details>

---

## Q8. How do you choose between batch and streaming ingestion into BigQuery?

<details>
<summary>Q8. How do you choose between batch and streaming ingestion into BigQuery?</summary>

### 1. Interview-ready answer

The choice depends on latency requirements, throughput, cost, complexity, and data correctness.

- **Batch ingestion** processes accumulated data periodically.
- **Streaming ingestion** processes events continuously or near real time.

Batch is often simpler and more cost-effective when minutes or hours of latency are acceptable. Streaming is appropriate when the business needs fresh data quickly.

### 2. Simple explanation

- Daily sales report: Batch is usually sufficient.
- Fraud detection: Streaming may be necessary.
- Operational dashboard updated every few minutes: Micro-batching may be enough.

### 3. Technical deep dive

```text
Batch:
Applications -> Cloud Storage -> Scheduled Load -> BigQuery

Streaming:
Applications -> Pub/Sub -> Dataflow -> BigQuery
```

Common GCP options include:

- Batch files loaded from Cloud Storage.
- BigQuery load jobs.
- Pub/Sub with Dataflow for streaming transformations.
- BigQuery Storage Write API for supported streaming ingestion patterns.

### 4. Production considerations

Compare:

| Dimension | Batch | Streaming |
|---|---|---|
| Latency | Minutes to hours | Seconds to near real time |
| Complexity | Usually lower | Usually higher |
| Cost model | Often predictable | Depends on volume and architecture |
| Error handling | File/batch retry | Per-event or windowed handling |
| Ordering | Batch-defined | Requires deliberate key/partition design |
| Recovery | Replay a batch | Replay or recover from durable offsets/checkpoints |

Streaming systems still need deduplication, schema evolution, late-event handling, and replay strategies.

### 5. Follow-up questions

1. **Is streaming always better?** No. It adds operational complexity and is unnecessary when the business tolerates batch latency.
2. **What is micro-batching?** Processing small batches at frequent intervals to balance latency and operational simplicity.
3. **How do you handle late events?** Use event timestamps, allowed lateness, windowing, and correction/reprocessing policies where supported.

</details>

---

## Q9. Explain Dataproc and Spark: partitions, shuffles, and data skew.

<details>
<summary>Q9. Explain Dataproc and Spark: partitions, shuffles, and data skew.</summary>

### 1. Interview-ready answer

Google Cloud Dataproc is a managed service for running open-source data-processing frameworks such as Apache Spark and Hadoop.

In Spark:

- **Partitions** divide distributed datasets into units of parallel work.
- **Shuffles** redistribute data across partitions, commonly during joins, aggregations, and repartitioning.
- **Data skew** occurs when some partitions contain significantly more data than others, causing uneven workload distribution.

### 2. Simple explanation

Imagine processing 100 million records across ten workers.

If the records are evenly distributed, each worker gets roughly ten million records.

If one worker receives 70 million records, that worker becomes the bottleneck.

That is data skew.

### 3. Technical deep dive

Example PySpark:

```python
from pyspark.sql import functions as F

orders = spark.read.parquet("gs://bucket/orders/")

summary = (
    orders
    .groupBy("customer_id")
    .agg(F.sum("amount").alias("total_amount"))
)
```

The `groupBy` normally requires data to be redistributed so records for the same key can be aggregated together.

That redistribution is a shuffle.

**Important operations**

- `repartition()` can increase or redistribute partitions and normally triggers a shuffle.
- `coalesce()` can reduce partitions with less data movement in appropriate cases.
- `groupBy`, many joins, and `distinct` operations can trigger shuffles.
- Broadcast joins can avoid shuffling a sufficiently small side of a join.

### 4. Production troubleshooting

When a Spark job is slow:

1. Inspect Spark UI stages.
2. Identify long-running tasks.
3. Check shuffle read/write.
4. Examine partition sizes.
5. Look for skewed join keys.
6. Check executor memory and garbage collection.
7. Review data source partitioning and file sizes.

Possible skew remedies:

- Broadcast a small table.
- Use adaptive query execution where supported.
- Salt heavily skewed keys.
- Pre-aggregate data.
- Repartition strategically.
- Filter unnecessary data before joins.

### 5. Follow-up questions

1. **What causes a shuffle?** Operations that require redistributing records between partitions, such as many joins and aggregations.
2. **Why is shuffle expensive?** It involves serialization, network transfer, disk I/O, and additional execution overhead.
3. **What is salting?** Adding a controlled extra key component to distribute heavily skewed keys across more partitions.

</details>

---

## Q10. Pub/Sub vs Kafka: architecture and delivery guarantees.

<details>
<summary>Q10. Pub/Sub vs Kafka: architecture and delivery guarantees.</summary>

### 1. Interview-ready answer

Both Apache Kafka and Google Cloud Pub/Sub support asynchronous event-driven architectures, but they differ in deployment model, operational responsibilities, and ecosystem.

- **Kafka** is a distributed event-streaming platform with topics, partitions, brokers, offsets, and consumer groups.
- **Pub/Sub** is a fully managed Google Cloud messaging service with topics, subscriptions, acknowledgments, and managed scaling.

Both require careful handling of duplicates and idempotency.

### 2. Simple explanation

Both allow a producer to publish an event without directly calling every consumer.

Kafka gives users more control over partitioning, retention, and infrastructure. Pub/Sub reduces infrastructure-management responsibilities.

### 3. Technical deep dive

| Area | Kafka | Google Cloud Pub/Sub |
|---|---|---|
| Core model | Partitioned event log | Managed messaging service |
| Consumers | Consumer groups | Subscriptions |
| Progress | Offsets | Acknowledgments |
| Ordering | Within a partition | Ordering keys when configured |
| Retention | Configurable topic retention | Subscription/topic retention features |
| Operations | Self-managed or managed offering | Fully managed |
| Replay | Offset reset and retained records | Supported replay/seek features subject to retention and configuration |

**Kafka delivery considerations**
- Producer acknowledgments.
- Replication and in-sync replicas.
- Consumer offset commits.
- Idempotent producer.
- Transactions for supported Kafka processing workflows.

**Pub/Sub delivery considerations**
- Acknowledge successfully processed messages.
- Unacknowledged messages can be redelivered.
- Configure acknowledgment deadlines and retry policies.
- Use dead-letter topics where appropriate.
- Use ordering keys when per-key ordering is required.

### 4. Production considerations

Neither system automatically guarantees exactly-once business effects across arbitrary databases and external APIs.

A consumer may:
1. Process a message.
2. Commit a database transaction.
3. Crash before acknowledging or committing its offset.

The message may be delivered again.

Use idempotency keys, durable deduplication, and appropriate transaction patterns.

### 5. Follow-up questions

1. **Which would you choose on GCP?** Pub/Sub is attractive for managed messaging; Kafka is useful when Kafka compatibility, event-log capabilities, or its ecosystem are required.
2. **Does Pub/Sub guarantee no duplicates?** Redelivery can occur; consumers should be idempotent.
3. **Does Kafka guarantee ordering?** Ordering is guaranteed within a partition, not across all partitions.

</details>

---

## Q11. How do you design idempotent data pipelines and support backfills?

<details>
<summary>Q11. How do you design idempotent data pipelines and support backfills?</summary>

### 1. Interview-ready answer

An idempotent data pipeline produces the same intended business result when the same input is processed more than once.

Backfills reprocess historical data to correct errors, populate new fields, or rebuild downstream datasets.

A reliable pipeline needs stable identifiers, deterministic transformations, checkpointing, deduplication, and controlled replay.

### 2. Simple explanation

Suppose a payment event is delivered twice.

The pipeline should not count the payment twice.

It should recognize that both deliveries represent the same business event.

### 3. Technical deep dive

A typical design:

```text
Source Events
     |
     v
Validation
     |
     v
Deduplication by event_id
     |
     v
Transformation
     |
     v
MERGE into Target
     |
     v
Checkpoint / Audit
```

Example BigQuery `MERGE`:

```sql
MERGE analytics.orders AS target
USING staging.orders AS source
ON target.order_id = source.order_id

WHEN MATCHED THEN
  UPDATE SET
    status = source.status,
    updated_at = source.updated_at

WHEN NOT MATCHED THEN
  INSERT (
    order_id,
    status,
    updated_at
  )
  VALUES (
    source.order_id,
    source.status,
    source.updated_at
  );
```

The source should be deduplicated to one intended row per key before the merge. A `MERGE` is not automatically a complete idempotency solution if source records are ambiguous or business keys are wrong.

### 4. Production considerations

- Use immutable event IDs or stable business keys.
- Keep raw source data when retention and privacy policies allow.
- Separate raw, validated, and curated datasets.
- Track batch IDs, watermarks, and processing status.
- Make retries safe.
- Support bounded date-range backfills.
- Avoid overwriting newer data with older reprocessed records.
- Monitor late arrivals and duplicate rates.

### 5. Follow-up questions

1. **What is a watermark?** A marker indicating how far processing has progressed in event or source time.
2. **How do you avoid a backfill overwriting newer data?** Compare source versions or event timestamps and apply explicit update rules.
3. **Is deduplication enough for idempotency?** No. The entire transformation and write process must be safe to repeat.

</details>

---

## Q12. Snowflake vs BigQuery: how do you compare them?

<details>
<summary>Q12. Snowflake vs BigQuery: how do you compare them?</summary>

### 1. Interview-ready answer

Snowflake and BigQuery are managed cloud data platforms designed for analytical workloads.

Both separate storage from compute and support large-scale SQL analytics.

The differences are in architecture, workload management, operational model, cloud integration, and pricing.

### 2. Comparison

| Area | Snowflake | BigQuery |
|---|---|---|
| Platform | Managed cloud data platform | GCP serverless data warehouse |
| Compute | Virtual warehouses | Slots and managed execution |
| Storage | Managed columnar micro-partitions | Managed columnar storage |
| Scaling | Warehouse resizing and multi-cluster | Managed execution and configurable capacity |
| Cloud integration | Supports multiple cloud environments | Deep GCP integration |
| Workload isolation | Separate warehouses | Reservations and workload controls |
| Data sharing | Secure data-sharing capabilities | BigQuery sharing and analytics ecosystem |
| Operations | Warehouse and workload configuration | More infrastructure abstraction |

### 3. How I would choose

Choose based on:

- Existing cloud ecosystem.
- Data ingestion architecture.
- Team skills.
- Workload concurrency.
- Query patterns.
- Data sharing requirements.
- Governance and security.
- Cost model and workload predictability.

For a GCP-heavy architecture using Pub/Sub, Dataflow, Dataproc, and BigQuery, BigQuery can provide a natural integration path.

Snowflake may be attractive when an organization already uses its data platform and sharing or cross-cloud requirements are important.

### 4. Follow-up questions

1. **Is one always faster?** No. Performance depends on workload, query design, data layout, concurrency, and configuration.
2. **Can both support ETL and BI?** Yes.
3. **How would you compare cost?** Benchmark representative workloads, including storage, compute, concurrency, data movement, and operational overhead.

</details>

---

## Q13. Explain star schema vs snowflake schema and Slowly Changing Dimensions.

<details>
<summary>Q13. Explain star schema vs snowflake schema and Slowly Changing Dimensions.</summary>

### 1. Interview-ready answer

A **star schema** organizes analytical data around a central fact table connected to denormalized dimension tables.

A **snowflake schema** normalizes dimensions into related sub-dimension tables.

Slowly Changing Dimensions (SCD) are techniques for managing changes to dimension attributes over time.

### 2. Simple explanation

A sales warehouse might have:

- FactSales: quantity, revenue, date, customer key, product key.
- DimCustomer: customer name, region, segment.
- DimProduct: product name, category.
- DimDate: day, month, quarter, year.

### 3. Technical deep dive

**Star schema**

```text
             DimCustomer
                  |
DimDate ---- FactSales ---- DimProduct
                  |
              DimStore
```

The fact table contains measurable business events. Dimensions provide descriptive context.

**Snowflake schema**

Dimensions are normalized into additional related tables.

```text
FactSales
    |
DimProduct
    |
DimCategory
    |
DimDepartment
```

This can reduce duplication but introduces more joins.

**Common SCD types**

| Type | Behavior |
|---|---|
| Type 0 | Preserve original value |
| Type 1 | Overwrite old value |
| Type 2 | Insert a new version and preserve history |
| Type 3 | Store limited previous-value history in additional columns |

Example Type 2 dimension:

| customer_key | customer_id | region | valid_from | valid_to | current |
|---|---|---|---|---|---|
| 101 | C1 | East | 2024-01-01 | 2025-06-30 | false |
| 205 | C1 | West | 2025-07-01 | 9999-12-31 | true |

The surrogate key identifies a historical version.

### 4. Production considerations

- Use star schemas for straightforward analytical queries and BI usability.
- Use Type 1 when history is not required.
- Use Type 2 when historical reporting must reflect the attribute values valid at the time.
- Define effective dates and current-record rules carefully.
- Avoid duplicate current versions for the same business key.

### 5. Follow-up questions

1. **Fact vs dimension?** Facts capture measurable events; dimensions describe the context of those events.
2. **Why use surrogate keys?** They distinguish historical versions and decouple warehouse identity from changing business keys.
3. **When is SCD Type 2 necessary?** When reports must preserve historical attribute values, such as a customer's region at the time of a sale.

</details>

---

## Q14. How do you handle failures in Cloud Composer / Airflow DAGs?

<details>
<summary>Q14. How do you handle failures in Cloud Composer / Airflow DAGs?</summary>

### 1. Interview-ready answer

Cloud Composer is Google Cloud's managed Apache Airflow service.

A DAG defines a workflow as tasks and dependencies. Reliable pipelines need retries, timeouts, idempotent tasks, monitoring, alerting, and controlled recovery.

### 2. Simple explanation

Consider a daily pipeline:

```text
Extract Data
     |
     v
Validate
     |
     v
Transform
     |
     v
Load BigQuery
     |
     v
Publish Report
```

If the transformation fails, the workflow should retry safely or stop and alert the owner.

### 3. Technical deep dive

Illustrative Airflow DAG:

```python
from datetime import datetime, timedelta

from airflow import DAG
from airflow.operators.python import PythonOperator

default_args = {
    "retries": 3,
    "retry_delay": timedelta(minutes=5),
}

def extract():
    # Read source data.
    pass

def transform():
    # Perform an idempotent transformation.
    pass

def load():
    # Write to the target dataset.
    pass

with DAG(
    dag_id="daily_orders_pipeline",
    start_date=datetime(2026, 1, 1),
    schedule="@daily",
    catchup=False,
    default_args=default_args,
) as dag:

    extract_task = PythonOperator(
        task_id="extract",
        python_callable=extract,
        execution_timeout=timedelta(minutes=30),
    )

    transform_task = PythonOperator(
        task_id="transform",
        python_callable=transform,
        execution_timeout=timedelta(minutes=45),
    )

    load_task = PythonOperator(
        task_id="load",
        python_callable=load,
        execution_timeout=timedelta(minutes=30),
    )

    extract_task >> transform_task >> load_task
```

This is illustrative. Production DAGs should use suitable operators, connections, secrets, and resource configuration.

### 4. Production failure strategy

**Retries**
- Retry transient network and service errors.
- Do not retry permanent schema or validation failures indefinitely.
- Use bounded retry counts and appropriate delays.

**Idempotency**
- A retried task must not duplicate business data.
- Use deterministic partition keys, merge operations, or batch identifiers.

**Timeouts**
- Set execution timeouts.
- Prevent tasks from hanging indefinitely.

**Monitoring**
- Alert on failed DAG runs and missed schedules.
- Track duration, retries, queue time, and data freshness.
- Use Airflow logs and Cloud Monitoring.

**Backfills**
- Reprocess selected historical intervals.
- Avoid uncontrolled concurrent backfills.
- Ensure downstream writes are safe to repeat.

**Dependencies**
- Use pools and concurrency limits to protect downstream systems.
- Avoid putting large data processing directly in the Airflow scheduler; orchestrate Dataproc, Dataflow, BigQuery, or other execution services instead.

### 5. Follow-up questions

1. **Retry vs backfill?** Retry repeats a failed task/run; backfill runs a workflow for historical intervals.
2. **Why must tasks be idempotent?** Airflow may retry or rerun tasks, so repeated execution must not create incorrect duplicate results.
3. **Should Airflow process millions of records itself?** Usually not. It should orchestrate scalable processing engines rather than act as the data-processing engine.

</details>

---

# Document 18 — Senior Interview Review

## 1. End-to-end GCP data platform architecture

```text
     Operational Applications
               |
               v
          Pub/Sub Topics
               |
               v
        Dataflow Streaming
               |
               v
        BigQuery Raw Layer
               |
               v
       Transformation Layer
       (SQL / Dataproc Spark)
               |
               v
       Curated Data Warehouse
               |
          +----+----+
          |         |
          v         v
       BI Tools   ML / Analytics

     Cloud Composer / Airflow
       orchestrates workflows

     Cloud Monitoring / Logging
       monitors pipeline health
```

## 2. Technology selection cheat sheet

| Requirement | Suitable technology |
|---|---|
| Managed event messaging on GCP | Pub/Sub |
| Distributed event log and Kafka ecosystem | Kafka |
| Large-scale analytical warehouse on GCP | BigQuery |
| Managed Spark/Hadoop workloads | Dataproc |
| Cloud data warehouse with virtual warehouses | Snowflake |
| GCP streaming transformations | Dataflow |
| Workflow orchestration | Cloud Composer / Airflow |
| Historical dimensional analytics | BigQuery / Snowflake |
| Incremental change tracking in Snowflake | Streams |
| Snowflake scheduled SQL workflows | Tasks |

## 3. Senior-level scenario questions

1. A BigQuery query suddenly scans ten times more data. How would you investigate?
2. A Spark job has one task running for 45 minutes while all others finish quickly. What could cause this?
3. Pub/Sub delivers the same event more than once. How do you protect downstream tables?
4. A daily pipeline fails after loading half its data. How do you make recovery safe?
5. Your Snowflake ETL workload slows down BI queries. How would you isolate the workloads?
6. A backfill for six months of data is required while today's pipeline continues running. How would you coordinate it?
7. A customer changes region. How would you preserve historical reporting using SCD Type 2?

## 4. Readiness checklist

- [ ] Explain Snowflake's storage, compute, and cloud-services layers.
- [ ] Explain virtual warehouses and cost controls.
- [ ] Understand micro-partitions and pruning.
- [ ] Explain Time Travel, cloning, Streams, and Tasks.
- [ ] Describe COPY and Snowpipe ingestion.
- [ ] Explain BigQuery slots and columnar storage.
- [ ] Design partitioned and clustered BigQuery tables.
- [ ] Choose batch vs streaming ingestion.
- [ ] Explain Spark partitions, shuffles, and skew.
- [ ] Compare Kafka and Pub/Sub.
- [ ] Design idempotent pipelines and backfills.
- [ ] Compare Snowflake and BigQuery.
- [ ] Explain star schemas and SCD types.
- [ ] Design reliable Composer/Airflow DAGs.

## 5. Practical exercise

Use a realistic order-data pipeline:

1. Publish order events to Pub/Sub.
2. Ingest events into a BigQuery raw dataset.
3. Validate and deduplicate by event ID.
4. Transform the data into curated order and customer tables.
5. Use partitioning by order date and clustering by customer ID.
6. Use Dataproc/Spark for a large transformation.
7. Orchestrate batch processing and backfills with Cloud Composer.
8. Add monitoring for failed runs, duplicate events, data freshness, and processing latency.

**Key senior-engineer principle:** A data pipeline is not reliable merely because it processes data successfully once. It must also recover from partial failures, tolerate duplicates, support historical replay, control cost, and make data correctness observable.