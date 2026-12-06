---
title: Layer 2 — Tier Kits (Index)
tags: [tier-kit, layer-2, index, draft]
created: 2026-12-06
status: Draft
---

# Layer 2 — Tier Kits

> **Status:** Draft for review. When settled, this becomes the content of `agents-driven-projects-template` v2.
> **Problem it solves:** the Tier 4 checklist listed **229 documents** for a 1–2 dev team. The cause was that 207 of the 361 templates were tagged `min_project_tier: 4`.
> **Idea:** projects use about 13 **merged chapter documents** (one per ISO work product), not 229 atomic templates. The 361-template catalog stays as the reference behind each chapter.

## The three layers

```text
Layer 0  swe-knowledge/body-of-knowledge     knowledge: SWEBOK, PMBOK, BABOK, SEBoK, CyBOK, DMBOK
   ↓ extracted into
Layer 1  document_template/01–22              361 atomic templates, organized by source BoK (reference)
   ↓ merged into
Layer 2  document_template/24_Tier_Kits       ~22 chapters × 7 tiers, organized by what a project needs
   ↓ becomes
         agents-driven-projects-template v2   copied into each project's docs/, read by the AI-SDLC fleet
```

## Files

| # | File | What |
|---|---|---|
| 01 | [[01_Chapter-Catalog]] | All 22 chapters: sections, tier switches, Layer 1 templates absorbed, owner persona |
| 02 | [[02_Tier-1-POC-Kit]] | 🧪 2 chapters · 2 files |
| 03 | [[03_Tier-2-Prototype-MVP-Kit]] | 🔧 4 chapters · 6 fixed files + 1 per feature |
| 04 | [[04_Tier-3-Internal-Tool-Kit]] | 🏠 9 chapters · 11 fixed files + 1 per feature |
| 05 | [[05_Tier-4-Small-Production-Kit]] | 🟢 13 chapters · 18 fixed files + 3 per feature + 1 per release, the **core kit** |
| 06 | [[06_Tier-5-Medium-Production-Kit]] | 🔵 14 chapters · 19 fixed files + 3 per feature + 1 per release |
| 07 | [[07_Tier-6-Production-Grade-Kit]] | 🟣 about 20 chapters, big ones split into folders |
| 08 | [[08_Tier-7-Mission-Critical-Kit]] | 🔴 about 22 chapters as folders, most of Layer 1 |
| 09 | [[09_Coverage-Map]] | Generated reverse lookup: every Layer 1 template → chapter + tier |
| → | [[00_Merge-Documents-Index]] | **The templates themselves** (folder `25_Merge_Documents/`) |

## Principles

1. **One chapter = one ISO work product.** `business/` and `ops/` chapters are single files. `software/` chapters are folders: an `XX-00` index plus **one complete document per feature** (`SRS-NN`, `SDD-NN`, `UX-NN`, `TP-NN` share the same NN), so one agent can own a whole feature slice. The chapters follow the ISO/IEC 29110 Basic profile work products, the same packaging as the Transmatter senior project. ISO/IEC/IEEE 15289:2019 explicitly allows information items to be combined or subdivided as needed.
2. **Sections switch on by tier.** The chapter set is fixed. A higher tier switches on more sections of the same files, so moving up never means restructuring.
3. **Merge below T6, split from T6.** T1–T5 merge templates into chapters. From T6, big chapters become folders whose files are the Layer 1 templates. T7 ends up using nearly all of Layer 1.
4. **Context changes `business/` only.** Product (own the app), client (software house) and internal (in-house IT) differ in B1–B5. `software/` and `ops/` are the same for all three.
5. **Records live in the tracker.** Issue logs, meeting minutes, work-performance data, defects and change requests stay in GitHub Issues/Projects. Chapters say where they live and hold milestone summaries.
6. **Every chapter has one owner persona**, so fleet handoffs are file-to-file.
7. **Layer 1 is never deleted.** Each section's "Absorbs" column is the path for expanding it.

## Tier × chapter matrix

● required · ◐ partial · ○ conditional (trigger) · `c` client only · — not used

