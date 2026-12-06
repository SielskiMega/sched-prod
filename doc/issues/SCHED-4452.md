---
key: SCHED-4452
title: "calendar sync: Outlook events arrive twice"
status: open
labels: [from:support, agent-ready]
---

## Intent
Each booking is pushed to a connected Outlook calendar once, with a stable id, so a re-sync updates the event instead of adding a second one (ADR-0002).

## Acceptance
- Given a booking pushed to an Outlook calendar, when sync runs again, then the calendar still has exactly one event for it.
- Given a booking that changes time, when sync runs, then the existing event is updated in place, not duplicated.
- Given an event edited in Outlook, when sync runs, then sched-prod does not read it back or change the booking (ADR-0002).
- A test covers a repeated sync of the same booking.

## Boundaries
- Must not add reading from external calendars (ADR-0002: sync is one-way).
- Must not change other calendar providers' behaviour beyond using the stable id.

Allowed by AUT-1 (bug fixes and small features inside the specs, with a test that shows the change).

GitHub: #9
