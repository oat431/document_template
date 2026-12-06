---
title: "DATA-00 Overview"
document_type: Kit Template
kit_chapter: S8
kit_file: DATA-00
kit_role: index
catalog_sections: "index + project-wide: §1 architecture, §5 modeling standards, §6 report catalog, §8 models, §9 governance"
from_tier: 4
owner_persona: data-engineer
reviewer_persona: [software-architect]
reads: [SDD-00-Overview, B4-Privacy-and-Compliance]
expands_into: [Data-Architecture-Blueprint, Data-Integration-Architecture, Data-Modeling-Standards, Data-Standards, Data-Model-Review-Records, Report-Dashboard-Catalog, Content-Classification-Taxonomy, Reference-Data-Catalog, Conceptual-Data-Model-CDM, Logical-Data-Model-LDM, Physical-Data-Model-PDM, Data-Model-Scorecard, Data-Governance-Charter, Data-Governance-Operating-Framework, Data-Governance-Strategy, Data-Policy, Data-Stewardship-Assignment, Analytics-Governance-Policy, Data-Interface-Agreement-DIA, Data-Technology-Roadmap]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s8, data, index]
---

# DATA-00 · Data Overview — [Project Name]

> **Owner:** [[R08-Data-Engineer|data-engineer]] · **Reviewers:** [[R04-Software-Architect|software-architect]] · **From tier:** T4, **only when data-intensive** (pipelines, analytics, several sources). A plain CRUD app keeps its data model in [[SDD-00-Overview]] §3 and skips this folder.
> **How this folder works:** the unit is a **pipeline / data product**, not a feature. Each one has a **complete spec** in `DATA-NN-<Pipeline-Name>.md` ([[DATA-NN-Pipeline-Name]] is the template). This file holds the landscape, standards and governance.

## 1. Pipeline index

| ID | Pipeline / data product | DATA doc | Source → target | Owner | Status |
|---|---|---|---|---|---|
| DP-[01] | [name] | [[DATA-NN-Pipeline-Name\|DATA-01-…]] | [A → B] | [ ] | [ ] |

## 2. Data landscape

```mermaid
flowchart LR
    S1[Source A] --> I[Ingest] --> R[(Raw)] --> T[Transform] --> C[(Curated)] --> BI[Reports / API]
```

| Store | Purpose | Technology | Retention | Personal data? (→ B4) |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

*Expands into:* [[Data-Architecture-Blueprint]], [[Data-Integration-Architecture]]

## 3. Modeling standards

| Topic | Standard |
|---|---|
| Naming / keys / time / money | [rules] |
| Model reviews | [who approves schema changes] |

*Expands into:* [[Data-Modeling-Standards]], [[Data-Standards]], [[Data-Model-Review-Records]]

## 4. Reports, taxonomy and reference data

| Report / dashboard | Audience | Fed by | Link |
|---|---|---|---|
| [ ] | [ ] | DP-[NN] | [URL] |

| Code list / taxonomy | Source | Owner |
|---|---|---|
| [ ] | [ ] | [ ] |

*Expands into:* [[Report-Dashboard-Catalog]], [[Content-Classification-Taxonomy]], [[Reference-Data-Catalog]]

## 5. Conceptual and logical models · T5+

| Level | Location | Last reviewed |
|---|---|---|
| Conceptual / logical / physical | [links] | [YYYY-MM-DD] |

*Expands into:* [[Conceptual-Data-Model-CDM]], [[Logical-Data-Model-LDM]], [[Physical-Data-Model-PDM]], [[Data-Model-Scorecard]]

## 6. Governance · T5+

| Data domain | Owner | Steward | Access rule | Sharing agreement |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [DIA link] |

**Roadmap:** Now [ ] · Next [ ] · Later [ ]

*Expands into:* [[Data-Governance-Charter]], [[Data-Governance-Operating-Framework]], [[Data-Governance-Strategy]], [[Data-Policy]], [[Data-Stewardship-Assignment]], [[Analytics-Governance-Policy]], [[Data-Interface-Agreement-DIA]], [[Data-Technology-Roadmap]]
