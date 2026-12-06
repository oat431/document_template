---
title: "TP-00 Strategy"
document_type: Kit Template
kit_chapter: S5
kit_file: TP-00
kit_role: index
catalog_sections: "index + project-wide: §1 strategy, §3 regression policy, §4 test-data rules, §5 V&V plan, §7 TDD and test doubles"
from_tier: 3
owner_persona: qa-lead
reviewer_persona: [tech-lead]
reads: [SRS-00-Overview]
expands_into: [Test-Strategy, Test-Plan, Regression-Test-Suite, Test-Data, Verification-Plan, Validation-Plan, VandV-Plan, TDD-Test-Cases, Mock-Stub-Driver-Specifications]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s5, test-plan, index]
---

# TP-00 · Test Strategy — [Project Name]

> **Owner:** [[R10-QA-Lead|qa-lead]] · **Reviewers:** [[R06-Tech-Lead|tech-lead]] · **From tier:** T3 · **ISO 29110:** Test Cases and Test Procedures · **ISO/IEC/IEEE 29119**
> **How this folder works:** this file holds the strategy for the whole project. Each feature gets a **complete test plan** in `TP-NN-<Feature-Name>.md` ([[TP-NN-Feature-Name]] is the template, from T4), with the same `NN` as its SRS.

## 1. Test plan index · T4+

| F-ID | Feature | Test plan | Cases | Automated % | Status |
|---|---|---|---|---|---|
| F-[01] | [Feature name] | [[TP-NN-Feature-Name\|TP-01-…]] | [n] | [N %] | [draft / ready / passing] |

## 2. Test levels

| Level | Covers | Tool | Written by | Runs in | Target |
|---|---|---|---|---|---|
| Unit | [ ] | [ ] | software-engineer | every PR | [coverage N %] |
| Integration | [API + DB] | [ ] | software-engineer | every PR | [ ] |
| End-to-end | [critical flows] | [ ] | qa-engineer | main / nightly | [ ] |
| Non-functional | [load, a11y, security] | [ ] | qa-engineer / security-engineer | before release | [NFR targets] |
| UAT · `client` | acceptance | manual | client + qa | per milestone | all AC |

## 3. Quality gates

| Gate | Blocks | Rule |
|---|---|---|
| PR | merge | [lint + unit + integration green; coverage not lower] |
| Release | deploy | [E2E + regression green; no open high or critical defects] |

*Expands into:* [[Test-Strategy]], [[Test-Plan]]

## 4. Regression policy · T4+

- **Suite:** tests tagged `@regression` in each TP-NN · **Command / job:** [ ] · **Runs:** [before every release] · **Max duration:** [N min]

*Expands into:* [[Regression-Test-Suite]]

## 5. Test-data rules · T4+

- No real personal data outside production (see [[B4-Privacy-and-Compliance]]).
- Seeds / factories at [path]. Test accounts live in [seed file / secret store], never in docs.

*Expands into:* [[Test-Data]]

## 6. Verification and validation plan · T5+

| Item | V or V | Method | When | Evidence |
|---|---|---|---|---|
| [SRS set] | Verification | [review] | [before M1] | TR-NN §6 |
| [release] | Validation | [pilot with users] | [after M2] | TR-NN §6 |

*Expands into:* [[Verification-Plan]], [[Validation-Plan]], [[VandV-Plan]]

## 7. TDD and test doubles · T5+

- **TDD applies to:** [domain logic / bug fixes: failing test first]
- **May mock:** [external services, clock] · **Must not mock:** [own DB in integration tests]

*Expands into:* [[TDD-Test-Cases]], [[Mock-Stub-Driver-Specifications]]

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [Draft] | [name / persona] | [summary] |
