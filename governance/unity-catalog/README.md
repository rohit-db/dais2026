# Unity Catalog

> **Layer:** [Unified Governance](../) · **Product:** Unity Catalog (Data + AI governance)
> **One-liner:** One governance model for every table, model, and agent — access,
> semantics, and lineage governed once, discoverable and enforceable across every
> cloud and region from a single place.

## Why it matters (the pitch)

As the AI estate scales, the hard problem isn't storing data — it's governing it:
who can see what, what the data *means*, and where it came from, consistently across
clouds, regions, and engines. Unity Catalog is the single control plane for that.
It governs access with attribute-based policies, gives data shared *meaning* through
glossaries, domains, and metrics, and makes every asset observable through lineage
and insights — now spanning clouds and regions from one place, and open to external
engines that read and write the same governed tables.

Ties to the platform story:
- **Context** — Semantics (glossaries, domains, metrics) give agents shared business
  meaning, and external lineage shows where everything came from.
- **Control** — ABAC Grant Policies, RBAC, and the Governance Hub enforce access and
  surface posture/risk from a single command center.
- **Choice** — Managed Tables let external engines (Spark, Flink, DuckDB, Starburst)
  read/write UC-governed Delta, and Global UC governs across any cloud or region.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Global UC** (NEW) | Discover / govern / access data across clouds & regions from one place; enforced at the source metastore — no replication, no copies. |
| **ABAC Grant Policies** | Attribute-based access control using Identity + Context Attributes (Preview) and Tag Propagation, alongside RBAC (PuPr) — policies follow the data. |
| **Governance Hub** (Private Preview) | Posture / risk / ops command center for the whole catalog. |
| **Semantics** | Glossary (Preview, AI-authored via Genie Code, with drift detection); Domains (PuPr); Metrics expansion (multi-fact, LOD, materialization, Power BI / Tableau import). |
| **Observability** | External Lineage (GA); Table Insights (column popularity); cross-cloud four-level namespace; Managed DR (minute-level failover). |
| **Managed Tables** (PuPr) | External engines (Spark, Flink, DuckDB, Starburst) create/read/write UC managed Delta; Catalog Commits; Predictive Optimization (~50% storage savings, 20x faster); built on Delta Kernel. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Access** — attach an ABAC Grant Policy driven by tags + context attributes;
   show a grant that follows the data via Tag Propagation, no per-table RBAC churn.
2. **Semantics** — open the Glossary (AI-authored via Genie Code); tie a term to a
   Domain and a Metric so an agent reasons over shared business meaning.
3. **Observability** — walk External Lineage (GA) end-to-end and Table Insights to
   show column popularity across the four-level cross-cloud namespace.
4. **Global UC** — discover and govern the same asset across clouds & regions from
   one place; show enforcement at the source metastore with no replication.
5. **Managed Tables** — have an external engine (e.g. Starburst / DuckDB) write to a
   UC managed Delta table; show Catalog Commits and Predictive Optimization kick in.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- [Data + AI Summit 2026](https://www.databricks.com/dataaisummit) · _Keynote clip: <add exact URL/timestamp>_

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-unity-catalog`, `databricks-metric-views`, `databricks-iceberg`
- Adjacent products: [Unity AI Gateway](../unity-ai-gateway/) (govern the AI estate), Genie Ontology (agent context)
