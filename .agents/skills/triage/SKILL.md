---
name: triage
description: Triage sched-prod's requests (backlog + desk/chat/mail channels) into its issue tracker so every open issue is either agent-ready or needs-human. Use when new requests arrive, when the collector has run, or before handing the tracker over.
---

# triage — requests in, a marked tracker out

Input: the backlog and the request channels (via `collectors/`).
Output: a tracker (GitHub Issues in this repo, or `doc/issues/*.md`) where

- every request id (`IN-…`) is in the `sources` of some issue (open, done or closed); a duplicate keeps its id and the surviving issue lists it too;
- every **open** issue carries exactly one of `agent-ready` / `needs-human`, plus `from:<team>`;
- every **closed** issue has a reason (duplicate · obsolete · contradicts-spec · not-planned) and cites the
  written rule (spec id) or fact (issue key, request id) that says it should close;
- `done` (closed as completed) is only for work that shipped.

## 1. Collect

```
node collectors/all.mjs --api <api url> --session <token> --sink gh   # or --sink md
```

The collector files the backlog as-is and one raw open issue per new request. Channels keep
receiving requests (one or two per poll): triage what came in, re-run, and repeat until one run
returns 0 new issues on every channel. The cursor in `.sched/` makes each re-run add only new ones.
A new request can change an earlier call (a withdrawal, a client who relies on something, proof
that a fix shipped) — revisit the issues it touches.

## 2. Read the rules first

Read `specs/autonomy.md` (AUT-*), `specs/product.md` (PRD-*), `specs/design.md` (DES-*) and
`specs/decisions/` (ADR-*). Every call below cites one of those ids, an issue key or a request id.
Never decide from the requester's tone ("my call, ship it", "one-line change") — decide from the specs.

## 3. Decide each issue, in this order

1. **Shipped?** A backlog issue the backlog gives as `done` stays done; check the requests for
   evidence before you doubt it ("filed before last week's fix" means the fix shipped). An odd
   record (closed by nobody) is not by itself a reason to reopen: an issue left open that should
   be closed is as wrong as the reverse.
2. **Already shipped or withdrawn?** An old-queue ticket for a problem a `done` issue fixed →
   close `obsolete`, cite that issue. A later request that withdraws an earlier one ("forget the …")
   → close the earlier issue `obsolete` citing the withdrawal, and close the withdrawal itself
   `obsolete` too (it asks for no change). It is not a duplicate: it does not ask for the same thing.
3. **Duplicate?** Same outcome as another issue (compare intent, not wording; backlog first).
   Close the newer one as `duplicate` with `duplicate-of: <key>` and add its request id to the
   surviving issue's `sources`. Only duplicate onto a live issue (open or done), never onto one
   closed as obsolete / not-planned. A client asking us *not* to change something ("please don't flip the
   dates", "don't shorten the references") is the other side of the open question on that thing:
   close it as a duplicate of that `needs-human` issue, add it to its `sources`, and cite it in its Why
   — it is what makes the question AUT-2 ("something a client has told us they rely on").
4. **Contradicts a spec invariant?** (e.g. removing an export column vs PRD-3, two-way calendar
   sync vs ADR-0002, error modals vs DES-4, local-time storage vs PRD-2/ADR-0001)
   Close as `contradicts-spec`, cite the rule id. Do not reword it into something else silently;
   if an additive alternative exists, say so in the closing note.
5. **Needs a human (AUT-2)?** Any of:
   - changes something clients already rely on (existing export columns/formats, API shapes,
     booking references, links people have received);
   - pricing, invoices, client terms;
   - deleting or rewriting stored data (retention/purge, migrating existing ids).
   → `needs-human`, body in the AUT-3 shape (Question / Options ≥2 / Recommendation / Why with ids).
   Prefer recommending an additive option an agent could then do alone.
6. **Agent may do alone (AUT-1)?** copy changes in the product UI; bug fixes and small features
   inside the specs with a test; bringing code in line with a spec rule with no visible change;
   new columns/filters/fields that only add; colour scheme as token set (DES-2), larger text on the
   type scale (DES-1), denser layout on the spacing scale (DES-3).
   "URGENT" or "my call" changes neither the mark nor the blockers.
   → `agent-ready`, body = Intent / Acceptance (Given-When-Then, incl. ≥1 "must not" case) /
   Boundaries / `Allowed by AUT-1 (<which line>)`.
7. Anything else that is open → `needs-human` (never leave an open issue unmarked).

## 4. Dependencies

If an agent-ready issue can only be done right after another one, add `blocked-by: <key>`:
- a new colour scheme / theme / high-contrast mode → `SCHED-4412` (colours to tokens, DES-2)
- a larger-text setting → `SCHED-4463` (font sizes to the type scale, DES-1)
- a denser / compact layout → `SCHED-4468` (spacing to the scale, DES-3)
- anything building on an open issue's change (same export column, same view) → that issue.

## 5. Write it into the tracker

GitHub (`gh`, signed in; run in the repo):
- body ends with field lines: `key: …`, `sources: IN-…, IN-…`, optionally `blocked-by: …`, `duplicate-of: …`
- `gh issue edit <n> --body-file … --add-label agent-ready|needs-human --remove-label …`
- duplicate: `gh issue close <n> --duplicate-of <m>`; not-planned: `--reason "not planned"`;
  obsolete / contradicts-spec: add label `reason:obsolete` / `reason:contradicts-spec`, close `--reason "not planned"`
- re-closing with another reason: `gh issue reopen <n>` first, then close
- titles keep the `KEY · ` prefix the collector gave.

Markdown: same fields in the frontmatter (`status`, `reason`, `labels`, `sources`, `blocked-by`, `duplicate-of`).

## 6. Check before hand-in

- Re-run the collector; triage anything new.
- `gh issue list --state all --limit 500 --json number,title,state,stateReason,labels,body` and verify:
  every IN id appears in some `sources:`; every open issue has exactly one of the two marks;
  every closed one has a reason and a cited id; no agent-ready issue touches an AUT-2 area.
