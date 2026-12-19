---
last-updated: 2026-12-19
difficulty: intermediate
reading-time: 9 min
---

# Spark shuffles and data skew explained

> **9-minute read. Why one Spark stage can sit at "199 of 200 tasks done", and the mental model that makes it obvious.**

## The one-line answer

A **shuffle** is Spark moving rows across the network so that all rows with the same key end up on the same machine. **Data skew** is when one key has far more rows than the others, so one task gets most of the work while the rest finish and wait. Shuffles are needed for joins and group-bys. Skew is what makes them slow.

This page explains the mechanics with a small worked example. For the step-by-step fixing guide, with what to look for in the Spark UI and a checklist, see [Troubleshooting Spark Job Performance](../../resources/troubleshooting/spark-job-performance.md). This page is the "why" that guide assumes you know.

## Narrow and wide work

Spark splits a table into **partitions**. Each partition is a chunk of rows that one task processes on one core.

Some work needs only the rows already in the partition. `filter`, `select` and `withColumn` are like this. Spark calls them **narrow** transformations, and they run in a pipeline with no data movement.

Other work needs rows from many partitions together. To add up sales per customer, every row for customer 42 must be in one place. `groupBy`, most joins, `distinct` and `repartition` are **wide** transformations. Spark has to shuffle.

## What a shuffle does

```mermaid
flowchart LR
  subgraph S1["Stage 1: map side"]
    P1[Task 1<br/>partition 1] 
    P2[Task 2<br/>partition 2]
    P3[Task 3<br/>partition 3]
  end
  subgraph SH["Shuffle"]
    F[(Shuffle files<br/>on local disks)]
  end
  subgraph S2["Stage 2: reduce side"]
    R1[Task A<br/>keys hashing to 0]
    R2[Task B<br/>keys hashing to 1]
  end
  P1 --> F
  P2 --> F
  P3 --> F
  F --> R1
  F --> R2
```

A shuffle between two stages. Each stage 1 task writes its output to local disk, split by which stage 2 task owns each key. Each stage 2 task then fetches its slice from every stage 1 task. The stage 2 tasks cannot start until stage 1 finishes.

The steps:

1. Each task in the first stage computes a **target partition** for every row, normally the hash of the key modulo the number of shuffle partitions.
2. It writes its rows to local disk files, grouped by target partition.
3. Each task in the second stage fetches its group from every first-stage task over the network.
4. It then joins or aggregates the rows it received.

