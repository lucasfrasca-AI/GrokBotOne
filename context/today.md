# Today's single target
# Owner: Mentor. One target only. Not a plan version.

- **date**: 2026-11-30 (Sydney) — cycle 2, stage 4 week 2, day 1 (plan v017)
- **stage**: 4 — Data Pipeline (plan v017), week 2
- **competency**: `context-eng`
- **lane**: build
- **from plan**: v017 week 2 Mon–Tue (hard cap) stand up the week-1 slice in its smallest form — one source set ingested, chunked, stored, retrievable from one deployed single-region endpoint; skip to the legacy source only if already standing
- **calendar**: Mon ≤30 min evidence check, then Mon–Tue gate on the week-1 slice; Wed–Thu `legacy-data`; Fri `api-auth` debt + first run log. Week is all build. `legacy-data` and `api-auth` are not today's target.
- **work**: ≤30 min evidence check (not a second target), then stand up one source set ingested, chunked, stored and retrievable from one deployed single-region endpoint. If that slice is already standing, go to the legacy source instead — plan v017 (29 Nov) recorded none. `cloud-deploy` / `legacy-data` / `api-auth` remain debt or later-week work, not a second target.
- **why**: Stayed — Monday opens week 2's gated Mon–Tue catch-up, and no ingested source set or deployed endpoint was recorded in week 1, so `context-eng` remains the primary
- **diagram archetype**: `architecture` — ingest, chunk, store, and the smallest single-region retrieval endpoint
- **sources**: pending — historical Reddit run 20260906T231515Z has no `context-eng` signal; fresh Scout run still pending
- **deferred tagged here**: none (deferred/context-eng.md is empty)
