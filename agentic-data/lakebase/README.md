# Lakebase

> **Layer:** [Agentic Data](../) · **Product:** Lakebase (serverless Postgres)
> **One-liner:** Serverless Postgres for AI agents — operational data that lives
> once in open storage and is read directly by both Postgres and lakehouse engines.

## Why it matters (the pitch)

Agents need an operational database that keeps up with them: instant branching,
scale-to-zero economics, and analytics on live data without a copy or a pipeline.
Lakebase delivers OLTP on the lakehouse and, via **LTAP**, lets analytical engines
read the same single copy — no CDC, no sync, no OLTP/OLAP contention.

Ties to the platform story:
- **Context** — operational data joins the unified lake, so agents reason over it directly.
- **Cost** — scale-to-zero compute; no 24/7 parallel DR database.
- **Choice** — open Postgres, open columnar storage, any cloud.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Cross-Cloud DR** (NEW) | Managed cross-workspace replication; per-workload DR (no always-on standby). AWS + Azure now; ≤15 min RPO (live <60s on roadmap). |
| **Lakebase Search** (NEW) | Full-text + semantic + hybrid (vector + BM25 via RRF) as native Postgres index types, queried with SQL; 0→1B vectors, scale-to-zero. |
| **Real-time analytics on operational data** (NEW) | Complex analytics on live Lakebase data — no pipelines, no copies, no app impact (runs on Lakehouse//RT). |
| **LTAP** | Lake Transactional/Analytical Processing — one open copy for OLTP + OLAP. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — spin up a Lakebase instance; point an app at it (OAuth).
2. **OLTP** — write operational data from the app in real time.
3. **Branching** — create an instant branch for an agent to work against a prod copy.
4. **Analytics** — query the live data from the lakehouse with no pipeline (LTAP).
5. **DR** — show cross-cloud replication and failover story.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-lakebase`, `databricks-lakebase-autoscale`, `databricks-lakebase-provisioned`
- Adjacent products: [Lakehouse//RT](../) (analytics engine), Genie Ontology (agent context)
