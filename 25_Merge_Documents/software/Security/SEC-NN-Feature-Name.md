---
title: "SEC-NN Feature Name"
document_type: Kit Template
kit_chapter: S7
kit_file: SEC-NN
kit_role: unit
kit_unit: feature
unit_id: "F-[NN]"
catalog_sections: "§1 feature threats, §2, §6 design review, §7"
from_tier: 4
owner_persona: security-engineer
reviewer_persona: [software-architect]
reads: [SRS-NN-Feature-Name, SDD-NN-Feature-Name, SEC-00-Overview]
expands_into: [Security-Requirements-Specification, Secure-Design-Review-Report, Risk-Treatment-Plan, Risk-Assessment-Report-Security, Abuse-Misuse-Cases]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s7, security, feature]
---

# SEC-[NN] · [Feature Name] — [Project Name]

> **Copy as** `SEC-[NN]-[Feature-Name].md` (same NN as the SRS) for **security-sensitive features only**, and list it in [[SEC-00-Overview]].
> **Owner:** [[R12-Security-Engineer|security-engineer]] · **Reviewers:** [[R04-Software-Architect|software-architect]] · **From tier:** T4
> **This file is the complete security analysis for F-[NN].**

| Field | Value |
|---|---|
| Feature | [[SRS-NN-Feature-Name\|SRS-NN]] · design [[SDD-NN-Feature-Name\|SDD-NN]] |
| Why sensitive | [auth / payment / personal data / upload / external input] |

## 1. Assets and boundaries touched

| Asset | Boundary crossed | Data classification (B4) |
|---|---|---|
| [ ] | [ ] | [ ] |

## 2. Threats (STRIDE)

| ID | Element / flow | STRIDE | Threat | Likelihood | Impact | Mitigation | Status |
|---|---|---|---|---|---|---|---|
| T-[NN].[n] | [endpoint / flow] | [S/T/R/I/D/E] | [ ] | [H/M/L] | [H/M/L] | [→ SEC-R-NN.n] | [open / mitigated] |

## 3. Security requirements

These are traced in TR-NN like any other requirement.

| ID | Requirement | From threat | ASVS ref | Verified by |
|---|---|---|---|---|
| SEC-R-[NN].[n] | [ ] | T-[NN].[n] | [V-x.y] | [TC / scan / review] |

*Expands into:* [[Security-Requirements-Specification]]

## 4. Abuse cases and risk treatment · T5+

| ID | As an attacker I want to … | Countermeasure | Residual risk | Accepted by |
|---|---|---|---|---|
| AB-[NN].[n] | [ ] | SEC-R-[NN].[n] | [H/M/L] | [role] |

*Expands into:* [[Abuse-Misuse-Cases]], [[Risk-Treatment-Plan]], [[Risk-Assessment-Report-Security]]

## 5. Secure design review · T5+

| Date | Reviewer | Findings | Decision |
|---|---|---|---|
| [YYYY-MM-DD] | [ ] | [ ] | [approved / changes] |

*Expands into:* [[Secure-Design-Review-Report]]
