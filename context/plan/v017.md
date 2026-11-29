# Learning Plan — v017

- **Written:** 2026-11-29 (AEST)
- **Owner:** Curriculum (reports to Mentor)
- **Prior:** v016
- **Status:** active — FDE 11-stage map as syllabus spine; cycle 1 (stages 1–3) **closed** Fri 2026-11-20; cycle 2 = stages 4–5, stage 4 week 2 next
- **Trigger:** standing Sunday 18:00 AEST rewrite (no two-run Mentor gap)

## Syllabus spine (Lucas, 2026-09-12)

Work in the order it happens. Matrix IDs score progress; this map sets sequence.

| # | phase | stage |
|---|-------|-------|
| 1 | PLAN | Discovery / Design — Use Case, Success Metrics, Readiness, Business Case |
| 2 | PLAN | Compliance — Data Sovereignty, Privacy, Regulation, Risk Management |
| 3 | BUILD | Infrastructure / Hosting — Solution Architecture, Hosting Model, Cloud Provider, Compute, Networking, Interfaces, IaC |
| 4 | BUILD | Data Pipeline — Retrieval Strategy, Sources, Ingestion, Chunking, Storage, Retrieval Techniques |
| 5 | BUILD | Model Configuration — Access, Selection, Customisation, Prompt / Context Engineering, Inference Parameters |
| 6 | BUILD | Orchestration / Harness — Agent Patterns, Frameworks, Tool Calling, Memory, Caching, Resilience, Human-in-the-Loop |
| 7 | BUILD | Security / Guardrails — Input Controls, Data Protection, Access Control, Output Controls, Abuse Prevention |
| 8 | VALIDATE | Evaluation / Tuning — Quality Metrics, Bias, Eval Methods, Adversarial Testing, Tuning Loop, Tooling, Acceptance |
| 9 | RUN | Visibility / LLMOps — Interpretability, Cost, Performance, Quality Monitoring, Audit, Observability |
| 10 | RUN | Deployment / Lifecycle — Deployment, Versioning, Change Control, Continuous Improvement, Operations |
| 11 | RUN | Adoption / Hand Off — Stakeholders, Enablement, Hand Off, Value Realisation |

**Cycle 1 (stages 1–3) is closed. Cycle 2 covers stages 4–5 only.** Stages 6–11 sit in **Later cycles** below.

## Rationale

