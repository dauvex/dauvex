# Dauvex

**Data & cloud pipeline engineering** — Python, SQL, ETL, data quality, pipeline observability.

Dauvex is the name I work under for contract engagements. I build pipelines that are still correct after month three: idempotent loads, quality gates that block bad publishes instead of bad dashboards, retries that respect the API you are calling, and a report that says what changed and what it cost.

## Selected projects

| Project | What it demonstrates |
| --- | --- |
| [multi-source-etl-pipeline](https://github.com/dauvex/multi-source-etl-pipeline) | Batch ETL from CSV + JSONL into a tested star schema. Staging → typed transforms → six quality checks → publish, with rollback when a gate fails. Airflow DAG included; unit tests on the transform and gate logic. |
| [incremental-scraper-pipeline](https://github.com/dauvex/incremental-scraper-pipeline) | Incremental collection that survives rate limits: exponential backoff on 429/5xx, fingerprint dedupe, per-run and per-error logging, four alert rules. |
| [pipeline-observability](https://github.com/dauvex/pipeline-observability) | Operational reporting built from run history: success rate, p50/p95 duration, row-count drift, scanned bytes converted to cost, rendered as a Markdown health report. |

## How I work

- Small, reviewable increments; tests around the parts that decide whether data is correct.
- Documentation a teammate can read without asking me: README, case study, and the trade-offs behind each decision.
- Contract-friendly: scoped deliverables, clear acceptance criteria, no surprises at handover.

## Availability

Open to contract and part-time engagements in data engineering, ETL/ELT, automation and operational reporting.
Based in Shenyang, China (UTC+8). Comfortable with async collaboration and overlap with EU/US mornings.
