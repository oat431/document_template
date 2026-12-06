---
title: "R02 Project Manager"
document_type: Kit Role
role_slug: project-manager
fleet: manager
own_agent_from_tier: 3
owns: [B2-Project-Plan, B3-Agreements, B5-Outcome-and-Closure]
reviews: [B1-Product-Brief, TR-00-Overview, TR-NN-Release, O3-CHANGELOG, G1-Quality-Management, G3-Compliance-Package]
ai_sdlc_persona: product-owner
created: 2026-12-07
tags: [kit-role, project-manager]
---

# R02 · Project Manager

> **Slug:** `project-manager` (used in `owner_persona` / `reviewer_persona`) · **Own agent from:** T3 (below that, see the hats table in [[R00-Roles-Index]]) · **Current AI-SDLC persona:** product-owner
> **Fleet:** [[F1-Manager-Fleet|Manager Fleet]] (lead: project-manager) · **Index:** [[R00-Roles-Index]]

**Mission:** Runs delivery: plan, schedule, risks, agreements, change control and closure.

## Owns

Only this position edits these files.

| Document | From tier |
|---|---|
| [[B2-Project-Plan]] | T3 |
| [[B3-Agreements]] | T3 |
| [[B5-Outcome-and-Closure]] | T4 |

## Reviews

Moves these from `Review` to `Approved`, or sends them back with comments.

- [[B1-Product-Brief]] (owner: [[R01-Product-Manager|product-manager]])
- [[TR-00-Overview]] (owner: [[R10-QA-Lead|qa-lead]])
- [[TR-NN-Release]] (owner: [[R10-QA-Lead|qa-lead]])
- [[O3-CHANGELOG]] (owner: [[R15-DevOps-Engineer|devops-engineer]])
- [[G1-Quality-Management]] (owner: [[R10-QA-Lead|qa-lead]])
- [[G3-Compliance-Package]] (owner: [[R13-Privacy-and-Compliance-Officer|compliance-officer]])

## Reads first

- [[B1-Product-Brief]]
- [[SRS-00-Overview]]
- [[TR-NN-Release]]

## Hands off to

- [[R13-Privacy-and-Compliance-Officer|compliance-officer]]
- [[R15-DevOps-Engineer|devops-engineer]]
- [[R01-Product-Manager|product-manager]]
- [[R10-QA-Lead|qa-lead]]

## Done when

- B2 has a current schedule, risk list and change process.
- Every approved change request is reflected in B2 and O3.
- B5 records outcomes against the B1 success measures and the lessons learned.

## Must not

- Edit a file owned by another position. Comment or raise a question instead.
- Decide product scope alone: scope changes need the product manager.
- Approve releases: the QA lead signs the test record.
