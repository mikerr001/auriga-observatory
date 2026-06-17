# Auriga Observatory

A comprehensive reliability and observability repository for Project Auriga — an AI inference pipeline with Android edge deployment. The Observatory ensures transparency, traceability, validation, and debugging across the entire Auriga ecosystem.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `docs/observatory/` — All 10 Observatory documents + Human Validation Checklist (11 files total)
- `lib/api-spec/openapi.yaml` — API contract source of truth
- `artifacts/api-server/src/routes/` — Express route handlers

## Observatory Documents

| File | Purpose |
|------|---------|
| `OBSERVABILITY_ARCHITECTURE.md` | System-wide architecture, component map, data flows, blind spots |
| `LOG_SCHEMA.md` | Canonical JSON log schema v1.0.0, all field definitions, worked examples |
| `VALIDATION_REPORT_TEMPLATE.md` | 4 report templates: automated, human, phase gate, regression |
| `REGRESSION_TESTING_PROTOCOL.md` | Triggers, golden dataset management, synthetic-vs-real, thresholds |
| `PERFORMANCE_MONITORING_GUIDE.md` | Metrics catalogue, baselines, Android edge budgets, benchmarking |
| `ERROR_CLASSIFICATION_SYSTEM.md` | 5 severity levels, 9 categories, 50+ error codes, escalation matrix |
| `PHASE_STATUS_TRACKING.md` | Phase lifecycle, exit criteria framework, gate procedure, rollback |
| `EXPERIMENT_TRACKING_GUIDE.md` | Research debt tracking, hypothesis template, outcome classification |
| `HUMAN_VALIDATION_TEMPLATE.md` | Reviewer workflow, SLA policy, safety incident dual sign-off |
| `FAILURE_ANALYSIS_GUIDE.md` | 5 Whys, post-mortem report, CAPA tracking, failure pattern registry |
| `HUMAN_VALIDATION_CHECKLIST.md` | 97-item sign-off checklist — **APPROVED 2026-06-16** |

## Architecture decisions

- **Append-only logs** — all log entries are immutable; corrections create new entries referencing the original.
- **Offline-first design** — every component produces valid, complete logs without network access; Android sync is eventual.
- **Schema-first logging** — all log entries conform to the canonical JSON schema in `LOG_SCHEMA.md`; no free-form logging.
- **Three-step agent self-validation** — agents Validate → Self-Correct (≤3 attempts) → Escalate; human reviewers are the final authority.
- **Severity-aware routing** — CRITICAL/HIGH reach humans; MEDIUM may self-correct; LOW is automated.
- **Phase gates** — formal exit criteria must be met before any phase progresses; research debt review is mandatory at every gate.

## Product

The Observatory provides: phase-by-phase validation, AI agent self-validation with escalation, human review workflows, regression testing with synthetic-vs-real comparison, research debt tracking, performance benchmarking (including Android edge), safety incident reporting, and structured failure analysis with post-mortems.

## User preferences

- Ask exhaustive clarification questions before implementation until ambiguity < 5%.
- Do not finalize any artifact until a human validation checklist has been signed off.

## Gotchas

- Schema version changes require updating the Android Sync Gateway's translation layer before deploying to edge devices.
- Safety incidents (`SV-*` codes) require dual sign-off and cannot be closed without a root cause entry.
- Research debt items of type `SAFETY_CONCERN` can never be waived — they must be resolved.
- Always run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI spec change before using generated types.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- Observatory documents are in `docs/observatory/` — all finalized at v1.0.0 on 2026-06-16
