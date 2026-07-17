# Lakeflow

> **Layer:** [Agentic Data](../) · **Product:** Lakeflow (Ingest · Streaming · ETL)
> **One-liner:** Agentic data engineering — managed connectors, direct streaming,
> and declarative pipelines that land data in the open lakehouse for agents to use.

## Why it matters (the pitch)

Agents are only as good as the data feeding them, and that data has to arrive fast,
governed, and without a fleet of brittle glue jobs. Lakeflow unifies ingestion,
streaming, and ETL on one governed surface: 100+ managed connectors, direct gRPC/Kafka
streaming via Zerobus, and Spark Declarative Pipelines that run in **Real-Time Mode**
with no separate Flink stack. Genie Code builds and maintains the pipelines, so data
engineering itself becomes agentic.

Ties to the platform story:
- **Context** — every source lands in the unified lake, so agents reason over fresh, complete data.
- **Control** — ingestion, streaming, and ETL are UC-governed end to end; one lineage graph.
- **Cost** — one engine (no dual streaming/batch tax); Free Tier and Free Edition to start.
- **Choice** — 100+ connectors + Community Connectors + Kafka-compatible API; open formats.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Connect** | 100+ managed connectors (Salesforce, SAP, Workday, SQL Server, Oracle, MarTech, SIEM); **Community Connectors (Beta)**; Free Tier (100 DBUs/day, ~100M records/day, fees waived to Jun 30 2026). |
| **Zerobus Ingest** | Direct streaming via gRPC/REST/OTEL + **Kafka-compatible API**; <5s latency, 100 MB/s per connection, 10+ GB/s aggregate; UC-governed. |
| **Spark Declarative Pipelines** | **Real-Time Mode (PuPr)** ~5ms, no separate Flink; up to 92% faster than Flink; eliminates the dual-engine tax. |
| **Jobs** | 50+ orchestration integrations; **data-aware triggering**; external orchestration (Snowflake, REST, Slack/PagerDuty). |
| **Lakeflow Designer (GA)** | No-code visual builder generating production code; CI/CD via Git; Free Edition. |
| **Genie Code in pipeline dev** | AI partner authors and maintains Declarative Pipelines, tests, and dashboards. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Connect** — stand up a managed connector (e.g. Salesforce/SQL Server) with no code.
2. **Stream** — push events through Zerobus over the Kafka-compatible API; show <5s landing.
3. **Transform** — build a Spark Declarative Pipeline; flip on Real-Time Mode (~5ms), no Flink.
4. **Orchestrate** — wire a Job with data-aware triggering and an external hook (Slack/PagerDuty).
5. **Designer + Genie Code** — let Genie Code / Lakeflow Designer generate the production pipeline.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Keynote

Keynote and session recordings: https://www.databricks.com/dataaisummit

_Keynote clip: <add exact URL/timestamp>_

## Related

- Skills: `databricks-spark-declarative-pipelines`, `databricks-jobs`, `databricks-zerobus-ingest`
- Adjacent products: [Lakehouse](../lakehouse/) (query the results), [Lakebase](../lakebase/) (operational source via Zerobus)
