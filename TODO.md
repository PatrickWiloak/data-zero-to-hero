# TODO

Working task list for **data-zero-to-hero** (Data Zero to Hero, https://data.noblerworks.com/). Read this at the start of a work session and keep it current as work completes - check items off with a date, add follow-ups as they surface. History lives in git and CHANGELOG.md.

---

## llms.txt (2026-12-09)

- [x] ✅ 2026-12-09 live, 200. Was: 2026-12-10 (Claude) after the deploy, check `curl -sI https://data.noblerworks.com/llms.txt` is 200 and the key-facts numbers match the home page; then tick engineering-standards TODO (llms.txt, rule 8).

## Search pruning (2026-12-02)

- [ ] 2027-01-13 Judge: Search Console `sc-domain:noblerworks.com`, pages on data.noblerworks.com with impressions in the last 14 days vs 161 (2026-11-17..30). Still mostly "Crawled - currently not indexed" (URL Inspection)? Prune deeper: zero-impression `resources/` leaves next.
- [x] 2026-12-02 Template pages + housekeeping noindexed and out of the sitemap (513 -> 407 URLs); 24 exam landing pages link to their gitGood practice page. Old github.io addresses checked: all 301 here, no duplicates.

## Exam-change alerts (2026-11-24) - noblerworks CHANGELOG 2026-11-24
- [x] 2026-11-24 Exam-alerts box ON in all four sites (backend live, OPTIONS 204, test signup 200). Check 2026-11-25 that the first daily run logged `z2h.alerts_run` with a baseline.

## ✍️ Content refill (loop content-refill; nobler-os docs/LOOPS.md)
- [x] 2026-12-13 Pat: review 1 loop-drafted guide page(s) ("Spark shuffles and data skew explained"), then `publish per drafts/README.md: drafts/learn/concepts/spark-shuffles-and-skew.md` ✅ 2026-12-19 published after a Spark 4.3.0 docs check (21cf75e)
- [x] 2026-12-06 Pat: review 1 loop-drafted guide page(s) ("Query plans and EXPLAIN: reading what the database actually does"), then `publish per drafts/README.md: drafts/learn/concepts/query-plans-and-explain.md` ✏️ 2026-12-09 (todo-sweep): still open - draft still sits in drafts/learn/concepts/ (added a6828fa), no published copy under learn/ and no later publish commit in git log ✅ 2026-12-19 published after a PG 19 / MySQL 8.4 docs check (21cf75e)
- [x] 2026-11-30 Published loop draft "Open table formats compared" to `resources/architecture-patterns/` after a fact-check against the project docs (4 fixes, CHANGELOG 2026-11-30). Not deployed: the `ship data-zero-to-hero --no-deploy` push deploys it.
- [x] 2026-11-29 Pat: from 11-15 the `queue-z2h-data` loop builds content items (gaps, deepening, new certs) from [QUEUE.md](QUEUE.md) on local `loop/queue-q-NNN` branches; read and land each per QUEUE.md "Landing a built item" (expires 14 days). ✏️ 2026-11-25 not yet: no `loop/queue-q-*` branch waiting (QUEUE.md items are approved or done); re-dated to the 11-29 expiry. ✅ 2026-11-30 expired with nothing to land: no loop/queue-q-* branch exists.
- [x] 2026-11-15 Pat: first `content-z2h-data` run (Sundays, pilot since 2026-11-13) drafts into `drafts/`, never built; publish or delete each per [drafts/README.md](drafts/README.md). ✅ 2026-11-30 its drafts published; drafts/ empty.

## Split (2026-10-21)

- [x] 2026-10-21 Split from cloud-data-ai-security-zero-to-hero: data scope, cyan accent, new IndexNow key, Data from Scratch path, family cross-links (CHANGELOG 2026-10-21).
- [x] 2026-10-27 live at data.noblerworks.com. Was: Not deployed: push to `main` deploys via docs-site.yml once the GitHub repo and Pages exist. Pages custom domain `data.noblerworks.com` + DNS CNAME are outside this repo.
- [x] 2026-10-27 topics + description set. After first deploy: `python3 .github/scripts/check-repo-metadata.py --fix` (description + topics; needs admin), then `--check` passes in CI.
- [x] 2026-10-27 social preview uploaded (`assets/brand/social-preview-1280x640.png`; GitHub reports a custom image).
- [x] 2026-11-24 verified (docs audit): Pages run 45446547263 logged `IndexNow accepted: HTTP 200`. Was: After first deploy: `https://data.noblerworks.com/<key>.txt` serves the key in `.github/site/indexnow-key.txt`; the deploy's "Notify IndexNow" step says `accepted` (a first-run 403 is normal; rerun `notify-indexnow.py --all`).
- [x] 2026-11-09 submitted `https://data.noblerworks.com/sitemap.xml` to Search Console via API.
- [x] 2026-10-21 Glossary and YouTube page rewritten data-only (CHANGELOG 2026-10-21 (2)).

## Content (2026-10-21 expansion)

- [x] 2026-11-07 Cross-site learning paths (7 routes, `learn/learning-paths.md`, byte-identical in all four repos, linked from which-site, learn hub and home). Pushed and live (checked 2026-11-24).
- [x] ✅ 2026-12-09 cloud's 12-01 check (79 URLs 200, AI-103/DVA-C03 swap) ported; file byte-identical in all four. Was: 2026-12-07 re-verify every link in `learn/learning-paths.md` against each repo's `git ls-files` (script: loop the URLs through the four trees) and the matching certs against current exam codes.
- [x] Judge 2026-12-13: rerun `build-dbt-project.md` on the current dbt release; if dbt v2 is the pip default by then, retest and update the pinned `dbt-core<2`. ✏️ 2026-11-06 early read: dbt-core is 1.12.6, so the `<2` pin holds; guide not rerun yet. ✏️ 2026-12-06 (todo-sweep): re-dated 2026-12-13 - rerunning the guide needs python/dbt, which this loop lacks; needs a manual rerun. ✏️ 2026-12-14: needs Patrick - manually rerun `build-dbt-project.md` with python/dbt on the current release (check whether dbt v2 is now the pip default; update the `dbt-core<2` pin if so); the loop cannot run python/dbt. ✏️ 2026-12-28: needs Patrick - still open; manually rerun `build-dbt-project.md` with python/dbt (loop has no python/dbt, so it cannot check the pip default or retest the `dbt-core<2` pin). ✅ 2026-12-30 reran end to end in a uv venv: dbt-core 1.12.8 + dbt-duckdb 1.12.0, `dbt build` 28/28 PASS, snapshot + state:modified OK. `<2` pin holds (dbt-core latest 1.12.8; `pip install dbt` = 2.0.20). Fixed 6 generic-test deprecations (args under `arguments:`).
- [x] 2026-11-06 lychee (#7, 11-02): 0 real 404s; 2 dead hosts removed. The rest are cloud.google.com refusing the runner.
- [x] 2026-11-07 "Check yourself" sections (3-4 questions, collapsed answers) added to all 29 `learn/concepts/` pages; strict build renders the `<details>` blocks. Pushed (checked 2026-11-24). New concept pages should get one too.
- [ ] Next concept candidates (backup/PITR done 2026-11-07): Query plans, Spark shuffles and skew, and semantic layers now have long-form pages under `resources/troubleshooting/` and `resources/architecture-patterns/`; a 5-minute concept page each would still help.) ✏️ 2026-12-19 query plans + Spark shuffles concept pages published (21cf75e); semantic layers left.
- [x] 2026-10-22 Resources expansion: 4 patterns, 2 interview guides, 3 troubleshooting guides, warehouse migration guide (CHANGELOG 2026-10-22 (3)).
- [ ] Judge 2026-12-22: re-verify version-sensitive facts in the 2026-10-22 pages - Debezium stable line (3.6), Lakeflow Connect sources, Fabric mirroring preview sources, Google "Lakehouse" (ex-BigLake) naming, Census-in-Fivetran branding. ✏️ 2026-12-30 needs a session: 5 vendor facts across several pages (Debezium line, Lakeflow sources, Fabric mirroring, Google Lakehouse naming, Census/Fivetran); ~30 min of reading + edits.
- [x] 2026-10-22 Postmortems (GitLab 2017, Atlassian 2022) and analytics engineer + DBA interview guides added (CHANGELOG 2026-10-22 (4)).
- [x] ✅ 2026-11-06 dba-interview's link to the security site's Snowflake case study returns 200.

## Patrick

- [ ] **Decide** whether the bio should carry a cert count again. If yes, add a `{{personal_certs}}` token in `build-site.py` fed from one checked-in value.
- [x] ✅ 2026-11-06: 2026-11-05: Database Specialty lapses - `README.md` (top quote and About the Author) and `learn/README.md` bio go from 19x / 14x AWS / 64 to **18x / 13x / 63** (source `go-to-market/claims.md`).
- [ ] Distribution: one useful page each to r/dataengineering and r/SQL, and awesome-data-engineering, linking back.

## Exam currency (from the 2026-10-16 vendor sweep, data exams only)

Confidence in brackets: H = vendor page read, M = vendor page plus search, L = third-party.

- [ ] 2027-03-31: Pat (form wants your details): download the COF-C03 / ADA-C02 / DEA-C02 study-guide PDFs from https://learn.snowflake.com/en/certifications/ into `exams/snowflake/`; then Claude remaps the topic sections to objective level. ✏️ 2026-12-05 (todo-sweep): still open - no PDF under `exams/snowflake/` in this worktree or in git history (all branches); the Snowflake READMEs / fact sheets still say objective level is not checked. Untracked files in the main checkout not checked. ✏️ 2026-12-13 (todo-sweep): still open - re-checked: no PDF under `exams/snowflake/`, no commits touching it since 2026-12-04. ✏️ 2026-12-21 (todo-sweep): still open - no PDF under `exams/snowflake/` (only README/fact-sheet/notes dirs), no commits touching it on any branch since 2026-12-04; download needs Patrick's details on the Snowflake form. ✏️ 2026-12-29 (todo-sweep): still open - no PDF under `exams/snowflake/`, no commits touching it on any branch since 2026-12-20. ✏️ 2026-12-30 re-dated in triage (was 2026-11-22): Gated Snowflake form; no Snowflake exam planned, low value
- [x] 2026-11-25 verified on origin/main (Q-002, 7d5a1bb): DP-300 notes now cover database watcher, SQL DB in Fabric, elastic jobs, Resource Governor, IQP, compression, log shipping.
- [x] 2026-10-22 Databricks DE Professional rebuilt for the 2026-10-09 outline: 10 section notes, README, fact sheet, strategy, plan; bank fully retagged. Page says 10 sections / 59 items, guide PDF 9 / 60.
- [x] 2026-10-22 Databricks DE Associate rebuilt for the May 2026 7-section guide: 7 section notes, README, fact sheet, strategy, plan; bank retagged (no Section 5 question yet).
- [ ] Judge 2027-01-15: recheck the DE Associate exam page and guide for a revision; recheck ABAC DENY policies (Beta) and `SET MANAGED` facts in notes/07.
- [ ] DP-203 is retired: decide whether its guide, practice bank and `labs-by-cert` entry stay as reference or go.
- [ ] "Vertex AI" still appears in `exams/gcp/data-engineer` (renamed Gemini Enterprise Agent Platform 2026-04-22). Sweep with Google's rename table once names settle.
- [x] 2026-11-07 MongoDB Associate Data Modeler guide built from the exam page and Exam Guide v2.0 (validity not stated on any page read).
- [ ] 2027-03-31: Confluent Cloud Certified Operator (CCAC; 90 min, USD 150, 2-year validity per training.confluent.io, read 2026-11-07) not built: the exam guide (course 1159) is a SCORM behind a free training-portal login, so question count and domain weights are unread. Enroll, read it, then build `exams/confluent/cloud-operator`. [M] ✏️ 2026-12-05 (todo-sweep): still open - no `exams/confluent/cloud-operator`, nothing in git log for it; `docs/content-gaps-2026-11-25.md` still lists it blocked on the portal login. ✏️ 2026-12-13 (todo-sweep): still open - exams/confluent has only README.md, no cloud-operator dir, no git log hit; needs Patrick's free training-portal login. ✏️ 2026-12-21 (todo-sweep): still open - exams/confluent still has only certified-administrator and certified-developer, no cloud-operator dir, no git log hit; needs Patrick's portal login. ✏️ 2026-12-29 (todo-sweep): still open - exams/confluent still has only certified-administrator and certified-developer, no cloud-operator dir, no git log hit; needs Patrick's portal login. ✏️ 2026-12-30 re-dated in triage (was 2026-11-22): Needs Confluent portal login; no exam planned, low value
- [ ] Snowflake SPS-C01 retires 2026-11-01 and SEA-C01 / DAA-C01 2026-12-01 [M]; no guides here.

## Tooling (shared with the sibling sites)

- [x] 2026-11-10 Freshness workflow on main; dispatched run 42795033183 green: 79 pages, 8 over 120 days (all `last-updated: 2026-05-03`, 191 d), 17 undated READMEs, none near the 365-day fail.
- [ ] 2026-12-15 Re-verify the 8 fact-sheets (DP-900, Confluent x2, GCP x2, MongoDB x3) (2026-05-03) on vendor pages, bump `last-updated` (365-d fail: 2027-05-03); date or exempt the 17 undated READMEs. `python3 .github/scripts/check-freshness.py --days 120`. ✏️ 2026-12-30 needs a session: 8 vendor pages + bump last-updated + freshness run (~30-45 min).
- [ ] 🟡 `.github/scripts/site_hooks.py` has drifted from ai-zero-to-hero's port - one canonical module the sites vendor (with a sync check), or record the fork. S-M, low.
- [ ] 🟡 `glossary-add-anchors.py`, `glossary-autolink.py`, `glossary-upgrade-existing-links.py` are a documented manual pipeline (`.github/AUTOMATION.md`, CONTRIBUTING); delete only if that pipeline is retired.
- [x] 2026-11-07 Heading-anchor validation folded into `check-internal-links.py` (640 anchors, 0 broken; ids match the strict build's on all 463 comparable pages).
- [x] 2026-11-07 `check-code-fences.py` added (0 unclosed fences); both run in `structure-validate.yml`, blocking.
- [x] 2026-11-07 Port `check-code-fences.py` and the anchor mode of `check-internal-links.py` to cloud-zero-to-hero and security-zero-to-hero (check each repo's slugify setting and emoji pinning first); not edited from this session. ✅ 2026-11-08: already ported; cloud 3258 links, security 2688, data 2042, 0 broken.
- [x] 2026-11-06 MD060 is already off in `.markdownlint.json`.
- [ ] Judge after the first Monday link-check run on this repo: it opens or updates one `link-check` issue (not a new one each week) and lists no real 404s. ✏️ 2026-11-24 (docs audit): the 2026-11-23 run updated open issue #7 (one issue, not a new one; #3 closed earlier) with 18 errors - triage those for real 404s, then tick.

## Content gaps (2026-11-07 review)

Plan: [docs/content-gaps-2026-11-07.md](docs/content-gaps-2026-11-07.md). Cert items are already listed above.

- [x] 2026-11-07 Wave 1: `learn/day-one/` on-ramp (7 pages, samples run; the DuckDB CLI, JupyterLab/VS Code UIs and `pd.read_parquet` were not run - stated on the pages).
- [x] 2026-11-07 Wave 2: service comparisons (warehouses, ETL/orchestration, BI tools) + data analyst and analytics engineer roadmaps. Unverified items are marked on the pages (Tableau, Redshift/Databricks/Snowflake pricing models).
- [ ] Judge 2026-12-22: re-read the vendor pages behind the Wave 2 comparisons (Quick Sight rename, Fabric vs Synapse, Fabric Data Factory, Composer "Managed Airflow Gen 3" naming, Redshift Python UDF end of support). ✏️ 2026-12-30 needs a session: 5 vendor pages (Quick Sight, Fabric vs Synapse, Fabric Data Factory, Composer Gen 3, Redshift Python UDF) + page edits; ~30 min.
- [x] 2026-11-07 Wave 3: concept pages - backup/PITR, data observability, warehouse cost control, OLTP normalization, time-series + graph DBs, feature stores. Left: query plans, Spark shuffles/skew, semantic layers 5-minute pages.
- [x] 2026-11-07 Wave 4: 4 projects (Debezium CDC to Iceberg, Dagster, local Iceberg, backup-restore drill), 3 troubleshooting guides (replication lag, deadlocks, Kafka consumer lag), 3 topic indexes (streaming, analytics and BI, governance). All run in Docker or uv venvs; what was NOT run is stated on each page (Airflow mapping, Dagster UI clicks, MySQL/SQL Server/managed-service equivalents, Spark/Trino Iceberg readers, lock-order fix).
- [ ] Verification pass done ([ledger](docs/verification-2026-11-07.md)); Tableau ownership and tiers settled. Left: Tableau prices; Snowflake Core prerequisite only in a 2023 blog (check at registration).
- [ ] Wave 4 left: a streaming or warehouse postmortem from primary sources (the 2 existing postmortems are databases).
- [ ] Judge 2026-12-22: rerun the Wave 4 projects on current releases (Debezium 3.6.x, PyIceberg 0.12, Dagster 1.13, `apache/kafka:latest` is unpinned in the CDC and consumer-lag pages) and re-check the PyIceberg `expire_snapshots` file-cleanup note. ✏️ 2026-12-30 pinned `apache/kafka:4.3.1` (the tested version) in the CDC and consumer-lag pages. Needs a session: docker rerun on Debezium 3.6.x / PyIceberg 0.12 / Dagster 1.13 + expire_snapshots note (~1h).
- [x] 2026-11-07: flashcard decks added for 4 Snowflake guides + associate-atlas-administrator. Left: none; dp-203 is retired (reference-only), so no deck by design.
- [x] 2026-11-07 Wave 5: Google Associate Data Practitioner guide added (exam page and guide v1.0 read 2026-11-07; validity not stated on the page; BigQuery ML SQL and the Looker vs Looker Studio comparison not run or checked on a docs page).
- [ ] Judge 2027-01-15: recheck the Associate Data Practitioner exam page for a fee, length or guide revision, and the Renewal FAQ for its validity period.
- [x] 2026-11-07 Wave 5: Databricks Data Analyst Associate guide added (exam page and August 2026 guide read; unverified: Genie embed/channel-app options, the Genie Code slash command names, the exact "trusted assets" label; Unity Catalog and dashboard syntax not run).
- [ ] Judge 2027-01-15: recheck the Data Analyst Associate exam page and guide for a revision (the guide's update table shows terminology changes in Oct 2026).
- [x] 2026-11-07 Wave 5: Databricks Associate Developer for Apache Spark guide added (exam page and guide read; PySpark examples run locally on 4.3.0; not run or not checked on a docs page: JDBC, Spark Connect, stateful UDF API names, Databricks-specific Spark Connect behaviour, pandas-on-Spark behaviour details).
- [ ] Judge 2027-01-15: recheck the Spark Developer exam page and guide for a revision, and rerun the note examples on the then-current PySpark.
- [ ] 2027-03-31 MongoDB Associate Data Modeler: validity and retake rules are not published on the exam page; read the Certification Program Guide (gated download on learn.mongodb.com) and fill `exams/mongodb/associate-data-modeler/fact-sheet.md`. Also Google Associate Data Practitioner has no stated total validity (renewal FAQ only); recheck. ✏️ 2026-12-06: needs Patrick - download the gated Certification Program Guide on learn.mongodb.com (login/form needed, not fetchable read-only) and share the validity and retake rules; Google recheck not done. ✏️ 2026-12-14: needs Patrick - still blocked on the gated MongoDB Certification Program Guide download (login/form); nothing changed since 2026-12-06. ✏️ 2026-12-22: needs Patrick - still the gated MongoDB Certification Program Guide download (login/form); fact-sheet.md line 16 still says validity and retake unverified. ✏️ 2026-12-30: needs Patrick - still the gated MongoDB Certification Program Guide download (login/form); fact-sheet.md line 16 unchanged. ✏️ 2026-12-30 re-dated in triage (was 2026-11-21): MongoDB guide is gated (login); low value. Claude can do the Google ADP recheck meanwhile

## Content gaps (2026-11-25 review)

- [x] 2026-11-25 Gap review [docs/content-gaps-2026-11-25.md](docs/content-gaps-2026-11-25.md): 5 waves ✅ 2026-11-25 listed in nobler-os content.json (`14b3b2568`), loop builds the waves; DP-700 fix already in `496e7b5`; freshness.md regenerated.
- [x] 2026-11-25 DP-700 showed "Retired" on the Azure index; `classify_status()` now reads only the H1 title (same fix in cloud + security). ✅ done 2026-11-25
