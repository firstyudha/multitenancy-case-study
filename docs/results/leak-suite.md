# Cross-tenant leak suite: results

The claim of the case study is that one school can never see another school's data, on either tier.
This page summarizes the evidence. The full reasoning is in
[ADR 0008](../adr/0008-testing-strategy-and-cross-tenant-leak-suite.md).

## How the suite is built

- It runs on **real PostgreSQL 18**, never on a mock or SQLite, because only the real database has
  row-level security.
- Every case runs **twice**: once with school A on the shared database, once with A on a dedicated
  slot.
- School B's rows are planted **in the same physical database as A's**, so routing to another server
  cannot be what hides them. An empty table would prove nothing.

| Case | What is tried | Required result | What it proves |
|---|---|---|---|
| 1 | Query and insert with no tenant set | 0 rows; insert refused (`42501`) | The default is closed, not open |
| 2 | A's context selects all rows, and asks for B's row by id | B's row is not there; `404` over HTTP | RLS hides other tenants' rows |
| 3 | A inserts, or updates a row to, B's `tenant_id` | Refused (`42501`) | `WITH CHECK`: no writing into another tenant |
| 4 | A's row references B's row | Refused (`23503`) | Composite foreign keys hold even if code is wrong |
| 5 | A's token used at B's address | `403` `tenant-mismatch` | The token is bound to its school |
| 6 | A repository written **without a tenant filter** lists everything | Only A's rows | **RLS is the enforcing layer**, not the application filter |
| 7 | The same pooled connection is used again after a request | No tenant setting left on it | The tenant setting is transaction-local |

The suite also checks every tenant table with no tenant set (and that no new table can be
forgotten), sign-in across schools, 40 interleaved requests on a pool of only 2 connections, and that
no business module branches on the tier.

A guard in the database migrator adds one more line of defence: it refuses to finish, so the API
cannot start, if any tenant table lacks forced RLS, its isolation policy, or the expected grants.

## The suite has been seen to fail

A test that has never failed might not be testing anything. Each break below was made on purpose,
the integration tests were run, and the break was thrown away. Without a break, the same commit gave
**917 passing tests and no failure**.

| Deliberate break | What caught it |
|---|---|
| The tenant is set for the whole session instead of one transaction | 3 failures: case 7 on both tiers, plus a unit-of-work test |
| The auth guard stops checking that the token belongs to the school | 4 failures: case 5 in both directions, on both tiers |
| The `grades` policy becomes `USING (true)` | The migrator guard refused all three tenant databases; nothing started |
| The `grades` policy becomes `USING (true OR current_setting('app.tenant_id', true) IS NOT NULL)` | The migrator guard **let it through**. 18 tests failed, on both tiers |

The last row is the important one: the guard has a known weak spot, and the tests caught what it
missed. That is why there are several layers.

## What the tests do not catch

Published so nobody has to guess:

- The migrator guard reads the policy text, so a policy that mentions the tenant setting but does not
  really use it can pass it (the fourth break above). It checks tables only, not views or functions.
- Some checks in case 2 go through a repository that filters by tenant, so on their own they would
  pass with RLS off. The proof is case 2's raw query and case 6.
- One table (`academic_terms`) has no "RLS alone" test of its own.
- An error `42501` can come from a missing grant as well as from RLS; the migrator checks grants
  separately.
- End-to-end tests run in Chromium only.

## Coverage

Unit-test line coverage: every file in the `application` layer at least 95 %, every file in the
`domain` layer at least 90 % except one at 89.9 %. The target was 90 %.
