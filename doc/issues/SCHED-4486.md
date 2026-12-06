---
key: SCHED-4486
title: "audit log: keep 90 days"
status: open
labels: [from:finance, needs-human]
---

## Question
Should audit log entries be deleted after 90 days?

## Options
1. Delete entries older than 90 days, on a daily job.
2. Keep 90 days in the live log, then move older entries to an archive the client can export.
3. Keep the log as it is, with no deletion.

## Recommendation
Option 2, after finance confirms how long invoices and client terms require the trail.

## Why
Because deleting data that is already stored needs a human (AUT-2), and finance asked for it, which can touch invoices and client terms (AUT-2). PRD-3: the client's data is theirs.

GitHub: #15
