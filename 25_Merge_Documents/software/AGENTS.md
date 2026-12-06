---
title: "AGENTS"
document_type: Kit Template
kit_chapter: S4
kit_file: AGENTS
catalog_sections: "§1 run, build, test"
from_tier: 1
owner_persona: tech-lead
reviewer_persona: [software-architect]
reads: []
expands_into: [README-Developer-Guide, Build-Scripts]
created: 2026-12-06
tags: [kit-template, s4, agents, construction]
---

# AGENTS.md — [Project Name]

> **Copy to the repository root.** This is the first file every agent reads, so keep it under about 150 lines. Detailed rules live in `docs/software/construction/` and are linked below.
> **Owner:** [[R06-Tech-Lead|tech-lead]] · **Reviewers:** [[R04-Software-Architect|software-architect]] · **From tier:** T1
> *Expands into:* [[README-Developer-Guide]], [[Build-Scripts]]

## Project

- **What:** [one line — from B1 §1]
- **Tier / context:** [T4 / product]
- **Docs root:** `docs/` → start at `docs/software/SRS/SRS-00-Overview.md`

## Stack

| Layer | Technology | Version |
|---|---|---|
| [language / framework] | [ ] | [ ] |
| [database] | [ ] | [ ] |

## Commands

```bash
[setup command]        # install dependencies
[run command]          # start locally
[test command]         # run tests
[lint command]         # lint / format
[build command]        # production build
```

## Environment

- Copy `.env.example` → `.env`. Never commit `.env`.
- Required variables: [list names only, never values]

## Rules for agents

1. One agent owns one file at a time: a feature file (`*-NN-*`) or an index (`*-00-*`). Edit only the files your position owns (see each file's `owner_persona` and `docs/roles/`). Raise questions in the feature's SRS-NN §6, or in [[SRS-00-Overview]] §6 if they cross features.
2. Follow [[CON-01-Conventions]] and [[CON-02-Git-Workflow]].
3. A story is done only when the DoD in [[SRS-00-Overview]] §5 (plus the feature's SRS-NN §5) is met.
4. Record decisions as ADRs in `docs/software/adr/`.
5. [project-specific rule]

## Where things are

Each software folder has a `-00-` index and one complete document per unit. **Feature F-NN uses the same NN in every folder.** To work on a feature, read its row in `SRS-00-Overview.md`, then the files with that number.

| Need | Index | Per unit |
|---|---|---|
| What to build | `docs/software/SRS/SRS-00-Overview.md` | `SRS-NN-<Feature>.md` |
| How it is designed | `docs/software/SDD/SDD-00-Overview.md` | `SDD-NN-<Feature>.md` |
| Screens | `docs/software/UX/UX-00-Overview.md` + Figma | `UX-NN-<Feature>.md` |
| How to test | `docs/software/Test-Plan/TP-00-Strategy.md` | `TP-NN-<Feature>.md` |
| What was tested | `docs/software/Test-Record/TR-00-Overview.md` | `TR-NN-Release-vX-Y-Z.md` |
| Security rules | `docs/software/Security/SEC-00-Overview.md` | `SEC-NN-<Feature>.md` (sensitive features) |
| How to deploy / operate | `docs/ops/` | — |

## Findings · T1 spikes only

[What the spike proved or disproved. Copy the answer to B1 §2.]
