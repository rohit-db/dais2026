# Narrative

The talk track and positioning spine for all DAIS 2026 content. Every product
folder ladders up to the story told here.

## Context. Control. Cost. Choice.

Scaling AI agents in the enterprise requires four things:

- **Context** — unify the data; build an ontology so agents understand the business.
- **Control** — govern every action; manage risk.
- **Cost** — keep agent economics viable at 10,000x scale.
- **Choice** — any model, any cloud, all your data; avoid lock-in.

![DAIS 2026 Platform Architecture](../shared/diagrams/dais-2026-platform-architecture.png)

## The spine: unified context (Genie Ontology)

The thread that connects every layer is **unified context** — a shared,
governed map of how the business actually works — delivered by **Genie
Ontology**. Data flows up from the [Agentic Data](../agentic-data/) foundation,
is governed by [Unity Catalog + Unity AI Gateway](../governance/), given meaning
by Genie Ontology in [Agentic Work](../agentic-work/), and consumed by
[Agentic Apps](../agentic-apps/). Open formats ([Open Infrastructure](../open-infra/))
keep it all portable.

## Contents

- **[`dais-2026-announcements.md`](dais-2026-announcements.md)** — the full,
  cited announcement reference. Every product, what's new, blog links, and the
  authoritative naming table. Compiled from the "Launch Master" deck (202 slides)
  + blog research. **Start here** for messaging and product facts.

## How to use this for a talk or roadshow stop

1. Open with the four-word thesis and the architecture diagram.
2. Walk the layers bottom-up (data → governance → work → apps) or lead with the
   customer's pain point and drop into the relevant layer.
3. For each product, pull the pitch + "what's new" from its folder README, and
   the reusable demo/deck from its `assets.md`.
4. A per-stop `roadshow/<stop>/` folder can curate a subset — reference the
   product folders, don't copy them.
