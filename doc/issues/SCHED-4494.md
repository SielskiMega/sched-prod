---
key: SCHED-4494
title: "week view: a booking across midnight shows on its first day only"
status: open
labels: [from:support, agent-ready]
sources: [IN-4668]
---

## Intent
In week view, a booking that crosses midnight shows on both days it covers.

## Acceptance
- Given a booking from 23:00 to 01:00, when week view shows that week, then it appears on its first day until 24:00 and on the second day from 00:00 to 01:00.
- Given such a booking on the last day of the week, when the next week is shown, then its second part appears there.
- Given the booking is shown on two days, when its count is taken, then it is still one booking (PRD-1), not two.
- A test covers a cross-midnight booking in a viewer zone other than UTC (PRD-2).

## Boundaries
- Must not split or change the stored booking.
- Must not touch other views.

Allowed by AUT-1 (bug fixes and small features inside the specs, with a test that shows the change).

GitHub: #16
