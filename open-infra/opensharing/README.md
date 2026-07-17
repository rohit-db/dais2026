# OpenSharing

> **Layer:** [Open Infrastructure](../) · **Product:** OpenSharing (open sharing protocol, fka Delta Sharing)
> **One-liner:** The world's open sharing protocol for the agentic era — format-agnostic,
> zero-copy sharing of data, models, agents, apps, and Genie Spaces across any cloud,
> any vendor, no egress fees.

## Why it matters (the pitch)

OpenSharing is the rebrand and expansion of **Delta Sharing** into "the world's open
sharing protocol for the agentic era." It's **format-agnostic** (share Delta *and*
Iceberg), **zero-copy**, and works across **any cloud and any vendor**. Critically for the
agentic era, it shares more than tables: **data, models, agents, apps, and Genie Spaces**.
New capabilities make it production-grade at global scale — **Global Distribution**
(cross-region access with no egress fees), **SecureConnect** (a managed proxy with
mTLS / IP ACL / Private Link), **Genie Spaces Sharing**, and **Iceberg Sharing** (expose
UC Iceberg tables to any Iceberg REST client via external catalogs).

Ties to the platform story:
- **Choice** — open protocol, format-agnostic (Delta or Iceberg), any cloud, any vendor,
  any Iceberg REST client; recipients aren't forced onto Databricks or a proprietary format.
- **Context** — share not just data but **models, agents, apps, and Genie Spaces**, so
  partners and agents get the full working context, not raw tables to re-stitch.
- **Control** — **SecureConnect** (managed proxy, mTLS, IP ACL, Private Link) and UC
  governance mean every share is authenticated, scoped, and audited; **Global
  Distribution** removes egress fees without loosening control.

## What's new at DAIS 2026

| Capability | What it does |
|---|---|
| **OpenSharing** (rebrand of Delta Sharing) | The open sharing protocol for the agentic era — format-agnostic (Delta, Iceberg), zero-copy, any cloud / any vendor. |
| **Shares more than data** | Share **data, models, agents, apps, and Genie Spaces** — not just tables. |
| **Global Distribution** | Cross-region access to shared assets with **no egress fees**. |
| **SecureConnect** | Managed proxy for shares with **mTLS, IP ACL, and Private Link**. |
| **Genie Spaces Sharing** | Share governed Genie Spaces so recipients get the analytics context, not raw data. |
| **Iceberg Sharing** | Expose UC Iceberg tables via external catalogs so **any Iceberg REST client** can read them. |

Full detail + citations: [`../../narrative/dais-2026-announcements.md`](../../narrative/dais-2026-announcements.md).

## Keynote

- Data + AI Summit 2026: https://www.databricks.com/dataaisummit
- _Keynote clip: <add exact URL/timestamp>_

## Demo / talk track

_Populate as content is built. Suggested outline:_

1. **Setup** — create a share in Unity Catalog over a Delta table and an Iceberg table;
   show it's **format-agnostic** and **zero-copy**.
2. **Cross-vendor read** — have a recipient on another cloud / vendor read the shared data
   with **no copy** and **no egress fee** (Global Distribution).
3. **SecureConnect** — route the share through the managed proxy; show **mTLS / IP ACL /
   Private Link** controlling access.
4. **Share beyond data** — share a **model, an agent, an app, and a Genie Space**, not just
   tables — the recipient gets working context.
5. **Iceberg Sharing** — expose a UC Iceberg table via an external catalog and read it from
   **any Iceberg REST client**.
6. **Choice close** — one open protocol, any format, any cloud, any vendor; UC governance
   holds across every share.

> When demo code exists, add a `demo/` folder here (notebooks / DAB / app) and
> link it from this outline. When a deck exists, add `deck/` with the Slides
> link. Written narrative goes in `writeup/`.

## Existing assets to leverage

See [`assets.md`](assets.md) — curated links to FEVM deployments, Solution
Accelerators, existing decks, and account demos we can reuse rather than rebuild.

## Related

- Skills: `databricks-unity-catalog`
- Adjacent products: [Apache Iceberg](../iceberg/) (Iceberg Sharing to REST clients), [Delta Lake](../delta-lake/) (shared format), Unity Catalog (governance + shares)
