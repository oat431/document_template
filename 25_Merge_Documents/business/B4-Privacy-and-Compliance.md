---
title: "B4 Privacy and Compliance"
document_type: Kit Template
kit_chapter: B4
from_tier: 3
owner_persona: compliance-officer
reviewer_persona: [security-engineer]
reads: [SDD-00-Overview, B3-Agreements]
expands_into: [Data-Classification-Schema, Records-Retention-Schedule, Data-Retention-Archival-Policy, Regulatory-Compliance-Register, Privacy-Impact-Assessment, Data-Masking-Anonymization-Rules, Compliance-Assessment-Report]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, b4, privacy, pdpa, compliance]
---

# B4 · Privacy and Compliance — [Project Name]

> **Owner:** [[R13-Privacy-and-Compliance-Officer|compliance-officer]] · **Reviewers:** [[R12-Security-Engineer|security-engineer]] · **From tier:** T3 if the system stores personal data (including employee data) · required from T5
> **Default regime:** Thailand PDPA. Add other regimes in §4 when they apply.
> ⚠️ §2 has no Layer 1 template yet. Use your organization's PDPA guidance (or the PDPC's official guidelines) as the reference.

## 1. Personal-data inventory and classification

| Data item | Entity / table | Category (general / sensitive) | Classification (public / internal / confidential / restricted) | Source | Who can access |
|---|---|---|---|---|---|
| [field] | [entity] | [category] | [class] | [user / import / system] | [role] |

*Expands into:* [[Data-Classification-Schema]]

## 2. Lawful basis, notice, consent

| Processing purpose | Data items | Lawful basis | Consent needed? | Notice shown where |
|---|---|---|---|---|
| [purpose] | [items] | [contract / consent / legitimate interest / legal obligation] | [yes / no] | [screen / link] |

- **Privacy notice location:** [URL / screen]
- **Data-subject requests (access, delete, correct):** [channel, response time]
- **Data controller / processor role:** [we are controller / processor for client X]

## 3. Retention and deletion · T4+

| Data item / record | Retention period | Reason | Deletion method |
|---|---|---|---|
| [item] | [period] | [legal / business] | [hard delete / anonymize] |

*Expands into:* [[Records-Retention-Schedule]], [[Data-Retention-Archival-Policy]]

## 4. Regulatory register · T4+

| Regulation / standard | Applies because | Key obligations | Evidence | Status |
|---|---|---|---|---|
| PDPA | [personal data of people in Thailand] | [notice, consent, breach report in 72 h, …] | [link] | [met / gap] |

*Expands into:* [[Regulatory-Compliance-Register]]

## 5. Privacy impact assessment · T5+

[Processing description, necessity, risks to individuals, mitigations, residual risk, sign-off.]

*Expands into:* [[Privacy-Impact-Assessment]]

## 6. Masking and anonymization · T5+

| Data item | Non-production treatment | Analytics treatment |
|---|---|---|
| [field] | [mask / fake / remove] | [aggregate / pseudonymize] |

*Expands into:* [[Data-Masking-Anonymization-Rules]]

## 7. Compliance assessment · T5+

| Date | Scope | Assessor | Findings | Actions |
|---|---|---|---|---|
| [YYYY-MM-DD] | [scope] | [name] | [summary] | [link to tracker] |

*Expands into:* [[Compliance-Assessment-Report]]

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [Draft] | [name / persona] | [summary] |
