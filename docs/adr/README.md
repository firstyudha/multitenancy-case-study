# Architecture decision records

Each record states the context, the decision, the alternatives that were rejected and why, and the
consequences, including what the decision costs.

| ADR | Decision |
|---|---|
| [0001](0001-hybrid-tenant-isolation.md) | Hybrid tenant isolation: a shared database with RLS, plus dedicated instances |
| [0002](0002-rls-enforcing-layer-transaction-local-context.md) | RLS is the enforcing layer, with a transaction-local tenant context |
| [0003](0003-identical-schema-across-tiers.md) | Identical schema across tiers |
| [0004](0004-dedicated-slots-instead-of-dynamic-provisioning.md) | Dedicated slots instead of dynamic provisioning |
| [0005](0005-promotion-by-app-level-copy-with-write-freeze.md) | Promotion by app-level copy with a write freeze |
| [0006](0006-per-tenant-rate-limiting.md) | Per-tenant rate limiting, in memory |
| [0007](0007-hexagonal-modules-enforced-dependency-rule.md) | Module-first hexagonal structure with an enforced dependency rule |
| [0008](0008-testing-strategy-and-cross-tenant-leak-suite.md) | Testing strategy and the cross-tenant leak suite |
| [0009](0009-platform-onboarding-and-first-admin.md) | Platform onboarding and the school's first admin |

These records were written in the private implementation repository and are published here
as written. The only changes: a note at the top of each record, and links into the source code and
the private design spec turned into plain text.
