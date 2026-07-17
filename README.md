# DAIS 2026 Content Hub

Content for **Data + AI Summit 2026** and the follow-on roadshow — where we
author new demos, leverage what we already have, and assemble stories for
customers.

This repo is a **hybrid**: it holds real, runnable demo code *and* a curated
index that points to existing assets (FEVM deployments, Solution Accelerators,
existing decks and repos). Structure mirrors the DAIS 2026 **Data + AI Platform**
architecture so every conversation ladders up to the same story:

> **Context. Control. Cost. Choice.**

![DAIS 2026 Platform Architecture](shared/diagrams/dais-2026-platform-architecture.png)

## The story

Scaling AI agents in the enterprise requires unifying the data so agents
understand the business (**Context**), governing every action and cost
(**Control**, **Cost**), and avoiding lock-in — any model, any cloud, all your
data (**Choice**). The connective spine is **unified context**, delivered by
**Genie Ontology**.

Full, cited announcement reference: [`narrative/dais-2026-announcements.md`](narrative/dais-2026-announcements.md).

## Layers (navigate by platform layer)

| Layer | Folder | What's inside |
|---|---|---|
| Agentic Apps | [`agentic-apps/`](agentic-apps/) | AI/BI, Databricks Apps, Lakewatch, CustomerLake |
| Agentic Work / Dev | [`agentic-work/`](agentic-work/) | Genie (+ Ontology), Agent Bricks, Omnigent |
| Unified Governance | [`governance/`](governance/) | Unity Catalog, Unity AI Gateway |
| Agentic Data | [`agentic-data/`](agentic-data/) | Lakeflow, Lakehouse (+ //RT), Lakebase, LTAP |
| Open Infrastructure | [`open-infra/`](open-infra/) | Delta Lake, Iceberg, OpenSharing |
| Cross-cutting | [`cross-cutting/`](cross-cutting/) | AI Functions |

Other top-level folders:
- [`narrative/`](narrative/) — the talk track, positioning, and the full announcement reference.
- [`shared/`](shared/) — reusable assets: brand, diagrams (the platform image), templates.
- `roadshow/` — *(added when needed)* thin per-stop folders that reference product content.

## How this repo is organized

**Product folders are created lazily** — only when they have content. We don't
seed empty folders. Each product folder starts from this template:

```
<layer>/<product>/
├── README.md      # hub: what the demo shows, talk track, links out
└── assets.md      # curated links: FEVM deploys, Solution Accelerators, existing decks/repos
```

Add `demo/`, `deck/`, `writeup/` sub-folders to a product **only when that
content exists**:
- `demo/`    — real, runnable demo code (notebooks, DABs, apps).
- `deck/`    — links to Google Slides (decks are **not** committed as binaries).
- `writeup/` — markdown write-ups, one-pagers, blog drafts.

See [`agentic-data/lakebase/`](agentic-data/lakebase/) as the reference example
for how a product folder looks.

## Conventions

- **Naming** follows the DAIS 2026 "Launch Master" deck (see the announcement reference).
- **`assets.md`** is the "leverage what we have" index — links out, not copies.
- **Decks** → Google Slides links, never committed binaries.
- **Demo code** → real and runnable; no CI/deploy scaffolding until a demo needs it.
