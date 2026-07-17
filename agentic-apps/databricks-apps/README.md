# Databricks Apps

> **Layer:** [Agentic Apps](../) · **Product:** Databricks Apps (governed vibe coding)
> **One-liner:** Build and deploy governed apps on the lakehouse — describe an app
> in natural language and Genie App Builder ships it, running serverless and
> scoped by Unity Catalog, with no separate app platform to secure.

## Why it matters (the pitch)

Vibe coding put app-building in everyone's hands — and left enterprises with a
governance problem. Databricks Apps closes it: **Genie App Builder** turns natural
language or a screenshot into a working app with a live preview, native workspace
and UC awareness, built on **AppKit** (a TypeScript SDK). **App Spaces** give admins
a group-level governance boundary where resources, access, and security are set once,
and **Serverless Micro Apps** run microVM-isolated and scale to zero so cost tracks
usage. The result is vibe coding you can actually ship to production.

Ties to the platform story:
- **Context** — apps are natively workspace- and UC-aware, so they build on the same governed data agents reason over.
- **Control** — App Spaces set resources, access, and security once at the group level; every app inherits UC governance.
- **Cost** — Serverless Micro Apps are microVM-isolated, scale-to-zero, and usage-based — no idle app infrastructure.
- **Choice** — AppKit is an open TypeScript SDK; build with natural language, code, or both, on any model via Unity AI Gateway.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Genie App Builder** (NEW) | Natural language or screenshot → working app; live preview; native workspace/UC awareness; built on AppKit. |
| **App Spaces** (NEW) | Group-level governance boundary — admins set resources, access, and security once for all apps in the space. |
| **Serverless Micro Apps** (NEW) | microVM-isolated, scale-to-zero, usage-based apps — no idle infrastructure to pay for. |
| **AppKit** | TypeScript SDK underneath Genie App Builder — the open foundation for building and extending apps. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — open Genie App Builder inside a workspace; confirm UC awareness.
2. **Build** — describe an app in natural language (or drop a screenshot); watch the live preview render.
3. **Extend** — drop into AppKit (TypeScript) to customize a component the NL flow generated.
4. **Govern** — place the app in an App Space; show resources/access/security set once for the group.
5. **Deploy** — ship as a Serverless Micro App; show microVM isolation and scale-to-zero economics.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — Databricks Apps / governed vibe coding segment.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-apps`, `databricks-apps-python`, `databricks-app-apx`
- Adjacent products: [AI/BI](../ai-bi/) (consumer surface), Genie Ontology (app context), Lakebase (app operational store)
