# Auriga Observatory — Human Validation Checklist

> **Version:** 1.0.0
> **Status:** AWAITING HUMAN APPROVAL — Do not finalize Observatory until this checklist is signed off.
> **Instructions:** Review each item. Mark ✅ APPROVED, ❌ REJECTED (with note), or ⚠️ NEEDS REVISION (with detail). Sign off at the bottom.

---

## Part A — Architecture & Scope Review

### A1. Observatory Scope & Principles

| # | Item | Status | Notes |
|---|------|--------|-------|
| A1.1 | The 8 design principles in `OBSERVABILITY_ARCHITECTURE.md §2` (append-only, offline-first, schema-first, etc.) accurately reflect how Auriga should operate | ☐ | |
| A1.2 | The 10 Observatory components defined in §3 cover all systems Auriga will need | ☐ | |
| A1.3 | The three-step agent self-validation framework (Validate → Self-Correct → Escalate) is appropriate for Auriga's agents | ☐ | |
| A1.4 | The escalation SLA windows (CRITICAL: 1h, HIGH: 4h, MEDIUM: 24h, LOW: 72h) are achievable given team size and on-call coverage | ☐ | |
| A1.5 | The "minimal trust assumption" on agent self-validation is the right policy (agents are advisory, not authoritative) | ☐ | |

### A2. Android Edge Architecture

| # | Item | Status | Notes |
|---|------|--------|-------|
| A2.1 | The Android log file location (`/data/auriga/logs/`) is accessible given the target device and Android permissions | ☐ | |
| A2.2 | The 500 MB local storage cap is appropriate for the target device's storage capacity | ☐ | |
| A2.3 | The 30-day local retention before compression is appropriate | ☐ | |
| A2.4 | The delta sync protocol (upload only new entries by `log_entry_id`) is implementable in the Android app | ☐ | |
| A2.5 | The 48-hour clock skew tolerance is appropriate (entries with timestamps > 48h old are flagged but still ingested) | ☐ | |
| A2.6 | The battery-aware mode thresholds (20% / 50% battery triggers) are appropriate | ☐ | |

---

## Part B — Log Schema Review

### B1. Schema Fields

| # | Item | Status | Notes |
|---|------|--------|-------|
| B1.1 | The 10 required fields (`schema_version`, `log_entry_id`, `entry_type`, `timestamp`, `module_name`, `module_version`, `phase_id`, `run_id`, `frame_id`) are the correct mandatory set | ☐ | |
| B1.2 | The `frame_id` format (`<run_id>:<sequence_number>`) is consistent with how Auriga identifies frames internally | ☐ | |
| B1.3 | The `confidence` schema (`primary_score`, `method`, `threshold`, `below_threshold`, `per_class`) captures all confidence information Auriga agents produce | ☐ | |
| B1.4 | The `IOSummary` schema captures sufficient information about inputs and outputs without storing raw data | ☐ | |
| B1.5 | The 14 `entry_type` values cover all events the Observatory needs to log | ☐ | |
| B1.6 | The `metadata` freeform field is appropriately constrained (avoid putting structured data there) | ☐ | |

### B2. Schema Constraints

| # | Item | Status | Notes |
|---|------|--------|-------|
| B2.1 | The 64 KB max entry size limit for Android is appropriate | ☐ | |
| B2.2 | The 512-char `sample_preview` limit (256 on Android) is sufficient | ☐ | |
| B2.3 | The schema versioning policy (patch/minor/major with migration windows) is workable | ☐ | |
| B2.4 | The 90-day support window for old major schema versions before rejection is appropriate | ☐ | |

---

## Part C — Error Classification Review

### C1. Severity Levels

| # | Item | Status | Notes |
|---|------|--------|-------|
| C1.1 | The 5 severity levels (CRITICAL, HIGH, MEDIUM, LOW, INFO) are the right granularity | ☐ | |
| C1.2 | The CRITICAL definition ("imminent risk of harm/data loss/system corruption") correctly captures what Auriga considers most severe | ☐ | |
| C1.3 | The aggregation-triggered escalation rules (5 LOW in 1 min → MEDIUM; 3 MEDIUM in 5 min → HIGH) are appropriate | ☐ | |
| C1.4 | The list of error codes in §3 covers the most likely Auriga failure modes | ☐ | |
| C1.5 | The error codes that bypass self-correction and go straight to human (NaN output, corrupted weights, all SV-* codes, etc.) are the correct set | ☐ | |