| Chapter | T1 | T2 | T3 | T4 | T5 | T6 | T7 |
|---|---|---|---|---|---|---|---|
| **B1** Product-Brief | ◐ | ◐ | ● | ● | ● | ● | ● |
| **B2** Project-Plan | — | — | `c` | ● `c` ◐ | ● | ● folder | ● SEMP/SDP |
| **B3** Agreements | — | — | `c` | `c` ○ | `c` ○ | `c` ○ | `c` ○ |
| **B4** Privacy-and-Compliance | — | — | ○ | ○ | ● | ● | ● |
| **B5** Outcome-and-Closure | — | — | — | ● | ● | ● | ● |
| **S1** SRS | — | ◐ | ● | ● | ● | ● | ● folder |
| **S2** Design | — | — | ◐ | ● | ● | ● folder | ● folder |
| **S2a** adr/ | — | ● | ● | ● | ● | ● | ● |
| **S3** UX-Spec | — | — | ○ | ○ | ○ | ○ folder | ○ folder |
| **S4** AGENTS.md | ◐ | ● | ● | ● | ● | ● | ● |
| **S5** Test-Plan | — | — | ◐ | ● | ● | ● | ● |
| **S6** Test-Record | — | — | — | ● | ● | ● | ● |
| **S7** Security | — | — | — | ● | ● | ● folder | ● folder |
| **S8** Data | — | — | — | ○ | ○ | ○ folder | ○ folder |
| **S9** AI-Spec ⚠️ new | — | ○ | ○ | ○ | ○ | ○ | ○ |
| **O1** Release-and-Deployment | — | — | ◐ | ● | ● | ● | ● |
| **O2** Runbook | — | — | ◐ | ● | ● | ● folder | ● folder |
| **O3** CHANGELOG | — | — | ◐ | ● | ● | ● | ● |
| **O4** User-Guide ⚠️ new | — | — | ○ | ○ | ○ | ○ | ○ |
| **G1** Quality-Management | — | — | — | — | — | ● | ● |
| **G2** Safety-and-Assurance | — | — | — | — | — | — | ● |
| **G3** Compliance-Package | — | — | — | — | — | — | ● |
| **Core chapters** | **2** | **4** | **9** | **13** | **14** | 15 | 17 |
| **Fixed files** ([[00_Merge-Documents-Index]]) | **2** | **6** | **11** | **18** | **19** | 20 + Layer 1 | 22 + most of Layer 1 |
| **Per feature** | — | 1 | 1 | 3 (+SEC) | 3 (+SEC) | 3 (+SEC) | 3 (+SEC) |
| **Per release** | — | — | — | 1 | 1 | 1 | 1 |
| Old checklist | 2 | 7 | 22 | 229 | 322 | 343 | 361 |

## Crosswalks

### ISO/IEC 29110 Basic profile work products → chapter

From memory of 29110-5-1-2. ⚠️ Check against the standard before treating this as final.

| Work product | Chapter |
|---|---|
| Project Plan, Progress Status Record, Meeting Record | B2 (status and meetings → tracker) |
| Statement of Work | B1 / B3 `c` |
| Requirements Specification | S1 |
| Software Design | S2 + S2a + S3 |
| Software Components, Software | the code + S4 |
| Software Configuration | S4 §4,8 + O1 §4 |
| Test Cases and Test Procedures | S5 |
| Test Report, Traceability Record, Verification/Validation Results | S6 |
| Change Request, Correction Register | O3 |
| Product Operation Guide, Maintenance Documentation | O2 |
| User Documentation | O4 |
| Acceptance Record | B5 §4 + S6 §4 |

### Transmatter (2022 senior project) → chapter

| Ch | Document | Chapter |
|---|---|---|
| 1 | Project Proposal | B1 (+ B3 if it had been client work) |
| 2 | Project Management Plan | B2 (+ conventions → S4) |
| 3 | Change Request Document | O3 |
| 4 | SRS | S1 |
| 5 | Software Design Development | S2 + S3 |
| 6 | Test Plan | S5 |
| 7 | Test Record | S6 §1–3 |
| 8 | Traceability Record | S6 §2 |
| 9 | Executive Summary | B5 |

