---
title: "AI-00 Overview"
document_type: Kit Template
kit_chapter: S9
kit_file: AI-00
kit_role: index
catalog_sections: "index + project-wide: provider policy, global guardrails, data and privacy, budgets, monitoring, ISO/IEC 42001 (T6)"
from_tier: 2
owner_persona: ml-engineer
reviewer_persona: [software-architect]
reads: [SRS-00-Overview, B4-Privacy-and-Compliance]
expands_into: []
layer1_gap: true
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s9, ai, index]
---

# AI-00 · AI Overview — [Project Name]

> **Owner:** [[R09-ML-LLMOps-Engineer|ml-engineer]] · **Reviewers:** [[R04-Software-Architect|software-architect]] · **From tier:** T2, **only when the product has an LLM/ML feature**
> **How this folder works:** each AI feature has a **complete AI spec** in `AI-NN-<Feature-Name>.md` ([[AI-NN-Feature-Name]] is the template), with the same `NN` as its SRS. This file holds the rules shared by all AI features.
> ⚠️ No Layer 1 template exists for this chapter yet.

## 1. AI feature index

| F-ID | Feature | AI doc | Model | Eval status | Monthly cost |
|---|---|---|---|---|---|
| F-[NN] | [Feature name] | [[AI-NN-Feature-Name\|AI-NN-…]] | [model ID] | [passing / failing] | [amount] |

## 2. Provider and model policy

- **Approved providers / models:** [list] · **Choosing a model needs:** an ADR + eval results
- **Prompt storage:** in code at [path], versioned

## 3. Shared guardrails · T4+

- [no secrets or personal data in prompts unless B4 allows it]
- [untrusted content is isolated from instructions; tools are allow-listed]
- [a human confirms any irreversible action taken by an agent]

## 4. Data and privacy · T4+

| Provider | Data sent | Retention / training use | Region | Lawful basis (B4 §2) |
|---|---|---|---|---|
| [ ] | [ ] | [zero retention / N days / not used for training] | [ ] | [ ] |

**User disclosure:** [where users are told AI is used]

## 5. Budgets · T4+

- **Monthly AI spend cap:** [amount] · **Alert at:** [N %] · **Per-user rate limit:** [ ]

## 6. Monitoring · T5+

| Signal | Alert when | Dashboard |
|---|---|---|
| Online quality (sampled evals) | [score < N] | [link] |
| Drift / cost / latency / user feedback | [ ] | [link] |

## 7. AI management system · T6+

[Map controls to ISO/IEC 42001 where the organization requires it.]
