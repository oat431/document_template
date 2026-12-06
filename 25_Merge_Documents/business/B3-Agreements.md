---
title: "B3 Agreements"
document_type: Kit Template
kit_chapter: B3
from_tier: 3
owner_persona: project-manager
reviewer_persona: [compliance-officer]
reads: [B1-Product-Brief, B2-Project-Plan]
expands_into: [Procurement-Statement-of-Work, Bid-Documents, Contract-Agreement, Sourcing-Strategy-Plan]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Signed]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, b3, agreements, sow]
---

# B3 · Agreements — [Project Name]

> **Owner:** [[R02-Project-Manager|project-manager]] · **Reviewers:** [[R13-Privacy-and-Compliance-Officer|compliance-officer]] · **From tier:** T3 `client` (§1) · T4 `client` (§1–3) · T4 any context that depends on paid SaaS (§3)
> **Two directions:** §1–2 = we are the **supplier** (software-house work). §3 = we are the **buyer** (SaaS and vendors we depend on).
> This file summarizes and links. The signed contract stays in [document storage location].

## 1. Proposal and statement of work · `client`

| Field | Value |
|---|---|
| Client | [organization] |
| Objective | [one line, from B1 §1] |
| Deliverables | [list — link to milestones in [[B2-Project-Plan]] §1] |
| Out of scope | [list] |
| Acceptance criteria | [how each deliverable is accepted — UAT in the release record, [[TR-NN-Release]] §4] |
| Client responsibilities | [content, access, feedback within N days] |
| Change control | [how changes are requested, priced and approved — see [[O3-CHANGELOG]] §1] |
| Payment milestones | [milestone → amount / %] |
| Warranty period | [N days after acceptance] |

*Expands into:* [[Procurement-Statement-of-Work]], [[Bid-Documents]]

## 2. Contract summary · T4+ `client`

| Clause | Summary | Contract ref |
|---|---|---|
| IP ownership | [who owns code, designs, data] | [§x] |
| Confidentiality | [summary] | [§x] |
| Liability cap | [summary] | [§x] |
| Handover | [access, keys, repositories, docs — see [[O1-Release-and-Deployment]] §5] | [§x] |
| Termination | [summary] | [§x] |

*Expands into:* [[Contract-Agreement]]

## 3. Suppliers and SaaS we depend on · T4+

| Supplier / service | What for | Cost | Personal data processed? | Data-processing terms | Exit plan |
|---|---|---|---|---|---|
| [name] | [purpose] | [amount / period] | [yes / no] | [DPA link / none] | [how we would replace it] |

*Expands into:* [[Sourcing-Strategy-Plan]]

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [Draft] | [name / persona] | [summary] |
