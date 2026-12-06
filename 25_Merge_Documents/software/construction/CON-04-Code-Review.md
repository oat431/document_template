---
title: "CON-04 Code Review"
document_type: Kit Template
kit_chapter: S4
kit_file: CON-04
catalog_sections: "§5"
from_tier: 4
owner_persona: tech-lead
reviewer_persona: [qa-lead]
reads: [AGENTS]
expands_into: [Code-Review-Records]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s4, construction]
---

# CON-04 · Code Review — [Project Name]

> **Owner:** [[R06-Tech-Lead|tech-lead]] · **Reviewers:** [[R10-QA-Lead|qa-lead]] · **From tier:** T4 · **Entry:** [[AGENTS]]
> The review record is the PR itself. This file holds the rules.
> *Expands into:* [[Code-Review-Records]]

| Rule | Value |
|---|---|
| Who reviews | [human / reviewer agent / both]; author ≠ reviewer |
| Required approvals | [N] |
| Checklist | correctness · tests · security ([[CON-05-Secure-Coding]]) · naming · docs updated |
| Mandatory human review for | [auth, payments, migrations, personal data, infra] |
| Turnaround | [within N hours] |