### C2. Safety Violations

| # | Item | Status | Notes |
|---|------|--------|-------|
| C2.1 | The `SV-*` error codes (SV-0001 through SV-0005) cover Auriga's actual safety-critical scenarios | ☐ | |
| C2.2 | Dual sign-off for all safety violations is an appropriate requirement | ☐ | |
| C2.3 | The mandatory root cause and retrospective requirements for safety incidents are achievable | ☐ | |

---

## Part D — Validation Framework Review

### D1. Automated Validation

| # | Item | Status | Notes |
|---|------|--------|-------|
| D1.1 | The 9 `validation_status` values (NOT_VALIDATED, SELF_VALIDATED, SELF_FAILED, etc.) correctly model the states a frame output can be in | ☐ | |
| D1.2 | A maximum of 3 self-correction attempts per frame is appropriate (not too few to be useful, not so many as to waste resources) | ☐ | |
| D1.3 | The weighted scoring system in `VALIDATION_REPORT_TEMPLATE.md §7` (with customisable weights per module) is implementable | ☐ | |
| D1.4 | The Validation Engine cross-checking 10% of `SELF_VALIDATED` entries via a second checker (blind spot mitigation) is acceptable overhead | ☐ | |

### D2. Human Validation

| # | Item | Status | Notes |
|---|------|--------|-------|
| D2.1 | The reviewer onboarding requirements in `HUMAN_VALIDATION_TEMPLATE.md §4` (quiz, calibration review, shadow sessions) are appropriate | ☐ | |
| D2.2 | The reviewer fatigue management rules (daily CRITICAL cap of 5, consecutive review limit of 3) are appropriate | ☐ | |
| D2.3 | The Human Validation Report template captures all information a reviewer needs to record | ☐ | |
| D2.4 | The APPROVE / REJECT / DEFER / ESCALATE_FURTHER decision options are the right set | ☐ | |

---

## Part E — Phase Gate Review

### E1. Phase Lifecycle

| # | Item | Status | Notes |
|---|------|--------|-------|
| E1.1 | The 7 phase states (NOT_STARTED, IN_PROGRESS, GATE_PENDING, PASSED, BLOCKED, OVERRIDE_PASSED, ROLLED_BACK) cover all meaningful states | ☐ | |
| E1.2 | The standard exit criteria applied to every phase (8 criteria in `PHASE_STATUS_TRACKING.md §4.3`) are appropriate as universal requirements | ☐ | |
| E1.3 | The override protocol (written justification + admin sign-off + safety officer co-sign if SV-* exists) is appropriate | ☐ | |
| E1.4 | The prohibition on override when SV-* errors are unresolved is correct policy | ☐ | |
| E1.5 | The rollback protocol is complete and safe to execute | ☐ | |

---

## Part F — Regression Testing Review

### F1. Testing Protocol

| # | Item | Status | Notes |
|---|------|--------|-------|
| F1.1 | The trigger list in `REGRESSION_TESTING_PROTOCOL.md §2` covers all meaningful change events | ☐ | |
| F1.2 | The golden dataset composition requirements (≥200 frames, ≥40% real, ≥15% edge case, ≥5% safety-critical) are achievable and appropriate | ☐ | |
| F1.3 | The regression thresholds (accuracy ≤ -2%, latency ≤ +10%, zero new CRITICAL errors) are appropriate | ☐ | |
| F1.4 | The 3× p95-baseline frame timeout is appropriate | ☐ | |
| F1.5 | The Android-specific relaxed thresholds (+25% latency vs. +10% server) are appropriate | ☐ | |

### F2. Synthetic vs. Real

| # | Item | Status | Notes |
|---|------|--------|-------|
| F2.1 | The 10% synthetic-real gap tolerance is appropriate (non-blocking but creates research debt) | ☐ | |
| F2.2 | Zero tolerance for synthetic-real gap on safety-critical miss rate is correct | ☐ | |
| F2.3 | The widening-gap trend detection (3+ consecutive runs worsening → HIGH alert) is appropriate | ☐ | |

