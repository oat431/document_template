---
title: "CON-03 Build and Dependencies"
document_type: Kit Template
kit_chapter: S4
kit_file: CON-03
catalog_sections: "§2, §7, §9 (T5)"
from_tier: 2
owner_persona: tech-lead
reviewer_persona: [devops-engineer]
reads: [AGENTS]
expands_into: [Dependency-Manifest, API-Documentation, SBOM, System-Bill-of-Materials]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s4, construction]
---

# CON-03 · Build and Dependencies — [Project Name]

> **Owner:** [[R06-Tech-Lead|tech-lead]] · **Reviewers:** [[R15-DevOps-Engineer|devops-engineer]] · **From tier:** T2 · **Entry:** [[AGENTS]]
> *Expands into:* [[Dependency-Manifest]], [[API-Documentation]], [[SBOM]], [[System-Bill-of-Materials]]

## 1. Dependency policy

- **Manifest / lockfile:** [path] — always committed
- **Adding a dependency:** [criteria: licence, maintenance, size; needs ADR if major]
- **Updates:** [bot / cadence]; security updates within [N days]
- **Allowed licences:** [list]

## 2. API documentation · T4+

- **Generated from:** [OpenAPI file / code annotations] · **Published at:** [URL / path]

## 3. SBOM · T5+

- **Format / tool:** [CycloneDX / SPDX via tool] · **Generated in:** [CI step] · **Stored at:** [artifact location]
