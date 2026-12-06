---
title: Tier 6 — Production Grade Kit
tags: [tier-kit, layer-2, tier-6, draft]
created: 2026-12-06
status: Draft
---

# 🟣 Tier 6 — Production Grade Kit

> **For:** full rigor: high-stakes SaaS, enterprise product, large user base. 5+ devs · 100K+ users · long-term.
> **Chapters:** 15 core (+ conditional) · **Files:** 20 fixed + per-feature/per-release files + Layer 1 documents in split folders (old checklist: 343) · **Templates:** [[00_Merge-Documents-Index]] · **Catalog:** [[01_Chapter-Catalog]] · **Index:** [[00_Tier-Kits-Index]]

From T6 the direction reverses. Below T6 the kit **merges** catalog templates into chapters. From T6 the big chapters **split** back into folders, and their files *are* the Layer 1 templates. Several teams now share each chapter, and auditors want separate, versioned evidence.

```text
docs/
├── business/
│   ├── B1-Product-Brief.md
│   ├── project-plan/          B2 split: PMP + scope/schedule/finance/resource plans, WBS, baselines, EVM
│   ├── agreements/            B3 + procurement plan, source selection
│   ├── B4-Privacy-and-Compliance.md
│   └── B5-Outcome-and-Closure.md
├── software/                  per-feature docs as at T4, plus Layer 1 documents added beside the indexes
│   ├── AGENTS.md
│   ├── construction/
│   ├── SRS/                   + requirements architecture, SyRS
│   ├── SDD/                   + 4+1 views, functional/logical/physical architecture, evaluation
│   ├── adr/
│   ├── UX/                    + design system
│   ├── Test-Plan/
│   ├── Test-Record/
│   ├── Security/              + ISMS, adversary emulation, security metrics
│   ├── Data/                  + governance, MDM, warehouse, metadata  ○
│   └── AI/                    ○  (+ ISO/IEC 42001 alignment)
├── ops/
│   ├── O1-Release-and-Deployment.md
│   ├── runbook/               O2 split: BCP, DR, forensics, maintenance metrics
│   ├── O3-CHANGELOG.md
│   └── O4-User-Guide.md       ○
└── governance/
    └── quality-management/    G1 §1–4 (README = G1-Quality-Management.md)  ← NEW
```

## What changes at T6

| Change | Chapters |
|---|---|
| **New governance chapter** | G1 Quality-Management: review records, QMS, process assessment, audits, quality dashboards |
| **Split into folders** (expected) | B2, B3, O2 become folders · the software folders (SDD, Security, Data) gain the Layer 1 expansion documents alongside their kit files |
| **Expansion templates switch on** | every "Expansion (T6+)" list in [[01_Chapter-Catalog]], 63 templates in total |
| **Form changes** | heavy-form templates are now used as written (document control, approval history and access matrix) |

## Expansion (T6+) by chapter

| Chapter | Templates that become files |
|---|---|
| B1 | Mission analysis |
| B2 | Scope, schedule, financial and resource plans; funding; WBS; baselines; network diagram; RBS; skill matrix; engagement assessment; EVM; Gantt; variance; risk burn-down; functional size; BA/elicitation/stakeholder/governance/information/change approaches |
| B3 | Procurement plan, source selection criteria |
| B5 | Enterprise limitation, BA performance assessment |
| S1 | Requirements architecture, system requirements spec |
| S2 | 4+1 views, functional/logical/physical architecture, system architecture description, patterns catalog, architecture evaluation and metrics, MBSE, reference architecture, QAW |
| S7 | ISMS, adversary emulation, security metrics, data security audit, data access control |
| S8 | BI semantic layer, maturity assessment, virtualization, warehouse, ECM, EDM, golden record, MDM, metadata repository and standards, data asset valuation |
| O1 | Configuration status accounting |
| O2 | BCP, digital forensics, maintenance metrics, logistics |
| O3 | Capability upgrade plan |

**Move up to Tier 7 when** the domain is regulated (health, finance, safety), or failure can cause serious harm.
