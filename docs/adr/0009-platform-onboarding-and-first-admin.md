# ADR 0009: Platform onboarding and the school's first admin

- **Status:** Accepted, 2026-12-04
- **Deciders:** project owner, builder
- **Design spec (private):** sections 5.3 and 9

> Published from the private implementation repository. File names in this record refer to that repository; [the code is available on request](../../README.md#about-the-code).

## Context

Onboarding (`POST /api/v1/platform/tenants`) writes only the catalog. The new school then has a
database target and no user, and every tenant route that creates users needs a school admin's
token. Without one more step, a school onboarded from the console can never be used.

The spec said platform routes touch only the catalog and never use a tenant-scoped handle (the
promotion job excepted). A school's accounts live in its own data, so closing the gap needs a
platform write there. The owner approved that exception on 2026-12-04.

## Decision

**A separate route, `POST /api/v1/platform/tenants/{tenantId}/admins`, creates the first
`school_admin` of an active school.**

- It writes exactly one `users` row, through the school's
  `TenantUnitOfWork`: the same runtime role,
  transaction-local `app.tenant_id` and Row Level Security as a request of that school
  ([ADR 0002](0002-rls-enforcing-layer-transaction-local-context.md)). No owner role and no
  special connection.
- The provisioner
  looks the school up in the catalog without the cache, then hands that record to the unit of
  work. It contains no tier or target logic.
- It works **once**: if the school has any `school_admin`, the answer is 409 `admin-exists`. An
  email another user of the school holds is 409 `email-taken`; a school that is not active is
  409 `tenant-not-active`.
- The operator chooses the initial password (8 to 128 characters). It is hashed before the
  transaction opens, and is neither returned nor logged. The response is `201` with
  `Cache-Control: no-store`.

## Alternatives considered

| Option | Why not |
|---|---|
| Create the admin inside `POST /tenants` | Onboarding is one catalog transaction (tenant row plus slot claim). The admin lives in another database, so the two cannot commit together: a failure of the second write would leave a tenant without an admin anyway, or need compensation. A separate route makes that state visible and repeatable. |
| A CLI script run by whoever operates the stack | Keeps the platform API catalog-only, but onboarding from the console would stop halfway, and the script would need database credentials on the operator's machine or a shell in the stack. |

## Consequences

- **Operator reach.** A platform operator can create an account, with a password they know, in any
  active school that has no admin, and then log in as it. The route changes and deletes nothing
  that exists and returns none of the school's data, but its answers reveal two things: whether an
  active school has an admin (409 `admin-exists`), and, in a school without one, whether an email
  already belongs to one of its users (409 `email-taken`). In a school that has an admin it writes
  nothing.
- **No password recovery.** There is no reset or change of password, and the route does not work a
  second time. A lost first-admin password needs manual database work. Acceptable for this scope.
- **The `Location` header names a resource that has no GET.** The platform cannot read school
  users.
- **Accepted race.** "Is there an admin?" and the insert run in one transaction at read
  committed, and no constraint limits a school to one admin. Two simultaneous first-admin requests
  with different emails can therefore both succeed. Only operators can call the route, and the
  result is a second admin of the intended school, not a leak. Closing it would take a lock or a
  partial unique index that would also forbid later additional admins.
- **The write freeze covers this route (M5).** It does not pass through the tenant request
  lifecycle, so the write-freeze middleware never sees it. Its write goes through the guarded unit
  of work instead, like every request's: the write is registered before the school is looked up
  again, a school that is `migrating` refuses it, and a write registered before the promotion
  froze the school is waited for and so is copied. A promotion that starts between the route's
  status check and the insert therefore either copies the new admin or has the insert refused
  (503 `tenant-migrating`); it can no longer leave the row behind. A request that arrives while
  the school is migrating is refused at the status check (409 `tenant-not-active`).
