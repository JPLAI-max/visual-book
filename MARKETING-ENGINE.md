# Folio's role in the JPL marketing engine (downstream + publish-gated)

> Cross-system note added 2026-12-11. Full decision + architecture: **`jpl-ops-` → `05-DECISIONS/2026-12-11-marketing-engine-clips-front-door-and-rights-model.md`**. This file is context for whoever wires Folio to the marketing engine; it is not code.

## Folio is NOT the marketing engine

Folio ("Visual Books") is a **separate production app**: the **Book Intelligence** pipeline (ingest full text → chapter/character/environment bibles → scene plans → visual-style + narration bibles → cinematic illustrated-book media), admin-reviewed, **generate-once-and-reuse**, cost-capped, with a **Visual Director** for art direction, and **editions unpublished by default** (publishing is a deliberate editorial action). Its own rule already requires *"documented public-domain, owned, or licensed rights plus an editorial action."*

The marketing engine (capture → directive → remake/repost → publish) lives in **STRUCTURE** (`structure-os`), and is productized as a client feature in **Hey Chad** (`CHAD`).

## How they connect

**Marketing sits DOWNSTREAM of Folio, not upstream.**

- Folio = the **poet / creator** version of the engine: ingest a poet's text **with consent** → produce a visual edition (with art direction) → publish-gate it.
- The marketing engine (Hey Chad / STRUCTURE) then **reaches into a *published* Folio edition and posts it** to social + the brand sites.
- It does **not** feed arbitrary Instagram/social links *into* Folio. Folio ingests a **text source**, not a link; a link gets handled by the STRUCTURE Clips engine.

## Rights model (fits Folio's existing design)

- **Public-domain** poets/authors (dead poets, out-of-copyright) → ingest, generate, and publish freely.
- **Living creators** → generate and **preview privately** — a private visual edition **is the pitch** ("here's what I'd turn your work into — want in?"). This is exactly Folio's unpublished-by-default behavior, and it solves the chicken-and-egg (you make it to win them). The **publish/post** stays **locked until the creator opts in**.
- This is the clean version of "turn a poet into a visual book": the poet is a **partner** (opt-in / license), not a target — and it doubles as a platform play.

## Topology

Folio (`JPLAI-max/visual-book`) and Hey Chad (`JPLAI-max/CHAD`) both live in Replit **`@jplmanagemoney`**. STRUCTURE is **`@jpl10101`**.
