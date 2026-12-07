# ADR 0004: Dedicated slots instead of dynamic provisioning

- **Status:** Accepted, 2026-12-05
- **Deciders:** project owner, builder
- **Design spec (private):** sections 4.3, 5.2, 8.1 and 10

> Published from the private implementation repository. File names in this record refer to that repository; [the code is available on request](../../README.md#about-the-code).

## Context

A dedicated tenant gets its own Postgres instance ([ADR 0001](0001-hybrid-tenant-isolation.md)),
never another database on the shared server. That instance has to exist before the tenant can
use it: when a dedicated school is onboarded, and when a standard school is promoted (M5,
[ADR 0005](0005-promotion-by-app-level-copy-with-write-freeze.md)).

The project runs on one developer machine: Windows, Docker Desktop with the WSL2 backend, the
repository on the Windows filesystem. A cloud provider's API, an operator or infrastructure as
code are not available there, and the API must keep running as the unprivileged `app_runtime`
role with no control over the host.

## Decision

**Postgres instances for dedicated tenants are created ahead of time, as "slots", and the
catalog hands them out.**

- `docker-compose.yml` declares two slots, `dedicated-slot-1` and
  `dedicated-slot-2`, with the same image, init script, `cpus: 1.0` and `mem_limit: 512m` as
  `shared-db` (a fair noisy-neighbor comparison, M7). The migrator applies the same tenant
  migrations and RLS guard to each ([ADR 0003](0003-identical-schema-across-tiers.md)).
- The catalog table `dedicated_slots` holds each slot's `id`, `status` (`free` | `assigned`) and
  `tenant_id`. It holds **no credentials**: the API maps a slot id to a host through
  `DEDICATED_SLOT_HOSTS` (`slot-1=dedicated-slot-1,slot-2=dedicated-slot-2`) and connects with
  the runtime credentials it already has. A tenant's `db_target` is `shared` or a slot id.
- A slot is claimed inside the catalog transaction that needs it, with
  `select ... for update skip locked` on the first free slot
  (`tenant-placement.ts`): onboarding a
  dedicated school (`placeTenant`) and starting a promotion (`claimSlotFor`) share that query. No
  free slot is `409` `no-free-slot`.
- A slot becomes `free` again only after its rows have been deleted, and only while the catalog
  shows its school living elsewhere and not migrating (rule 3 of ADR 0005). Nothing else frees a
  slot: there is no tenant deletion and no demotion (non-goals).

## Alternatives considered

| Option | Why not |
|---|---|
| The API creates Postgres containers on demand through the Docker socket | It looks impressive, but mounting the socket gives the API root-equivalent power over the host, which contradicts the unprivileged `app_runtime` design. It is also fragile on Docker Desktop for Windows (named pipe vs. socket, WSL2 networking), and the new container would still need its init script, migrations and RLS guard before first use, all from inside a request. |
| Another database on the shared server per dedicated tenant | Forbidden by the anti-goals: it shares CPU, memory and disk, which is what a dedicated tier is sold against. |
| Infrastructure as code, or a Postgres operator (CloudNativePG, Crunchy) | What production would use, see Consequences. Out of scope for a single-machine portfolio project without Kubernetes (a non-goal). |

## Consequences

- **Simple, portable, safe.** Nothing at runtime needs privileges beyond `app_runtime`, and every
  slot is migrated and guarded by the same migrator run as `shared-db` before the API starts.
- **Capacity is fixed.** With two slots, a third dedicated tenant gets `409` `no-free-slot`. The
  seed uses `slot-1` for `yayasan-nusantara` and leaves `slot-2` free for the promotion demo.
  Adding a slot means a new Compose service, a volume and one more entry in
  `DEDICATED_SLOT_HOSTS` (the E2E stack adds `slot-3-e2e` this way).
- **Idle slots cost memory.** Each free slot is a running Postgres container (up to 512 MB).
- **`SKIP LOCKED` can refuse a request that could have waited.** Two claims at the same instant
  never wait for each other; when one slot is free, the loser sees no unlocked free slot and gets
  `no-free-slot` even if the winner then rolls back. This is inherited from onboarding and
  accepted: the operator retries.
- **A dedicated school keeps its slot for good**, because tenant deletion is a non-goal. A
  dedicated school created in the console therefore takes `slot-2` from the promotion demo; the
  README explains how to start over.
- **Production path.** Slots would be provisioned by infrastructure as code (Terraform with a
  managed Postgres service) or a Kubernetes Postgres operator, with credentials per instance from
  a secret store, and the catalog would keep storing only identifiers. The claim-and-release logic
  in the catalog would stay the same; only where a slot's connection settings come from changes.
