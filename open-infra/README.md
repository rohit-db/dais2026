# Open Infrastructure

> **Layer:** Open Infrastructure — the open-format foundation of the platform.
> **Story:** *Choice.* Open Format Data Lake · Any Cloud · Any Model · Any Data —
> your data lives once in open formats, readable by any engine, on any cloud, with
> no lock-in.

The base of the [platform architecture](../shared/diagrams/dais-2026-platform-architecture.png):
open table formats (Delta Lake, Apache Iceberg) and an open sharing protocol
(OpenSharing) that make the lakehouse portable across engines, vendors, and clouds.
Everything above this layer inherits that openness. See the
[platform narrative](../narrative/) and the
[full announcement reference](../narrative/dais-2026-announcements.md).

## Products in this layer

| Product | What it is | DAIS 2026 headline |
|---|---|---|
| **Delta Lake** | Open table format + UniForm | Delta 4.0/4.0.1 — first-class VARIANT, safer Type Widening, UniForm read-as-Iceberg |
| **Apache Iceberg** | Open table format, UC as production Iceberg catalog | **v3 GA** (deletion vectors, row lineage, VARIANT); Managed + Foreign Iceberg GA; credential vending |
| **OpenSharing** | Open sharing protocol (fka Delta Sharing) | Global Distribution, SecureConnect, Iceberg Sharing — share data, models, agents, apps |
| **Any Cloud / Any Model / Any Data** | Cross-cutting Choice theme | Consistent governance + open APIs + zero-copy sharing across clouds, models, and formats |

## Product folders

Created lazily as content lands. Each follows the repo's product template
(`README.md` + `assets.md`, with `demo/`/`deck/`/`writeup/` added when they exist).

- [`iceberg/`](iceberg/) — **reference example** for the product-folder format.

_Add `delta-lake/`, `opensharing/` when they have content._

## Keynote & sessions

- Data + AI Summit 2026: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_
