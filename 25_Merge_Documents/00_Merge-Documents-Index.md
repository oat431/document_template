---
title: Merge Documents — Index
tags: [kit-template, layer-2, merge-documents, index, draft]
created: 2026-12-06
status: Draft
---

# 25 · Merge Documents

> **What this is:** the actual templates for the Layer 2 chapters defined in [[01_Chapter-Catalog]], showing what a project document should look like.
> **Kits (which files each tier uses):** [[00_Tier-Kits-Index]]
> **Rule:** placeholders only (`[...]`), no example data. Delete any section whose tier tag (`· T4+`) is above your project's tier.

## The pattern: an index plus one complete document per unit

`business/` and `ops/` chapters are **single files**.
Every `software/` chapter is a **folder** made of:

- **`XX-00-…` — index.** Lists every unit, with links, and holds the rules that apply to *all* units (glossary, baselines, system architecture, policies).
- **`XX-NN-<Name>.md` — one complete document per unit.** Each one contains *every* section of that chapter for that unit, such as needs, stories, rules, NFR, DoD, assumptions, use cases and business requirements for one feature. One agent can own it end to end.

| Folder | Index | Unit | Per-unit template | Numbering |
|---|---|---|---|---|
| `SRS/` | [[SRS-00-Overview]] | feature | [[SRS-NN-Feature-Name]] | F-NN |
| `SDD/` | [[SDD-00-Overview]] | feature | [[SDD-NN-Feature-Name]] | same NN as SRS |
| `UX/` | [[UX-00-Overview]] | feature | [[UX-NN-Feature-Name]] | same NN as SRS |
| `Test-Plan/` | [[TP-00-Strategy]] | feature | [[TP-NN-Feature-Name]] | same NN as SRS |
| `Security/` | [[SEC-00-Overview]] | sensitive feature | [[SEC-NN-Feature-Name]] | same NN as SRS |
| `AI/` | [[AI-00-Overview]] | AI feature | [[AI-NN-Feature-Name]] | same NN as SRS |
| `Test-Record/` | [[TR-00-Overview]] | release | [[TR-NN-Release]] | release sequence |
| `Data/` | [[DATA-00-Overview]] | pipeline / data product | [[DATA-NN-Pipeline-Name]] | DP-NN |
| `adr/` | (list in SDD-00 §4) | decision | [[ADR-0000-Template]] | ADR-nnnn |
| `construction/` | [[AGENTS]] | topic | CON-01 … CON-06 | fixed |

**Same number everywhere.** Feature `F-03` is `SRS-03-…`, `SDD-03-…`, `UX-03-…`, `TP-03-…`, and `SEC-03-…` / `AI-03-…` if needed. A feature is a vertical slice: an agent or a small team can take "feature 03" and find every document by its number.

**Why construction is different:** coding rules are project-wide by nature, so `construction/` stays split by topic. ADRs were already "one complete document per unit".

## Example: a T4 product with three features

```text
docs/
├── business/   B1-Product-Brief.md  B2-Project-Plan.md  B4-Privacy-and-Compliance.md  B5-Outcome-and-Closure.md
├── software/
│   ├── AGENTS.md                          → copy to repo root
│   ├── construction/  CON-01 … CON-06
│   ├── SRS/           SRS-00-Overview.md
│   │                  SRS-01-Register.md   SRS-02-Login.md   SRS-03-Checkout.md
│   ├── SDD/           SDD-00-Overview.md
│   │                  SDD-01-Register.md   SDD-02-Login.md   SDD-03-Checkout.md
│   ├── UX/            UX-00-Overview.md    UX-01-Register.md UX-02-Login.md    UX-03-Checkout.md
│   ├── Test-Plan/     TP-00-Strategy.md    TP-01-Register.md TP-02-Login.md    TP-03-Checkout.md
│   ├── Test-Record/   TR-00-Overview.md    TR-01-Release-v0-1-0.md
│   ├── Security/      SEC-00-Overview.md   SEC-02-Login.md   SEC-03-Checkout.md   (sensitive only)
│   └── adr/           ADR-0001-use-postgres.md …
└── ops/        O1-Release-and-Deployment.md  O2-Runbook.md  O3-CHANGELOG.md
```

## Files per tier

**Fixed files** exist once per project. **Per-unit files** grow with the number of features and releases.

