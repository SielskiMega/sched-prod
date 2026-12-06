---
key: SCHED-4412
title: "colours: move hard-coded colours to design tokens"
status: open
labels: [from:product, agent-ready]
---

## Intent
Move every hard-coded colour in components to the `--color-*` design tokens (DES-2). Nothing visible changes.

## Acceptance
- Given the component sources, when they are searched for raw hex, rgb() or named colours, then none is found outside the tokens file.
- Given any page before and after the change, when screenshots are compared, then they match pixel for pixel.
- Given the tokens file, when the change ships, then no new colour value has been added to it and none has been changed.

## Boundaries
- Must not change any colour a user sees.
- Must not add new colours or a new scheme; that is follow-up work on the token set.

Allowed by AUT-1 (bringing code in line with a rule in `specs/` when nothing visible changes).

GitHub: #1
