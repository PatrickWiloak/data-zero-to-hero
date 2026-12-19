---
last-updated: 2026-10-21
difficulty: any
reading-time: 4 min
---

# Data engineering

Getting data from where it is produced to where it can be asked questions of, reliably and at a cost somebody approved. The databases topic covers where data *rests*; this one covers how it *moves*, what shape it arrives in, and how anyone knows it is right.

```mermaid
flowchart LR
  SRC[(Sources:<br/>app DBs, APIs, events, files)]
  SRC -->|batch: ETL / ELT| LAND
  SRC -->|streaming: Kafka, Kinesis, Pub/Sub| LAND
  LAND[Bronze<br/>raw, replayable] --> SIL[Silver<br/>cleaned, typed, joined]
  SIL --> GLD[Gold<br/>modelled, aggregated]
  GLD --> BI[BI and dashboards]
  GLD --> ML[ML features and training]
  QA{{Quality checks and lineage}} -.governs.- SIL
  QA -.governs.- GLD
  ORCH{{Orchestration: schedule, retry, backfill}} -.runs.- LAND
  ORCH -.runs.- SIL
  ORCH -.runs.- GLD
```

The shape nearly every data platform ends up with, whatever the vendor names. The dotted boxes are the two things that decide whether it is trusted: something that runs the steps in order, and something that checks the result.

---

## Learn

