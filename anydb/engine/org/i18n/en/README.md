# AnyDB Organization Directory

Organizations are shared across engines. The system directory maps trusted sources and binding numbers within those sources to organization IDs. Different sources can use the same binding number. Business systems retain their own members, projects, and payment relationships.

## Organization Status

`TiKvOrgStore::set_org_suspended` updates only the organization's primary record. Login, connection admission, user binding, and database opening reuse `OrgMeta::check_engine`, which first checks organization availability, then verifies engine permissions. Resuming an organization preserves individually disabled engines and logins. Retrying organization creation does not reset its status.

Suspending an organization writes a single record; repeated settings are not written. After the worker core receives a suspension event, it disconnects old connections based on the organization ID and the timestamp of first admission. When dormant connections are woken, they reuse that timestamp. Suspension and resumption are handled separately even when included in the same batch of notifications. A delayed suspension notification should not disconnect connections that have been reauthenticated after resumption. Ordinary queries do not need to recheck the organization directory for this.

When a management command returns, the organization status has already been committed. Cross-node disconnections still depend on notification delivery. Policies and usage-reading accounts in standalone deployments must be revoked separately.

## Creating Databases

`TiKvOrgStore::create_db` deduplicates by source, organization, namespace, and ticket number. Display names are unique per organization, space, and engine. Engines install resources idempotently through `DbEngine`, and the system directory finally publishes the dedicated user and login. After a disconnection, the same parameters and verification string are reused. Replaying does not reset passwords or restore revoked permissions.

Physical database names and default login names use the format `db_<db_id>`. Valkey's logical database number affects only the key range of the current database; switching logical databases does not change the organization, database ID, or billed user. Ordinary business queries do not resolve resources by display name.

## Binding Two Logins to the Same User

The management program first authenticates to confirm that both logins belong to the current organization. The example below associates a Valkey login with an existing PostgreSQL login before the connection is opened. See `examples/bind_user.rs` for a complete example.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- When `None` is passed, an unbound login receives a new user ID. When a source login is passed, the source must already be bound. Both logins must be permitted to log in. A duplicate binding returns the original ID, while binding to a different user fails.
- Pass the organization ID and `owner.get()` to the management database. Role IDs are valid only within an engine; the same name or ID does not prove they belong to the same user. When an old login is unbound, only the default group is used.
- `TiKvOrgStore::bind_user` returns a user ID and an optional commit timestamp. If writes are performed, the login cache must be invalidated. Operations through `EngineCtx::bind_user` on the PostgreSQL host notify registered login caches. Logged-in sessions must reauthenticate to obtain the new identity.
- User IDs are stored in TiKV alongside login records. At this stage, binding requires calling the Rust interface. Policies and usage data can be accessed via `hivk` or `valkey-cli`.
