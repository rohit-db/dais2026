# Agentic Work / Dev

> **Layer:** Agentic Work / Dev — data-smart coworkers for every employee, and
> the tools to develop and deploy agents, apps, and models.
> **Story:** *Context.* Build agents on a living, shared understanding of the
> business — then govern, optimize, and ship them at scale.

The middle of the [platform architecture](../shared/diagrams/dais-2026-platform-architecture.png):
the layer where humans and agents get work done. It puts a **data-smart coworker
in front of every employee** (Genie) and gives builders a way to **develop and
deploy agents, apps, and models** (Agent Bricks, Omnigent). See the
[platform narrative](../narrative/) and the
[full announcement reference](../narrative/dais-2026-announcements.md).

## Genie Ontology — the unified-context spine

Everything in this layer — and much of the platform above and below it — sits on
**Genie Ontology**: a living, auto-maintained knowledge graph of the business.
It auto-extracts "knowledge snippets" from tables, queries, dashboards, pipelines,
docs, and connected apps (no manual curation), ranks them with **PageRank-like
authority** (author authority, usage, links to certified assets, recency), and
inherits source-native permissions from Unity Catalog. This is the **missing
context layer** that lets agents understand the enterprise rather than guess at
it — and **every Genie product sits on it**. Treat it as the spine, not a feature.

## Products in this layer

| Product | What it is | DAIS 2026 headline |
|---|---|---|
| **Genie Ontology** | The unified-context layer (living knowledge graph) | Auto-maintained business ontology every Genie product sits on |
| **Genie One** | The agentic coworker for every team | Data-smart coworker in Slack/Teams/mobile/dashboards; **84.5%** first-attempt accuracy |
| **Genie Agents** | Shareable domain specialists (fka Genie Spaces) | Built from a single prompt; reason over structured + unstructured data |
| **Genie Code** | AI partner for data work (agentic dev) | **77.1%** success vs 32.1% for general coding agents; MCP, Agent Skills, Memory |
| **Genie ZeroOps** | Autonomous data/AI operations (fka Autopilot) | Detect → assess → remediate → verify, in an isolated sandbox, never touching prod |
| **Genie App Builder** | NL/screenshot → working app | Live preview, native UC awareness; built on AppKit (see Agentic Apps) |
| **Agent Bricks** | Build / Deploy / Optimize / Govern agents | Auto eval + judges + optimization; up to **10x lower cost**; Agent Memory, Sandbox, AI Runtime |
| **Omnigent** | Open OSS meta-harness for agents | Apache 2.0 harness over Claude Code/Codex/etc.; **Contextual Policies** enforced at the harness |

## Product folders

Created lazily as content lands. Each follows the repo's product template
(`README.md` + `assets.md`, with `demo/`/`deck/`/`writeup/` added when they exist).

- [`genie/`](genie/) — **reference example** for the product-folder format (the flagship).
- [`agent-bricks/`](agent-bricks/) — Build / Deploy / Optimize / Govern agents; auto eval + judges + optimization, Agent Memory / Sandbox / AI Runtime.
- [`omnigent/`](omnigent/) — open OSS meta-harness (Apache 2.0); Runner + Server, Contextual Policies enforced at the harness layer.

## Keynote & sessions

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — product keynote covering the Agentic Work / Dev layer.
