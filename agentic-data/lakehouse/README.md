# Lakehouse

> **Layer:** [Agentic Data](../) · **Product:** Lakehouse (SQL Data Warehousing, fka DBSQL) + **Lakehouse//RT**
> **One-liner:** SQL data warehousing on the open lakehouse — now with a new native
> engine delivering millisecond queries so agents can serve and analyze in real time.

## Why it matters (the pitch)

Agentic apps ask questions constantly and expect answers in milliseconds, not seconds.
Traditional serving layers force a copy into a separate low-latency store; **Lakehouse//RT**
removes that with a new native compute engine (**Reyden**) that runs sub-100ms SQL directly
on the lakehouse at ~12,000 QPS — up to 16x faster than traditional serving — while staying
UC-governed on Delta and Iceberg. One warehouse serves both interactive analytics and the
real-time reads agents depend on.

Ties to the platform story:
- **Context** — query one open copy across Delta + Iceberg; no separate serving store.
- **Control** — UC-governed, so the same permissions apply to real-time and analytical reads.
- **Cost** — incremental autoscaling + 30% promo pricing through Jan 2027; no parallel serving tier.
- **Choice** — open formats, standard SQL; not locked to a proprietary warehouse.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Lakehouse//RT** (NEW) | New native compute engine (**Reyden**); millisecond SQL directly on the lakehouse. |
| **Real-time performance** | Sub-100ms at ~12,000 QPS; up to **16x faster** than traditional serving layers. |
| **Incremental autoscaling** | Scales with load without over-provisioning; matches agentic burst traffic. |
| **Open + governed** | UC-governed; reads Delta + Iceberg — no copy into a separate serving store. |
| **Promo pricing** | 30% promotional pricing through Jan 2027. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — point a Lakehouse//RT warehouse at existing Delta/Iceberg tables (no copy).
2. **Latency** — run interactive SQL and show sub-100ms responses under concurrency.
3. **Scale** — drive concurrency toward ~12,000 QPS; show incremental autoscaling react.
4. **Serve** — back an agentic app / dashboard with real-time reads off the same tables.
5. **Govern** — show UC governance applying identically to real-time and analytical queries.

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

- Skills: `databricks-dbsql`, `databricks-aibi-dashboards`
- Adjacent products: [Lakebase](../lakebase/) (real-time analytics runs on Lakehouse//RT), [Lakeflow](../lakeflow/) (feeds the tables)
