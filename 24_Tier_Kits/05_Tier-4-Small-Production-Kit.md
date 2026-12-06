---
title: Tier 4 — Small Production Kit
tags: [tier-kit, layer-2, tier-4, draft]
created: 2026-12-06
status: Draft
---

# 🟢 Tier 4 — Small Production Kit

> **For:** a single service/app with low traffic, real external users, maybe early revenue. 1–2 devs · < 1K users · ongoing.
> **Chapters:** **13** core · **Files:** **18 fixed + 3 per feature + 1 per release** (+ SEC-NN for sensitive features; UX, Data, AI, B4, O4 if used) (old checklist: **229** documents) · **Templates:** [[00_Merge-Documents-Index]] · **Catalog:** [[01_Chapter-Catalog]] · **Index:** [[00_Tier-Kits-Index]]
> This is the **core kit**. Tiers 5–7 are this kit with more sections switched on, then split into folders.

```text
docs/
├── business/
│   ├── B1-Product-Brief.md            §1–10
│   ├── B2-Project-Plan.md             §1–7 `c` · §1,3,7 `p` `i`
│   ├── B3-Agreements.md               §1–3 `c` · §3 ○ others
│   ├── B4-Privacy-and-Compliance.md   §1–4            ○ personal data
│   └── B5-Outcome-and-Closure.md      §1–4
├── software/                          each folder = XX-00 index + one complete doc per unit
│   ├── AGENTS.md                      (repo root)
│   ├── construction/                  CON-01 … CON-06
│   ├── SRS/                           SRS-00 + SRS-NN-<Feature>     per feature
│   ├── SDD/                           SDD-00 + SDD-NN-<Feature>     per feature (same NN)
│   ├── adr/                           ADR-nnnn-<slug>               per decision
│   ├── UX/                            UX-00  + UX-NN-<Feature>      ○ has UI (Figma + spec)
│   ├── Test-Plan/                     TP-00  + TP-NN-<Feature>      per feature
│   ├── Test-Record/                   TR-00  + TR-NN-Release-vX-Y-Z per release
│   ├── Security/                      SEC-00 + SEC-NN-<Feature>     sensitive features only
│   ├── Data/                          DATA-00 + DATA-NN-<Pipeline>  ○ data-intensive
│   └── AI/                            AI-00  + AI-NN-<Feature>      ○ LLM/ML feature
└── ops/
    ├── O1-Release-and-Deployment.md   §1–5
    ├── O2-Runbook.md                  §1–6
    ├── O3-CHANGELOG.md                §1–4
    └── O4-User-Guide.md               ○ non-technical users
```

## Chapters

| Chapter | Status | Sections on | Owner |
|---|---|---|---|
| B1 Product-Brief | ● | §1–10 (adds value case; §10 market `p`) | product-owner |
| B2 Project-Plan | ● `c` / ◐ `p` `i` | client: §1–7 · product/internal: §1 milestones, §3 risks, §7 tracker | product-owner |
| B3 Agreements | ● `c` / ○ | client: §1 SOW, §2 contract, §3 suppliers · others: §3 only if you depend on paid SaaS | product-owner |
| B4 Privacy-and-Compliance | ○ (nearly always ●) | §1–4 | security-engineer + product-owner |
| B5 Outcome-and-Closure | ● | §1–3 · §4 acceptance/handover `c` | product-owner |
| S1 SRS | ● | §1–9 (adds stable requirement IDs) | product-owner |
| S2 Design | ● | §1–6 | full-stack-developer |
| S2a adr/ | ● | §1 | full-stack-developer |
| S3 UX-Spec | ○ | §1–9 | ui-ux-designer |
| S4 AGENTS.md | ● | §1–8 | full-stack-developer |
| S5 Test-Plan | ● | §1–4 | qa-engineer |
| S6 Test-Record | ● | §1–3, §5 · §4 UAT `c` | qa-engineer |
| S7 Security | ● | §1–5 | security-engineer |
| S8 Data | ○ | §1–7 | data-engineer |
| S9 AI-Spec | ○ | §1–6 | llmops |
| O1 Release-and-Deployment | ● | §1–5 | devops-engineer |
| O2 Runbook | ● | §1–6 | devops-engineer |
| O3 CHANGELOG | ● | §1–4 | devops-engineer |
| O4 User-Guide | ○ | full | full-stack-developer |

## Context variants

| | Product (own the app) | Client (software house) | Internal (in-house IT) |
|---|---|---|---|
| B1 reads as | Brief + Roadmap + market | Proposal | Charter |
| B2 | ◐ milestones + risks | ● full lean plan | ◐ milestones + risks |
| B3 | ○ suppliers only | ● SOW + contract | ○ suppliers only |
| B5 | outcome review per release | UAT acceptance + handover + closure | adoption review |
| S6 §4 UAT sign-off | — | ● | ○ |
| O1 §5 go-live | launch checklist | handover of access, keys, docs | rollout to departments |
| Typical file count | 13–15 | 15–16 | 13–14 |

## What changed from T3

- **Business:** a value case (B1 §9), a lean plan (B2), and an outcome/closure doc (B5).
- **Software:** a full SDD (S2 §3–6), test cases with traceability (S5 §2–4, S6), and a **security chapter** (S7). This is the first tier with external users, so it is also the first with an attacker.
- **Ops:** rollback, release notes, incident handling, PDPA breach response, monitoring.

## Why 229 → 13 chapters

The old checklist listed every template whose `min_project_tier ≤ 4`. That was **229**, because 207 PMBOK/BABOK/SEBoK templates were tagged T4. Here is where those 229 went (all counts from [[09_Coverage-Map]]):

| Where | Count | Examples |
|---|---|---|
| Sections inside the 13 chapters above | **165** | Business-Case → B1 §9 · Threat-Model → S7 §1 · Rollback-Plan → O1 §3 |
| Moved up to T5 sections | **34** | Low-Level-Design, Concept-of-Operations, Privacy-Impact-Assessment, V&V plans/reports |
| Moved to T6+ (expansion or G1) | **29** | WBS, baselines, scope/schedule/finance plans, 4+1 views, BA approaches |
| Embedded technique only | **1** | Activity-Diagrams-Design, used inside S2 when helpful |

In the other direction, **11 former T5 templates moved down** to T4 sections, because small teams need them early in a lite form: sequence and deployment diagrams, monitoring spec, market analysis `p`, team charter, basis of estimates `c`, data retention, empty states, prototypes, activity diagrams, modification requests.

Record-type items (issue log, meeting minutes, work-performance data, defects, change requests) live in the **tracker**, not in markdown.

**Move up to Tier 5 when** you run more than one service, have more than 2 devs or more than 1K users, or revenue depends on uptime.
