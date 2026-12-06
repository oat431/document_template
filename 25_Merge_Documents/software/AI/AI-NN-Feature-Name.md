---
title: "AI-NN Feature Name"
document_type: Kit Template
kit_chapter: S9
kit_file: AI-NN
kit_role: unit
kit_unit: feature
unit_id: "F-[NN]"
catalog_sections: "§1–§7 for one AI feature"
from_tier: 2
owner_persona: ml-engineer
reviewer_persona: [security-engineer]
reads: [SRS-NN-Feature-Name, AI-00-Overview]
expands_into: []
layer1_gap: true
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s9, ai, feature]
---

# AI-[NN] · [Feature Name] — [Project Name]

> **Copy as** `AI-[NN]-[Feature-Name].md` (same NN as the SRS) and list it in [[AI-00-Overview]].
> **Owner:** [[R09-ML-LLMOps-Engineer|ml-engineer]] · **Reviewers:** [[R12-Security-Engineer|security-engineer]] · **From tier:** T2 (§1–3) · T3 (§4) · T4 (§5–7) · T5 (§8)
> **This file is the complete AI spec for F-[NN].**

## 1. What the model does

| Field | Value |
|---|---|
| Feature | [[SRS-NN-Feature-Name\|SRS-NN]] |
| Task | [classify / generate / extract / agent with tools] |
| Fallback without AI | [ ] |
| Human in the loop | [yes / no — where] |

## 2. Model choice

| Model | Why | Alternatives tried | ADR |
|---|---|---|---|
| [model ID] | [quality / cost / latency / data residency] | [ ] | ADR-[nnnn] |

## 3. Prompts

| Prompt ID | File / key | Version | Changed because |
|---|---|---|---|
| PR-[NN].[n] | [path] | [vN] | [ ] |

A prompt change ships only after it passes §4 *(T3+)*.

## 4. Evals · T3+

| Eval ID | Dataset (size, source) | Metric | Pass threshold | Grader | Last result |
|---|---|---|---|---|---|
| EV-[NN].[n] | [N cases, path] | [ ] | [≥ N] | [code / model / human] | [score, date] |

## 5. Guardrails · T4+

| Risk | Control | Tested by |
|---|---|---|
| Prompt injection | [ ] | EV-[NN].[n] |
| Harmful / off-topic output | [ ] | EV-[NN].[n] |
| Hallucination | [grounding, "I don't know" path] | EV-[NN].[n] |
| Excessive agency | [confirmation, scoped tools] | EV-[NN].[n] |

## 6. Cost and latency · T4+

| Calls / day | Tokens in / out | Monthly cost | p95 latency target | Levers |
|---|---|---|---|---|
| [n] | [n / n] | [amount] | [N s] | [cache / smaller model / batch] |

## 7. Data sent to the model · T4+

| Data | Personal? | Allowed by (AI-00 §4 / B4) |
|---|---|---|
| [ ] | [ ] | [ ] |

## 8. Monitoring signals · T5+

| Signal | Threshold | Action |
|---|---|---|
| [ ] | [ ] | [ ] |
