---
title: Layer 2 — Chapter Catalog
tags: [tier-kit, layer-2, chapter-catalog, draft]
created: 2026-12-06
status: Draft
---

# Layer 2 — Chapter Catalog

> **What this is:** The fixed set of **chapter documents** a project can use. Each chapter **stands for one ISO work product**. `business/` and `ops/` chapters are one file each. `software/` chapters are folders: an `XX-00` index for project-wide sections plus **one complete document per unit** (feature, release or pipeline) that carries every other section (templates: [[00_Merge-Documents-Index]]). Its sections switch on by tier. Every Layer 1 template (`01`–`22`) is assigned to exactly one chapter section, so the catalog becomes "the expanded form of this section".
> **Index:** [[00_Tier-Kits-Index]] · **Coverage proof:** [[09_Coverage-Map]]

## How to read a chapter

- **From tier** = the lowest tier where the section is switched on. Below that tier, delete the section.
- **Absorbs** = the Layer 1 templates whose content this section replaces. When the section outgrows the chapter, expand it into the linked template.
- `c` = client context only · `p` = product context only · `i` = internal context only. No letter means all contexts.
- **Tracker** = a record kept in GitHub Issues/Projects (or similar). The chapter only says where it lives and holds milestone summaries.
- **Expansion (T6+)** = templates used only when the chapter is split into a folder (see the split rule in [[00_Tier-Kits-Index]]).

## Chapter map

| Code | Location in kit | ISO work product (29110 Basic unless noted) | Transmatter ch. | Owner persona |
|---|---|---|---|---|
| B1 | `business/B1-Product-Brief.md` | Statement of Work input / project definition | Ch1 Proposal | product-owner |
| B2 | `business/B2-Project-Plan.md` | Project Plan + Progress Status Record | Ch2 PMP | product-owner ⚠️ no PM persona |
| B3 | `business/B3-Agreements.md` | Statement of Work / contract | — | product-owner |
| B4 | `business/B4-Privacy-and-Compliance.md` | — (PDPA / ISO 27701 lite) | — | security-engineer + product-owner |
| B5 | `business/B5-Outcome-and-Closure.md` | Acceptance Record | Ch9 Exec Summary | product-owner |
| S1 | `software/SRS/` SRS-00 + SRS-NN per feature | Requirements Specification (ISO 29148) | Ch4 SRS | product-owner |
| S2 | `software/SDD/` SDD-00 + SDD-NN per feature | Software Design (ISO 42010) | Ch5 SDD | full-stack-developer |
| S2a | `software/adr/` ADR-nnnn-slug | Software Design (decisions) | Ch5 | full-stack-developer |
| S3 | `software/UX/` UX-00 + UX-NN per feature, + Figma | Software Design (UI) | Ch5 UI | ui-ux-designer |
| S4 | `AGENTS.md` + `software/construction/` CON-01…06 | Software Configuration + coding rules | Ch2 conventions | full-stack-developer |
| S5 | `software/Test-Plan/` TP-00 + TP-NN per feature | Test Cases & Test Procedures (ISO 29119) | Ch6 Test Plan | qa-engineer |
| S6 | `software/Test-Record/` TR-00 + TR-NN per release | Test Report + Traceability Record + V&V results | Ch7 + Ch8 | qa-engineer |
| S7 | `software/Security/` SEC-00 + SEC-NN per sensitive feature | — (ISO 27001 / OWASP ASVS lite) | — | security-engineer |
| S8 | `software/Data/` DATA-00 + DATA-NN per pipeline | — (DMBOK lite) | — | data-engineer |
| S9 | `software/AI/` AI-00 + AI-NN per AI feature | — ⚠️ new, no Layer 1 source | — | llmops |
| O1 | `ops/O1-Release-and-Deployment.md` | Software Configuration (release) | — | devops-engineer |
| O2 | `ops/O2-Runbook.md` | Product Operation Guide + Maintenance Documentation | — | devops-engineer |
| O3 | `ops/O3-CHANGELOG.md` | Change Request + Correction Register | Ch3 CR | devops-engineer (PO approves scope) |
| O4 | `ops/O4-User-Guide.md` | User Documentation ⚠️ no Layer 1 source | — | full-stack-developer |
| G1 | `governance/G1-Quality-Management.md` | — (ISO 9001 / IEEE 730) | — | qa-engineer |
| G2 | `governance/G2-Safety-and-Assurance.md` | — (domain safety standards) | — | qa-engineer + security-engineer |
| G3 | `governance/G3-Compliance-Package.md` | — (audit / accreditation) | — | product-owner |

