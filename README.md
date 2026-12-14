# Dauvex

I build data pipelines that are still correct in month three.

The work usually starts the same way. A nightly CSV export, a partner feed in JSONL, and a spreadsheet two people still edit by hand. Prices disagree between sources, nobody can say which row is right, and the retries have been hitting an API that answers 429. I put all three into one schema, run quality checks on every load, and hold the publish when a check fails, so a wrong number never reaches a dashboard.

## What is here

**[multi-source-etl-pipeline](https://github.com/dauvex/multi-source-etl-pipeline)** - CSV, JSONL and HTTP into a star schema. Ten quality checks, snapshot rollback when a check fails, backfill across a date range. 44 tests, CI on Python 3.10 through 3.12.

**[incremental-scraper-pipeline](https://github.com/dauvex/incremental-scraper-pipeline)** - per-site config, a token bucket and robots matching to stay inside rate limits, fingerprint dedupe, a price history table, five alert rules. 52 tests.

**[pipeline-observability](https://github.com/dauvex/pipeline-observability)** - run history into success rate, p50 and p95, volume drift, spend against a monthly budget, week over week comparison, and outlier flags. CSV or JSON export. 35 tests.

131 tests across the three, standard library only. Every repo runs its demo without installing a dependency, which matters when you are handed a machine you are not allowed to change.

## Current focus

Cost and drift visibility for small pipelines. Right now that means a Postgres adapter for the run recorder, and a stricter check for partial loads that report success.

## Working with me

Python and SQL, on Airflow or cron, against Postgres, BigQuery or Snowflake. Given a choice I extend what you already run rather than hand you a second stack to maintain.

Shenyang, China (UTC+8). Mornings overlap with Europe, evenings with the US. Open an issue or a discussion in any repo, or reach me through [Upwork](https://www.upwork.com/freelancers/~0190357a48a4acdf15).

Required Notice: Copyright (c) 2026 Dauvex. Code in these repositories is source-available under the PolyForm Noncommercial License 1.0.0. Commercial use needs a separate written license.