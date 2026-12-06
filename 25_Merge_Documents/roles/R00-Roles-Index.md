---
title: "R00 Roles Index"
document_type: Kit Role Index
created: 2026-12-07
tags: [kit-role, index]
---

# R00 · Roles: who owns each document

> **What this is:** one position per document, for a fleet where each agent holds one position. Every kit file has exactly **one owner** (only they edit it) and one or more **reviewers**.
> **Used by:** `owner_persona` and `reviewer_persona` in every template's frontmatter. **Templates:** [[00_Merge-Documents-Index]]

## Fleets

The 17 positions are grouped into five fleets by what they do. Work flows left to right; problems flow back.

```text
Manager ──goals, scope──> Designer ──specs──> Worker ──builds──> Auditor ──verdict──> Operator ──> users
   ^                                            ^                   │
   └──────── change requests, risks ────────────┴──── defects ──────┘
```

| Fleet | Job | Lead | Positions |
|---|---|---|---|
| [[F1-Manager-Fleet\|Manager Fleet]] | Decides why and when: goals, scope, plan, agreements, change approval and closure. | project-manager | product-manager, project-manager |
| [[F2-Designer-Fleet\|Designer Fleet]] | Decides what to build and how it fits together, before code is written: requirements, architecture, experience. | software-architect | business-analyst, software-architect, ux-designer |
| [[F3-Worker-Fleet\|Worker Fleet]] | Builds it: code rules, feature designs, code, data pipelines and AI features. | tech-lead | tech-lead, software-engineer, data-engineer, ml-engineer |
| [[F4-Auditor-Fleet\|Auditor Fleet]] | Checks it independently: tests, release verdicts, security, privacy and safety. Never audits its own work. | qa-lead | qa-lead, qa-engineer, security-engineer, compliance-officer, safety-engineer |
| [[F5-Operator-Fleet\|Operator Fleet]] | Ships it, runs it and explains it: environments, releases, changelog, runbook, user guide. | devops-engineer | devops-engineer, site-reliability-engineer, technical-writer |

**Fleet rules**

1. Auditors are independent: they never own the code or design they check, and never sign off their own work.
2. Each fleet's lead settles disagreements inside the fleet. Disagreements between fleets go to the project-manager.
3. Folders under `roles/` follow the fleets, and position numbers run in fleet order (R01–R02 manager, R03–R05 designer, R06–R09 worker, R10–R14 auditor, R15–R17 operator).

## Positions

| # | Position | Fleet | Owns | Own agent from | Current AI-SDLC persona |
|---|---|---|---|---|---|
| 01 | [[R01-Product-Manager\|product-manager]] | manager | B1 | T1 | product-owner |
| 02 | [[R02-Project-Manager\|project-manager]] | manager | B2, B3, B5 | T3 | product-owner |
| 03 | [[R03-Business-Analyst\|business-analyst]] | designer | SRS-00, SRS-NN | T5 | product-owner |
| 04 | [[R04-Software-Architect\|software-architect]] | designer | ADR, SDD-00 | T5 | full-stack-developer |
| 05 | [[R05-UX-UI-Designer\|ux-designer]] | designer | UX-00, UX-NN | T3 | ui-ux-designer |
| 06 | [[R06-Tech-Lead\|tech-lead]] | worker | AGENTS, CON-01, CON-02, CON-03, CON-04 | T1 | full-stack-developer |
| 07 | [[R07-Software-Engineer\|software-engineer]] | worker | SDD-NN | T4 | full-stack-developer |
| 08 | [[R08-Data-Engineer\|data-engineer]] | worker | DATA-00, DATA-NN | T4 | data-engineer |
| 09 | [[R09-ML-LLMOps-Engineer\|ml-engineer]] | worker | AI-00, AI-NN | T2 | llmops |
| 10 | [[R10-QA-Lead\|qa-lead]] | auditor | TP-00, TR-00, TR-NN, G1 | T3 | qa-engineer |
| 11 | [[R11-QA-Engineer\|qa-engineer]] | auditor | TP-NN | T4 | qa-engineer |
| 12 | [[R12-Security-Engineer\|security-engineer]] | auditor | CON-05, SEC-00, SEC-NN | T4 | security-engineer |
| 13 | [[R13-Privacy-and-Compliance-Officer\|compliance-officer]] | auditor | B4, G3 | T3 | security-engineer |
| 14 | [[R14-Safety-and-Assurance-Engineer\|safety-engineer]] | auditor | G2 | T7 | qa-engineer |
| 15 | [[R15-DevOps-Engineer\|devops-engineer]] | operator | CON-06, O1, O3, SDD-00 §6 | T3 | devops-engineer |
| 16 | [[R16-Site-Reliability-Engineer\|site-reliability-engineer]] | operator | O2 | T4 | devops-engineer |
| 17 | [[R17-Technical-Writer\|technical-writer]] | operator | O4 | T5 | full-stack-developer |