---

## business/

### B1 · Product-Brief

Every project starts here. In **client** context it is the Proposal. In **internal** context it is the Charter. In **product** context it is the Brief plus Roadmap.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Problem and who has it | T1 | [[Product-Brief]] |
| 2 | Hypothesis, success metric, kill criteria | T1 | [[Measurement-Plan]] |
| 3 | Kit tailoring: tier, context, chapters skipped and why | T1 | [[Tailoring-Justification]] |
| 4 | Users and stakeholders | T2 | [[Stakeholder-Analysis]], [[Stakeholder-Register]] |
| 5 | Scope: in / out / later | T2 | [[Solution-Scope]], [[Project-Scope-Statement]] |
| 6 | Top risks (moves to B2 at T4) | T2 | — (seed of B2 §3) |
| 7 | Roadmap: Now / Next / Later `p` | T2 | ⚠️ no Layer 1 template (PO persona notes the gap) |
| 8 | Objectives and sponsor sign-off | T3 | [[Business-Objectives]], [[Project-Charter]] |
| 9 | Value and business case | T4 | [[Potential-Value]], [[Business-Case]] |
| 10 | Market and technology landscape `p` | T4 | [[Market-Analysis-Technology-Assessment]] |
| 11 | Current → future state, gap | T5 | [[Current-State-Description]], [[Future-State-Description]], [[Gap-Analysis]] |
| 12 | Options, feasibility, recommendation | T5 | [[Solution-Recommendation]], [[Feasibility-Study]] |
| 13 | Concept of operations | T5 | [[Concept-of-Operations]] |

**Expansion (T6+):** [[Mission-Analysis-Report]]

### B2 · Project-Plan

The lean Project Management Plan (ISO 29110 Project Plan). Required for **client** projects from T3. At T4 it is ◐ for product/internal (only §1 and §3). At T5+ it is required for everyone.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Plan overview, milestones, schedule | T3 `c` / T4 | [[Project-Management-Plan]], [[Project-Schedule]], [[Milestone-List]] |
| 2 | Roles (RACI), team working agreement | T4 | [[RACI-Matrix]], [[Team-Charter]] |
| 3 | Risks | T4 | [[Risk-Register]], [[Risk-Analysis-Results]] |
| 4 | Estimates and budget `c` | T4 | [[Cost-Estimates]], [[Basis-of-Estimates]] |
| 5 | Communication and status cadence | T4 | [[Communications-Management-Plan]], [[Work-Performance-Reports]] |
| 6 | Quality approach: DoD, reviews, gates | T4 | [[Quality-Management-Plan]], [[Quality-Metrics]], [[SQAP]] |
| 7 | Project records → **tracker** | T3 | [[Issue-Log]], [[Meeting-Minutes]], [[Activity-List]], [[Team-Assignments]], [[Work-Performance-Data]], [[Work-Performance-Information]] |
| 8 | Forecasts and risk report | T5 | [[Schedule-Forecasts]], [[Cost-Forecasts]], [[Risk-Report]] |
| 9 | Stakeholder engagement, resources, risk process | T5 | [[Stakeholder-Engagement-Plan]], [[Resource-Requirements]], [[Risk-Management-Plan]] |

