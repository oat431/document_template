---
title: "R16 Site Reliability Engineer"
document_type: Kit Role
role_slug: site-reliability-engineer
fleet: operator
own_agent_from_tier: 4
owns: [O2-Runbook]
reviews: [O1-Release-and-Deployment]
ai_sdlc_persona: devops-engineer
created: 2026-12-07
tags: [kit-role, site-reliability-engineer]
---

# R16 · Site Reliability Engineer

> **Slug:** `site-reliability-engineer` (used in `owner_persona` / `reviewer_persona`) · **Own agent from:** T4 (below that, see the hats table in [[R00-Roles-Index]]) · **Current AI-SDLC persona:** devops-engineer
> **Fleet:** [[F5-Operator-Fleet|Operator Fleet]] (lead: devops-engineer) · **Index:** [[R00-Roles-Index]]

**Mission:** Keeps production running: monitoring, alerts, incident response, backups and recovery.

## Owns

Only this position edits these files.

| Document | From tier |
|---|---|
| [[O2-Runbook]] | T3 |

## Reviews

Moves these from `Review` to `Approved`, or sends them back with comments.

- [[O1-Release-and-Deployment]] (owner: [[R15-DevOps-Engineer|devops-engineer]])

## Reads first

- [[O1-Release-and-Deployment]]
- [[SDD-00-Overview]]

## Hands off to

- No one reads its files first; they are end products.

## Done when

- O2 has a section for every alert, with steps someone on call can follow.
- Backup restore and incident drills are dated in O2.

## Must not

- Edit a file owned by another position. Comment or raise a question instead.
- Change the release pipeline: that is O1, owned by DevOps.
- Call a backup good before a restore test has passed.
