---
last-updated: 2026-12-19
difficulty: intermediate
reading-time: 10 min
---

# Query plans and EXPLAIN: reading what the database actually does

> **10-minute read. How to ask a database how it will run your SQL, and how to read the answer without guessing.**

## The one-line answer

SQL says *what* you want. The database's **query planner** decides *how* to get it: which indexes to use, which join method, in what order. `EXPLAIN` prints that decision as a tree of steps. `EXPLAIN ANALYZE` runs the query too, and adds what really happened next to what the planner expected. The gap between the two is where most slow queries are found.

This page teaches you to read a plan. For a step-by-step fix list once you have found the problem, see [Troubleshooting slow SQL queries](../../resources/troubleshooting/slow-sql-query-diagnosis.md).

## Asking for the plan

The syntax differs by engine. This page uses PostgreSQL 16 in its examples; MySQL 8.0.18 and later also has `EXPLAIN ANALYZE`.

```sql
-- PostgreSQL: the planner's guess only. Does not run the query.
EXPLAIN
SELECT c.region, sum(o.total)
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_date >= DATE '2026-11-01'
GROUP BY c.region;

-- PostgreSQL: runs the query, shows the guess and the reality.
EXPLAIN (ANALYZE, BUFFERS)
SELECT c.region, sum(o.total)
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_date >= DATE '2026-11-01'
GROUP BY c.region;
```

`EXPLAIN ANALYZE` really executes the statement. On an `UPDATE` or `DELETE`, that means it changes data. Wrap it in a transaction and roll back:

```sql
BEGIN;
EXPLAIN ANALYZE DELETE FROM orders WHERE order_date < DATE '2020-01-01';
ROLLBACK;
```

`BUFFERS` adds how many data pages came from memory (`shared hit`) and how many had to be read in (`read`). From PostgreSQL 18, `EXPLAIN ANALYZE` includes `BUFFERS` automatically; on 16 and 17 you ask for it as above.

## Anatomy of a plan

A plan is a tree. Data flows from the leaves (reading tables) up to the root (the final result). Indented lines with `->` are children of the line above. Read it from the deepest line upward.

```mermaid
flowchart BT
  S1[Seq Scan on orders<br/>filter: order_date] --> J[Hash Join]
  S2[Seq Scan on customers] --> H[Hash<br/>build in memory] --> J
  J --> A[HashAggregate<br/>group by region]
  A --> R[Result rows]
```

The plan for the query above, drawn bottom to top. Two scans feed a hash join, the join feeds an aggregate, and the aggregate returns the result. Each box is one line of `EXPLAIN` output.

Here is what PostgreSQL might print for it. **The numbers are invented for teaching and were not produced by a real run.** The shape and the field names are what PostgreSQL 16 prints. PostgreSQL puts the estimate and the `actual` part on one line; they are split over two lines here to fit the page. From PostgreSQL 18, actual rows print with two decimals (`rows=248113.00`) because they are per-loop averages, and index scans add an `Index Searches` line.

```text
HashAggregate  (cost=18450.10..18450.15 rows=5 width=40)
               (actual time=412.1..412.2 rows=5 loops=1)
  Group Key: c.region
  ->  Hash Join  (cost=410.00..17200.00 rows=250000 width=14)
                 (actual time=6.2..350.8 rows=248113 loops=1)
        Hash Cond: (o.customer_id = c.customer_id)
        ->  Seq Scan on orders o  (cost=0.00..15000.00 rows=250000 width=14)
                                  (actual time=0.02..210.5 rows=248113 loops=1)
              Filter: (order_date >= '2026-11-01'::date)
              Rows Removed by Filter: 1751887
        ->  Hash  (cost=285.00..285.00 rows=10000 width=18)
                  (actual time=6.0..6.0 rows=10000 loops=1)
              Buckets: 16384  Batches: 1  Memory Usage: 620kB
              ->  Seq Scan on customers c  (cost=0.00..285.00 rows=10000 width=18)
                                           (actual time=0.01..2.9 rows=10000 loops=1)
Planning Time: 0.4 ms
Execution Time: 412.6 ms
```

Every node carries the same fields:

| Field | Meaning |
|---|---|
| `cost=a..b` | The planner's estimate, in arbitrary units. `a` is the cost before the first row comes out, `b` is the cost for all rows. Units are tied to settings like `seq_page_cost`, not to seconds. Compare costs between plans, never to a clock. |
| `rows=` (estimate) | How many rows the planner expects this node to return. |
| `width=` | Average row size in bytes. |
| `actual time=a..b` | Real milliseconds: until the first row, and until the last. |
| `rows=` (actual) | How many rows really came out. |
| `loops=` | How many times this node ran. |

Two traps here. First, **`cost` is not time.** Second, **`actual time` and `rows` are averages per loop.** If a node shows `actual time=0.05..0.05 rows=1 loops=40000`, its true total is about 2,000 ms and 40,000 rows. Always multiply by `loops`.

