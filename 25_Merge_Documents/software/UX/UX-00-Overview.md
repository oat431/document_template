---
title: "UX-00 Overview"
document_type: Kit Template
kit_chapter: S3
kit_file: UX-00
kit_role: index
catalog_sections: "index + project-wide: §1 personas, §2 IA, §5 style and components, §6 global a11y rules, §8 research"
from_tier: 3
owner_persona: ux-designer
reviewer_persona: [product-manager]
reads: [B1-Product-Brief, SRS-00-Overview]
expands_into: [User-Personas, Sitemap, Information-Architecture, Style-Guide, Component-Library, Design-Specifications, Accessibility-Audit, User-Interview-Script, User-Research-Report]
figma_file: "[Figma file URL]"
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s3, ux, index]
---

# UX-00 · Overview — [Project Name]

> **Owner:** [[R05-UX-UI-Designer|ux-designer]] · **Reviewers:** [[R01-Product-Manager|product-manager]] · **From tier:** T3 (when the project has a UI)
> **How this folder works:** this file lists every feature's UX doc and holds what is **shared across features**: personas, sitemap, style, components. Each feature has a **complete UX spec** in `UX-NN-<Feature-Name>.md` ([[UX-NN-Feature-Name]] is the template), with the same `NN` as its SRS.
> **Figma is the source of truth for visuals**, maintained by the ui-ux fleet through the FigCraft MCP connection. Markdown holds the spec and frame links. Frames are named `SCR-[NN].[n] / [state]`.

## 1. Figma and UX index

| Asset | Link |
|---|---|
| Design file | [URL] |
| Component library | [URL] |
| Prototype | [URL] |

| F-ID | Feature | UX doc | Screens | Status |
|---|---|---|---|---|
| F-[01] | [Feature name] | [[UX-NN-Feature-Name\|UX-01-…]] | SCR-01.1 … | [draft / ready / built] |

**Sync rule:** a screen is "ready for build" only when its Figma frame **and** its row in UX-NN §3 are both marked `ready`.

## 2. Personas

| ID | Persona | Goals | Frustrations | Devices / a11y needs | Evidence |
|---|---|---|---|---|---|
| P-[n] | [name] | [ ] | [ ] | [ ] | §6 |

*Expands into:* [[User-Personas]]

## 3. Sitemap and navigation

```mermaid
flowchart TD
    H[Home] --> A[Section A] --> A1[Screen]
    H --> B[Section B]
```

*Expands into:* [[Sitemap]], [[Information-Architecture]]

## 4. Style and components · T4+

| Token group / component | Figma | Code | Rule / variants |
|---|---|---|---|
| Color | [variable collection] | [path] | [contrast ≥ 4.5:1] |
| [Button] | [link] | [path] | [primary / secondary · default / hover / disabled / loading] |

*Expands into:* [[Style-Guide]], [[Component-Library]], [[Design-Specifications]]

## 5. Responsive and accessibility rules · T4+

- **Breakpoints:** [mobile 0 · tablet N px · desktop N px]
- **Target:** [WCAG 2.2 AA] — keyboard, visible focus, labels, contrast, reduced motion, announced errors
- **Audit log:** [date · scope · tool · issues · tracker]

*Expands into:* [[Accessibility-Audit]]

## 6. Research · T4+

| Date | Method | Participants | Finding | Affects |
|---|---|---|---|---|
| [YYYY-MM-DD] | [interview] | [N, P-n] | [insight] | P-[n], F-[NN] |

*Expands into:* [[User-Interview-Script]], [[User-Research-Report]]

## 7. T5+ expansion

For a full design system: [[Design-System]], [[Design-Tokens]], [[Brand-Guidelines]], [[Icon-Library]], [[Interaction-Specifications]], [[Wireframes-Low-fi]], [[Wireframes-Mid-fi]], [[Competitive-Analysis]], [[Content-Inventory]], [[Empathy-Map]], [[Survey-Questionnaire]], [[AB-Test-Plan]], [[Heatmap-Report]].

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| [0.1] | [YYYY-MM-DD] | [Draft] | [name / persona] | [summary] |
