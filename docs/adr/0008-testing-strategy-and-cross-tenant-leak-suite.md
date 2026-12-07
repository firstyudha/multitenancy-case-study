# ADR 0008: Testing strategy and the cross-tenant leak suite

- **Status:** Accepted, 2026-12-07
- **Deciders:** project owner, builder
- **Design spec (private):** sections 12, 12.1 and 14

> Published from the private implementation repository. File names in this record refer to that repository; [the code is available on request](../../README.md#about-the-code).

## Context

The claim of this repository is that one school can never see another school's data, on either
tier. A claim like that is only worth the tests that would fail if it stopped being true. Two
things make isolation easy to test badly:

- **Application filters hide a broken policy.** The repositories filter by `tenant_id` as extra
  protection. A test that only goes through them stays green with row-level security (RLS) off.
- **An empty table is always isolated.** "I saw no foreign rows" means nothing unless a foreign row
  was there to see.

## Decision

**1. Five levels, each with a job the others cannot do.**

| Level | Tool | Runs against | What only it can show |
|---|---|---|---|
| Unit | `bun test` | Pure code and in-memory fakes | Domain rules, service behaviour, step order and rollback of a promotion, the token bucket on a fake clock |
| UI component | Vitest, `@vue/test-utils` | Mounted components, services mocked | What a screen does with an answer, including `429` and `503` |
| Integration | `bun test` | Real Postgres 18 containers; the API through `app.handle(...)` | SQL, constraints, RLS, routing, the HTTP contract, promotion against real databases |
| End to end | Playwright (Chromium) | A whole throwaway stack | That the pieces work from a browser: subdomains, sign-in, a promotion seen by two people |
| Load | k6 | A separate stack ([results](../results/noisy-neighbor.md)) | The noisy-neighbor behaviour; it asserts nothing and is not a test gate |

Domain, application and tenancy code is written test first. Anything about SQL or RLS is tested
on real Postgres; a fake is never evidence about the database.

CI runs lint, typecheck, the [dependency rules](0007-hexagonal-modules-enforced-dependency-rule.md),
unit, component, integration and end-to-end tests on every pull request and on pushes to `main`.
Load tests are run by hand.

**2. A leak suite of its own, run once per tier.**
`leak-suite.test.ts` runs every case with
tenant A on the shared database and again with A on a dedicated slot. The other school's rows are
planted **in the same physical database as A's**, so routing cannot be what hides them. On the
dedicated tier that stands for a stray row in a slot, such as a botched copy would leave.

| Case | What is tried | What must happen | What it proves |
|---|---|---|---|
| case 1 | `app_runtime` selects and inserts with no tenant context | 0 rows; insert refused (`42501`) | The default is closed, not open |
| case 2 | A's context selects all rows, and asks for B's row by id | B's row is not there; `404` over HTTP | RLS hides other tenants' rows |
| case 3 | A inserts, or updates a row to, B's `tenant_id` | Refused (`42501`) | `WITH CHECK`: no writing into another tenant |
| case 4 | A's row references B's row | Refused (`23503`) | Composite foreign keys, even if code is wrong |
| case 5 | A's token used at B's address | `403` `tenant-mismatch` | The token is bound to its school |
| case 6 | A repository written without a tenant filter lists everything | Only A's rows | **RLS is the enforcing layer**, not the application filter |
| case 7 | The same pooled connection is used again after a request | No tenant context left on it | The context is transaction-local |

The suite also checks: every table of the tenant schema without a context (and that the schema's
tables are exactly the known list, so a new table cannot be forgotten); `users` and login across
schools; 40 interleaved requests on a pool of 2 connections; and that no file under
`modules/` branches on tier.

**3. A second line in the resource tests.** Most resources have their own "RLS alone hides B's row"
test, which plants a row and reads it by id without any tenant filter.

**4. A guard that stops the migrator.** After migrating, the
RLS coverage check refuses any tenant table
without forced RLS, exactly one `tenant_isolation` policy that mentions `app.tenant_id`, and the
expected grants. It refuses to finish, so the API does not start and the tests do not run.

## Evidence

**The suite has been seen to fail.** Each change below was made in the working tree at commit
`70afaa7`, `bun run test:integration` was run, and the change was thrown away. Without a change,
the same commit gave 917 passes and no failure.

| Deliberate break | What happened |
|---|---|
| The unit of work sets `app.tenant_id` for the session, not the transaction | 3 failures: case 7 on both tiers, and the unit-of-work test that says the setting does not outlive its transaction |
| The auth guard stops comparing the token's `tid` with the school of the request | 4 failures: case 5 in both directions, on both tiers |
| The `grades` policy becomes `USING (true)` | The migrator refused all three tenant databases; no test ran |
| The `grades` policy becomes `USING (true OR current_setting('app.tenant_id', true) IS NOT NULL)` | The migrator guard **passed it**. 18 tests failed, among them "RLS alone hides B's row" for grades on both tiers and the leak suite's `grades: SELECT sees 0 rows` |

**Coverage of the rules.** `bun test --coverage apps/api/src packages/db/src` (unit tests only, same
commit): every file in `application/` has at least 95 % of its lines covered, and every file in
`domain/` at least 90 % except `platform/domain/errors.ts` (89.9 %). The spec's target was 90 %.

## What the tests do not catch

- **The guard reads policy text.** It looks for `app.tenant_id` in the expression, so the fourth
  break above gets past it. It checks tables only, not views or functions.
- **Case 2's by-id and HTTP checks do not prove RLS.** They go through the campus repository,
  which filters by tenant, so they would stay green with RLS off. The proof in case 2 is its raw
  `select` of all campuses; case 6 is the other.
- **`academic_terms` has no "RLS alone" test.** Its isolation test goes through the repository,
  which filters by tenant.
- **The every-table "0 rows" case is empty for a table nobody wrote to.** The leak suite plants
  rows only for some tables; for the others it relies on what earlier test files left behind.
- **`42501` can come from a missing grant** as well as from RLS. The migrator checks the grants
  separately.
- **In the concurrency test, the dedicated tier's foreign requests are stopped by routing** (B's
  row is in another database), so that part says nothing about RLS there. Cases 2 and 6 do. The two
  schools never share a pooled connection there either, so it could not notice a tenant context
  left over from the other school. Case 7 looks for a leftover context directly.
