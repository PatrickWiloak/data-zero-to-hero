# Queue

Content work the **queue loop** builds for this site (nobler-os `scripts/loops/queue-loop.mjs`, loop `queue-z2h-data`, docs/LOOPS.md "queue"). Items are written by the **content-gaps loop** (`content-gaps-z2h-data`, since 2026-11-13) from the gap docs, TODO.md content lines, Search Console and the vendors' cert pages, already `approved` (Patrick, 2026-11-13: "auto-build, I land"). Patrick may add, edit or delete items by hand too. The loop reads this file at `origin/main` only.

**A push to this repo publishes the site**, so nothing here lands on its own: each built item waits on a local branch for Patrick.

## Format

Each item is a `## Q-NNN: title` section with these fields, then `### Spec` and `### Done when`:

- `status`: `proposed` | `approved` (the loop may build it) | `in-progress` | `done` | `failed`. The loop builds `approved` items, oldest `added` first. It writes `done` + a `result` line on its branch; `failed` (with the reason) lives in its state file (`~/.cache/loops/queue/state-data-zero-to-hero.json`). To retry, change the spec or run `node ~/coding/nobler-os/scripts/loops/queue-loop.mjs --repo data-zero-to-hero --retry Q-NNN`.
- `added`: YYYY-MM-DD. `source`: where the item came from (gap doc, TODO line, search data, vendor page). `after` (optional): items that must be landed first.
- `allow`: the backticked paths the change may touch (`*` within a folder, `**` any depth), including generated files its generators rewrite. Anything else changed fails the item. Never QUEUE.md or gate configuration.
- `### Done when`: one backticked command per line, run by the loop in the worktree; every one must exit 0. Allowed commands start with `python3 .github/scripts/check-internal-links.py`, `python3 .github/scripts/check-readme-counts.py --check`, `python3 .github/scripts/build-certs-index.py --check`, `python3 .github/scripts/build-provider-indexes.py --check`, `python3 .github/scripts/build-flashcards.py --check`, `python3 .github/scripts/build-lab-map.py --check`, `python3 .github/scripts/check-code-fences.py`, `python3 .github/scripts/check-cert-freshness.py`, `python3 .github/scripts/balance-answer-positions.py --check`, `bash .github/scripts/validate-cert-structure.sh`, `bash .github/scripts/validate-frontmatter.sh`, `grep`, `test -f`, `test ! -f` - no `;`, `&`, `|`, `<`, `>`, `$`, backticks or backslashes. The repo's full local gate (`scripts/check-ci-local.mjs`) always runs after them, and an independent reviewer must approve the diff.

The builder may read vendor docs sites (WebFetch, vendor domains only) to check exam codes and facts.

## Landing a built item

The loop commits to a local `loop/queue-<id>` branch and never pushes; the branch expires after 14 days. Read it, then land it:

```bash
git -C ~/coding/data-zero-to-hero log -p main..loop/queue-q-001
git -C ~/coding/data-zero-to-hero merge --ff-only loop/queue-q-001
ship data-zero-to-hero --no-deploy        # the push deploys the site
```

## Q-001: Database migration guide - cutover runbook and rollback section

- status: approved
- added: 2026-11-16
- source: Search Console 28 days: /resources/migration-guides/database-migration, 908 impressions, position 19.9, 0 clicks (the page names rollback only in passing)
- allow: `resources/migration-guides/database-migration.md`

### Spec

In `resources/migration-guides/database-migration.md`, add a new `## Cutover Runbook and Rollback` section placed after `## Downtime Minimization Strategies` and before `## Data Validation and Integrity Checks`. It must contain: (1) a numbered cutover runbook with a time-boxed order of steps (freeze writes, drain CDC to zero lag, final row-count and checksum check, reset sequences and identity values on the target to max(id)+1, switch connection strings or DNS, smoke tests); (2) a "Rollback" subsection explaining reverse replication (target back to source) so the source stays current after cutover, and a go/no-go rule with a rollback deadline after which rolling back loses writes; (3) a short table of what to reset or re-point per target (sequences and identity columns, DNS TTL lowered ahead of time, connection pools, scheduled jobs, linked servers); (4) a worked example for a PostgreSQL target with a runnable `SELECT setval(...)` statement for resetting a sequence. Keep the existing house style (plain headings, bullet and table use as in neighbouring sections), do not delete existing text, and add a link to the section from any contents list if the page has one. Cite the AWS DMS and Azure DMS documentation pages already linked under "Key Documentation Links" rather than adding new vendor claims.

### Done when

- `python3 .github/scripts/check-internal-links.py`
- `python3 .github/scripts/check-code-fences.py`
- `bash .github/scripts/validate-frontmatter.sh`
- `grep -qF '## Cutover Runbook and Rollback' resources/migration-guides/database-migration.md`
- `grep -qF 'setval' resources/migration-guides/database-migration.md`
- `grep -qi 'reverse replication' resources/migration-guides/database-migration.md`

## Q-002: DP-300 notes - add the missing administration topics

