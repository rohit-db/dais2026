# Unity AI Gateway

> **Layer:** [Unified Governance](../) · **Product:** Unity AI Gateway (Beta)
> **One-liner:** One governed front door for every model, agent, and MCP service
> — so you can adopt any model, control every action, and cap the spend, all from
> the same Unity Catalog you already use for data.

## Why it matters (the pitch)

Enterprises are wiring dozens of models and agents into production, each with its
own key, its own endpoint, its own bill, and no shared guardrails. Unity AI
Gateway makes the AI estate governable the same way Unity Catalog made the data
estate governable: register everything once, enforce policy at runtime, and see
(and cap) the spend in one place.

It governs Databricks-hosted models *and* external ones — **Meta Spark Muse 1.1**,
**Thinking Machines Inkling**, **Claude Fable 5**, and **OpenAI GPT-5.5 + Codex** —
behind a single OpenAI-compatible endpoint, so switching or adding a provider is a
config change, not a re-integration.

Ties to the platform story:
- **Control** — Contextual Service Policies enforce allow/deny/require-approval at
  runtime, with PII, prompt-injection, and unsafe-content protection on every call.
- **Cost** — BYO-key with a unified spend view and **hard spend caps that halt**
  (not just alert), plus cost attribution and cost routing.
- **Choice** — Model Provider Services register any provider once and hot-swap;
  route to Gemini / OpenAI / Anthropic and open-weight models day one, no lock-in.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **Model Provider Services (MPS)** | Define a provider + key once, then hot-swap the underlying model without touching apps. OpenAI-compatible drop-in endpoint; managed MCP (Drive, Jira, Slack, GitHub); routes to Gemini/OpenAI/Anthropic day one. |
| **Contextual Service Policies** (Beta) | Runtime allow / deny / require-approval decisions with PII, prompt-injection, and unsafe-content protection applied per call. |
| **AI Gateway Budgets** | BYO-key with a unified spend view and **hard spend caps** that *halt* traffic (not just alert), plus cost attribution and cost routing to cheaper models. |
| **Observability** | Prompts, traces, tool-calls, and payloads captured; Lakewatch integration; OpenTelemetry; ecosystem partners Palo Alto, CrowdStrike, Zscaler, Okta. |
| **Governs external models** | Meta Spark Muse 1.1, Thinking Machines Inkling, Claude Fable 5, OpenAI GPT-5.5 + Codex — all behind one governed endpoint. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Register** — add a Model Provider Service: one provider + key, exposed as an
   OpenAI-compatible endpoint. Point an app at it.
2. **Choice** — hot-swap the backing model (e.g. Claude Fable 5 → GPT-5.5) with no
   app change; show a request routed to an external provider.
3. **Control** — attach a Contextual Service Policy: block a PII leak / prompt
   injection live, and route a risky action to require-approval.
4. **Cost** — set an AI Gateway Budget with a hard cap; drive spend to the cap and
   show traffic *halt*, then cost attribution per team.
5. **Observe** — open the trace/tool-call view and the Lakewatch integration.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Keynote

- [Data + AI Summit 2026](https://www.databricks.com/dataaisummit) · _Keynote clip: <add exact URL/timestamp>_

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-unity-catalog`, `databricks-model-serving`
- Adjacent products: [Unity Catalog](../) (data + semantics governance), Agent Bricks (governed via this gateway)