| Tier | Fixed files | Per feature | Per release | Optional |
|---|---|---|---|---|
| T1 POC | 2 (B1, AGENTS) | — | — | — |
| T2 MVP | 6 (+ CON-01–03, SRS-00) | SRS-NN | — | AI-00 + AI-NN |
| T3 Internal | 11 (+ SDD-00, TP-00, O1–O3) | SRS-NN | — | UX-00 + UX-NN · B4 · O4 · `c` B2, B3 |
| T4 Small Prod | 18 (+ B2, B5, CON-04–06, TR-00, SEC-00) | SRS-NN, SDD-NN, TP-NN (+ SEC-NN if sensitive) | TR-NN | UX · Data (DATA-00 + DATA-NN per pipeline) · AI · B4 · O4 · `c` B3 |
| T5 Medium | 19 (+ B4) | same | TR-NN | same |
| T6 Production | 20 (+ G1) + Layer 1 documents | same | TR-NN | same |
| T7 Mission-Critical | 22 (+ G2, G3) + most of Layer 1 | same | TR-NN | same |

Example: T4 with 5 features, 2 of them sensitive, and 3 releases gives 18 + 15 + 2 + 3 = **38 files**, plus UX 6 if there is a UI.

**Small or solo projects (T1–T3):** with only a few features, you may keep one `SRS.md` with one heading per feature. Each heading becomes an `SRS-NN` file when you split it out.

## Frontmatter contract for agents

| Field | Meaning |
|---|---|
| `kit_chapter` | Chapter code from [[01_Chapter-Catalog]] (S1, O2, …) |
| `kit_file` | `SRS-00` (index) or `SRS-NN` (unit) |
| `kit_role` | `index` or `unit` |
| `kit_unit` / `unit_id` | What one file stands for (feature / release / pipeline) and its ID (F-NN, vX.Y.Z, DP-NN) |
| `catalog_sections` | Which chapter sections (§n) the file carries |
| `from_tier` | Lowest tier that uses this file |
| `owner_persona` / `reviewer_persona` | Who edits / who reviews: a position slug from [[R00-Roles-Index]] |
| `reads` | Inputs to read first. This gives the dependency order: SRS-NN → SDD-NN + UX-NN → TP-NN → SEC-NN → TR-NN |
| `expands_into` | Layer 1 templates to use when a section outgrows the file |
| `layer1_gap` | `true` when no Layer 1 template exists yet (AI, User Guide) |

**Swarm rules**

1. One agent owns one file at a time: one feature file or one index.
2. Per feature, the order is SRS-NN (business-analyst) → SDD-NN (software-engineer) and UX-NN (ux-designer) in parallel → TP-NN (qa-engineer) → SEC-NN (security-engineer, if sensitive). Each step starts once its `reads` are at least `Review`.
3. Index files (`-00-`) change rarely. Their owner updates the index rows when a unit file is added.
4. Questions go in the feature's SRS-NN §6, or in SRS-00 §6 if they cross features.
5. IDs carry the feature number: `US-03.2`, `AC-03.2.1`, `TC-03.4`, `SCR-03.1`, `SEC-R-03.1`. That makes traceability readable in TR-NN §2.

## UX and Figma

Figma is the **source of truth for visuals**, maintained by the ux-designer through the FigCraft MCP connection. UX-00 holds the shared parts (personas, sitemap, style, components). Each UX-NN holds one feature's flows, screens, states and Figma frame links. Frames are named `SCR-[NN].[n] / [state]`.

## Position ownership

Every file has one owner position and one or more reviewers. Positions are grouped into five fleets (manager, designer, worker, auditor, operator), one folder each under `roles/`. Start at [[R00-Roles-Index]].

| Fleet | Position | Owns |
|---|---|---|
| manager | product-manager | B1 |
| manager | project-manager | B2, B3, B5 |
| designer | business-analyst | SRS-00, SRS-NN |
| designer | software-architect | SDD-00, ADRs |
| designer | ux-designer | UX-00, UX-NN (and Figma) |
| worker | tech-lead | AGENTS.md, CON-01–04 |
| worker | software-engineer | SDD-NN |
| worker | data-engineer | DATA-00, DATA-NN |
| worker | ml-engineer | AI-00, AI-NN |
| auditor | qa-lead | TP-00, TR-00, TR-NN, G1 |
| auditor | qa-engineer | TP-NN |
| auditor | security-engineer | CON-05, SEC-00, SEC-NN |
| auditor | compliance-officer | B4, G3 |
| auditor | safety-engineer | G2 (T7) |
| operator | devops-engineer | CON-06, SDD-00 §6, O1, O3 |
| operator | site-reliability-engineer | O2 |
| operator | technical-writer | O4 |

At small tiers one agent wears several positions; see the hats table in [[R00-Roles-Index]].