## Document → owner and reviewers

| Document | Owner | Reviewers |
|---|---|---|
| [[B1-Product-Brief]] | [[R01-Product-Manager\|product-manager]] | [[R02-Project-Manager\|project-manager]] |
| [[B2-Project-Plan]] | [[R02-Project-Manager\|project-manager]] | [[R01-Product-Manager\|product-manager]] |
| [[B3-Agreements]] | [[R02-Project-Manager\|project-manager]] | [[R13-Privacy-and-Compliance-Officer\|compliance-officer]] |
| [[B4-Privacy-and-Compliance]] | [[R13-Privacy-and-Compliance-Officer\|compliance-officer]] | [[R12-Security-Engineer\|security-engineer]] |
| [[B5-Outcome-and-Closure]] | [[R02-Project-Manager\|project-manager]] | [[R01-Product-Manager\|product-manager]] |
| [[AGENTS]] | [[R06-Tech-Lead\|tech-lead]] | [[R04-Software-Architect\|software-architect]] |
| [[CON-01-Conventions]] | [[R06-Tech-Lead\|tech-lead]] | [[R04-Software-Architect\|software-architect]] |
| [[CON-02-Git-Workflow]] | [[R06-Tech-Lead\|tech-lead]] | [[R15-DevOps-Engineer\|devops-engineer]] |
| [[CON-03-Build-and-Dependencies]] | [[R06-Tech-Lead\|tech-lead]] | [[R15-DevOps-Engineer\|devops-engineer]] |
| [[CON-04-Code-Review]] | [[R06-Tech-Lead\|tech-lead]] | [[R10-QA-Lead\|qa-lead]] |
| [[CON-05-Secure-Coding]] | [[R12-Security-Engineer\|security-engineer]] | [[R06-Tech-Lead\|tech-lead]] |
| [[CON-06-Environments-and-Config]] | [[R15-DevOps-Engineer\|devops-engineer]] | [[R12-Security-Engineer\|security-engineer]] |
| [[ADR-0000-Template]] | [[R04-Software-Architect\|software-architect]] | [[R06-Tech-Lead\|tech-lead]] |
| [[SRS-00-Overview]] | [[R03-Business-Analyst\|business-analyst]] | [[R01-Product-Manager\|product-manager]] |
| [[SRS-NN-Feature-Name]] | [[R03-Business-Analyst\|business-analyst]] | [[R01-Product-Manager\|product-manager]], [[R10-QA-Lead\|qa-lead]] |
| [[SDD-00-Overview]] | [[R04-Software-Architect\|software-architect]] | [[R06-Tech-Lead\|tech-lead]] |
| [[SDD-NN-Feature-Name]] | [[R07-Software-Engineer\|software-engineer]] | [[R04-Software-Architect\|software-architect]] |
| [[UX-00-Overview]] | [[R05-UX-UI-Designer\|ux-designer]] | [[R01-Product-Manager\|product-manager]] |
| [[UX-NN-Feature-Name]] | [[R05-UX-UI-Designer\|ux-designer]] | [[R03-Business-Analyst\|business-analyst]] |
| [[TP-00-Strategy]] | [[R10-QA-Lead\|qa-lead]] | [[R06-Tech-Lead\|tech-lead]] |
| [[TP-NN-Feature-Name]] | [[R11-QA-Engineer\|qa-engineer]] | [[R10-QA-Lead\|qa-lead]] |
| [[TR-00-Overview]] | [[R10-QA-Lead\|qa-lead]] | [[R02-Project-Manager\|project-manager]] |
| [[TR-NN-Release]] | [[R10-QA-Lead\|qa-lead]] | [[R02-Project-Manager\|project-manager]] |
| [[SEC-00-Overview]] | [[R12-Security-Engineer\|security-engineer]] | [[R04-Software-Architect\|software-architect]] |
| [[SEC-NN-Feature-Name]] | [[R12-Security-Engineer\|security-engineer]] | [[R04-Software-Architect\|software-architect]] |
| [[DATA-00-Overview]] | [[R08-Data-Engineer\|data-engineer]] | [[R04-Software-Architect\|software-architect]] |
| [[DATA-NN-Pipeline-Name]] | [[R08-Data-Engineer\|data-engineer]] | [[R13-Privacy-and-Compliance-Officer\|compliance-officer]] |
| [[AI-00-Overview]] | [[R09-ML-LLMOps-Engineer\|ml-engineer]] | [[R04-Software-Architect\|software-architect]] |
| [[AI-NN-Feature-Name]] | [[R09-ML-LLMOps-Engineer\|ml-engineer]] | [[R12-Security-Engineer\|security-engineer]] |
| [[O1-Release-and-Deployment]] | [[R15-DevOps-Engineer\|devops-engineer]] | [[R16-Site-Reliability-Engineer\|site-reliability-engineer]] |
| [[O2-Runbook]] | [[R16-Site-Reliability-Engineer\|site-reliability-engineer]] | [[R15-DevOps-Engineer\|devops-engineer]] |
| [[O3-CHANGELOG]] | [[R15-DevOps-Engineer\|devops-engineer]] | [[R02-Project-Manager\|project-manager]] |
| [[O4-User-Guide]] | [[R17-Technical-Writer\|technical-writer]] | [[R05-UX-UI-Designer\|ux-designer]] |
| [[G1-Quality-Management]] | [[R10-QA-Lead\|qa-lead]] | [[R02-Project-Manager\|project-manager]] |
| [[G2-Safety-and-Assurance]] | [[R14-Safety-and-Assurance-Engineer\|safety-engineer]] | [[R10-QA-Lead\|qa-lead]] |
| [[G3-Compliance-Package]] | [[R13-Privacy-and-Compliance-Officer\|compliance-officer]] | [[R02-Project-Manager\|project-manager]] |
| [[SDD-00-Overview]] §6 Deployment view | [[R15-DevOps-Engineer\|devops-engineer]] | owner of the file |

