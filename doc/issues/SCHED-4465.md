---
key: SCHED-4465
title: "API: rate-limit replies carry no Retry-After header"
status: open
labels: [from:client, agent-ready]
---

## Intent
When the API answers 429 (rate limited), the reply carries a `Retry-After` header with the seconds until the caller may try again.

## Acceptance
- Given a caller over the rate limit, when it calls the API, then the 429 reply has `Retry-After` set to a whole number of seconds > 0.
- Given a caller who waits that long, when it calls again, then it is not rate-limited for that reason.
- Given a caller under the limit, when it calls, then replies are unchanged and carry no `Retry-After`.

## Boundaries
- Must not change the rate limits themselves or the 429 body.
- Must not change any other API reply.

Allowed by AUT-1 (new columns, filters or fields that add to what is there and take nothing away).

GitHub: #12
