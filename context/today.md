# Today's single target
# Owner: Mentor. One target only. Not a plan version.

- **date**: 2026-12-02 (Sydney) — cycle 2, stage 4 week 2, day 3 (plan v017)
- **stage**: 4 — Data Pipeline (plan v017), week 2
- **competency**: `legacy-data`
- **lane**: build
- **from plan**: v017 week 2 Wed–Thu: add one legacy-style source (DB export / CSV / legacy API)
- **calendar**: Mon ≤30 min evidence check, then Mon–Tue gate on the week-1 slice; Wed–Thu `legacy-data`; Fri `api-auth` debt + first run log. Week is all build. `context-eng` and `api-auth` are not today's target.
- **work**: Add one legacy-style source (DB export, CSV, or legacy API) into the pipeline. The week-1 slice (one source set ingested, chunked, stored, retrievable from one deployed single-region endpoint) was still unrecorded after the Mon–Tue hard cap; do not extend that catch-up. `cloud-deploy` / `context-eng` / `api-auth` remain debt or adjacent work, not a second target.
- **why**: Moved — Wednesday opens week 2's Wed–Thu `legacy-data` window after the hard-capped Mon–Tue `context-eng` catch-up
- **diagram archetype**: `architecture` — the legacy-style source into ingest, chunk, store, and the retrieval endpoint
- **sources**: historical Reddit run 20260906T231515Z — capture 13 (demand 4), capture 03 (demand 3); third pending (only two `legacy-data` items in that run). Fresh Scout run still pending.
  - https://www.reddit.com/r/cscareerquestions/comments/1sywo5n/what_is_the_role_of_an_implementation_engineer/
  - https://www.reddit.com/r/cscareerquestions/comments/1vxnrie/forward_deployed_engineer_roles_seem_like_a_scam/
- **deferred tagged here**: none (deferred/legacy-data.md is empty)
