# Auriga Observatory — Phase Status Tracking

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Phase Lifecycle States](#2-phase-lifecycle-states)
3. [Phase Definition Schema](#3-phase-definition-schema)
4. [Exit Criteria Framework](#4-exit-criteria-framework)
5. [Phase Status Record Format](#5-phase-status-record-format)
6. [Phase Gate Evaluation Procedure](#6-phase-gate-evaluation-procedure)
7. [Rollback Protocol](#7-rollback-protocol)
8. [Phase Registry (Template)](#8-phase-registry-template)
9. [Phase Status Dashboard Format](#9-phase-status-dashboard-format)

---

## 1. Purpose

Phase Status Tracking gives the Auriga team a real-time, auditable view of where the project stands across all development and deployment phases. It:

- Defines what "done" means for each phase via explicit, measurable exit criteria.
- Prevents premature phase progression by enforcing gate checks.
- Provides a rollback path when a phase is found to have progressed incorrectly.
- Links phase status to all relevant validation reports, escalations, and research debt items.

---

## 2. Phase Lifecycle States

```
NOT_STARTED
     │
     ▼
IN_PROGRESS ──────────────────────────────────────┐
     │                                            │
     ▼                                            │
GATE_PENDING (evaluation triggered)               │
     │                                            │
     ├─► PASSED ──────────────────────────────────┤
     │       │                                    │
     │       ▼                                    │
     │   [next phase unlocked]                    │
     │                                            │
     └─► BLOCKED ──────► (issues resolved) ──────►┘
              │
              ▼ (admin override with justification)
          OVERRIDE_PASSED
              │
              ▼
          [next phase unlocked with override flag]
```

| State | Description |
|-------|-------------|
| `NOT_STARTED` | Phase has not yet begun. Exit criteria defined but not being evaluated. |
| `IN_PROGRESS` | Agents are actively working in this phase. Gate not yet triggered. |
| `GATE_PENDING` | Gate evaluation triggered; awaiting completion of checks. |
| `PASSED` | All exit criteria met. Next phase may begin. |
| `BLOCKED` | One or more exit criteria unmet. Next phase locked. |
| `OVERRIDE_PASSED` | `phase_admin` manually overrode a BLOCKED gate with justification. Flagged in all downstream records. |
| `ROLLED_BACK` | Phase was marked PASSED but subsequently found invalid; reverted. |

---

## 3. Phase Definition Schema

Every phase must be registered in the Observatory before work begins.

```json
{
  "phase_id": "phase_2_inference",
  "phase_name": "Phase 2 — Core Inference Pipeline",
  "description": "Runs all core inference modules on real and synthetic data. Validates outputs, baselines performance, and establishes confidence thresholds.",
  "phase_number": 2,
  "depends_on": ["phase_1_data_ingestion"],
  "modules_in_scope": [
    "depth_estimator",
    "object_detector",
    "scene_classifier"
  ],
  "environments": ["server", "android_edge"],
  "planned_start": "2025-09-01",
  "planned_end": "2025-09-30",
  "actual_start": "2025-09-03",
  "actual_end": null,
  "state": "IN_PROGRESS",
  "exit_criteria": [...],
  "phase_owner": "<user_id>",
  "safety_officer": "<user_id>",
  "research_debt_review_required": true
}
```

---

## 4. Exit Criteria Framework

Exit criteria are the measurable conditions that must all be satisfied for a phase gate to PASS. Each criterion is one of three types:

| Type | Description | Evaluation |
|------|-------------|------------|
| `BOOLEAN` | A condition that is either met or not | Pass if `true` |
| `THRESHOLD` | A metric must be within a numeric bound | Pass if `actual` satisfies `operator` `target` |
| `HUMAN_SIGN_OFF` | A named human must explicitly sign off | Pass if sign-off record exists with correct `user_id` and `role` |

### 4.1 Exit Criterion Schema

```json
{
  "criterion_id": "ec_phase2_001",
  "name": "All agents self-validated or human-approved",
  "type": "THRESHOLD",
  "metric": "pct_frames_validated",
  "operator": ">=",
  "target": 100.0,
  "unit": "%",
  "blocking": true,
  "description": "Every frame processed in this phase must have validation_status of SELF_VALIDATED, SELF_CORRECTED, or HUMAN_APPROVED.",
  "waiver_allowed": false
}
```

```json
{
  "criterion_id": "ec_phase2_002",
  "name": "Zero unresolved CRITICAL escalations",
  "type": "THRESHOLD",
  "metric": "unresolved_critical_escalations",
  "operator": "==",
  "target": 0,
  "unit": "count",
  "blocking": true,
  "waiver_allowed": false
}
```

```json
{
  "criterion_id": "ec_phase2_003",
  "name": "Regression suite passed",
  "type": "BOOLEAN",
  "metric": "regression_suite_passed",
  "blocking": true,
  "waiver_allowed": false
}
```

```json
{
  "criterion_id": "ec_phase2_004",
  "name": "Research debt reviewed by phase owner",
  "type": "HUMAN_SIGN_OFF",
  "required_role": "phase_admin",
  "required_user_id": null,
  "blocking": true,
  "waiver_allowed": false
}
```

```json
{
  "criterion_id": "ec_phase2_005",
  "name": "Synthetic-real gap within tolerance",
  "type": "THRESHOLD",
  "metric": "max_synthetic_real_gap",
  "operator": "<=",
  "target": 0.10,
  "unit": "ratio",
  "blocking": false,
  "description": "Non-blocking: gap > 10% creates a research debt item but does not block gate.",
  "waiver_allowed": true
}
```

### 4.2 Blocking vs. Non-blocking Criteria

| `blocking` | Effect on gate |
|---|---|
| `true` | Gate is BLOCKED until criterion is met. No waiver possible unless `waiver_allowed = true`. |
| `false` | Gate may PASS with this criterion unmet, but a research debt item is automatically created. |

### 4.3 Standard Exit Criteria (Applied to All Phases)

The following criteria are always applied regardless of phase-specific configuration:

| # | Criterion | Type | Blocking |
|---|-----------|------|---------|
| 1 | Zero unresolved CRITICAL escalations | THRESHOLD | YES |
| 2 | All HIGH escalations resolved or HUMAN_APPROVED | THRESHOLD | YES |
| 3 | Phase regression suite passed | BOOLEAN | YES |
| 4 | Research debt reviewed by phase owner | HUMAN_SIGN_OFF | YES |
| 5 | Safety officer sign-off (if any SV-* errors occurred) | HUMAN_SIGN_OFF | YES |
| 6 | All `NOT_VALIDATED` entries addressed | THRESHOLD | YES |
| 7 | Performance within 2× baseline for all modules | THRESHOLD | YES |
| 8 | Synthetic-real gap ≤ 10% for all modules | THRESHOLD | NO (creates debt) |

---

## 5. Phase Status Record Format

The Phase Gate Controller emits a `PHASE_GATE_EVALUATION` log entry when a gate is evaluated.

```json
{
  "entry_type": "PHASE_GATE_EVALUATION",
  "phase_id": "phase_2_inference",
  "evaluated_at": "2025-09-30T09:00:00Z",
  "evaluated_by": "phase_gate_controller_v1.0.0",
  "trigger": "MANUAL",
  "triggered_by": "<user_id>",
  "state_before": "IN_PROGRESS",
  "state_after": "BLOCKED",
  "criteria_results": [
    {
      "criterion_id": "ec_phase2_001",
      "name": "All agents self-validated or human-approved",
      "result": "PASS",
      "actual_value": 100.0,
      "target_value": 100.0
    },
    {
      "criterion_id": "ec_phase2_002",
      "name": "Zero unresolved CRITICAL escalations",
      "result": "FAIL",
      "actual_value": 1,
      "target_value": 0,
      "blocking": true,
      "blocking_escalation_id": "<uuid>"
    }
  ],
  "blocking_criteria": ["ec_phase2_002"],
  "non_blocking_failures": [],
  "research_debt_created": [],
  "next_evaluation_allowed_after": "2025-09-30T13:00:00Z",
  "override_eligible": false
}
```

---

## 6. Phase Gate Evaluation Procedure

### 6.1 Triggering Evaluation

Gate evaluation is triggered:
- **Manually** by `phase_admin` via the Observatory interface.
- **Automatically** when all agents in scope report their final status for the phase.
- **Scheduled** at phase `planned_end` date.

Re-evaluation is allowed after:
- Any blocking criterion becomes satisfied.
- A minimum cooling-off period of 4 hours (to prevent rapid-fire re-evaluations).

### 6.2 Evaluation Steps

```
Step 1: Confirm all agents have completed work for this phase
         (no frames in PROCESSING state)

Step 2: Collect all log entries for the phase from Central Log Store

Step 3: Compute each exit criterion:
  - THRESHOLD: query aggregate metrics from log entries
  - BOOLEAN: check specific report/record existence
  - HUMAN_SIGN_OFF: verify sign-off record presence and authorisation

Step 4: Evaluate blocking criteria
  - Any blocking criterion FAIL → gate = BLOCKED

Step 5: Evaluate non-blocking criteria
  - Any non-blocking FAIL → create research debt item automatically

Step 6: If gate = PASSED:
  - Emit PHASE_GATE_EVALUATION log entry (state_after = PASSED)
  - Unlock next phase (update depends_on in next phase definition)
  - Notify phase owner and team

Step 7: If gate = BLOCKED:
  - Emit PHASE_GATE_EVALUATION log entry (state_after = BLOCKED)
  - List all blocking criterion IDs and their actual vs. target values
  - Create escalation in Human Escalation Queue for each unresolved blocking criterion
  - Lock next phase
```

### 6.3 Override Protocol

An override (OVERRIDE_PASSED) requires:
1. Written justification (minimum 100 words, stored in gate evaluation record).
2. `admin` role sign-off.
3. `safety_officer` co-sign if any SV-* errors exist in the phase.
4. Automatic research debt item created for every bypassed blocking criterion.
5. The override flag propagates to all downstream phase records and regression baselines.

**Override is not permitted if:**
- Any `SV-*` (SAFETY_VIOLATION) error is unresolved.
- The regression suite has never been run for this phase.

---

## 7. Rollback Protocol

A phase may be rolled back from PASSED to ROLLED_BACK if:
- A regression run in a later phase reveals the prior phase's outputs were invalid.
- A human reviewer discovers a systematic error in phase outputs.
- A safety incident is traced to an error in a completed phase.

### 7.1 Rollback Steps

```
Step 1: phase_admin + safety_officer jointly initiate rollback
Step 2: Emit CONFIG_CHANGE log entry documenting rollback decision
Step 3: Set phase state → ROLLED_BACK
Step 4: Lock the subsequent phase (state → BLOCKED)
Step 5: Invalidate all baselines derived from the rolled-back phase
Step 6: Open safety incident if SV-* errors contributed to rollback
Step 7: Create root cause analysis using FAILURE_ANALYSIS_GUIDE.md
Step 8: Re-run gate evaluation after remediation
```

---

## 8. Phase Registry (Template)

Copy and complete this template when registering a new phase:

```
═══════════════════════════════════════════════════════════
AURIGA PHASE REGISTRY ENTRY
═══════════════════════════════════════════════════════════

PHASE IDENTITY
──────────────
Phase ID:               [phase_N_short_name]
Phase Name:             [Human-readable name]
Phase Number:           [N]
Depends On:             [comma-separated phase_ids or "none"]

SCOPE
─────
Modules in Scope:       [comma-separated module_names]
Environments:           [server | android_edge | both]
Description:            [2-3 sentences describing goals of this phase]

OWNERSHIP
─────────
Phase Owner:            [user_id] ([role])
Safety Officer:         [user_id]

TIMELINE
────────
Planned Start:          [YYYY-MM-DD]
Planned End:            [YYYY-MM-DD]
Actual Start:           [YYYY-MM-DD or TBD]
Actual End:             [YYYY-MM-DD or TBD]

EXIT CRITERIA
─────────────
(Standard criteria always apply — list phase-specific additions below)

ID              | Name                            | Type       | Target      | Blocking
────────────────┼─────────────────────────────────┼────────────┼─────────────┼─────────
[phase_N_ec_01] | [name]                          | [type]     | [value]     | YES | NO
[phase_N_ec_02] | [name]                          | [type]     | [value]     | YES | NO

RESEARCH DEBT REVIEW REQUIRED:  YES | NO

CURRENT STATE
─────────────
State:                  NOT_STARTED
Last Gate Evaluated:    N/A
Last Gate Result:       N/A
Blocking Criteria:      N/A

═══════════════════════════════════════════════════════════
```

---

## 9. Phase Status Dashboard Format

The Phase Status Dashboard provides a one-line summary per phase for quick project health assessment.

```
╔══════════════════════════════════════════════════════════════════════════╗
║              AURIGA OBSERVATORY — PHASE STATUS DASHBOARD                ║
║              Generated: 2025-09-30T09:15:00Z                            ║
╠══╦══════════════════════════════════╦══════════════╦═════════════════════╣
║  ║ Phase                            ║ State        ║ Blocking Issues     ║
╠══╬══════════════════════════════════╬══════════════╬═════════════════════╣
║ 1║ Phase 1 — Data Ingestion         ║ ✅ PASSED    ║ —                   ║
║ 2║ Phase 2 — Core Inference         ║ 🔴 BLOCKED   ║ 1 CRITICAL unsolved ║
║ 3║ Phase 3 — Android Integration    ║ 🔒 LOCKED    ║ Waiting on Phase 2  ║
║ 4║ Phase 4 — Validation & Hardening ║ ⬜ NOT_START ║ —                   ║
║ 5║ Phase 5 — Production Deployment  ║ ⬜ NOT_START ║ —                   ║
╚══╩══════════════════════════════════╩══════════════╩═════════════════════╝

Open Escalations:        3 (1 CRITICAL, 2 HIGH)
Open Research Debt:      7 items (2 phase-blocking)
Last Regression Run:     2025-09-29 — FAILED (depth_estimator)
Safety Incidents Open:   0
Days Since Last PASSED:  12

Phase 2 Blocking Details:
  [ec_phase2_002] Zero unresolved CRITICAL escalations — actual: 1, target: 0
    → Escalation ID: <uuid> — depth_estimator ME-0006 (MODEL_WEIGHTS_CORRUPTED)
    → Assigned to: [user_id] — SLA: 2025-09-30T13:00:00Z
```
