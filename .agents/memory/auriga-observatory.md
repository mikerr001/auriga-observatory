---
name: Auriga Observatory
description: Design decisions and conventions for the Auriga Observatory reliability repository in docs/observatory/.
---

# Auriga Observatory — Durable Design Decisions

**Why:** The Observatory was built with many non-obvious conventions that must stay consistent across any future additions or revisions.

## Status
All 10 documents + Human Validation Checklist finalized at v1.0.0 on 2026-06-16. Location: `docs/observatory/`.

## Key Conventions

- **Log schema ID:** `auriga.log.v1` — defined in `LOG_SCHEMA.md`. Any schema change requires a version bump and Sync Gateway migration layer update.
- **Error code format:** `XX-NNNN` (e.g. `ME-0001`, `SV-0003`). New codes require phase_admin + safety_officer approval before use.
- **Self-correction cap:** 3 attempts per frame, configurable per module. Codes that bypass self-correction entirely are listed in `ERROR_CLASSIFICATION_SYSTEM.md §8`.
- **Safety violations (SV-*):** Always require dual sign-off, always block pipeline, can never be waived as research debt.
- **Android edge:** Logs go to `/data/auriga/logs/` as .ndjson; max 64 KB per entry; sync via delta protocol on connectivity.
- **Phase gates:** 8 standard exit criteria always apply (see `PHASE_STATUS_TRACKING.md §4.3`); research debt review is mandatory.
- **Append-only:** Log entries are never edited. Corrections create new entries with `corrects_entry_id` pointing to the original.
- **Human validation checklist:** Any new major Observatory document must go through a sign-off checklist before being marked Active.

**How to apply:** Before adding any new error code, log entry type, exit criterion, or Observatory component, check the relevant document's conventions above to stay consistent with the established schema and approval process.
