# Agentic Apps

> **Layer:** Agentic Apps — where agents meet the business user.
> **Story:** *Deploy agents at scale to transform work* — governed, packaged
> applications that put agents in front of every team, on the data they already trust.

The top of the [platform architecture](../shared/diagrams/dais-2026-platform-architecture.png):
the consumer surfaces and ready-to-run agentic applications that sit on the
unified context below them — BI, custom apps, security, and marketing, all
governed by Unity Catalog and powered by Genie. See the [platform narrative](../narrative/)
and the [full announcement reference](../narrative/dais-2026-announcements.md).

## Products in this layer

| Product | What it is | DAIS 2026 headline |
|---|---|---|
| **AI/BI** | Business Intelligence — Genie One consumer surface + dashboards | Genie One as the data-smart coworker for every team; agentic dashboards |
| **Databricks Apps** | Governed vibe coding — build & deploy apps | Genie App Builder (NL→app), App Spaces, Serverless Micro Apps, AppKit |
| **Lakewatch** | Agentic SIEM (security) | Open agentic SIEM — "fight agents with agents"; Detection-as-Code; ~80% cost cut |
| **CustomerLake** | Agentic CDP (marketing) | CDP embedded in the lakehouse — Profile Agents, AIR, Infinity campaigns |

## Product folders

Each follows the repo's product template (`README.md` + `assets.md`, with
`demo/`/`deck/`/`writeup/` added when they exist).

- [`ai-bi/`](ai-bi/) — AI/BI: Genie + AI/BI Dashboards as the consumer BI surface.
- [`databricks-apps/`](databricks-apps/) — Databricks Apps: governed vibe coding (Genie App Builder, App Spaces, Serverless Micro Apps, AppKit).
- [`lakewatch/`](lakewatch/) — Lakewatch: open agentic SIEM (Detection-as-Code, ~80% cost cut).
- [`customerlake/`](customerlake/) — CustomerLake: agentic CDP embedded in the lakehouse; also the **reference example** for the product-folder format.

## Keynote & sessions

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — product keynote covering the Agentic Apps layer.
