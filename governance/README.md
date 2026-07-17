# Unified Governance

> **Layer:** Unified Governance — Data + AI control and cost management.
> **Story:** *Control* + *Cost.* One governance model for every table, model,
> agent, and dollar — so you can scale the AI estate without losing the plot on
> access, risk, or spend.

The middle of the [platform architecture](../shared/diagrams/dais-2026-platform-architecture.png):
a single control plane spanning data *and* AI. **Unity Catalog** governs the
data and its semantics; **Unity AI Gateway** governs the models, agents, and
their cost. See the [platform narrative](../narrative/) and the
[full announcement reference](../narrative/dais-2026-announcements.md).

## Products in this layer

| Product | What it is | DAIS 2026 headline |
|---|---|---|
| **Unity Catalog** | Data + AI governance (access, semantics, lineage) | Global UC, ABAC Grant Policies, Glossary, Governance Hub, Managed Tables |
| **Unity AI Gateway** | Govern the entire AI estate (models, agents, cost) | Model Provider Services, Contextual Service Policies, hard budget caps |

### Unity Catalog at a glance

| Area | Capabilities |
|---|---|
| **Access** | ABAC Grant Policies; Identity + Context Attributes (Preview); Tag Propagation; RBAC (PuPr) |
| **Semantics** | Glossary (Preview, AI-authored via Genie Code); Domains (PuPr); Metrics expansion (multi-fact, LOD, BI import) |
| **Observability / Lineage** | External Lineage (GA); Table Insights; cross-cloud four-level namespace; Managed DR |
| **Global UC** (NEW) | Discover / govern / access across clouds & regions from one place; enforced at source metastore, no replication |
| **Governance Hub** (Private Preview) | Posture / risk / ops command center |
| **Managed Tables** (PuPr) | External engines (Spark, Flink, DuckDB, Starburst) read/write UC managed Delta; Catalog Commits; Predictive Optimization |

### Unity AI Gateway at a glance

| Area | Capabilities |
|---|---|
| **Model Provider Services** | Define provider + key once, hot-swap; OpenAI-compatible drop-in endpoint; routes to Gemini/OpenAI/Anthropic day one |
| **Contextual Service Policies** (Beta) | Runtime allow / deny / require-approval; PII, prompt-injection, unsafe-content protection |
| **AI Gateway Budgets** | BYO-key, unified spend view, **hard spend caps** (halt, not just alert), cost attribution + cost routing |
| **Observability** | Prompts / traces / tool-calls / payloads; Lakewatch integration; OpenTelemetry |

## Product folders

Each follows the repo's product template (`README.md` + `assets.md`, with
`demo/`/`deck/`/`writeup/` added when they exist).

- [`unity-catalog/`](unity-catalog/) — data + AI governance: access, semantics, lineage, Global UC, Managed Tables.
- [`unity-ai-gateway/`](unity-ai-gateway/) — govern the entire AI estate (models, agents, cost); also the **reference example** for the product-folder format.

## Keynote & sessions

- [Data + AI Summit 2026](https://www.databricks.com/dataaisummit)
- _Keynote clip: <add exact URL/timestamp>_
