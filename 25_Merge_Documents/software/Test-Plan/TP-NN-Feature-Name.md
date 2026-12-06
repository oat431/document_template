---
title: "TP-NN Feature Name"
document_type: Kit Template
kit_chapter: S5
kit_file: TP-NN
kit_role: unit
kit_unit: feature
unit_id: "F-[NN]"
catalog_sections: "§2, §3 tags, §4 feature data, §6"
from_tier: 4
owner_persona: qa-engineer
reviewer_persona: [qa-lead]
reads: [SRS-NN-Feature-Name, SDD-NN-Feature-Name, TP-00-Strategy]
expands_into: [Test-Cases, Test-Suite, Test-Scripts-Automated, Integration-Plan-Reports]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s5, test-plan, feature]
---

# TP-[NN] · [Feature Name] — [Project Name]

> **Copy as** `TP-[NN]-[Feature-Name].md` (same NN as the SRS) and list it in [[TP-00-Strategy]].
> **Owner:** [[R11-QA-Engineer|qa-engineer]] · **Reviewers:** [[R10-QA-Lead|qa-lead]] · **From tier:** T4
> **This file is the complete test plan for F-[NN].** Strategy and gates come from TP-00.

| Field | Value |
|---|---|
| Tests | [[SRS-NN-Feature-Name\|SRS-NN]] — every AC and NFR of F-[NN] |
| Design | [[SDD-NN-Feature-Name\|SDD-NN]] |
| Test code | [path] |

## 1. Scope

- **In:** [stories / AC covered] · **Out:** [what is not tested here and why]
- **Risks to focus on:** [money / auth / data loss / concurrency]

## 2. Test cases

Automated tests *are* the cases. List them by ID and location. Write steps only for manual cases.

| TC ID | Verifies | Level | Auto / manual | Location or steps | Priority | Tags |
|---|---|---|---|---|---|---|
| TC-[NN].[n] | AC-[NN].[n].[n] | [unit / integ / e2e] | [auto] | [file :: test name] | [H/M/L] | [@regression] |
| TC-[NN].[n] | NFR-[NN].[n] | [perf] | [auto] | [ ] | [ ] | [ ] |

### Manual case TC-[NN].[n]

| Step | Action | Expected |
|---|---|---|
| 1 | [ ] | [ ] |

*Expands into:* [[Test-Cases]], [[Test-Suite]], [[Test-Scripts-Automated]]

## 3. Test data for this feature

| Dataset / fixture | Purpose | Source | Location |
|---|---|---|---|
| [name] | [ ] | [seed / factory] | [path] |

## 4. Integration tests · T5+

| Interface (IF-n / service) | Approach | Environment | Done when |
|---|---|---|---|
| [ ] | [contract test / sandbox] | [staging] | [ ] |

*Expands into:* [[Integration-Plan-Reports]]

## 5. Acceptance (UAT) script · `client`

| Step | Story | What the client does | Expected |
|---|---|---|---|
| 1 | US-[NN].[n] | [ ] | [ ] |
