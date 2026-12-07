# Multi-tenancy, by case study

**Which isolation model for which customer?** Most writing about multi-tenancy asks which model is
best. This repository asks a more useful question, then answers it with a working system: a
school-management SaaS, built, tested and measured.

It shows **how** the multi-tenancy is designed, **why** that design fits the case, and the
**evidence that it works**. The source code is in a private repository ([about the code](#about-the-code)).

![A school being moved from the shared database to a database of its own, in five steps](docs/screenshots/promotion/promotion.gif)

*One real promotion of the large demo school, `sma-bintang`, from the shared tier to the dedicated
tier. Key states only, not real time.*

## In short

- **Two tiers in one system.** Small schools share one PostgreSQL database, kept apart by row-level
  security (RLS). Foundations that require physically separate data get a PostgreSQL server of their
  own. The application code is the same for both.
- **Schools can move between tiers.** A school with 321,392 rows was promoted from the shared database
  to its own in about 43 seconds of read-only time (median of three runs), with no code change.
- **Isolation is tested on both tiers.** A seven-case leak suite runs against the shared database and
  a dedicated one. Isolation was then broken on purpose in four ways, and every break was caught
  ([results](docs/results/leak-suite.md)).
- **The noisy-neighbor problem is measured, not assumed.** A busy school pushed a quiet school's p95
  latency from 10 ms to 55 ms. Rate limiting brought it down to 20 ms; moving the busy school to its
  own database brought it to 14 ms ([results](#proof-2-the-noisy-neighbor-test)).

## Contents

1. [What multi-tenancy is](#1-what-multi-tenancy-is)
2. [Why not one deployment per customer?](#2-why-not-one-deployment-per-customer)
3. [The three isolation models](#3-the-three-isolation-models)
4. [How to choose](#4-how-to-choose)
5. [The case study: a school SaaS](#5-the-case-study-a-school-saas)
6. [Applying the questions: a hybrid](#6-applying-the-questions-a-hybrid)
7. [Architecture](#7-architecture)
8. [Moving a school between tiers](#8-moving-a-school-between-tiers)
9. [Proof 1: the cross-tenant leak suite](#proof-1-the-cross-tenant-leak-suite)
10. [Proof 2: the noisy-neighbor test](#proof-2-the-noisy-neighbor-test)
11. [Limits, and when not to use multi-tenancy](#11-limits-and-when-not-to-use-multi-tenancy)
12. [Decisions (ADRs)](#12-decisions)

## 1. What multi-tenancy is

A multi-tenant system serves many customers (tenants) from one running system: one codebase, one
deployment, one upgrade. Think of an apartment building. Everyone shares the building, the plumbing
and the electricity, but each apartment has a locked door. The design question is how thick the
walls between apartments must be, and who pays for thicker ones.

## 2. Why not one deployment per customer?

The alternative to multi-tenancy is a separate copy of the whole system for every customer.

| | One deployment per customer | Multi-tenancy |
|---|---|---|
| Isolation | Complete | Chosen per customer: from shared tables to a server of their own |
| Cost per customer | A full stack each | Low for most customers; higher only for those who need more |
| Upgrades | Once per customer | Once for everyone |
| Works well for | A handful of large customers | Many customers with different needs |

For 5 schools, separate deployments are manageable. For 500, every release and every server is
multiplied by 500. Multi-tenancy keeps one system and makes isolation a setting.

## 3. The three isolation models

| Model | How tenants are separated | Isolation | Noisy neighbors | Cost per tenant | Operations |
|---|---|---|---|---|---|
| **Shared tables** | One database; every row has a `tenant_id`; the database enforces it (here: RLS) | Logical | Share everything | Lowest | Simplest: one schema, one migration |
| **Schema per tenant** | One database server, one schema per tenant | Logical, stronger | Still share the server's CPU, memory and disk | Low | Migrations multiply with tenants |
| **Database per tenant** | A database server (instance) per tenant | Physical | Contained | Highest | Most servers to run and upgrade |

None of them is "best". Each one buys isolation with money and operational work.

## 4. How to choose

Ask four questions about each **kind of customer**, not about the product as a whole:

1. **How strict is the isolation requirement?** Is logical separation enough, or does a contract
   require physical separation?
2. **What can this customer pay?** A dedicated server has to be covered by the price.
3. **Can one customer slow down the others?** Look for heavy reports, batch jobs or big seasonal
   peaks.
4. **How many customers like this will there be?** Ten is a different problem from ten thousand.

If every customer gives the same answers, one model is enough. If the answers differ, the honest
design has more than one tier. The full guide, with the warning signs and common mistakes, is in
[Choosing an isolation model](docs/choosing-an-isolation-model.md).

## 5. The case study: a school SaaS

Each tenant is a school organization: an independent school, or a foundation (*yayasan*) that runs
several campuses. The product covers campuses, terms, classes, teachers, students, enrollments and
grades, and has a heavy grade-summary report.

Three business requirements pull in different directions:

1. **Small schools are price-sensitive.** There are many of them, and they accept shared
   infrastructure.
2. **Foundations require physical separation** of their students' data (data about minors) by
   contract.
3. **One busy school must not slow down the others**, for example when it runs end-of-term reports.

The compliance requirement is simulated for the case study. This repository makes no claim of real
regulatory compliance.

## 6. Applying the questions: a hybrid

| Question | Small school | Foundation |
|---|---|---|
| Isolation requirement | Logical is enough | Physical, by contract |
| What it can pay | Little | Enough for its own server |
| Can it slow others down? | Usually not, but a large school can | It runs several campuses' reports |
| How many? | Many | Few |
| **Model** | **Shared tables with RLS** (Standard tier) | **Its own database server** (Dedicated tier) |

So the answer is a hybrid: each kind of customer gets the cheapest model that meets its
requirements. A school can also be **promoted** from Standard to Dedicated when it grows or signs a
stricter contract. The trade-off is more moving parts, and those parts are what the rest of this
repository designs and tests ([ADR 0001](docs/adr/0001-hybrid-tenant-isolation.md)).

One rule matters most: **"Dedicated" means a separate database server**, never a second database
inside the shared server. A second database there would still share the server's CPU, memory and
disk, and would not stop a noisy neighbor.

## 7. Architecture

```mermaid
flowchart LR
  subgraph Browser
    A[admin.localhost<br/>Platform console]
    S[&lt;school&gt;.localhost<br/>School app]
  end
  A & S --> W[web<br/>Vue SPA]
  W --> API[api<br/>Elysia on Bun]
  API --> CAT[(catalog-db<br/>tenants, slots,<br/>promotions)]
  API --> SH[(shared-db<br/>Standard schools<br/>RLS enforced)]
  API --> D1[(dedicated-slot-1<br/>one school, RLS on)]
  API --> D2[(dedicated-slot-2<br/>one school, RLS on)]
```

Every database in the diagram is its own PostgreSQL container, with the same CPU and memory limits
(1 CPU, 512 MiB), so comparisons between tiers are fair.

### How a request finds its school

```mermaid
sequenceDiagram
  participant B as Browser (sman1.localhost)
  participant API as API
  participant C as Catalog (cached)
  participant DB as School's database
  B->>API: GET /api/v1/students
  API->>C: Which school is sman1, and where does it live?
  C-->>API: tenant id, tier, database (shared or a slot)
  API->>API: Token belongs to this school? Within its rate limit?
  API->>DB: BEGIN, then set_config('app.tenant_id', id, true)
  API->>DB: SELECT ... (RLS keeps only this school's rows)
  API->>DB: COMMIT (the tenant setting disappears)
  API-->>B: 200 with this school's students only
```

- **The database enforces isolation, not the application.** Every tenant table has `FORCE ROW LEVEL
  SECURITY`, and the API connects as a role that cannot bypass it. If application code forgets a
  filter, the database still returns only the current school's rows
  ([ADR 0002](docs/adr/0002-rls-enforcing-layer-transaction-local-context.md)).
- **The tenant setting lives for one transaction only**, so a pooled connection never carries one
  school's identity into the next request.
- **Tokens are bound to a school.** A token from school A used at school B's address gets `403`.
- **No business code knows the tier.** Only one small part of the code maps a school to a database.
  The same schema and the same RLS policies run on every database
  ([ADR 0003](docs/adr/0003-identical-schema-across-tiers.md)), and the module boundaries are
  checked automatically in CI ([ADR 0007](docs/adr/0007-hexagonal-modules-enforced-dependency-rule.md)).

### The two tiers side by side

| | Standard | Dedicated |
|---|---|---|
| Database | One shared PostgreSQL server | A PostgreSQL server of its own (a pre-provisioned [slot](docs/adr/0004-dedicated-slots-instead-of-dynamic-provisioning.md)) |
| What keeps schools apart | Forced RLS, composite foreign keys, school-bound tokens | Physical separation, with the same RLS and keys on top |
| A busy neighbor | Can slow the others; rate limiting softens it | Cannot use this school's database CPU |
| Cost | Lowest | One server per school |
| How a school gets there | Onboarding | Onboarding, or promotion |

## 8. Moving a school between tiers

An operator can promote a Standard school to a free dedicated slot while the school's staff keep
reading ([ADR 0005](docs/adr/0005-promotion-by-app-level-copy-with-write-freeze.md)).

```mermaid
flowchart LR
  P[Claim a free slot] --> F[Freeze writes<br/>reads keep working]
  F --> C[Copy the school's rows<br/>to the slot]
  C --> V[Verify row counts<br/>per table]
  V --> X[Cut over<br/>in the catalog]
  X --> D[Delete the rows<br/>from the shared database]
  C -. failure .-> R[Undo: school stays on<br/>the shared database]
  V -. failure .-> R
```

- During the copy, the school's writes get `503` with `Retry-After`. Sign-in and every read still work.
- **Shared data is deleted only after the cut-over has committed.** Any failure before that leaves the
  school on the shared database, writable again at once.
- If the API dies mid-copy, the next start finds the unfinished promotion in the catalog and undoes it.
  Crash drills (killing the API, the slot and the catalog mid-copy) are recorded in ADR 0005.
- Promoting `sma-bintang` (321,392 rows) kept it read-only for about 43 seconds on the development
  laptop (median of three runs). Almost all of that is the copy.

| Before | During the copy | Read-only banner | Done | After |
|---|---|---|---|---|
| ![Before](docs/screenshots/promotion/01-before.png) | ![Copying](docs/screenshots/promotion/02-copying.png) | ![Read-only](docs/screenshots/promotion/03-read-only.png) | ![Done](docs/screenshots/promotion/04-done.png) | ![Dedicated](docs/screenshots/promotion/05-dedicated.png) |

## Proof 1: the cross-tenant leak suite

A claim like "one school can never see another school's data" is worth only as much as the tests
that would fail if it stopped being true. The leak suite runs every case twice: once with the school
on the shared database, once on a dedicated slot. The other school's rows are planted **in the same
physical database**, so routing cannot be what hides them.

| Case | What is tried | Required result |
|---|---|---|
| 1 | Query and insert with no tenant set | No rows; insert refused |
| 2 | Read another school's row | Invisible; `404` over HTTP |
| 3 | Write a row with another school's `tenant_id` | Refused by the policy's `WITH CHECK` |
| 4 | Reference another school's row | Refused by a composite foreign key |
| 5 | Use school A's token at school B | `403` |
| 6 | Query through a repository **with no tenant filter at all** | Still only this school's rows: RLS is what enforces |
| 7 | Reuse a pooled connection after a request | No tenant setting left on it |

**The tests were checked the other way round.** Isolation was broken on purpose in four ways, and
every break was caught. One of them got past the migration safety check and was caught only by the
tests. Details, and what the tests do **not** catch, are in
[the leak-suite results](docs/results/leak-suite.md).

## Proof 2: the noisy-neighbor test

Does one busy school slow down another school on the shared database, and do the two fixes help?

- **The quiet school** (`smp-harapan`) sends 10 requests per second to cheap pages.
- **The busy school** (`sma-bintang`) asks for 35 heavy grade reports per minute, about 80 % of one
  database CPU.

| Scenario | Quiet school p95 (ms) | Shared database CPU |
|---|---|---|
| 1. Baseline: quiet school alone | 10 (9.7–12) | 10 % |
| 2. Noisy neighbor: both on the shared database | **55** (27–59) | 70 % |
| 3. Fix 1: per-school rate limiting | 20 (18–36) | 37 % |
| 4. Fix 2: busy school promoted to its own database | 14 (12–15) | 8 % |

*Median of 3 rounds, with the lowest and highest round in brackets. In scenario 3 the busy school was
refused (`429`) for 51.9 % of its reports. In scenario 4 its own database ran at 91 % CPU.*

![Quiet school latency per scenario: median and p95, with the range of the rounds](docs/results/noisy-neighbor.svg)

**What the numbers show, honestly:**

- **The slowdown is real, and it is in the tail.** The quiet school's median barely moved (5.8 ms
  alone, 6.6 ms beside the busy school). Every one of its requests succeeded in every scenario.
- **Its size varies a lot between rounds.** Across two full runs (6 rounds), the scenario 2 p95
  ranged from 11 to 59 ms. In one round it did not rise at all. Read the ranges, not one multiplier.
- **Rate limiting is the cheap fix, and it helps partly.** It is a setting, not a new server.
- **The dedicated tier is the expensive fix, and it brings the quiet school back near baseline.**
  The busy school's load stays on its own server.

Both full runs are published, including the weaker first one. Method, machine, every round and the
raw data are in the [full report](docs/results/noisy-neighbor.md) (run 1:
[report](docs/results/runs/2026-12-07T10-40-05Z/noisy-neighbor.md)). All numbers come from one laptop
(AMD Ryzen 5 7520U, 15.3 GiB RAM, Docker Desktop) and describe that machine, not production capacity.

## 11. Limits, and when not to use multi-tenancy

**What this case study does not show.** It is a local demo with one API instance: no TLS, no
deployment, no backups. The load test covers one laptop and one kind of noise. Promotion freezes
writes for the length of the copy, and there is no demotion. A production version would need a
shared rate limiter for several API instances, logical replication for zero-downtime promotion,
per-tenant metrics, and infrastructure-as-code instead of pre-provisioned slots. Each ADR lists its
own limits.

**When multi-tenancy is the wrong choice:**

- You have a **few large customers**, each with strict contracts and a big budget. Separate
  deployments may be simpler and easier to sell.
- Customers need **deep customization** of code or schema. Multi-tenancy pays off when everyone runs
  the same product.
- Customers require their data **in different regions or clouds**. That pushes towards separate
  deployments, or at least separate tiers per region.
- You **cannot test isolation** properly. A shared database without tests like the leak suite is a
  data breach waiting to happen.

## 12. Decisions

Every decision is recorded with its context, the alternatives, and the consequences:

- [0001: Hybrid tenant isolation](docs/adr/0001-hybrid-tenant-isolation.md)
- [0002: RLS as the enforcing layer, with a transaction-local tenant context](docs/adr/0002-rls-enforcing-layer-transaction-local-context.md)
- [0003: Identical schema across tiers](docs/adr/0003-identical-schema-across-tiers.md)
- [0004: Dedicated slots instead of dynamic provisioning](docs/adr/0004-dedicated-slots-instead-of-dynamic-provisioning.md)
- [0005: Promotion by app-level copy with a write freeze](docs/adr/0005-promotion-by-app-level-copy-with-write-freeze.md)
- [0006: Per-tenant rate limiting, in memory](docs/adr/0006-per-tenant-rate-limiting.md)
- [0007: Module-first hexagonal structure with an enforced dependency rule](docs/adr/0007-hexagonal-modules-enforced-dependency-rule.md)
- [0008: Testing strategy and the cross-tenant leak suite](docs/adr/0008-testing-strategy-and-cross-tenant-leak-suite.md)
- [0009: Platform onboarding and the school's first admin](docs/adr/0009-platform-onboarding-and-first-admin.md)

## About the code

The implementation lives in a private repository. If you would like to read it, comment on the
LinkedIn post or send me a direct message, and I will give you read access.

**Stack:** Bun, Elysia, Drizzle ORM, PostgreSQL 18, Vue 3 (Composition API) with PrimeVue, Docker
Compose. **Tests:** unit and integration (`bun test`), UI components (Vitest), end to end
(Playwright), load (k6), all but load running in CI on every pull request.

Built by Yudha Pratama.
