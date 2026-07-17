# Omnigent

> **Layer:** [Agentic Work / Dev](../) · **Product:** Omnigent (open OSS meta-harness, Apache 2.0)
> **One-liner:** An open meta-harness that wraps any agent — Claude Code, Codex,
> Pi, Antigravity, your own — in a sandboxed session with a uniform API, and
> enforces **Contextual Policies** at the harness layer, not in prompts.

## Why it matters (the pitch)

Every team is now running a zoo of agents — Claude Code, Codex, Pi, Antigravity,
plus home-grown ones — each with its own harness, its own session model, and its
own (often nonexistent) governance story. Omnigent is the **open-source
(Apache 2.0) meta-harness** that sits above all of them. Its **Runner** wraps any
agent in a sandboxed session behind a uniform API; its **Server** handles policies
and sharing. The key idea is **Contextual Policies**: governance that is
**stateful and enforced at the harness layer, not stuffed into prompts** — so it
holds even when the model is jailbroken or prompt-injected. Run it yourself, or
run **Managed Omnigent** governed on Databricks.

Ties to the platform story:
- **Context** — the Runner gives every agent a uniform, sandboxed session with shared state; the Server tracks that state so policies can reason over the whole session, not a single turn.
- **Control** — **Contextual Policies** are enforced at the harness layer, not prompts: Google Drive Policy (Bell-LaPadula "no write-down"), Risk Score Policy (human approval past a threshold), and **Intent-Based Authorization** (least-privilege that defeats prompt injection).
- **Cost** — the **Cost Policy** enforces per-session caps and falls back to cheaper models automatically.
- **Choice** — open source (Apache 2.0), wraps any agent (Claude Code, Codex, Pi, Antigravity, custom); self-host or run Managed Omnigent on Databricks.

### Architecture
- **Runner** — wraps any agent in a sandboxed session and exposes a **uniform API**, so every agent looks the same to the layer above.
- **Server** — handles **policies** and **sharing** across agents and users.
- **Position** — sits *above* the agent harnesses (Claude Code, Codex, Pi, Antigravity, custom), not beside them — a meta-harness.

### Contextual Policies (enforced at the harness, not prompts)
- **Google Drive Policy** — Bell-LaPadula "no write-down": an agent that has read sensitive data can't write it to a less-trusted destination.
- **Risk Score Policy** — requires human approval once an action's risk crosses a threshold.
- **Cost Policy** — per-session spend caps with automatic fallback to cheaper models.
- **Intent-Based Authorization** — least-privilege authorization tied to declared intent; **defeats prompt injection** because the grant, not the prompt, decides what's allowed.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Omnigent** (NEW) | Open-source (**Apache 2.0**) meta-harness above Claude Code, Codex, Pi, Antigravity, and custom agents. |
| **Runner** (NEW) | Wraps any agent in a sandboxed session with a uniform API. |
| **Server** (NEW) | Handles policies + sharing across agents and users. |
| **Contextual Policies** (NEW) | Stateful governance enforced at the harness layer, not in prompts. |
| **Google Drive Policy** | Bell-LaPadula "no write-down" for sensitive data. |
| **Risk Score Policy** | Human approval required past a risk threshold. |
| **Cost Policy** | Per-session caps + cheaper-model fallback. |
| **Intent-Based Authorization** | Least-privilege authorization that defeats prompt injection. |
| **Managed Omnigent** | Runs governed on Databricks. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Wrap** — point the **Runner** at an existing agent (e.g. Claude Code) and show the uniform, sandboxed session API.
2. **Govern** — attach **Contextual Policies** via the **Server** and show they live at the harness layer, not in the prompt.
3. **No write-down** — trigger the **Google Drive Policy** (Bell-LaPadula) and watch a sensitive-data write get blocked.
4. **Approve** — cross the **Risk Score Policy** threshold and show the human-approval gate.
5. **Cap cost** — hit the **Cost Policy** per-session cap and watch automatic fallback to a cheaper model.
6. **Defeat injection** — attempt a prompt-injection attack and show **Intent-Based Authorization** holding the line.
7. **Managed** — show the same policies running governed on **Managed Omnigent** on Databricks.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — Omnigent segment.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-agent-bricks`
- Adjacent products: [Agent Bricks](../agent-bricks/) (build/deploy/optimize/govern agents), [Genie](../genie/) (the coworker family on Genie Ontology)
