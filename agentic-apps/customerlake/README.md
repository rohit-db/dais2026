# CustomerLake

> **Layer:** [Agentic Apps](../) · **Product:** CustomerLake (agentic CDP)
> **One-liner:** An agentic Customer Data Platform embedded in the lakehouse —
> agents build the Customer 360, resolve identities, and run campaigns on the
> data that already lives in Unity Catalog, with no martech copy.

## Why it matters (the pitch)

Marketing teams have spent a decade paying to copy their data into a separate CDP,
only to fight stale profiles and brittle identity graphs. CustomerLake flips that:
the CDP runs *inside* the lakehouse, so **Profile Agents** turn raw data into a
Customer 360, **Agentic Identity Resolution (AIR)** stitches identities
(deterministic + probabilistic + agentic), and **Campaign Agents** run **Infinity
campaigns** — continuous, adaptive loops — all on governed, live data.

Ties to the platform story:
- **Context** — customer profiles are built on the unified lake and Genie Ontology, so agents reason over the real business, not a stale export.
- **Control** — every profile, segment, and campaign action is UC-governed and auditable; no shadow data in a separate martech stack.
- **Cost** — no CDP data duplication or reverse-ETL sprawl; reuse the lakehouse you already pay for.
- **Choice** — open data, any model via Unity AI Gateway, works with the martech you already run.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Profile Agents** (NEW) | Turn raw, multi-source data into a governed Customer 360 automatically — no hand-built profile pipelines. |
| **Agentic Identity Resolution (AIR)** (NEW) | Stitch identities with deterministic + probabilistic + agentic matching, adapting to messy real-world data. |
| **Campaign Agents + Infinity campaigns** (NEW) | Continuous, adaptive campaign loops that plan, act, and learn — not one-shot batch sends. |
| **Embedded in the lakehouse** | Built on UC, Lakeflow, ML, and Genie — no martech duplication, no separate CDP copy. |

Status: **Private Preview.** Early customers: HP, Getnet by Santander, Zé Delivery (AB InBev).

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — point CustomerLake at raw customer data already in Unity Catalog (CRM, web, transactions).
2. **Profiles** — let Profile Agents build the Customer 360; show the governed profile in UC.
3. **Identity** — run Agentic Identity Resolution to stitch anonymous + known identities.
4. **Segment** — build an audience with Genie in natural language, grounded in the ontology.
5. **Campaign** — launch an Infinity campaign; show the adaptive loop optimizing over time.
6. **Govern** — show lineage and access control on every profile and campaign action in UC.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — CustomerLake / Agentic Apps segment.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-apps`, `databricks-apps-python`, `databricks-genie`
- Adjacent products: [Databricks Apps](../) (delivery surface), Genie Ontology (customer context), Lakeflow (ingest)
