# ADR 0001: Hybrid tenant isolation (shared database with RLS, plus dedicated instances)

- **Status:** Accepted, 2026-12-02
- **Deciders:** project owner, builder
- **Design spec (private):** sections 1, 2 and 4.1

> Published from the private implementation repository. File names in this record refer to that repository; [the code is available on request](../../README.md#about-the-code).

## Context

Each tenant is a school organization: one independent school, or a foundation (yayasan) that runs
several campuses inside a single tenant. The case study (spec section 1) has three business
drivers, and they pull in different directions:

1. **Small schools are price-sensitive.** They accept shared infrastructure, and there are many of
   them. A per-tenant database server for each one would cost more than they pay.
2. **Foundations require physical separation** of their students' data (data about minors) by
   contract. This requirement is simulated for the case study; nothing here claims real compliance.
3. **Noisy neighbors.** One large school generating end-of-term reports must not slow down
   everyone else.

No single isolation model satisfies all three. Whatever we choose also has to keep application
code tier-agnostic: services and repositories must not branch on where a tenant lives.

## Decision

Two tiers, chosen per tenant and recorded in the catalog (`tenants.tier`, `tenants.db_target`):

- **Standard:** the tenant's rows live in one shared Postgres database (`shared-db`), next to other
  standard tenants. Row-level security is the enforcing isolation layer (see [ADR 0002](0002-rls-enforcing-layer-transaction-local-context.md)).
- **Dedicated:** the tenant gets **its own Postgres container** (`dedicated-slot-1`,
  `dedicated-slot-2` in `docker-compose.yml`), with its own CPU,
  memory limit, disk volume and connection pool.

"Dedicated" means a separate **instance**, never a second database inside the shared server. A
second database on `shared-db` would still share that server's CPU, memory, buffer cache and disk.
The noisy-neighbor demo (spec section 13, milestone M7) would then show the "dedicated" tenant
still hurting its neighbors, which would disprove the architecture it is meant to support. The
spec lists this as an anti-goal. Every Postgres container in Compose gets the same `cpus` and
`mem_limit` (the shared `x-postgres` anchor), so the comparison is fair.

The application sees both tiers through one code path. A request resolves its tenant to a
`db_target` (`shared`, `slot-1`, ...). The connection registry
(`apps/api/src/shared/tenancy/connection-registry.ts`)
is the only place that maps a `db_target` to a physical pool, and
`drizzle-tenant-unit-of-work.ts`
calls it exactly once. Nothing under `apps/api/src/modules/` mentions a tier; the
"tier transparency" test in
`apps/api/test/integration/leak-suite.test.ts`
checks both facts.

## Alternatives considered

| Option | Why not (alone) |
|---|---|
| Shared tables + `tenant_id` + RLS only | Cheapest and simplest, and fine for small schools. But it offers no physical separation for foundations, and every tenant shares every resource, so the noisy-neighbor problem has no structural fix. |
| Schema per tenant | Better logical separation than RLS alone, but still one instance: CPU, memory and disk remain shared, so it does not answer drivers 2 or 3. Migrations multiply with the tenant count, and Drizzle handles dynamic schemas awkwardly. It is a non-goal of this project and is recorded here only as a rejected option. |
| Database instance per tenant only | Strongest isolation, but expensive and heavy to operate for hundreds of small, price-sensitive schools. |
| **Hybrid (chosen)** | Matches each driver to the cheapest model that satisfies it. It has more moving parts, and those parts are the point of this project. |

## Consequences

- **Several connection pools.** The API holds one pool per Postgres instance (catalog, shared, and
  each slot), all as the same `app_runtime` role. Pool sizing is per instance, and a dedicated
  tenant's load cannot exhaust the shared pool.
- **Routing through the catalog.** Every tenant request first looks up the tenant's `db_target`.
  The lookup goes through a cached directory
  (`cached-tenant-directory.ts`,
  TTL from `TENANT_CACHE_TTL_MS`), so the catalog is not hit on every request. A stale cache
  entry after a tier change would route to the wrong instance, so the directory has an explicit
  `invalidate(slug)` that promotion (M5) must call.
- **Promotion is required.** A school that grows, or a foundation that signs on after starting on
  Standard, has to move from the shared database to a dedicated instance. That is milestone M5: an
  app-level row copy with a short write-freeze
  ([ADR 0005](0005-promotion-by-app-level-copy-with-write-freeze.md)). It depends on the identical
  schema described in [ADR 0003](0003-identical-schema-across-tiers.md).
- **Dedicated instances are pre-provisioned slots**, not created on demand (spec 4.3,
  [ADR 0004](0004-dedicated-slots-instead-of-dynamic-provisioning.md)). Production would provision
  them with infrastructure-as-code or a database operator.
- **Isolation must be proven on both tiers.** The leak suite runs every case against the shared
  database and against a dedicated slot (`describe.each(TIERS)`), because RLS stays on in
  dedicated databases too.
- **More operational surface:** four Postgres containers in the dev stack instead of one, and
  migrations that must be applied to every tenant database (the migrator does this; see ADR 0003).
