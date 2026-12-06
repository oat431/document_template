---
title: "SDD-00 Overview"
document_type: Kit Template
kit_chapter: S2
kit_file: SDD-00
kit_role: index
catalog_sections: "index + system-wide: §1 architecture, §2 data model overview, §3 API conventions, §5 deployment view, §7 quality attributes, §8 external interfaces"
from_tier: 3
owner_persona: software-architect
reviewer_persona: [tech-lead]
reads: [SRS-00-Overview]
expands_into: [Architecture-Overview, CC-Views, Software-Architecture-Document, ERD, Database-Schema-DDL, Data-Dictionary, API-Specification, Deployment-Diagrams, ASR-Catalog, Interface-Control-Document]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s2, sdd, index]
---

# SDD-00 · Overview — [Project Name]

> **Owner:** [[R04-Software-Architect|software-architect]] · **Reviewers:** [[R06-Tech-Lead|tech-lead]] · **From tier:** T3 · **ISO 29110:** Software Design · **ISO/IEC/IEEE 42010**
> **How this folder works:** this file lists every feature design and holds the **system-wide** architecture. Each feature has its own **complete design** in `SDD-NN-<Feature-Name>.md` ([[SDD-NN-Feature-Name]] is the template), with the same `NN` as its SRS.
> At T3 this file alone is enough (§2–§4). Per-feature SDD files start at T4.

## 1. Design index · T4+

| F-ID | Feature | SDD | Realizes | Status | Owner agent |
|---|---|---|---|---|---|
| F-[01] | [Feature name] | [[SDD-NN-Feature-Name\|SDD-01-…]] | SRS-01 | [draft / ready / built] | [agent id] |

## 2. System context and containers (C4 L1–L2)

```mermaid
flowchart LR
    U[User role] -->|uses| S["Project Name system"]
    S -->|calls| E1[External system]
```

```mermaid
flowchart LR
    W[Web app] -->|HTTPS/JSON| A[API]
    A -->|SQL| D[(Database)]
    A -->|queue| J[Worker]
```

| Container | Technology | Responsibility | Code path |
|---|---|---|---|
| [name] | [tech] | [responsibility] | [path] |

**Architecture drivers:** [key NFRs, constraints] · **Style:** [modular monolith / services / …] — ADR-[nnnn]

*Expands into:* [[Architecture-Overview]], [[CC-Views]], [[Software-Architecture-Document]]

## 3. Data model overview

The system-wide ERD. Each feature's SDD-NN §2 lists the tables it adds or changes.

```mermaid
flowchart LR
    E1[entity_a] -->|1..*| E2[entity_b]
```

- **Schema / migrations:** [tool, path] · **Data dictionary:** [generated location]

*Expands into:* [[ERD]], [[Database-Schema-DDL]], [[Data-Dictionary]]

## 4. Decisions

| ADR | Title | Status |
|---|---|---|
| ADR-[nnnn] | [title] | [proposed / accepted / superseded] |

Template: [[ADR-0000-Template]]

## 5. API conventions · T4+

| Topic | Rule |
|---|---|
| Style / versioning | [REST /v1 · GraphQL · …] |
| Auth | see [[SEC-00-Overview]] |
| Errors / pagination / idempotency | [rules] |
| Machine-readable spec | [OpenAPI path — source of truth] |

*Expands into:* [[API-Specification]]

## 6. Deployment view · T4+

```mermaid
flowchart LR
    CDN[CDN] --> LB[Load balancer] --> APP[App runtime] --> DB[(Managed DB)]
```

| Node | Runs | Environment(s) | Notes |
|---|---|---|---|
| [node] | [containers] | [staging / prod] | [ ] |

Owner of this section: devops-engineer. *Expands into:* [[Deployment-Diagrams]]

## 7. System quality-attribute scenarios · T5+

| ID | Attribute | Stimulus | Response measure | Tactic / ADR |
|---|---|---|---|---|
| QA-G.[n] | [availability] | [node failure] | [recover < N min] | [ ] |

*Expands into:* [[ASR-Catalog]]

## 8. External interfaces · T5+

| IF-ID | External system | Direction | Protocol / auth | Limits / SLA | Owner / contact |
|---|---|---|---|---|---|
| IF-[n] | [system] | [in / out] | [ ] | [ ] | [ ] |

*Expands into:* [[Interface-Control-Document]]

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [Draft] | [name / persona] | [summary] |