**Expansion (T6+):** [[Scope-Management-Plan]], [[Schedule-Management-Plan]], [[Financial-Management-Plan]], [[Resource-Management-Plan]], [[Project-Funding-Requirements]], [[WBS-WBS-Dictionary]], [[Cost-Baseline]], [[Schedule-Baseline]], [[Schedule-Network-Diagram]], [[Resource-Breakdown-Structure]], [[Skill-Matrix]], [[Stakeholder-Engagement-Assessment-Matrix]], [[Earned-Value-Analysis]], [[Gantt-Chart-Schedule]], [[Variance-Analysis-Reports]], [[Risk-Burn-Down-Chart]], [[Functional-Size-Measurement]], [[Business-Analysis-Approach]], [[Elicitation-Activity-Plan]], [[Stakeholder-Engagement-Approach]], [[Governance-Approach]], [[Information-Management-Approach]], [[Change-Strategy]]
**Expansion (T7):** [[SEMP]], [[Software-Development-Plan]] replace this chapter's overview.

### B3 · Agreements

**Client** context: required (we are the supplier). All contexts: optional section for SaaS and suppliers we depend on (we are the buyer).

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Proposal and SOW: scope, deliverables, acceptance, change control, payment milestones `c` | T3 | [[Procurement-Statement-of-Work]], [[Bid-Documents]] |
| 2 | Contract summary: IP, warranty, handover clauses `c` | T4 | [[Contract-Agreement]] |
| 3 | Suppliers and SaaS: cost, data processing terms, exit plan | T4 | [[Sourcing-Strategy-Plan]] |

**Expansion (T6+):** [[Procurement-Management-Plan]], [[Source-Selection-Criteria]]

### B4 · Privacy-and-Compliance

Required whenever the system stores **personal data**. In Thailand that means PDPA, which also covers employee data in internal tools.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Personal-data inventory and classification | T3 | [[Data-Classification-Schema]] |
| 2 | Lawful basis, privacy notice, consent (PDPA) | T3 | ⚠️ no Layer 1 template — link to the PDPA manual in the vault |
| 3 | Retention and deletion | T4 | [[Records-Retention-Schedule]], [[Data-Retention-Archival-Policy]] |
| 4 | Regulatory register | T4 | [[Regulatory-Compliance-Register]] |
| 5 | Privacy impact assessment | T5 | [[Privacy-Impact-Assessment]] |
| 6 | Masking and anonymization | T5 | [[Data-Masking-Anonymization-Rules]] |
| 7 | Compliance assessment | T5 | [[Compliance-Assessment-Report]] |

### B5 · Outcome-and-Closure

**Product:** outcome review per release or quarter. **Client:** acceptance, handover and closure. **Internal:** adoption review.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Success measures and results | T4 | [[Solution-Performance-Measures]], [[Solution-Performance-Analysis]] |
| 2 | Limitations and recommended actions | T4 | [[Solution-Limitation]], [[Recommended-Actions]] |
| 3 | Lessons learned | T4 | [[Lessons-Learned-Register]] |
| 4 | Acceptance, handover, closure `c` | T4 | [[Verified-Deliverables]], [[Project-Closure-Document]], [[Final-Report]] |
| 5 | Benefits tracking | T5 | [[Benefits-Management-Plan]] |

**Expansion (T6+):** [[Enterprise-Limitation]], [[BA-Performance-Assessment]]

---

## software/

### S1 · SRS

One requirements file. At T2 it is just the backlog plus DoD; from T4 it has stable requirement IDs that S5/S6 trace to.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Glossary | T2 | [[Business-Glossary]] |
| 2 | Features / user stories | T2 | [[User-Stories]], [[Business-Requirements]] |
| 3 | Acceptance criteria | T2 | [[Acceptance-Criteria]] |
| 4 | Definition of done | T2 | [[Definition-of-done]] |
| 5 | Assumptions and open questions | T2 | [[Assumption-Log]] |
| 6 | Non-functional requirements (performance, availability, a11y; security → S7 §2) | T3 | [[Nonfunctional-Requirements-Catalog]] |
| 7 | Stakeholder needs and elicitation notes | T4 | [[Stakeholder-Needs-Document]], [[Elicitation-Results-Confirmed]], [[Elicitation-Results-Unconfirmed]] |
| 8 | Requirement IDs and structure (IEEE 29148) | T4 | [[Software-Requirements-Specification]] |
| 9 | Business rules, decision tables, activity flows | T4 | [[Decision-Tables-Trees]], [[Activity-Diagrams]] |
| 10 | Use cases | T5 | [[Use-Case-Specifications]] |
| 11 | Formal business requirements | T5 | [[Business-Requirements-Document]] |