---

## Part G — Performance Monitoring Review

### G1. Metrics

| # | Item | Status | Notes |
|---|------|--------|-------|
| G1.1 | The latency metrics catalogue (processing_time_ms, queue_wait_ms, end_to_end_pipeline_ms, p50/p95/p99) covers Auriga's performance needs | ☐ | |
| G1.2 | The accuracy-adjacent metrics (mean_confidence, low_confidence_rate, self_correction_rate, escalation_rate) are meaningful indicators | ☐ | |
| G1.3 | The Android-specific metrics (battery_drain_pct_per_100_frames, cpu_thermal_throttle_events, offline_duration_hours) cover the edge device risks | ☐ | |
| G1.4 | The sampling strategy (every 10th frame on Android edge in normal mode) provides sufficient statistical coverage | ☐ | |

### G2. Alerts

| # | Item | Status | Notes |
|---|------|--------|-------|
| G2.1 | The latency alert thresholds (2× baseline → MEDIUM, 5× baseline → HIGH) are appropriate | ☐ | |
| G2.2 | The memory alert thresholds (2× → MEDIUM, 4× → HIGH, OOM → CRITICAL) are appropriate | ☐ | |
| G2.3 | The Android thermal cool-down protocol (pause inference for 30s after threshold exceeded) is safe | ☐ | |

---

## Part H — Experiment & Research Debt Review

### H1. Experiment Tracking

| # | Item | Status | Notes |
|---|------|--------|-------|
| H1.1 | The definition of "what counts as an experiment" in `EXPERIMENT_TRACKING_GUIDE.md §2` is clear and covers Auriga's research activities | ☐ | |
| H1.2 | The experiment lifecycle states (DRAFT → APPROVED → RUNNING → ANALYSIS → CONCLUDED → ARCHIVED) are complete | ☐ | |
| H1.3 | The requirement that every model/threshold change must reference an `experiment_id` is enforceable | ☐ | |
| H1.4 | The "never delete an experiment record" policy is appropriate | ☐ | |

### H2. Research Debt

| # | Item | Status | Notes |
|---|------|--------|-------|
| H2.1 | The 7 research debt types (UNVALIDATED_ASSUMPTION, DEFERRED_ABLATION, KNOWN_LIMITATION, REGRESSION_FAILURE, SYNTHETIC_REAL_DIVERGENCE, SAFETY_CONCERN, OTHER) cover Auriga's categories | ☐ | |
| H2.2 | The prohibition on waiving SAFETY_CONCERN research debt is correct | ☐ | |
| H2.3 | The requirement for research debt review before every phase gate is achievable without being a bottleneck | ☐ | |
| H2.4 | The automatic escalation of unowned research debt items is correct | ☐ | |

---

## Part I — Failure Analysis Review

### I1. Post-Mortem & CAPA

| # | Item | Status | Notes |
|---|------|--------|-------|
| I1.1 | The failure analysis trigger table (when each analysis type is required) is appropriate | ☐ | |
| I1.2 | The root cause categories in §4.2 cover the types of failures Auriga is likely to encounter | ☐ | |
| I1.3 | The "non-root-causes" list (things that are symptoms, not root causes) is accurate and helpful | ☐ | |
| I1.4 | The 5 Whys template is the right methodology for Auriga's context | ☐ | |
| I1.5 | The CAPA verification requirements are rigorous without being impractical | ☐ | |
| I1.6 | The blameless retrospective culture statement is appropriate for the team | ☐ | |

---

## Part J — Blind Spot Mitigation Review

The following blind spots were identified in `OBSERVABILITY_ARCHITECTURE.md §11`. Confirm that the proposed mitigations are adequate or propose alternatives.

