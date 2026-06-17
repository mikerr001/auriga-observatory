# Auriga Observatory — Observability Architecture

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)
> **Assumptions:** Multi-phase AI inference pipeline; Android edge nodes that log offline and sync; safety-critical context; greenfield observability stack.

---

## Table of Contents

1. [Purpose & Scope](#1-purpose--scope)
2. [Design Principles](#2-design-principles)
3. [Observatory Components](#3-observatory-components)
4. [Data Flow Architecture](#4-data-flow-architecture)
5. [Agent Self-Validation Framework](#5-agent-self-validation-framework)
6. [Human Escalation Path](#6-human-escalation-path)
7. [Android Edge Logging Subsystem](#7-android-edge-logging-subsystem)
8. [Storage & Retention Policy](#8-storage--retention-policy)
9. [Security & Access Control](#9-security--access-control)
10. [Component Dependency Map](#10-component-dependency-map)
11. [Blind Spots & Mitigations](#11-blind-spots--mitigations)

---

## 1. Purpose & Scope

The **Auriga Observatory** is the centralized transparency and accountability layer for all modules, agents, experiments, and deployments within Project Auriga. It is not a passive log store — it is an active reliability system that:

- Captures structured, queryable telemetry from every agent and pipeline stage.
- Enforces phase gates before progression between development stages.
- Enables AI agents to validate, score, and attempt self-correction of their own outputs.
- Routes unresolvable issues to human reviewers via a structured escalation protocol.
- Tracks research debt, open hypotheses, and experiment outcomes.
- Operates correctly in fully offline Android edge environments.

**Out of scope:** Real-time user-facing dashboards (instrumented separately), source code version control, and CI/CD pipeline orchestration (these integrate with the Observatory but are not part of it).

---

## 2. Design Principles

| Principle | Description |
|-----------|-------------|
| **Append-only logs** | All log entries are immutable once written. Corrections are new entries referencing the original. |
| **Offline-first** | Every component produces valid, complete logs without network access. Sync is eventual. |
| **Schema-first** | All log entries conform to the canonical JSON schema in `LOG_SCHEMA.md`. No free-form logging. |
| **Severity-aware routing** | Error severity determines automated vs. human handling. See `ERROR_CLASSIFICATION_SYSTEM.md`. |
| **Agent accountability** | Every output is attributed to a named agent + version. Anonymous outputs are rejected. |
| **Reversibility** | No Observatory action deletes data. Archival replaces deletion. |
| **Minimal trust assumption** | Agent self-validation results are treated as advisory, not authoritative. |
| **Auditability** | Every validation decision, correction attempt, and escalation has a full chain of custody. |

---

## 3. Observatory Components

```
┌─────────────────────────────────────────────────────────────────┐
│                     AURIGA OBSERVATORY                          │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Log         │  │  Validation  │  │  Phase Gate          │  │
│  │  Collector   │  │  Engine      │  │  Controller          │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                      │              │
│  ┌──────▼─────────────────▼──────────────────────▼───────────┐  │
│  │                   Central Log Store                        │  │
│  │          (Append-only, schema-validated)                   │  │
│  └──────┬─────────────────┬──────────────────────┬───────────┘  │
│         │                 │                      │              │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────────▼───────────┐  │
│  │  Regression  │  │  Experiment  │  │  Human Escalation    │  │
│  │  Test Runner │  │  Tracker     │  │  Queue               │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Performance │  │  Safety      │  │  Android Sync        │  │
│  │  Monitor     │  │  Incident    │  │  Gateway             │  │
│  │              │  │  Reporter    │  │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 3.1 Log Collector
Receives log entries from all agents (server-side and Android edge). Validates schema on ingestion. Rejects malformed entries with a structured rejection record (not silently dropped).

### 3.2 Validation Engine
Runs automated validation rules against log entries and agent outputs. Invokes agent self-validation protocols. Produces `ValidationReport` records. Routes failures by severity.

### 3.3 Phase Gate Controller
Tracks cumulative validation status per phase. Blocks phase progression if exit criteria are unmet. Generates `PhaseStatusReport` on each evaluation.

### 3.4 Central Log Store
Append-only structured store. Primary key: `(run_id, frame_id, module_name, timestamp)`. Supports time-range, module, severity, and phase queries.

### 3.5 Regression Test Runner
Maintains golden datasets per phase and module. Triggered on schema change, model update, or scheduled interval. Compares current vs. baseline outputs. See `REGRESSION_TESTING_PROTOCOL.md`.

### 3.6 Experiment Tracker
Records hypotheses, parameters, outcomes, and research debt items. Linked to log entries by `experiment_id`. See `EXPERIMENT_TRACKING_GUIDE.md`.

### 3.7 Human Escalation Queue
Receives escalated issues that agents could not self-resolve. Assigns to reviewers. Tracks SLA, sign-off status, and resolution. See `HUMAN_VALIDATION_TEMPLATE.md`.

### 3.8 Performance Monitor
Collects processing time, memory, and model metrics per frame and module. Compares against registered baselines. Alerts on degradation. See `PERFORMANCE_MONITORING_GUIDE.md`.

### 3.9 Safety Incident Reporter
Handles CRITICAL and HIGH severity events with additional metadata capture, isolation flags, and mandatory human review. See `ERROR_CLASSIFICATION_SYSTEM.md`.

### 3.10 Android Sync Gateway
Accepts batched log uploads from offline Android edge nodes. Deduplicates by `log_entry_id`. Reconciles out-of-order entries by `timestamp`. Validates schema post-sync.

---

## 4. Data Flow Architecture

### 4.1 Online (Server-Side) Flow

```
Agent produces output
       │
       ▼
Agent runs self-validation (LOG_SCHEMA: validation_status = SELF_VALIDATED | SELF_CORRECTED | ESCALATED)
       │
       ▼
Log entry emitted → Log Collector → Schema validation → Central Log Store
       │
       ├─► Severity < HIGH  → Validation Engine → automated resolution
       │
       └─► Severity ≥ HIGH  → Safety Incident Reporter + Human Escalation Queue
```

### 4.2 Offline Android Flow

```
Agent runs on device (no connectivity)
       │
       ▼
Log entries written to local append-only file: /data/auriga/logs/YYYY-MM-DD.ndjson
       │
       ▼
Device comes online → Android Sync Gateway
       │
       ▼
Deduplication + schema validation + timestamp reconciliation
       │
       ▼
Central Log Store (flagged: source = "android_edge", sync_latency_ms = <measured>)
```

### 4.3 Phase Gate Evaluation Flow

```
All agents complete phase N work
       │
       ▼
Phase Gate Controller aggregates validation statuses for phase N
       │
       ├─► All exit criteria met → PHASE_N_PASSED → unlock Phase N+1
       │
       └─► Exit criteria unmet → PHASE_N_BLOCKED → Human Escalation Queue
```

---

## 5. Agent Self-Validation Framework

Every Auriga agent must implement the three-step self-validation protocol:

### Step 1: Validate
After producing output, the agent runs its own validation checks (confidence threshold, output format, consistency with prior frames, etc.) and emits a log entry with `validation_status = SELF_VALIDATED` or `SELF_FAILED`.

### Step 2: Self-Correct
If `SELF_FAILED`, the agent may attempt up to **3 correction cycles** (configurable per module). Each attempt is logged as a separate entry with `correction_attempt_n` in `metadata`. On success: `SELF_CORRECTED`. On exhaustion: proceed to Step 3.

### Step 3: Escalate
If self-correction is exhausted, the agent emits a final log entry with `validation_status = ESCALATED` and posts a structured `EscalationRequest` to the Human Escalation Queue. The agent must:
- Include the original output, all correction attempt logs, and the failure reason.
- Halt further processing of dependent downstream modules until escalation is resolved (configurable: `block_on_escalation = true|false`).

---

## 6. Human Escalation Path

```
EscalationRequest created
       │
       ▼
Assigned to on-call reviewer (round-robin or by module ownership)
       │
       ▼
Reviewer has [SLA window] to respond:
  - CRITICAL: 1 hour
  - HIGH: 4 hours
  - MEDIUM: 24 hours
  - LOW: 72 hours
       │
       ├─► Reviewer resolves → EscalationResponse logged → downstream unblocked
       │
       └─► SLA breach → escalated to team lead → incident opened
```

See `HUMAN_VALIDATION_TEMPLATE.md` for full reviewer workflow.

---

## 7. Android Edge Logging Subsystem

### 7.1 Local Storage
- Location: `/data/auriga/logs/`
- Format: Newline-delimited JSON (`.ndjson`), one entry per line
- Rotation: New file per UTC day; files older than 30 days compressed to `.ndjson.gz`
- Max storage: 500 MB (configurable). When exceeded: oldest files deleted first, `STORAGE_PRESSURE` warning emitted.

### 7.2 Integrity
- Each file begins with a header line: `{"type":"file_header","date":"YYYY-MM-DD","device_id":"...","schema_version":"1.0.0"}`
- Each entry includes `log_entry_id` (UUID v4) for deduplication on sync
- File-level SHA-256 checksum appended as final line on file close/rotation

### 7.3 Sync Protocol
1. Device connects to network.
2. Android Sync Gateway is contacted via `POST /observatory/sync`.
3. Device uploads file list + checksums. Gateway returns list of already-received `log_entry_id`s.
4. Device uploads only new entries (delta sync).
5. Gateway validates schema, deduplicates, ingests, returns `sync_receipt`.
6. Device marks files as synced (never deleted until 30-day retention expires).

### 7.4 Conflict Handling
- Clock skew: Entries with `timestamp` more than 48 hours in the past are flagged `clock_skew_suspected = true` but still ingested.
- Duplicate entries (same `log_entry_id`): Second occurrence discarded, counter incremented in sync receipt.

---

## 8. Storage & Retention Policy

| Data Type | Hot Storage | Warm Storage | Cold Archive |
|-----------|-------------|--------------|--------------|
| Log entries | 30 days | 1 year | Indefinite |
| Validation reports | 90 days | 2 years | Indefinite |
| Safety incidents | 1 year | Indefinite | — |
| Regression baselines | Current + 5 prior | — | Indefinite |
| Experiment records | Active + 90 days | 3 years | Indefinite |
| Performance baselines | Current + 10 prior | 1 year | Indefinite |

---

## 9. Security & Access Control

| Role | Permissions |
|------|-------------|
| `observer` | Read all logs, reports, and statuses |
| `agent` | Write own log entries only |
| `validator` | Write validation reports; resolve escalations |
| `phase_admin` | Approve/reject phase gate transitions |
| `safety_officer` | Full read; write to safety incident records |
| `admin` | Full access including retention policy changes |

- All write operations are authenticated (API key per agent, OAuth for humans).
- Safety incident records require dual sign-off for modification.
- Log entries are immutable; `admin` can flag for archival, never delete.

---

## 10. Component Dependency Map

```
LOG_SCHEMA.md
    ├── consumed by: Log Collector, Validation Engine, Android Sync Gateway
    ├── referenced by: all other documents
    └── must be updated before: any schema change deployment

ERROR_CLASSIFICATION_SYSTEM.md
    ├── consumed by: Validation Engine, Safety Incident Reporter, Human Escalation Queue
    └── referenced by: FAILURE_ANALYSIS_GUIDE.md, LOG_SCHEMA.md

PHASE_STATUS_TRACKING.md
    └── consumed by: Phase Gate Controller

REGRESSION_TESTING_PROTOCOL.md
    └── consumed by: Regression Test Runner

PERFORMANCE_MONITORING_GUIDE.md
    └── consumed by: Performance Monitor

EXPERIMENT_TRACKING_GUIDE.md
    └── consumed by: Experiment Tracker

HUMAN_VALIDATION_TEMPLATE.md
    └── consumed by: Human Escalation Queue, Phase Gate Controller

FAILURE_ANALYSIS_GUIDE.md
    └── consumed by: Safety Incident Reporter, Human Escalation Queue

VALIDATION_REPORT_TEMPLATE.md
    └── consumed by: Validation Engine, Phase Gate Controller, Human Escalation Queue
```

---

## 11. Blind Spots & Mitigations

| Blind Spot | Risk | Mitigation |
|------------|------|------------|
| Agent self-validation gaming | An agent could always report `SELF_VALIDATED` without actually checking | Cross-validation: second agent or deterministic rule-checker audits 10% of `SELF_VALIDATED` entries |
| Clock skew on Android | Offline device clocks drift; timestamps become unreliable | Log both `device_timestamp` and `sync_ingested_at`; flag drift > 5 min |
| Log store bottleneck | All agents write to one store; high throughput phases may cause backpressure | Queue-backed ingestion (e.g. Kafka/file queue); agents write to local buffer first |
| Silent agent failure | Agent crashes without emitting a log entry | Watchdog process emits `AGENT_HEARTBEAT_MISSING` if no log received within expected interval |
| Schema version drift | Old Android app emits schema v1 logs after server migrates to v2 | Schema registry with backward-compatible versioning; Sync Gateway translates v1 → v2 on ingest |
| Research debt invisibility | Untracked assumptions accumulate silently | Phase gate requires research debt review before PHASE_PASSED status |
| Cascade blocking | One escalated CRITICAL blocks all downstream modules indefinitely | Configurable `block_on_escalation` per dependency; circuit breaker with fallback mode |
| Human reviewer fatigue | Too many LOW escalations dull attention to CRITICAL ones | Automated resolution for LOW/MEDIUM; only HIGH+ reach human queue |
| Synthetic data over-reliance | Models tuned on synthetic pass benchmarks but fail on real data | Mandatory synthetic-vs-real comparison metric in every regression run |
| No audit trail for config changes | Observatory configuration changes are not logged | All config changes treated as log entries with `type = CONFIG_CHANGE` |

---

*Next documents: `LOG_SCHEMA.md` → `ERROR_CLASSIFICATION_SYSTEM.md` → all others.*
