---
title: "CON-05 Secure Coding"
document_type: Kit Template
kit_chapter: S4
kit_file: CON-05
catalog_sections: "§6"
from_tier: 4
owner_persona: security-engineer
reviewer_persona: [tech-lead]
reads: [AGENTS]
expands_into: [Secure-Coding-Guidelines]
project_name: "[Project Name]"
version: "[X.Y]"
status: "[Draft | Review | Approved]"
created: 2026-12-06
last_updated: "[YYYY-MM-DD]"
tags: [kit-template, s4, construction]
---

# CON-05 · Secure Coding — [Project Name]

> **Owner:** [[R12-Security-Engineer|security-engineer]] · **Reviewers:** [[R06-Tech-Lead|tech-lead]] · **From tier:** T4 · **Entry:** [[AGENTS]] · **Related:** [[SEC-00-Overview]]
> *Expands into:* [[Secure-Coding-Guidelines]]

- [ ] Validate all input at the boundary; use parameterized queries only
- [ ] Encode output by context (HTML / URL / JS)
- [ ] Use the framework's auth and session handling; never hand-roll crypto
- [ ] Secrets come from env / secret manager only; never in code, logs or tests
- [ ] No personal data in logs, errors or analytics events
- [ ] Authorization is checked on the server for every request
- [ ] Dependencies pass the scan thresholds in [[TR-00-Overview]] §3
- [ ] [stack-specific rule]
