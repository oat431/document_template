---
title: "F4 Auditor Fleet"
document_type: Kit Fleet
fleet: auditor
lead: qa-lead
members: [qa-lead, qa-engineer, security-engineer, compliance-officer, safety-engineer]
created: 2026-12-07
tags: [kit-role, fleet, auditor]
---

# F4 · Auditor Fleet

> **Index:** [[R00-Roles-Index]] · **Lead:** [[R10-QA-Lead|qa-lead]] · **Gets work from:** Worker Fleet · **Hands work to:** Operator Fleet

**Job:** Checks it independently: tests, release verdicts, security, privacy and safety. Never audits its own work.

## Positions

| # | Position | Owns | Own agent from |
|---|---|---|---|
| R10 | [[R10-QA-Lead\|qa-lead]] | TP-00, TR-00, TR-NN, G1 | T3 |
| R11 | [[R11-QA-Engineer\|qa-engineer]] | TP-NN | T4 |
| R12 | [[R12-Security-Engineer\|security-engineer]] | CON-05, SEC-00, SEC-NN | T4 |
| R13 | [[R13-Privacy-and-Compliance-Officer\|compliance-officer]] | B4, G3 | T3 |
| R14 | [[R14-Safety-and-Assurance-Engineer\|safety-engineer]] | G2 | T7 |

## Fleet rules

- The lead (qa-lead) settles disagreements inside the fleet. Disagreements between fleets go to the project-manager.
- Each position edits only its own files; the rest of the fleet reviews or comments.
- At small tiers the whole fleet may be one agent wearing several positions; see the hats table in [[R00-Roles-Index]].
- Independence: an auditor never owns the code or design it checks, and never signs off its own work.
