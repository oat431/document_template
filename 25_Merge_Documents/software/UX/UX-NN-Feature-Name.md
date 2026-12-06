---
title: "UX-NN Feature Name"
document_type: Kit Template
kit_chapter: S3
kit_file: UX-NN
kit_role: unit
kit_unit: feature
unit_id: "F-[NN]"
catalog_sections: "§1 journey, §3, §4, §6 feature specifics, §7, §9"
from_tier: 3
owner_persona: ux-designer
reviewer_persona: [business-analyst]
reads: [SRS-NN-Feature-Name, UX-00-Overview]
expands_into: [Journey-Map, User-Flows, UI-Mockups, State-Variations, Error-State-Specifications, Empty-State-Designs, Responsive-Specifications, Responsive-Behavior-Spec, Interactive-Prototype, Prototypes, Usability-Test-Plan, Usability-Test-Report, Asset-Export-Package, Analytics-Dashboard-Spec]
figma_page: "[Figma page / frame URL for this feature]"
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s3, ux, feature]
---

# UX-[NN] · [Feature Name] — [Project Name]

> **Copy as** `UX-[NN]-[Feature-Name].md` (same NN as the SRS) and list it in [[UX-00-Overview]].
> **Owner:** [[R05-UX-UI-Designer|ux-designer]] · **Reviewers:** [[R03-Business-Analyst|business-analyst]] · **From tier:** T3 (§1–2) · T4 (all)
> **This file is the complete UX spec for F-[NN].** Visuals are in Figma: [page link].

| Field | Value |
|---|---|
| Realizes | [[SRS-NN-Feature-Name\|SRS-NN]] — US-[NN].[n] … |
| Personas | P-[n] |
| Built per | [[SDD-NN-Feature-Name\|SDD-NN]] |

## 1. Journey

| Stage | Doing | Thinking / feeling | Pain point | Design response |
|---|---|---|---|---|
| [stage] | [ ] | [ ] | [ ] | [ ] |

*Expands into:* [[Journey-Map]]

## 2. User flows

```mermaid
flowchart LR
    S1[SCR-NN.1] -->|action| S2[SCR-NN.2]
    S2 -->|error| E[SCR-NN.2 / error]
    S2 -->|success| S3[SCR-NN.3]
```

*Expands into:* [[User-Flows]]

## 3. Screens and states · T4+

| Screen ID | Screen | Route | Story | Figma frame | Version | Status |
|---|---|---|---|---|---|---|
| SCR-[NN].[n] | [name] | [/path] | US-[NN].[n] | [link] | [v / date] | [draft / ready / built] |

### SCR-[NN].[n] · [Screen name]

- **Data shown:** [fields → API in SDD-NN §3]
- **Actions:** [control → result]
- **Validation:** [field → rule → message]

| State | When | What the user sees | Figma frame |
|---|---|---|---|
| Loading | [ ] | [ ] | [link] |
| Empty | [ ] | [ ] | [link] |
| Error | [ ] | [message + recovery] | [link] |
| Default / success | [ ] | [ ] | [link] |
| No permission | [ ] | [ ] | [link] |

*Expands into:* [[UI-Mockups]], [[State-Variations]], [[Error-State-Specifications]], [[Empty-State-Designs]]

## 4. Responsive and accessibility specifics · T4+

The rules in UX-00 §5 apply. Exceptions or extra behaviour for this feature:

| Screen | Breakpoint / a11y concern | Behaviour |
|---|---|---|
| SCR-[NN].[n] | [mobile / screen reader / keyboard] | [ ] |

*Expands into:* [[Responsive-Specifications]], [[Responsive-Behavior-Spec]]

## 5. Prototype and usability · T4+

| Prototype link | Test goal | Participants | Tasks | Result | Change made |
|---|---|---|---|---|---|
| [link] | [question] | [N × P-n] | [list] | [n / N success] | [Figma link / tracker] |

*Expands into:* [[Interactive-Prototype]], [[Prototypes]], [[Usability-Test-Plan]], [[Usability-Test-Report]]

## 6. Analytics events and assets · T4+

| Event | Fired when | Screen | Properties (no personal data) | Metric (B1 §2) |
|---|---|---|---|---|
| [event_name] | [trigger] | SCR-[NN].[n] | [props] | [metric] |

**Assets to export:** [icons / images → repo path]

*Expands into:* [[Asset-Export-Package]], [[Analytics-Dashboard-Spec]]
