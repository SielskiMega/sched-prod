---
key: SCHED-4498
title: "confirmation email: the cancel link opens the login page"
status: open
labels: [from:support, agent-ready]
---

## Intent
The cancel link in the booking confirmation email opens the booking without a login, the way the reminder email's cancel link already does.

## Acceptance
- Given a person with no account who booked, when they open the cancel link in the confirmation email, then they see their booking and can cancel it without logging in.
- Given the cancel link of one booking, when it is opened, then it does not give access to any other booking.
- Given the reminder email's cancel link, when this ships, then it still works as before.

## Boundaries
- Must not change the reminder email or its link.
- Must not weaken login for staff pages.

Allowed by AUT-1 (bug fixes and small features inside the specs, with a test that shows the change).

GitHub: #17
