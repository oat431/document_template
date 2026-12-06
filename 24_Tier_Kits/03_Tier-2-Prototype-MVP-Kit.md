---
title: Tier 2 — Prototype / MVP Kit
tags: [tier-kit, layer-2, tier-2, draft]
created: 2026-12-06
status: Draft
---

# 🔧 Tier 2 — Prototype / MVP Kit

> **For:** waiting on user validation or integration; might become real. 1–2 devs · beta testers · weeks to months.
> **Chapters:** 4 · **Files:** 6 fixed + 1 per feature (old checklist: 7) · **Templates:** [[00_Merge-Documents-Index]] · **Catalog:** [[01_Chapter-Catalog]] · **Index:** [[00_Tier-Kits-Index]]

```text
docs/
├── business/
│   └── B1-Product-Brief.md      §1–7
└── software/
    ├── AGENTS.md                (repo root)
    ├── construction/            CON-01 conventions · CON-02 git · CON-03 dependencies
    ├── SRS/                     SRS-00-Overview (feature list, glossary, DoD) + SRS-NN-<Feature> per feature
    ├── adr/                     ADR-0001-<slug>.md …
    └── AI/                      AI-00-Overview + AI-NN-<Feature>     ○ LLM/ML feature
```

| Chapter | Status | Sections on | Owner |
|---|---|---|---|
| B1 Product-Brief | ● | §1–6 · §7 roadmap `p` | product-owner |
| S1 SRS | ◐ | §1 glossary · §2 stories · §3 acceptance criteria · §4 DoD · §5 assumptions | product-owner |
| S2a adr/ | ● | one file per decision | full-stack-developer |
| S4 AGENTS.md | ● | §1 run · §2 stack · §3 conventions · §4 git workflow | full-stack-developer |
| S9 AI-Spec | ○ | §1 model choice · §2 prompts | llmops |

**What changed from T1:** the backlog becomes S1, decisions start going into `adr/`, and AGENTS.md now holds rules as well as run commands.

**Not yet:** design doc, test plan, ops. The code and the ADRs are the design.

**Move up to Tier 3 when** real people depend on it for daily work, or it gets a stable URL that others bookmark.
