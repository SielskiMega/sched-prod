---
key: SCHED-4463
title: "type: move hard-coded font sizes to the type scale"
status: open
labels: [from:product, agent-ready]
---

## Intent
Move every font size set in a component to the type scale in the tokens (DES-1). Nothing visible changes.

## Acceptance
- Given the component sources, when searched for font sizes, then every one refers to a type-scale token.
- Given any page before and after, when screenshots are compared, then they match.
- Given the type scale, when the change ships, then no size has been added to it or changed.

## Boundaries
- Must not change any text size a user sees.
- Must not add a text-size setting; that is follow-up work.

Allowed by AUT-1 (bringing code in line with a rule in `specs/` when nothing visible changes).

GitHub: #11
