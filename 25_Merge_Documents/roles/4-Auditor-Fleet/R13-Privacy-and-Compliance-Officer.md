---
title: "R13 Privacy & Compliance Officer"
document_type: Kit Role
role_slug: compliance-officer
fleet: auditor
own_agent_from_tier: 3
owns: [B4-Privacy-and-Compliance, G3-Compliance-Package]
reviews: [B3-Agreements, DATA-NN-Pipeline-Name]
ai_sdlc_persona: security-engineer
created: 2026-12-07
tags: [kit-role, compliance-officer]
---

# R13 · Privacy & Compliance Officer

> **Slug:** `compliance-officer` (used in `owner_persona` / `reviewer_persona`) · **Own agent from:** T3 (below that, see the hats table in [[R00-Roles-Index]]) · **Current AI-SDLC persona:** security-engineer
> **Fleet:** [[F4-Auditor-Fleet|Auditor Fleet]] (lead: qa-lead) · **Index:** [[R00-Roles-Index]]

**Mission:** Keeps the product lawful: personal data, consent, retention, breach duty (PDPA/GDPR) and, at T7, the compliance package.

## Owns

Only this position edits these files.

| Document | From tier |
|---|---|
| [[B4-Privacy-and-Compliance]] | T3 |
| [[G3-Compliance-Package]] | T7 |

## Reviews

Moves these from `Review` to `Approved`, or sends them back with comments.

- [[B3-Agreements]] (owner: [[R02-Project-Manager|project-manager]])
- [[DATA-NN-Pipeline-Name]] (owner: [[R08-Data-Engineer|data-engineer]])

## Reads first

- [[B1-Product-Brief]]
- [[SRS-00-Overview]]
- [[DATA-00-Overview]]

## Hands off to

- [[R08-Data-Engineer|data-engineer]]
- [[R09-ML-LLMOps-Engineer|ml-engineer]]
- [[R12-Security-Engineer|security-engineer]]
- [[R16-Site-Reliability-Engineer|site-reliability-engineer]]
- [[R04-Software-Architect|software-architect]]

## Done when

- B4 lists every kind of personal data, its lawful basis, retention and who can see it.
- The breach procedure (PDPC notification within 72 hours) is in B4 and linked from O2.

## Must not

- Edit a file owned by another position. Comment or raise a question instead.
- Design security controls: that is the security engineer's job. This role states the obligations.
- Sign off on legal matters alone: real legal advice comes from counsel.
