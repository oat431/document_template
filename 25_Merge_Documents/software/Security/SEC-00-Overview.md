---
title: "SEC-00 Overview"
document_type: Kit Template
kit_chapter: S7
kit_file: SEC-00
kit_role: index
catalog_sections: "index + system-wide: §1 system threat model, §3 authN/authZ, §4 secrets and encryption, §5 policy, §6 architecture, §8 SSDLC, §9 vulnerability management"
from_tier: 4
owner_persona: security-engineer
reviewer_persona: [software-architect]
reads: [SDD-00-Overview, B4-Privacy-and-Compliance]
expands_into: [Security-Policy, Security-Plan, Threat-Model, Authentication-Standard, Access-Control-Policy, Data-Encryption-Standards, Security-Architecture, Network-Security-Architecture, SSDLC-Process-Documentation, DevSecOps-Pipeline-Configuration, Vulnerability-Management-Report]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s7, security, index]
---

# SEC-00 · Security Overview — [Project Name]

> **Owner:** [[R12-Security-Engineer|security-engineer]] · **Reviewers:** [[R04-Software-Architect|software-architect]] · **From tier:** T4 · **Baseline:** OWASP ASVS level [1 / 2] · ISO 27001 controls (lite)
> **How this folder works:** this file holds **system-wide** security. A feature that touches auth, money, personal data, file upload or external input gets a **complete security analysis** in `SEC-NN-<Feature-Name>.md` ([[SEC-NN-Feature-Name]] is the template), with the same `NN` as its SRS. Other features need no SEC file.

## 1. Feature security index

| F-ID | Feature | SEC doc | Why sensitive | Status |
|---|---|---|---|---|
| F-[NN] | [Feature name] | [[SEC-NN-Feature-Name\|SEC-NN-…]] | [auth / payment / personal data / upload] | [open threats n] |

## 2. System threat model

| Asset | Why valuable | Where stored | Trust boundary |
|---|---|---|---|
| [accounts / personal data / payments] | [ ] | [container] | [internet → API] |

| ID | Threat (STRIDE) | Mitigation | Status |
|---|---|---|---|
| T-G.[n] | [ ] | [ ] | [open / mitigated] |

*Expands into:* [[Threat-Model]]

## 3. Authentication and authorization

| Item | Decision |
|---|---|
| Method / provider | [password + MFA / OIDC SSO / …] |
| Session / token | [type, lifetime, revocation] |
| Lockout / rate limit | [rule] |
| Roles | [role → can do / cannot do] |
| Enforced at | [server-side policy layer] |

*Expands into:* [[Authentication-Standard]], [[Access-Control-Policy]]

## 4. Secrets and encryption

| Item | Standard |
|---|---|
| In transit / at rest | [TLS 1.2+, HSTS / provider encryption + field-level for: …] |
| Passwords | [argon2id / bcrypt] |
| Secret storage and rotation | [secret manager; every N days] |

*Expands into:* [[Data-Encryption-Standards]]

## 5. Policy and plan

| Topic | Rule |
|---|---|
| Production access | [who, MFA, logged] |
| Patching | [critical within N days] |
| Logging | [no secrets / personal data] |
| Vulnerability reports | [contact / security.txt] |
| Reviews | [threat model per sensitive feature; access review quarterly] |

Secure-coding rules: [[CON-05-Secure-Coding]]. Scan thresholds: [[TR-00-Overview]] §3. Incidents: [[O2-Runbook]] §3.

*Expands into:* [[Security-Policy]], [[Security-Plan]]

## 6. Security architecture · T5+

| Zone | Contains | Allowed inbound | Allowed outbound |
|---|---|---|---|
| [public / private] | [ ] | [ ] | [ ] |

*Expands into:* [[Security-Architecture]], [[Network-Security-Architecture]]

## 7. Secure SDLC and pipeline · T5+

| Phase | Activity | Where |
|---|---|---|
| Requirements / design | security requirements, threat model | SEC-NN |
| Build | secure coding, SAST, SCA, secrets scan | CON-05, CI |
| Test | DAST, pen test | TR-NN §7–8 |
| Release / operate | signed artifacts, SBOM, monitoring | CON-03, O2 |

*Expands into:* [[SSDLC-Process-Documentation]], [[DevSecOps-Pipeline-Configuration]]

## 8. Vulnerability management · T5+

| Severity | Fix SLA | Exception approver |
|---|---|---|
| Critical / High / Medium | [N / N / N days] | [role] |

*Expands into:* [[Vulnerability-Management-Report]]
