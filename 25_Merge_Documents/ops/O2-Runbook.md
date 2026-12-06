---
title: "O2 Runbook"
document_type: Kit Template
kit_chapter: O2
from_tier: 3
owner_persona: site-reliability-engineer
reviewer_persona: [devops-engineer]
reads: [SDD-00-Overview, SRS-00-Overview, B4-Privacy-and-Compliance]
expands_into: [Operations-Manual-Runbook, Backup-Recovery-Plan, Database-Operational-Runbook, Incident-Management-Process, Incident-Response-Plan, Incident-Problem-Reports, Data-Breach-Response-Plan, Monitoring-Dashboard-Spec, Maintenance-Plan, SLO-SLI-Definitions, SLA, SLA-Compliance-Report, Operational-KPIs-Report, Capacity-Plan, Capacity-Plan-Data, Disaster-Recovery-Plan, High-Availability-DR-Configuration, RCA-Reports]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, o2, runbook, operations]
---

# O2 · Runbook — [Project Name]

> **Owner:** [[R16-Site-Reliability-Engineer|site-reliability-engineer]] · **Reviewers:** [[R15-DevOps-Engineer|devops-engineer]] · **From tier:** T3 · **ISO 29110:** Product Operation Guide + Maintenance Documentation
> Written for whoever is on call at 3 a.m., human or agent. Commands, not prose.

## 1. Service overview and how to operate

| Item | Value |
|---|---|
| Service URLs | [prod / staging] |
| Dashboards | [link] |
| Logs | [where, how to query] |
| Access | [how to get prod access — see [[SEC-00-Overview]]] |

| Task | Command / steps |
|---|---|
| Restart service | [ ] |
| Check health | [ ] |
| Scale up | [ ] |
| Run one-off job | [ ] |

*Expands into:* [[Operations-Manual-Runbook]]

## 2. Backup and restore

| What | Frequency | Retention | Where | Restore steps | Last restore test |
|---|---|---|---|---|---|
| Database | [daily] | [N days] | [ ] | [steps] | [YYYY-MM-DD] |

*Expands into:* [[Backup-Recovery-Plan]], [[Database-Operational-Runbook]]

## 3. Incident handling · T4+

| Severity | Example | Response time | Who is paged | Communication |
|---|---|---|---|---|
| SEV1 | [service down / data breach] | [N min] | [ ] | [status page, client] |
| SEV2 | [major feature broken] | [ ] | [ ] | [ ] |

**Steps:** detect → acknowledge → mitigate → communicate → resolve → write a post-incident note (tracker, label `incident`)

*Expands into:* [[Incident-Management-Process]], [[Incident-Response-Plan]], [[Incident-Problem-Reports]]

## 4. Personal-data breach response · T4+

1. Contain: [steps]
2. Assess risk to individuals: [who decides]
3. **Notify the PDPC within 72 hours** if there is a risk to individuals' rights. Also notify the individuals if the risk is high. Client contract terms: [[B3-Agreements]]
4. Record in [[B4-Privacy-and-Compliance]] §7 and the tracker

*Expands into:* [[Data-Breach-Response-Plan]]

## 5. Monitoring and alerts · T4+

| Signal | Threshold | Alert channel | Runbook step |
|---|---|---|---|
| Error rate | [> N %] | [ ] | §1 |
| Latency p95 | [> N ms] | [ ] | [ ] |
| Disk / DB size | [> N %] | [ ] | [ ] |
| Certificate expiry | [< N days] | [ ] | §6 |

*Expands into:* [[Monitoring-Dashboard-Spec]]

## 6. Routine maintenance · T4+

| Task | Frequency | Owner |
|---|---|---|
| Dependency updates | [weekly] | [ ] |
| OS / runtime patching | [ ] | [ ] |
| Certificate renewal | [auto / manual] | [ ] |
| Access review | [quarterly] | [ ] |

*Expands into:* [[Maintenance-Plan]]

## 7. SLO / SLI / SLA · T5+

| SLI | SLO | SLA (external, if any) | Report |
|---|---|---|---|
| [availability] | [N %] | [N % with credits] | [monthly link] |

*Expands into:* [[SLO-SLI-Definitions]], [[SLA]], [[SLA-Compliance-Report]], [[Operational-KPIs-Report]]

## 8. Capacity · T5+

| Resource | Current | Growth | Limit reached at | Plan |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

*Expands into:* [[Capacity-Plan]], [[Capacity-Plan-Data]]

## 9. Disaster recovery and high availability · T5+

| Scenario | RPO | RTO | Strategy | Last drill |
|---|---|---|---|---|
| [region outage] | [ ] | [ ] | [ ] | [YYYY-MM-DD] |

*Expands into:* [[Disaster-Recovery-Plan]], [[High-Availability-DR-Configuration]]

## 10. Root-cause analysis · T5+

| Incident | Date | Root cause | Actions | Status |
|---|---|---|---|---|
| [INC-nn] | [YYYY-MM-DD] | [ ] | [tracker links] | [ ] |

*Expands into:* [[RCA-Reports]]
