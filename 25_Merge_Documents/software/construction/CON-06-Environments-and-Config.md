---
title: "CON-06 Environments and Config"
document_type: Kit Template
kit_chapter: S4
kit_file: CON-06
catalog_sections: "§8"
from_tier: 4
owner_persona: devops-engineer
reviewer_persona: [security-engineer]
reads: [AGENTS]
expands_into: [Configuration-Management-Plan]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s4, construction]
---

# CON-06 · Environments and Configuration — [Project Name]

> **Owner:** [[R15-DevOps-Engineer|devops-engineer]] · **Reviewers:** [[R12-Security-Engineer|security-engineer]] · **From tier:** T4 · **Entry:** [[AGENTS]]
> *Expands into:* [[Configuration-Management-Plan]]

## 1. Environments

| Environment | Purpose | URL | Deployed from | Data |
|---|---|---|---|---|
| local | development | localhost | working copy | seed / fake |
| [staging] | [pre-release test] | [URL] | [branch / tag] | [masked copy / fake] |
| production | live | [URL] | [tag] | real |

## 2. Configuration items

| Item | Where stored | Changed by | Versioned? |
|---|---|---|---|
| App config | [env vars / file] | [role] | [yes] |
| Secrets | [secret manager] | [role] | [rotation every N days] |
| Infrastructure | [IaC path] | [role] | [yes] |
| Feature flags | [service / file] | [role] | [ ] |
