# Agentic Data

> **Layer:** Agentic Data — the unified, real-time data foundation.
> **Story:** *Context.* One open copy of all business data so agents understand
> the enterprise, with no sync, no ETL sprawl, and no OLTP/OLAP contention.

The bottom of the [platform architecture](../shared/diagrams/dais-2026-platform-architecture.png):
a single open-format lake serving transactional, analytical, and streaming
workloads for the agentic era. See the [platform narrative](../narrative/) and
the [full announcement reference](../narrative/dais-2026-announcements.md).

## Products in this layer

| Product | What it is | DAIS 2026 headline |
|---|---|---|
| **Lakeflow** | Ingest · Streaming · ETL | 100+ connectors, Zerobus Kafka API, Real-Time Mode, Designer GA |
| **Lakehouse** | SQL Data Warehousing (fka DBSQL) | **Lakehouse//RT** — millisecond SQL on the lakehouse (Reyden engine) |
| **Lakebase** | Serverless Postgres | Cross-Cloud DR, Search, real-time analytics on operational data |
| **LTAP** | Lake Transactional/Analytical Processing | "World's first" — OLTP + OLAP on one open copy |

## Product folders

Created lazily as content lands. Each follows the repo's product template
(`README.md` + `assets.md`, with `demo/`/`deck/`/`writeup/` added when they exist).

- [`lakebase/`](lakebase/) — **reference example** for the product-folder format.
- [`lakeflow/`](lakeflow/) — Ingest · Streaming · ETL.
- [`lakehouse/`](lakehouse/) — SQL Data Warehousing (fka DBSQL) + Lakehouse//RT.
- [`ltap/`](ltap/) — Lake Transactional/Analytical Processing.
