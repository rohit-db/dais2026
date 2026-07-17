# Apache Iceberg

> **Layer:** [Open Infrastructure](../) · **Product:** Apache Iceberg (Unity Catalog as production Iceberg catalog)
> **One-liner:** Full read/write Apache Iceberg on the lakehouse — Unity Catalog is a
> production Iceberg REST catalog, so any engine can create, read, and write your
> tables with no copy and no lock-in.

## Why it matters (the pitch)

Iceberg won the open-table-format standardization war, and Databricks now treats it
as a first-class citizen alongside Delta. Unity Catalog is a production **Iceberg REST
Catalog (IRC)**: external engines (Spark, Flink, Trino, Snowflake, DuckDB, Starburst,
PyIceberg) authenticate to UC, get **vended credentials**, and read/write UC-governed
Iceberg tables directly — while Databricks keeps governance, lineage, and Predictive
Optimization over the same tables. You pick the engine; the data stays in one open copy.

Ties to the platform story:
- **Choice** — open Iceberg spec, any engine, any cloud; UC governs without forcing a
  copy into a proprietary format. Avoid lock-in at the table-format layer.
- **Context** — Foreign Iceberg + catalog federation pull external Iceberg estates
  (Glue, Snowflake Horizon, Google Cloud, Palantir) into the unified lake so agents
  reason over all of it.
- **Control** — credential vending is scoped, time-bound, and UC-governed; every
  external read/write inherits UC permissions and lineage.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Iceberg v3** (PuPr Apr 2026 → **GA May 2026**) | Deletion vectors (merge-on-read, ~10x faster than copy-on-write), row lineage (row-level change tracking), and native **VARIANT** for semi-structured data. |
| **Managed Iceberg** (GA) | Databricks fully manages Iceberg tables — external engines can create/read/write UC managed Iceberg via the Iceberg REST Catalog, with Predictive Optimization and Catalog Commits. |
| **Foreign Iceberg** (GA) | Read Iceberg tables governed by external catalogs (Glue, Snowflake Horizon, etc.) in place, no copy, via catalog federation. |
| **Credential vending** | UC issues scoped, time-bound storage credentials to external Iceberg REST clients so any engine reads/writes UC tables with UC-governed access. |
| **External Sharing to Iceberg REST clients** (GA) | Share UC Iceberg tables out to any Iceberg REST-compatible consumer (via OpenSharing). |
| **Catalog federation** | Federate Glue, Google Cloud, Snowflake Horizon, and Palantir catalogs into UC for unified discovery + governance. |
| **Convergence roadmap** | Iceberg **v4** adaptive metadata; **Delta 5.0 to converge on the same metadata framework** — one open format future, not two. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Keynote

- Data + AI Summit 2026: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — create a UC managed Iceberg table; note it's a v3 table (deletion
   vectors, row lineage, VARIANT column).
2. **Any engine reads** — point an external engine (Spark / Trino / PyIceberg) at the
   Unity Catalog Iceberg REST Catalog endpoint; authenticate and get **vended credentials**.
3. **Write from outside** — have the external engine write/merge into the UC managed
   Iceberg table; show deletion vectors making the merge fast.
4. **Governance holds** — show UC lineage, permissions, and Predictive Optimization
   applying to the same table Databricks and the external engine both touched.
5. **Foreign Iceberg** — federate a Glue or Snowflake Horizon catalog; query a foreign
   Iceberg table in place with no copy.
6. **Choice close** — one open copy, many engines, any cloud; tee up the Delta 5.0 /
   Iceberg v4 convergence roadmap.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-iceberg`, `databricks-unity-catalog`
- Adjacent products: [Delta Lake](../) (converging format), [OpenSharing](../) (Iceberg Sharing), Unity Catalog (governance + IRC)
