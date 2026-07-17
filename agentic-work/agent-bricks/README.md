# Agent Bricks

> **Layer:** [Agentic Work / Dev](../) · **Product:** Agent Bricks (Build / Deploy / Optimize / Govern)
> **One-liner:** Declare an agent's task in natural language, connect your data,
> and Agent Bricks auto-generates the evals, optimizes the agent, and ships it —
> up to **10x lower cost** at higher quality, all governed by Unity Catalog.

## Why it matters (the pitch)

Most teams can prototype an agent in an afternoon and then spend months stuck on
the hard part: proving it's good enough, making it cheaper, and keeping it
governed. Agent Bricks closes that loop. You **declare the task in natural
language and connect your data**; it **auto-generates eval benchmarks and custom
LLM judges**, then runs **auto-search optimization** (prompt engineering,
fine-tuning, reward models, test-time adaptation) to **balance cost against
quality** — a process grounded in Databricks research on **ALHF** (Agent Learning
from Human Feedback). The result is a serverless agent you deploy as a Databricks
App and govern through the Unity AI Gateway, backed by managed **Agent Memory**,
an isolated **Agent Sandbox**, and a scale-to-zero **AI Runtime**.

Ties to the platform story:
- **Context** — connect your data and Agent Bricks grounds the agent in it; **Agent Memory** carries managed, UC-governed context across sessions.
- **Control** — every agent is governed through the **Unity AI Gateway**; the **Agent Sandbox** isolates code execution (serverless Python REPL, egress control) so agents run safely.
- **Cost** — auto-optimization balances cost vs quality for up to **10x lower cost** at higher quality; **AI Runtime** is serverless GPU (A10/H100) that scales to zero.
- **Choice** — any model, optimized automatically (prompt eng, fine-tuning, reward models, test-time adaptation); deploy as serverless Databricks Apps.

### The four stages
- **Build** — declare the task in natural language, connect your data; no framework wiring required.
- **Deploy** — ship as a serverless **Databricks App**, backed by the serverless **AI Runtime** (GPU A10/H100, scale-to-zero).
- **Optimize** — auto-generate eval benchmarks + **custom LLM judges**, then auto-search across prompt engineering, fine-tuning, reward models, and test-time adaptation to balance cost vs quality (research: **ALHF**).
- **Govern** — every agent runs behind the **Unity AI Gateway**; **Agent Memory** (managed cross-session, UC-governed) and **Agent Sandbox** (isolated serverless Python REPL, egress control) keep it safe and auditable.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Auto eval + custom LLM judges** (NEW) | Declare the task in NL + connect data → auto-generate eval benchmarks and custom LLM judges; no hand-built test sets. |
| **Auto-search optimization** (NEW) | Prompt engineering, fine-tuning, reward models, and test-time adaptation searched automatically to balance cost vs quality (research: **ALHF**). |
| **Up to 10x lower cost** | Optimization delivers higher quality at up to **10x lower cost** than a hand-tuned baseline. |
| **Agent Memory** (NEW) | Managed cross-session memory, UC-governed. |
| **Agent Sandbox** (NEW) | Isolated serverless Python REPL with egress control for safe code execution. |
| **AI Runtime** (NEW) | Serverless GPU (A10/H100), scale-to-zero. |
| **Serverless deploy + Unity AI Gateway** | Deploy as serverless Databricks Apps; govern every agent through the Unity AI Gateway. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Declare** — describe the agent's task in natural language and connect a Unity Catalog dataset; no framework code.
2. **Evaluate** — show Agent Bricks auto-generating eval benchmarks and custom LLM judges from the task + data.
3. **Optimize** — run auto-search (prompt eng, fine-tuning, reward models, test-time adaptation); watch the cost/quality curve move toward **10x lower cost**.
4. **Ground** — enable **Agent Memory** for cross-session context and run tool code inside the **Agent Sandbox** (isolated REPL, egress control).
5. **Deploy** — ship as a serverless Databricks App on the **AI Runtime** (scale-to-zero GPU).
6. **Govern** — route the agent through the **Unity AI Gateway**; show the audit and policy story.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- DAIS 2026 on-demand hub: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_ — Agent Bricks segment.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-agent-bricks`, `databricks-mlflow-evaluation`, `agent-evaluation`
- Adjacent products: [Genie](../genie/) (the coworker family on Genie Ontology), [Omnigent](../omnigent/) (open meta-harness for agents), [Databricks Apps](../../agentic-apps/) (serverless deploy surface)
- Customers: AstraZeneca, Experian, Flo Health, Hawaiian Electric
