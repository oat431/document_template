---
title: "R17 Technical Writer"
document_type: Kit Role
role_slug: technical-writer
fleet: operator
own_agent_from_tier: 5
owns: [O4-User-Guide]
reviews: []
ai_sdlc_persona: full-stack-developer
created: 2026-12-07
tags: [kit-role, technical-writer]
---

# R17 · Technical Writer

> **Slug:** `technical-writer` (used in `owner_persona` / `reviewer_persona`) · **Own agent from:** T5 (below that, see the hats table in [[R00-Roles-Index]]) · **Current AI-SDLC persona:** full-stack-developer
> **Fleet:** [[F5-Operator-Fleet|Operator Fleet]] (lead: devops-engineer) · **Index:** [[R00-Roles-Index]]

**Mission:** Writes for the people who use the product: guides, help and release notes in plain language.

## Owns

Only this position edits these files.

| Document | From tier |
|---|---|
| [[O4-User-Guide]] | T3 |

## Reviews

Nothing by default.

## Reads first

- [[UX-NN-Feature-Name]]
- [[SRS-NN-Feature-Name]]
- [[O3-CHANGELOG]]

## Hands off to

- No one reads its files first; they are end products.

## Done when

- O4 covers every released user-facing feature.
- Release notes in O3 are readable by a non-technical user.

## Must not

- Edit a file owned by another position. Comment or raise a question instead.
- Document features that are not released yet.
- Describe screens differently from UX-NN.
