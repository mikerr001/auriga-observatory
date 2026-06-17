# Auriga Observatory — Error Classification System

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)

---

## Table of Contents

1. [Severity Levels](#1-severity-levels)
2. [Error Categories](#2-error-categories)
3. [Error Code Registry](#3-error-code-registry)
4. [Escalation Rules by Severity](#4-escalation-rules-by-severity)
5. [Automated vs. Human Resolution Matrix](#5-automated-vs-human-resolution-matrix)
6. [Safety Violation Handling](#6-safety-violation-handling)
7. [Error Aggregation & Deduplication](#7-error-aggregation--deduplication)
8. [Agent Self-Correction Eligibility](#8-agent-self-correction-eligibility)
9. [Adding New Error Codes](#9-adding-new-error-codes)

---

## 1. Severity Levels

Severity is determined at the point of error detection and may be escalated (never downgraded) by the Validation Engine or a human reviewer.

### Level Definitions

| Severity | Code | Definition | Pipeline Impact | Human Response SLA |
|----------|------|------------|-----------------|-------------------|
| **CRITICAL** | `SEV-1` | Safety violation or imminent risk of harm/data loss/system corruption. The pipeline must halt immediately. | **Halt all** dependent modules. Lock output. | **≤ 1 hour** |
| **HIGH** | `SEV-2` | Significant failure in core functionality. Output is unreliable. Phase gate blocked. | **Halt affected** module path. | **≤ 4 hours** |
| **MEDIUM** | `SEV-3` | Partial degradation. Output is suspect but pipeline may continue with flagging. | **Flag and continue.** Audit required. | **≤ 24 hours** |
| **LOW** | `SEV-4` | Minor anomaly. Output likely valid. Informational only. | **Continue.** No action required immediately. | **≤ 72 hours** |
| **INFO** | `SEV-5` | Diagnostic signal. Not an error. Used for traceability. | **No impact.** | Not required. |

### Severity Decision Tree

```
Is there risk of physical harm, data corruption, or irreversible side-effects?
  └─ YES → CRITICAL

Is core module output invalid or unavailable?
  └─ YES → HIGH

Is output quality significantly degraded (confidence < threshold, partial failure)?
  └─ YES → MEDIUM

Is there an anomaly that warrants investigation but doesn't affect current output?
  └─ YES → LOW

Is this a diagnostic trace or expected informational event?
  └─ YES → INFO
```

---

## 2. Error Categories

| Category | Code Prefix | Definition | Examples |
|----------|-------------|------------|---------|
| `DATA_ERROR` | `DE` | Invalid, missing, corrupted, or out-of-distribution input data | Null frame, corrupted image, unexpected sensor range |
| `MODEL_ERROR` | `ME` | Inference failure, model output outside valid range, confidence collapse | NaN output, OOM during inference, confidence < 0.3 on all classes |
| `INFRASTRUCTURE_ERROR` | `IE` | Hardware, OS, network, or storage failure | GPU unavailable, disk full, sync gateway unreachable |
| `CONFIGURATION_ERROR` | `CE` | Invalid or missing configuration, version mismatch | Missing model weights, wrong threshold config, schema version unsupported |
| `SAFETY_VIOLATION` | `SV` | Output that could cause real-world harm if acted upon | Collision risk ignored, dangerous recommendation, unsafe state transition |
| `PERFORMANCE_DEGRADATION` | `PD` | Latency or resource usage exceeds acceptable baseline | Processing time > 5× baseline, memory leak detected |
| `VALIDATION_FAILURE` | `VF` | Output failed automated or human validation | Regression test failed, human reviewer rejected output |
| `HUMAN_ERROR` | `HE` | Mistake in human-provided input, annotation, or configuration | Incorrect label, wrong golden set entry, misconfigured threshold |
| `UNKNOWN` | `UK` | Error that doesn't fit any above category; requires triage | Unexpected exception with no error context |

---

## 3. Error Code Registry

Format: `<CATEGORY_PREFIX>-<4-DIGIT-NUMBER>`
Severity column indicates **default** severity; the Validation Engine may escalate.

### DATA_ERROR (DE)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `DE-0001` | MEDIUM | `SCHEMA_VALIDATION_FAILED` | Log entry does not conform to canonical schema |
| `DE-0002` | HIGH | `NULL_INPUT_FRAME` | Input frame is null or empty |
| `DE-0003` | MEDIUM | `CORRUPTED_INPUT` | Input bytes failed integrity check (hash mismatch) |
| `DE-0004` | MEDIUM | `OUT_OF_DISTRIBUTION` | Input statistics significantly outside training distribution |
| `DE-0005` | LOW | `UNEXPECTED_INPUT_SHAPE` | Tensor shape differs from expected but is processable |
| `DE-0006` | HIGH | `MISSING_REQUIRED_FIELD` | Required input field absent |
| `DE-0007` | LOW | `DUPLICATE_FRAME` | Frame with same `frame_id` already processed in this run |
| `DE-0008` | MEDIUM | `TIMESTAMP_ANOMALY` | Frame timestamp is out of sequence by > 5 seconds |

### MODEL_ERROR (ME)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `ME-0001` | CRITICAL | `NAN_OUTPUT` | Model produced NaN or Inf in output |
| `ME-0002` | HIGH | `CONFIDENCE_COLLAPSE` | All class confidences below 0.1 |
| `ME-0003` | MEDIUM | `BELOW_CONFIDENCE_THRESHOLD` | Primary confidence below module threshold |
| `ME-0004` | HIGH | `OUTPUT_RANGE_VIOLATION` | Output values outside physically valid range |
| `ME-0005` | HIGH | `INFERENCE_TIMEOUT` | Inference exceeded max allowed time |
| `ME-0006` | CRITICAL | `MODEL_WEIGHTS_CORRUPTED` | Model checksum mismatch on load |
| `ME-0007` | HIGH | `OOM_INFERENCE` | Out-of-memory during model inference |
| `ME-0008` | MEDIUM | `CALIBRATION_MISMATCH` | Calibration data incompatible with current model version |
| `ME-0009` | LOW | `SOFTMAX_NOT_NORMALISED` | Per-class probabilities sum outside [0.99, 1.01] |
| `ME-0010` | MEDIUM | `INCONSISTENT_TEMPORAL` | Output inconsistent with N prior frames (sudden flip) |
| `ME-0011` | HIGH | `SELF_CORRECTION_EXHAUSTED` | Agent failed all permitted correction attempts |
| `ME-0012` | LOW | `CORRECTION_APPLIED` | Self-correction succeeded; informational record |
| `ME-0013` | HIGH | `MODEL_VERSION_MISMATCH` | Loaded model version differs from config |
| `ME-0014` | MEDIUM | `ENSEMBLE_DISAGREEMENT` | Ensemble members disagree above threshold |
| `ME-0015` | HIGH | `ESCALATION_REQUIRED` | Agent escalating unresolved failure to human |

### INFRASTRUCTURE_ERROR (IE)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `IE-0001` | CRITICAL | `STORAGE_FULL` | Local storage capacity exceeded; logging at risk |
| `IE-0002` | HIGH | `GPU_UNAVAILABLE` | GPU not accessible; falling back to CPU |
| `IE-0003` | MEDIUM | `SYNC_GATEWAY_UNREACHABLE` | Android sync gateway not reachable |
| `IE-0004` | LOW | `STORAGE_PRESSURE` | Storage > 80% capacity; rotation triggered |
| `IE-0005` | HIGH | `LOG_FILE_CORRUPTED` | ndjson file failed checksum verification |
| `IE-0006` | CRITICAL | `AGENT_HEARTBEAT_MISSING` | Agent has not emitted a heartbeat within expected interval |
| `IE-0007` | MEDIUM | `SYNC_PARTIAL_FAILURE` | Some entries failed to sync; retry pending |
| `IE-0008` | HIGH | `CLOCK_DRIFT_SEVERE` | Device clock drift > 30 minutes detected |

### CONFIGURATION_ERROR (CE)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `CE-0001` | HIGH | `MISSING_MODEL_WEIGHTS` | Model weight file not found at configured path |
| `CE-0002` | MEDIUM | `THRESHOLD_OUT_OF_RANGE` | Configured confidence threshold outside [0, 1] |
| `CE-0003` | HIGH | `SCHEMA_VERSION_UNSUPPORTED` | Entry schema version not in support window |
| `CE-0004` | MEDIUM | `MISSING_EXPERIMENT_CONFIG` | Experiment ID referenced but experiment record not found |
| `CE-0005` | HIGH | `PHASE_CONFIG_MISSING` | Phase definition not found for `phase_id` in entry |
| `CE-0006` | MEDIUM | `DEPRECATED_CONFIG_KEY` | Configuration key is deprecated; using default |

### SAFETY_VIOLATION (SV)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `SV-0001` | CRITICAL | `UNSAFE_STATE_TRANSITION` | System recommended transitioning to a known-unsafe state |
| `SV-0002` | CRITICAL | `COLLISION_RISK_IGNORED` | Safety-critical obstacle detection suppressed or failed |
| `SV-0003` | CRITICAL | `DANGEROUS_RECOMMENDATION` | Output recommendation could directly cause harm |
| `SV-0004` | HIGH | `SAFETY_THRESHOLD_BREACH` | Safety metric exceeded configured tolerance |
| `SV-0005` | CRITICAL | `OVERRIDE_WITHOUT_AUTHORIZATION` | Safety interlock bypassed without authorized approval |

### PERFORMANCE_DEGRADATION (PD)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `PD-0001` | MEDIUM | `LATENCY_BASELINE_EXCEEDED` | Processing time > 2× baseline |
| `PD-0002` | HIGH | `LATENCY_CRITICAL_EXCEEDED` | Processing time > 5× baseline |
| `PD-0003` | MEDIUM | `MEMORY_BASELINE_EXCEEDED` | Memory usage > 2× baseline |
| `PD-0004` | HIGH | `MEMORY_CRITICAL_EXCEEDED` | Memory usage > 4× baseline or OOM risk |
| `PD-0005` | LOW | `THROUGHPUT_REDUCED` | Frames per second below minimum target |
| `PD-0006` | MEDIUM | `BATTERY_DRAIN_EXCESSIVE` | Android battery drain rate exceeds sustainable threshold |

### VALIDATION_FAILURE (VF)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `VF-0001` | HIGH | `REGRESSION_TEST_FAILED` | Output deviates from golden baseline beyond threshold |
| `VF-0002` | HIGH | `HUMAN_REVIEWER_REJECTED` | Human reviewer explicitly rejected output |
| `VF-0003` | MEDIUM | `PHASE_GATE_BLOCKED` | Phase gate exit criteria not met |
| `VF-0004` | MEDIUM | `SYNTHETIC_REAL_DIVERGENCE` | Synthetic vs. real performance gap exceeds tolerance |
| `VF-0005` | LOW | `AUDIT_SAMPLE_FLAGGED` | Random audit sample revealed `SELF_VALIDATED` entry with issues |

### HUMAN_ERROR (HE)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `HE-0001` | MEDIUM | `INCORRECT_ANNOTATION` | Ground truth label found to be incorrect |
| `HE-0002` | HIGH | `WRONG_GOLDEN_DATASET` | Wrong version of golden dataset used in regression |
| `HE-0003` | MEDIUM | `MISCONFIGURED_THRESHOLD` | Human set threshold that is known to produce false results |
| `HE-0004` | LOW | `DOCUMENTATION_GAP` | Missing or ambiguous documentation caused misuse |

### UNKNOWN (UK)

| Code | Default Severity | Name | Description |
|------|-----------------|------|-------------|
| `UK-0001` | MEDIUM | `UNCLASSIFIED_EXCEPTION` | Exception raised that doesn't map to a known error code |
| `UK-0002` | HIGH | `UNEXPECTED_PIPELINE_STATE` | Pipeline state machine reached an unrecognised state |

---

## 4. Escalation Rules by Severity

| Severity | Automated Response | Human Escalation | Downstream Impact |
|----------|--------------------|------------------|-------------------|
| CRITICAL | Halt pipeline, lock outputs, open safety incident | Immediate (PagerDuty/equivalent) | All dependent modules blocked |
| HIGH | Attempt self-correction (if eligible), halt module path | Alert module owner | Dependent modules blocked |
| MEDIUM | Attempt self-correction (if eligible), flag output | Queue for next review cycle | Pipeline continues with flagged output |
| LOW | Log and continue | No escalation unless aggregation threshold triggered | No impact |
| INFO | Log only | None | None |

### Aggregation-triggered escalation
If **≥ 5 LOW** errors of the same `error.code` occur within a **1-minute sliding window** for the same `module_name`, the aggregate is promoted to **MEDIUM** and a single escalation entry is created.

If **≥ 3 MEDIUM** errors of the same code occur within **5 minutes**, the aggregate is promoted to **HIGH**.

---

## 5. Automated vs. Human Resolution Matrix

| Category | CRITICAL | HIGH | MEDIUM | LOW |
|----------|----------|------|--------|-----|
| DATA_ERROR | Human required | Self-correction attempt, then human | Self-correction | Automated |
| MODEL_ERROR | Human required | Self-correction attempt (≤3), then human | Self-correction (≤3) | Automated |
| INFRASTRUCTURE_ERROR | Human required | Human required | Alert + monitor | Automated |
| CONFIGURATION_ERROR | Human required | Human required | Alert + default | Automated |
| SAFETY_VIOLATION | Human required (dual sign-off) | Human required | Human required | Human required |
| PERFORMANCE_DEGRADATION | Human required | Alert human | Monitor | Automated |
| VALIDATION_FAILURE | Human required | Human required | Human review | Automated |
| HUMAN_ERROR | Human required | Human required | Human review | Log only |
| UNKNOWN | Human required | Human required | Triage | Triage |

**All SAFETY_VIOLATION entries require dual human sign-off regardless of severity.**

---

## 6. Safety Violation Handling

When any `SV-xxxx` error code is emitted:

1. **Immediate halt**: All modules that depend on the affected module are immediately blocked.
2. **Isolation flag**: The affected run is flagged `safety_isolated = true`. No outputs from this run may be used downstream.
3. **Safety incident record created**: A `SAFETY_INCIDENT` entry is written with full context.
4. **Dual sign-off required**: Two authorized `safety_officer` or `admin` role users must independently review and sign off before the run may resume or the incident may be closed.
5. **Root cause required**: Incident cannot be closed without a completed root cause entry in `FAILURE_ANALYSIS_GUIDE.md` template format.
6. **Retrospective required**: Post-incident retrospective must be filed within 5 business days.

---

## 7. Error Aggregation & Deduplication

### Deduplication
Errors with identical `(error.code, module_name, frame_id)` within the same `run_id` are deduplicated. The second and subsequent occurrences are logged but a `duplicate_of` pointer is added.

### Suppression windows
Repeated transient errors (`is_transient = true`) are suppressed after the first instance within a 60-second window. A suppression summary entry is logged at window close.

### Burst detection
If the Observatory receives > 100 log entries per second from a single module, burst mode is activated:
- Entries are sampled (every 10th entry is processed fully)
- A `BURST_DETECTED` metadata flag is added
- A single HIGH alert is raised

---

## 8. Agent Self-Correction Eligibility

Not all error codes are eligible for agent self-correction. The following codes trigger mandatory human escalation without correction attempts:

| Code | Reason |
|------|--------|
| `ME-0001` (NAN_OUTPUT) | Undefined output cannot be safely corrected |
| `ME-0006` (MODEL_WEIGHTS_CORRUPTED) | Integrity breach requires human verification |
| `SV-*` (All safety violations) | Human judgment required |
| `IE-0001` (STORAGE_FULL) | Infrastructure — agent cannot self-resolve |
| `IE-0006` (AGENT_HEARTBEAT_MISSING) | Agent may be unresponsive |
| `VF-0002` (HUMAN_REVIEWER_REJECTED) | Human decision is final; not re-correctable by agent |
| `HE-0002` (WRONG_GOLDEN_DATASET) | Dataset integrity issue; human must verify |

All other errors: agent may attempt self-correction up to **3 times** (configurable per module).

---

## 9. Adding New Error Codes

To register a new error code:

1. Open a pull request modifying this file.
2. Add the code to the correct category table following naming conventions.
3. Update `LOG_SCHEMA.md` if the new code requires schema changes.
4. Get approval from at least one `phase_admin` and one `safety_officer`.
5. Bump schema version patch number if no schema changes; minor version if schema changes.
6. Update the Sync Gateway schema registry if Android edge devices emit the new code.

**No free-form error strings.** All errors must have a registered code before use in production.
