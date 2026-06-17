# Auriga Observatory — Failure Analysis Guide

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [When to Conduct a Failure Analysis](#2-when-to-conduct-a-failure-analysis)
3. [Failure Analysis Severity Rules](#3-failure-analysis-severity-rules)
4. [Root Cause Analysis Framework](#4-root-cause-analysis-framework)
5. [Five Whys Template](#5-five-whys-template)
6. [Failure Classification Taxonomy](#6-failure-classification-taxonomy)
7. [Post-Mortem Report Template](#7-post-mortem-report-template)
8. [Corrective & Preventive Actions (CAPA)](#8-corrective--preventive-actions-capa)
9. [Safety Incident Post-Mortem Requirements](#9-safety-incident-post-mortem-requirements)
10. [Failure Pattern Registry](#10-failure-pattern-registry)
11. [Retrospective Meeting Guide](#11-retrospective-meeting-guide)

---

## 1. Purpose

The Failure Analysis Guide provides the structured methodology for investigating, documenting, and resolving failures in the Auriga ecosystem. It ensures that:

- Every significant failure has a documented root cause (not just a symptom).
- Corrective and preventive actions are tracked to completion.
- Failure patterns are recognised across incidents so systemic issues surface.
- The team learns from failures without blame, and the Observatory improves as a result.

A failure analysis is not a blame document. It is a system reliability tool.

---

## 2. When to Conduct a Failure Analysis

| Trigger | Analysis Type | Required Within |
|---------|--------------|-----------------|
| CRITICAL severity error | Full Post-Mortem | 24 hours (draft), 5 business days (final) |
| Safety incident (SV-*) | Full Post-Mortem + Safety Review | 24 hours (draft), 5 business days (final) |
| Human reviewer rejected output | Standard Root Cause Analysis | 48 hours |
| Regression test failure (new regression) | Standard Root Cause Analysis | 48 hours |
| Phase gate BLOCKED | Lightweight 5-Whys | Before next gate evaluation |
| Repeated MEDIUM errors (≥5 same code, 1 hour) | Lightweight 5-Whys | 72 hours |
| SLA breach (reviewer) | Lightweight 5-Whys | 72 hours |
| Agent heartbeat missing | Standard Root Cause Analysis | 4 hours |

---

## 3. Failure Analysis Severity Rules

### CRITICAL / Safety Incident
- Full Post-Mortem is mandatory (§7).
- Timeline reconstruction is required (minute-by-minute).
- Corrective action plan must be approved by `safety_officer`.
- Retrospective meeting required within 5 business days.
- Observatory configuration review required.

### HIGH
- Standard Root Cause Analysis is required (§4).
- CAPA items must be created and tracked (§8).
- Follow-up regression run required.

### MEDIUM (aggregated)
- Lightweight 5-Whys (§5).
- At minimum one CAPA item.

### LOW (recurring)
- Log pattern in Failure Pattern Registry (§10).
- No immediate CAPA required unless pattern repeats in next 7 days.

---

## 4. Root Cause Analysis Framework

Auriga uses the **Fault Tree Analysis (FTA)** approach combined with the **5 Whys** for all Standard and Full analyses.

### 4.1 The Analysis Hierarchy

```
SYMPTOM (what we observed in logs)
    │
    ▼
PROXIMATE CAUSE (the immediate technical reason for the symptom)
    │
    ▼
CONTRIBUTING FACTORS (conditions that enabled the proximate cause)
    │
    ▼
ROOT CAUSE (the underlying system weakness)
    │
    ▼
CAUSAL CHAIN (how the root cause led to the symptom, step by step)
```

The analysis is only complete when the root cause is at a level where a concrete preventive action can be applied. "Model was wrong" is a proximate cause. "Confidence calibration was not re-validated after training data change" is a root cause.

### 4.2 Root Cause Categories

| Category | Examples | Preventive Action Level |
|----------|---------|------------------------|
| **Process gap** | No validation step existed for this scenario | Add to validation checklist / phase exit criteria |
| **Tooling gap** | Observatory didn't detect this class of failure | Add detection rule to Validation Engine |
| **Knowledge gap** | Team didn't know this failure mode existed | Document in training / add to onboarding |
| **Communication gap** | Module owner not informed of upstream change | Add dependency notification to Observatory |
| **Threshold misconfiguration** | Confidence threshold set incorrectly | Add threshold validation to config pipeline |
| **Data gap** | Golden dataset didn't include this scenario | Add frames to golden dataset |
| **Model limitation** | Model architecture genuinely cannot handle this input | File research debt; consider architectural change |
| **Infrastructure gap** | Android device constraint not anticipated | Update resource budget; add thermal monitoring |

### 4.3 Non-Root-Causes (avoid stopping here)

The following are **not** root causes — they are symptoms or proximate causes:

- "The model was not confident enough."
- "The input was out-of-distribution."
- "The agent failed to self-correct."
- "The threshold was breached."
- "There was a bug in the code."

Push at least 3 more "why" levels deeper after each of these.

---

## 5. Five Whys Template

```
═══════════════════════════════════════════════════════════
FIVE WHYS ANALYSIS
═══════════════════════════════════════════════════════════

Incident ID:            [uuid or escalation_id]
Analyst:                [user_id]
Date:                   [YYYY-MM-DD]
Time budget:            30 minutes (lightweight) | 2 hours (standard)

SYMPTOM
───────
What happened?          [One clear, factual statement of the observed failure]
Error code:             [error.code from log entry]
Severity:               [CRITICAL | HIGH | MEDIUM | LOW]
Affected module:        [module_name v semver]
Affected frames:        [frame_id(s) or "N frames in run [run_id]"]
Log Entry ID(s):        [uuid(s)]

FIVE WHYS
─────────
Why 1: Why did [symptom] happen?
Answer: [factual answer based on log entries]
Evidence: [log entry ID, metric, or observation]

Why 2: Why did [answer to Why 1] happen?
Answer: [factual answer]
Evidence: [log entry ID, metric, or observation]

Why 3: Why did [answer to Why 2] happen?
Answer: [factual answer]
Evidence: [log entry ID, metric, or observation]

Why 4: Why did [answer to Why 3] happen?
Answer: [factual answer]
Evidence: [log entry ID, metric, or observation]

Why 5: Why did [answer to Why 4] happen?
Answer: [ROOT CAUSE — a concrete system weakness]
Evidence: [log entry ID, metric, or observation]

(Add Why 6, 7 if needed — stop only when a concrete preventive action is identifiable)

ROOT CAUSE STATEMENT
────────────────────
Category:               [See §4.2 category]
Root Cause:             [One clear statement of the underlying system weakness]

IMMEDIATE FIX
─────────────
What was done to resolve the immediate failure?
[Description + who did it + when]

PREVENTIVE ACTION
─────────────────
What change will prevent this root cause from causing the same or similar failure?
Action:                 [Concrete action]
Owner:                  [user_id]
Deadline:               [YYYY-MM-DD]
Linked CAPA:            [capa_id]

═══════════════════════════════════════════════════════════
```

---

## 6. Failure Classification Taxonomy

Every failure analysis result is tagged with one or more taxonomy codes for the Failure Pattern Registry (§10).

| Tier 1 | Tier 2 | Tier 3 Examples |
|--------|--------|----------------|
| **Input** | Distribution shift | Lighting change, sensor degradation, weather |
| | Data corruption | Byte-level corruption, partial frame, null input |
| | Label/annotation error | Incorrect ground truth, ambiguous boundary |
| **Model** | Calibration failure | Overconfident, underconfident, temperature drift |
| | Architectural limitation | Cannot handle N objects, scale invariance failure |
| | Weight corruption | Disk corruption, network transfer error |
| | Training distribution mismatch | Synthetic-only training, class imbalance |
| **Infrastructure** | Resource exhaustion | OOM, storage full, CPU thermal throttle |
| | Hardware fault | GPU malfunction, sensor hardware failure |
| | Network/sync failure | Android sync gateway unreachable, clock drift |
| **Configuration** | Threshold error | Wrong confidence threshold, wrong budget |
| | Version mismatch | Model v mismatches config v, schema v mismatch |
| | Missing config | Required config field absent |
| **Process** | Missing validation | No exit criterion for this failure mode |
| | Inadequate dataset | Golden set doesn't cover this scenario |
| | Insufficient monitoring | Metric not being tracked |
| **Human** | Annotation error | Incorrectly labelled frame |
| | Misconfiguration | Wrong value set by human |
| | Communication failure | Change not communicated to downstream owner |
| **Safety** | Near-miss | Unsafe output produced but not acted upon |
| | Unsafe state transition | System moved to unsafe operational state |
| | Override misuse | Safety interlock bypassed without proper authority |

---

## 7. Post-Mortem Report Template

Required for all CRITICAL and safety incident failures.

```
═══════════════════════════════════════════════════════════
AURIGA OBSERVATORY — POST-MORTEM REPORT
═══════════════════════════════════════════════════════════

REPORT METADATA
───────────────
Post-Mortem ID:         [UUID]
Incident ID:            [escalation_id or safety_incident_log_id]
Severity:               [CRITICAL | HIGH]
Report Status:          DRAFT | IN_REVIEW | FINAL
Lead Analyst:           [user_id]
Contributing Analysts:  [user_ids]
Safety Officer:         [user_id] (if applicable)
Draft Submitted:        [YYYY-MM-DD HH:MM UTC]
Final Approved:         [YYYY-MM-DD HH:MM UTC or PENDING]

INCIDENT SUMMARY
────────────────
Title:                  [One-line description of the failure]
Module(s) Affected:     [module_names and versions]
Phase:                  [phase_id]
Run ID:                 [run_id]
Frames Affected:        [count and IDs]
Duration of Impact:     [HH:MM from first occurrence to resolution]
Safety Impact:          YES | NO
  If YES:               [Description of safety implication]
Production Impact:      YES | NO
  If YES:               [Description]

TIMELINE
────────
All times in UTC. Reference log entry IDs for each event.

  Time          | Event                                          | Log Entry ID
  ──────────────┼────────────────────────────────────────────────┼──────────────
  [HH:MM:SS]    | First anomaly detectable in logs               | [uuid]
  [HH:MM:SS]    | Agent self-correction triggered                | [uuid]
  [HH:MM:SS]    | Self-correction exhausted; escalation raised   | [uuid]
  [HH:MM:SS]    | Reviewer acknowledged escalation               | [uuid]
  [HH:MM:SS]    | Pipeline halted (if applicable)                | [uuid]
  [HH:MM:SS]    | Root cause identified                          | —
  [HH:MM:SS]    | Immediate fix applied                          | [uuid]
  [HH:MM:SS]    | Pipeline unblocked / incident resolved         | [uuid]
  [HH:MM:SS]    | Post-mortem initiated                          | —

WHAT HAPPENED (Factual, non-interpretive)
─────────────────────────────────────────
[Clear chronological narrative of what happened, drawn from log entries.
No speculation. No blame. Factual only.]

WHAT WENT WELL
──────────────
[List things that worked correctly: monitoring caught the issue, escalation was fast,
agent self-correction tried appropriately, etc.]

  1. [Item]
  2. [Item]

WHAT WENT WRONG
───────────────
[List things that failed: detection gaps, slow escalation, missing monitoring, etc.]

  1. [Item]
  2. [Item]

ROOT CAUSE ANALYSIS
───────────────────
Method Used:            5 Whys | Fault Tree Analysis | Both
5-Whys Reference:       [5whys_record_id or embedded below]

Root Cause Category:    [See §4.2]
Root Cause Statement:   [One clear statement]

Contributing Factors:
  1. [Factor and evidence]
  2. [Factor and evidence]

Triggering Condition:   [What specific condition triggered this failure at this time?]

CAUSAL CHAIN
────────────
[Step-by-step path from root cause to observed symptom]

1. [Root cause state]
2. [Intermediate step]
3. [Intermediate step]
4. [Proximate cause]
5. [Observed symptom]

CORRECTIVE & PREVENTIVE ACTIONS
────────────────────────────────
See CAPA section (§8) for full detail. Summary below:

  CAPA ID | Priority | Action Summary                    | Owner   | Deadline
  ────────┼──────────┼───────────────────────────────────┼─────────┼──────────
  [id]    | [H/M/L]  | [summary]                         | [user]  | [date]
  [id]    | [H/M/L]  | [summary]                         | [user]  | [date]

FOLLOW-UP REGRESSION
─────────────────────
Regression run required:    YES | NO
Regression run ID:          [uuid or PENDING]
Regression result:          PASSED | FAILED | PENDING

OBSERVATORY IMPROVEMENTS
────────────────────────
(Changes to Observatory configuration, monitoring rules, or documentation)

  1. [Improvement]
  2. [Improvement]

RETROSPECTIVE HELD
──────────────────
Date:                   [YYYY-MM-DD or PENDING]
Attendees:              [user_ids]
Meeting Notes Location: [link or file path]

APPROVALS
─────────
Lead Analyst:           [Name] — [Role] — [Date]
Phase Admin:            [Name] — [Role] — [Date]
Safety Officer:         [Name] — [Role] — [Date] (if safety incident)
Admin:                  [Name] — [Role] — [Date] (if CRITICAL)

═══════════════════════════════════════════════════════════
END OF POST-MORTEM REPORT
═══════════════════════════════════════════════════════════
```

---

## 8. Corrective & Preventive Actions (CAPA)

Every root cause analysis must produce at least one CAPA item.

### 8.1 CAPA Record Schema

```json
{
  "capa_id": "<uuid>",
  "type": "CORRECTIVE | PREVENTIVE",
  "priority": "HIGH | MEDIUM | LOW",
  "title": "Add rain scenario frames to golden dataset",
  "description": "The depth estimator failed on rainy frames because none exist in the golden dataset. Add ≥ 50 real rain frames and ≥ 50 synthetic rain frames.",
  "root_cause_category": "Process gap — Inadequate dataset",
  "linked_post_mortem_id": "<uuid>",
  "linked_research_debt_id": "<uuid or null>",
  "linked_experiment_id": "<uuid or null>",
  "owner": "<user_id>",
  "reviewer": "<user_id>",
  "phase_id": "phase_2_inference",
  "created_at": "2025-09-12T18:00:00Z",
  "deadline": "2025-09-26",
  "state": "OPEN | IN_PROGRESS | COMPLETED | VERIFIED | CLOSED | DEFERRED",
  "completion_evidence": null,
  "verified_by": null,
  "verified_at": null
}
```

### 8.2 CAPA States

```
OPEN → IN_PROGRESS → COMPLETED → VERIFIED → CLOSED
                               │
                               └─ if verification fails → IN_PROGRESS
OPEN → DEFERRED (requires phase_admin approval + new deadline)
```

### 8.3 CAPA Verification Requirements

A CAPA is not VERIFIED until:

| CAPA Type | Verification Evidence |
|-----------|----------------------|
| Dataset update | New golden dataset version approved + regression run using new dataset PASSED |
| Observatory monitoring change | New alert/rule tested against historical data where it would have fired |
| Code/model fix | Regression run PASSED + follow-up run on original failing frames PASSED |
| Process change | Documentation updated + onboarding checklist updated + 2 people confirmed trained |
| Threshold change | Regression run PASSED with new threshold + confidence distribution reviewed |

### 8.4 CAPA Tracking Cadence

- CAPA items are reviewed in weekly research debt review sessions.
- HIGH priority CAPA items overdue by > 3 days trigger automatic escalation to `phase_admin`.
- A phase gate cannot PASS if any HIGH CAPA item linked to that phase is not VERIFIED.

---

## 9. Safety Incident Post-Mortem Requirements

Safety incidents have stricter post-mortem requirements beyond §7:

### Additional Required Sections

**Impact Analysis:**
- Could this failure have caused physical harm, data loss, or irreversible side-effects in production?
- What was the closest real-world outcome (near-miss, no harm, harm occurred)?
- How many frames/users/systems were exposed?

**Safeguard Effectiveness:**
- Did the Observatory detect the issue before it was acted upon? If not, why?
- Did the agent self-validation framework detect the issue? If not, why?
- Did the safety interlock trigger? If not, why?

**Containment:**
- What was done to prevent the unsafe output from being acted upon?
- Was containment successful? Evidence?

**Recurrence Prevention:**
- What systemic change (not just a fix) prevents this class of failure?
- Is this failure mode now covered in the regression golden dataset?
- Is this failure mode now detectable by the Observatory?

### Mandatory CAPA for Safety Incidents

Every safety incident must produce:
1. At least one CAPA of type `PREVENTIVE` addressing the root cause.
2. At least one CAPA addressing Observatory detection (why wasn't this caught earlier?).
3. At least one CAPA updating the golden dataset (if the failure mode wasn't covered).

All safety incident CAPAs are HIGH priority regardless of perceived likelihood of recurrence.

---

## 10. Failure Pattern Registry

The Failure Pattern Registry is a running record of recurring failure modes. Its purpose is to surface systemic problems that individual post-mortems might miss.

### 10.1 Pattern Record Schema

```json
{
  "pattern_id": "<uuid>",
  "pattern_name": "confidence_collapse_on_high_brightness",
  "description": "Depth estimator consistently reports confidence < 0.3 on frames with mean brightness > 0.85.",
  "first_observed": "2025-08-14",
  "last_observed": "2025-09-12",
  "occurrence_count": 7,
  "linked_incident_ids": ["<uuid_1>", "...", "<uuid_7>"],
  "taxonomy_codes": ["Model.Calibration_failure", "Input.Distribution_shift"],
  "root_cause": "Training data contains < 1% high-brightness frames; model not robust to overexposure.",
  "state": "OPEN | UNDER_INVESTIGATION | MITIGATED | CLOSED",
  "mitigation": "Added 200 high-brightness frames to golden dataset; re-calibration experiment running.",
  "linked_experiment_id": "<uuid>",
  "linked_research_debt_id": "<uuid>"
}
```

### 10.2 Pattern Detection Rules

The Observatory automatically creates or updates a pattern record when:
- The same `error.code` is observed in ≥ 3 separate incidents within 30 days.
- The same root cause category appears in ≥ 2 post-mortems within 30 days.
- The synthetic-real gap for the same metric worsens across ≥ 3 consecutive regression runs.

### 10.3 Pattern Review

Failure patterns are reviewed monthly. A pattern remains OPEN until:
- A CAPA addressing the root cause is VERIFIED.
- A regression run confirms the pattern no longer occurs.
- The pattern is formally CLOSED by a `phase_admin`.

---

## 11. Retrospective Meeting Guide

A retrospective meeting is required for CRITICAL incidents and strongly recommended for HIGH incidents with recurring patterns.

### 11.1 Format

Duration: 60 minutes maximum.
Facilitated by: A neutral party (not the module owner or primary analyst).
Tone: Blameless. Focus on system, process, and tooling — not individuals.

### 11.2 Agenda

```
[0:00 – 0:05]  Set the blameless tone (facilitator reads the Auriga reliability charter)
[0:05 – 0:15]  Timeline walkthrough (lead analyst presents the post-mortem timeline)
[0:15 – 0:25]  What went well (everyone contributes; facilitator records)
[0:25 – 0:40]  What went wrong / opportunities to improve (structured discussion)
[0:40 – 0:55]  CAPA review (confirm owners, deadlines, and evidence requirements)
[0:55 – 1:00]  Action items and next steps
```

### 11.3 Output

The retrospective produces:
- A brief meeting summary (≤ 1 page) appended to the post-mortem record.
- Confirmed CAPA owners and deadlines.
- Any new Observatory improvements not captured in the original post-mortem.
- A "lessons learned" summary — 3-5 bullet points suitable for sharing with the broader team.

### 11.4 Blameless Charter (read at start of every retrospective)

> "We believe that engineers are doing the best job they can given the information, tools, time, and resources available at the time of an incident. When failures happen, we look to improve our systems, processes, and tools — not to assign blame to individuals. Our goal is a more reliable Auriga, not a list of culprits."
