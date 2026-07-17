# Genie

> **Layer:** [Agentic Work / Dev](../) · **Product:** Genie (the agentic coworker family)
> **One-liner:** A data-smart AI coworker for every employee — grounded in a
> living ontology of the business, so agents reason over the real enterprise
> instead of guessing.

## Why it matters (the pitch)

Every team wants an AI coworker that actually knows their business — their tables,
their metrics, their definitions — not a generic chatbot. Genie delivers that by
sitting on **Genie Ontology**, a living, auto-maintained knowledge graph of the
enterprise. From that one context layer, Genie shows up as a family: a coworker
for everyone (**Genie One**), shareable domain specialists (**Genie Agents**), an
AI partner for data work (**Genie Code**), autonomous operations (**Genie
ZeroOps**), and natural-language app building (**Genie App Builder**). The context
is shared; the surfaces are many.

Ties to the platform story:
- **Context** — Genie Ontology unifies tables, queries, dashboards, pipelines, and docs into one living graph, so every Genie surface reasons over the real business.
- **Control** — source-native permissions are inherited from Unity Catalog; every action is governed and auditable, and ZeroOps only ever works in an isolated sandbox.
- **Cost** — Genie Code hits **77.1%** task success vs 32.1% for general coding agents, and ZeroOps automates ops toil — more work per dollar and per hour.
- **Choice** — any model via Unity AI Gateway, MCP connectivity, and open surfaces (Slack, Teams, iOS, Android, dashboards).

## The Genie family

| Member | Was | What it is |
|---|---|---|
| **Genie Ontology** | _net-new_ | The unified-context layer — a living, auto-maintained knowledge graph the whole family sits on. |
| **Genie One** | Databricks One | The agentic coworker for every team, everywhere they work. |
| **Genie Agents** | AI/BI Genie / Genie Spaces | Shareable domain specialists, created from a single prompt. |
| **Genie Code** | Assistant / Data Science Agent / Data Engineering Agent | AI partner purpose-built for data and ML work. |
| **Genie ZeroOps** | Autopilot | Autonomous detection → remediation → verification for data/AI ops. |
| **Genie App Builder** | _net-new_ | NL/screenshot → working app (delivered via the Databricks Apps surface). |

### Genie Ontology — the context spine
Living, auto-maintained knowledge graph. Auto-extracts "knowledge snippets" from
tables, queries, dashboards, pipelines, docs, and connected apps — **no manual
curation**. **PageRank-like authority ranking** (author authority, usage, links to
certified assets, recency). Source-native permissions inherited from Unity Catalog.
**This is what every Genie product sits on** — build the ontology once, and every
surface gets smarter.

### Genie One — the agentic coworker
Data-smart AI coworker for every team. Meets people in Slack, Teams, iOS, Android,
and dashboards; two-way system connections (Gmail, calendar); scheduling, alerts,
doc generation, custom **skills**, and **MCP**; UC-governed. Benchmark: **84.5%**
first-attempt accuracy vs 52.4% for competitors, ~2x faster.

### Genie Agents — shareable domain specialists
The evolution of Genie Spaces. Created from a single prompt; reason over structured
+ unstructured data; automate forecasts, QBR packets, and escalations; benchmarked
and shared across the team.

### Genie Code — AI partner for data (agentic dev)
Purpose-built agent for data work: **77.1%** success vs 32.1% for general coding
agents. Covers ML training/eval (MLflow), Spark Declarative Pipelines, dashboards,
and multi-step planning; Model Routing; MCP (Jira, Confluence, GitHub); Agent
Skills; Persistent Memory.

### Genie ZeroOps — autonomous data/AI operations
Detection → Assessment (via UC lineage) → Remediation → Verification, run in an
isolated sandbox (zero-copy clones, network isolation) that **never touches prod**.
Covers jobs, pipelines, tables, and ML; apps + Lakebase planned.

### Genie App Builder — NL → app
Turn a prompt or a screenshot into a working app with live preview and native
workspace/UC awareness; built on **AppKit** (TypeScript SDK). Delivered through the
Databricks Apps surface in the [Agentic Apps](../../agentic-apps/) layer.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Genie Ontology** (NEW) | Auto-maintained knowledge graph — the unified-context spine every Genie product sits on; PageRank-like authority ranking, UC-inherited permissions. |
| **Genie One** (renamed) | The agentic coworker (fka Databricks One) — Slack/Teams/mobile/dashboards, skills + MCP, **84.5%** first-attempt accuracy. |
| **Genie Agents** (renamed) | Shareable domain specialists (fka Genie Spaces) built from a single prompt. |
| **Genie Code** (renamed) | AI partner for data work (fka Assistant / DS & DE Agents) — **77.1%** task success, Persistent Memory, MCP. |
| **Genie ZeroOps** (renamed) | Autonomous ops (fka Autopilot) — detect → remediate → verify in an isolated sandbox. |
| **Genie App Builder** (NEW) | NL/screenshot → working app on AppKit; live preview, UC-aware. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Ontology** — show Genie Ontology auto-building from existing tables, queries, and dashboards; highlight authority ranking and UC-inherited permissions.
2. **Coworker** — ask Genie One a real business question in Slack; show it reasoning over the ontology, not a generic LLM.
3. **Specialist** — spin up a Genie Agent from a single prompt for a domain (e.g. sales) and share it with a team.
4. **Build** — use Genie Code to author a pipeline or ML eval; show Persistent Memory and MCP (Jira/GitHub) in the loop.
5. **Operate** — trigger Genie ZeroOps on a broken pipeline; walk detection → remediation → verification in the isolated sandbox.
6. **Ship** — turn a request into an app with Genie App Builder and live preview.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — Genie / Genie Ontology segment.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-genie`, `databricks-agent-bricks`
- Adjacent products: Genie Ontology (the context spine), [Agent Bricks](../) (build/deploy/optimize/govern agents), [Databricks Apps](../../agentic-apps/) (Genie App Builder surface)
