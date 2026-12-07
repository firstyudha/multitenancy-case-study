# ADR 0002: RLS is the enforcing layer, with a transaction-local tenant context

- **Status:** Accepted, 2026-12-02
- **Deciders:** project owner, builder
- **Design spec (private):** sections 2 (anti-goals), 4.5, 8.3 and 12.1

> Published from the private implementation repository. File names in this record refer to that repository; [the code is available on request](../../README.md#about-the-code).

## Context

Standard-tier tenants share tables in one database ([ADR 0001](0001-hybrid-tenant-isolation.md)).
Something has to stop tenant A from reading or writing tenant B's rows. The usual answer, a
`where tenant_id = ?` in every query, fails silently: one forgotten filter in one repository
method leaks data, and nothing notices until a customer does.

The API also uses connection pools. Whatever carries "the current tenant" into the database must
not survive on a pooled connection into the next request, which may belong to a different tenant.

## Decision

**1. Postgres row-level security enforces isolation; application filters are extra protection.**
Every tenant table gets the same treatment from one SQL function, `enable_tenant_rls(regclass)`,
in `packages/db/migrations/tenant/0001_tenant_rls.sql`:
`ENABLE` and **`FORCE ROW LEVEL SECURITY`**, one permissive policy `tenant_isolation` for all
commands, and `SELECT, INSERT, UPDATE, DELETE` (no `TRUNCATE`) granted to `app_runtime`. Later
tables call the same function, so the policy cannot drift between tables. Repositories still add
`tenant_id = ?` (see `drizzle-campus-repository.ts`),
but nothing depends on it.

**2. The runtime role cannot get around RLS.** The API connects as `app_runtime`, created in
`docker/postgres/init/01-roles.sh` with `NOSUPERUSER
NOBYPASSRLS NOCREATEROLE NOCREATEDB NOINHERIT`. Tables are owned by `app_owner`, which runs
migrations; `app_runtime` is not a member of it. `FORCE` makes RLS apply even to the owner. It
has no `TRUNCATE`, because `TRUNCATE` is not subject to RLS.

**3. The tenant context is transaction-local.** Every tenant request runs inside one transaction
whose first statement is `select set_config('app.tenant_id', $1, true)`. The third argument
(`is_local = true`) scopes the setting to that transaction, so `COMMIT` or `ROLLBACK` clears it
before the connection returns to the pool. This lives in exactly one place,
`apps/api/src/shared/tenancy/drizzle-tenant-unit-of-work.ts`.

**4. The policy uses `NULLIF`.** The spec's draft policy was
`tenant_id = current_setting('app.tenant_id', true)::uuid`. We use:

```sql
USING      (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid)
WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid)
```

On a fresh connection the setting does not exist, `current_setting(..., true)` returns NULL, and
the comparison is never true: zero rows, inserts rejected. But once a connection has had the
setting applied locally, Postgres keeps the placeholder after the transaction ends, and it reads
back as `''`, not NULL. `''::uuid` raises `22P02 invalid input syntax for type uuid`. Without
`NULLIF`, any query that reached a reused pooled connection without context would fail with a
500 instead of failing closed. With `NULLIF` it returns zero rows, as on a fresh connection.

## Alternatives considered

- **Application-only filters** (Drizzle's global client plus `where tenantId = ...` per call).
  Rejected by spec 4.5 and listed as an anti-goal: correctness depends on every query being
  written right, forever.
- **Session-level `SET app.tenant_id`** (or `set_config(..., false)`). The setting would outlive
  the request and ride the pooled connection into the next one. Resetting it in a `finally` block
  is one missed code path (a crash, a cancelled request) away from a cross-tenant leak.
- **One database role per tenant** (policies on `current_user`, `SET ROLE` per request). It turns
  tenant onboarding into role management on every instance, adds per-tenant grants, and needs
  `SET LOCAL ROLE` discipline anyway, so it has the same pooling problem with more parts.

## Consequences

- **Every tenant request is a transaction**, including reads. A slow handler holds its
  connection for its whole duration, so handlers should not do slow non-database work inside the
  unit of work. Login is the first case: it reads the credentials in a unit of work of its own and
  verifies the argon2 hash only after that has committed
  (`unit-of-work-credential-lookup.ts`).
- **Should be compatible with PgBouncer in transaction pooling mode**, because the setting is
  transaction-local and no session state is relied on. This repo's tests do not exercise
  PgBouncer. Prepared statements need PgBouncer >= 1.21 with `max_prepared_statements`
  configured, because Bun.SQL prepares statements by default. (Statement pooling would not work:
  it forbids multi-statement transactions.)
- **Code that bypasses the unit of work sees nothing.** Raw SQL as `app_runtime` without
  `set_config` returns zero rows and cannot insert. That is the intended failure mode.
- **Enforced by machines, not by review:**
  - The migrator inspects every tenant database after migrating and exits non-zero if any tenant
    table lacks `tenant_id uuid not null`, enabled or forced RLS, the single `tenant_isolation`
    policy referencing `app.tenant_id`, `app_owner` ownership, or the right grants (and fails if
    `app_runtime` has `TRUNCATE`):
    `packages/db/src/migrator/rls-coverage.ts`,
    with facts read by `rls-facts.ts`. Role
    attributes are checked by `role-safety.ts`.
  - The cross-tenant leak suite runs on both tiers in CI.

## Evidence

Leak suite: `apps/api/test/integration/leak-suite.test.ts`,
run once for the standard tier (`shared`) and once for the dedicated tier (`slot-1`) with
`describe.each(TIERS)`. Spec 12.1 numbering:

| Case | What it checks |
|---|---|
| 1a / 1b | With no tenant context, `SELECT` as `app_runtime` sees 0 rows, and `INSERT` is rejected (`42501`). |
| 2 | Under A's context, B's rows are invisible by list and by id; over HTTP, A asking for B's campus gets `404`. |
| 3 / 3b | Inserting a row with B's `tenant_id`, or updating A's row to B's, fails `WITH CHECK` (`42501`). |
| 4 | A composite FK stops A's student from referencing B's campus (`23503`); see [ADR 0003](0003-identical-schema-across-tiers.md). |
| 5 | A's real login token against B, named by `X-Tenant-Slug` or by `Host`, returns `403 tenant-mismatch` with none of B's data; the reverse direction too, and each token still works on its own school. |
| users | Under A's context B's users are invisible, with or without a tenant filter; B's credentials planted in A's database cannot log in to A; one email registered at both schools reaches only its own account. |
| 6 | A test-only repository with no tenant filter (`support/unfiltered-campus-repository.ts`) still returns only A's rows. RLS alone is doing the work. |
| 7 | After an HTTP request on a pool of one connection, that same connection has no `app.tenant_id` (`null` or `''`) and `count(*)` is 0, not a cast error. |
| concurrency | 40 interleaved A/B requests on a pool of two: every own request gets `200` with the right id, every cross request `404`. |

Related checks: `packages/db/test/integration/migrations.test.ts`
proves the RLS guard catches an unprotected table, that `app_runtime` cannot create tables, and
that a reused connection with an empty setting returns 0 rows rather than an error.
`apps/api/test/integration/tenancy.test.ts`
checks that `app.tenant_id` does not outlive the transaction.

**Mutation checks** (M1, Task 11). Each change was applied alone, the integration suite run, and
the change reverted:

| Mutation | Result |
|---|---|
| (a) Remove `FORCE ROW LEVEL SECURITY` from `enable_tenant_rls` | The migrator refused to finish on `shared`, `slot-1` and `slot-2` (`"row level security is not forced"` for `campuses` and `students`); `migrator-test` exited 1, so no tests ran. |
| (b) `set_config(..., true)` changed to `false` | 56 pass, 3 fail: case 7 on both tiers, plus `tenant unit of work > app.tenant_id does not leak past the transaction` (it read back the previous tenant's id). |
| (c) Composite FK replaced by a plain `campus_id -> campuses(id)` FK | 57 pass, 2 fail: case 4 on both tiers (the cross-tenant insert succeeded). |

With the tree unmodified the suite passes (59 tests at the end of Task 11).

**Mutation checks** (M2, authentication), same method:

| Mutation | Result |
|---|---|
| (a) Remove the `tid` comparison from `authenticateTenant` | 96 pass, 4 fail: case 5 and its reverse, on both tiers. |
| (b) Remove `tenantAuth` from the authenticated route group in `app.ts` | `route-access.test.ts`: 6 pass, 7 fail (no token, platform token, other-tenant token and the teacher role check). |
| (c) Add `GRANT DELETE ON platform_operators TO app_runtime` | The migrator refused to finish on `catalog` (`"app_runtime must not have DELETE"`); `migrator-test` exited 1, so no tests ran. |

With the tree unmodified the integration suite passes (100 tests at the end of M2).
