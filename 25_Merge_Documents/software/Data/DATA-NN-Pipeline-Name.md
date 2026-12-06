---
title: "DATA-NN Pipeline Name"
document_type: Kit Template
kit_chapter: S8
kit_file: DATA-NN
kit_role: unit
kit_unit: pipeline
unit_id: "DP-[NN]"
catalog_sections: "§2, §3, §4, §5 model, §7"
from_tier: 4
owner_persona: data-engineer
reviewer_persona: [compliance-officer]
reads: [DATA-00-Overview]
expands_into: [ETL-ELT-Specification, Data-Replication-Synchronization-Spec, Data-Quality-Rules, Data-Quality-Strategy, Data-Cleansing-Specification, Data-Lineage-Documentation, Data-Catalog, Dimensional-Model, Data-Profiling-Report, Data-Quality-Issue-Log, Data-Quality-Scorecard]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s8, data, pipeline]
---

# DATA-[NN] · [Pipeline Name] — [Project Name]

> **Copy as** `DATA-[NN]-[Pipeline-Name].md` and list it in [[DATA-00-Overview]].
> **Owner:** [[R08-Data-Engineer|data-engineer]] · **Reviewers:** [[R13-Privacy-and-Compliance-Officer|compliance-officer]] · **From tier:** T4
> **This file is the complete spec for one pipeline / data product.**

## 1. Purpose and flow

| Field | Value |
|---|---|
| Source(s) → target | [A, B → C] |
| Schedule / trigger | [cron / event] |
| Serves | [report / feature F-NN / API] |
| Idempotent / backfill | [yes / how] |
| On failure | [retry / alert / quarantine] |
| Code path | [path] |

*Expands into:* [[ETL-ELT-Specification]], [[Data-Replication-Synchronization-Spec]]

## 2. Transformations

| Step | Input | Logic | Output |
|---|---|---|---|
| 1 | [ ] | [ ] | [ ] |

## 3. Data quality and cleansing

| ID | Field | Dimension | Rule | Threshold | On breach |
|---|---|---|---|---|---|
| DQ-[NN].[n] | [dataset.field] | [completeness / validity / uniqueness / timeliness] | [ ] | [N %] | [block / alert] |

| Issue pattern | Cleansing fix |
|---|---|
| [ ] | [ ] |

*Expands into:* [[Data-Quality-Rules]], [[Data-Quality-Strategy]], [[Data-Cleansing-Specification]]

## 4. Lineage and catalog entry

| Target field | Derived from | Transformation |
|---|---|---|
| [ ] | [ ] | [ ] |

**Catalog entry:** owner [ ], refresh [ ], classification [B4 class]

*Expands into:* [[Data-Lineage-Documentation]], [[Data-Catalog]]

## 5. Model · if analytics

| Fact / table | Grain | Dimensions | Measures |
|---|---|---|---|
| [ ] | [one row per …] | [ ] | [ ] |

*Expands into:* [[Dimensional-Model]]

## 6. Quality records

| Period | Profiling summary | Score | Open issues (tracker) |
|---|---|---|---|
| [YYYY-MM] | [ ] | [N %] | [link] |

*Expands into:* [[Data-Profiling-Report]], [[Data-Quality-Issue-Log]], [[Data-Quality-Scorecard]]
