# Auriga Observatory — Log Schema

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)
> **Schema ID:** `auriga.log.v1`

---

## Table of Contents

1. [Overview](#1-overview)
2. [Canonical JSON Schema](#2-canonical-json-schema)
3. [Field Definitions](#3-field-definitions)
4. [Validation Status Values](#4-validation-status-values)
5. [Entry Type Catalogue](#5-entry-type-catalogue)
6. [Confidence Estimate Specification](#6-confidence-estimate-specification)
7. [Input & Output Summary Specification](#7-input--output-summary-specification)
8. [Android Edge Constraints](#8-android-edge-constraints)
9. [Schema Versioning & Migration](#9-schema-versioning--migration)
10. [Worked Examples](#10-worked-examples)
11. [Rejection Record Format](#11-rejection-record-format)

---

## 1. Overview

All Auriga Observatory log entries conform to a single canonical JSON schema. There are no free-form log messages. Every entry is:

- **Typed** — `entry_type` determines which fields are required vs. optional.
- **Attributed** — `module_name` + `module_version` are mandatory on all agent entries.
- **Immutable** — entries are never edited; corrections create new entries with `corrects_entry_id`.
- **Self-contained** — each entry carries enough context to be understood without querying related entries.

### File format (Android edge and file-based stores)
Newline-delimited JSON (`.ndjson`): one JSON object per line, no trailing commas, UTF-8 encoded.

---

## 2. Canonical JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "auriga.log.v1",
  "type": "object",
  "required": [
    "schema_version",
    "log_entry_id",
    "entry_type",
    "timestamp",
    "module_name",
    "module_version",
    "phase_id",
    "run_id",
    "frame_id"
  ],
  "properties": {

    "schema_version":      { "type": "string", "const": "1.0.0" },
    "log_entry_id":        { "type": "string", "format": "uuid" },
    "entry_type":          { "type": "string", "enum": [
                               "INFERENCE", "VALIDATION", "CORRECTION_ATTEMPT",
                               "ESCALATION_REQUEST", "ESCALATION_RESPONSE",
                               "PHASE_GATE_EVALUATION", "REGRESSION_RUN",
                               "EXPERIMENT_EVENT", "PERFORMANCE_SAMPLE",
                               "SAFETY_INCIDENT", "AGENT_HEARTBEAT",
                               "CONFIG_CHANGE", "SYNC_RECEIPT", "FILE_HEADER"
                             ]},

    "timestamp":           { "type": "string", "format": "date-time",
                             "description": "ISO 8601 UTC timestamp of event occurrence on the emitting device." },
    "sync_ingested_at":    { "type": "string", "format": "date-time",
                             "description": "UTC timestamp when entry was ingested by the Log Collector. Null if not yet synced." },

    "module_name":         { "type": "string", "minLength": 1, "maxLength": 128 },
    "module_version":      { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },

    "phase_id":            { "type": "string", "description": "Phase identifier, e.g. 'phase_1_data_ingestion'." },
    "run_id":              { "type": "string", "format": "uuid", "description": "Unique identifier for the current pipeline run." },
    "frame_id":            { "type": "string", "description": "Identifier of the frame being processed. Format: '<run_id>:<sequence_number>' or '<run_id>:<uuid>'." },
    "experiment_id":       { "type": ["string", "null"], "description": "Linked experiment ID if this entry was produced under an experiment. Null otherwise." },

    "source":              { "type": "string", "enum": ["server", "android_edge"], "default": "server" },
    "device_id":           { "type": ["string", "null"], "description": "Android device identifier. Required when source = android_edge." },
    "clock_skew_suspected":{ "type": "boolean", "default": false },

    "input_summary":       { "$ref": "#/definitions/IOSummary" },
    "output_summary":      { "$ref": "#/definitions/IOSummary" },

    "confidence":          { "$ref": "#/definitions/ConfidenceEstimate" },

    "processing_time_ms":  { "type": ["number", "null"], "minimum": 0,
                             "description": "Wall-clock time in milliseconds from input receipt to output emission." },
    "memory_peak_mb":      { "type": ["number", "null"], "minimum": 0 },

    "validation_status":   { "type": "string", "enum": [
                               "NOT_VALIDATED", "SELF_VALIDATED", "SELF_FAILED",
                               "SELF_CORRECTED", "ESCALATED", "HUMAN_APPROVED",
                               "HUMAN_REJECTED", "REGRESSION_PASSED", "REGRESSION_FAILED"
                             ]},

    "error":               { "$ref": "#/definitions/ErrorRecord" },

    "recommended_actions": { "type": "array", "items": { "$ref": "#/definitions/RecommendedAction" } },

    "corrects_entry_id":   { "type": ["string", "null"], "format": "uuid",
                             "description": "If this entry is a correction, the log_entry_id of the entry it corrects." },
    "correction_attempt":  { "type": ["integer", "null"], "minimum": 1, "maximum": 10,
                             "description": "Which correction attempt this entry represents (1-indexed)." },

    "metadata":            { "type": "object", "description": "Freeform key-value pairs for module-specific context. Avoid putting structured data here — promote to top-level fields if reused across modules." }
  },

  "definitions": {

    "IOSummary": {
      "type": "object",
      "required": ["content_type", "size_bytes"],
      "properties": {
        "content_type":    { "type": "string", "description": "MIME type or internal type identifier, e.g. 'image/jpeg', 'application/x-auriga-tensor'." },
        "size_bytes":      { "type": ["integer", "null"], "minimum": 0 },
        "shape":           { "type": ["array", "null"], "items": { "type": "integer" }, "description": "Tensor/array shape if applicable." },
        "hash":            { "type": ["string", "null"], "description": "SHA-256 of the raw input/output bytes for integrity and deduplication." },
        "sample_preview":  { "type": ["string", "null"], "description": "Human-readable summary or truncated preview. Max 512 chars." },
        "num_items":       { "type": ["integer", "null"], "description": "Count of items in a collection input/output (e.g. number of detections)." },
        "extra":           { "type": "object" }
      }
    },

    "ConfidenceEstimate": {
      "type": "object",
      "required": ["primary_score"],
      "properties": {
        "primary_score":   { "type": "number", "minimum": 0.0, "maximum": 1.0,
                             "description": "Scalar confidence in [0, 1]. 1.0 = maximum confidence." },
        "method":          { "type": "string", "enum": ["softmax", "calibrated_probability", "ensemble_variance", "rule_based", "human_assigned", "unknown"] },
        "threshold":       { "type": ["number", "null"], "minimum": 0.0, "maximum": 1.0,
                             "description": "Module-configured acceptance threshold. Entry is considered low-confidence if primary_score < threshold." },
        "below_threshold": { "type": "boolean" },
        "per_class":       { "type": ["object", "null"],
                             "description": "Optional per-class probability map: { 'class_name': 0.95, ... }" },
        "calibration_version": { "type": ["string", "null"] }
      }
    },

    "ErrorRecord": {
      "type": "object",
      "required": ["severity", "category", "code", "message"],
      "properties": {
        "severity":        { "type": "string", "enum": ["CRITICAL", "HIGH", "MEDIUM", "LOW", "INFO"] },
        "category":        { "type": "string", "enum": [
                               "DATA_ERROR", "MODEL_ERROR", "INFRASTRUCTURE_ERROR",
                               "CONFIGURATION_ERROR", "SAFETY_VIOLATION",
                               "PERFORMANCE_DEGRADATION", "VALIDATION_FAILURE",
                               "HUMAN_ERROR", "UNKNOWN"
                             ]},
        "code":            { "type": "string", "pattern": "^[A-Z]{2,8}-[0-9]{4}$",
                             "description": "Structured error code. See ERROR_CLASSIFICATION_SYSTEM.md for the full registry." },
        "message":         { "type": "string", "maxLength": 1024 },
        "detail":          { "type": ["string", "null"], "maxLength": 4096 },
        "stack_trace":     { "type": ["string", "null"] },
        "affected_frames": { "type": ["array", "null"], "items": { "type": "string" } },
        "is_transient":    { "type": "boolean", "default": false,
                             "description": "True if error is expected to resolve without intervention (e.g. temporary resource exhaustion)." }
      }
    },

    "RecommendedAction": {
      "type": "object",
      "required": ["action_type", "description"],
      "properties": {
        "action_type":     { "type": "string", "enum": [
                               "RETRY", "SKIP_FRAME", "HALT_PIPELINE", "ALERT_HUMAN",
                               "ROLLBACK_MODEL", "RECALIBRATE", "COLLECT_MORE_DATA",
                               "FILE_RESEARCH_DEBT", "NO_ACTION"
                             ]},
        "description":     { "type": "string", "maxLength": 512 },
        "automated":       { "type": "boolean", "default": false,
                             "description": "Whether the Observatory will attempt this action automatically." },
        "priority":        { "type": "integer", "minimum": 1, "maximum": 5,
                             "description": "1 = highest priority." }
      }
    }
  }
}
```

---

## 3. Field Definitions

### Identity Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `schema_version` | string | Always | Must be `"1.0.0"`. Used for migration. |
| `log_entry_id` | UUID string | Always | Unique per entry. Used for deduplication on Android sync. |
| `entry_type` | enum | Always | Determines semantic interpretation and required fields. |

### Temporal Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | ISO 8601 UTC | Always | When the event occurred on the emitting device. |
| `sync_ingested_at` | ISO 8601 UTC | No | Set by Log Collector. Null in Android local files before sync. |
| `clock_skew_suspected` | boolean | No | Set by Sync Gateway if device clock appears wrong. |

### Attribution Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `module_name` | string | Always | Human-readable module identifier, e.g. `"depth_estimator"`. |
| `module_version` | semver string | Always | Deployed version of the module. |
| `phase_id` | string | Always | Which Auriga phase this entry belongs to. |
| `run_id` | UUID | Always | Groups all entries in one pipeline execution. |
| `frame_id` | string | Always | Identifies the discrete unit of inference. |
| `experiment_id` | UUID or null | No | Links to an active experiment in the Experiment Tracker. |

### Source Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `source` | enum | No | `"server"` (default) or `"android_edge"`. |
| `device_id` | string or null | Conditional | Required when `source = "android_edge"`. |

### Payload Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `input_summary` | IOSummary | For INFERENCE | Structured summary of module input. |
| `output_summary` | IOSummary | For INFERENCE | Structured summary of module output. |
| `confidence` | ConfidenceEstimate | For INFERENCE | Confidence in the output. |
| `processing_time_ms` | number | Recommended | End-to-end processing time for this frame. |
| `memory_peak_mb` | number | Optional | Peak memory used during processing. |

### Status & Diagnosis Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `validation_status` | enum | Always | Current validation state. |
| `error` | ErrorRecord or null | Conditional | Required when validation fails or error occurs. |
| `recommended_actions` | array | Recommended | Ordered list of suggested responses. |
| `corrects_entry_id` | UUID or null | Conditional | Required on correction entries. |
| `correction_attempt` | integer or null | Conditional | Required on correction entries. |

---

## 4. Validation Status Values

| Status | Meaning | Next Step |
|--------|---------|-----------|
| `NOT_VALIDATED` | Agent did not run self-validation | Flag for deferred validation |
| `SELF_VALIDATED` | Agent ran validation; output accepted | Continue downstream |
| `SELF_FAILED` | Agent ran validation; output rejected | Attempt self-correction |
| `SELF_CORRECTED` | Agent corrected and re-validated successfully | Continue downstream |
| `ESCALATED` | Self-correction exhausted; human required | Block dependent modules |
| `HUMAN_APPROVED` | Human reviewer approved the output | Continue downstream |
| `HUMAN_REJECTED` | Human reviewer rejected the output | Halt; file failure report |
| `REGRESSION_PASSED` | Regression test passed for this frame/module | Update baseline if configured |
| `REGRESSION_FAILED` | Regression test failed | Escalate; block deployment |

---

## 5. Entry Type Catalogue

| `entry_type` | Additional Required Fields | Description |
|---|---|---|
| `INFERENCE` | `input_summary`, `output_summary`, `confidence`, `validation_status` | Standard agent inference output |
| `VALIDATION` | `validation_status`, `corrects_entry_id` | Standalone validation of a prior entry |
| `CORRECTION_ATTEMPT` | `corrects_entry_id`, `correction_attempt`, `validation_status` | Agent self-correction attempt |
| `ESCALATION_REQUEST` | `error`, `corrects_entry_id` | Agent escalating unresolved failure |
| `ESCALATION_RESPONSE` | `corrects_entry_id`, `validation_status` | Human reviewer resolution |
| `PHASE_GATE_EVALUATION` | `metadata.phase_exit_criteria`, `validation_status` | Phase gate controller output |
| `REGRESSION_RUN` | `metadata.baseline_id`, `metadata.comparison_results`, `validation_status` | Regression test outcome |
| `EXPERIMENT_EVENT` | `experiment_id` | Hypothesis creation, run start/end, outcome |
| `PERFORMANCE_SAMPLE` | `processing_time_ms`, `memory_peak_mb` | Performance monitoring data point |
| `SAFETY_INCIDENT` | `error` (severity CRITICAL or HIGH) | Safety violation or near-miss |
| `AGENT_HEARTBEAT` | — | Liveness signal; absence triggers `AGENT_HEARTBEAT_MISSING` alert |
| `CONFIG_CHANGE` | `metadata.changed_keys`, `metadata.previous_values`, `metadata.new_values` | Observatory or agent config mutation |
| `SYNC_RECEIPT` | `metadata.device_id`, `metadata.entries_received`, `metadata.duplicates_discarded` | Android sync completion record |
| `FILE_HEADER` | — | First line of each Android ndjson file |

---

## 6. Confidence Estimate Specification

### 6.1 Primary Score

`primary_score` is always in `[0.0, 1.0]`. Semantics:

| Range | Interpretation |
|-------|---------------|
| `0.95 – 1.00` | High confidence — proceed without flag |
| `0.80 – 0.95` | Moderate confidence — log and continue |
| `0.60 – 0.80` | Low confidence — flag for audit sampling |
| `0.00 – 0.60` | Very low confidence — trigger self-validation failure |

Thresholds are configurable per module. The schema records both the score and the module's configured threshold so historical entries remain interpretable after threshold changes.

### 6.2 Methods

| Method | When to use |
|--------|-------------|
| `softmax` | Classification model raw softmax probability |
| `calibrated_probability` | Post-hoc calibrated probability (Platt scaling, isotonic regression) |
| `ensemble_variance` | Inverse variance from ensemble of models |
| `rule_based` | Deterministic rule check (1.0 = all rules pass, 0.0 = any rule fails) |
| `human_assigned` | Reviewer manually assigned confidence |
| `unknown` | Source cannot be determined |

### 6.3 Per-Class Scores

For classification outputs, `per_class` records confidence for each class:

```json
"per_class": {
  "pedestrian": 0.92,
  "vehicle": 0.06,
  "background": 0.02
}
```

Values must sum to approximately 1.0 (within floating-point tolerance) when `method = "softmax"`.

---

## 7. Input & Output Summary Specification

`input_summary` and `output_summary` are **summaries**, not raw data. Raw data is never stored in logs.

### Mandatory fields
- `content_type` — what kind of data
- `size_bytes` — data size for throughput analysis

### Recommended fields
- `hash` — enables deduplication and replay detection
- `shape` — for tensor data
- `sample_preview` — truncated human-readable representation (max 512 chars)
- `num_items` — for detection/segmentation outputs

### Examples by content type

| Module Type | `content_type` | `sample_preview` example |
|---|---|---|
| Image classifier | `"image/jpeg"` | `"640x480 RGB, brightness=0.42"` |
| Depth estimator | `"application/x-auriga-depth-map"` | `"640x480 float32, min=0.1m max=12.3m"` |
| Object detector | `"application/x-auriga-detections"` | `"3 detections: pedestrian@0.92, vehicle@0.87, vehicle@0.71"` |
| Text NLP | `"text/plain"` | First 200 chars of input text |
| Sensor array | `"application/x-auriga-sensor-bundle"` | `"12 sensors, 50Hz, 100ms window"` |

---

## 8. Android Edge Constraints

When `source = "android_edge"`, the following constraints apply:

| Constraint | Limit | Rationale |
|-----------|-------|-----------|
| Max entry size | 64 KB | Prevent large entries from stalling low-memory devices |
| Max `sample_preview` | 256 chars | Reduced from 512 for memory efficiency |
| `stack_trace` | Omitted | Replaced with `error.code` + `error.message` only |
| `per_class` scores | Max 20 classes | Bounded to prevent unbounded JSON size |
| File rotation | Every 24h or 50 MB | Whichever comes first |
| Heartbeat interval | Every 60 seconds | Reduced from server-side 10s to save battery |

Fields `sync_ingested_at`, `clock_skew_suspected` are null/false in local files and populated by the Sync Gateway.

---

## 9. Schema Versioning & Migration

### Version policy
- **Patch** (`1.0.x`): Bug fixes to descriptions, no field changes. No migration needed.
- **Minor** (`1.x.0`): Additive changes (new optional fields). Backward compatible. Android app must be updated within 30 days.
- **Major** (`x.0.0`): Breaking changes (field removal, rename, type change). Requires Sync Gateway migration layer. Old schema supported for 90 days.

### Migration layers
The Sync Gateway maintains a schema translator for each supported version pair. Translation is applied on ingest; the Central Log Store only contains the current canonical version.

### `schema_version` mismatch handling
| Emitted version | Current version | Action |
|---|---|---|
| Same | Same | Accept |
| Older minor | Current | Translate + accept + flag `schema_translated = true` |
| Older major (within support window) | Current | Translate + accept + flag + issue `SCHEMA_DEPRECATION_WARNING` |
| Older major (expired) | Current | Reject; return structured rejection record |
| Newer than current | Current | Reject; alert Observatory admin |

---

## 10. Worked Examples

### Example 1: Successful Inference Entry

```json
{
  "schema_version": "1.0.0",
  "log_entry_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "entry_type": "INFERENCE",
  "timestamp": "2025-09-12T14:23:01.482Z",
  "module_name": "depth_estimator",
  "module_version": "2.1.4",
  "phase_id": "phase_2_inference",
  "run_id": "f0e1d2c3-b4a5-9687-7869-504030201000",
  "frame_id": "f0e1d2c3-b4a5-9687-7869-504030201000:00042",
  "experiment_id": null,
  "source": "android_edge",
  "device_id": "auriga-edge-07",
  "input_summary": {
    "content_type": "image/jpeg",
    "size_bytes": 307200,
    "shape": [480, 640, 3],
    "hash": "sha256:abc123...",
    "sample_preview": "640x480 RGB frame, outdoor scene, avg_brightness=0.54"
  },
  "output_summary": {
    "content_type": "application/x-auriga-depth-map",
    "size_bytes": 1228800,
    "shape": [480, 640],
    "hash": "sha256:def456...",
    "sample_preview": "float32 depth map, min=0.8m, max=18.4m, median=4.2m"
  },
  "confidence": {
    "primary_score": 0.91,
    "method": "calibrated_probability",
    "threshold": 0.75,
    "below_threshold": false
  },
  "processing_time_ms": 47.3,
  "memory_peak_mb": 182.1,
  "validation_status": "SELF_VALIDATED",
  "error": null,
  "recommended_actions": [],
  "corrects_entry_id": null,
  "correction_attempt": null,
  "metadata": {}
}
```

### Example 2: Self-Correction Attempt

```json
{
  "schema_version": "1.0.0",
  "log_entry_id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "entry_type": "CORRECTION_ATTEMPT",
  "timestamp": "2025-09-12T14:23:02.901Z",
  "module_name": "depth_estimator",
  "module_version": "2.1.4",
  "phase_id": "phase_2_inference",
  "run_id": "f0e1d2c3-b4a5-9687-7869-504030201000",
  "frame_id": "f0e1d2c3-b4a5-9687-7869-504030201000:00043",
  "source": "android_edge",
  "device_id": "auriga-edge-07",
  "confidence": {
    "primary_score": 0.41,
    "method": "calibrated_probability",
    "threshold": 0.75,
    "below_threshold": true
  },
  "processing_time_ms": 51.2,
  "validation_status": "SELF_CORRECTED",
  "error": {
    "severity": "MEDIUM",
    "category": "MODEL_ERROR",
    "code": "ME-0012",
    "message": "Depth estimate below confidence threshold; re-ran with enhanced preprocessing.",
    "is_transient": true
  },
  "recommended_actions": [
    {
      "action_type": "NO_ACTION",
      "description": "Correction succeeded on attempt 1; continue pipeline.",
      "automated": true,
      "priority": 1
    }
  ],
  "corrects_entry_id": "a1b2c3d4-e5f6-7890-abcd-000000000001",
  "correction_attempt": 1,
  "metadata": { "preprocessing_applied": "contrast_enhancement_v2" }
}
```

### Example 3: Escalation Request

```json
{
  "schema_version": "1.0.0",
  "log_entry_id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
  "entry_type": "ESCALATION_REQUEST",
  "timestamp": "2025-09-12T14:23:09.100Z",
  "module_name": "depth_estimator",
  "module_version": "2.1.4",
  "phase_id": "phase_2_inference",
  "run_id": "f0e1d2c3-b4a5-9687-7869-504030201000",
  "frame_id": "f0e1d2c3-b4a5-9687-7869-504030201000:00044",
  "source": "android_edge",
  "device_id": "auriga-edge-07",
  "validation_status": "ESCALATED",
  "error": {
    "severity": "HIGH",
    "category": "MODEL_ERROR",
    "code": "ME-0015",
    "message": "Depth estimator failed self-correction after 3 attempts. Confidence remains below threshold.",
    "affected_frames": ["...:00044"],
    "is_transient": false
  },
  "recommended_actions": [
    {
      "action_type": "HALT_PIPELINE",
      "description": "Block frame 00044 and all dependent downstream modules.",
      "automated": true,
      "priority": 1
    },
    {
      "action_type": "ALERT_HUMAN",
      "description": "Assign to depth_estimator module owner for manual review.",
      "automated": true,
      "priority": 2
    }
  ],
  "corrects_entry_id": "previous-entry-uuid",
  "correction_attempt": 3,
  "metadata": {
    "correction_history": ["entry-uuid-attempt-1", "entry-uuid-attempt-2", "entry-uuid-attempt-3"]
  }
}
```

---

## 11. Rejection Record Format

When the Log Collector or Sync Gateway rejects a malformed entry, a rejection record is created (it is never silently dropped):

```json
{
  "schema_version": "1.0.0",
  "log_entry_id": "<new-uuid>",
  "entry_type": "VALIDATION",
  "timestamp": "<now-utc>",
  "module_name": "__log_collector__",
  "module_version": "1.0.0",
  "phase_id": "unknown",
  "run_id": "unknown",
  "frame_id": "unknown",
  "validation_status": "HUMAN_REJECTED",
  "error": {
    "severity": "MEDIUM",
    "category": "DATA_ERROR",
    "code": "DE-0001",
    "message": "Schema validation failed",
    "detail": "<JSON Schema validation error detail>"
  },
  "metadata": {
    "rejected_raw_entry": "<original malformed entry, truncated to 2KB>"
  }
}
```