**Expansion (T6+):** [[Requirements-Architecture]], [[System-Requirements-Specification]]

### S2a · adr/

One short file per decision (`0001-use-postgres.md`). Starts at T2 because decisions start on day one.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Decision record (context, decision, consequences) | T2 | [[Architecture-Decision-Records]], [[Decision-Records]] |
| 2 | Options considered and rationale | T5 | [[Design-Rationale]], [[Design-Options]], [[Trade-Study-Reports]] |

### S2 · Design

The SDD. At T3 it is one page: C4 context/container diagrams plus the data model.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Architecture overview (C4 context + container) | T3 | [[Architecture-Overview]], [[CC-Views]] |
| 2 | Data model: ERD, schema, dictionary | T3 | [[ERD]], [[Database-Schema-DDL]], [[Data-Dictionary]] |
| 3 | API and data contracts | T4 | [[API-Specification]], [[API-Data-Contract]] |
| 4 | Key flows | T4 | [[Sequence-Diagrams]], [[Data-Flow-Diagram]] |
| 5 | Deployment view | T4 | [[Deployment-Diagrams]] |
| 6 | Components and modules | T4 | [[High-Level-Design]], [[Software-Architecture-Document]] |
| 7 | Quality-attribute scenarios | T5 | [[ASR-Catalog]] |
| 8 | External interface control | T5 | [[Interface-Control-Document]] |
| 9 | Detailed design | T5 | [[Low-Level-Design]], [[Class-Diagrams]], [[State-Diagrams]], [[Component-Diagrams]], [[Module-Views]] |
| 10 | Design review record | T5 | [[Design-Review-Records]] |
| — | Techniques, embedded when useful | any | [[Activity-Diagrams-Design]], [[Communication-Diagrams]], [[Pseudocode-PDL]], [[CRC-Cards]], [[Design-Pattern-Catalog]] |

**Expansion (T6+):** [[Architecture-Views-4-1]], [[Functional-Architecture]], [[Logical-Architecture]], [[Physical-Architecture]], [[System-Architecture-Description]], [[Architecture-Patterns-Catalog]], [[Architecture-Evaluation-Report]], [[Architecture-Metrics-Report]], [[MBSE-Models]], [[Reference-Architecture]], [[QAW-Report]]
**Expansion (T7):** [[Digital-Twin-Specification]]

### S3 · UX-Spec

Used only when the project has a UI. It replaces `UI_SPEC` + `PAGE_SPEC` + `COMPONENT_TREE` from the template repo.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Personas and journeys | T3 | [[User-Personas]], [[Journey-Map]] |
| 2 | Sitemap and information architecture | T3 | [[Sitemap]], [[Information-Architecture]] |
| 3 | User flows | T3 | [[User-Flows]] |
| 4 | Screens and states (loading / empty / error) | T4 | [[UI-Mockups]], [[State-Variations]], [[Error-State-Specifications]], [[Empty-State-Designs]] |
| 5 | Visual style and components | T4 | [[Style-Guide]], [[Component-Library]], [[Design-Specifications]] |
| 6 | Responsive and accessibility | T4 | [[Responsive-Specifications]], [[Responsive-Behavior-Spec]], [[Accessibility-Audit]] |
| 7 | Prototype and usability test | T4 | [[Interactive-Prototype]], [[Prototypes]], [[Usability-Test-Plan]], [[Usability-Test-Report]] |
| 8 | User research | T4 | [[User-Interview-Script]], [[User-Research-Report]] |
| 9 | Handoff assets and analytics events | T4 | [[Asset-Export-Package]], [[Analytics-Dashboard-Spec]] |

**Expansion (T5+):** [[Design-System]], [[Design-Tokens]], [[Brand-Guidelines]], [[Icon-Library]], [[Interaction-Specifications]], [[Wireframes-Low-fi]], [[Wireframes-Mid-fi]], [[Competitive-Analysis]], [[Content-Inventory]], [[Empathy-Map]], [[Survey-Questionnaire]], [[AB-Test-Plan]], [[Heatmap-Report]]

