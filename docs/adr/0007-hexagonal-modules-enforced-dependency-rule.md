# ADR 0007: Module-first hexagonal structure with an enforced dependency rule

- **Status:** Accepted, 2026-12-03
- **Deciders:** project owner, builder
- **Design spec (private):** sections 7, 14 and 15

> Published from the private implementation repository. File names in this record refer to that repository; [the code is available on request](../../README.md#about-the-code).

Numbers 0004 to 0006 were reserved for the other ADRs listed in spec section 14 (0004 and 0005
arrived with M5).

## Context

The point of this repository is that tenancy can be explained and checked. That needs two things
from the backend's structure. Business rules have to be testable without a database or a web
framework. And code that knows about connections, tiers and database targets has to stay out of
the business code, so that "no repository or service knows which tier it is on" is something a
reader can verify.

A layering rule that only lives in a document erodes. M3 alone grew one module to eleven route
groups, each of them a chance to import a Drizzle table into a service "just this once".

## Decision

**1. Module first, hexagonal inside each module.**

```
apps/api/src/
  modules/{platform,identity,academic}/
    domain/          entities, rules, domain errors (pure TypeScript)
    application/     one service per use-case cluster, repository ports, in-memory fakes
    infrastructure/  Drizzle adapters
    http/            Elysia route plugins, DTO mapping
  shared/{tenancy,http,kernel,persistence}/
  bootstrap.ts       the wiring, by hand
  main.ts            starts the process
```

The wiring lives in `bootstrap.ts` so that the integration
tests can build the same application as `main.ts`, which nothing
imports.

**2. The dependency rule is checked by dependency-cruiser.** The rules are in
`rules.cjs`. `bun run arch:check` runs them
over `apps/api/src`, `packages/db/src` and `packages/contracts/src`, and CI runs it on every pull
request and on pushes to `main`.

Type-only imports are checked too: the options set `tsPreCompilationDeps: true`, so an
`import type` is an edge like any other, for every rule below, cycles included. Without it those
imports are gone before the graph is built, and `import type { SQL } from "drizzle-orm"` in
`application/` passed (probed at the end of M3).

| Rule | What it forbids |
|---|---|
| `domain-is-pure` | A module's `domain/` importing anything outside that same `domain/` folder: npm packages, Node built-ins, other layers, other modules. Domain test files are exempt. |
| `application-no-adapters` | `application/` importing any module's `infrastructure/` or `http/`. |
| `core-no-frameworks` | `domain/` and `application/` importing `elysia`, `@elysia/*`, `@elysiajs/*`, `drizzle-orm`, `postgres`, `jose`, `@sinclair/typebox` or the contracts package. |
| `core-no-shared-adapters` | `domain/` and `application/` importing `shared/kernel/adapters`, `shared/http` or `shared/persistence`. They use the kernel ports. |
| `core-no-tenancy-or-db` | `domain/` and `application/` importing `shared/tenancy` or the `db` package: they never see connections, tiers or targets. |
| `no-import-main` | Anything importing `main.ts`. |
| `no-circular` | Dependency cycles. |

`rules.test.ts` runs the rules against
deliberately broken fixture files and
asserts that the forbidden edges are reported by the expected rule. A rule that stops matching
fails a unit test, not just silently passes.

**3. The graph keeps `node_modules` edges.** While planning M2 we found that `arch:check` passed
when `application/` imported Elysia or Drizzle: the configuration *excluded* `node_modules`,
which removes those edges from the graph, so no rule about a framework could ever match. The fix
is `doNotFollow: { path: "node_modules" }`: dependency-cruiser does not walk into packages, but
the import of a package stays visible. A test in `rules.test.ts` pins that the repository's
configuration does not exclude them again. The lesson is that a check that has never been seen to
fail proves nothing.

**4. Services and repositories are built per request from the tenant handle.** A repository
factory takes a `TenantDbHandle` (the open transaction with the tenant context already set, see
[ADR 0002](0002-rls-enforcing-layer-transaction-local-context.md)), and the service is built on
top of it inside the unit of work. No repository holds a global connection to a tenant database,
and none knows which tier it is on. Two use cases that hash or verify a password (login and
teacher creation) are instead handed the unit-of-work entry point, so that argon2 never runs
while a transaction is open. The platform login is built once at startup, on the catalog
connection: it has no tenant.

**5. Boundaries between modules are kept by duplication where a domain would otherwise import
another.**

- Each of the three domains has its own `normalizeEmail`
  (academic,
  identity,
  platform), because `domain-is-pure`
  forbids sharing one, even through `shared/kernel`.
- The `academic` module writes the `users` table for teacher accounts: `POST /teachers` creates
  the login row (role `teacher`) and the teacher row in one transaction, and
  `PATCH /teachers/{teacherId}` can change that user's name and email
  (`drizzle-teacher-repository.ts`).
  `identity` reads the same table for login. The two modules share a table, not code. We accept
  that over a cross-module call that would have to join a transaction it does not own.

## What the check does not catch

These limits are real; review has to cover them.

- **`core-no-frameworks` is a deny list.** `application/` importing a package or Node built-in
  that is not named there passes. Only `domain/` is closed to everything.
- **`application/` may import another module's `domain/` or `application/`.** No module does
  today.
- **`infrastructure/` and `http/` are not restricted**, apart from `main.ts` and cycles.
- **Rules about behaviour are not import rules.** "No tier branching in modules" and "repositories
  are built per request" are held by the types handlers are given (`dbTarget` is not exposed to
  them) and by review.
- `apps/web` is not covered by `arch:check`.

## Alternatives considered

| Option | Why not |
|---|---|
| Layer-first (`controllers/`, `services/`, `repositories/` at the top) | One feature is spread over every folder, and module boundaries (platform, identity, academic) disappear, which are the ones that matter here: only `platform` is about the catalog. |
| Handlers that call Drizzle directly | Much less code for a CRUD-sized domain. But every rule (ownership, weight budget, roster checks) would be testable only over HTTP with a database, the tenant handle and the framework would meet in every handler, and "RLS alone is enough, filters are extra" would be harder to demonstrate with a swappable repository. |
| Hexagonal by convention, without enforcement | Costs nothing until the first shortcut. The M2 finding above shows that even an enforced rule can be silently ineffective; an unenforced one has no signal at all. |
| One package per module, with boundaries from package exports | Stronger than import rules, but more build and workspace configuration than three small modules justify, and it would not separate layers inside a module without still more packages. |

## Consequences

- **Application and domain code is tested without a database.** Services run against in-memory
  repositories that implement the same ports. The fakes are a second implementation to keep
  honest: integration tests on real Postgres, on both tiers, remain the evidence for SQL,
  constraints and RLS, and the fakes are known to differ in places (for example string ordering
  against database collation).
- **A resource costs many files:** domain type, port, fake, service, Drizzle adapter, contract
  and route plugin, then wiring in `bootstrap.ts`. For plain CRUD that is more ceremony than the
  behaviour needs.
- **The database stays the referee.** Adapters translate SQLSTATE 23505 and 23503 into domain
  errors; services do not pre-query for duplicates.
- **Domain errors cannot import the HTTP layer's types.** They match the `ProblemError` shape
  structurally, and `shared/http` maps them to Problem Details.
- **Some deliberate duplication** (`normalizeEmail`). The three email
  functions can drift: only the academic one also validates the shape, and the database
  constraints are what finally hold the stored form (`users` requires
  `email = lower(btrim(email))`, `platform_operators` requires `email = lower(email)`).
- **A shared table between two modules** means a change to `users` has to be checked in both.
