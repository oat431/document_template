---
title: Tier 7 — Mission-Critical / Regulated Kit
tags: [tier-kit, layer-2, tier-7, draft]
created: 2026-12-06
status: Draft
---

# 🔴 Tier 7 — Mission-Critical / Regulated Kit

> **For:** healthcare (HIPAA), finance (PCI-DSS), safety systems. Failure means serious harm. 10+ devs · lifespan of decades.
> **Chapters:** 17 core (+ conditional) · **Files:** 22 fixed + per-feature/per-release files + most of Layer 1, filtered by trigger (old checklist: 361) · **Templates:** [[00_Merge-Documents-Index]] · **Catalog:** [[01_Chapter-Catalog]] · **Index:** [[00_Tier-Kits-Index]]

At T7 the kit stops saving documents. Regulators and auditors need each work product as its own controlled, signed document. **The chapter structure is still useful as navigation**: every chapter becomes a folder, and its `README.md` keeps the chapter's section list as a table of contents that points to the Layer 1 files.

```text
docs/
├── business/       product-brief/  project-plan/ (SEMP or SDP)  agreements/  privacy-and-compliance/  outcome-and-closure/
├── software/       SRS/  SDD/  adr/  UX/  construction/  Test-Plan/  Test-Record/  Security/  Data/  AI/
├── ops/            release/  runbook/  changelog/  user-guide/
└── governance/
    ├── quality-management/     G1 §1–5
    ├── safety-and-assurance/   G2 §1–5  ← NEW
    └── compliance-package/     G3 §1–5  ← NEW
```

## What changes at T7

| Change | Detail |
|---|---|
| **B2 plan replaced** | [[SEMP]] and/or [[Software-Development-Plan]] replace the lean plan overview. The standards profile moves from ISO 29110 to ISO/IEC/IEEE 12207 plus the domain regulation |
| **G1 adds** | technical review records, technical performance measures |
| **G2 Safety-and-Assurance** | hazard analysis, system safety plan, FMEA/FTA, integrity levels, software assurance plan |
| **G3 Compliance-Package** | standards compliance matrix, domain file (e.g. [[Medical-Device-File]]), security accreditation, FCA/PCA, deviations and waivers, as-built documentation |
| **O2 adds** | system disposal and retirement plan |
| **S2 adds** | digital twin specification ○ |
| **Every chapter** | heavy form, signed approvals, the full document-history and access matrix (from the Transmatter harvest) |

## Honest note

T7 is where the original 361-template catalog belongs. Layer 2 doesn't cut its documents. It only gives them a predictable folder layout and a persona owner, so that T1–T6 projects can be much lighter without losing the path up to this level.
