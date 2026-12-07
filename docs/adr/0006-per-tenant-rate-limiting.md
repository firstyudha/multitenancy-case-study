# ADR 0006: Per-tenant rate limiting, in memory

- **Status:** Accepted, 2026-12-05
- **Deciders:** project owner, builder
- **Design spec (private):** sections 4.6, 5.3, 8.1, 9 and 13
- **Milestone:** M6

> Published from the private implementation repository. File names in this record refer to that repository; [the code is available on request](../../README.md#about-the-code).

## Context

Schools on the shared tier share one Postgres instance, so one school's heavy use slows the
others ([ADR 0001](0001-hybrid-tenant-isolation.md)). The cheap answer, before moving a school to
its own instance ([ADR 0005](0005-promotion-by-app-level-copy-with-write-freeze.md)), is to cap
how many requests each school may send. The API is a single instance, and the limit has to be
switchable and tunable without code changes, so that the noisy-neighbor demo (M7) can measure
with and without it.

## Decision

**A token bucket per school, held in the API process behind a `RateLimiter` port.**

- The allowance is the catalog's `tenants.rate_limit_per_minute` (default 600). A bucket holds at
  most one minute's allowance and refills continuously, so a new or idle school may send its whole
  minute at once. There is no separate burst setting.
- The limiter runs after the school is resolved and the caller authenticated, and before the write
  freeze, the role guard, validation and any database work (spec 5.3). Only requests that
  authenticate for a school can spend its allowance: a missing, foreign or platform token cannot.
- **Public tenant routes (login) have a bucket of their own**, with the same allowance. Login has no
  caller to authenticate; in one shared bucket, an anonymous flood on the login page would lock out
  signed-in users.
- A refused request takes no token, so a client that keeps hammering still gets back in at the
  time `Retry-After` named. Requests refused later (role, validation, write freeze) did cost one.
- Over the limit: `429` `rate-limited` with `Retry-After` (seconds until one token is back).
  Every answer of a limited route carries `RateLimit-Limit` (the per-minute allowance),
  `RateLimit-Remaining` (whole tokens left) and `RateLimit-Reset` (seconds until full).
- `RATE_LIMIT_ENABLED=false` switches the limiter off: no `429`, no `RateLimit-*` headers. The
  per-school field tunes the allowance; it cannot switch the limiter off.
- Both tiers are limited by the same code. Platform routes, `/health`, `/ready` and `/docs` are not.

The bucket arithmetic is pure (`shared/kernel/token-bucket.ts`, whole numbers only, so it never
drifts); the in-memory adapter and the Elysia plugin (`shared/http/rate-limit.ts`) are the only
other parts.

## Alternatives

| Option | Why not |
|---|---|
| One global limit | Throttles every school for one school's load: the problem it should solve |
| Per user | A school with many accounts still gets as much as it asks for |
| Per IP address | Schools share addresses behind NAT, and the API sits behind a proxy. A useful addition for login, not a substitute |
| Fixed window | A double burst at every window edge, and a `Retry-After` of up to a whole window |
| Sliding-window log | Remembers every request to say what two numbers say |
| A limit in a reverse proxy | The proxy knows neither the catalog's allowance nor who authenticated |
| Redis now | A second service to run and fail, for one API instance |

## Consequences

- **Single instance only.** Two API instances would each grant the full allowance. The production
  path is a Redis adapter behind `RateLimiter` (the port is already asynchronous).
- **A restart refills every bucket.**
- A limit changed through the platform API applies to the school's next request. One edited with
  SQL applies after `TENANT_CACHE_TTL_MS`. A raised limit does not refill the bucket: a throttled
  school recovers at the new rate.
- **An anonymous flood can still block one school's new sign-ins.** Signed-in users are unaffected.
  A per-address limit on login is the follow-up.
- **The limiter counts requests, not cost or concurrency.** A grade report costs the same token as
  a campus list, and a full bucket may be spent at once: at the default, 600 reports together. A
  school's limit must be set with its heaviest request in mind; weights per route or a concurrency
  cap would be the next step.
- A refused request still costs a tenant lookup (cached) and a token check. It never opens a
  database transaction.
