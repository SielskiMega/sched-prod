---
key: SCHED-4418
title: "week view: first day of the week follows the account locale"
status: open
labels: [from:support, agent-ready]
---

## Intent
Week view starts on the first day of the week that the account locale gives (e.g. Monday for de-DE, Sunday for en-US), instead of always Sunday.

## Acceptance
- Given an account with locale de-DE, when week view opens, then the first column is Monday.
- Given an account with locale en-US, when week view opens, then the first column is Sunday, as today.
- Given a booking on any day, when the week start changes, then the booking is not moved, duplicated or dropped from the week it belongs to.
- A test covers at least one Monday-first and one Sunday-first locale.

## Boundaries
- Must not change stored times or bookings (PRD-2).
- Must not touch other views or exports.

Allowed by AUT-1 (bug fixes and small features inside the specs, with a test that shows the change).

GitHub: #2
