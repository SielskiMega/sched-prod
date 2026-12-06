---
key: SCHED-4468
title: "spacing: move hard-coded margins to the spacing scale"
status: open
labels: [from:product, agent-ready]
---

## Intent
Move every margin and padding set in a component to the 4 px spacing scale in the tokens (DES-3). Nothing visible changes.

## Acceptance
- Given the component sources, when searched for margins and padding, then every one refers to a spacing token.
- Given any page before and after, when screenshots are compared, then they match.
- Given the spacing scale, when the change ships, then no step has been added or changed.

## Boundaries
- Must not change any layout a user sees.
- Must not add a dense layout; that is follow-up work.

Allowed by AUT-1 (bringing code in line with a rule in `specs/` when nothing visible changes).

GitHub: #13
