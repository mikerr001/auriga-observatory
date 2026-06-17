# Auriga Observatory — Human Validation Template

> **Version:** 1.0.0
> **Status:** Active — v1.0.0 (Human Validation Checklist approved 2026-06-16)

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Who Performs Human Validation](#2-who-performs-human-validation)
3. [Escalation Queue Workflow](#3-escalation-queue-workflow)
4. [Reviewer Onboarding Requirements](#4-reviewer-onboarding-requirements)
5. [Review Procedure — Step by Step](#5-review-procedure--step-by-step)
6. [Decision Framework](#6-decision-framework)
7. [SLA Policy](#7-sla-policy)
8. [Safety Incident Review Protocol](#8-safety-incident-review-protocol)
9. [Phase Gate Human Sign-Off Template](#9-phase-gate-human-sign-off-template)
10. [Annotation & Labelling Review Template](#10-annotation--labelling-review-template)
11. [Reviewer Fatigue Management](#11-reviewer-fatigue-management)
12. [Escalation Audit Trail](#12-escalation-audit-trail)

---

## 1. Purpose

This document defines the complete workflow for human validation within the Auriga Observatory. Human validation occurs when:

- An AI agent exhausts self-correction attempts and escalates.
- A CRITICAL or HIGH severity error requires mandatory human review.
- A phase gate requires human sign-off as an exit criterion.
- A safety incident requires dual human sign-off.
- A research debt item requires a formal decision.
- A regression test failure cannot be resolved by automated means.

Human validators are the final authority in the Auriga reliability chain. Their decisions are recorded immutably and cannot be silently overridden by agents.

---

## 2. Who Performs Human Validation

| Role | Responsibilities | Permitted Decisions |
|------|-----------------|---------------------|
| `validator` | Review escalated agent failures; approve/reject specific outputs | APPROVE, REJECT, DEFER individual output reviews |
| `phase_admin` | Review phase gate criteria; manage research debt | APPROVE/REJECT phase gates; DEFER/WAIVE research debt; approve overrides |
| `safety_officer` | Review all safety violations; co-sign critical decisions | APPROVE/REJECT safety incidents; co-sign override requests |
| `admin` | All of the above; configuration changes | All permissions |

### Assignment Protocol

Escalated issues are assigned using the following priority:
1. **Module owner** — the engineer responsible for the flagged module (fastest, most context).
2. **Phase admin** — if module owner is unavailable or conflict of interest.
3. **On-call validator** — round-robin if neither above is available within 30 minutes.

Assignment is tracked in the escalation record. Reassignment must be logged with reason.

---

## 3. Escalation Queue Workflow

```
Agent emits ESCALATION_REQUEST log entry
              │
              ▼
Human Escalation Queue receives entry
  - Assigns reviewer (module owner → phase_admin → on-call)
  - Starts SLA timer
  - Sends notification (email/Slack/PagerDuty based on severity)
              │
              ▼
Reviewer opens escalation in Observatory interface
  - Views: original output, all correction attempt logs, error codes, frame context
              │
              ▼
Reviewer completes Human Validation Report (see VALIDATION_REPORT_TEMPLATE.md §4)
              │
              ├─► APPROVE → agent unblocked; downstream modules resume
              │
              ├─► REJECT → failure analysis required (see FAILURE_ANALYSIS_GUIDE.md)
              │              pipeline blocked; model rollback considered
              │
              ├─► DEFER → issue reassigned with new deadline; pipeline remains blocked
              │
              └─► ESCALATE_FURTHER → safety officer / admin brought in
              │
              ▼
Escalation Response logged (entry_type = ESCALATION_RESPONSE)
SLA timer stopped
Queue item closed
```

---

## 4. Reviewer Onboarding Requirements

Before a user may serve as a reviewer in the Human Escalation Queue, they must complete:

- [ ] **Observatory Orientation** — Read all 10 Observatory documents.
- [ ] **Error Classification Quiz** — Score ≥ 80% on the error code and severity quiz (administered by Observatory admin).
- [ ] **Calibration Review** — Independently review 10 pre-labelled escalation cases and match the "ground truth" decision on ≥ 8 of them.
- [ ] **Safety Protocol Briefing** — Attend or watch the safety incident review briefing with a `safety_officer`.
- [ ] **Shadow Review** — Observe 3 live escalation reviews alongside an experienced reviewer.
- [ ] **Role Assignment** — `admin` grants reviewer role in the Observatory system.

Recertification required annually, or after any major Observatory schema version change.

---

## 5. Review Procedure — Step by Step

### Step 1: Acknowledge and Open (within 15 minutes of assignment)

- Log into the Observatory.
- Open the escalation from the Human Escalation Queue.
- Click "Acknowledge" — this stops the notification clock and records `acknowledged_at`.
- Confirm you do not have a conflict of interest (e.g. you authored the failing module). If conflict exists, reassign immediately.

### Step 2: Context Review (do not skip any step)

```
□ Read the escalation summary: module, error code, severity, affected frame(s)
□ Read the agent's original output_summary
□ Read the confidence estimate and threshold
□ Review all correction attempt log entries (entry_type = CORRECTION_ATTEMPT)
□ Review the error record: code, category, message, detail
□ Review the recommended_actions list from the agent
□ Read the last 5 log entries for this module BEFORE the escalation (context window)
□ Check the module's open research debt items
□ Check the last regression run result for this module
□ If SAFETY_VIOLATION: immediately notify safety_officer — do not proceed alone
```

### Step 3: Reproduce if Possible

If the issue is reproducible:
- Re-run the affected frame through the module in a staging environment.
- Compare new output to the escalated output.
- Record reproducibility status in the Human Validation Report.

### Step 4: Decide

Apply the Decision Framework (§6). Record full reasoning — minimum 50 words.

### Step 5: Submit

- Complete the Human Validation Report template (VALIDATION_REPORT_TEMPLATE.md §4).
- Submit via the Observatory interface.
- Observatory automatically:
  - Creates an `ESCALATION_RESPONSE` log entry
  - Unblocks or keeps blocked the downstream pipeline
  - Closes the queue item and records SLA compliance
  - Notifies the module owner of the decision

### Step 6: Follow-up

If decision was REJECT or ESCALATE_FURTHER:
- Verify that a failure analysis has been initiated within 24 hours.
- Check back on research debt items created from your review.

---

## 6. Decision Framework

### APPROVE — when all of the following are true:

- The output, while below threshold, is plausibly correct given the frame context.
- The error is transient and unlikely to recur systematically.
- No safety implication exists.
- Downstream modules can handle the flagged output safely.
- You would be comfortable with this output appearing in a production run report.

### REJECT — when any of the following is true:

- The output is clearly incorrect (verifiable by inspection).
- The error code indicates a systematic problem (not transient).
- Safety implications exist that make downstream use unsafe.
- The self-correction attempts reveal a worsening trend (not random noise).
- A second reviewer (informal check) agrees the output is invalid.

### DEFER — when:

- You need domain expertise you don't have (document what expertise is needed).
- The issue requires a team discussion (document what discussion is needed).
- New information is expected that will resolve ambiguity (document what and when).

**Defer deadline must be set when deferring.** Deferral without a deadline is not permitted.

### ESCALATE_FURTHER — when:

- Safety implications require a `safety_officer` that hasn't been involved.
- The decision has system-wide implications beyond a single module.
- The decision requires a policy change.

---

## 7. SLA Policy

| Severity | Acknowledgement | Decision | Breach Escalation |
|----------|-----------------|----------|-------------------|
| CRITICAL | 15 minutes | 1 hour | → Team lead + safety_officer immediately |
| HIGH | 30 minutes | 4 hours | → Phase admin |
| MEDIUM | 2 hours | 24 hours | → Module owner follow-up |
| LOW | 8 hours | 72 hours | → Logged; no active escalation |

### SLA Breach Handling

When an SLA is breached:
1. The Observatory automatically creates a new escalation targeting the next role in the chain.
2. The original reviewer receives a breach notification.
3. The breach is recorded in the escalation audit trail.
4. Repeated SLA breaches by a reviewer trigger a capacity review conversation (not automated — a human conversation).

---

## 8. Safety Incident Review Protocol

Safety incidents (`SV-*` error codes, or any CRITICAL entry) require a distinct, stricter review process.

### 8.1 Immediate Actions (within 15 minutes)

- [ ] Pipeline halted (automated — verify in Phase Status Dashboard)
- [ ] Affected run flagged `safety_isolated = true` (automated — verify)
- [ ] Safety officer notified (automated — verify receipt)
- [ ] Primary reviewer acknowledged escalation

### 8.2 Safety Review Meeting

For any CRITICAL safety incident:
- A synchronous meeting is required (not async review) within 1 hour.
- Attendees: module owner, phase admin, safety officer, one independent reviewer.
- Meeting is recorded and a summary is appended to the incident record.

### 8.3 Dual Sign-Off

Two independent reviewers — one of whom must be a `safety_officer` — must each:
1. Complete a separate Human Validation Report.
2. Independently reach the same decision (APPROVE or REJECT).
3. If they disagree: escalate to `admin` for tie-breaking.

### 8.4 Closure Requirements

A safety incident cannot be closed without:
- [ ] Root cause identified (using FAILURE_ANALYSIS_GUIDE.md)
- [ ] Corrective action taken or formally deferred with justification
- [ ] Retrospective scheduled (due within 5 business days)
- [ ] Dual sign-off from two authorized reviewers
- [ ] Research debt item created for any deferred corrective action

---

## 9. Phase Gate Human Sign-Off Template

```
═══════════════════════════════════════════════════════════
PHASE GATE HUMAN SIGN-OFF
═══════════════════════════════════════════════════════════

Phase ID:               [phase_id]
Phase Name:             [name]
Evaluation Date:        [YYYY-MM-DD]
Sign-Off Type:          PHASE_OWNER | SAFETY_OFFICER | ADMIN_OVERRIDE

Reviewer Name:          [Full name]
Reviewer ID:            [user_id]
Reviewer Role:          [role]

CRITERIA REVIEWED
─────────────────
I confirm I have reviewed the Phase Gate Validation Report (ID: [report_id]) and:

  □ All blocking exit criteria are PASSED (or formally overridden with justification)
  □ All research debt items are reviewed and dispositioned (RESOLVE / DEFER / WAIVE)
  □ No unresolved CRITICAL escalations exist
  □ Regression suite has been run and PASSED (or failure formally accepted)
  □ Safety officer has reviewed and approved (if any SV-* errors occurred)
  □ All required experiments have concluded before this gate

DECISION
────────
Decision:               APPROVE PHASE GATE | REJECT PHASE GATE | APPROVE WITH OVERRIDE

If OVERRIDE:
Criteria overridden:    [List criterion IDs]
Justification:          [Minimum 100 words]
Additional monitoring:  [What extra monitoring will be applied in the next phase]

SIGN-OFF
────────
Signed by:              [Full name] — [Role] — [YYYY-MM-DD HH:MM UTC]

For safety officer co-sign (if required):
Co-signed by:           [Full name] — safety_officer — [YYYY-MM-DD HH:MM UTC]

═══════════════════════════════════════════════════════════
```

---

## 10. Annotation & Labelling Review Template

When a human reviewer is reviewing ground truth labels (e.g. for the golden dataset):

```
═══════════════════════════════════════════════════════════
ANNOTATION REVIEW RECORD
═══════════════════════════════════════════════════════════

Review ID:              [UUID]
Reviewer:               [user_id]
Date:                   [YYYY-MM-DD]
Dataset ID:             [golden_dataset_uuid]
Dataset Version:        [semver]
Frame ID(s) Reviewed:   [comma-separated or "batch: [n] frames"]

REVIEW METHOD
─────────────
Independent review:     YES | NO  (Did you review without seeing the original label?)
Reference material:     [Domain standard, specification, or N/A]
Ambiguous cases:        [count]

RESULTS
───────
Total frames reviewed:  [n]
Labels confirmed:       [n] ([x]%)
Labels corrected:       [n] ([x]%)
Labels marked ambiguous:[n] ([x]%)

Corrections Detail:
Frame ID       | Original Label | Corrected Label | Reason
───────────────┼────────────────┼─────────────────┼───────────────────────
[frame_id]     | [original]     | [corrected]     | [reason]

RECOMMENDATION
──────────────
Dataset update needed:  YES | NO
If YES, update type:    MINOR (add/correct) | MAJOR (systematic relabelling)
Estimated effort:       [hours or days]

Signed by:              [Full name] — [Role] — [YYYY-MM-DD]

═══════════════════════════════════════════════════════════
```

---

## 11. Reviewer Fatigue Management

Human reviewers are a finite resource. The following rules protect review quality:

| Rule | Policy |
|------|--------|
| Daily CRITICAL review cap | No reviewer handles > 5 CRITICAL reviews per day without a break |
| Consecutive review limit | No reviewer handles > 3 consecutive reviews without a 15-minute break |
| Safety incident saturation | After 2 safety incident reviews in a day, a fresh reviewer is assigned for subsequent ones |
| Out-of-hours CRITICAL policy | On-call reviewer for CRITICAL only; HIGH+ waits for next business day unless `block_on_escalation = true` |
| Calibration check | Monthly: each active reviewer re-reviews 5 pre-labelled cases to check for drift in decision quality |

Reviewer fatigue indicators (tracked by Observatory):
- Increasing decision time per review
- Increasing DEFER decisions without resolution
- SLA breach frequency rising
- Calibration accuracy dropping below 80%

When fatigue is detected: Observatory notifies `phase_admin` to adjust reviewer assignments. This is a human conversation, not an automated override.

---

## 12. Escalation Audit Trail

Every escalation produces a complete, immutable audit trail in the Central Log Store:

| Event | Log Entry Type | Fields |
|-------|---------------|--------|
| Agent escalates | `ESCALATION_REQUEST` | `validation_status = ESCALATED`, `error`, `corrects_entry_id` |
| Queue assignment | `CONFIG_CHANGE` | `metadata.assigned_to`, `metadata.sla_deadline` |
| Reviewer acknowledges | `VALIDATION` | `metadata.event = ACKNOWLEDGED`, `metadata.acknowledged_at` |
| Reviewer submits decision | `ESCALATION_RESPONSE` | `validation_status = HUMAN_APPROVED | HUMAN_REJECTED`, full report |
| SLA breach | `VALIDATION` | `error.code = IE-0006` equivalent for SLA breach |
| Reassignment | `CONFIG_CHANGE` | `metadata.reassigned_from`, `metadata.reassigned_to`, `metadata.reason` |

The audit trail is complete if and only if all entries above are present for every escalation. Incomplete audit trails are flagged by the Observatory in the nightly integrity check.
