# Lakewatch

> **Layer:** [Agentic Apps](../) · **Product:** Lakewatch (agentic SIEM)
> **One-liner:** An open, agentic SIEM on the lakehouse — "fight agents with
> agents" with Detection-as-Code, natural-language threat hunting via Genie, and
> Unity Catalog governance, at petabyte scale and ~80% lower cost.

## Why it matters (the pitch)

Security teams face agent-speed threats with human-speed tooling and legacy SIEM
economics that punish you for keeping data. Lakewatch flips both: it runs on the
lakehouse so you keep petabytes of security data at ~**80% lower cost**, and it
**fights agents with agents** — **Genie** lets analysts threat-hunt in natural
language, **Genie Code** authors detections, and **Detection-as-Code** (YAML with
SQL/Python, CI/CD, backtested) makes detection logic a versioned, testable artifact.
Everything is governed by Unity Catalog, and the **Open Security Lakehouse Ecosystem**
plus the **Antimatter** and **SiftD.ai** acquisitions keep it open, not locked in.

Ties to the platform story:
- **Context** — security telemetry lives on the unified lake, so agents hunt across all of it, not a sampled subset.
- **Control** — Detection-as-Code is version-controlled and CI/CD backtested; every action is UC-governed and auditable.
- **Cost** — lakehouse economics deliver ~80% cost reduction vs legacy SIEM; keep petabytes without penalty.
- **Choice** — open Security Lakehouse Ecosystem (20+ partners), open formats, any model — no proprietary SIEM lock-in.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Agentic SIEM — "fight agents with agents"** (NEW) | Open, agentic SIEM on the lakehouse that meets agent-speed threats with agents of its own. |
| **Detection-as-Code** (NEW) | Detections as YAML + SQL/Python, version-controlled, CI/CD, and backtested — detection logic as a testable artifact. |
| **Genie for NL threat hunting + Genie Code for authoring** (NEW) | Analysts hunt in natural language via Genie; Genie Code authors and maintains detections. |
| **Open Security Lakehouse Ecosystem** | 20+ partners, plus the Antimatter and SiftD.ai acquisitions; petabyte scale at ~80% lower cost. |

Status: **Private Preview.** Early customers: Adobe, Dropbox.

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — land security telemetry on the lakehouse; show the cost/scale story vs legacy SIEM.
2. **Hunt** — ask Genie a threat-hunting question in natural language; show the governed answer.
3. **Author** — use Genie Code to write a detection; commit it as Detection-as-Code (YAML + SQL/Python).
4. **CI/CD** — backtest the detection in the pipeline before it goes live.
5. **Respond** — trigger on a detection; show agents responding at agent speed.
6. **Govern** — show UC governance and lineage over detections and security data.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — Lakewatch / Agentic Apps (security) segment.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-unity-catalog`
- Adjacent products: Unity AI Gateway (agent observability integration), Genie Ontology (security context), [AI/BI](../ai-bi/) (analyst surface)
