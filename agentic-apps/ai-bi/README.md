# AI/BI

> **Layer:** [Agentic Apps](../) · **Product:** AI/BI (Business Intelligence)
> **One-liner:** The consumer BI surface of the lakehouse — AI/BI Dashboards plus
> Genie let every team ask questions of governed data in natural language, on the
> web or mobile, grounded in Unity Catalog.

## Why it matters (the pitch)

BI has always stopped at the analyst. AI/BI pushes it to everyone: **Genie** is the
data-smart coworker that answers natural-language questions and **AI/BI Dashboards**
turn those answers into governed, interactive analytics. Because both sit directly on
Unity Catalog and Genie Ontology, users reason over the real business — not a stale
extract — and every answer carries the same lineage and access control as the
underlying tables. Genie One brings that surface to Slack, Teams, iOS, and Android,
so decisions happen where work happens.

Ties to the platform story:
- **Context** — dashboards and Genie sit on the unified lake and Genie Ontology, so answers reflect the real business, not a copied cube.
- **Control** — every question, query, and dashboard action is UC-governed and auditable; source-native permissions carry through.
- **Cost** — no separate BI extract layer or duplicated semantic model to license and maintain.
- **Choice** — open data, any model via Unity AI Gateway, web and mobile surfaces, works alongside the BI tools you already run.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Genie One** (NEW) | Data-smart AI coworker for every team across Slack/Teams/iOS/Android/dashboards; 84.5% first-attempt accuracy vs 52.4% for competitors, ~2x faster. |
| **Genie Agents** (NEW) | Shareable domain specialists (evolution of Genie Spaces) created from a single prompt; reason over structured + unstructured data; automate forecasts, QBR packets, escalations. |
| **AI/BI Dashboards + mobile** | Governed, interactive dashboards backed by Genie natural-language analytics, now on iOS and Android. |
| **Grounded in Unity Catalog + Genie Ontology** | Natural-language answers inherit source-native permissions and the auto-maintained ontology — no separate semantic layer to curate. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — point Genie at governed tables in Unity Catalog; confirm permissions carry through.
2. **Ask** — ask a business question in natural language; show the first-attempt accuracy and the SQL Genie generated.
3. **Dashboard** — pin the answer into an AI/BI Dashboard; make it interactive for a team.
4. **Agent** — spin up a Genie Agent from a prompt as a shareable domain specialist.
5. **Mobile** — open the same dashboard / Genie on iOS or Android to show BI where work happens.
6. **Govern** — show lineage and access control on every question and dashboard action in UC.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — AI/BI + Genie / Agentic Apps segment.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-aibi-dashboards`, `databricks-genie`
- Adjacent products: Genie Ontology (unified context), [Databricks Apps](../) (custom surfaces), Lakehouse (query engine)