### S4 · AGENTS.md (Construction)

This is the file every agent reads first: project identity, stack, commands and rules. It merges `AGENTS.md` + `CONVENTIONS.md` from the template repo.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | How to run, build, test | T1 | [[README-Developer-Guide]], [[Build-Scripts]] |
| 2 | Stack and dependencies | T2 | [[Dependency-Manifest]] |
| 3 | Code conventions | T2 | [[Coding-Standards]] |
| 4 | Git workflow, commits, versioning | T2 | [[Commit-Messages-Changelog]], [[SCMP]] |
| 5 | Code review rules | T4 | [[Code-Review-Records]] |
| 6 | Secure coding rules | T4 | [[Secure-Coding-Guidelines]] |
| 7 | API documentation generation | T4 | [[API-Documentation]] |
| 8 | Environments and configuration items | T4 | [[Configuration-Management-Plan]] |
| 9 | SBOM | T5 | [[SBOM]], [[System-Bill-of-Materials]] |

### S5 · Test-Plan

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Strategy: pyramid, what is automated, quality gates | T3 | [[Test-Strategy]], [[Test-Plan]] |
| 2 | Test cases, linked to S1 IDs | T4 | [[Test-Cases]], [[Test-Suite]], [[Test-Scripts-Automated]] |
| 3 | Regression suite | T4 | [[Regression-Test-Suite]] |
| 4 | Test data | T4 | [[Test-Data]] |
| 5 | Verification and validation plan | T5 | [[Verification-Plan]], [[Validation-Plan]], [[VandV-Plan]] |
| 6 | Integration plan | T5 | [[Integration-Plan-Reports]] |
| 7 | TDD, mocks, stubs | T5 | [[TDD-Test-Cases]], [[Mock-Stub-Driver-Specifications]] |

### S6 · Test-Record

Transmatter Ch7 (test record) and Ch8 (traceability) merged. The raw run logs stay in CI, and this file holds per-release summaries.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Test summary per release | T4 | [[Test-Report]], [[Test-Completion-Report]] |
| 2 | Traceability: requirement ↔ test | T4 | [[Requirements-Traceability-Matrix]], [[Traceability-Matrix-Req-Tests]] |
| 3 | Defects → **tracker** | T4 | [[Defect-Report]], [[Defect-Log-Metrics]] |
| 4 | UAT sign-off `c` | T4 | [[UAT-Sign-off]] |
| 5 | Static analysis and dependency scans | T4 | [[Static-Analysis-Reports]], [[SAST-Report]], [[SCA-Report]] |
| 6 | Requirements verified / validated | T5 | [[Requirements-Verified]], [[Requirements-Validated]], [[Verification-Reports]], [[Validation-Reports]] |
| 7 | Coverage, performance, security test results | T5 | [[Coverage-Report]], [[Performance-Test-Report]], [[Security-Test-Report]], [[DAST-Report]] |
| 8 | Penetration test | T5 | [[Penetration-Test-Report]] |

### S7 · Security

At T4 this is about two pages: threat model, auth, secrets. It becomes a folder at T6.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Threat model | T4 | [[Threat-Model]] |
| 2 | Security requirements | T4 | [[Security-Requirements-Specification]] |
| 3 | Authentication and authorization | T4 | [[Authentication-Standard]], [[Access-Control-Policy]] |
| 4 | Secrets and encryption | T4 | [[Data-Encryption-Standards]] |
| 5 | Security policy and plan (lite) | T4 | [[Security-Policy]], [[Security-Plan]] |
| 6 | Security architecture and design review | T5 | [[Security-Architecture]], [[Network-Security-Architecture]], [[Secure-Design-Review-Report]] |
| 7 | Risk treatment, abuse cases | T5 | [[Risk-Treatment-Plan]], [[Risk-Assessment-Report-Security]], [[Abuse-Misuse-Cases]] |
| 8 | Secure SDLC and pipeline | T5 | [[SSDLC-Process-Documentation]], [[DevSecOps-Pipeline-Configuration]] |
| 9 | Vulnerability management | T5 | [[Vulnerability-Management-Report]] |

