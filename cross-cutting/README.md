# Cross-cutting

> **Layer:** Cross-cutting — primitives that span multiple platform layers.
> **Story:** *Context + Cost.* Bring AI to the data, in the language the data
> already speaks — SQL and PySpark — with no endpoints to manage.

Not every capability lives in a single box on the
[platform architecture](../shared/diagrams/dais-2026-platform-architecture.png).
**AI Functions** are the clearest example: SQL/PySpark primitives
(`ai_query`, `ai_classify`, `ai_extract`, `ai_summarize`, `ai_mask`,
`ai_parse_document`, `ai_forecast`, and more) that show up in **Agentic Data**
(pipelines, ingestion, enrichment) and in **Agentic Work / Dev** (Genie, agents,
batch inference) alike. Because they're used *everywhere*, they live here rather
than being pinned to one layer. See the [platform narrative](../narrative/) and
the [full announcement reference](../narrative/dais-2026-announcements.md).

## Products in this section

| Product | What it is | DAIS 2026 headline |
|---|---|---|
| **AI Functions** | Built-in SQL/PySpark AI primitives | AI-native SQL in Spark 4.2 — vector similarity, `NEAREST BY`; `ai_parse_document` for RAG |

## Keynote & sessions

- Data + AI Summit 2026 hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_

## Product folders

Created lazily as content lands. Each follows the repo's product template
(`README.md` + `assets.md`, with `demo/`/`deck/`/`writeup/` added when they exist).

- [`ai-functions/`](ai-functions/) — **reference example** for the product-folder format.

_Add sibling folders here when a new cross-cutting primitive earns its own content._
