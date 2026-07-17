# DAIS 2026 — Announcement Reference

> Research synthesis compiled 2026-07-17 from the Databricks blog and the
> internal **"Launch Master"** deck (May 2026, 202 slides — the canonical
> narrative source that roadshow/keynote/seller decks are cut from).
> This is the ground-truth reference for all content in this repo.

## Thesis: Context. Control. Cost. Choice.

Scaling AI agents in the enterprise requires:
- **Context** — unify the data; build an ontology so agents understand the business.
- **Control** — govern every action; manage risk and cost.
- **Cost** — keep agent economics viable at 10,000x scale.
- **Choice** — any model, any cloud, all your data; avoid lock-in.

The connective spine across the whole platform is **unified context**, delivered
by **Genie Ontology** — a living, auto-maintained knowledge graph of the business.

## Platform layers (the master architecture diagram)

```
Agentic Apps        AI/BI · Apps · Lakewatch (Security) · CustomerLake (Marketing)
Agentic Work/Dev    Genie (+ Genie Ontology) · Agent Bricks / Omnigent · ZeroOps
Unified Governance  Unity Catalog · Unity AI Gateway
Agentic Data        Lakeflow · Lakehouse · Lakebase
Open Infrastructure Delta Lake · Iceberg · Any Cloud / Any Model / Any Data
```

## Product naming updates (authoritative, per Launch Master slides 5 & 19)

| Old name | New name (DAIS 2026) |
|---|---|
| Databricks One | **Genie One** |
| AI/BI Genie / Genie Spaces | **Genie Agents** |
| Assistant / Data Science Agent / Data Engineering Agent | **Genie Code** |
| Autopilot | **Genie ZeroOps** |
| UC Business Semantics | **UC Semantics** |
| DBSQL | **Lakehouse** |
| AI Gateway | **Unity AI Gateway** |
| Delta Sharing | **OpenSharing** |

**Net-new names:** Genie App Builder · Genie Ontology · Omnigent · LTAP · Lakehouse//RT

---

## Agentic Data

### LTAP — Lake Transactional/Analytical Processing ("world's first")
Unifies OLTP + OLAP at the **storage layer** (one copy in open formats), not HTAP's
"one engine for both." Eliminates separate copies and CDC pipelines. Postgres compute
made stateless by externalizing the WAL to **SafeKeeper** (Paxos-replicated) and data
to **PageServer** (write-through cache → object storage). PageServer transcodes rows to
**Parquet**; analytical engines read that single columnar copy and fetch uncommitted
changes via LSN lookup for freshness.
Source: https://www.databricks.com/blog/lakebase-ltap-rethinking-database-storage

### Lakehouse//RT — real-time data warehouse (Beta ~Jun 30, 2026)
New native compute engine (**Reyden**), millisecond SQL directly on the lakehouse.
Sub-100ms at ~12,000 QPS; up to 16x faster than traditional serving layers; incremental
autoscaling; UC-governed; Delta + Iceberg. 30% promo pricing through Jan 2027.
Source: https://www.databricks.com/blog/introducing-lakehousert-real-time-performance-unified-lakehouse