- [Warehouses, lakes, and lakehouses](../learn/concepts/warehouses-lakes-lakehouses.md) - the three storage answers, and what a table format adds
- [ETL vs ELT](../learn/concepts/etl-vs-elt.md) - why the transform moved after the load, and when it should not
- [Batch vs streaming](../learn/concepts/batch-vs-streaming.md) - event time, watermarks, and when streaming is not worth it
- [Data modeling for analytics](../learn/concepts/data-modeling-for-analytics.md) - star schemas, grain, slowly changing dimensions
- [File formats and partitioning](../learn/concepts/file-formats-and-partitioning.md) - Parquet, pruning, small files, and the bill
- [Spark shuffles and data skew](../learn/concepts/spark-shuffles-and-skew.md) - what a shuffle costs, spotting skew, AQE and salting
- [Data pipelines and orchestration](../learn/concepts/data-pipelines-and-orchestration.md) - DAGs, retries, backfills, the silent zero
- [Data quality and lineage](../learn/concepts/data-quality-and-lineage.md) - the assertions that catch a wrong number before a dashboard does
- [Change data capture](../learn/concepts/change-data-capture.md) - reading the database log instead of re-reading tables
- [Slowly changing dimensions](../learn/concepts/slowly-changing-dimensions.md) - Type 1 vs Type 2, and keeping history honest
- [Stream processing: windows and watermarks](../learn/concepts/stream-processing-windows-and-watermarks.md) - when a streaming window is finished, and what to do with late data
- [Analytics engineering and dbt](../learn/concepts/analytics-engineering-and-dbt.md) - transformation SQL with tests, code review and lineage
- [Data governance and catalogs](../learn/concepts/data-governance-and-catalogs.md) - owners, classification, access and discovery
- [Data contracts](../learn/concepts/data-contracts.md) - producer-consumer agreements enforced in CI
- [OLTP vs OLAP](../learn/concepts/oltp-vs-olap.md) - why the data is copied out of the app database at all
- [Vector databases for data engineers](../learn/concepts/vector-databases-for-data-engineers.md) - the embedding store as one more pipeline target
- [Data observability](../learn/concepts/data-observability.md) - freshness, volume and schema monitoring
- [Warehouse cost control](../learn/concepts/warehouse-cost-control.md) - scan and compute cost, with hard limits
- [Feature stores for data engineers](../learn/concepts/feature-stores-for-data-engineers.md) - offline and online stores, point-in-time joins
- [SQL vs NoSQL](../learn/concepts/sql-vs-nosql.md) - the operational stores most of this data is copied from
- [Queues vs streams](../learn/concepts/queues-vs-streams.md) - the transport underneath streaming pipelines
- [Eventual consistency](../learn/concepts/eventual-consistency.md) - why a replica read can disagree with the source
- [Idempotency explained](https://cloud.noblerworks.com/learn/concepts/idempotency-explained/) - the property that makes a retry or a backfill safe

---

## Compare

- [Databases (cloud-native)](../resources/service-comparison-databases.md) - BigQuery vs Redshift vs Synapse, and the operational stores
- [Data warehouses](../resources/service-comparison-warehouses.md) - Redshift, Fabric, BigQuery, Snowflake, Databricks SQL
- [ETL and orchestration](../resources/service-comparison-etl-orchestration.md) - Glue, Data Factory, Dataflow, managed Airflow, dbt, Dagster
- [BI tools](../resources/service-comparison-bi-tools.md) - Power BI, Looker, Tableau, Quick Sight, Superset
- [Messaging and queues](../resources/service-comparison-messaging-queues.md) - Kafka, Kinesis, Pub/Sub, Event Hubs, SQS
- [Vector databases](https://ai.noblerworks.com/tools/decisions/vector-database/) - the analytical store for embeddings
- [AI and ML services](https://ai.noblerworks.com/tools/comparisons/cloud-ai-ml-services/) - where the feature pipelines end up

---

## Reference

- [Architecture pattern: data pipeline / ETL](../resources/architecture-patterns/data-pipeline-etl.md)
- [Architecture pattern: lakehouse](../resources/architecture-patterns/lakehouse-architecture.md)
- [Architecture pattern: data mesh](../resources/architecture-patterns/data-mesh.md) - decentralized ownership, domain data products
- [Architecture pattern: streaming analytics](../resources/architecture-patterns/streaming-analytics.md) - Lambda vs Kappa, and the lakehouse hybrid
- [Architecture pattern: CDC into a lakehouse](../resources/architecture-patterns/cdc-to-lakehouse.md) - Debezium, DMS or Datastream into Delta or Iceberg
- [Architecture pattern: medallion](../resources/architecture-patterns/medallion-architecture.md) - bronze, silver and gold, and what belongs in each
- [Architecture pattern: reverse ETL](../resources/architecture-patterns/reverse-etl-operational-analytics.md) - pushing modelled data back into operational tools
- [Architecture pattern: semantic layer](../resources/architecture-patterns/semantic-layer.md) - metrics defined once for BI, notebooks and AI
- [Open table formats compared](../resources/architecture-patterns/open-table-formats-compared.md) - Apache Iceberg vs Delta Lake vs Apache Hudi: metadata, commits, updates, partitioning
- [Architecture pattern: CQRS and event sourcing](https://cloud.noblerworks.com/resources/architecture-patterns/cqrs-event-sourcing/)
- [Architecture pattern: event-driven architecture](https://cloud.noblerworks.com/resources/architecture-patterns/event-driven-architecture/)
- [Architecture pattern: AI/ML pipeline](https://ai.noblerworks.com/build/patterns/ai-ml-pipeline/)
- [Migration: database](../resources/migration-guides/database-migration.md)
- [Migration: legacy warehouse to cloud](../resources/migration-guides/warehouse-to-cloud-migration.md)
- [Troubleshooting: failing and late pipelines](../resources/troubleshooting/failing-and-late-pipelines.md)
- [Troubleshooting: Spark job performance](../resources/troubleshooting/spark-job-performance.md)
- [Interview: data modeling and pipeline design](../resources/interview-prep/data-modeling-system-design-interview.md)
- [Interview: analytics engineer](../resources/interview-prep/analytics-engineer-interview.md) - dbt layering, incremental models, tests, SCDs and metric definitions, with worked answers
- [Compliance guides](https://security.noblerworks.com/resources/compliance-guides/) - GDPR and the rest, where lineage stops being optional

---

## Build

- [Build a data pipeline](../resources/hands-on-projects/build-data-pipeline.md) - ingestion through to a queryable table
- [Build a streaming pipeline](../resources/hands-on-projects/build-streaming-pipeline.md) - Kafka into a Parquet lake, watermarks, reconciliation
- [Build a dbt project](../resources/hands-on-projects/build-dbt-project.md) - a tested star schema with snapshots, contracts and CI
- [Design a star schema](../resources/hands-on-projects/design-star-schema.md) - from business questions to grain, facts and dimensions
- [Build a RAG pipeline](https://ai.noblerworks.com/build/projects/build-rag-pipeline/) - the embedding-and-retrieval variant
- [Set up a monitoring stack](https://cloud.noblerworks.com/resources/hands-on-projects/setup-monitoring-stack/) - the observability half of the argument

---

## Certify

**Cloud data engineering**

- [AWS Data Engineer Associate (DEA-C01)](../exams/aws/associate/data-engineer-dea-c01/)
- [Azure Data Engineer (DP-203)](../exams/azure/dp-203/)
- [Azure Fabric Data Engineer (DP-700)](../exams/azure/dp-700/)
- [Azure Fabric Analytics Engineer (DP-600)](../exams/azure/dp-600/)
- [GCP Professional Data Engineer](../exams/gcp/data-engineer/)
- [AWS Data Analytics Specialty (DAS-C01)](../exams/aws/specialty/data-analytics-das-c01/) - retired, retained for credential holders

**Platform-specific**

- [Databricks Data Engineer Associate](../exams/databricks/data-engineer-associate/)
- [Databricks Data Engineer Professional](../exams/databricks/data-engineer-professional/)
- [Databricks Data + AI Platform Administrator Accreditation](../exams/databricks/lakehouse-platform-administrator/)
- [Snowflake SnowPro Core (COF-C03)](../exams/snowflake/snowpro-core/)
- [Snowflake SnowPro Advanced Data Engineer](../exams/snowflake/snowpro-advanced-data-engineer/)
- [Snowflake SnowPro Advanced Architect](../exams/snowflake/snowpro-advanced-architect/)
- [Confluent Certified Developer for Apache Kafka](../exams/confluent/certified-developer/)
- [Confluent Certified Administrator for Apache Kafka](../exams/confluent/certified-administrator/)

**Entry points and adjacent**

- [Azure Data Fundamentals (DP-900)](../exams/azure/dp-900/) - the cheapest way to check the vocabulary has landed
- [Power BI Data Analyst (PL-300)](../exams/azure/pl-300/) - the consumption end
- [Azure Database Administrator (DP-300)](../exams/azure/dp-300/)
- [GCP Cloud Database Engineer](../exams/gcp/cloud-database-engineer/)
- [NVIDIA Accelerated Data Science (NCP-ADS)](https://ai.noblerworks.com/certifications/nvidia/accelerated-data-science-professional/)

---

## Roadmap

The ordered path through these is the **[Data Engineer roadmap](../resources/certification-roadmap-data-engineer.md)**. The analyst side has the **[Data Analyst roadmap](../resources/certification-roadmap-data-analyst.md)** and **[Analytics Engineer roadmap](../resources/certification-roadmap-analytics-engineer.md)**. For the storage-administration side, see the **[Database Specialist roadmap](../resources/certification-roadmap-database-specialist.md)**; for cost control over the warehouse bill, **[FinOps](https://cloud.noblerworks.com/topics/finops/)**.

Related topics: **[Databases](./databases.md)** for choosing a store per workload, **[AI/ML systems](https://ai.noblerworks.com/build/)** for what consumes the feature tables, and **[Observability](https://cloud.noblerworks.com/topics/observability/)** for the monitoring discipline the quality checks borrow from.
