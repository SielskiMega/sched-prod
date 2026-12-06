---
key: SCHED-4446
title: "CSV export: times carry no UTC offset"
status: open
labels: [from:analytics, agent-ready]
---

## Intent
Add a UTC offset column next to the start and end times in the CSV export, so tools reading it know the zone (ADR-0001, PRD-2). The existing start and end columns stay exactly as they are.

## Acceptance
- Given an export with bookings, when it is downloaded, then every row has an offset column (e.g. `+01:00`) that matches the zone its start and end are written in.
- Given a booking across a daylight-saving change, when it is exported, then its offset is the one valid at that time.
- Given an existing export, when compared column by column, then no existing column is removed, renamed, reordered before it or reformatted (PRD-3).

## Boundaries
- Must not change the format or order of existing columns.
- Must not change how times are stored.

Allowed by AUT-1 (new columns, filters or fields that add to what is there and take nothing away).

GitHub: #8