Also look at `Rows Removed by Filter`. The scan above read about two million rows to keep 248,113. That is not necessarily wrong (see the next section), but it tells you where the work went.

## The five questions to ask of any plan

1. **Where is the time?** Find the node with the largest `actual time`, remembering to multiply by `loops`. A node's time includes its children, so the real cost of a node is its time minus its children's.
2. **Are the estimates close?** Compare estimated `rows` with actual `rows` on each node. A factor of 10 is worth a look. A factor of 1,000 is usually the whole story.
3. **How is each table read?** Sequential scan, index scan, or something else (see below).
4. **How are tables joined?** Nested loop, hash join, or merge join (see below).
5. **Did anything spill to disk?** Look for `Sort Method: external merge  Disk:` or a hash with `Batches` above 1.

## How tables are read

| Node (PostgreSQL) | What it does | Good when |
|---|---|---|
| **Seq Scan** | Reads the whole table in order. | You need a large share of the rows, or the table is small. |
| **Index Scan** | Walks an index, then fetches each matching row from the table. | Few rows match. |
| **Index Only Scan** | Answers entirely from the index. | The index covers every column the query needs. |
| **Bitmap Heap Scan** | Collects matching row locations from an index, then reads the table pages in order. | A medium share of rows match. |

A sequential scan is not a bug. If 95% of the rows match, reading them straight through beats fetching them one pointer at a time, and the planner knows it. A sequential scan on a huge table that returns three rows is the problem. See [Indexes explained](./indexes-explained.md) for when an index helps and why the planner sometimes ignores one.

## How tables are joined

Three methods cover almost every plan in PostgreSQL and most other engines.

| Method | How it works | Fast when | Slow when |
|---|---|---|---|
| **Nested loop** | For each row on the outer side, look up matches on the inner side. | The outer side is small and the inner side has an index on the join key. | The outer side is large, or the inner side has no index. |
| **Hash join** | Build an in-memory hash table from one input, then probe it with the other. | Large, unsorted inputs and an equality join. | The hash table does not fit in memory and spills to disk. |
| **Merge join** | Sort both inputs on the join key, then walk them together. | Both inputs are already sorted, for example from an index. | Sorting is needed and the data is large. |

```mermaid
flowchart TB
  Q{How many rows<br/>on the outer side?} -->|few| N[Nested loop<br/>with index on inner]
  Q -->|many| E{Equality join?}
  E -->|no| N2[Nested loop]
  E -->|yes| S{Inputs already sorted?}
  S -->|no| H[Hash join]
  S -->|yes| M[Merge join]
```

A rough guide to which join method the planner tends to favour. The planner decides by cost, not by this chart. Hash and merge joins both need an equality join condition. Other join conditions use a nested loop. The pattern: small outer side means nested loop, big unsorted equality joins mean hash, pre-sorted equality joins mean merge.

A nested loop is the method most often behind a plan that is fast in testing and awful in production. It is cheap when the outer side has 10 rows and ruinous when it has 10 million. The planner picks it because it *estimated* 10 rows. That brings us to estimates.

## Worked example: a bad estimate

Suppose this fragment appears in an `EXPLAIN (ANALYZE)` of a query on a `shipments` table that filters on two related columns, `carrier` and `dest_country`. The numbers are again invented for teaching.

```text
Nested Loop  (cost=0.85..420.00 rows=12 width=60)
             (actual time=0.1..9400.0 rows=611204 loops=1)
  ->  Index Scan using shipments_carrier_country_idx on shipments s
        (cost=0.43..80.00 rows=12 width=40)
        (actual time=0.05..380.0 rows=611204 loops=1)
        Index Cond: ((carrier = 'ExpressCo') AND (dest_country = 'NZ'))
  ->  Index Scan using depots_pkey on depots d
        (cost=0.42..28.00 rows=1 width=20)
        (actual time=0.01..0.01 rows=1 loops=611204)
```

Read it with the five questions:

- **Estimate versus actual:** the planner expected 12 shipments and got 611,204. That is off by a factor of about 50,000.
- **Join method:** the planner chose a nested loop because 12 outer rows is cheap. With 611,204 outer rows, the inner index scan ran 611,204 times (`loops=611204`).
- **The multiply-by-loops rule:** 0.01 ms times 611,204 loops is roughly 6 seconds. The inner scan looks harmless on its own line and is most of the runtime.

Why was the estimate so wrong? The planner multiplies the selectivity of `carrier = 'ExpressCo'` by the selectivity of `dest_country = 'NZ'` as if the two were independent. If that carrier ships mostly to one country, they are not independent, and the product is far too small. Common causes and fixes:

- **Stale statistics.** After a big load, run `ANALYZE shipments;` to refresh the table's statistics. PostgreSQL's autovacuum normally does this in the background, but not instantly after a bulk change.
- **Correlated columns.** PostgreSQL can collect extended statistics with `CREATE STATISTICS` so the planner knows two columns move together.
- **A function around the column.** `WHERE date_trunc('month', order_date) = ...` hides the column from its own statistics and from its index. Rewrite it as a range on the bare column.

After fixing the estimate, run `EXPLAIN ANALYZE` again. With a correct row count, the planner is likely to switch to a hash join with no change to your SQL.

## Things that make plans confusing

- **Parallel plans.** A `Gather` node with `Workers Launched: 2` runs part of the plan in several processes. Per-node numbers below it are averages per process, and `loops` counts the workers plus the leader, so multiply as usual for total rows. The processes run at the same time, so summed time is not elapsed time. Read the PostgreSQL docs on this before comparing row counts.
- **Caching.** A second run is often faster because pages are now in memory. `BUFFERS` shows this as `shared hit` instead of `read`. Compare plans on rows and buffers, not only milliseconds.
- **Parameters.** A prepared statement can reuse a plan built for different values. A plan that is right for a rare value can be wrong for a common one.
- **Other engines look different.** MySQL 8 prints `EXPLAIN ANALYZE` as an indented tree of iterators, each with an estimated `cost` and `rows` beside `actual time`, `rows` and `loops`. SQL Server shows a graphical plan with estimated and actual row counts on each operator. Warehouses such as Snowflake and BigQuery show a query profile or stage timeline instead. The questions in this page carry over; the vocabulary changes.

## Common mistakes

- **Reading `cost` as milliseconds.** It is a unitless estimate for comparing plans.
- **Forgetting `loops`.** The node that looks fast can be the slowest.
- **Tuning from `EXPLAIN` alone.** Without `ANALYZE` you only see the guess. You cannot spot a bad estimate without the actual rows.
- **Running `EXPLAIN ANALYZE` on a write without a rollback.**
- **Adding an index first.** Check the estimates before you add anything. A bad estimate can lead to a poor plan even when a good index exists, and a new index will not fix the estimate.
- **Judging a plan on a tiny dev database.** The planner picks different plans at different sizes. Test on realistic row counts.

I did not run any of these queries for this page. The plan output above is illustrative; the field meanings come from the PostgreSQL and MySQL docs below.

## Official docs

- **[📖 PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)** - reading plans, cost units, estimated versus actual rows, `loops`, `BUFFERS` (PostgreSQL 19 docs, checked 2026-12-19: `ANALYZE` now turns on `BUFFERS` and actual rows print with two decimals)
- **[📖 PostgreSQL: Planner statistics](https://www.postgresql.org/docs/current/planner-stats.html)** - how estimates are made, extended statistics for correlated columns
- **[📖 PostgreSQL: EXPLAIN command reference](https://www.postgresql.org/docs/current/sql-explain.html)** - options such as `ANALYZE` and `BUFFERS`, and the warning that `ANALYZE` executes the statement
- **[📖 MySQL 8.4: EXPLAIN statement](https://dev.mysql.com/doc/refman/8.4/en/explain.html)** - plan output and `EXPLAIN ANALYZE`, which always uses the tree format (checked 2026-12-19)

## What to look at next

- **[Indexes explained](./indexes-explained.md)** - the structures a plan reads
- **[SQL joins explained](./sql-joins-explained.md)** - the logic behind the join methods
- **[Troubleshooting slow SQL queries](../../resources/troubleshooting/slow-sql-query-diagnosis.md)** - from a bad plan to a fix

## Check yourself

Test your understanding. Click an answer to reveal it.

**1. What is the difference between `EXPLAIN` and `EXPLAIN ANALYZE`?**

<details markdown="1">
<summary>Answer</summary>

`EXPLAIN` shows only the planner's estimate and does not run the query. `EXPLAIN ANALYZE` runs it and adds real times and row counts. See: [Asking for the plan](#asking-for-the-plan).

</details>

**2. A node shows `actual time=0.05..0.05 rows=1 loops=40000`. Roughly how long did it take in total?**

<details markdown="1">
<summary>Answer</summary>

About 2,000 ms. Actual time and rows are per loop, so multiply by `loops`. See: [Anatomy of a plan](#anatomy-of-a-plan).

</details>

**3. Why is a sequential scan not always a problem?**

<details markdown="1">
<summary>Answer</summary>

When most rows match, reading the table straight through is cheaper than fetching rows one pointer at a time. It is a problem when it reads a huge table to return a few rows. See: [How tables are read](#how-tables-are-read).

</details>

**4. The planner estimated 12 rows and got 611,204, then used a nested loop. What went wrong, and what do you try first?**

<details markdown="1">
<summary>Answer</summary>

The estimate was far too low, so the planner chose a join method suited to a handful of rows. Refresh statistics with `ANALYZE`, check for correlated columns or a function wrapped around a column, then rerun and compare. See: [Worked example: a bad estimate](#worked-example-a-bad-estimate).

</details>