| # | Blind Spot | Proposed Mitigation | Mitigation Adequate? | Notes |
|---|------------|--------------------|--------------------|-------|
| J1 | Agent self-validation gaming | Cross-validate 10% of SELF_VALIDATED entries via second checker | ☐ Yes / ☐ No | |
| J2 | Clock skew on Android | Log both `device_timestamp` and `sync_ingested_at`; flag drift > 5 min | ☐ Yes / ☐ No | |
| J3 | Log store bottleneck under high load | Queue-backed ingestion; agents write to local buffer first | ☐ Yes / ☐ No | |
| J4 | Silent agent failure (no log emitted) | Watchdog emits `AGENT_HEARTBEAT_MISSING` if no heartbeat in expected interval | ☐ Yes / ☐ No | |
| J5 | Schema version drift on Android | Schema registry + backward-compatible versioning; Sync Gateway translates on ingest | ☐ Yes / ☐ No | |
| J6 | Research debt invisibility | Phase gate requires research debt review | ☐ Yes / ☐ No | |
| J7 | Cascade blocking from one CRITICAL | Configurable `block_on_escalation`; circuit breaker with fallback mode | ☐ Yes / ☐ No | |
| J8 | Human reviewer fatigue | Automated resolution for LOW/MEDIUM; only HIGH+ reach human queue | ☐ Yes / ☐ No | |
| J9 | Synthetic data over-reliance | Mandatory synthetic-vs-real comparison in every regression run | ☐ Yes / ☐ No | |
| J10 | No audit trail for config changes | All config changes logged as `CONFIG_CHANGE` entries | ☐ Yes / ☐ No | |

### Additional Blind Spots Identified by Reviewer

| # | Blind Spot | Proposed Mitigation |
|---|------------|-------------------|
| J11 | | |
| J12 | | |

---

## Part K — Additional Clarification Items

The following items were designed based on assumed answers to clarification questions. Please confirm or correct each assumption.

| # | Assumption Made | Correct? | If Wrong, Correct Value |
|---|-----------------|----------|------------------------|
| K1 | "Frame" = one discrete inference unit (e.g. a video or sensor frame) | ☐ Yes / ☐ No | |
| K2 | Android edge devices produce logs offline and sync when connectivity is available | ☐ Yes / ☐ No | |
| K3 | Safety-critical real-world consequences exist in Auriga | ☐ Yes / ☐ No | |
| K4 | Multiple AI agent modules run sequentially or in a DAG | ☐ Yes / ☐ No | |
| K5 | This is a greenfield observability stack (no existing tooling constraints) | ☐ Yes / ☐ No | |
| K6 | Self-correction is capped at 3 attempts per frame | ☐ Yes / ☐ No | |
| K7 | Phase gates are development/deployment stages (not runtime execution stages) | ☐ Yes / ☐ No | |
| K8 | Confidence estimates are scalar [0,1] probability values | ☐ Yes / ☐ No | |
| K9 | Human validators are engineers or domain experts (not crowdworkers) | ☐ Yes / ☐ No | |
| K10 | Research debt items should block phase gates when unresolved | ☐ Yes / ☐ No | |

---

## Part L — Completeness Check

| # | Item | Status |
|---|------|--------|
| L1 | All 10 required documents are present in `docs/observatory/` | ☐ |
| L2 | All documents cross-reference each other correctly | ☐ |
| L3 | All error codes follow the `XX-NNNN` format | ☐ |
| L4 | All templates include `AWAITING HUMAN VALIDATION CHECKLIST APPROVAL` in their status | ☐ |
| L5 | No document contradicts another document | ☐ |
| L6 | The blind spots section in `OBSERVABILITY_ARCHITECTURE.md §11` is complete | ☐ |
| L7 | All documents account for both server and Android edge environments | ☐ |

---

## Sign-Off

**To finalize the Observatory, sign below. Do not sign until all items are either ✅ APPROVED or ❌ REJECTED with a tracked revision plan.**

```
Primary Sign-Off
────────────────
Name:               ________________________________
Role:               ________________________________
Date:               ________________________________
Signature:          ________________________________

Items rejected or marked for revision:
  □ None — all items approved
  □ See revision notes below:

  [Item #] — [revision required]
  [Item #] — [revision required]

Conditions for finalization:
  □ No conditions — approve as-is
  □ Approve after addressing: [list items]

Safety Officer Co-Sign (if any safety-related items were modified)
──────────────────────────────────────────────────────────────────
Name:               ________________________________
Role:               safety_officer
Date:               ________________________________
Signature:          ________________________________
```

---

*Once this checklist is signed off, all 10 Observatory documents will have their status updated from `Draft — Pending Human Validation Checklist Approval` to `Active — v1.0.0`, and the Observatory will be considered finalized.*
