# DAIS 2026 Content Hub — Design

**Date:** 2026-07-17
**Owner:** Rohit Bhagwat (SA, Databricks)
**Status:** Approved for implementation

## Purpose

A single repository to author and organize all **Data + AI Summit 2026** and
roadshow content. It is a **hybrid**: it holds fresh, runnable demo code *and* a
curated index that points to existing assets (FEVM deployments, Solution
Accelerators, existing decks and repos) so we leverage what already exists
rather than rebuild it.

The repo is organized to mirror the canonical DAIS 2026 **Data + AI Platform**
story — *"Context. Control. Cost. Choice."* — so every roadshow conversation
ladders up to the same architecture and positioning.

## Audience & Use

- **Primary:** Rohit (authoring), and teammates who assemble roadshow stops.
- **Consumers:** customers at DAIS and on the roadshow.
- **Content lifecycle:** author by topic once; per-event folders reference the
  topic content rather than copying it (single source of truth per theme).

## Organizing Principle — mirror the platform diagram

The reference architecture ("Context. Control. Cost. Choice.") has five layers.
Top-level folders mirror those layers; products nest inside. A connective
narrative thread — **unified context / Genie Ontology** — ties the layers
together and lives in `narrative/`.

| Platform layer | Folder | Products it holds |
|---|---|---|
| Agentic Apps | `agentic-apps/` | AI/BI, Apps, Lakewatch, CustomerLake |
| Agentic Work / Dev | `agentic-work/` | Genie, Agent Bricks, Omnigent |
| Unified Governance | `governance/` | Unity Catalog, Unity AI Gateway |
| Agentic Data | `agentic-data/` | Lakeflow, Lakehouse, Lakebase |
| Open Infrastructure | `open-infra/` | Delta Lake, Iceberg, Any Cloud/Model/Data |
| Cross-cutting | `cross-cutting/` | AI Functions (SQL primitives used everywhere) |

Structure is intentionally **flexible** — layers and products can be renamed or
moved as the story evolves.

## Repository Structure

```
dais2026/
├── README.md                  # repo hub: the platform story + nav to every layer
│                              #   + the per-product folder template (copy-paste)
├── .gitignore                 # Databricks / Python / Node artifacts
├── docs/superpowers/specs/    # this design doc lives here
├── narrative/                 # "Context. Control. Cost. Choice." talk track;
│                              #   unified context / Genie Ontology spine; positioning
├── agentic-apps/README.md     # what belongs here + link up to narrative
├── agentic-work/README.md
├── governance/README.md
├── agentic-data/README.md
├── open-infra/README.md
├── cross-cutting/README.md    # AI Functions
├── shared/                    # reusable assets: brand, diagrams (platform image), templates
│   └── diagrams/              # the DAIS 2026 platform architecture image
└── roadshow/                  # (lazy) thin per-stop folders that REFERENCE product content
```

### Per-product folder — created lazily

Product folders (e.g. `agentic-data/lakebase/`) are **not** scaffolded up front.
Each is created when it has content, using this template (documented in root
`README.md`):

```
agentic-data/lakebase/
├── README.md      # hub: what the demo shows, talk track, links out
└── assets.md      # curated links: FEVM deploys, Solution Accelerators, existing decks/repos
```

`demo/`, `deck/`, and `writeup/` sub-folders are added to a product **only when
that content exists**:

- `demo/`   — real, runnable demo code (notebooks, DABs, apps).
- `deck/`   — links to Google Slides (decks are **not** committed as binaries).
- `writeup/`— markdown write-ups / one-pagers / blog drafts.

## What gets scaffolded now vs. lazily

**Now (initial commit):**
- Repo root: `README.md` (platform story + nav + per-product template), `.gitignore`.
- Layer folders: `agentic-apps/`, `agentic-work/`, `governance/`, `agentic-data/`,
  `open-infra/`, `cross-cutting/` — each with a short `README.md` stating what
  belongs there and linking up to `narrative/`.
- `narrative/README.md` — the Context/Control/Cost/Choice story and the
  unified-context (Genie Ontology) spine.
- `shared/diagrams/` — the DAIS 2026 platform architecture image.
- This design doc under `docs/superpowers/specs/`.

**Lazily (as content arrives):**
- Individual product folders (`lakebase/`, `genie/`, …).
- `roadshow/` and its per-stop folders.
- `demo/` / `deck/` / `writeup/` sub-folders inside products.

Rationale: avoid empty scaffolding; grow structure to fit real content.

## Conventions

- **Product template** = `README.md` + `assets.md`.
- **`assets.md`** = the "leverage what we have" index — curated links out to FEVM
  deployments, Solution Accelerators, existing decks/repos.
- **Decks** → Google Slides links (never committed binaries).
- **Write-ups** → markdown. **Demo code** → real and runnable.
- **Narrative thread:** unified context / Genie Ontology is called out in
  `narrative/`, not buried inside a single product.

## Current DAIS 2026 announcement landscape (context for content)

From the Databricks blog (as of 2026-07-17), announcements map to layers:

- **Agentic Apps:** CustomerLake (agentic CDP), Lakewatch (agentic security).
- **Agentic Work:** Omnigent contextual policies; Genie One + Genie Ontology
  (unified context).
- **Governance:** Unity AI Gateway governing third-party models (e.g. Meta Spark
  Muse 1.1).
- **Agentic Data:** Lakebase → LTAP evolution.
- **Open Infrastructure:** Apache Spark 4.2; Delta Lake / Iceberg.

## Git & Remote

- Initialize git; first commit is the scaffold + this spec.
- Create a **public** GitHub repo under **`rohit-db`** via `gh`, then push.

## Non-Goals (YAGNI)

- No CI/CD, deploy automation, or bundle configs until a demo needs them.
- No empty product/roadshow folders.
- No committed deck binaries.
- No unrelated refactoring.