## Per feature: who works in which order

```text
business-analyst    SRS-NN ─┬─> software-engineer  SDD-NN ─┐
                            └─> ux-designer        UX-NN  ─┼─> qa-engineer TP-NN ─> security-engineer SEC-NN (sensitive only)
                                                              │
per release:  qa-lead TR-NN ─> devops-engineer O1 + O3 ─> technical-writer O4 ─> site-reliability-engineer O2
```

Each step starts when the files in its `reads` are at least `Review`. Questions go to the feature's SRS-NN §6, which the business analyst answers.

## Small teams: one agent, several positions

Positions are hats, not headcount. At small tiers one agent wears several; the file's `owner_persona` stays the same, so the fleet can split later without editing documents.

| Tier | Positions |
|---|---|
| T1–T2 | product-manager covers project-manager, business-analyst · tech-lead covers software-architect, software-engineer · ml-engineer only with an AI feature |
| T3 | + qa-lead (also qa-engineer) · devops-engineer (also site-reliability-engineer) · ux-designer (also technical-writer) when there is a UI · compliance-officer when personal data is stored · project-manager for `client` work |
| T4 | + project-manager · software-engineer · security-engineer · qa-engineer · site-reliability-engineer · data-engineer when there are pipelines. business-analyst stays with product-manager, software-architect with tech-lead, technical-writer with ux-designer |
| T5 | + business-analyst · software-architect · technical-writer: every position is its own agent except safety-engineer |
| T6 | every position separate; several software-engineer and qa-engineer agents in parallel, one per feature |
| T7 | + safety-engineer, independent of the engineers it assures |

## Mapping to the current AI-SDLC fleet

Until the new fleet exists, each position runs on the persona in the last column of the Positions table. That covers all 17 positions with the 8 existing personas; no SOUL files need to change for this.

## Rules

1. One owner per file. Reviewers comment; they don't edit.
2. A position may own sections of another file only where the Document table says so (SDD-00 §6).
3. Changing an owner means changing this index and the file's `owner_persona` together.