**Expansion (T6+):** [[ISMS-Documentation]], [[Adversary-Emulation-Plan]], [[Security-Metrics-Dashboard]], [[Data-Security-Audit-Report]], [[Data-Access-Control-Policy]]

### S8 · Data

Used only when the project is **data-intensive**: pipelines, analytics, several data sources. A plain CRUD app keeps its data model in S2 §2.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Data architecture and integration | T4 | [[Data-Architecture-Blueprint]], [[Data-Integration-Architecture]] |
| 2 | Pipelines: ETL/ELT, replication | T4 | [[ETL-ELT-Specification]], [[Data-Replication-Synchronization-Spec]] |
| 3 | Data quality rules | T4 | [[Data-Quality-Rules]], [[Data-Quality-Strategy]], [[Data-Cleansing-Specification]] |
| 4 | Lineage and catalog | T4 | [[Data-Lineage-Documentation]], [[Data-Catalog]], [[Reference-Data-Catalog]] |
| 5 | Modeling standards | T4 | [[Data-Modeling-Standards]], [[Data-Standards]], [[Dimensional-Model]], [[Data-Model-Review-Records]] |
| 6 | Reports and taxonomy | T4 | [[Report-Dashboard-Catalog]], [[Content-Classification-Taxonomy]] |
| 7 | Data quality records | T4 | [[Data-Profiling-Report]], [[Data-Quality-Issue-Log]], [[Data-Quality-Scorecard]] |
| 8 | Conceptual / logical / physical models | T5 | [[Conceptual-Data-Model-CDM]], [[Logical-Data-Model-LDM]], [[Physical-Data-Model-PDM]], [[Data-Model-Scorecard]] |
| 9 | Data governance | T5 | [[Data-Governance-Charter]], [[Data-Governance-Operating-Framework]], [[Data-Governance-Strategy]], [[Data-Policy]], [[Data-Stewardship-Assignment]], [[Analytics-Governance-Policy]], [[Data-Interface-Agreement-DIA]], [[Data-Technology-Roadmap]] |

**Expansion (T6+):** [[BI-Semantic-Layer-Definition]], [[Data-Management-Maturity-Assessment]], [[Data-Virtualization-Specification]], [[Data-Warehouse-Architecture]], [[ECM-Strategy]], [[Enterprise-Data-Model-EDM]], [[Golden-Record-Definition]], [[MDM-Strategy]], [[Metadata-Repository]], [[Metadata-Standards]], [[Data-Asset-Valuation-Report]]

### S9 · AI-Spec ⚠️ new

Used only when the product has an **LLM/ML feature**. No Layer 1 template exists yet, so it is drafted from scratch. It is owned by the llmops persona, which has nothing to own today.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Model and provider choice (→ ADR) | T2 | — |
| 2 | Prompts / system instructions, versioned | T2 | — |
| 3 | Evals: datasets, metrics, pass thresholds | T3 | — |
| 4 | Guardrails, refusal and abuse handling | T4 | — |
| 5 | Cost and latency budget | T4 | — |
| 6 | Data use and privacy (→ B4) | T4 | — |
| 7 | Production monitoring and drift | T5 | — |
| 8 | AI management system alignment (ISO/IEC 42001) | T6 | — |

---

## ops/

### O1 · Release-and-Deployment

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | CI/CD pipeline | T3 | [[CI-CD-Pipeline-Configuration]] |
| 2 | Environments and deploy steps | T3 | [[Deployment-Plan]] |
| 3 | Rollback | T4 | [[Rollback-Plan]] |
| 4 | Release notes, versions, baselines | T4 | [[Release-Notes]], [[Version-Description-Document]], [[Baseline-Records]] |
| 5 | Go-live and handover (client handover, internal rollout) | T4 | [[Transition-Plan]], [[Implementation-Plan]] |
| 6 | Infrastructure as code, containers | T5 | [[Infrastructure-as-Code]], [[Container-Configurations]] |
| 7 | Readiness assessment | T5 | [[Enterprise-Readiness-Assessment]] |

**Expansion (T6+):** [[Configuration-Status-Accounting-Reports]]

