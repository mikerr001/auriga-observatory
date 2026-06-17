# Auriga Observatory — Regression Testing Protocol

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Triggers](#2-triggers)
3. [Golden Dataset Management](#3-golden-dataset-management)
4. [Synthetic vs. Real Comparison](#4-synthetic-vs-real-comparison)
5. [Regression Thresholds](#5-regression-thresholds)
6. [Test Execution Procedure](#6-test-execution-procedure)
7. [Baseline Management](#7-baseline-management)
8. [Failure Response Protocol](#8-failure-response-protocol)
9. [Android Edge Regression Testing](#9-android-edge-regression-testing)
10. [Research Debt from Regression Failures](#10-research-debt-from-regression-failures)

---

## 1. Purpose

The regression testing protocol ensures that no change to a model, data pipeline, configuration, or infrastructure silently degrades the behaviour of any Auriga module. It provides:

- A repeatable, automated comparison between a current system state and a known-good baseline.
- Mandatory synthetic-vs-real performance comparison on every run.
- A formal gate before any model version promotion.
- An audit trail of all regression runs linked to the Central Log Store.

---

## 2. Triggers

Regression tests are triggered automatically by any of the following events:

| Trigger | Scope | Priority |
|---------|-------|----------|
| New model version deployed to staging | Affected module only | HIGH |
| Schema change in `LOG_SCHEMA.md` | All modules | HIGH |
| Phase gate evaluation | All modules in phase | HIGH |
| Code commit to inference path (CI hook) | Changed modules | MEDIUM |
| Scheduled daily run (02:00 UTC) | All modules | LOW |
| Manual trigger by `phase_admin` | Specified scope | As configured |
| Android firmware/OS update on edge device | Android-target modules | MEDIUM |
| Confidence threshold configuration change | Affected module only | MEDIUM |

### Suppression
Regression tests may be suppressed for a specific trigger only by a `phase_admin` with a written justification recorded in the Central Log Store as a `CONFIG_CHANGE` entry. Suppression is not permitted for:
- Phase gate evaluation triggers
- Safety-related model changes

---

## 3. Golden Dataset Management

### 3.1 Dataset Structure

The golden dataset is the single source of truth for regression testing. It is version-controlled separately from model weights.

```
data/
  regression/
    golden/
      <dataset_id>/
        metadata.json         ← dataset version, creation date, curator
        frames/
          <frame_id>.input    ← serialised input (binary or JSON)
          <frame_id>.expected ← expected output (binary or JSON)
          <frame_id>.meta     ← frame metadata (synthetic/real, source, labels)
        checksums.sha256      ← per-file integrity hashes
```

### 3.2 Dataset Metadata Schema

```json
{
  "dataset_id": "<uuid>",
  "dataset_version": "1.0.0",
  "created_at": "<ISO 8601>",
  "curated_by": "<user_id>",
  "approved_by": "<user_id>",
  "total_frames": 500,
  "synthetic_frames": 200,
  "real_frames": 300,
  "module_coverage": ["depth_estimator", "object_detector"],
  "edge_cases_included": ["low_light", "occlusion", "sensor_noise"],
  "checksum": "<sha256 of checksums.sha256>"
}
```

### 3.3 Dataset Composition Requirements

| Property | Minimum Requirement |
|----------|-------------------|
| Total frames per module | ≥ 200 |
| Real-world frames | ≥ 40% of total |
| Synthetic frames | ≤ 60% of total |
| Edge case frames | ≥ 15% of total |
| Safety-critical scenario frames | ≥ 5% of total |
| Frames covering each phase | Proportional to phase complexity |

### 3.4 Dataset Curation Process

1. **Nomination**: Any team member nominates frames for inclusion via a pull request to `data/regression/golden/`.
2. **Labelling**: Expected outputs must be manually verified and labelled by a domain expert (not the model author).
3. **Approval**: Dataset version must be approved by a `phase_admin` and a `safety_officer` before use in regression.
4. **Versioning**: Dataset versions follow semver. Breaking changes (removing frames, changing expected outputs) bump the major version. Additive changes (new frames) bump the minor version.

### 3.5 Dataset Integrity

Before every regression run:
1. Verify `checksums.sha256` against all frame files.
2. Verify `metadata.json` checksum.
3. If any checksum fails: halt run, emit `HE-0002` (WRONG_GOLDEN_DATASET), alert `phase_admin`.

---

## 4. Synthetic vs. Real Comparison

Every regression run must report metrics separately for synthetic and real frames, and compute the synthetic-real gap.

### 4.1 Gap Metric

```
synthetic_real_gap = |metric_synthetic - metric_real| / metric_real

For accuracy:
  gap = |accuracy_synthetic - accuracy_real| / accuracy_real
```

### 4.2 Gap Tolerance

| Metric | Max Allowed Gap |
|--------|----------------|
| Accuracy / F1 | 10% |
| Mean confidence | 15% |
| P95 processing time | 20% |
| Error rate | 10% |
| Safety-critical miss rate | 0% (zero tolerance) |

A gap exceeding tolerance triggers `VF-0004` (SYNTHETIC_REAL_DIVERGENCE) at MEDIUM severity. This does **not** fail the regression run by default but creates a mandatory research debt item.

### 4.3 Trend Tracking

The Observatory tracks synthetic-real gap over time. A widening gap across 3+ consecutive runs triggers a HIGH alert regardless of whether any single run exceeds the threshold.

---

## 5. Regression Thresholds

### 5.1 Per-Metric Pass/Fail Thresholds

| Metric | Max Allowed Regression | Min Allowed Improvement |
|--------|----------------------|------------------------|
| Accuracy | -2% | No cap |
| Mean confidence | -5% | No cap |
| F1 score | -2% | No cap |
| P95 latency | +10% | No cap |
| Peak memory | +15% | No cap |
| CRITICAL error rate | 0 new instances | — |
| HIGH error rate | +0% (zero new HIGH errors) | — |
| Safety-critical miss rate | 0% (absolute) | — |

### 5.2 Overall Run Result Logic

```
IF any safety-critical threshold breached → FAILED (CRITICAL, block immediately)
ELSE IF any metric regression beyond threshold → FAILED (HIGH)
ELSE IF all metrics within threshold → PASSED
```

A run result of PASSED with improvements may trigger baseline update (see §7).

### 5.3 Frame-level vs. Aggregate

Both frame-level and aggregate metrics are evaluated. A regression that only affects a subset of frames (e.g. specific lighting conditions) is still a regression if the frame-level failure rate for that subset exceeds 5%.

---

## 6. Test Execution Procedure

### 6.1 Pre-Run Checklist

Before starting a regression run:

- [ ] Golden dataset integrity verified (checksums pass)
- [ ] Baseline ID confirmed and accessible
- [ ] Target model version confirmed in staging (not production)
- [ ] Android edge device connected and synced (for android-target runs)
- [ ] No active CRITICAL escalations for the affected modules
- [ ] Regression runner version confirmed

### 6.2 Execution Steps

```
Step 1: Load golden dataset (verify checksums)
Step 2: Load baseline metrics from Baseline Store
Step 3: For each frame in dataset:
          a. Submit frame to module (server or edge, as configured)
          b. Collect output + log entry (entry_type = INFERENCE)
          c. Compare output against expected
          d. Record per-frame metrics
Step 4: Aggregate metrics across all frames
Step 5: Compute synthetic-real gaps
Step 6: Compare aggregates against thresholds
Step 7: Generate Regression Validation Report (see VALIDATION_REPORT_TEMPLATE.md §6)
Step 8: Emit log entry (entry_type = REGRESSION_RUN)
Step 9: If PASSED: optionally update baseline (see §7)
         If FAILED: trigger failure response (see §8)
```

### 6.3 Parallelism

Frames may be processed in parallel (up to `max_parallel_frames` configured per module). Ensure that:
- Frame processing is stateless across parallel workers.
- Temporal consistency checks are applied after all frames complete (using sequence order, not parallel execution order).
- Android edge runs are serialised (one frame at a time) to respect device resource constraints.

### 6.4 Timeout

Each frame has a per-module timeout (default: 3× P95 baseline processing time). On timeout:
- Frame is marked as `FAILED` with `IE-0005` (INFERENCE_TIMEOUT).
- Run continues; timeout frames count toward failure rate.
- If > 10% of frames time out, halt run and emit HIGH alert.

---

## 7. Baseline Management

### 7.1 Baseline Creation

A baseline is created from a PASSED regression run. It stores:
- Aggregate metrics (mean, P50, P95, P99 per metric)
- Per-frame metrics
- Model version, dataset ID, environment
- Timestamp, curator

```json
{
  "baseline_id": "<uuid>",
  "created_at": "<ISO 8601>",
  "model_version": "2.1.4",
  "dataset_id": "<dataset_uuid>",
  "environment": "server | android_edge | both",
  "metrics": {
    "accuracy": { "mean": 0.923, "p50": 0.931, "p95": 0.871 },
    "mean_confidence": { "mean": 0.887 },
    "processing_time_ms": { "mean": 47.3, "p95": 89.1, "p99": 142.6 },
    "memory_peak_mb": { "mean": 182.1, "p95": 201.4 },
    "critical_error_rate": 0.000,
    "synthetic_real_gap": { "accuracy": 0.032 }
  },
  "approved_by": "<user_id>"
}
```

### 7.2 Baseline Update Rules

A baseline is updated only when:
- The regression run PASSED
- At least one metric improved by ≥ 1%
- No metrics regressed beyond 0.5% (stricter than pass threshold — prevents gaming)
- A `phase_admin` explicitly approves the update

Baselines are never deleted — the 5 most recent baselines are kept in hot storage; older ones are archived.

### 7.3 Baseline Rollback

If a new baseline is found to be incorrect (e.g. it was created from a corrupted run):
1. `phase_admin` flags the baseline as `INVALID`.
2. Observatory rolls back to the most recent valid baseline automatically.
3. All regression reports referencing the invalid baseline are marked `BASELINE_INVALID`.
4. Re-run is required before the next phase gate evaluation.

---

## 8. Failure Response Protocol

### 8.1 Immediate Actions (automated)

| Failure Type | Automated Response |
|---|---|
| Safety-critical threshold breached | Block model promotion; emit `SV-0004`; open safety incident |
| Metric regression beyond threshold | Block model promotion; emit `VF-0001`; create escalation |
| Dataset integrity failure | Halt run; emit `HE-0002`; alert `phase_admin` |
| > 10% frames timed out | Halt run; emit `IE-0005`; alert module owner |

### 8.2 Investigation Steps

1. Identify the failing frames (review `frames_failed` list in the Regression Validation Report).
2. Compare the failing frames against the golden dataset metadata — are failures concentrated in synthetic frames, real frames, or edge cases?
3. Review the error codes on failing frames — is this a new error code or a known code with increased frequency?
4. Compare against the prior 3 regression runs — is this a sudden change or a gradual trend?
5. File a root cause entry using `FAILURE_ANALYSIS_GUIDE.md` template.

### 8.3 Resolution Options

| Resolution | When to Apply | Who Approves |
|---|---|---|
| Fix model and re-run | Regression caused by model bug | phase_admin |
| Fix data pipeline and re-run | Regression caused by data preprocessing change | phase_admin |
| Adjust threshold with justification | Metric threshold was incorrectly set | phase_admin + safety_officer |
| File research debt and accept | Known limitation; tracked; safe to proceed | phase_admin + safety_officer |
| Rollback model version | No fix identified; production safety at risk | admin |

---

## 9. Android Edge Regression Testing

Android edge regression testing runs the golden dataset directly on one or more registered edge devices.

### 9.1 Device Selection

- Minimum 2 devices must be used (to catch device-specific issues).
- Devices must span the min-spec and target-spec hardware configurations.
- Devices must be freshly synced (no pending offline log entries) before test start.

### 9.2 Android-specific Thresholds

Android edge has relaxed latency thresholds due to hardware constraints:

| Metric | Server Threshold | Android Edge Threshold |
|--------|-----------------|----------------------|
| P95 latency | +10% of baseline | +25% of baseline |
| Peak memory | +15% of baseline | +30% of baseline |
| Battery drain | N/A | ≤ 5% per 100 frames |

### 9.3 Cross-environment Comparison

For every module that runs on both server and Android edge, a cross-environment report is generated:

```
metric_environment_gap = |metric_server - metric_android| / metric_server
```

Gap > 20% on accuracy or confidence triggers a mandatory architecture review.

---

## 10. Research Debt from Regression Failures

When a regression failure cannot be immediately resolved but is deemed safe to proceed (with sign-off), a research debt item **must** be created in the Experiment Tracker (see `EXPERIMENT_TRACKING_GUIDE.md`):

Required fields for regression-sourced research debt:

| Field | Value |
|-------|-------|
| `debt_type` | `REGRESSION_FAILURE` |
| `blocking_phase_gate` | `true` if unresolved at next gate |
| `linked_regression_report_id` | UUID of the Regression Validation Report |
| `linked_error_codes` | All error codes from the failing frames |
| `resolution_deadline` | Set by `phase_admin` |
| `owner` | Module owner |

A research debt item created from a regression failure cannot be closed without a follow-up regression run that PASSES the originally failing metric.