### Lakebase (serverless Postgres)
- **Cross-Cloud DR (NEW):** managed cross-workspace replication; per-workload DR (no 24/7 parallel DB); ≤15 min RPO (live <60s roadmap); AWS + Azure now, GCP roadmap.
- **Search (NEW):** full-text + semantic + hybrid (vector + BM25 fused via RRF) as native Postgres index types, queried with SQL; 0→1B vectors, scale-to-zero; branching for agents.
- **Real-time analytics on operational data (NEW):** complex analytics on live Lakebase data, no pipelines/copies, no app impact (runs on Lakehouse//RT); read-committed; UC-governed; NOT Lakehouse Federation.
Sources: LTAP post above · https://www.databricks.com/blog/building-near-real-time-application-zerobus-ingest-and-lakebase

### Lakeflow — agentic data engineering
- **Connect:** 100+ managed connectors (Salesforce, SAP, Workday, SQL Server, Oracle, MarTech, SIEM); **Community Connectors (Beta)**; Free Tier (100 DBUs/day, ~100M records/day, fees waived to Jun 30 2026).
- **Zerobus Ingest:** direct streaming via gRPC/REST/OTEL + **Kafka-compatible API**; <5s latency, 100 MB/s per connection, 10+ GB/s aggregate; UC-governed.
- **Spark Declarative Pipelines:** **Real-Time Mode (PuPr)** ~5ms, no separate Flink; up to 92% faster than Flink; eliminates dual-engine tax.
- **Jobs:** 50+ orchestration integrations; **data-aware triggering**; external orchestration (Snowflake, REST, Slack/PagerDuty).
- **Lakeflow Designer (GA):** no-code visual builder generating production code; CI/CD via Git; Free Edition.
Source: https://www.databricks.com/blog/lakeflow-new-era-agentic-data-engineering

### Apache Spark 4.2 (Databricks Runtime 19 Beta)
1,900+ commits. Metric views in Spark SQL; Spark Connect (Arrow-based Python by default,
Polars/DuckDB interop); AI-native SQL (vector similarity, `NEAREST BY`, `GEOMETRY`/`GEOGRAPHY`,
tuple sketches); Auto CDC (SCD1) + Data Source V2 `CHANGES`; Real-Time Mode for stateless PySpark.
Source: https://www.databricks.com/blog/introducing-apache-spark-42

---

## Unified Governance

Anchor roundup: https://www.databricks.com/blog/whats-new-unity-catalog-data-ai-summit-2026

### Unity Catalog
- **Access:** ABAC Grant Policies; Identity + Context Attributes (Preview); Tag Propagation; RBAC (PuPr); **Governance Hub (Private Preview)** — posture/risk/ops command center.
- **Semantics:** **Glossary** (Preview) — governed business terms, AI-authored (Genie Code), drift detection; **Domains (PuPr)**; Metrics expansion (multi-fact, LOD, materialization, Power BI/Tableau import).
- **Observability:** External Lineage (GA); Table Insights (column popularity); Cross-Cloud four-level namespace; Managed DR (minute-level failover).
- **Global UC (NEW):** discover/govern/access across clouds & regions from one place; enforced at source metastore, no replication.
- **Managed Tables (PuPr):** external engines (Spark, Flink, DuckDB, Starburst) create/read/write UC managed Delta tables; Catalog Commits; Predictive Optimization (~50% storage savings, 20x faster); built on Delta Kernel.

### Unity AI Gateway (Beta) — govern the entire AI estate
- **Models/Choice:** register Databricks-hosted + external models + agents + MCP services; **Model Provider Services (MPS)** — define provider + key once, hot-swap; managed MCP (Drive, Jira, Slack, GitHub); OpenAI-compatible drop-in endpoint; routes to Gemini/OpenAI/Anthropic day one.
- **Security/Control — Contextual Service Policies (Beta):** runtime allow/deny/require-approval; PII, prompt-injection, unsafe-content protection.
- **Cost — AI Gateway Budgets:** BYO-key, unified spend view, **hard spend caps** (halt, not just alert), cost attribution + cost routing.
- **Observability:** prompts/traces/tool-calls/payloads; **Lakewatch** integration; OpenTelemetry; partners Palo Alto, CrowdStrike, Zscaler, Okta.
- Governs external models: **Meta Spark Muse 1.1**, **Thinking Machines Inkling**, **Claude Fable 5**, **OpenAI GPT-5.5 + Codex**.

---

## Agentic Work / Dev

### Genie Ontology — the unified-context layer
Living, auto-maintained knowledge graph; auto-extracts "knowledge snippets" from tables,
queries, dashboards, pipelines, docs, connected apps (no manual curation). **PageRank-like
authority ranking** (author authority, usage, links to certified assets, recency).
Source-native permissions inherited from Unity Catalog. **This is what every Genie product sits on.**
Sources: https://www.databricks.com/blog/unified-context-missing-layer-enterprise-ai-coworkers · https://www.databricks.com/blog/introducing-genie-one-genie-ontology-and-genie-agents

### Genie One — the agentic coworker
Data-smart AI coworker for every team. Slack/Teams/iOS/Android/dashboards; two-way
system connections (Gmail, calendar); scheduling, alerts, doc generation, custom **skills**,
**MCP**; UC-governed. Benchmark: **84.5%** first-attempt accuracy vs 52.4% competitors, ~2x faster.

### Genie Agents — shareable domain specialists
Evolution of Genie Spaces; created from a single prompt; reason over structured + unstructured
data; automate forecasts, QBR packets, escalations; benchmarked + team-shared.

### Genie Code — AI partner for data (agentic dev)
Purpose-built agent for data work; **77.1%** success vs 32.1% for general coding agents.
ML training/eval (MLflow), SDP, dashboards, multi-step planning; Model Routing; MCP (Jira,
Confluence, GitHub); Agent Skills; Persistent Memory.
Source: https://www.databricks.com/blog/introducing-genie-code

### Genie ZeroOps — autonomous data/AI operations
Detection → Assessment (UC lineage) → Remediation → Verification (isolated sandbox, zero-copy
clones, network isolation, never touches prod). Covers jobs, pipelines, tables, ML; apps +
Lakebase planned.
Source: https://www.databricks.com/blog/introducing-genie-zeroops

### Agent Bricks — Build / Deploy / Optimize / Govern
Declare task in NL + connect data → auto-generate eval benchmarks + custom LLM judges →
auto-search optimization (prompt eng, fine-tuning, reward models, test-time adaptation) →
balance cost vs quality. Research: **ALHF** (Agent Learning from Human Feedback). Up to **10x
lower cost** at higher quality. Deploy as serverless Databricks Apps; govern via Unity AI Gateway.
Includes **Agent Memory** (managed cross-session, UC-governed), **Agent Sandbox** (isolated
serverless Python REPL, egress control), **AI Runtime** (serverless GPU — A10/H100, scale-to-zero).
Customers: AstraZeneca, Experian, Flo Health, Hawaiian Electric.
Source: https://www.databricks.com/blog/introducing-agent-bricks

### Omnigent — open agent developer platform (meta-harness)
Open-source (Apache 2.0) meta-harness above Claude Code, Codex, Pi, Antigravity, custom agents.
**Runner** wraps any agent in a sandboxed session with uniform API; **Server** handles policies +
sharing. **Contextual Policies** (stateful, enforced at harness layer, not prompts):
Google Drive Policy (Bell-LaPadula "no write-down"), Risk Score Policy (human approval past
threshold), Cost Policy (per-session caps + cheaper-model fallback), Intent-Based Authorization
(least-privilege, defeats prompt injection). Managed Omnigent runs governed on Databricks.
Sources: https://www.databricks.com/blog/introducing-omnigent-meta-harness-combine-control-and-share-your-agents · https://www.databricks.com/blog/contextual-policies-omnigent-using-session-state-better-govern-ai-agents

---

## Agentic Apps

### CustomerLake — agentic CDP (Private Preview)
CDP embedded in the lakehouse. **Profile Agents** (raw data → Customer 360), **Agentic Identity
Resolution (AIR)** (deterministic + probabilistic + agentic), **Campaign Agents**, **Infinity
campaigns** (continuous adaptive loops). No martech duplication; UC/Lakeflow/ML/Genie.
Customers: HP, Getnet by Santander, Zé Delivery (AB InBev).
Source: https://www.databricks.com/blog/introducing-customerlake-agentic-cdp

### Lakewatch — agentic SIEM (Private Preview)
Open, agentic SIEM on the lakehouse. "Fight agents with agents." Genie for NL threat hunting;
Genie Code for detection authoring; **Detection-as-Code** (YAML + SQL/Python, CI/CD backtested);
UC governance; ~80% cost reduction, petabyte scale. Acquisitions: **Antimatter, SiftD.ai**.
"Open Security Lakehouse Ecosystem" (20+ partners). Customers: Adobe, Dropbox.
Source: https://www.databricks.com/blog/databricks-announces-lakewatch-new-agentic-siem

### Databricks Apps — governed vibe coding
- **Genie App Builder:** NL/screenshot → working app; live preview; native workspace/UC awareness; built on **AppKit** (TypeScript SDK).
- **App Spaces:** group-level governance boundary; admins set resources/access/security once.
- **Serverless Micro Apps:** microVM-isolated, scale-to-zero, usage-based.
Source: https://www.databricks.com/blog/enabling-governed-vibe-coding-enterprise-apps-databricks

---

## Open Infrastructure

### Apache Iceberg — UC as production Iceberg catalog
Iceberg **v3** (PuPr Apr 2026 → GA May 2026): deletion vectors (10x faster than copy-on-write),
row lineage, native **VARIANT**. **Managed Iceberg (GA)**, **Foreign Iceberg (GA)** with
credential vending, **External Sharing to Iceberg REST clients (GA)**. Catalog federation
(Glue, Google Cloud, Snowflake Horizon, Palantir). Roadmap: Iceberg v4 adaptive metadata;
**Delta 5.0 to converge on the same framework**.
Sources: https://www.databricks.com/blog/unity-catalog-and-next-era-apache-icebergtm · https://www.databricks.com/blog/next-era-open-lakehouse-apache-icebergtm-v3-public-preview-databricks

### Delta Lake — open format + UniForm
Delta 4.0/4.0.1 (Jan 9 2026): first-class VARIANT, safer Type Widening, tighter UC integration.
**UniForm** = write once to Delta, read as Iceberg from Snowflake/BigQuery/Redshift/Athena/Trino.
Delta 5.0 to converge on Iceberg v4 metadata framework.
Source: https://delta.io/blog/2026-01-09-delta-lake-4-0-1/

### OpenSharing (rebrand of Delta Sharing)
"World's open sharing protocol for the agentic era." Format-agnostic (Delta, Iceberg), zero-copy,
any cloud/vendor. Shares data, models, agents, apps, Genie Spaces. **Global Distribution**
(cross-region, no egress fees), **SecureConnect** (managed proxy, mTLS/IP ACL/Private Link),
Genie Spaces Sharing, Iceberg Sharing.

### Any Cloud / Any Model / Any Data
Cross-cutting theme, not one post. Any Data (open formats, UniForm, catalog federation);
Any Model (Agent Bricks + Unity AI Gateway model choice); Any Cloud (consistent governance +
open APIs + zero-copy sharing across clouds).

---

## Also announced (adjacent)
- **Marketplace** — Apps on Marketplace + **Marketplace Transactions** (use existing Databricks commitment to acquire partner products; 2,500+ listings, 350+ providers).
- **Training** — industry-first **Context Engineer Associate Certification (Beta)**; new courses (Vibecoding, Genie conversational agents, Lakebase apps, Databricks Apps).
- **Free Edition** — Lakebase, GPUs, Agent Bricks now included.

## Method / caveats
- WebSearch + web_search MCP were non-functional during research (400s / stale token). Findings gathered via WebFetch on the blog index + category pages + direct URL resolution, and the Launch Master deck via the Slides REST API.
- Some names still TBD/TBC in the deck: final "Agent Platform / Agent Bricks" name, "Unity Connect/Lakeconnect", certain AI/BI launch-summary items.