### O2 · Runbook

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Service overview, how to operate | T3 | [[Operations-Manual-Runbook]] |
| 2 | Backup and restore | T3 | [[Backup-Recovery-Plan]], [[Database-Operational-Runbook]] |
| 3 | Incident handling | T4 | [[Incident-Management-Process]], [[Incident-Response-Plan]], [[Incident-Problem-Reports]] |
| 4 | Data breach response (PDPA 72 h) | T4 | [[Data-Breach-Response-Plan]] |
| 5 | Monitoring and alerts | T4 | [[Monitoring-Dashboard-Spec]] |
| 6 | Routine maintenance (dependencies, certificates, patching) | T4 | [[Maintenance-Plan]] |
| 7 | SLO / SLI / SLA | T5 | [[SLO-SLI-Definitions]], [[SLA]], [[SLA-Compliance-Report]], [[Operational-KPIs-Report]] |
| 8 | Capacity | T5 | [[Capacity-Plan]], [[Capacity-Plan-Data]] |
| 9 | Disaster recovery, high availability | T5 | [[Disaster-Recovery-Plan]], [[High-Availability-DR-Configuration]] |
| 10 | Root-cause analysis | T5 | [[RCA-Reports]] |

**Expansion (T6+):** [[Business-Continuity-Plan-BCP]], [[Digital-Forensics-Report]], [[Maintenance-Metrics-Dashboard]], [[Logistics-Plan]]
**Expansion (T7):** [[System-Disposal-Retirement-Plan]]

### O3 · CHANGELOG (Change and maintenance log)

Transmatter Ch3. The file holds the change policy and the changelog. Individual requests live in the **tracker**.

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Change policy: raise → assess → approve | T3 | [[Change-Request]], [[Requirements-Change-Assessment]] |
| 2 | Changelog | T3 | [[Change-Log]], [[Maintenance-Log-Change-History]] |
| 3 | Change requests → **tracker** | T4 | [[Change-Requests]], [[Requirements-Change-Log]], [[Modification-Request]] |
| 4 | Impact analysis | T4 | [[Impact-Analysis-Report]] |
| 5 | Technical debt register | T5 | [[Technical-Debt-Register]] |

**Expansion (T6+):** [[Capability-Upgrade-Plan]]

### O4 · User-Guide ⚠️ new

Used when end users need written help (ISO 29110 "User Documentation"). There is no Layer 1 template; this is a gap in the catalog. Sections: getting started, tasks, FAQ, troubleshooting, contact. From T3 when the users are non-technical.

---

## governance/ (T6+ only)

### G1 · Quality-Management

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Review records and process | T6 | [[Review-Records]] |
| 2 | QMS and process assessment | T6 | [[QMS-Documentation]], [[Process-Assessment-Report]] |
| 3 | Audits | T6 | [[Audit-Reports]] |
| 4 | Quality and engineering dashboards | T6 | [[Quality-Metrics-Dashboard]], [[SE-Performance-Dashboard]] |
| 5 | Technical reviews and performance measures | T7 | [[Technical-Review-Records]], [[Technical-Performance-Measures]] |

### G2 · Safety-and-Assurance

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Hazard analysis | T7 | [[Hazard-Analysis-PHA-SHA-SSHA]] |
| 2 | Safety plan | T7 | [[System-Safety-Plan]] |
| 3 | FMEA / FTA | T7 | [[FMEA-FTA-Reports]] |
| 4 | Integrity levels | T7 | [[Integrity-Level-Assignments]] |
| 5 | Software assurance plan | T7 | [[Software-Assurance-Plan]] |

### G3 · Compliance-Package

| # | Section | From tier | Absorbs |
|---|---|---|---|
| 1 | Standards compliance matrix | T7 | [[Standards-Compliance-Matrix]] |
| 2 | Domain file (medical, finance, …) | T7 | [[Medical-Device-File]] |
| 3 | Security accreditation | T7 | [[Security-Accreditation-Package]] |
| 4 | Configuration audits | T7 | [[FCA-Report]], [[PCA-Report]], [[Deviation-Waiver-Records]] |
| 5 | As-built documentation | T7 | [[As-Built-Documentation]] |
