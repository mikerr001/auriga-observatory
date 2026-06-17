# Auriga Observatory — Performance Monitoring Guide

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Metrics Catalogue](#2-metrics-catalogue)
3. [Baseline Registration](#3-baseline-registration)
4. [Alert Thresholds](#4-alert-thresholds)
5. [Sampling Strategy](#5-sampling-strategy)
6. [Android Edge Performance Monitoring](#6-android-edge-performance-monitoring)
7. [Performance Benchmarking Procedure](#7-performance-benchmarking-procedure)
8. [Trend Analysis & Degradation Detection](#8-trend-analysis--degradation-detection)
9. [Performance Report Format](#9-performance-report-format)
10. [Integration with Observatory Components](#10-integration-with-observatory-components)

---

## 1. Purpose

The Performance Monitoring Guide defines how the Auriga Observatory collects, stores, analyses, and alerts on computational performance of every module in the pipeline. Performance is a first-class reliability concern: a module that produces correct outputs but takes 10× longer than expected may be unusable in production and masks deeper problems.

This guide covers:
- Which metrics to collect and how.
- How to establish baselines.
- When to alert and at what severity.
- Special considerations for the Android edge environment (power, memory, thermal limits).

---

## 2. Metrics Catalogue

### 2.1 Latency Metrics

| Metric | Unit | Description | Collection Point |
|--------|------|-------------|-----------------|
| `processing_time_ms` | ms | Wall-clock time from first byte of input to last byte of output | Per frame, in every `INFERENCE` log entry |
| `queue_wait_ms` | ms | Time from frame submission to inference start | Per frame, optional |
| `end_to_end_pipeline_ms` | ms | Total time from pipeline input to final module output | Per run, emitted by pipeline orchestrator |
| `p50_latency_ms` | ms | 50th percentile over sliding window | Computed by Performance Monitor |
| `p95_latency_ms` | ms | 95th percentile — primary SLO metric | Computed by Performance Monitor |
| `p99_latency_ms` | ms | 99th percentile — tail latency indicator | Computed by Performance Monitor |

### 2.2 Memory Metrics

| Metric | Unit | Description |
|--------|------|-------------|
| `memory_peak_mb` | MB | Peak RAM used during single-frame inference |
| `memory_rss_mb` | MB | Resident set size of the module process |
| `gpu_memory_mb` | MB | GPU VRAM consumed (server-side only) |
| `heap_allocated_mb` | MB | Heap allocation at inference time |
| `gc_pause_ms` | ms | GC pause during inference, if applicable |

### 2.3 Throughput Metrics

| Metric | Unit | Description |
|--------|------|-------------|
| `frames_per_second` | fps | Sustained throughput over last 60 frames |
| `frames_dropped_rate` | % | Percentage of frames skipped due to resource pressure |
| `pipeline_utilisation` | % | Fraction of time pipeline is actively processing (vs. idle) |

### 2.4 Accuracy-Adjacent Metrics

| Metric | Unit | Description |
|--------|------|-------------|
| `mean_confidence` | [0,1] | Mean primary confidence score over sliding window |
| `low_confidence_rate` | % | Percentage of frames with `confidence.below_threshold = true` |
| `self_correction_rate` | % | Percentage of frames requiring self-correction |
| `escalation_rate` | % | Percentage of frames escalated to human |

### 2.5 Android-Specific Metrics

| Metric | Unit | Description |
|--------|------|-------------|
| `battery_drain_pct_per_100_frames` | % | Battery percentage consumed per 100 frames |
| `cpu_thermal_throttle_events` | count | CPU thermal throttling events during inference |
| `storage_used_mb` | MB | Current log storage used on device |
| `storage_free_mb` | MB | Free storage remaining on device |
| `sync_pending_entries` | count | Unsynced log entries on device |
| `offline_duration_hours` | h | Time since last successful sync |

---

## 3. Baseline Registration

A performance baseline must be registered before a module is promoted to any phase. The baseline captures the expected performance profile under representative conditions.

### 3.1 Baseline Registration Procedure

1. Run the module on the golden dataset (minimum 200 frames).
2. Compute all metrics in §2 over the full run.
3. Register the baseline in the Observatory:

```json
{
  "baseline_id": "<uuid>",
  "module_name": "depth_estimator",
  "module_version": "2.1.4",
  "phase_id": "phase_2_inference",
  "environment": "android_edge",
  "dataset_id": "<golden_dataset_uuid>",
  "registered_at": "2025-09-10T08:00:00Z",
  "registered_by": "<user_id>",
  "metrics": {
    "processing_time_ms": {
      "mean": 47.3,
      "p50": 44.1,
      "p95": 89.1,
      "p99": 142.6,
      "max": 201.3
    },
    "memory_peak_mb": {
      "mean": 182.1,
      "p95": 201.4,
      "max": 224.0
    },
    "frames_per_second": {
      "mean": 21.1,
      "min": 7.2
    },
    "mean_confidence": 0.887,
    "low_confidence_rate": 0.041,
    "battery_drain_pct_per_100_frames": 1.2
  }
}
```

### 3.2 Baseline Requirements

- Minimum 200 frames for statistical validity.
- Frames must include at least 15% edge cases.
- Baseline must be approved by `phase_admin` before use.
- Separate baselines required for server and Android edge environments.

### 3.3 Baseline Staleness

A baseline becomes stale and must be re-registered if:
- The module version changes (major or minor).
- The golden dataset major version changes.
- The hardware profile of the Android edge device changes.
- 90 days have elapsed since registration without re-validation.

---

## 4. Alert Thresholds

Alert thresholds are expressed relative to the registered baseline (`n×` = n times the baseline value).

### 4.1 Latency Alerts

| Condition | Severity | Error Code | Action |
|-----------|----------|------------|--------|
| p95_latency > 2× baseline | MEDIUM | `PD-0001` | Log + flag; continue |
| p95_latency > 5× baseline | HIGH | `PD-0002` | Log + alert module owner; continue with degraded flag |
| Single frame > 10× p99 baseline | HIGH | `PD-0002` | Log + investigate |
| end_to_end_pipeline_ms > SLO | HIGH | `PD-0002` | Alert pipeline owner |

### 4.2 Memory Alerts

| Condition | Severity | Error Code | Action |
|-----------|----------|------------|--------|
| memory_peak > 2× baseline | MEDIUM | `PD-0003` | Log + flag |
| memory_peak > 4× baseline | HIGH | `PD-0004` | Alert; consider halting |
| OOM event | CRITICAL | `ME-0007` | Halt module; escalate |
| storage_free_mb < 100 MB (Android) | HIGH | `IE-0001` | Trigger rotation; alert |
| storage_free_mb < 50 MB (Android) | CRITICAL | `IE-0001` | Emergency rotation; halt logging |

### 4.3 Throughput Alerts

| Condition | Severity | Error Code | Action |
|-----------|----------|------------|--------|
| fps < 50% of baseline | MEDIUM | `PD-0005` | Log + flag |
| frames_dropped_rate > 5% | HIGH | `PD-0005` | Alert + investigate |

### 4.4 Android-Specific Alerts

| Condition | Severity | Error Code | Action |
|-----------|----------|------------|--------|
| battery_drain > 2× baseline | MEDIUM | `PD-0006` | Log + flag |
| battery_drain > 4× baseline | HIGH | `PD-0006` | Alert; recommend thermal check |
| cpu_thermal_throttle_events > 5/min | MEDIUM | `PD-0002` | Flag + note in log |
| offline_duration_hours > 48 | HIGH | `IE-0003` | Alert for device check |

---

## 5. Sampling Strategy

Not every frame requires full performance instrumentation. Sampling reduces overhead while maintaining statistical coverage.

### 5.1 Sampling Rates by Environment

| Environment | Default Sample Rate | During Regression | During Incident |
|-------------|--------------------|--------------------|----------------|
| Server | Every frame | Every frame | Every frame |
| Android edge (online) | Every 10th frame | Every frame | Every frame |
| Android edge (offline, battery > 50%) | Every 10th frame | Every frame | Every frame |
| Android edge (offline, battery 20-50%) | Every 20th frame | Every 5th frame | Every frame |
| Android edge (offline, battery < 20%) | Every 50th frame | Every 20th frame | Every 5th frame |

### 5.2 Forced Sampling

The following always produce a full performance sample regardless of sampling rate:
- First and last frame of every run
- Any frame that triggers an error
- Any frame where output is self-corrected
- Frames in the 95th percentile of latency (retrospectively flagged)

### 5.3 Partial Samples

When battery < 20% on Android, a reduced-field `PERFORMANCE_SAMPLE` entry is emitted:

Required fields only: `processing_time_ms`, `memory_peak_mb`, `battery_drain_pct_per_100_frames`

Omitted to save write cycles: `gpu_memory_mb`, `heap_allocated_mb`, `gc_pause_ms`, `cpu_thermal_throttle_events`

---

## 6. Android Edge Performance Monitoring

### 6.1 Resource Budget

Each Auriga module operating on Android edge must declare a resource budget in its module configuration:

```json
{
  "module_name": "depth_estimator",
  "android_budget": {
    "max_memory_mb": 256,
    "max_processing_time_ms": 200,
    "max_battery_drain_pct_per_100_frames": 3.0,
    "min_free_storage_mb": 100,
    "thermal_throttle_limit_per_min": 10
  }
}
```

Any frame that causes the module to exceed its declared budget emits a `PERFORMANCE_DEGRADATION` entry.

### 6.2 Thermal Management

When `cpu_thermal_throttle_events` exceed the declared limit:
1. The module reduces batch size (if batching is supported) by 50%.
2. A `PD-0006` entry is emitted.
3. If throttling continues, the module enters **cool-down mode**: pauses inference for 30 seconds, then resumes.
4. If 3 cool-down cycles occur within 5 minutes: module halts and emits `HIGH` alert.

### 6.3 Battery-Aware Mode

Battery-aware mode activates when device battery drops below a configured threshold (default: 20%).

In battery-aware mode:
- Inference runs at reduced precision if quantised model is available.
- Sampling rate is reduced (see §5.1).
- Heartbeat interval increased from 60s to 120s.
- Non-critical log fields are compressed to minimum.

---

## 7. Performance Benchmarking Procedure

A performance benchmark differs from a regression test: it is a focused measurement under controlled, reproducible conditions, not a pass/fail gate.

### 7.1 When to Run a Benchmark

- Before registering a new module baseline.
- When a new hardware profile is introduced.
- When evaluating a model architecture change (pre-decision).
- Quarterly for all production modules.

### 7.2 Benchmark Environment Setup

**Server:**
- Dedicated benchmark machine (no other workloads).
- Warm-up: run 20 frames before recording begins.
- Duration: minimum 500 frames recorded.
- Repetitions: 3 independent runs; report mean + std dev.

**Android Edge:**
- Device at 80–100% battery at start.
- Device in airplane mode (no background sync).
- No other apps running (dedicated benchmark APK).
- Warm-up: 10 frames.
- Duration: minimum 200 frames recorded.
- Repetitions: 3 independent runs on same device; 1 run on min-spec and target-spec device each.

### 7.3 Benchmark Report Fields

```json
{
  "benchmark_id": "<uuid>",
  "module_name": "depth_estimator",
  "module_version": "2.1.4",
  "environment": "android_edge",
  "device_spec": "target",
  "run_count": 3,
  "frames_per_run": 200,
  "results": {
    "processing_time_ms": {
      "run1": { "mean": 47.3, "p95": 89.1 },
      "run2": { "mean": 48.1, "p95": 91.3 },
      "run3": { "mean": 46.9, "p95": 87.4 },
      "combined_mean": 47.4,
      "combined_p95": 89.3,
      "std_dev": 0.62
    }
  }
}
```

---

## 8. Trend Analysis & Degradation Detection

### 8.1 Sliding Window Analysis

The Performance Monitor maintains a 60-frame sliding window per module. It computes rolling p95 latency and memory, and compares against the registered baseline.

### 8.2 Trend Detection Rules

| Pattern | Detection Window | Action |
|---------|-----------------|--------|
| Monotonically increasing p95 latency | Last 5 windows | `LOW` alert — possible memory leak |
| p95 crossing 2× baseline for 3+ consecutive windows | — | Escalate from LOW → MEDIUM |
| Sudden spike > 3× baseline for a single frame | — | `MEDIUM` alert immediately |
| Throughput decline > 10% over 1 hour | 1 hour | `LOW` alert |
| Synthetic-real performance gap widening across 3+ runs | — | `MEDIUM` alert + research debt |

### 8.3 Anomaly Isolation

When a performance alert fires, the Observatory automatically attaches:
- The 10 frames preceding the anomaly (log entry IDs).
- The system resource snapshot at time of anomaly.
- The current module configuration hash.

This context is included in the escalation or alert payload.

---

## 9. Performance Report Format

A `PERFORMANCE_SAMPLE` log entry (emitted per frame or per window) contains:

```json
{
  "entry_type": "PERFORMANCE_SAMPLE",
  "module_name": "depth_estimator",
  "frame_id": "...:00042",
  "processing_time_ms": 47.3,
  "memory_peak_mb": 182.1,
  "metadata": {
    "p95_latency_ms_window": 89.1,
    "p95_vs_baseline_ratio": 1.02,
    "mean_confidence_window": 0.887,
    "low_confidence_rate_window": 0.041,
    "frames_per_second_window": 21.1,
    "battery_drain_pct_per_100_frames": 1.2,
    "cpu_thermal_throttle_events": 0,
    "storage_free_mb": 312.4,
    "sync_pending_entries": 47
  }
}
```

---

## 10. Integration with Observatory Components

| Component | How Performance Monitoring Integrates |
|-----------|--------------------------------------|
| Log Collector | Receives `PERFORMANCE_SAMPLE` entries; validates schema |
| Validation Engine | Checks `processing_time_ms` and `memory_peak_mb` against budget in every `INFERENCE` entry |
| Regression Test Runner | Computes all performance metrics against baseline during regression runs |
| Phase Gate Controller | Requires "performance within baseline" as an exit criterion |
| Android Sync Gateway | Aggregates `sync_pending_entries` and `offline_duration_hours` from all devices |
| Experiment Tracker | Links performance regressions to active experiments for root cause correlation |
| Human Escalation Queue | Receives HIGH/CRITICAL performance alerts for review |
