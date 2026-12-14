# Dauvex

I build data pipelines that are still correct in month three.

Most of the work starts the same way. A nightly CSV export, a partner feed in JSONL, and a spreadsheet two people still edit by hand. The prices disagree between sources, nobody can say which row is right, and the retries have been hammering an API that answers 429. I put all three into one schema keyed by ingest date, run checks on every load, and stop the publish when a check fails. The dashboard keeps last night's numbers instead of going blank, because the gold tables come back from a snapshot taken before the rebuild.

Three repos are public, and each one runs without installing anything.

The first, [multi-source-etl-pipeline](https://github.com/dauvex/multi-source-etl-pipeline), is the one I would put in front of a client. CSV, JSONL and HTTP into a star schema, ten quality checks on every load, and a rollback to the last snapshot when a check fails. Backfills can rebuild any date range. 44 tests, CI on Python 3.10 through 3.12.

[incremental-scraper-pipeline](https://github.com/dauvex/incremental-scraper-pipeline) is about being polite to the far end. Per-site token buckets and robots matching keep a crawl inside rate limits, a fingerprint stops the same row from landing twice, and the price history stays queryable. Five alert rules, 52 tests.

[pipeline-observability](https://github.com/dauvex/pipeline-observability) answers the questions people ask on a Monday. Success rate, p50 and p95, volume drift, spend against the monthly budget, week over week comparison. Markdown, CSV or JSON out. 35 tests.

That is 131 tests across the three, standard library only. That matters on a machine where you are not allowed to install anything.

Lately I have been adding a Postgres adapter to the run recorder and tightening the check for partial loads that report success.

I work from Shenyang, UTC+8, so mornings overlap with Europe and evenings with the US. Open an issue in any repo if you want to talk about a pipeline, or reach me on [Upwork](https://www.upwork.com/freelancers/~0190357a48a4acdf15).