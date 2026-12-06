---
title: "SRS-NN Feature Name"
document_type: Kit Template
kit_chapter: S1
kit_file: SRS-NN
kit_role: unit
kit_unit: feature
unit_id: "F-[NN]"
catalog_sections: "§2, §3, §4 additions, §5, §6 additions, §7, §9, §10, §11"
from_tier: 2
owner_persona: business-analyst
reviewer_persona: [product-manager, qa-lead]
reads: [SRS-00-Overview, B1-Product-Brief]
expands_into: [Stakeholder-Needs-Document, Elicitation-Results-Confirmed, Elicitation-Results-Unconfirmed, User-Stories, Business-Requirements, Acceptance-Criteria, Decision-Tables-Trees, Activity-Diagrams, Nonfunctional-Requirements-Catalog, Definition-of-done, Assumption-Log, Use-Case-Specifications, Business-Requirements-Document]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved | Withdrawn]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s1, srs, feature]
---

# SRS-[NN] · [Feature Name] — [Project Name]

> **Copy as** `SRS-[NN]-[Feature-Name].md`, one per feature, and list it in [[SRS-00-Overview]].
> **Owner:** [[R03-Business-Analyst|business-analyst]] · **Reviewers:** [[R01-Product-Manager|product-manager]], [[R10-QA-Lead|qa-lead]] · **From tier:** T2
> **This file is the complete requirement for F-[NN].** Delete sections tagged above your tier.

| Field | Value |
|---|---|
| Feature ID | F-[NN] |
| Goal | [what the user can achieve] |
| Priority / milestone | [must / should / could] · [M-n] |
| Status | [draft / ready / built / accepted / withdrawn] |
| Related | [[SDD-NN-Feature-Name\|SDD-NN]] · [[UX-NN-Feature-Name\|UX-NN]] · [[TP-NN-Feature-Name\|TP-NN]] · SEC-NN · AI-NN · ADR-[nnnn] |
| Figma | [frame link] |

## 1. Stakeholder needs · T4+

| ID | Stakeholder (B1 §4) | Need (problem language, not solution) | Source (elicitation) |
|---|---|---|---|
| N-[NN].[n] | [stakeholder] | [need] | [interview / workshop — date — confirmed?] |

*Expands into:* [[Stakeholder-Needs-Document]], [[Elicitation-Results-Confirmed]], [[Elicitation-Results-Unconfirmed]]

## 2. Feature: stories and acceptance criteria

### US-[NN].[n] · [Story title]

> As a **[user role]**, I want **[capability]** so that **[benefit]**.

| AC ID | Given | When | Then |
|---|---|---|---|
| AC-[NN].[n].[n] | [precondition] | [action] | [expected result] |

**Edge cases:** [ ]

<!-- repeat the US block for each story -->

*Expands into:* [[User-Stories]], [[Business-Requirements]], [[Acceptance-Criteria]]

## 3. Business rules · T4+

| ID | Rule | Source (policy / law / stakeholder) | Enforced where |
|---|---|---|---|
| BR-[NN].[n] | [rule statement] | [source] | [UI / API / DB / job] |

**Decision table (when several conditions combine):**

| Condition / Rule | R1 | R2 | R3 |
|---|---|---|---|
| [condition A] | [Y] | [Y] | [N] |
| [condition B] | [Y] | [N] | [–] |
| **Action** | [action] | [action] | [action] |

*Expands into:* [[Decision-Tables-Trees]], [[Activity-Diagrams]]

## 4. Non-functional requirements · T3+

The baseline in [[SRS-00-Overview]] §4 applies. List only what this feature adds or tightens.

| ID | Category | Requirement | Target | Verified by |
|---|---|---|---|---|
| NFR-[NN].[n] | [performance / usability / …] | [requirement] | [measurable target] | [TC / monitoring] |

*Expands into:* [[Nonfunctional-Requirements-Catalog]]

## 5. Definition of done

The baseline in [[SRS-00-Overview]] §5 applies. Additions for this feature:

- [ ] [e.g. migration tested on a copy of production data]
- [ ] [e.g. analytics events from UX-NN fire]

*Expands into:* [[Definition-of-done]]

## 6. Assumptions and open questions

| ID | Assumption / question | If wrong, impact / blocks | Validate by / answer | Status |
|---|---|---|---|---|
| A-[NN].[n] | [assumption] | [impact] | [how / date] | [open / confirmed / false] |
| Q-[NN].[n] | [question] | [blocks] | [answer] | [open / closed] |

*Expands into:* [[Assumption-Log]]

## 7. Use cases · T5+

Use when several actors or systems interact and the stories lose the sequence.

### UC-[NN].[n] · [Use case name]

| Field | Value |
|---|---|
| Primary actor | [actor] |
| Secondary actors / systems | [list] |
| Preconditions | [state before] |
| Trigger | [event] |
| Postconditions | [state after] |

**Main flow:** 1. [actor …] 2. [system …]
**Alternative / exception flows:** [n]a. [condition] → [behaviour]

*Expands into:* [[Use-Case-Specifications]]

## 8. Business requirements · T5+

| ID | Business requirement | Business objective (B1 §8) | Approver |
|---|---|---|---|
| BRQ-[NN].[n] | [requirement] | O[n] | [name / role] |

*Expands into:* [[Business-Requirements-Document]]

## Change history

| Version | Date | Author | Change | CR |
|---|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [persona / agent] | [summary] | [CR-nn or —] |
