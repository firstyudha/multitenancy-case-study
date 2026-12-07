# Choosing an isolation model

A short guide for deciding how to separate tenants in a multi-tenant system. The
[school SaaS case study](../README.md#5-the-case-study-a-school-saas) applies it.

## Start with customers, not technology

Isolation is a business decision before it is a database decision. Group your customers by what
they need, then ask four questions about each group.

| Question | Points to shared tables | Points to a database per tenant |
|---|---|---|
| **1. How strict is the isolation requirement?** | Logical separation is acceptable | A contract, regulator or security review requires physical separation |
| **2. What can this customer pay?** | Low price, thin margins | The price covers a server and its operation |
| **3. Can one customer slow down the others?** | Light, even usage | Heavy reports, batch jobs, seasonal peaks |
| **4. How many customers like this?** | Hundreds or thousands | A few |

**Schema per tenant** sits in between: stronger logical separation than shared tables, but the same
server, so it does not help with questions 1 (physical) or 3 (noisy neighbors), and its migrations
grow with every tenant.

## If the groups answer differently, use tiers

When small customers point one way and large customers the other, forcing one model on everyone
costs you either way: too expensive for the small ones, or not isolated enough for the large ones.
A tiered design gives each group the cheapest model that meets its needs. It needs three things:

1. **A catalog** that records each tenant's tier and where its data lives.
2. **One code path for every tier.** Business code must not branch on the tier; only the layer that
   picks a database connection knows.
3. **A way to move a tenant between tiers** (promotion), because customers grow and contracts
   change. Keeping the schema identical on every tier makes the move a plain copy.

## Warning signs

- **"We filter by `tenant_id` in the code."** One forgotten `WHERE` is a data leak. Make the database
  enforce it (for example PostgreSQL row-level security), and keep the code filter as an extra layer.
- **"Dedicated" is a second database on the same server.** It still shares CPU, memory and disk, so
  it does not stop a noisy neighbor. Dedicated should mean a separate instance.
- **The tenant is set per session on pooled connections.** The next request on that connection can
  inherit the previous tenant. Set it per transaction instead.
- **The application connects as the table owner or a superuser.** Both can bypass row-level
  security unless it is forced, and superusers bypass it always.
- **Isolation is tested only through the API.** The application's own filters can hide a missing
  database policy. Test with a query that has no filter at all, and plant another tenant's rows
  where they would be seen.
- **No plan for growth.** If a tenant cannot change tiers without downtime and manual work, the
  first big customer becomes an emergency project.

## When not to use multi-tenancy

- A few large customers with strict contracts and large budgets: separate deployments may be simpler.
- Heavy per-customer customization of code or schema.
- Data that must live in different regions or clouds per customer.
- No way to test isolation properly.
