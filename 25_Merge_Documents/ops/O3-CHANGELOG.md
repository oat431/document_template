---
title: "O3 CHANGELOG"
document_type: Kit Template
kit_chapter: O3
from_tier: 3
owner_persona: devops-engineer
reviewer_persona: [project-manager]
reads: [B3-Agreements, SRS-00-Overview]
expands_into: [Change-Request, Requirements-Change-Assessment, Change-Log, Maintenance-Log-Change-History, Change-Requests, Requirements-Change-Log, Modification-Request, Impact-Analysis-Report, Technical-Debt-Register]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, o3, changelog, change-control]
---

# O3 · Change and Maintenance Log — [Project Name]

> **Owner:** [[R15-DevOps-Engineer|devops-engineer]] · **Reviewers:** [[R02-Project-Manager|project-manager]] · **From tier:** T3 · **ISO 29110:** Change Request + Correction Register
> Individual change requests live in the **tracker** (label `[change-request]`). This file holds the policy, the changelog and summaries.

## 1. Change policy

| Step | Who | Rule |
|---|---|---|
| Raise | anyone / client | [tracker issue with template] |
| Assess | [position] | impact on scope, schedule, cost, requirements (§4) |
| Approve | project-manager (scope changes: + product-manager) · `client`: client sponsor | [threshold for client approval / extra cost] |
| Implement | [ ] | update SRS / SDD / tests in the same PR |

*Expands into:* [[Change-Request]], [[Requirements-Change-Assessment]]

## 2. Changelog

Follow Keep a Changelog + SemVer. Newest first.

### [vX.Y.Z] · [YYYY-MM-DD]

- **Added:** [ ]
- **Changed:** [ ]
- **Fixed:** [ ]
- **Removed:** [ ]
- **Security:** [ ]

*Expands into:* [[Change-Log]], [[Maintenance-Log-Change-History]]

## 3. Change requests summary · T4+

| CR ID | Title | Requested by | Affects (F-nn / BR-nn) | Decision | Date | Tracker |
|---|---|---|---|---|---|---|
| CR-[nn] | [ ] | [ ] | [ ] | [approved / rejected / deferred] | [YYYY-MM-DD] | [link] |

*Expands into:* [[Change-Requests]], [[Requirements-Change-Log]], [[Modification-Request]]

## 4. Impact analysis · T4+

For each CR that changes requirements or architecture:

| CR ID | Files to change | Tests affected | Effort | Risk |
|---|---|---|---|---|
| CR-[nn] | [SRS-02, SDD-02, …] | [TC-nn] | [ ] | [H/M/L] |

*Expands into:* [[Impact-Analysis-Report]]

## 5. Technical debt register · T5+

| ID | Debt | Cause | Interest (cost of leaving it) | Plan |
|---|---|---|---|---|
| TD-[nn] | [ ] | [ ] | [ ] | [ ] |

*Expands into:* [[Technical-Debt-Register]]