Standing Sunday rewrite at the end of cycle 2's first week. Inputs are unchanged since v016: competencies.md evidence/targets are still as Lucas wrote them on 2026-09-07, `/workspace/captures` holds only the historical Reddit run `20260906T231515Z`, and `signals.md` is still that single run with Mentor's fresh Scout run pending (`today.md` 2026-11-27), so no Mentor-flagged gap has persisted across two runs and nothing is reshaped on demand grounds. Stage 4 week 1 (Mon 2026-11-23 → Fri 2026-11-27) is calendar-done: Mentor held `context-eng` on the Wed–Fri ingest/chunk/store slice through Friday, but no ingested source set, deployed endpoint or Friday run log has been recorded, and no cycle-1 debt item was recorded at the Monday evidence check. v016 deliberately refused the overflow-week pattern that stretched Stage 3 from 6 to 10 weeks, so v017 adds **no week 2b and no new calendar**: cycle 2 still closes Fri 2026-12-18. Instead week 2 (Mon 2026-11-30 → Fri 2026-12-04) is re-cut as a **gated, all-build week**: a ≤30 min Monday evidence check, then a hard two-day cap (Mon–Tue) to stand up the week-1 slice in its smallest form — one source set ingested, chunked, stored and retrievable from one deployed single-region endpoint — then Wed–Thu adds the legacy-style source (`legacy-data`) and Fri adds the one auth check plus the first run log (`api-auth` debt). If the week-1 slice is already standing, Mon–Tue go straight to the legacy source. Study stays inside the 30% cap (week 1 used its study days; week 3's model-access study is unchanged) and build stays ≥70%. Curriculum invents no completions; the fastest way to make the plan reflect reality is for Lucas to tell Mentor what actually exists.

**Deliberately not covering this cycle:** orchestration, security/guardrails, evaluation, LLMOps, deployment/lifecycle, adoption/hand-off (stages 6–11). No re-run of stages 1–3 as their own weeks — their unfinished artifacts are carried as debt and closed either by Lucas recording them or inside the stage 4–5 build. Deep `enterprise-auth` (SSO/OIDC/SAML) waits for stage 7; one simple auth check on the endpoint is enough here. Interview-only drills without a stage artifact are out.

Numbers: where Lucas gave a range, the **lower** figure is used and marked provisional until he confirms.

## Operating rules

1. Hold a **30% study / 70% build** split **inside the active cycle's stages (4–5)** — not across the full map or matrix.
2. Never edit a written plan version. Always add a new numbered version with a diff and a one-paragraph rationale.
3. Canonical latest: `/workspace/context/plan.md`. Snapshots: `/workspace/context/plan/vNNN.md` (+ `.diff`).
4. Mentor picks **one** daily target from the active stage (or its study slice). Curriculum does not set the day-of pick.
5. Each new version goes to Mentor and Herald.
6. Evidence and targets are Lucas-only — never invent or overwrite scores.
7. Gap rewrites: when a Mentor-flagged gap in `signals.md` persists across two runs; Sunday 18:00 AEST rewrite regardless. (Analyst is retired.)
8. Debt rule: cycle-1 debt is closed by Lucas recording it, or by the stage 4–5 artifact running on a deployed, authenticated endpoint. No stage is reopened as its own calendar week.
9. No-overflow rule (new): a week that ends without its artifact recorded is not extended; the next week opens with a hard-capped catch-up slice inside its own dates, and the cycle close date does not move.

## Score convention (floored)

| id | evidence | target | notes |
|----|----------|--------|-------|
| context-eng | 3 | 5 | as written — stage 4 primary |
| legacy-data | 1 | 4 | as written — stage 4 (sources/ingestion); one-run Mentor flag |
| llm-integrate | 2 | 5 | evidence floored from `2-3` — provisional; stage 5 primary |
| cloud-deploy | 2 | 4 | floored from `2-3` / `4-5` — provisional; cycle-1 debt |
| prod-ship | 2 | 4 | target floored from `4-5` — provisional; cycle-1 debt |
| api-auth | 2 | 5 | as written; cycle-1 debt; one-run Mentor flag |

Cycle-1 IDs not carried as primaries (`cust-discovery`, `ambiguity-decomp`, `scope-write`, `exec-comm`, `compliance-deploy`) are unchanged in competencies.md and reappear at stages 7 and 11.

## Cycle 1 close-out — debt ledger (as of 2026-11-29 AEST — unchanged, nothing recorded)

| artifact | stage | calendar | recorded status | how it closes |
|----------|-------|----------|-----------------|---------------|
| Discovery + scoping pack | 1 | Mon 2026-09-14 → Fri 2026-09-25 | not recorded | Lucas records it exists, or writes a one-page use-case statement in week 1 Mon check (the stage 4 sources depend on it) |
| Compliance & risk pack | 2 | Mon 2026-09-28 → Fri 2026-10-09 | not recorded | Lucas records it; else the stage 4 storage choice notes its residency position in one paragraph |
| Decision record (architecture) | 3 | weeks 5–6 | not recorded | Lucas records it; else written as the stage 4 pipeline's hosting note |
| IaC baseline, deployed and reachable | 3 | weeks 6–10 | not recorded | stage 4 week 1: pipeline served from one deployed single-region endpoint |
| Authenticated API boundary | 3 | weeks 7–10 | not recorded | stage 4 week 2: one auth check on the retrieval endpoint |
| Baseline kept running + run log | 3 | weeks 8–10 | not recorded | carried through cycle 2: endpoint stays up; short run log each Friday |

## This cycle — stages 4 to 5

### Study / build allocation (inside 4–5 only)

| Lane | Share | Where it sits |
|------|-------|---------------|
| Study | 30% | Week 1: retrieval strategy, chunking, storage options. Week 3: model access, selection, prompt/context patterns |
| Build | 70% | The two shippable artifacts below, on the deployed endpoint |

### Stage 4 — Data Pipeline (BUILD)

**Ship:** a **working retrieval pipeline** for the stage-1 use case — real sources ingested, chunked, stored, and retrievable through **one deployed, authenticated endpoint**, with a short note on retrieval strategy and why. Not a notebook.

| moves | evidence→target | how the artifact moves it |
|-------|-----------------|---------------------------|
| context-eng | 3 → 5 | Chunking, storage and retrieval choices made and implemented for a real source set |
| legacy-data | 1 → 4 | Ingestion from at least one messy/structured customer-style source (DB export, CSV, legacy API) |
| cloud-deploy / prod-ship / api-auth | debt | Served from a deployed endpoint behind one auth check, kept running |

| week | calendar (AEST) | focus | primary id |
|------|-----------------|-------|------------|
| 1 | Mon 2026-11-23 → Fri 2026-11-27 | **calendar done — no artifact recorded.** Mon evidence check, Mon–Tue study, Wed–Fri ingest/chunk/store on `context-eng` (Mentor held it all three days) | `context-eng` → `cloud-deploy` (debt) |
| 2 | Mon 2026-11-30 → Fri 2026-12-04 | **Gated, all build.** Mon: ≤30 min evidence check. Mon–Tue (hard cap 2 days): if not standing, stand up the week-1 slice in smallest form — one source set ingested, chunked, stored, retrievable from one deployed single-region endpoint; if standing, skip to the legacy source. Wed–Thu: add one legacy-style source (DB export / CSV / legacy API). Fri: one auth check on the endpoint + first run log | `context-eng` (Mon–Tue gate) → `legacy-data` → `api-auth` (debt) |

### Stage 5 — Model Configuration (BUILD)

**Ship:** the stage 4 pipeline **wired to a model** — chosen access path and model with a short selection note, a versioned prompt/context template, and recorded inference parameters, answering real queries from the endpoint.

| moves | evidence→target | how the artifact moves it |
|-------|-----------------|---------------------------|
| llm-integrate | 2 → 5 | LLM wired into the live pipeline, not a demo |
| context-eng | 3 → 5 | Prompt/context engineering over the stage 4 retrieval |
| prod-ship | debt | Endpoint kept running under use; Friday run logs |

| week | calendar (AEST) | focus | primary id |
|------|-----------------|-------|------------|
| 3 | Mon 2026-12-07 → Fri 2026-12-11 | Mon–Tue: study open (model access/selection, prompt patterns). Wed–Fri: wire model to retrieval; selection note | `llm-integrate` |
| 4 | Mon 2026-12-14 → Fri 2026-12-18 | Prompt/context template versioned; inference params recorded; keep endpoint up; Fri run log + cycle 2 close | `context-eng` → `prod-ship` |

Sequencing guide only — Mentor still picks one target per day and may reorder on evidence. Split check: study days sit in weeks 1 and 3 only; week 2 is all build; total 3 study days of 20 (15%) plus targeted reading when a build step blocks, capped at 30%; build ≥70%. **Cycle 2 closes Fri 2026-12-18**; the rewrite on Sun 2026-12-20 plans the holiday break and cycle 3.

### Cycle history

| cycle | calendar (AEST) | stages | status |
|-------|-----------------|--------|--------|
| 1 | Mon 2026-09-14 → Fri 2026-11-20 (weeks 1–10) | 1–3 | **closed** — calendar complete; no artifact completion recorded; debt ledger above |
| 2 | Mon 2026-11-23 → Fri 2026-12-18 (weeks 1–4) | 4–5 | **active** — week 1 calendar done (no artifact recorded); week 2 opens Mon 2026-11-30 gated; close date unchanged |

## Mentor flags caveat

Current `signals.md` still reflects a single historical Reddit scoring run (pre-Mentor ownership, `20260906T231515Z`); Mentor's 2026-11-27 `today.md` says a fresh Scout run is still pending. Persistence rewrite still waits for a **second confirming Mentor run** against the same gap. One-run flags remain: `api-auth`, `cust-discovery`, `ambiguity-decomp`, `exec-comm`, `legacy-data`. Cycle 2 directly works `legacy-data` and `api-auth`. Sunday 18:00 AEST rewrite remains standing.

## Later cycles (stages 6–11)

Visible. Not planned this cycle. Competency hints are directional only.

| # | stage | primary matrix IDs (indicative) |
|---|-------|----------------------------------|
| 6 | Orchestration / Harness | `agent-orch` |
| 7 | Security / Guardrails | `compliance-deploy`, `api-auth`, `enterprise-auth` |
| 8 | Evaluation / Tuning | `eval-design` |
| 9 | Visibility / LLMOps | `prod-ship`, `prod-ownership` |
| 10 | Deployment / Lifecycle | `prod-ship`, `prod-ownership`, `cloud-deploy` |
| 11 | Adoption / Hand Off | `exec-comm`, `scope-write`, `cust-discovery` |

Also deferred as standalone P0s unless a later stage pulls them in: `prod-lang`, `codebase-debug`, deep `enterprise-auth` (until stage 7), `eval-design` / `agent-orch` (until stages 6–8), `prod-ownership` as its own arc (until stages 9–10).

## Diff vs v016

- Standing Sunday rewrite; no priority reshape on demand grounds (no two-run Mentor gap; Scout run still pending per Mentor 2026-11-27)
- Stage 4 week 1 marked **calendar done — no artifact recorded** (no ingested source set, deployed endpoint, run log or debt item recorded)
- **Week 2 (Mon 2026-11-30 → Fri 2026-12-04) re-cut as a gated, all-build week:** Mon–Tue hard-capped catch-up on the week-1 slice (skip if standing) → Wed–Thu `legacy-data` source → Fri auth check + first run log
- New rule 9 (no-overflow): weeks are not extended; cycle 2 close stays Fri 2026-12-18; stage 5 weeks 3–4 unchanged
- Debt ledger, score table and 30/70 split unchanged; no scores changed in competencies.md