- **Fakes are not Postgres.** String order, for one, differs from database collation.
- **No unit test runs the k6 script**; a run checks its request counts instead.
- **End-to-end tests run in Chromium only.**

## Alternatives considered

| Option | Why not |
|---|---|
| A mocked database, or SQLite in tests | No row-level security. It would test the filter that is only the extra protection. |
| Test isolation only over HTTP | The repositories' filters would hide a missing policy. Case 6 and the "RLS alone" tests exist to rule that out. |
| Test the shared tier only | A slot has the same policies and a different route to them; "identical on both tiers" is the claim ([ADR 0003](0003-identical-schema-across-tiers.md)). |
| One long-lived test database | Results would depend on history. Each run starts from empty `tmpfs` databases and removes them. |
| Generated or property-based isolation tests | More coverage of inputs, but the risk here is a missing policy or a leaked context, which named cases state more plainly. |

## Consequences

- Integration and end-to-end tests need Docker; unit and component tests do not.
- A new tenant table is picked up by the every-table cases and the migrator guard by itself. Its
  "RLS alone" test is still written by hand, and review has to ask for it.
- The end-to-end job runs beside the others and is now the slowest: 169 to 183 seconds in three
  runs on GitHub's runners, so a pull request waits about three minutes instead of two.
- The guard's text match is a known weak point. Comparing the exact policy expression would close
  it, at the price of a brittle string.
