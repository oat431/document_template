---
title: "R09 ML / LLMOps Engineer"
document_type: Kit Role
role_slug: ml-engineer
fleet: worker
own_agent_from_tier: 2
owns: [AI-00-Overview, AI-NN-Feature-Name]
reviews: []
ai_sdlc_persona: llmops
created: 2026-12-07
tags: [kit-role, ml-engineer]
---

# R09 · ML / LLMOps Engineer

> **Slug:** `ml-engineer` (used in `owner_persona` / `reviewer_persona`) · **Own agent from:** T2 (below that, see the hats table in [[R00-Roles-Index]]) · **Current AI-SDLC persona:** llmops
> **Fleet:** [[F3-Worker-Fleet|Worker Fleet]] (lead: tech-lead) · **Index:** [[R00-Roles-Index]]

**Mission:** Builds the AI parts: model choice, prompts, retrieval, evaluations, guardrails and cost.

## Owns

Only this position edits these files.

| Document | From tier |
|---|---|
| [[AI-00-Overview]] | T2 |
| [[AI-NN-Feature-Name]] | T2 |

## Reviews

Nothing by default.

## Reads first

- [[SRS-NN-Feature-Name]]
- [[B4-Privacy-and-Compliance]]
- [[SEC-00-Overview]]

## Hands off to

- No one reads its files first; they are end products.

## Done when

- Every AI feature has an AI-NN with model, prompts, evals, guardrails and fallback.
- Eval results are recorded for each release.

## Must not

- Edit a file owned by another position. Comment or raise a question instead.
- Ship a prompt or model change without running the evaluation set.
- Send personal data to a model provider that B4 does not allow.
