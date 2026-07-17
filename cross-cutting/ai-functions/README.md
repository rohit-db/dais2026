# AI Functions

> **Layer:** [Cross-cutting](../) · **Product:** AI Functions (built-in SQL/PySpark AI primitives)
> **One-liner:** Add AI to a query, a pipeline, or a dashboard with a single
> function call — no endpoint to deploy, no model to host, all on governed data.

## Why it matters (the pitch)

Most enterprise data work still happens in SQL. AI Functions meet that data
where it lives: they are first-class SQL (and PySpark) functions that call
foundation models under the hood, so an analyst or data engineer can classify,
extract, summarize, mask, parse, or forecast **inline** — in the same query that
reads the table. No serving endpoint to stand up, no glue code, no leaving the
lakehouse. Because the data never moves and every call runs under Unity Catalog,
you get AI **on governed data** by default.

The family covers the common jobs:
- **`ai_query`** — call any model (Databricks-hosted or external) with a prompt/schema; the general-purpose escape hatch.
- **`ai_classify`** / **`ai_analyze_sentiment`** — label and score text.
- **`ai_extract`** — pull structured fields out of free text.
- **`ai_summarize`** — condense long text.
- **`ai_mask`** — redact PII inline (a governance primitive, not just a convenience).
- **`ai_translate`** / **`ai_fix_grammar`** / **`ai_gen`** — transform and generate text.
- **`ai_similarity`** — semantic similarity between strings.
- **`ai_parse_document`** — turn PDFs/images/office docs into clean, structured text + layout for downstream RAG.
- **`ai_forecast`** — time-series forecasting as a table function.

Ties to the platform story:
- **Context** — AI runs *on* the governed lake; `ai_parse_document` unlocks unstructured docs so agents can reason over them, and every call inherits Unity Catalog permissions.
- **Cost** — no always-on endpoints to pay for; batch inference over a whole table in one query; route to right-sized models.
- **Choice** — `ai_query` targets Databricks-hosted or external models via the Unity AI Gateway; swap models without rewriting the query.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **AI-native SQL in Spark 4.2** (Beta, DBR 19) | Vector similarity and `NEAREST BY` as native SQL, plus `GEOMETRY`/`GEOGRAPHY` types and tuple sketches — semantic search expressed directly in SQL. |
| **`ai_parse_document`** | Managed document parsing (PDF/image/office → structured text + layout) as a SQL function — the parse step of a parse → chunk → index → query RAG pipeline. |
| **Batch inference at scale** | Run `ai_query` and the AI Functions family over full tables/pipelines with no endpoint to provision. |
| **Governed by default** | Runs under Unity Catalog; pairs with `ai_mask` and the Unity AI Gateway for PII redaction, cost caps, and model routing. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Keynote

- Data + AI Summit 2026 hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — a table of raw support tickets / documents in Unity Catalog; no endpoint deployed.
2. **Classify + extract** — `ai_classify` to route tickets, `ai_extract` to pull fields — one SQL query, whole table.
3. **Mask** — `ai_mask` to redact PII inline, showing AI *and* governance in the same statement.
4. **Parse documents** — `ai_parse_document` over a volume of PDFs → structured text for RAG.
5. **Semantic search** — Spark 4.2 vector similarity / `NEAREST BY` to find nearest chunks directly in SQL.
6. **Forecast** — `ai_forecast` on a time series to close with a business-facing result.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / SQL) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-ai-functions`, `databricks-dbsql`
- Adjacent products: Unity AI Gateway (model routing + cost caps), Genie Ontology (agent context), Lakebase Search (vector + BM25 on operational data)
