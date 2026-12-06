---
title: "TR-00 Overview"
document_type: Kit Template
kit_chapter: S6
kit_file: TR-00
kit_role: index
catalog_sections: "index + standing rules: §3 defect severity, §5 scan thresholds, §2 traceability totals"
from_tier: 4
owner_persona: qa-lead
reviewer_persona: [project-manager]
reads: [TP-00-Strategy]
expands_into: [Defect-Log-Metrics, Static-Analysis-Reports]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s6, test-record, index]
---

# TR-00 · Test Record Overview — [Project Name]

> **Owner:** [[R10-QA-Lead|qa-lead]] · **Reviewers:** [[R02-Project-Manager|project-manager]] · **From tier:** T4 · **ISO 29110:** Test Report + Traceability Record + V&V results
> **How this folder works:** the unit here is a **release**, not a feature. Each release has one **complete test record** in `TR-NN-Release-vX-Y-Z.md` ([[TR-NN-Release]] is the template). `NN` is the release sequence (01, 02, …). This file lists the releases and holds the standing rules.

## 1. Release index

| TR | Release | Date | Verdict | Open high+ defects | Requirements covered |
|---|---|---|---|---|---|
| [[TR-NN-Release\|TR-01-…]] | [vX.Y.Z] | [YYYY-MM-DD] | [go / no-go] | [n] | [n / N] |

## 2. Defect severity

Individual defects live in the **tracker** ([URL], label `bug`).

| Severity | Definition | Fix target |
|---|---|---|
| Critical | [data loss, breach, system down] | [hotfix within N h] |
| High | [major feature broken, no workaround] | [next release] |
| Medium | [workaround exists] | [planned] |
| Low | [cosmetic] | [backlog] |

*Expands into:* [[Defect-Log-Metrics]]

## 3. Scan thresholds

| Scan | Tool | Runs | Fails the build at |
|---|---|---|---|
| Lint / static analysis | [ ] | every PR | [any error] |
| SAST | [ ] | every PR | [high+] |
| SCA (dependencies) | [ ] | every PR + daily | [high+ with fix available] |
| Secrets | [ ] | every push | [any] |

*Expands into:* [[Static-Analysis-Reports]]
