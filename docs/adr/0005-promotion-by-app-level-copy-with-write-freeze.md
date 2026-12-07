# ADR 0005: Promotion by app-level copy with a write freeze

- **Status:** Accepted, 2026-12-05
- **Deciders:** project owner, builder
- **Design spec (private):** sections 4.4, 5.3, 8.1, 9 and 10
- **Milestone:** M5

> Published from the private implementation repository. File names in this record refer to that repository; [the code is available on request](../../README.md#about-the-code).

## Context

A standard school lives in the shared database under RLS. When it needs physical isolation, an
operator promotes it: its rows move into a free dedicated slot
([ADR 0004](0004-dedicated-slots-instead-of-dynamic-provisioning.md)) and the catalog points the
school there. The schema is the same on both sides
([ADR 0003](0003-identical-schema-across-tiers.md)), so the move is a plain row copy.

The hard part is not the copy but what goes wrong around it. The job touches three databases
(catalog, shared, slot) that can each fail on their own, the API can die at any moment, requests
keep arriving while rows move, and a commit can succeed with its answer lost. Losing a school's
data, or leaving it read-only until someone notices, is not acceptable for this project, even as
a demo. The constraints: one API instance, the unprivileged `app_runtime` role only, no new
privileges on tenant tables, and no bound parameters or Postgres messages from the copy in logs
(they can hold password hashes and pupils' data).

## Decision

**An in-process job copies the school's rows while the school is read-only, then switches it
over in one conditional catalog transaction. Every delete is derived from catalog state by one
idempotent `reconcile()`.**

### The steps

1. **Claim.** One catalog transaction locks the school's row, checks that it is `active` and on
   `shared`, that no slot is still assigned to it from an earlier attempt, claims the first free
   slot (`SKIP LOCKED`), sets the school `migrating` and inserts a `pending` promotion.
   `POST /platform/tenants/{tenantId}/promotions` answers `202` once this commits; the rest runs in
   the background. A partial unique index allows one live promotion per school.
2. **Freeze.** The job drops the school from the tenant cache. From then on every write is refused:
   school writes with `503` `tenant-migrating` (`Retry-After: 5`), platform writes to the school
   (`PATCH`, first admin, a second promotion) with `409`. The job then waits, up to
   `PROMOTION_DRAIN_TIMEOUT_MS`, for writes that started before the freeze.
3. **Copy** (`copying`). One `repeatable read`, read-only snapshot on `shared` and one transaction
   on the slot, both with `app.tenant_id` and `statement_timeout`
   (`PROMOTION_STATEMENT_TIMEOUT_MS`) set transaction-locally. Per table, in foreign-key order,
   batches of 1000 rows travel as JSON text built by Postgres (`json_agg`) and read by Postgres
   (`json_populate_recordset`), never parsed in JavaScript, so microseconds and numerics survive.
   All or nothing.
4. **Verify** (`verifying`). Row counts per table, in **fresh** transactions on both sides, not the
   copy's snapshot, so a write that slipped past the freeze shows up. The counts are stored on the
   promotion; any difference fails it and names the tables.
5. **Cut over.** One conditional catalog transaction: promotion `completed` and the school
   `dedicated` on the slot and `active`, only if the promotion is still `verifying`. The cache entry
   is dropped again.
6. **Clean up** (by `reconcile`). Once every unit of work that started before the cut-over has
   ended, the school's rows are deleted from `shared` in reverse foreign-key order in one
   transaction, and `source_cleaned_at` is set.
7. **On failure before the cut-over**, the job first runs the conditional `fail` transaction
   (promotion `failed` with an operator-safe text, school `active` on `shared`), drops the cache
   entry, and only then lets `reconcile` empty the slot and free it.

`reconcile()` runs after every job, at startup and every `PROMOTION_RECONCILE_INTERVAL_MS`. A sweep
(1) fails every live promotion that no job in this process owns ("The promotion was
interrupted."), (2) empties and then frees every slot whose school lives elsewhere and is not
migrating, (3) cleans the shared rows of completed promotions. Each item has its own error
handling, so one failure never stops the rest, and sweeps never overlap.

### The five rules

1. **The catalog decides, then data is deleted.** A promotion leaves the live states (`pending`,
   `copying`, `verifying`) through exactly one of two conditional catalog transactions, `cutOver`
   or `fail`. The loser changes nothing.
2. **Shared rows are deleted only** for a promotion the catalog shows `completed`, after work that
   may still be reading them has ended.
3. **Slot rows are deleted only** while the catalog shows the school living elsewhere and not
   migrating. A slot becomes `free` only after that delete succeeded.
4. **The school comes first.** On failure it is writable again before any clean-up is tried.
   Clean-up may fail for hours without affecting users.
5. **Everything half-done is found from the catalog**, and repeating any clean-up is harmless.

### How requests are kept out

- **The guarded unit of work**
  (`guarded-unit-of-work.ts`) is the
  only unit of work the application gets. It registers the work with
  `InFlightWork` synchronously, **then** asks
  the directory for the school's current record, refuses a write to a migrating school, and runs on
  the database that record names. The job commits `migrating`, drops the cache, then waits on
  `settled`: work registered before that is waited for, work registered after it sees the new
  status. The same holds at the cut-over for reads still on `shared`.
- **The write-freeze hook** (`write-freeze.ts`)
  answers every non-GET/HEAD school request of a migrating school with `503` before its body is
  validated. The guard above catches what passes the hook just before the status flips.
- **Reads and login run in read-only transactions**: the unit of work's first statement also sets
  `transaction_read_only` for them. A read path that starts writing fails in tests with `25006`
  instead of writing a row that the copy then misses.
- **Login is exempt from the freeze** (owner decision, 2026-12-03). Signing in writes nothing (no
  last-login stamp), and with a read-only transaction it cannot start to. Refusing it would lock
  users out for the whole window although they could still read; with it, a user who signs in
  during a promotion sees the school read-only, and their token keeps working after the cut-over
  because it names the tenant, not the database.

### Smaller decisions

| Decision | Why |
|---|---|
| Spec 10 step 7 reordered: mark `failed` and reactivate first, empty the slot after | Rules 1 and 4: the school is writable as soon as the catalog has decided, and a slot that cannot be emptied (it is down) does not keep the school read-only. Same end state. |
| `promotions.source_cleaned_at` (spec 8.1) | Until it is set, the school's rows also still sit in the shared database, which a dedicated contract forbids. The console shows it. |
| `GET /platform/tenants/{tenantId}/promotions`, newest first (spec 9) | An operator who reloads the page must still see the running promotion or why the last one failed. |
| `autovacuum_naptime=5s` on every Postgres container | A freshly filled slot has no planner statistics and the grade report times out without them (M3 follow-up). `app_runtime` may not `ANALYZE`; this gets statistics in seconds, equally on every instance (M7 fairness). |
| `ConnectionRegistry.close()` uses `sql.close({ timeout: 0 })` | Shutdown does not wait for a running copy, which can take a minute. `app.stop()` drains HTTP requests first, so only out-of-request work (the job, a sweep) is cut off, and the next start undoes it (F6). |
| The events adapter (`logging-promotion-events.ts`) logs `errorLogFields` without `cause`, and only the SQLSTATE of a Postgres error that Drizzle did not wrap | Drizzle's query errors carry the bound parameters (the copied rows) and Postgres messages can quote values. A log line keeps the step, the ids, the query text and the SQLSTATE, never a row value. A test plants an email, a name and a password hash and checks every log field and the stored error. |
| Failure texts are fixed sentences (`failureMessage`), never error text | Same reason: the `error` column is shown to operators. |
| The console polls every 1 s while the promotion runs, every 10 s while only the clean-up is pending, and doubles the wait on errors up to 30 s | Live progress without hammering an API that is failing. |
| The job runs in-process, not in a queue | One API instance (spec 17). The catalog, not memory, is the record, so a lost process loses nothing. |

## Alternatives considered

| Option | Why not |
|---|---|
| **Postgres logical replication, then cut-over** | Near-zero downtime: a publication on `shared` filtered to the school's rows (row filters, Postgres 15+), a subscription on the slot, a catch-up, then a write pause of seconds for the switch. It is the production path. It needs `REPLICATION` rights and publication management (owner-level work the `app_runtime` design rules out at runtime), per-tenant row filters on every table, monitoring of replication lag and slots, and clean-up of a replication slot that otherwise retains WAL on the shared server forever. Out of scope for M5 (spec 4.4). |
| `pg_dump` / `pg_restore` | Dumps whole tables; it cannot select one tenant's rows from a shared table. |
| Dual writes (write to both databases during the move) | Every repository would need to know about the move, which is tier branching (an anti-goal), and two databases cannot commit together. |
| Copy without a freeze, then copy the difference | Needs change tracking on every table (`updated_at` everywhere, and deletes leave no trace), which is a homemade, worse logical replication. |
| Freeze by taking the school offline (`503` for reads too) | Simpler, but reads are most of the traffic and are safe to serve from `shared` until the cut-over. |
| Waiting for in-flight work with `pg_stat_activity` or advisory locks | The database sees sessions, not a school's units of work: work that has looked up the school but not yet sent its first statement would be missed. Tracking units of work in the process sees all of them. |

## Failure model and its evidence

The unit tests run the job in `PromotionWorld`
(`promotion-world.ts`), an
in-memory catalog, shared database and slots that can fail any single port call: `before` (throws,
no effect), `after` (effect applied, then throws: a lost answer), `crash-before` / `crash-after` (the
process dies), `outage` (this and every later call fail until healed). A successful promotion makes
14 port calls, so the matrix has 70 cases. After every call the world checks the safety rule *the
database the catalog names for the school holds all its rows*, and after healing each case must end
either fully promoted and cleaned or back on `shared` with the slot free.

| # | What goes wrong | What happens | Proven by |
|---|---|---|---|
| F1 | A write started before the freeze is still running | The copy waits for it, so it is included | `promotion.test.ts` "F1: a PATCH already running is waited for, answers 200, and its change is in the slot"; `in-flight-work.test.ts` |
| F2 | That write does not end in `PROMOTION_DRAIN_TIMEOUT_MS` | `failed`, school writable, nothing was copied | "F2: that PATCH outlives the drain timeout"; unit "writes that do not end -> failed with the spec'd text, copy never called" |
| F3 | A write slips past the freeze anyway | Verify counts in a fresh snapshot, finds the difference, `failed`, the row is kept | "F3: a row inserted past the freeze ... names the table, the row is kept"; unit "row counts differ -> failed, names the tables" |
| F4 | The copy fails (constraint, timeout, slot down) | Target transaction rolls back, `failed`, slot emptied and freed, retry works | "F4: a conflicting row in the slot"; `tenant-data-mover.test.ts` "copy that fails half way leaves nothing in the slot", "a statement over the limit fails with 57014"; drill 2 |
| F5 | The slot is unreachable when it must be emptied | School writable; the slot stays `assigned` until a later sweep empties it | "F5: slot database unreachable -> writable again within 15 s, slot still assigned, retry -> 409 slot-release-pending; a healthy runtime's reconcile frees it"; unit "a slot that cannot be emptied stays assigned ..."; drill 2 |
| F6 | The API dies at any point | Next start: not cut over → `failed` and undone; cut over → clean-up finishes | fault matrix (`crash-before`, `crash-after` at every call); "F6: the API dies mid-copy"; drill 1 |
| F7 | The cut-over commits but its answer is lost | `fail` matches no row; the school stays dedicated and clean-up goes on | fault matrix (`after` on `cutOver`); `promotion-ledger.test.ts` "cutOver after fail throws ...; fail after cutOver returns false ...", "cutOver and fail at the same moment: exactly one wins" (20 rounds) |
| F8 | The catalog is down when the failure should be recorded | School stays read-only until the catalog answers (unavailable with `500` once the tenant cache expires; see the drills); the timer then undoes it | fault matrix (`outage` at every call); drill 3b |
| F9 | A read that began before the cut-over is still using `shared` | Shared rows are deleted only after it has ended | unit "work still running after cut-over -> shared rows stay; the next sweep deletes them"; `guarded-unit-of-work.test.ts` "work is registered before the directory is asked" |
| F10 | Deleting the shared rows fails | `completed` with `sourceCleanedAt: null`, shown to the operator, retried by the timer | "F10: shared rows locked during clean-up -> completed, sourceCleanedAt null, school works on the slot; reconcile finishes it" |
| F11 | Two promotions of one school at once | One `202`, one `409`; a partial unique index backs it up | "two simultaneous POSTs -> one 202, one 409"; ledger "ten concurrent claims for one school", "Postgres refuses ... a second live promotion for one school" |
| F12 | A table is added later and forgotten in the copy | A unit test and the leak suite fail | `tenant-tables.test.ts` "lists every table of the tenant schema exactly once"; leak suite "the tables of schema public are exactly TENANT_TABLES" |

Integration tests are in `apps/api/test/integration/`
(`promotion.test.ts`, `promotion-ledger.test.ts`, `tenant-data-mover.test.ts`); the unit tests are
next to the code (`promotion-service.test.ts`).
`e2e/tests/promotion.spec.ts` promotes `sman1` in a browser
while its admin keeps reading, sees the banner, keeps a refused form's input, and then sees the new
badge and identical data without signing in again.

### Crash drills on the dev stack (M5 Task 11, 2026-12-05)

Machine: AMD Ryzen 5 7520U (4 cores, 8 threads), 15.3 GB RAM, Windows 11 Home Single Language
(build 26300), Docker Desktop 4.87.0 (engine 29.7.2, WSL2), Docker VM with 8 CPUs and 7.4 GiB.
Every Postgres container is limited to 1 CPU and 512 MB, the API to 2 CPUs. Default settings.
`sma-bintang` was promoted after `bun run db:seed -- --reset`: 321,392 rows in 11 tables, 300,000
of them grades. A driver script probed every 200 ms as the school's admin with a harmless write
(`POST /campuses` with an empty body: `503` while frozen, `422` otherwise), a read
(`GET /students`) and the promotion resource. The service names of the brief match
`docker-compose.yml` (`api`, `dedicated-slot-2`, `catalog-db`). Each fault was injected about
2 s into `copying`. These are single runs (three for the no-fault case), not a benchmark.

| Drill | Expected | Observed |
|---|---|---|
| `docker compose kill api` while copying, then `docker compose start api` | `failed`, "The promotion was interrupted.", school writable, slot free | As expected. The API was down 6 s (the start reran the migrator). Its startup sweep failed the promotion with "The promotion was interrupted." 0.2 s after it listened, the next write probe got `422`, `slot-2` was `free` and empty, and the shared rows were unchanged (300,000 grades). |
| `docker compose kill dedicated-slot-2` while copying | `failed`, school writable at once, slot `assigned`; after starting the slot it is `free` within a minute | As expected. `failed` with "Copying the data failed. The API log has the details." and writes accepted within the probe after the kill; the log has `step: "copy"`, `PostgresError: Connection closed`, then `step: "release-slot"`, `Failed to connect`. The slot stayed `assigned` (checked twice over 5 s). After `docker compose start`, it was emptied and `free` 21.3 s later, at the next timer sweep (30 s interval). |
| `docker compose kill catalog-db` while copying (20 s outage), then start it | school read-only until the catalog is back, then one of the two end states | As expected, end state `completed`. During the outage reads answered `200` and writes `503` (the school's record was still in the 30 s tenant cache); `GET /platform/promotions/{id}` answered `500`. The copy needs no catalog and ran on; the cut-over committed after the catalog returned, shared rows were cleaned 2.7 s later. |
| Same, 90 s outage, longer than the copy | as above | End state `failed`, no write accepted at any point. The copy finished during the outage; recording `verifying` failed, recording the failure failed too, so the school stayed `migrating`. Writes got `503`, and from 39 s into the outage, when the cached record had expired, **reads and writes got `500`** because the tenant lookup itself needs the catalog. After the catalog came back, reads answered and writes got `503` again; the next timer sweep, 14.6 s later, failed the promotion ("The promotion was interrupted.") and the school was writable. The slot, which held the complete committed copy, was emptied and freed 4 s after that. Shared rows unchanged. |
| No fault, 3 runs (median, range) | length of the read-only window; time until the grade report answers on the slot; time to delete from shared | **Read-only window 42.96 s** (42.23 to 45.81, from `started_at` to `finished_at`; the write probe saw 42.84 s). **Grade report**: the first request, sent right after the cut-over, answered `200` on the slot in **1.84 s** (1.68 to 1.88). **Delete from shared**: `source_cleaned_at` 2.80 s after the cut-over (2.55 to 2.83), including the wait for work still on `shared`; far below `PROMOTION_STATEMENT_TIMEOUT_MS` (60 s), so the default stays. |

The 90 s catalog drill differs from the table's wording: the school was not "read-only" but
unavailable once its cached record expired. Diagnosed, not changed: a separate run with no
promotion (`sman1`, catalog down 54 s) shows every school's reads failing with `500` once
`TENANT_CACHE_TTL_MS` has passed, so this is how the tenant directory treats a catalog outage, not
a promotion defect. Serving a stale record instead would be unsafe: after a cut-over a stale
`shared` record would send writes to the old database. What the failure model needs did hold: no
write was accepted before the catalog recorded the failure. The `500` (rather than a `503`) is a
follow-up.

The read-only window is about 43 s for this school on this machine, and **why it is that long is
unexplained**. The planning probe that suggested about 10 s is not comparable: it copied one
synthetic narrow table (6 columns, 300,000 rows, batches of 1000) in 9.8 s, into a throwaway
Postgres 18.7 container started outside the Compose stack without its CPU limit, whereas the drill
copied 321,392 rows across 11 real tables between CPU-limited Compose containers on named volumes.
What the drill data does narrow down: in all three no-fault runs the 200 ms probe saw `copying` at
its first look after the `202` and never saw `verifying`, so waiting for running writes, verifying
and the cut-over each fit between two probes; the window is almost entirely the copy. (In drill 3a
the probe did catch `verifying`, 66 ms before `finished_at`.) Where the copy's time goes is a
follow-up in the plan.

### Mutation checks (M5 Task 11)

Each change was applied alone, the relevant suites run, and the change reverted:

| Mutation | Result |
|---|---|
| (a) `deleteFromShared` before `cutOver` in the job | `bun test apps/api/src/modules/platform`: 56 pass, 1 fail, 1 error. `promotion-service.test.ts` aborted while loading: the fault-free reference promotion it runs before declaring its cases threw "the promotion without faults did not finish cleanly" (that check requires the cut-over applied, the source cleaned and no safety-rule violation; which of the three failed was not recorded). None of that file's tests ran, the 70-case matrix included; the 56 passes are the platform module's other files. |
| (b) the guard looks the school up before registering the work | Unit: 319 pass, 1 fail, `work is registered before the directory is asked`. Not caught by the integration suite (910 pass), so that unit test is the only guard. |
| (c) `fail` unconditional (no live-state condition) in the Drizzle ledger | Unit suite passes (the adapter is tested against Postgres only). Integration: 908 pass, 2 fail, `cutOver after fail throws ...; fail after cutOver returns false and it stays dedicated` and `cutOver and fail at the same moment: exactly one wins`. |
| (d) a slot released before it is emptied | Unit: 137 pass, 3 fail: `a slot that cannot be emptied stays assigned ...`, `start while the slot of a failed attempt is not yet released -> SlotReleasePendingError`, `events.stepFailed that throws once ...`. Integration: 909 pass, 1 fail, F5. The 70-case matrix passes: its invariant does not check rule 3 (a follow-up). |

With the tree unmodified: 1052 unit, 430 component, 910 integration and 11 E2E tests pass.

## Consequences

- **Users can read throughout**; writes are refused for the copy's duration (about 43 s for the
  largest seeded school) with a clear `503` and `Retry-After`, and the web app keeps the user's
  input and shows a banner until the school is writable again.
- **No single failure loses data or leaves the school stuck**, and recovery has one code path:
  a crash, a dead slot and a dead catalog all end in `reconcile`.
- **The catalog is the only record.** Operators see the state, the row counts, a failure reason
  written for them, and whether the shared copy has been removed. Details are in the API log,
  redacted.

**Accepted limits:**

- **One API instance.** The running-work registry and the tenant cache are in-process. A second
  instance would serve writes from a stale cache entry and its work would not be waited for.
  Multi-instance needs shared invalidation (pub/sub) and a distributed drain.
- **A connection that hangs without an error** (a network partition) blocks the job until the API
  restarts. F5 is tested with a refused connection; a hanging one is not tested. The next start
  undoes the promotion.
- **Promotion needs the school `active`**, and a migrating school cannot be suspended (`409`).
- **`SKIP LOCKED` can answer `no-free-slot`** to a claim that races another one, although a slot
  would have been free a moment later (inherited from onboarding, ADR 0004).
- **The read-only window lasts as long as the copy**: about 43 s for the largest seeded school
  (321,392 rows) on the development machine, for reasons not yet explained (above). Only that one
  school was measured.
- **A catalog outage longer than `TENANT_CACHE_TTL_MS` makes every school unavailable** (`500`),
  not only the one being promoted (drill above).
- **A failure the job could not record** (catalog down) is recorded later by a sweep with the
  generic "The promotion was interrupted.", not the failed step's text.
- **Shutdown does not wait for a running copy**; the next start undoes the promotion.
- **No demotion and no tenant deletion** (non-goals): a promoted or dedicated school keeps its slot.
