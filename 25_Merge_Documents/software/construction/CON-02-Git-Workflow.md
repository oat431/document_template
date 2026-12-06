---
title: "CON-02 Git Workflow"
document_type: Kit Template
kit_chapter: S4
kit_file: CON-02
catalog_sections: "§4"
from_tier: 2
owner_persona: tech-lead
reviewer_persona: [devops-engineer]
reads: [AGENTS]
expands_into: [Commit-Messages-Changelog, SCMP]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s4, construction]
---

# CON-02 · Git Workflow — [Project Name]

> **Owner:** [[R06-Tech-Lead|tech-lead]] · **Reviewers:** [[R15-DevOps-Engineer|devops-engineer]] · **From tier:** T2 · **Entry:** [[AGENTS]]
> *Expands into:* [[Commit-Messages-Changelog]], [[SCMP]]

| Topic | Rule |
|---|---|
| Branching | [trunk-based / GitHub flow]; branch name `[type]/[ticket]-[slug]` |
| Commits | [Conventional Commits: `feat:`, `fix:`, …] |
| Pull requests | [size limit, template, linked story ID] |
| Merge | [squash / rebase]; [who may merge] |
| Versioning | [SemVer]; tags `v[X.Y.Z]` |
| Protected branches | [main: CI green + N review(s)] |
| Agent rule | [one agent per branch; never force-push shared branches] |
