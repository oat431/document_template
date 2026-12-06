---
title: "SDD-NN Feature Name"
document_type: Kit Template
kit_chapter: S2
kit_file: SDD-NN
kit_role: unit
kit_unit: feature
unit_id: "F-[NN]"
catalog_sections: "§2 changes, §3, §4, §6, §7 feature, §9, §10 + deployment impact"
from_tier: 4
owner_persona: software-engineer
reviewer_persona: [software-architect]
reads: [SRS-NN-Feature-Name, SDD-00-Overview, UX-NN-Feature-Name]
expands_into: [High-Level-Design, API-Data-Contract, Sequence-Diagrams, Data-Flow-Diagram, Low-Level-Design, Class-Diagrams, State-Diagrams, Component-Diagrams, Module-Views, Design-Review-Records, Activity-Diagrams-Design, Communication-Diagrams, Pseudocode-PDL, CRC-Cards, Design-Pattern-Catalog]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s2, sdd, feature]
---

# SDD-[NN] · [Feature Name] — [Project Name]

> **Copy as** `SDD-[NN]-[Feature-Name].md` (same NN as the SRS) and list it in [[SDD-00-Overview]].
> **Owner:** [[R07-Software-Engineer|software-engineer]] · **Reviewers:** [[R04-Software-Architect|software-architect]] · **From tier:** T4
> **This file is the complete design for F-[NN].** System-wide architecture stays in SDD-00.

| Field | Value |
|---|---|
| Realizes | [[SRS-NN-Feature-Name\|SRS-NN]] — US-[NN].[n] … |
| Screens | [[UX-NN-Feature-Name\|UX-NN]] — SCR-[NN].[n] … |
| Decisions | ADR-[nnnn] |
| Status | [draft / ready / built] |

## 1. Approach

[Two or three sentences: how this feature is built and which containers it touches.]

*Expands into:* [[High-Level-Design]]

## 2. Data model changes

| Table / entity | Change (new / alter / drop) | Fields | Personal data? (→ B4) | Migration |
|---|---|---|---|---|
| [entity] | [new] | [field: type, constraint] | [yes / no] | [file name] |

## 3. API and contracts

| Method | Path / event | Purpose | Auth / role | Request → response | Realizes |
|---|---|---|---|---|---|
| [POST] | [/resource] | [ ] | [role] | [schema ref] | US-[NN].[n] |

*Expands into:* [[API-Data-Contract]]

## 4. Key flows

```mermaid
flowchart LR
    U[User] -->|1. request| W[Web] -->|2. call| A[API] -->|3. write| D[(DB)]
```

| Step | What happens | Failure handling |
|---|---|---|
| 1 | [ ] | [ ] |

*Expands into:* [[Sequence-Diagrams]], [[Data-Flow-Diagram]]

## 5. Components touched

| Component | Change | Code path |
|---|---|---|
| [component] | [new / modified] | [src/…] |

## 6. Detailed design · T5+

[Only for logic the code alone won't explain: key types, algorithms, invariants, state model.]

```mermaid
flowchart LR
    S1[draft] -->|submit| S2[pending] -->|approve| S3[active]
```

*Expands into:* [[Low-Level-Design]], [[Class-Diagrams]], [[State-Diagrams]], [[Component-Diagrams]], [[Module-Views]]. Techniques: [[Activity-Diagrams-Design]], [[Communication-Diagrams]], [[Pseudocode-PDL]], [[CRC-Cards]], [[Design-Pattern-Catalog]]

## 7. Quality attributes for this feature · T5+

| ID | Attribute | Scenario | Measure | Tactic |
|---|---|---|---|---|
| QA-[NN].[n] | [ ] | [ ] | [ ] | [ ] |

## 8. Security and privacy notes

[Auth rules, personal data handled, threats → [[SEC-NN-Feature-Name\|SEC-NN]] if the feature is security-sensitive.]

## 9. Deployment impact

- **Migrations:** [order, reversible?] · **Config / flags:** [new env vars, feature flag] · **Rollout:** [all at once / flagged]

## 10. Design review · T5+

| Date | Reviewers | Findings | Decision |
|---|---|---|---|
| [YYYY-MM-DD] | [personas] | [summary] | [approved / changes] |

*Expands into:* [[Design-Review-Records]]
