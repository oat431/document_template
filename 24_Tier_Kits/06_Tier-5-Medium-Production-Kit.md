---
title: Tier 5 — Medium Production Kit
tags: [tier-kit, layer-2, tier-5, draft]
created: 2026-12-06
status: Draft
---

# 🔵 Tier 5 — Medium Production Kit

> **For:** multiple services or higher traffic; revenue or a user base that matters. 2–5 devs · 1K–100K users · ongoing.
> **Chapters:** 14 core · **Files:** 19 fixed + 3 per feature + 1 per release (old checklist: 322) · **Templates:** [[00_Merge-Documents-Index]] · **Catalog:** [[01_Chapter-Catalog]] · **Index:** [[00_Tier-Kits-Index]]

Same tree as [[05_Tier-4-Small-Production-Kit]], with **every section up to T5 switched on**. Two chapters change status:

| Change | Why |
|---|---|
| **B2 Project-Plan → ● for every context** (§1–9) | With 2–5 people, the plan coordinates the team, not just a client |
| **B4 Privacy-and-Compliance → ●** (§1–7) | A PIA and masking rules are expected at this user count |

## Sections that switch on at T5

| Chapter | New sections | Owner |
|---|---|---|
| B1 Product-Brief | §11 current → future state · §12 options/feasibility · §13 ConOps | product-owner |
| B2 Project-Plan | §8 forecasts · §9 stakeholder engagement / resources / risk process | product-owner |
| B4 Privacy-and-Compliance | §5 PIA · §6 masking · §7 compliance assessment | security-engineer |
| B5 Outcome-and-Closure | §5 benefits tracking | product-owner |
| S1 SRS | §10 use cases · §11 formal BRD | product-owner |
| S2a adr/ | §2 options and rationale | full-stack-developer |
| S2 Design | §7 quality-attribute scenarios · §8 interface control · §9 detailed design · §10 design review | full-stack-developer |
| S3 UX-Spec | T5+ expansion: design system, tokens, wireframes, A/B tests | ui-ux-designer |
| S4 AGENTS.md | §9 SBOM | full-stack-developer |
| S5 Test-Plan | §5 V&V plan · §6 integration plan · §7 TDD/mocks | qa-engineer |
| S6 Test-Record | §6 verified/validated · §7 coverage, performance, security tests · §8 pen test | qa-engineer |
| S7 Security | §6 security architecture · §7 risk treatment · §8 SSDLC · §9 vulnerability mgmt | security-engineer |
| S8 Data | §8 CDM/LDM/PDM · §9 data governance | data-engineer |
| S9 AI-Spec | §7 production monitoring and drift | llmops |
| O1 Release-and-Deployment | §6 IaC and containers · §7 readiness | devops-engineer |
| O2 Runbook | §7 SLO/SLI/SLA · §8 capacity · §9 DR/HA · §10 RCA | devops-engineer |
| O3 CHANGELOG | §5 tech-debt register | devops-engineer |

## Split rule starts here

Software chapters are already folders with one document per feature. From T5, a **business or ops** chapter may also split into a folder when it passes about 15 pages, or when two personas keep editing it at once. Example:

```text
ops/O2-Runbook.md  →  ops/runbook/
                        ├── README.md            (= O2 §1 overview, links)
                        ├── incidents.md         (§3–4)
                        ├── slo-sla.md           (§7)
                        └── disaster-recovery.md (§9)
```

Splitting is optional at T5 and expected at T6.

**Move up to Tier 6 when** you have 5+ devs or several teams, enterprise customers ask for audit evidence, or you pass 100K users.
