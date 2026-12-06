---
title: "TR-NN Release"
document_type: Kit Template
kit_chapter: S6
kit_file: TR-NN
kit_role: unit
kit_unit: release
unit_id: "[vX.Y.Z]"
catalog_sections: "§1, §2, §3, §4, §5, §6, §7, §8"
from_tier: 4
owner_persona: qa-lead
reviewer_persona: [project-manager]
reads: [TR-00-Overview, TP-00-Strategy, SRS-00-Overview]
expands_into: [Test-Report, Test-Completion-Report, Requirements-Traceability-Matrix, Traceability-Matrix-Req-Tests, Defect-Report, UAT-Sign-off, SAST-Report, SCA-Report, Requirements-Verified, Requirements-Validated, Verification-Reports, Validation-Reports, Coverage-Report, Performance-Test-Report, Security-Test-Report, DAST-Report, Penetration-Test-Report]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Final]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s6, test-record, release]
---

# TR-[NN] · Release [vX.Y.Z] — [Project Name]

> **Copy as** `TR-[NN]-Release-v[X]-[Y]-[Z].md` and list it in [[TR-00-Overview]]. Once the release ships, this file is a record: append corrections, never rewrite it.
> **Owner:** [[R10-QA-Lead|qa-lead]] · **Reviewers:** [[R02-Project-Manager|project-manager]] · **From tier:** T4
> **This file is the complete test record for one release.** Raw run logs stay in CI. Link them.

## 1. Summary

| Item | Value |
|---|---|
| Build / commit | [sha · CI run link] |
| Features in this release | F-[NN], F-[NN] |
| Tests run / passed / failed / skipped | [n / n / n / n] |
| Regression suite | [pass / fail] |
| Known issues shipped | [list + reason] |
| Verdict | [go / no-go] — by [persona / person], [YYYY-MM-DD] |

*Expands into:* [[Test-Report]], [[Test-Completion-Report]]

## 2. Traceability

Generate from test tags where possible.

| Requirement | Feature | Test cases | Result |
|---|---|---|---|
| AC-[NN].[n].[n] | F-[NN] | TC-[NN].[n] | [pass / fail / not run] |
| NFR-[NN].[n] / NFR-G.[n] | F-[NN] / all | TC-[NN].[n] | [ ] |

**Coverage:** [n of N requirements in this release have ≥ 1 passing test]

*Expands into:* [[Requirements-Traceability-Matrix]], [[Traceability-Matrix-Req-Tests]]

## 3. Defects

| Severity | Found | Fixed | Open (shipped) | Escaped from last release |
|---|---|---|---|---|
| Critical / High / Medium / Low | [n] | [n] | [n] | [n] |

Open defects shipped: [tracker links + reason]

*Expands into:* [[Defect-Report]]

## 4. UAT sign-off · `client`

| Story / deliverable | Result | Comment |
|---|---|---|
| US-[NN].[n] | [accepted / rejected / deferred] | [ ] |

Change requests raised: [CR-nn → [[O3-CHANGELOG]]]
**Accepted by (client):** [name, role, date, approval ref] · **Supplier:** [name, role]

*Expands into:* [[UAT-Sign-off]]

## 5. Static and dependency scans

| Scan | High / critical open | Accepted risks (reason, expiry) |
|---|---|---|
| SAST | [n] | [ ] |
| SCA | [n] | [ ] |

*Expands into:* [[SAST-Report]], [[SCA-Report]]

## 6. Verification and validation results · T5+

| Item | V or V | Method | Result | Issues |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

*Expands into:* [[Requirements-Verified]], [[Requirements-Validated]], [[Verification-Reports]], [[Validation-Reports]]

## 7. Non-functional results · T5+

| NFR / test | Target | Result | Pass? | Report |
|---|---|---|---|---|
| NFR-[..] load test | [p95 < N ms] | [value] | [ ] | [link] |
| Code coverage | [N %] | [value] | [ ] | [link] |
| DAST | [no high+] | [value] | [ ] | [link] |

*Expands into:* [[Coverage-Report]], [[Performance-Test-Report]], [[Security-Test-Report]], [[DAST-Report]]

## 8. Penetration test · T5+

| Date / tester | Scope | Findings (crit / high / med / low) | Full report (secure location) |
|---|---|---|---|
| [ ] | [ ] | [n / n / n / n] | [link] |

*Expands into:* [[Penetration-Test-Report]]
