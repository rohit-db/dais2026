# Delta Lake

> **Layer:** [Open Infrastructure](../) · **Product:** Delta Lake (open table format + UniForm)
> **One-liner:** Write once to Delta and read it as Iceberg anywhere — Delta 4.0 makes
> VARIANT and Type Widening first-class, and UniForm exposes the same single copy to
> Snowflake, BigQuery, Redshift, Athena, and Trino with no rewrite and no lock-in.

## Why it matters (the pitch)

Delta Lake is the mature, battle-tested open table format at the base of the lakehouse,
and Delta **4.0 / 4.0.1** (Jan 9, 2026) sharpens it for the agentic era: **first-class
VARIANT** for semi-structured data, **safer Type Widening**, and **tighter Unity Catalog
integration**. The bigger story is **UniForm** — write your data once in Delta and read it
as Iceberg from external engines (Snowflake, BigQuery, Redshift, Athena, Trino) with no
copy and no conversion job. And the format wars are ending: **Delta 5.0 will converge on
the Iceberg v4 metadata framework**, so the choice between Delta and Iceberg stops being a
lock-in decision entirely.

Ties to the platform story:
- **Choice** — open Delta spec, and UniForm means any Iceberg-compatible engine reads the
  same copy; no rewrite, no proprietary export, no lock-in at the table-format layer.
- **Context** — first-class VARIANT lets agents reason over semi-structured operational
  data in the same governed table as everything else.
- **Control** — tighter UC integration keeps governance, lineage, and Predictive
  Optimization over Delta tables even as external Iceberg readers touch the same data.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Delta 4.0 / 4.0.1** (Jan 9, 2026) | First-class **VARIANT** for semi-structured data, **safer Type Widening**, and tighter Unity Catalog integration. |
| **UniForm** | Write once to Delta, read as **Iceberg** from Snowflake, BigQuery, Redshift, Athena, and Trino — one copy, no rewrite. |
| **Delta 5.0 convergence** (roadmap) | Delta 5.0 to **converge on the Iceberg v4 metadata framework** — one open format future, not two. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Keynote

- Data + AI Summit 2026: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — create a UC-governed Delta table; add a **VARIANT** column and land some
   semi-structured payloads to show Delta 4.0 handling them natively.
2. **Type Widening** — evolve a column type (e.g. int → long) and show the widening is
   safe and metadata-only, no rewrite.
3. **Enable UniForm** — turn on UniForm so the Delta table is simultaneously readable as
   Iceberg.
4. **Read as Iceberg** — from **Snowflake / BigQuery / Redshift / Athena / Trino**, query
   the same single copy as an Iceberg table — no export, no conversion job.
5. **Governance holds** — show UC lineage, permissions, and Predictive Optimization
   applying to the same Delta table the external engine just read.
6. **Choice close** — one open copy, many engines; tee up the **Delta 5.0 / Iceberg v4**
   metadata convergence roadmap.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-iceberg`, `databricks-unity-catalog`
- Adjacent products: [Apache Iceberg](../iceberg/) (converging format, read-as-Iceberg target), [OpenSharing](../opensharing/) (share Delta + Iceberg), Unity Catalog (governance)