Transmatter was effectively a **T3–T4 client-context kit** with no ops or security chapters. Its 9 chapters land in 8 kit files (Ch7 and Ch8 merge into S6). The difference from the T4 core of 13 is exactly what Transmatter lacked: `adr/`, AGENTS.md, Security, Release-and-Deployment, Runbook.

### agents-driven-projects-template (v1) → chapter

| v1 file | v2 chapter |
|---|---|
| `1_REQUIREMENT/PRD.md` | B1 + S1 (T2 lite) |
| `1_REQUIREMENT/SRS/SRS_TEMPLATE.md` | S1 |
| `2_DESIGN/ARCHITECTURE.md`, `DESIGN_SPEC.md`, `HLDD/`, `LLDD/`, `API_CONTRACT.md`, `DIAGRAMS/` | S2 |
| `2_DESIGN/ADR.md` | S2a `adr/` |
| `2_DESIGN/UI_SPEC.md`, `PAGE_SPEC.md`, `COMPONENT_TREE.md` | S3 |
| `3_DEVELOPMENT/AGENTS.md`, `CONVENTIONS.md`, `API_PATTERNS.md` | S4 |
| `3_DEVELOPMENT/DATABASE.md` | S2 §2 |
| `3_DEVELOPMENT/GLOSSARY.md` | S1 §1 |
| `4_TESTING/TEST_STRATEGY.md`, `UNIT_TEST.md`, `INTEGRATION_TEST.md`, `E2E_TEST.md`, `PERFORMANCE_TEST.md` | S5 |
| `4_TESTING/UAT.md` | S6 §4 |
| `4_TESTING/SECURITY.md` | S7 |
| `5_DEPLOYMENT/*` | O1 |
| `6_MAINTENANCE/RUNBOOK.md`, `MONITORING.md` | O2 |
| `6_MAINTENANCE/CHANGELOG.md` | O3 |
| `6_MAINTENANCE/TASKS.md` | tracker |

v1 is phase-folder based (`1_` … `6_`). v2 is concern based (`business/ software/ ops/ governance/`) with tier switches. v1's `examples/` (AGENTS.md per stack) carries over unchanged.

## Proposed frontmatter

For kit chapter files (Layer 2):

```yaml
title: SRS — <project>
tags: [kit-chapter]
created: YYYY-MM-DD
kit_chapter: S1
tier: 4
context: product        # product | client | internal
owner_persona: product-owner
iso_work_product: "ISO/IEC 29110 — Requirements Specification"
sections_off: []        # sections deliberately skipped (replaces Tailoring-Justification)
```

For Layer 1 templates, add one field so that [[09_Coverage-Map]] and the tier checklists can be regenerated from frontmatter:

```yaml
kit_chapter: S1§8       # chapter + section that absorbs this template
```

## Open questions and gaps

| # | Item | Why it matters |
|---|---|---|
| 1 | **No PM persona.** B2 is owned by product-owner | Fine up to T4. From T5, B2 is real coordination work. Add a PM soul or accept that PO owns it |
| 2 | **S9 AI-Spec has no Layer 1 source** | The llmops persona owns nothing today. Needs new templates (eval plan, model card, prompt registry) |
| 3 | **O4 User-Guide has no Layer 1 source** | ISO 29110 requires user documentation, but the catalog has no template for it |
| 4 | **B4 §2 privacy notice / PDPA has no template** | Use the PDPA manual in the vault as the source |
| 5 | **B1 §7 roadmap has no template** | The PO soul already flags this gap |
| 6 | **Old `23_Project_Size` checklists** | Regenerate from `kit_chapter` once that field exists, or retire them in favour of these kits |
| 7 | **AI-SDLC soul paths** | The souls point at Layer 1 paths. Updating them to chapter files needs your explicit OK |
| 8 | **Re-tiering Layer 1 frontmatter** | `min_project_tier` still says T4 for 207 templates. Either sync it to the kit tier, or keep it as "standalone-doc tier" and add `kit_chapter` alongside |
