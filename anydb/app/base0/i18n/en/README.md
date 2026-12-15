# Connect AnyDB Usage to base0

`anydb_base0` imports cumulative readings from AnyDB read-only billing databases into a base0 site in the background. Platforms and software vendors can deploy the same code and bill at their own rate cards. The engine and regular queries do not depend on the adapter.

## Trusted Inputs

- `Route` comes from server-side site routing. Organization IDs within a site are scoped to that site and must not be used to construct upstream account identifiers.
- `Reader` uses a read-only upstream organization account. `origin` is a stable identifier assigned by the trusted provisioning directory to the upstream instance and upstream organization. Different upstream organizations must be assigned distinct identifiers even if they share a server. Password rotation preserves the original identifier.
- `Manifest` is a verified billing-period manifest. It includes the site, upstream organization, local organization and month, databases, and detail requirements. After the backend verifies the provisioning receipt, it calls `project().bind` to determine ownership. Clients have no authority to specify sources, accounts, or manifests.
- A single sync covers all databases of the next direct payer for that site, currently restricted to the same source. Each database can only be attributed to one payer. `Detail::User` is exclusively for this organization to reconcile its user-level details within the database. Cross-customer shared databases require user mapping and partition reconciliation to be implemented first; you must not import the entire database once per customer.

## Invocation

The backend runs `AnyDbSource { origin, reader: &reader }.sync(&route, &manifest).await` per billing period. Each database is point-queried by engine and non-reusable DB ID. When a user is specified, the adapter builds the query via `Scope::query` and reads line items in batches through `Reader::usage_li`. User ID 0 denotes unassigned.

An unregistered database, pending sync, timestamp mismatch, or line-item total discrepancy will each block a successful aggregation. Failures can be replayed with the same manifest. Unsynced readings must not be treated as zero.

Vendors can pass `Some(customer_id)` as the last argument to `project().bind`, or use `None` to retain in-house costs. The upstream aggregates charges by project and identifier. The downstream uses `site_db::bill::downstream::Base0Source` to read verified per-database actual consumption and sets pricing independently. The manifest specifies upstream and local source identifiers respectively; the downstream does not require AnyDB read-only credentials.

Regular users, after authentication, use `site.bill_view(uid)` and cannot obtain site-wide database credentials. For external finance systems, provision a dedicated closed-period summary database per organization.

## Verification

The adapter is an independent workspace. During development, set up the `any/anydb` and `db/base0` repositories under the same directory. Navigate to `any/anydb/app/base0`, set `VALKEY_SERVER` to the path of a Valkey binary that supports per-database authorization, and run `./test.sh`. The script uses a temporary socket to verify site isolation, independent pricing, deauthorization, and external read-only accounts. See `tests/import.rs` for examples.