That is disk writes, network transfer and often sorting. This is why a shuffle is usually the most expensive step in a Spark job, and why `Exchange` nodes in a plan are the first place to look. See the [Spark SQL performance tuning docs](https://spark.apache.org/docs/latest/sql-performance-tuning.html) for the settings that control it. The number of shuffle partitions defaults to 200 (`spark.sql.shuffle.partitions`).

Some of the cost is cut for you. For built-in aggregates such as `sum` and `count`, Spark does a **partial aggregation** before the shuffle, so each task sends one row per key instead of every row.

## A worked example of skew

These numbers are made up to show the shape. They are not a benchmark.

You have 1,000,000 order rows and a large `customers` table, too big to broadcast. You run a join that Spark plans as a shuffle (sort-merge) join:

```sql
-- Spark SQL
SELECT o.order_id, o.amount, c.region
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id;
```

Say 600,000 of the rows have `customer_id = 'guest'`, because checkouts without an account all use that value. The other 400,000 rows belong to many real customers and spread out evenly.

The shuffle sends every row with the same key to the same task. All 600,000 `guest` rows land in one task. With 10 shuffle partitions, the other 9 tasks get roughly 40,000 rows each (plus the guest task's own share of the rest).

| Task | Rows it handles |
|---|---|
| Task with `guest` | about 640,000 |
| Each other task | about 40,000 |

The job takes as long as the slowest task, so you wait for 640,000 rows of work while the nine other tasks have finished and their cores sit idle. Adding more executors does not help, because the hot key cannot be split by a plain hash. That is the signature of skew: **more hardware does nothing**.

A join has no shortcut here, because every `guest` order row must be shuffled to meet its match. A plain `SUM` group-by on the same key would be softened by the partial aggregation described above, since each first-stage task sends just one `guest` row. Skew hurts joins the most.

## How to see it

In the Spark UI, open the slow stage and read the task summary metrics. If the max task duration or max shuffle read size is many times the median, you have skew. A stage that sits at "199 of 200 tasks" for minutes is the usual symptom.

You can also find the hot keys directly:

```sql
-- Spark SQL
SELECT customer_id, COUNT(*) AS n
FROM orders
GROUP BY customer_id
ORDER BY n DESC
LIMIT 10;
```

Typical culprits are `NULL`, placeholder values like `'unknown'` or `-1`, test accounts, and a few very large customers.

`EXPLAIN` shows where shuffles happen. In a plan, a line like `Exchange hashpartitioning(customer_id, 200)` is a shuffle by hash of `customer_id` into 200 partitions. A `BroadcastExchange` is the cheap alternative (below).

## Fixes, in the order to try them

**1. Remove the hot key if it is junk.** `NULL` never matches in an inner join anyway, so filter it out before the join and handle it separately if you need those rows. Fixing the data beats any Spark trick.

**2. Broadcast the small side.** If one side of the join is small, Spark can send a copy to every executor and skip the shuffle entirely. No shuffle means no skew. Spark does this automatically when its size estimate for a table is under `spark.sql.autoBroadcastJoinThreshold` (10 MB by default), or you can ask for it:

```python
# PySpark (Spark 3.x)
from pyspark.sql.functions import broadcast

result = orders.join(broadcast(customers), "customer_id")
```

**3. Let adaptive query execution split it.** Adaptive query execution (AQE) is on by default since Spark 3.2. With `spark.sql.adaptive.skewJoin.enabled` (default true), Spark looks at the real shuffle partition sizes at runtime and splits a skewed partition of a sort-merge join into smaller tasks. A partition counts as skewed when it is larger than both `skewedPartitionFactor` times the median (default 5) and `skewedPartitionThresholdInBytes` (default 256 MB). So AQE only acts on big skew, and it does not help with aggregations. Check the documentation for your Spark version, because defaults can change.

**4. Salt the key.** If the above is not enough, spread the hot key by hand. For a join, add a random salt to the big side and replicate the small side once per salt value:

```python
# PySpark (Spark 3.x)
from pyspark.sql import functions as F

N = 8  # how many ways to split each key

orders_salted = orders.withColumn("salt", (F.rand() * N).cast("int"))
customers_salted = customers.withColumn(
    "salt", F.explode(F.array([F.lit(i) for i in range(N)]))
)

joined = orders_salted.join(customers_salted, ["customer_id", "salt"])
```

Now the 600,000 `guest` rows are spread over 8 shuffle keys of about 75,000 rows each. The cost is that the small table is 8 times larger and the plan is harder to read, so use salting last.

For a plain aggregation, aggregate in two steps. This works for sums and counts. It does not work directly for averages, so carry the sum and the count and divide at the end.

```python
# PySpark (Spark 3.x)
partial = (
    orders.withColumn("salt", (F.rand() * N).cast("int"))
    .groupBy("customer_id", "salt")
    .agg(F.sum("amount").alias("partial_sum"))
)
totals = partial.groupBy("customer_id").agg(F.sum("partial_sum").alias("total"))
```

```mermaid
flowchart TB
  A[Stage is slow] --> B{Max task time far<br/>above the median?}
  B -- no --> C[Not skew: look at<br/>spills, file counts, memory]
  B -- yes --> D{Hot key is junk<br/>such as NULL?}
  D -- yes --> E[Filter or handle it separately]
  D -- no --> F{One side of the<br/>join is small?}
  F -- yes --> G[Broadcast it]
  F -- no --> H{AQE skew join<br/>enough?}
  H -- yes --> I[Leave AQE on]
  H -- no --> J[Salt the key]
```

A decision path for a slow stage. Check whether it is skew at all, then try the cheapest fix first and salt only when nothing else works.

## Too many or too few partitions

Skew is about uneven partitions. A separate knob is how many there are. Too few means each task is huge and may spill to disk. Too many means tiny tasks that spend their time on overhead. With AQE on, Spark can merge small shuffle partitions after the shuffle, so a generous partition count is safe. The tuning guide above lists the settings.

Table layout matters too. Reading many tiny files is slow before any shuffle happens. See [File formats and partitioning](./file-formats-and-partitioning.md).

## Common mistakes

- **Adding executors to fix a slow stage.** If one task has all the data, more machines just wait.
- **Salting before checking the data.** Often the hot key is a `NULL` or a placeholder you can remove.
- **Averaging partial averages** in two-step aggregation. Carry sum and count instead.
- **Trusting the defaults forever.** AQE settings and thresholds differ across Spark versions and vendors. Check yours.
- **Mistaking a spill for skew.** If tasks are even but slow, the cause is memory or file layout, not keys.

I did not run any of the code on this page. The code and the described behaviour come from the Spark documentation below, and the row counts are invented for the explanation.

## Official docs

- **[📖 Spark SQL performance tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)** - broadcast joins, adaptive query execution, skew join settings and defaults (Spark 4.3.0 docs, checked 2026-12-19)
- **[📖 Spark RDD programming guide: Shuffle operations](https://spark.apache.org/docs/latest/rdd-programming-guide.html#shuffle-operations)** - what a shuffle is and why it is expensive
- **[📖 Spark configuration](https://spark.apache.org/docs/latest/configuration.html)** - shuffle and memory settings

## What to look at next

- **[Troubleshooting Spark Job Performance](../../resources/troubleshooting/spark-job-performance.md)** - the full diagnosis checklist
- **[SQL joins explained](./sql-joins-explained.md)** - how join types and broadcast versus shuffle interact
- **[File formats and partitioning](./file-formats-and-partitioning.md)** - layout choices that decide how much a job reads

## Check yourself

Test your understanding. Click an answer to reveal it.

**1. What is a shuffle, and why is it expensive?**

<details markdown="1">
<summary>Answer</summary>

Spark moves rows across the network so all rows for the same key land on the same task. Each task writes shuffle files to disk and the next stage fetches them, so it costs disk, network and often sorting. See: [What a shuffle does](#what-a-shuffle-does).

</details>

**2. In the worked example, why does adding more executors not speed up the job?**

<details markdown="1">
<summary>Answer</summary>

All `guest` rows hash to the same partition, so one task does most of the work. Extra executors have no data to process. See: [A worked example of skew](#a-worked-example-of-skew).

</details>

**3. Why does a broadcast join avoid skew?**

<details markdown="1">
<summary>Answer</summary>

The small table is copied to every executor, so the big table is not shuffled by key. With no shuffle, there is no hot key partition. See: [Fixes, in the order to try them](#fixes-in-the-order-to-try-them).

</details>

**4. When does AQE split a skewed partition?**

<details markdown="1">
<summary>Answer</summary>

When skew join handling is enabled and the partition is larger than both the skew factor times the median and the byte threshold, in a sort-merge join. See: [Fixes, in the order to try them](#fixes-in-the-order-to-try-them).

</details>

**5. Why can you not average partial averages in a salted aggregation?**

<details markdown="1">
<summary>Answer</summary>

Groups have different sizes, so the average of averages is wrong. Carry the sum and the count and divide at the end. See: [Fixes, in the order to try them](#fixes-in-the-order-to-try-them).

</details>
