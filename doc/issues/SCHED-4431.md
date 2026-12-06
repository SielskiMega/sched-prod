---
key: SCHED-4431
title: "booking page: show remaining seats"
status: open
labels: [from:client, agent-ready]
sources: [IN-5985]
---

## Intent
On the public booking page, a slot with more than one seat shows how many seats are still free ("3 of 12 seats left"). Asked again by a client in IN-5985.

## Acceptance
- Given a slot with 12 seats and 9 bookings, when the booking page shows it, then it says 3 seats are left.
- Given a slot that becomes full, when the page is shown, then it says it is full and offers no booking.
- Given a slot with one seat, when the page shows it, then no seat count is shown (nothing changes for one-to-one slots).
- Given a cancelled booking, when the page is shown, then it is not counted as taken.

## Boundaries
- Must not change how seats are booked or counted in storage.
- Must not show who booked.

Allowed by AUT-1 (new columns, filters or fields that add to what is there and take nothing away).

GitHub: #4