- status: done
- added: 2026-11-16
- source: TODO.md line "2026-11-29: DP-300 notes still lack database watcher, SQL DB in Fabric, elastic jobs, Resource Governor, IQP, compression, log shipping"
- allow: `exams/azure/dp-300/notes/*.md`, `exams/azure/dp-300/README.md`, `exams/azure/dp-300/fact-sheet.md`
- result: 2026-11-18 loop/queue-q-002 (not pushed) - done-when + gate passed, reviewer approved: Seven sections, all in scope, match the current DP-300 skills measured and the Learn pages checked (database watcher ret

### Spec

Add short, exam-oriented sections to the existing DP-300 notes (do not create new files). Before writing, read the DP-300 skills-measured study guide at https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-300 and the Azure SQL docs on learn.microsoft.com, and cover only what they support. Place each under the best-fitting note: `performance-monitoring-optimization.md` gets `### Intelligent Query Processing (IQP)` (what it is, which features, compatibility level requirement), `### Data Compression (Row and Page)` (when to use each, `sp_estimate_data_compression_savings`) and `### Resource Governor` (pools, workload groups, classifier function, applies to SQL Server and Managed Instance); `sql-deployment-management.md` gets `### Elastic Jobs` (agent, job database, targets, versus SQL Agent), `### Log Shipping` (primary, secondary, monitor, versus availability groups for HA/DR) and `### SQL Database in Microsoft Fabric` (what it is and how it differs from Azure SQL Database); `database-administration-overview.md` gets `### Database Watcher` (monitoring service, targets, data store, versus Query Store and Azure SQL Analytics). Each section needs a one-paragraph explanation, a comparison or decision rule, and one T-SQL or portal-step example where applicable. If the vendor page shows a topic is retired or not in the current skills measured, say so in one line instead of padding. Update the `last-updated` date in `exams/azure/dp-300/fact-sheet.md` only if its facts were re-checked against the vendor page.

### Done when

- `bash .github/scripts/validate-cert-structure.sh`
- `bash .github/scripts/validate-frontmatter.sh`
- `python3 .github/scripts/check-internal-links.py`
- `python3 .github/scripts/check-code-fences.py`
- `grep -qF 'Resource Governor' exams/azure/dp-300/notes/performance-monitoring-optimization.md`
- `grep -qF 'Elastic Jobs' exams/azure/dp-300/notes/sql-deployment-management.md`
- `grep -qF 'Log Shipping' exams/azure/dp-300/notes/sql-deployment-management.md`
- `grep -qF 'Database Watcher' exams/azure/dp-300/notes/database-administration-overview.md`

## Q-003: Concept page - reading a query plan in five minutes

- status: approved
- added: 2026-11-23
- source: TODO.md line "Next concept candidates (backup/PITR done 2026-11-07): Query plans, Spark shuffles and skew, and semantic layers now have long-form pages under `resources/troubleshooting/` and `resources/architecture-patterns/`; a 5-minute concept page each would still help."
- allow: `learn/concepts/reading-a-query-plan.md`, `learn/concepts/README.md`, `learn/README.md`, `README.md`

### Spec

Create `learn/concepts/reading-a-query-plan.md`, a 5-to-9-minute concept page in the house style of `learn/concepts/backup-and-point-in-time-restore.md` (front matter with `last-updated: 2026-11-23`, `applies-to`, `difficulty`, `reading-time`; an H1; a `> **N-minute read. ...**` tagline; "The one-line answer"; a small worked example; "Common mistakes"; "Official docs"; "What to look at next"; and a `## Check yourself` section of 3-4 questions with `<details markdown="1">` answers, as in `learn/concepts/warehouse-cost-control.md`). Content: what a plan is (the optimizer's chosen steps), estimated versus actual plan, how to read one bottom-up (scan, join, aggregate, sort), the few node types a beginner must recognise (sequential/full scan versus index scan, nested loop, hash join, merge join, sort, spill), estimated rows versus actual rows as the first thing to compare, and a runnable PostgreSQL example using `EXPLAIN (ANALYZE, BUFFERS)` on a small table created in the page with `generate_series`, showing a before/after of adding an index. State on the page that the sample was or was not run. Cite the PostgreSQL EXPLAIN documentation (postgresql.org/docs/current/sql-explain.html and using-explain.html) for the facts.

What already exists and what this adds: `resources/troubleshooting/slow-sql-query-diagnosis.md` (its `## Step 2: Read the plan`, line 62, is a troubleshooting procedure for people already debugging), `learn/concepts/sql-joins-explained.md:192` ("You write *what* to join; the planner decides *how*. The three algorithms you will see in a query plan:") and `learn/concepts/indexes-explained.md:109` (planner skips a useless index) each touch plans in passing, and `learn/glossary.md:81` defines the query planner in one line. No page teaches plan reading from first principles. Link to the troubleshooting page and the two concept pages as "What to look at next" rather than repeating them.

Also add one row to the "SQL and databases" table in `learn/concepts/README.md` after the Indexes row, and run `python3 .github/scripts/check-readme-counts.py --fix` so the concept-page counts in `README.md` and `learn/README.md` update (these are the only files that script rewrites).

> learn/concepts/README.md:36: | [Indexes explained](./indexes-explained.md) | A query got slow as the table grew |
> learn/README.md:33: - **[Concepts](./concepts/)** - 29 topic pages, 5-15 min each. SQL joins, window functions, indexes, transactions and ACID, OLTP vs OLAP, replication and sharding, SQL vs NoSQL, ETL vs ELT, change data capture, batch vs streaming, windows and watermarks, queues vs streams, warehouses vs lakes vs lakehouses, modeling and slowly changing dimensions, dbt, file formats and partitioning, pipelines and orchestration, quality, governance, data contracts, vector databases, eventual consistency.
> resources/troubleshooting/slow-sql-query-diagnosis.md:62: ## Step 2: Read the plan
> learn/glossary.md:81: <a id="term-query-planner-optimizer"></a>**Query planner (optimizer)** - The part of the database that turns SQL into an execution plan, choosing join order, algorithms and indexes from table statistics.

### Done when

- `test -f learn/concepts/reading-a-query-plan.md`
- `grep -qF 'EXPLAIN (ANALYZE, BUFFERS)' learn/concepts/reading-a-query-plan.md`
- `grep -qF '## Check yourself' learn/concepts/reading-a-query-plan.md`
- `grep -qF '(./reading-a-query-plan.md)' learn/concepts/README.md`
- `python3 .github/scripts/check-readme-counts.py --check`
- `python3 .github/scripts/check-internal-links.py`
- `python3 .github/scripts/check-code-fences.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-004: Concept page - Spark shuffles and data skew in five minutes

- status: approved
- added: 2026-11-23
- source: TODO.md line "Next concept candidates (backup/PITR done 2026-11-07): Query plans, Spark shuffles and skew, and semantic layers now have long-form pages under `resources/troubleshooting/` and `resources/architecture-patterns/`; a 5-minute concept page each would still help."
- allow: `learn/concepts/spark-shuffles-and-skew.md`, `learn/concepts/README.md`, `learn/README.md`, `README.md`
- after: Q-003

### Spec

Create `learn/concepts/spark-shuffles-and-skew.md`, a concept page in the house style of `learn/concepts/backup-and-point-in-time-restore.md` (front matter with `last-updated: 2026-11-23`, `applies-to`, `difficulty`, `reading-time`; H1; a `> **N-minute read. ...**` tagline; "The one-line answer"; a small example; "Common mistakes"; "Official docs"; "What to look at next"; and a `## Check yourself` section of 3-4 questions with `<details markdown="1">` answers, as in `learn/concepts/warehouse-cost-control.md`). Content: why a distributed engine moves data between workers (a shuffle: wide transformations such as joins, groupBy, distinct), why shuffles cost network, disk and time, what skew is (one key holds most rows so one task runs long while the rest idle), how to spot it (one straggler task in the Spark UI stage page, uneven task durations), and the three standard levers with a decision rule for each: broadcast the small side of a join, adaptive query execution skew-join handling, and salting a hot key. Include a small PySpark example showing a broadcast join (`from pyspark.sql.functions import broadcast`) and a salted aggregation; say on the page whether it was run. Cite the Apache Spark documentation (spark.apache.org: SQL performance tuning page for broadcast hints and adaptive query execution) for facts.

What already exists and what this adds: `resources/troubleshooting/spark-job-performance.md` (`## Problem 1: Too much shuffle`, line 67, and `## Problem 2: Data skew`, line 92) is a long diagnosis guide; `learn/concepts/sql-joins-explained.md:200` mentions broadcast versus shuffle in one paragraph; `learn/concepts/window-functions-explained.md:172` mentions shuffles for PARTITION BY. No concept page explains shuffle and skew from the ground up for a reader who has not yet hit the problem. Do not copy the troubleshooting guide: link to it under "What to look at next".

Also add one row to the "Analytics and modeling" table in `learn/concepts/README.md` after the File formats row, and run `python3 .github/scripts/check-readme-counts.py --fix` so the concept-page counts in `README.md` and `learn/README.md` update (these are the only files that script rewrites). Q-003 is `after` this item's predecessor only because both edit the same count line; if Q-003 has landed the count will already include it.

> learn/concepts/README.md:54: | [File formats and partitioning](./file-formats-and-partitioning.md) | A query is slow or a warehouse bill is high |
> learn/README.md:33: - **[Concepts](./concepts/)** - 29 topic pages, 5-15 min each. SQL joins, window functions, indexes, transactions and ACID, OLTP vs OLAP, replication and sharding, SQL vs NoSQL, ETL vs ELT, change data capture, batch vs streaming, windows and watermarks, queues vs streams, warehouses vs lakes vs lakehouses, modeling and slowly changing dimensions, dbt, file formats and partitioning, pipelines and orchestration, quality, governance, data contracts, vector databases, eventual consistency.
> resources/troubleshooting/spark-job-performance.md:92: ## Problem 2: Data skew
> learn/concepts/sql-joins-explained.md:200: In a distributed warehouse (BigQuery, Snowflake, Redshift, Spark) there is one more decision: **broadcast** the small table to every worker, or **shuffle** both tables across the network by join key. Shuffles are where large joins spend their time and money. Joining a huge fact to small dimensions, which is what a star schema does, is cheap precisely because the dimensions can be broadcast.

### Done when

- `test -f learn/concepts/spark-shuffles-and-skew.md`
- `grep -qF 'broadcast(' learn/concepts/spark-shuffles-and-skew.md`
- `grep -qF '## Check yourself' learn/concepts/spark-shuffles-and-skew.md`
- `grep -qF '(./spark-shuffles-and-skew.md)' learn/concepts/README.md`
- `python3 .github/scripts/check-readme-counts.py --check`
- `python3 .github/scripts/check-internal-links.py`
- `python3 .github/scripts/check-code-fences.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-005: Concept page - semantic layers (one definition of a metric) in five minutes

- status: approved
- added: 2026-11-24
- source: TODO.md line 29 "Next concept candidates (backup/PITR done 2026-11-07): Query plans, Spark shuffles and skew, and semantic layers now have long-form pages under `resources/troubleshooting/` and `resources/architecture-patterns/`; a 5-minute concept page each would still help."
- allow: `learn/concepts/semantic-layers-explained.md`, `learn/concepts/README.md`, `learn/README.md`, `README.md`
- after: Q-004

### Spec

Create `learn/concepts/semantic-layers-explained.md`, a 5-to-9-minute concept page in the house style of `learn/concepts/backup-and-point-in-time-restore.md` (front matter with `last-updated: 2026-11-24`, `applies-to`, `difficulty`, `reading-time`; H1; a `> **N-minute read. ...**` tagline; "The one-line answer"; a small worked example; "Common mistakes"; "Official docs"; "What to look at next"; and a `## Check yourself` section of 3-4 questions with `<details markdown="1">` answers, as in `learn/concepts/warehouse-cost-control.md`). Content for a reader who has not yet seen two dashboards disagree: the problem (two teams compute "revenue" in two BI tools and get two numbers), what a semantic layer holds (metrics, dimensions, joins, grain, access rules defined once), where it can live (in the BI tool, in the warehouse, or in a separate metrics layer that many tools query), a decision rule for when a team needs one (several consumers or tools, versus a single dashboard where a view is enough), and a small worked example: the same "net revenue" defined twice in raw SQL with different filters, then defined once as a governed view or a YAML metric definition. Say on the page whether the example was run. Do not make vendor claims about product features; for "Official docs" link only vendor documentation pages that you fetch and confirm resolve (for example the dbt semantic layer docs on docs.getdbt.com and the Looker LookML docs on cloud.google.com), or omit the vendor link.

Covered elsewhere: resources/architecture-patterns/semantic-layer.md (long-form pattern: reference design, implementation options, choosing, trade-offs, failure modes, cost, production checklist), learn/concepts/data-modeling-for-analytics.md (one paragraph at line 96 naming metrics layers), learn/concepts/analytics-engineering-and-dbt.md (line 174 mentions the dbt platform semantic layer), learn/concepts/oltp-vs-olap.md (line 110 mentions semantic layers in passing), learn/glossary.md (line 205 one-line definition), resources/interview-prep/analytics-engineer-interview.md (interview questions), resources/service-comparison-bi-tools.md (BI tool comparison), topics/analytics-and-bi.md (topic hub). The long-form pattern is an architecture guide for a person designing one; no `learn/concepts/` page teaches the idea from first principles (`git ls-files learn/concepts` shows 30 files, none about semantic layers). Do not copy the pattern page: link to it, to the modeling page and to the dbt page under "What to look at next".

Also add one row to the "Analytics and modeling" table in `learn/concepts/README.md` after the Warehouse cost control row, and run `python3 .github/scripts/check-readme-counts.py --fix` so the concept-page counts in `README.md` and `learn/README.md` update (these are the only files that script rewrites). It is `after` Q-004 because all three items edit the same count line; if Q-003 and Q-004 have landed the count already includes them.

> learn/concepts/README.md:55: | [Warehouse cost control](./warehouse-cost-control.md) | The bill moved and nobody knows why |
> learn/README.md:33: - **[Concepts](./concepts/)** - 29 topic pages, 5-15 min each. SQL joins, window functions, indexes, transactions and ACID, OLTP vs OLAP, replication and sharding, SQL vs NoSQL, ETL vs ELT, change data capture, batch vs streaming, windows and watermarks, queues vs streams, warehouses vs lakes vs lakehouses, modeling and slowly changing dimensions, dbt, file formats and partitioning, pipelines and orchestration, quality, governance, data contracts, vector databases, eventual consistency.
> resources/architecture-patterns/semantic-layer.md:67: ## Why "define once" is harder than it looks
> learn/concepts/data-modeling-for-analytics.md:96: Even with a clean star, the definition of a metric tends to live in whichever dashboard needed it first. A **semantic** or **metrics layer** (dbt's semantic layer, Cube, LookML) moves those definitions into version-controlled code that every tool reads.

### Done when

- `test -f learn/concepts/semantic-layers-explained.md`
- `grep -qF '## Check yourself' learn/concepts/semantic-layers-explained.md`
- `grep -qF '(./semantic-layers-explained.md)' learn/concepts/README.md`
- `grep -qF '../../resources/architecture-patterns/semantic-layer.md' learn/concepts/semantic-layers-explained.md`
- `python3 .github/scripts/check-readme-counts.py --check`
- `python3 .github/scripts/check-internal-links.py`
- `python3 .github/scripts/check-code-fences.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-006: Interview guide - data analyst (metrics, experiments, dashboard critique)

- status: done
- added: 2026-12-02
- source: docs/content-gaps-2026-11-25.md Wave 3 "Data analyst interview guide" (checked: 5 guides in resources/interview-prep/, none for analysts)
- allow: `resources/interview-prep/data-analyst-interview.md`, `resources/certification-roadmap-data-analyst.md`, `topics/analytics-and-bi.md`, `README.md`
- result: 2026-12-03 loop/queue-q-006 (not pushed) - done-when + gate passed, reviewer approved: New analyst guide meets the spec, all worked numbers check out by hand, links and counts pass, only allowlisted files ch

### Spec

Create `resources/interview-prep/data-analyst-interview.md` in the house style of `resources/interview-prep/analytics-engineer-interview.md` (front matter with `last-updated: 2026-12-02`, `difficulty`, `reading-time`; H1; short intro; a `## The typical loop` section; numbered `## Round N: ...` sections with worked questions and strong short answers; `## Questions to expect and strong short answers`; `## Practise like this`; `## Related`). Rounds to cover: (1) metrics and business cases (define a metric, pick a north-star plus guardrail metrics, diagnose "signups dropped 10 percent" by slicing by segment, channel, platform and time before guessing a cause); (2) experiments and basic statistics (A/B test setup, sample ratio, what a p-value and a confidence interval do and do not say, why peeking and many comparisons inflate false positives, practical versus statistical significance); (3) dashboard critique (given a described dashboard, name what is misleading: truncated axes, unlabelled units, mixed grains, vanity metrics, no definition of the metric); (4) SQL: a short section that links to `./sql-interview-guide.md` and does not repeat its problems; (5) stakeholders and behaviour (turning a vague request into a question, communicating an uncertain result). Keep it generic and defensive: no vendor product claims, so no vendor URL is needed. Any worked numeric example must be computed in the page and checkable by hand.

Covered elsewhere: resources/interview-prep/sql-interview-guide.md (the SQL round only), resources/interview-prep/analytics-engineer-interview.md (dbt layering, tests, SCDs, a metric-definition round at line 256), resources/certification-roadmap-data-analyst.md (cert path; links the SQL guide at line 32), resources/architecture-patterns/semantic-layer.md (metric definitions), topics/analytics-and-bi.md (hub listing two interview guides). A repo search for 'A/B test', 'statistical significance', 'dashboard critique' and 'p-value' returned only exams/gcp/data-engineer notes, AWS CloudFront and ElastiCache service pages and the gap doc, none an analyst interview page.

Also: link the new guide from `resources/certification-roadmap-data-analyst.md` (append it to the SQL line), add one bullet after the SQL interview bullet in `topics/analytics-and-bi.md`, add it to the `Interview prep:` list in `README.md` and change the `5 interview prep guides` bullet there to 6 with the new role added. Run `python3 .github/scripts/check-readme-counts.py --fix`; it rewrites only the interview-prep counts in `README.md`.

> resources/certification-roadmap-data-analyst.md:32: - SQL: joins, grouping, window functions. See [SQL joins](../learn/concepts/sql-joins-explained.md) and [window functions](../learn/concepts/window-functions-explained.md), then the [SQL interview guide](./interview-prep/sql-interview-guide.md).
> topics/analytics-and-bi.md:56: - [Interview: SQL](../resources/interview-prep/sql-interview-guide.md) - the query patterns analytics roles are tested on
> README.md:146: - ✅ **5 interview prep guides** - data engineer, analytics engineer, DBA, SQL with worked problems, data modeling and pipeline design
> README.md:196: - **Interview prep:** [Data engineer](./resources/interview-prep/data-engineer-interview.md) · [SQL](./resources/interview-prep/sql-interview-guide.md) · [Data modeling and pipeline design](./resources/interview-prep/data-modeling-system-design-interview.md) · [Analytics engineer](./resources/interview-prep/analytics-engineer-interview.md) · [DBA](./resources/interview-prep/dba-interview.md)

### Done when

- `test -f resources/interview-prep/data-analyst-interview.md`
- `grep -qF '## Round 2' resources/interview-prep/data-analyst-interview.md`
- `grep -qF './sql-interview-guide.md' resources/interview-prep/data-analyst-interview.md`
- `grep -qF 'data-analyst-interview.md' resources/certification-roadmap-data-analyst.md`
- `grep -qF '6 interview prep guides' README.md`
- `python3 .github/scripts/check-readme-counts.py --check`
- `python3 .github/scripts/check-internal-links.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-007: DP-900 guide - add Microsoft Fabric and data roles, match the study guide outline

- status: done
- added: 2026-12-04
- source: TODO.md line 67 "2026-12-15 Re-verify the 8 fact-sheets (DP-900, Confluent x2, GCP x2, MongoDB x3) (2026-05-03) on vendor pages" (DP-900 content only), docs/freshness.md (azure/dp-900 at 2026-05-03), Microsoft DP-900 study guide read 2026-12-04
- allow: `exams/azure/dp-900/README.md`, `exams/azure/dp-900/fact-sheet.md`, `exams/azure/dp-900/notes/analytics-workloads-azure.md`, `exams/azure/dp-900/notes/core-data-concepts.md`
- result: 2026-12-05 loop/queue-q-007 (not pushed) - done-when + gate passed, reviewer approved: Domains match the July 21, 2026 study guide; the Fabric and RTI facts match the two Fabric pages; the Stream Analytics a

### Spec

Vendor pages (fetch all three before writing, and state only what they show):
- https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-900 (the skills measured; its analytics domain names "Microsoft cloud services for large-scale analytics, including Azure Databricks and Microsoft Fabric", "Microsoft cloud services for real-time analytics", and its first domain has "Identify roles and responsibilities for data workloads" for database administrators, data engineers and data analysts)
- https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview (Fabric workloads and OneLake)
- https://learn.microsoft.com/en-us/fabric/real-time-intelligence/overview (Real-Time hub, Eventstreams, Eventhouses, Activator)

The gap: a search of `exams/azure/dp-900/` for "Microsoft Fabric", "Fabric", "Real-Time Intelligence", "Eventstream" and "Eventhouse" returns nothing, although the study guide names Microsoft Fabric. The practice question page already asks about it, so a reader meets it in questions that the guide never teaches. The two notes files also have no section on data roles (the fact sheet has a short one at line 60).

Changes:
1. `README.md` of the cert: rewrite the `## Exam Domains` section so its four domains and sub-bullets follow the study guide's current skills measured (same weights). Do not keep bullets under a domain that the study guide does not list there (for example the HDInsight, Azure Analysis Services, Azure IoT Hub and Azure Database for MariaDB bullets), and make no claim about any of those services being retired. Leave the title, `**Exam Details:**` and everything outside that section as it is.
2. `fact-sheet.md`: rewrite `## Exam Skills Measured (Current Version)` to follow the same skills measured, and add a `### Microsoft Fabric` subsection under `## Domain 4: Analytics Workloads on Azure (25-30%)` with links to the two Fabric pages above. Do not delete the existing service sections, and do not change the frontmatter `last-updated` (the full fact-sheet re-verify stays on the TODO line).
3. `notes/analytics-workloads-azure.md`: add a `## Microsoft Fabric` section before `## Analytics and Visualization` covering what Fabric is (a SaaS analytics platform), OneLake, the Data Factory, Data Engineering, Data Warehouse, Real-Time Intelligence and Power BI workloads in one table, and a `### Real-Time Intelligence` subsection (Real-Time hub, Eventstreams, Eventhouses queried with KQL, Activator). End with a short decision table for the exam: which of Fabric, Azure Databricks or Azure Stream Analytics fits a described need. Take each Azure Stream Analytics and Azure Databricks statement from what the existing sections of this note already say.
4. `notes/core-data-concepts.md`: add a `## Data Roles and Responsibilities` section before `## Analytics Techniques` with a table of database administrator, data engineer and data analyst (main tasks, one example request each) and a two-line rule for telling them apart. Keep it consistent with the fact sheet's `### Data Roles and Responsibilities`.

Covered elsewhere: exams/azure/dp-900/fact-sheet.md (short data roles section with links; no Fabric), resources/practice-questions/azure-data-fundamentals-dp-900.md (questions with explanations on data roles, Fabric and Real-Time Intelligence), exams/azure/dp-600/README.md (Fabric analytics engineer guide), exams/azure/dp-600/fact-sheet.md (Fabric, DP-600 depth), exams/azure/dp-600/practice-plan.md (DP-600 plan), exams/azure/dp-600/flashcards.csv (Fabric cards), exams/azure/dp-600/notes/microsoft-fabric-overview.md (long Fabric overview at DP-600 depth), exams/azure/dp-600/notes/data-engineering-fabric.md (Fabric ingestion and engineering), exams/azure/dp-600/notes/analytics-reporting-fabric.md (Fabric reporting), exams/azure/dp-600/notes/semantic-models-lifecycle-discovery.md (semantic models in Fabric), exams/azure/dp-700/README.md (Fabric data engineer guide), exams/azure/dp-700/fact-sheet.md (DP-700 facts), exams/azure/dp-700/practice-plan.md (DP-700 plan), exams/azure/dp-700/scenarios.md (Fabric scenarios), exams/azure/dp-700/flashcards.csv (Fabric cards), exams/azure/dp-700/notes/01-fabric-architecture-and-workspaces.md (Fabric architecture), exams/azure/dp-700/notes/02-ingestion-pipelines-eventstream.md (Eventstream), exams/azure/dp-700/notes/06-airflow-database-projects-rti-shortcuts.md (Real-Time Intelligence, shortcuts), exams/azure/dp-300/README.md (mentions Fabric), exams/azure/dp-300/notes/database-administration-overview.md (mentions Fabric), exams/azure/dp-300/notes/sql-deployment-management.md (SQL database in Fabric), exams/azure/dp-420/README.md (mentions Fabric), exams/azure/dp-420/fact-sheet.md (mentions Fabric), exams/azure/dp-420/notes/cosmos-db-fabric-fleets-resilience.md (Cosmos DB with Fabric), exams/azure/README.md (Azure index naming Fabric), resources/practice-questions/azure-cosmos-db-dp-420.md (Fabric in DP-420 questions), resources/practice-questions/azure-database-administrator-dp-300.md (Fabric in DP-300 questions), resources/practice-questions/azure-fabric-analytics-dp-600.md (DP-600 questions), resources/practice-questions/azure-fabric-data-engineer-dp-700.md (DP-700 questions), resources/practice-questions/README.md (lists the Fabric question sets), resources/service-comparison-bi-tools.md (Fabric among BI tools), resources/service-comparison-etl-orchestration.md (Fabric among ETL tools), resources/service-comparison-warehouses.md (Fabric among warehouses), resources/migration-guides/warehouse-to-cloud-migration.md (Fabric as a target), resources/hands-on-projects/labs-by-cert.md (lists Fabric certs), resources/architecture-patterns/medallion-architecture.md (mentions Fabric), resources/architecture-patterns/semantic-layer.md (mentions Fabric), resources/architecture-patterns/streaming-analytics.md (mentions Fabric streaming), resources/architecture-patterns/cdc-to-lakehouse.md (mentions Fabric), resources/certification-roadmap-analytics-engineer.md (Fabric cert path), topics/streaming.md (links Fabric streaming material), learn/glossary.md (mentions Fabric), learn/youtube.md (mentions Fabric), learn/concepts/warehouses-lakes-lakehouses.md (mentions Fabric), docs/content-gaps-2026-11-25.md (review notes), docs/verification-2026-11-07.md (verification ledger), CHANGELOG.md (history), docs/certs.json (cert names that include Fabric), resources/certification-roadmap-data-analyst.md (what a data analyst does), resources/interview-prep/data-analyst-interview.md (the analyst role, from an interview angle), learn/concepts/data-governance-and-catalogs.md (owner and steward roles, not the three DP-900 job roles). None of these is the DP-900 guide's own teaching text: this item adds that, at fundamentals depth, and links to the DP-600 overview note for readers who want more.

> exams/azure/dp-900/README.md:16: ## Exam Domains
> exams/azure/dp-900/README.md:63: ### 4. Describe an Analytics Workload on Azure (25-30%)
> exams/azure/dp-900/README.md:78:   - HDInsight
> exams/azure/dp-900/fact-sheet.md:60: ### Data Roles and Responsibilities
> exams/azure/dp-900/fact-sheet.md:240: ## Domain 4: Analytics Workloads on Azure (25-30%)
> exams/azure/dp-900/fact-sheet.md:542: ## Exam Skills Measured (Current Version)
> exams/azure/dp-900/notes/analytics-workloads-azure.md:490: ## Analytics and Visualization
> exams/azure/dp-900/notes/core-data-concepts.md:145: ## Analytics Techniques

### Done when

- `grep -qF 'Microsoft Fabric' exams/azure/dp-900/README.md`
- `grep -qF '### Microsoft Fabric' exams/azure/dp-900/fact-sheet.md`
- `grep -qF '## Microsoft Fabric' exams/azure/dp-900/notes/analytics-workloads-azure.md`
- `grep -qF '### Real-Time Intelligence' exams/azure/dp-900/notes/analytics-workloads-azure.md`
- `grep -qF '## Data Roles and Responsibilities' exams/azure/dp-900/notes/core-data-concepts.md`
- `bash .github/scripts/validate-cert-structure.sh`
- `bash .github/scripts/validate-frontmatter.sh`
- `python3 .github/scripts/check-internal-links.py`
- `python3 .github/scripts/check-code-fences.py`

## Q-008: DEA-C01 data stores note - add vector indexes and database locks from Domain 2

- status: done
- added: 2026-12-11
- source: Search Console 28 days: /exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores, 46 impressions, position 7.8, 0 clicks; AWS DEA-C01 exam guide Domain 2 read 2026-12-11 (skills 2.1.3, 2.1.6, 2.1.8, 2.4.6)
- allow: `exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md`
- result: 2026-12-13 loop/queue-q-008 (not pushed) - done-when + gate passed, reviewer approved: Both sections match the six vendor pages and the repo's HNSW/IVF table, stay inside the allowlisted file, remove nothing

### Spec

The gap: the AWS exam guide for Domain 2 (https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01-domain2.html) lists "Skill 2.1.3: Apply storage services to appropriate use cases (for example, using indexing algorithms like Hierarchical Navigable Small Worlds [HNSW] with Amazon Aurora PostgreSQL and using Amazon MemoryDB for fast key/value pair access)", "Skill 2.1.6: Manage locks to prevent access to data (for example, Amazon Redshift, Amazon RDS)", "Skill 2.1.8: Describe vector index types (for example, HNSW, IVF)" and "Skill 2.4.6: Describe vectorization concepts (for example, Amazon Bedrock knowledge base)". A case-insensitive search of `exams/aws/associate/data-engineer-dea-c01/` for "HNSW", "IVF", "vector" and "MemoryDB" returns nothing, and a search there for "lock" finds only an S3 Object Lock line in note 05. `resources/practice-questions/aws-data-engineer-associate.md` has no "vector" or "lock" either.

Add two sections to `exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md`, in the note's existing short style (bullets, a table, an "Exam triggers" list). Do not delete existing text. Fetch each vendor page below before writing and state only what it shows.

1. `## Locks in Redshift and RDS`, placed before `## Catalog and lake governance`:
   - Redshift, from https://docs.aws.amazon.com/redshift/latest/dg/r_LOCK.html : `LOCK` takes a table-level ACCESS EXCLUSIVE lock, is only meaningful inside a transaction block, makes reads and writes from other sessions wait, and is released when the transaction completes; DROP TABLE and TRUNCATE create exclusive locks; lock conflicts are logged in `STL_TR_CONFLICT`. Include a short `begin; lock ...; ... commit;` SQL example.
   - Redshift diagnosis, from https://docs.aws.amazon.com/redshift/latest/dg/r_STV_LOCKS.html : `STV_LOCKS` shows current table updates and is visible only to superusers; `SVV_TRANSACTIONS` identifies open transactions and lock contention.
   - RDS and Aurora PostgreSQL, from https://www.postgresql.org/docs/current/explicit-locking.html : `SELECT ... FOR UPDATE` locks the returned rows until the transaction ends; PostgreSQL detects deadlocks and aborts one transaction; acquiring locks in a consistent order avoids them. Say that this bullet is about the PostgreSQL engine.
   - Two or three exam triggers (stop others reading a table during a reload; find what is blocking a load; stop two workers updating the same row).
   - Link `../../../../../resources/troubleshooting/deadlocks-and-lock-waits.md` for diagnosis depth instead of repeating it.

2. `## Vector indexes and vector stores`, placed before `## When to pick which store`:
   - Two sentences on vectorization with an Amazon Bedrock knowledge base, from https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html : source data is split into chunks, chunks are converted to embeddings and written to a vector index; at query time the query is embedded and similar chunks are retrieved.
   - A table comparing HNSW and IVF (idea and trade-off), consistent with the table in `learn/concepts/vector-databases-for-data-engineers.md`.
   - Aurora PostgreSQL, from https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.VectorDB.html : the `pgvector` extension, HNSW indexing with pgvector 0.5.0 or higher, and use as a Bedrock knowledge base store. Include the page's `CREATE INDEX ... USING hnsw (embedding vector_cosine_ops)` form.
   - MemoryDB, from https://docs.aws.amazon.com/memorydb/latest/devguide/vector-search-overview.html : two index algorithms, Flat (exact, brute force, slow on large indexes) and HNSW (approximate, much faster). Do not say MemoryDB offers IVF.
   - Exam triggers, and one `| Vector similarity search | ... |` row in the `## When to pick which store` table naming Aurora PostgreSQL with pgvector or MemoryDB. A MemoryDB mention for fast key/value access cites the exam guide skill 2.1.3.
   - Link `../../../../../learn/concepts/vector-databases-for-data-engineers.md` rather than repeating its pipeline material.

Covered elsewhere: learn/concepts/vector-databases-for-data-engineers.md (generic HNSW/IVF table, where vectors can live, pgvector SQL; not tied to MemoryDB, Bedrock knowledge bases or the exam), learn/concepts/indexes-explained.md (mentions vector indexes), learn/concepts/sql-vs-nosql.md (mentions vector stores), learn/concepts/time-series-and-graph-databases.md (mentions vector databases), learn/concepts/README.md (links the vector page), learn/README.md (lists vector databases), learn/glossary.md (short definitions of vector and lock terms), learn/data-from-scratch.md (mentions vectors and locks), learn/which-site.md (points vector topics between sites), topics/databases.md (hub links for vectors and locks), topics/data-engineering.md (hub mention of vectors), topics/README.md (mentions vectors), exams/aws/specialty/database-dbs-c01/README.md (names MemoryDB, retired specialty), exams/aws/specialty/database-dbs-c01/fact-sheet.md (MemoryDB facts), exams/aws/specialty/database-dbs-c01/practice-plan.md (MemoryDB study items), exams/aws/specialty/database-dbs-c01/notes/03-management-operations.md (row-lock wait event), exams/aws/specialty/database-dbs-c01/notes/04-monitoring-troubleshooting.md (RDS and Aurora lock waits and deadlocks), exams/aws/specialty/database-dbs-c01/scenarios.md (lock-wait scenario), resources/certification-roadmap-database-specialist.md (mentions MemoryDB or vectors), resources/troubleshooting/deadlocks-and-lock-waits.md (full lock diagnosis guide), resources/troubleshooting/slow-sql-query-diagnosis.md (lock waits as a cause), resources/troubleshooting/replication-lag.md (mentions blocking), resources/troubleshooting/spark-job-performance.md (mentions vectorized execution), exams/snowflake/snowpro-advanced-data-engineer/README.md (matches the vector search), exams/snowflake/snowpro-advanced-architect/README.md (matches the vector search), exams/snowflake/snowpro-advanced-administrator/README.md (matches the vector search), exams/snowflake/snowpro-advanced-data-engineer/notes/04-snowpark-python-java-scala.md (vectorized Python code), exams/snowflake/snowpro-advanced-data-engineer/notes/05-udfs-and-stored-procedures.md (vectorized UDFs), exams/snowflake/snowpro-advanced-data-engineer/practice-plan.md (mentions vectorized UDFs or vectors), exams/snowflake/snowpro-advanced-data-engineer/scenarios.md (mentions vectorized UDFs or vectors), exams/snowflake/snowpro-advanced-architect/notes/04-snowpark.md (mentions vectorized UDFs or vectors), resources/practice-questions/snowflake-snowpro-advanced-data-engineer.md (mentions vectors), resources/practice-questions/databricks-data-engineer-associate.md (mentions vectors), resources/practice-questions/databricks-data-engineer-professional.md (mentions vectors), resources/practice-questions/databricks-apache-spark-developer-associate.md (mentions vectors), exams/databricks/data-engineer-professional/README.md (mentions vectors), exams/databricks/data-engineer-professional/fact-sheet.md (mentions vectors), exams/databricks/data-engineer-professional/flashcards.csv (mentions vectors), exams/databricks/data-engineer-professional/practice-plan.md (mentions vectors), exams/databricks/data-engineer-professional/strategy.md (mentions vectors), exams/databricks/data-engineer-professional/notes/02-data-ingestion-acquisition.md (mentions vectors), exams/databricks/data-engineer-professional/notes/06-cost-performance-optimisation.md (mentions vectors), exams/databricks/data-engineer-professional/notes/07-security-compliance.md (mentions vectors), exams/databricks/data-engineer-professional/notes/09-debugging-deploying.md (mentions vectors), exams/databricks/data-engineer-professional/notes/10-data-modelling.md (mentions vectors), exams/databricks/data-engineer-associate/notes/06-troubleshooting-monitoring-optimization.md (mentions vectors), exams/databricks/data-analyst-associate/fact-sheet.md (mentions vectors), exams/databricks/data-analyst-associate/flashcards.csv (mentions vectors), exams/databricks/data-analyst-associate/notes/05-analyzing-queries.md (mentions vectors), exams/databricks/apache-spark-developer-associate/flashcards.csv (mentions vectors), exams/databricks/apache-spark-developer-associate/notes/03-dataframe-api-applications.md (mentions vectors), exams/databricks/apache-spark-developer-associate/notes/07-pandas-api-on-spark.md (vectorized pandas code), README.md (links the vector and lock pages), STUDY-HUB.md (links the lock guide), CHANGELOG.md (history), learn/concepts/transactions-and-acid.md (locking and FOR UPDATE basics), learn/concepts/eventual-consistency.md (mentions locking and vectors), resources/interview-prep/dba-interview.md (lock questions), resources/hands-on-projects/debezium-cdc-to-lakehouse.md (mentions locks), resources/budget-study-plan.md (matches the lock search), resources/playlist-data-engineer-1hour.md (mentions vectors), resources/architecture-patterns/open-table-formats-compared.md (deletion vectors), resources/architecture-patterns/cdc-to-lakehouse.md (mentions vectors), resources/practice-questions/azure-cosmos-db-dp-420.md (Cosmos DB vector search), resources/practice-questions/mongodb-associate-developer.md (Atlas vector search), resources/practice-questions/mongodb-associate-atlas-administrator.md (Atlas vector search), resources/practice-questions/mongodb-associate-dba.md (matches the lock search), exams/azure/dp-420/README.md (Cosmos DB vector search), exams/azure/dp-420/fact-sheet.md (Cosmos DB vector indexes), exams/azure/dp-420/practice-plan.md (vector study items), exams/azure/dp-420/flashcards.csv (vector cards), exams/azure/dp-420/notes/cosmos-db-ai-retrieval-agent-memory.md (Cosmos DB vector retrieval), exams/azure/dp-420/notes/cosmos-db-fabric-fleets-resilience.md (mentions vectors), exams/azure/dp-300/notes/performance-monitoring-optimization.md (SQL Server blocking and deadlocks), exams/azure/dp-300/fact-sheet.md (SQL Server locking), exams/gcp/cloud-database-engineer/fact-sheet.md (Google Cloud database locks), exams/gcp/cloud-database-engineer/notes/database-operations-and-performance.md (lock diagnosis on Google Cloud), exams/gcp/cloud-database-engineer/notes/database-design-and-implementation.md (locking on Google Cloud), exams/databricks/apache-spark-developer-associate/notes/02-using-spark-sql.md (matches the lock search). None of these teaches these four skills inside the DEA-C01 guide.

> exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md:1: # 03 - Data Stores (Domain 2, ~26% of exam)
> exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md:200: ## Catalog and lake governance
> exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md:243: ## When to pick which store
> exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md:254: | Caching | ElastiCache |

### Done when

- `grep -qF '## Locks in Redshift and RDS' exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md`
- `grep -qF 'STV_LOCKS' exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md`
- `grep -qF '## Vector indexes and vector stores' exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md`
- `grep -qF 'HNSW' exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md`
- `grep -qF 'MemoryDB' exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md`
- `grep -qF 'vector-databases-for-data-engineers.md' exams/aws/associate/data-engineer-dea-c01/notes/03-data-stores.md`
- `bash .github/scripts/validate-cert-structure.sh`
- `bash .github/scripts/validate-frontmatter.sh`
- `python3 .github/scripts/check-internal-links.py`
- `python3 .github/scripts/check-code-fences.py`

## Q-009: psql command cheat sheet - connect, inspect, run files, copy

- status: approved
- added: 2026-12-29
- source: docs/content-gaps-2026-11-25.md Wave 5 "Command cheat sheets (one page each ...): psql, DuckDB CLI, dbt, Kafka CLI, PySpark" and its gap table line 36 "No SQL/CLI cheat sheets (DuckDB, dbt, psql, kafka CLI, PySpark)" (this item is the psql page only)
- allow: `resources/psql-cheat-sheet.md`, `learn/day-one/local-practice-database.md`

### Spec

Create `resources/psql-cheat-sheet.md`: a one-page reference (front matter with `last-updated: 2026-12-29`, `difficulty: beginner`, `reading-time: 5 min`; an H1; a two-line intro; a `Tested:` line saying on which PostgreSQL image and date the commands were run) with these sections, each a small table or code block: (1) `## Connect` with the flags `-h`, `-U`, `-d`, and `-c` / `-f`, plus the Docker form `docker exec -it practice-pg psql -U postgres` used in the day-one page; (2) `## Look around` with `\l`, `\dn`, `\dt`, `\di`, `\d table_name`, `\conninfo`; (3) `## Run SQL from a file or a one-liner` (`-f file.sql`, `-c 'select 1'`, `\i file.sql`, `\o file`); (4) `## Load and export CSV` with `\copy` (client-side, versus server-side `COPY`); (5) `## Get help and leave` with `\h` and `\q`. The builder must run every command in the page against a local `postgres` Docker container and say so on the page; drop any command it cannot run. Vendor facts come only from https://www.postgresql.org/docs/current/app-psql.html (fetched 2026-12-29): `\d name` shows "all columns, their types, the tablespace (if not the default) and any special attributes such as `NOT NULL` or defaults"; `\l` lists "the databases in the server and show their names, owners, character set encodings, and access privileges"; `\dn` "Lists schemas (namespaces)"; `\conninfo` "Outputs information about the current database connection"; `\copy` "Performs a frontend (client) copy"; `\i` "Reads input from the file filename and executes it as though it had been typed on the keyboard"; `\o` "Arranges to save future query results to the file filename or pipe future results to the shell command command"; `\q` "Quits the psql program"; `\h` "Gives syntax help on the specified SQL command"; `-c` "Specifies that psql is to execute the given command string"; `-f` "Read commands from the file filename, rather than standard input". Do not state anything about `\x`, `\timing` or `\?` unless the builder fetches the page's later text and quotes it. End with `## Related` linking `../learn/day-one/local-practice-database.md` and `./troubleshooting/deadlocks-and-lock-waits.md`.

Also edit `learn/day-one/local-practice-database.md` to add one link to the new sheet at the end of line 152.

Covered elsewhere: learn/day-one/local-practice-database.md (line 136 `psql -f`, line 150 `\copy` note, line 152 interactive prompt, `\q` and `\d orders`: three lines of use, no reference), resources/hands-on-projects/backup-and-restore-drill.md (psql -c and -tc inside a drill), resources/hands-on-projects/debezium-cdc-to-lakehouse.md (psql heredocs inside a lab), resources/troubleshooting/deadlocks-and-lock-waits.md (two-session psql runs), resources/troubleshooting/replication-lag.md (psql -c calls), resources/interview-prep/dba-interview.md (line 297 mentions two psql sessions), exams/gcp/cloud-database-engineer/notes/database-security-and-compliance.md (psql in a security note), docs/content-gaps-2026-11-25.md (the gap table). `git ls-files resources` shows no cheat-sheet page; each page above uses psql in passing and none lists the meta-commands. Searched: 'psql', 'cheat sheet' across the repo.

> learn/day-one/local-practice-database.md:152: To get an interactive prompt, run `docker exec -it practice-pg psql -U postgres`, type queries ending in `;`, and `\q` to leave. `\d orders` describes the table.
> docs/content-gaps-2026-11-25.md:96: - **Command cheat sheets** (one page each, or one page with a section per tool): psql, DuckDB CLI, dbt,

### Done when

- `test -f resources/psql-cheat-sheet.md`
- `grep -qF '## Load and export CSV' resources/psql-cheat-sheet.md`
- `grep -qF 'frontend (client) copy' resources/psql-cheat-sheet.md`
- `grep -qF 'psql-cheat-sheet.md' learn/day-one/local-practice-database.md`
- `python3 .github/scripts/check-internal-links.py`
- `python3 .github/scripts/check-code-fences.py`
- `bash .github/scripts/validate-frontmatter.sh`
