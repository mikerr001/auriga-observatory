# Auriga Observatory — Experiment Tracking Guide

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [What Counts as an Experiment](#2-what-counts-as-an-experiment)
3. [Experiment Lifecycle](#3-experiment-lifecycle)
4. [Experiment Record Schema](#4-experiment-record-schema)
5. [Research Debt Tracking](#5-research-debt-tracking)
6. [Hypothesis Template](#6-hypothesis-template)
7. [Experiment Run Procedure](#7-experiment-run-procedure)
8. [Outcome Classification](#8-outcome-classification)
9. [Linking Experiments to Log Entries](#9-linking-experiments-to-log-entries)
10. [Research Debt Review Process](#10-research-debt-review-process)
11. [Experiment Archive Standard](#11-experiment-archive-standard)

---

## 1. Purpose

The Experiment Tracker is the institutional memory of Auriga's research and validation decisions. It ensures that:

- Every change to a model, threshold, or data strategy is backed by a hypothesis with measurable success criteria.
- Abandoned, failed, and inconclusive experiments are preserved (not deleted) so the team never unknowingly repeats them.
- Research debt — known limitations, deferred validations, and unresolved assumptions — is visible, owned, and has a resolution deadline.
- Experiment outcomes are linked to the production log record so causality is traceable.

**Every model or threshold change that affects a production phase must reference an experiment ID.**

---

## 2. What Counts as an Experiment

| Is an Experiment | Is NOT an Experiment |
|-----------------|---------------------|
| Testing a new model architecture | Routine inference on production data |
| Tuning a confidence threshold | Deploying a previously validated model |
| Evaluating a new training dataset | Bug fix with no behaviour change |
| Comparing synthetic vs. real performance | Log schema updates |
| Ablation study removing a module | Dependency version bumps |
| Evaluating a new Android inference engine | Documentation updates |
| Testing a new calibration method | Config changes within validated range |
| Investigating a regression failure cause | Routine regression test runs |

When in doubt: if the outcome is unknown before starting, it is an experiment.

---

## 3. Experiment Lifecycle

```
DRAFT
  │  (hypothesis documented, success criteria defined)
  ▼
APPROVED
  │  (phase_admin approved — resources may be allocated)
  ▼
RUNNING
  │  (data being collected, log entries being created)
  ▼
ANALYSIS
  │  (run complete, results being interpreted)
  ▼
CONCLUDED ──────────────► outcome: CONFIRMED | REFUTED | INCONCLUSIVE | SUPERSEDED
  │
  ▼
ARCHIVED (after 30 days in CONCLUDED state)
```

Additional transitions:
- `DRAFT` → `CANCELLED` (hypothesis abandoned before approval)
- `APPROVED` → `CANCELLED` (approved but resources unavailable or superseded)
- `RUNNING` → `PAUSED` (blocked by external dependency or safety concern)
- `PAUSED` → `RUNNING` (dependency resolved)
- `CONCLUDED` → `REOPENED` (new evidence requires re-evaluation)

---

## 4. Experiment Record Schema

```json
{
  "experiment_id": "<uuid>",
  "experiment_name": "depth_estimator_calibration_platt_v2",
  "description": "Evaluate whether Platt scaling calibration on v2.1 depth estimator reduces below-threshold confidence rate from 4.1% to below 2%.",
  "hypothesis": "Applying Platt scaling post-hoc calibration will improve calibrated probability accuracy without degrading mean depth error.",
  "success_criteria": [
    {
      "metric": "low_confidence_rate",
      "operator": "<=",
      "target": 0.02,
      "primary": true
    },
    {
      "metric": "mean_depth_error_cm",
      "operator": "<=",
      "target_delta": "+5%",
      "description": "Must not regress mean depth error by more than 5%"
    }
  ],
  "failure_criteria": [
    {
      "metric": "low_confidence_rate",
      "operator": ">",
      "target": 0.04,
      "description": "Experiment is definitively a failure if rate exceeds baseline"
    }
  ],
  "phase_id": "phase_2_inference",
  "modules_affected": ["depth_estimator"],
  "environments": ["server", "android_edge"],
  "dataset_id": "<golden_dataset_uuid>",
  "state": "RUNNING",
  "created_by": "<user_id>",
  "created_at": "2025-09-05T10:00:00Z",
  "approved_by": "<user_id>",
  "approved_at": "2025-09-06T09:00:00Z",
  "started_at": "2025-09-07T08:00:00Z",
  "concluded_at": null,
  "outcome": null,
  "outcome_summary": null,
  "linked_run_ids": ["<run_uuid_1>", "<run_uuid_2>"],
  "linked_regression_report_ids": [],
  "research_debt_ids": [],
  "parameters": {
    "calibration_method": "platt_scaling",
    "calibration_dataset_size": 500,
    "model_version": "2.1.4",
    "temperature": null
  },
  "tags": ["calibration", "confidence", "android_edge"],
  "priority": "HIGH",
  "resolution_deadline": "2025-09-20",
  "owner": "<user_id>"
}
```

---

## 5. Research Debt Tracking

Research debt is any known limitation, unvalidated assumption, or deferred investigation that has been consciously accepted and must be resolved before a future phase gate.

### 5.1 Research Debt Record Schema

```json
{
  "debt_id": "<uuid>",
  "debt_type": "UNVALIDATED_ASSUMPTION | DEFERRED_ABLATION | KNOWN_LIMITATION | REGRESSION_FAILURE | SYNTHETIC_REAL_DIVERGENCE | SAFETY_CONCERN | OTHER",
  "title": "Depth estimator not tested on rainy conditions",
  "description": "The golden dataset contains no frames with heavy rain. Depth accuracy under rain is unknown. This is a known gap that must be addressed before Phase 5.",
  "created_by": "<user_id>",
  "created_at": "2025-09-12T14:00:00Z",
  "owner": "<user_id>",
  "phase_id": "phase_2_inference",
  "modules_affected": ["depth_estimator"],
  "blocking_phase_gate": "phase_4_validation",
  "priority": "HIGH | MEDIUM | LOW",
  "resolution_deadline": "2025-10-15",
  "state": "OPEN | IN_PROGRESS | RESOLVED | DEFERRED | WAIVED",
  "resolution_experiment_id": null,
  "resolution_notes": null,
  "linked_log_entry_ids": [],
  "linked_regression_report_id": null,
  "waiver_justification": null,
  "waiver_approved_by": null
}
```

### 5.2 Research Debt Types

| Type | Description | Default Priority | Blocks Gate? |
|------|-------------|-----------------|--------------|
| `UNVALIDATED_ASSUMPTION` | A model or design assumption that has not been empirically verified | HIGH | YES (at next gate) |
| `DEFERRED_ABLATION` | An ablation study that was skipped due to time or resource constraints | MEDIUM | NO (but logged) |
| `KNOWN_LIMITATION` | A documented limitation the team has decided to accept for now | MEDIUM | NO |
| `REGRESSION_FAILURE` | Regression failure that was accepted with sign-off | HIGH | YES (at next gate) |
| `SYNTHETIC_REAL_DIVERGENCE` | Gap between synthetic and real performance exceeding tolerance | HIGH | YES (at next gate) |
| `SAFETY_CONCERN` | A safety-related limitation or gap | CRITICAL | YES (at all gates until resolved) |
| `OTHER` | Anything not covered above | MEDIUM | Configured per item |

### 5.3 Research Debt Lifecycle

```
OPEN → IN_PROGRESS → RESOLVED (experiment confirmed resolution)
     │              → DEFERRED (moved to later phase with new deadline + sign-off)
     └──────────────→ WAIVED   (accepted permanently with dual sign-off; only for LOW priority)

SAFETY_CONCERN debt items cannot be WAIVED.
```

---

## 6. Hypothesis Template

Every experiment in DRAFT state must complete this template before approval:

```
═══════════════════════════════════════════════════════════
EXPERIMENT HYPOTHESIS DOCUMENT
═══════════════════════════════════════════════════════════

EXPERIMENT ID:          [uuid or TBD]
EXPERIMENT NAME:        [short_snake_case_name]
PHASE:                  [phase_id]
OWNER:                  [user_id]
DATE:                   [YYYY-MM-DD]
PRIORITY:               HIGH | MEDIUM | LOW

BACKGROUND
──────────
[1-3 sentences: What is the problem or opportunity this experiment addresses?
Include the specific observation (log entry ID, metric, or report ID) that motivated it.]

HYPOTHESIS
──────────
We believe that [specific change or intervention]
will result in [measurable outcome]
as measured by [metric(s) with units]
because [mechanism or reasoning].

SUCCESS CRITERIA
────────────────
Primary (must all be met to conclude CONFIRMED):
  □ [metric] [operator] [value] [unit]
  □ [metric] [operator] [value] [unit]

Secondary (used for nuanced interpretation):
  □ [metric] [operator] [value] [unit]

FAILURE CRITERIA
────────────────
(Experiment is REFUTED if any of these are triggered before completion)
  □ [metric] [operator] [value] [unit]
  □ Safety incident occurs during experiment run

METHODOLOGY
───────────
1. [Step-by-step description of how the experiment will be run]
2. [Dataset to be used]
3. [Environments: server | android_edge | both]
4. [Comparison: A/B | before-after | ablation | other]
5. [Minimum frames / duration needed for statistical significance]

PARAMETERS TO VARY
──────────────────
  Parameter | Values to Test | Control Value
  ──────────┼────────────────┼──────────────
  [param]   | [values]       | [control]

RISK ASSESSMENT
───────────────
What could go wrong?         [List risks]
What is the fallback?        [What happens if experiment fails or causes issues?]
Safety implications:         [None | Describe]
Phase gate implications:     [Does failure of this experiment block a gate?]

RESEARCH DEBT CLEARED (if any)
──────────────────────────────
This experiment will resolve:
  □ [debt_id] — [debt title]

APPROVAL REQUIRED FROM: [role(s)]

═══════════════════════════════════════════════════════════
```

---

## 7. Experiment Run Procedure

### 7.1 Before Starting (APPROVED → RUNNING)

- [ ] `experiment_id` registered in the Observatory
- [ ] All log entries during the run will include `"experiment_id": "<uuid>"`
- [ ] Baseline metrics recorded (if comparing before-after)
- [ ] Golden dataset version confirmed
- [ ] No active CRITICAL escalations in the affected modules
- [ ] Minimum frames/duration requirement confirmed feasible
- [ ] Safety officer notified if safety implications exist

### 7.2 During the Run

Every agent log entry produced during an experiment run must include the `experiment_id` field. The Experiment Tracker aggregates:

- All `INFERENCE` entries with the matching `experiment_id`
- All `VALIDATION` and `CORRECTION_ATTEMPT` entries
- All errors and escalations
- Performance samples

### 7.3 Pausing an Experiment

An experiment may be PAUSED if:
- A CRITICAL error occurs in any module in scope
- A safety incident is triggered
- External dependency (e.g. device, dataset) becomes unavailable

On PAUSE: emit `EXPERIMENT_EVENT` log entry with `metadata.event = "PAUSED"` and the reason. Resume emits `metadata.event = "RESUMED"`.

### 7.4 Completing the Run (RUNNING → ANALYSIS)

When the minimum frame/duration requirement is satisfied:
1. Emit final `EXPERIMENT_EVENT` log entry with `metadata.event = "RUN_COMPLETE"`.
2. Compute aggregate metrics across all experiment log entries.
3. Compare against success and failure criteria.
4. Move to ANALYSIS state.

---

## 8. Outcome Classification

| Outcome | Definition | Required Evidence |
|---------|------------|------------------|
| `CONFIRMED` | All primary success criteria met; no failure criteria triggered | Metrics report + statistical significance check |
| `REFUTED` | One or more failure criteria triggered, or primary criteria clearly not met | Metrics report showing failure criteria breach |
| `INCONCLUSIVE` | Results are ambiguous — some criteria met, some not; insufficient data | Full metrics + gap analysis; new experiment may be required |
| `SUPERSEDED` | A better experiment made this one irrelevant before conclusion | Reference to superseding experiment ID |

### 8.1 Outcome Record

When an experiment is concluded, append to the experiment record:

```json
{
  "outcome": "CONFIRMED",
  "outcome_summary": "Platt scaling reduced low_confidence_rate from 4.1% to 1.8% (target: ≤2%). Mean depth error increased by 1.2% (within 5% tolerance). Experiment CONFIRMED. Proceeding with calibration deployment.",
  "concluded_at": "2025-09-15T16:00:00Z",
  "concluded_by": "<user_id>",
  "final_metrics": {
    "low_confidence_rate": 0.018,
    "mean_depth_error_delta_pct": 1.2
  },
  "action_taken": "Model v2.1.5 with Platt calibration approved for staging",
  "research_debt_resolved": ["<debt_id_1>"]
}
```

---

## 9. Linking Experiments to Log Entries

All log entries produced during an experiment carry `"experiment_id": "<uuid>"`. This enables:

- Querying "all log entries from experiment X" directly from the Central Log Store.
- Cross-referencing a performance regression in production back to the experiment that introduced the change.
- Auditing which phase gate was passed based on which experiment results.

### Querying by experiment

```
GET /observatory/logs?experiment_id=<uuid>&entry_type=INFERENCE&validation_status=SELF_FAILED
```

Returns all failed inference entries from the experiment, useful for understanding failure modes.

---

## 10. Research Debt Review Process

Research debt is reviewed at two points:

### 10.1 Phase Gate Review (Required)

Before any phase gate evaluation, the phase owner must:
1. Open all `OPEN` research debt items associated with the phase.
2. For each item, determine: RESOLVE now, DEFER to next phase (with new deadline), or WAIVE (LOW only, dual sign-off).
3. Record decision as an `EXPERIMENT_EVENT` log entry.
4. Sign off in the phase gate record.

Research debt with `blocking_phase_gate = <current_phase>` **must** be resolved (or formally deferred with approval) before the gate can be evaluated.

### 10.2 Sprint/Cycle Review (Recommended)

Weekly or per-sprint, the team reviews the research debt backlog:
- Items approaching `resolution_deadline` without progress → escalate priority
- Items in `IN_PROGRESS` with no linked experiment → require experiment creation
- Items `DEFERRED` more than twice → mandatory team discussion before third deferral

### 10.3 Research Debt Dashboard

```
RESEARCH DEBT SUMMARY — 2025-09-30
───────────────────────────────────
Total Open Items:        7
  SAFETY_CONCERN:        0
  HIGH priority:         2  ← 1 blocking Phase 3 gate
  MEDIUM priority:       4
  LOW priority:          1

Overdue Items:           1  (depth estimator rain conditions — deadline 2025-09-20)
Items due this week:     2
Items with no owner:     0  ← must always be 0; unowned debt is auto-escalated

Most Overdue:
  [debt_id] depth_estimator_rain_conditions — 10 days overdue — Owner: [user_id]
```

---

## 11. Experiment Archive Standard

Concluded experiments are archived after 30 days. Archived experiments are:
- Read-only (no further edits)
- Still queryable by `experiment_id`, module, phase, and outcome
- Included in the "prior art" index — any new experiment proposing a similar hypothesis must acknowledge prior experiments

### Archive entry

```json
{
  "archived_at": "2025-10-15T00:00:00Z",
  "archived_reason": "30-day retention after CONCLUDED state",
  "prior_art_tags": ["calibration", "confidence", "depth_estimator"],
  "searchable": true
}
```

**Never delete an experiment record**, even if the hypothesis was trivially wrong. Failed experiments are the most valuable prior art.
