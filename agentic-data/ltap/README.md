# LTAP

> **Layer:** [Agentic Data](../) · **Product:** LTAP (Lake Transactional/Analytical Processing, "world's first")
> **One-liner:** OLTP + OLAP on one open copy at the storage layer — no separate
> databases, no CDC pipelines, no OLTP/OLAP contention.

## Why it matters (the pitch)

Every real-time app today keeps two copies of the same data — an operational store and
an analytical store — glued together by fragile CDC pipelines. LTAP collapses that:
it unifies transactional and analytical processing at the **storage layer** (one copy
in open formats), not HTAP's "one engine for both." Postgres compute is made stateless
by externalizing the WAL to **SafeKeeper** (Paxos-replicated) and data to **PageServer**
(write-through cache → object storage). PageServer transcodes rows to **Parquet**, so
analytical engines read that single columnar copy and fetch uncommitted changes via LSN
lookup for freshness. One copy, no sync, no pipeline.

Ties to the platform story:
- **Context** — one open copy means agents reason over operational and analytical data together.
- **Control** — no CDC pipelines to break or drift; one governed copy under Unity Catalog.
- **Cost** — eliminate duplicate storage and the compute/ops of copy pipelines.
- **Choice** — open Postgres compute, open Parquet storage, any analytical engine.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **LTAP** (NEW) | "World's first" — unifies OLTP + OLAP at the **storage layer** (one open copy), not HTAP's one-engine approach. |
| **Stateless Postgres** | WAL externalized to **SafeKeeper** (Paxos-replicated); data to **PageServer** (write-through cache → object storage). |
| **Row→columnar transcoding** | PageServer transcodes rows to **Parquet**; analytical engines read the single columnar copy. |
| **Fresh reads** | Analytical engines fetch uncommitted changes via **LSN lookup** for real-time freshness. |
| **No copies, no CDC** | Eliminates the separate analytical database and the CDC pipeline that syncs it. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — write operational data into a Lakebase (Postgres) instance on LTAP.
2. **One copy** — show there is no second analytical store and no CDC pipeline to run.
3. **Analyze** — query the same data from an analytical engine reading the Parquet copy.
4. **Freshness** — write a new row, then show the analytical read pick it up via LSN lookup.
5. **Contrast** — walk the before/after: dual store + CDC vs. one open copy (LTAP vs HTAP).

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

- Skills: `databricks-lakebase`, `databricks-iceberg`
- Adjacent products: [Lakebase](../lakebase/) (the Postgres surface LTAP powers), [Lakehouse](../lakehouse/) (analytical reads)
