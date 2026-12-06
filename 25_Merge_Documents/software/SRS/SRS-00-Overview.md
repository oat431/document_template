---
title: "SRS-00 Overview"
document_type: Kit Template
kit_chapter: S1
kit_file: SRS-00
kit_role: index
catalog_sections: "index + project-wide: §1 glossary, §4 DoD baseline, §6 NFR baseline, §8 ID scheme"
from_tier: 2
owner_persona: business-analyst
reviewer_persona: [product-manager]
reads: [B1-Product-Brief]
expands_into: [Software-Requirements-Specification, Business-Glossary, Definition-of-done, Nonfunctional-Requirements-Catalog]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s1, srs, index]
---

# SRS-00 · Overview — [Project Name]

> **Owner:** [[R03-Business-Analyst|business-analyst]] · **Reviewers:** [[R01-Product-Manager|product-manager]] · **From tier:** T2 · **ISO 29110:** Requirements Specification · **ISO/IEC/IEEE 29148**
> **How this folder works:** this file lists every feature. Each feature has its own **complete SRS** in `SRS-NN-<Feature-Name>.md` ([[SRS-NN-Feature-Name]] is the template). Only rules that apply to *all* features live here.
> **Same number everywhere:** feature `F-NN` keeps the same `NN` across folders: `SRS-NN`, `SDD-NN`, `UX-NN`, `TP-NN`, `SEC-NN`, `AI-NN`.

## 1. Feature index

| F-ID | Feature | SRS | Priority | Milestone | Status | Owner agent | Design | UX | Tests |
|---|---|---|---|---|---|---|---|---|---|
| F-[01] | [Feature name] | [[SRS-NN-Feature-Name\|SRS-01-…]] | [must / should / could] | [M1] | [draft / ready / built / accepted] | [agent id] | SDD-01 | UX-01 | TP-01 |

**Withdrawn features** stay listed with status `withdrawn`. Their numbers are never reused.

## 2. Glossary

| Term | Definition | Synonyms to avoid |
|---|---|---|
| [term] | [definition in domain language] | [ ] |

*Expands into:* [[Business-Glossary]]

## 3. Requirement ID scheme · T4+

| Prefix | Meaning | Lives in |
|---|---|---|
| `F-NN` | Feature | this index |
| `N-NN.n` | Stakeholder need | SRS-NN §1 |
| `US-NN.n` | User story | SRS-NN §2 |
| `AC-NN.n.n` | Acceptance criterion | SRS-NN §2 |
| `BR-NN.n` | Business rule | SRS-NN §3 |
| `NFR-NN.n` / `NFR-G.n` | Non-functional (feature / global) | SRS-NN §4 / this file §4 |
| `UC-NN.n` | Use case | SRS-NN §7 |
| `BRQ-NN.n` | Business requirement | SRS-NN §8 |

IDs never change and are never reused. Tests trace to them in the release record ([[TR-NN-Release]] §2).

## 4. Non-functional baseline · T3+

These apply to every feature. A feature adds or tightens them in its own §4.

| ID | Category (ISO 25010) | Requirement | Target | Verified by |
|---|---|---|---|---|
| NFR-G.[n] | [performance / reliability / usability / security → SEC-00 / …] | [requirement] | [measurable target] | [test / monitoring] |

*Expands into:* [[Nonfunctional-Requirements-Catalog]]

## 5. Definition of done baseline

Applies to every story. A feature may add items in its own §5.

- [ ] All acceptance criteria pass
- [ ] Code reviewed and merged per [[CON-04-Code-Review]] *(T4+)*
- [ ] Automated tests added per [[TP-00-Strategy]] *(T3+)*
- [ ] CI green: lint, tests, scans
- [ ] Feature docs updated (SRS-NN / SDD-NN / UX-NN) where behaviour changed
- [ ] [project-specific item]

*Expands into:* [[Definition-of-done]]

## 6. Cross-feature open questions

Feature-specific questions go in that feature's SRS-NN §6. Any agent may add a row here. Only the owner closes it.

| ID | Question | Raised by | Blocks | Answer | Closed |
|---|---|---|---|---|---|
| Q-G.[n] | [question] | [position] | [F-NN / file] | [answer] | [YYYY-MM-DD] |

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [Draft] | [name / persona] | [summary] |
