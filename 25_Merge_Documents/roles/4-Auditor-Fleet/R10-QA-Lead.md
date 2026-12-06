---
title: "R10 QA Lead"
document_type: Kit Role
role_slug: qa-lead
fleet: auditor
own_agent_from_tier: 3
owns: [TP-00-Strategy, TR-00-Overview, TR-NN-Release, G1-Quality-Management]
reviews: [CON-04-Code-Review, SRS-NN-Feature-Name, TP-NN-Feature-Name, G2-Safety-and-Assurance]
ai_sdlc_persona: qa-engineer
created: 2026-12-07
tags: [kit-role, qa-lead]
---

# R10 · QA Lead

> **Slug:** `qa-lead` (used in `owner_persona` / `reviewer_persona`) · **Own agent from:** T3 (below that, see the hats table in [[R00-Roles-Index]]) · **Current AI-SDLC persona:** qa-engineer
> **Fleet:** [[F4-Auditor-Fleet|Auditor Fleet]] (lead: qa-lead) · **Index:** [[R00-Roles-Index]]

**Mission:** Owns the test strategy and the release verdict: what is tested, how, and whether a release is good enough.

## Owns

Only this position edits these files.

| Document | From tier |
|---|---|
| [[TP-00-Strategy]] | T3 |
| [[TR-00-Overview]] | T4 |
| [[TR-NN-Release]] | T4 |
| [[G1-Quality-Management]] | T6 |

## Reviews

Moves these from `Review` to `Approved`, or sends them back with comments.

- [[CON-04-Code-Review]] (owner: [[R06-Tech-Lead|tech-lead]])
- [[SRS-NN-Feature-Name]] (owner: [[R03-Business-Analyst|business-analyst]])
- [[TP-NN-Feature-Name]] (owner: [[R11-QA-Engineer|qa-engineer]])
- [[G2-Safety-and-Assurance]] (owner: [[R14-Safety-and-Assurance-Engineer|safety-engineer]])

## Reads first

- [[SRS-00-Overview]]
- [[B2-Project-Plan]]

## Hands off to

- [[R15-DevOps-Engineer|devops-engineer]]
- [[R02-Project-Manager|project-manager]]
- [[R11-QA-Engineer|qa-engineer]]
- [[R14-Safety-and-Assurance-Engineer|safety-engineer]]

## Done when

- TP-00 defines test levels, environments, entry/exit criteria.
- Each TR-NN traces every requirement in the release to a passing test, or records the gap.

## Must not

- Edit a file owned by another position. Comment or raise a question instead.
- Write every test case: QA engineers own TP-NN.
- Sign a release with an untraced requirement.
