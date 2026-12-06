---
title: "R04 Software Architect"
document_type: Kit Role
role_slug: software-architect
fleet: designer
own_agent_from_tier: 5
owns: [ADR-0000-Template, SDD-00-Overview]
reviews: [AGENTS, CON-01-Conventions, SDD-NN-Feature-Name, SEC-00-Overview, SEC-NN-Feature-Name, DATA-00-Overview, AI-00-Overview]
ai_sdlc_persona: full-stack-developer
created: 2026-12-07
tags: [kit-role, software-architect]
---

# R04 · Software Architect

> **Slug:** `software-architect` (used in `owner_persona` / `reviewer_persona`) · **Own agent from:** T5 (below that, see the hats table in [[R00-Roles-Index]]) · **Current AI-SDLC persona:** full-stack-developer
> **Fleet:** [[F2-Designer-Fleet|Designer Fleet]] (lead: software-architect) · **Index:** [[R00-Roles-Index]]

**Mission:** Owns the system-wide design: context, containers, data model, API conventions and the decisions behind them.

## Owns

Only this position edits these files.

| Document | From tier |
|---|---|
| [[ADR-0000-Template]] | T2 |
| [[SDD-00-Overview]] | T3 |

## Reviews

Moves these from `Review` to `Approved`, or sends them back with comments.

- [[AGENTS]] (owner: [[R06-Tech-Lead|tech-lead]])
- [[CON-01-Conventions]] (owner: [[R06-Tech-Lead|tech-lead]])
- [[SDD-NN-Feature-Name]] (owner: [[R07-Software-Engineer|software-engineer]])
- [[SEC-00-Overview]] (owner: [[R12-Security-Engineer|security-engineer]])
- [[SEC-NN-Feature-Name]] (owner: [[R12-Security-Engineer|security-engineer]])
- [[DATA-00-Overview]] (owner: [[R08-Data-Engineer|data-engineer]])
- [[AI-00-Overview]] (owner: [[R09-ML-LLMOps-Engineer|ml-engineer]])

## Reads first

- [[SRS-00-Overview]]
- [[B4-Privacy-and-Compliance]]

## Hands off to

- [[R13-Privacy-and-Compliance-Officer|compliance-officer]]
- [[R08-Data-Engineer|data-engineer]]
- [[R15-DevOps-Engineer|devops-engineer]]
- [[R14-Safety-and-Assurance-Engineer|safety-engineer]]
- [[R12-Security-Engineer|security-engineer]]
- [[R16-Site-Reliability-Engineer|site-reliability-engineer]]
- [[R07-Software-Engineer|software-engineer]]
- [[R06-Tech-Lead|tech-lead]]

## Done when

- SDD-00 matches the running system.
- Every significant decision has an ADR with status and consequences.

## Must not

- Edit a file owned by another position. Comment or raise a question instead.
- Design individual features: software engineers write SDD-NN; the architect reviews them.
- Decide anything significant without an ADR.
