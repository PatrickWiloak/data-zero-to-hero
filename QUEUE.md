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
