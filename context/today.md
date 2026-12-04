# Today's single target
# Owner: Mentor. One target only. Not a plan version.

- **date**: 2026-12-04 (Sydney) — cycle 2, stage 4 week 2, day 5 (plan v017)
- **stage**: 4 — Data Pipeline (plan v017), week 2
- **competency**: `api-auth`
- **lane**: build
- **from plan**: v017 week 2 Fri: one auth check on the endpoint + first run log
- **calendar**: Mon ≤30 min evidence check, then Mon–Tue gate on the week-1 slice; Wed–Thu `legacy-data`; Fri `api-auth` debt + first run log. Week is all build. `legacy-data` and `context-eng` are not today's target.
- **work**: Add one auth check on the retrieval endpoint and write the first run log. The week-1 slice (one source set ingested, chunked, stored, retrievable from one deployed single-region endpoint) was still unrecorded after the Mon–Tue hard cap, and Wed–Thu `legacy-data` had no recorded completion; do not extend that catch-up or open a second target. `cloud-deploy` / `context-eng` / `legacy-data` remain debt or adjacent work, not a second target.
- **why**: Moved — Friday opens week 2's `api-auth` debt + first run log window after the Wed–Thu `legacy-data` days. Week 2 ends today.
- **diagram archetype**: `sequence` — the auth check on the retrieval request path (request → auth gate → allow/deny → retrieve)
- **sources**: historical Reddit run 20260906T231515Z — capture 13 (demand 4), capture 03 (demand 4), capture 02 (demand 3). Fresh Scout run still pending.
  - https://www.reddit.com/r/cscareerquestions/comments/1sywo5n/what_is_the_role_of_an_implementation_engineer/
  - https://www.reddit.com/r/cscareerquestions/comments/1vxnrie/forward_deployed_engineer_roles_seem_like_a_scam/
  - https://www.reddit.com/r/ExperiencedDevs/comments/1qxtynq/forward_deployed_engineer_role/
- **deferred tagged here**: none (deferred/api-auth.md is empty)
