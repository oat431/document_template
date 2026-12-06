---
title: "B2 Project Plan"
document_type: Kit Template
kit_chapter: B2
from_tier: 3
owner_persona: project-manager
reviewer_persona: [product-manager]
reads: [B1-Product-Brief, SRS-00-Overview]
expands_into: [Project-Management-Plan, Project-Schedule, Milestone-List, RACI-Matrix, Team-Charter, Risk-Register, Risk-Analysis-Results, Cost-Estimates, Basis-of-Estimates, Communications-Management-Plan, Work-Performance-Reports, Quality-Management-Plan, Quality-Metrics, SQAP, Schedule-Forecasts, Cost-Forecasts, Risk-Report, Stakeholder-Engagement-Plan, Resource-Requirements, Risk-Management-Plan, Activity-List, Team-Assignments, Issue-Log, Meeting-Minutes, Work-Performance-Data, Work-Performance-Information]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, b2, project-plan]
---

# B2 · Project Plan — [Project Name]

> **Owner:** [[R02-Project-Manager|project-manager]] · **Reviewers:** [[R01-Product-Manager|product-manager]] · **From tier:** T3 `client` · T4 all (product/internal: §1, §3, §7 only) · T5 all sections
> **ISO 29110:** Project Plan + Progress Status Record
> **Rule:** status, issues, meetings and task assignments live in the **tracker**. This file holds the plan and milestone summaries.

## 1. Plan overview and milestones

- **Delivery approach:** [iterative / phased / fixed-scope], [sprint or cycle length]
- **Start:** [YYYY-MM-DD] · **Target release:** [YYYY-MM-DD]

| Milestone | Deliverables | Exit criteria | Target date | Status |
|---|---|---|---|---|
| M1 [name] | [chapter / feature list] | [how we know it is done] | [YYYY-MM-DD] | [planned / done] |

*Expands into:* [[Project-Management-Plan]], [[Project-Schedule]], [[Milestone-List]]

## 2. Roles and working agreement · T4+ `client` · T5+ all

| Area | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Requirements (S1) | [persona / person] | [ ] | [ ] | [ ] |
| Design (S2) | [ ] | [ ] | [ ] | [ ] |
| Release (O1) | [ ] | [ ] | [ ] | [ ] |

**Working agreement:** [hours, response time, decision rule, how agents hand off]

*Expands into:* [[RACI-Matrix]], [[Team-Charter]]

## 3. Risks · T4+

| ID | Risk | Probability | Impact | Owner | Response | Status |
|---|---|---|---|---|---|---|
| R-01 | [risk] | [H/M/L] | [H/M/L] | [owner] | [avoid / reduce / accept: action] | [open] |

*Expands into:* [[Risk-Register]], [[Risk-Analysis-Results]]

## 4. Estimates and budget · T4+ `client`

| Item | Estimate (effort / cost) | Basis | Confidence |
|---|---|---|---|
| [milestone or feature] | [days / amount] | [analogy / bottom-up] | [H/M/L] |

**Payment milestones:** see [[B3-Agreements]] §1.

*Expands into:* [[Cost-Estimates]], [[Basis-of-Estimates]]

## 5. Communication and status cadence · T4+ `client` · T5+ all

| What | Audience | Channel | Frequency |
|---|---|---|---|
| Status report | [sponsor / client] | [email / meeting] | [weekly] |
| Demo | [stakeholders] | [meeting] | [per milestone] |

*Expands into:* [[Communications-Management-Plan]], [[Work-Performance-Reports]]

## 6. Quality approach · T4+ `client` · T5+ all

- **Definition of done:** see [[SRS-00-Overview]] §5
- **Reviews:** [code review rule, design review trigger]
- **Quality gates:** [CI checks that block release]
- **Quality metrics:** [defect escape rate, coverage target, …]

*Expands into:* [[Quality-Management-Plan]], [[Quality-Metrics]], [[SQAP]]

## 7. Project records → tracker

| Record | Lives in | Link |
|---|---|---|
| Tasks and assignments | [GitHub Projects / Jira] | [URL] |
| Issues | [tracker] | [URL] |
| Meeting notes | [tracker / wiki] | [URL] |
| Work-performance data | [tracker dashboards] | [URL] |

*Expands into (if a tracker is not available):* [[Activity-List]], [[Team-Assignments]], [[Issue-Log]], [[Meeting-Minutes]], [[Work-Performance-Data]], [[Work-Performance-Information]]

## 8. Forecasts and risk report · T5+

| Date | Schedule forecast | Cost forecast | Top risks | Notes |
|---|---|---|---|---|
| [YYYY-MM-DD] | [on track / +N days] | [on budget / +N] | [R-xx] | [ ] |

*Expands into:* [[Schedule-Forecasts]], [[Cost-Forecasts]], [[Risk-Report]]

## 9. Stakeholder engagement, resources, risk process · T5+

- **Engagement:** [stakeholder → current vs desired engagement → action]
- **Resources needed:** [people, environments, licences]
- **Risk process:** [how often risks are reviewed, escalation threshold]

*Expands into:* [[Stakeholder-Engagement-Plan]], [[Resource-Requirements]], [[Risk-Management-Plan]]

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [Draft] | [name / persona] | [summary] |
