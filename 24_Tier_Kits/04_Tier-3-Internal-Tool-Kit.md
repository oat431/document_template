---
title: Tier 3 — Internal Tool Kit
tags: [tier-kit, layer-2, tier-3, draft]
created: 2026-12-06
status: Draft
---

# 🏠 Tier 3 — Internal Tool Kit

> **For:** real users (employees), real traffic, no external exposure or paying customers. 1–3 devs · ongoing.
> **Chapters:** 9 core · **Files:** 11 fixed + 1 per feature (+ UX, AI, B4, O4 if used; `c` B2, B3) (old checklist: 22) · **Templates:** [[00_Merge-Documents-Index]] · **Catalog:** [[01_Chapter-Catalog]] · **Index:** [[00_Tier-Kits-Index]]

```text
docs/
├── business/
│   ├── B1-Product-Brief.md            §1–8 (acts as the Charter)
│   ├── B2-Project-Plan.md             §1, §7          `c` only
│   ├── B3-Agreements.md               §1              `c` only
│   └── B4-Privacy-and-Compliance.md   §1–2            ○ personal data (employee data counts)
├── software/
│   ├── AGENTS.md                      (repo root)
│   ├── construction/                  CON-01 · CON-02 · CON-03
│   ├── SRS/                           SRS-00-Overview + SRS-NN-<Feature> per feature
│   ├── SDD/                           SDD-00-Overview only (C4 + data model)
│   ├── adr/
│   ├── UX/                            UX-00-Overview + UX-NN-<Feature>   ○ has UI (Figma + spec)
│   ├── Test-Plan/                     TP-00-Strategy only
│   └── AI/                            AI-00-Overview + AI-NN-<Feature>   ○ LLM/ML feature
└── ops/
    ├── O1-Release-and-Deployment.md   §1–2
    ├── O2-Runbook.md                  §1–2
    ├── O3-CHANGELOG.md                §1–2
    └── O4-User-Guide.md               ○ non-technical users
```

| Chapter | Status | Sections on | Owner |
|---|---|---|---|
| B1 Product-Brief | ● | §1–8 (§8 = sponsor sign-off) | product-owner |
| B2 Project-Plan | `c` | §1 milestones · §7 records → tracker | product-owner |
| B3 Agreements | `c` | §1 proposal / SOW | product-owner |
| B4 Privacy-and-Compliance | ○ | §1 data inventory · §2 lawful basis / notice | security-engineer |
| S1 SRS | ● | §1–6 (adds NFRs) | product-owner |
| S2 Design | ◐ | §1 C4 context/container · §2 data model | full-stack-developer |
| S2a adr/ | ● | §1 | full-stack-developer |
| S3 UX-Spec | ○ | §1 personas · §2 sitemap · §3 flows | ui-ux-designer |
| S4 AGENTS.md | ● | §1–4 | full-stack-developer |
| S5 Test-Plan | ◐ | §1 strategy and gates | qa-engineer |
| S9 AI-Spec | ○ | §1–3 (adds evals) | llmops |
| O1 Release-and-Deployment | ◐ | §1 CI/CD · §2 deploy steps | devops-engineer |
| O2 Runbook | ◐ | §1 how to operate · §2 backup/restore | devops-engineer |
| O3 CHANGELOG | ◐ | §1 change policy · §2 changelog | devops-engineer |
| O4 User-Guide | ○ | getting started + FAQ | full-stack-developer |

**What changed from T2:** first design page, first test strategy, and the first `ops/` folder. People rely on the tool now, so someone has to be able to restart it and restore its data.

**Note on context:** "Internal Tool" names an audience as much as a size. A software house building an internal tool *for a client* uses this kit with the `c` rows switched on.

**Move up to Tier 4 when** any user is outside the organization, it is on the public internet, or money moves through it.
