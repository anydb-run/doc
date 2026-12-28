# AnyDB Organization Directory and Control Plane

Organizations are shared across engines. The system directory maps trusted sources and binding numbers within those sources to organization IDs. Different sources can use the same binding number. Business systems retain their own members, projects, and payment relationships.

## Organization Status

`OrgAdminSpi::org_set_suspended` (implemented by `KvAdminPlane`) and `TenantPlane::set_suspended` update the organization's suspension marker and epoch on its primary record. Login, connection admission, and authorization reuse `TenantPlane` and the `TenantGate` chain, checking organization availability first and then verifying `EngineMask` engine permissions. Resuming an organization preserves individually disabled engines and logins. Retrying organization creation does not reset its status.

Suspending an organization writes a single record; repeated settings are not written. After the worker core receives a CDC notification, it disconnects stale connections based on the organization ID and connection lease state. Suspension and resumption are handled separately even when included in the same batch of notifications. A delayed suspension notification should not disconnect connections that have been reauthenticated after resumption. Ordinary queries do not need to recheck the organization directory for this.

When a management command returns, the organization status has already been committed. Cross-node disconnections still depend on notification delivery. Policies and usage-reading accounts in standalone deployments must be revoked separately.

## Creating Databases

`OrgAdminSpi::db_create` deduplicates by source, organization, namespace, and request ID. Display names are unique per organization, space, and engine. Engines install resources idempotently through `DbEngine`, and the system directory finally publishes the dedicated non-login owner role and credentials. After a disconnection, replaying the same parameters and `DbRequest` idempotently returns the same `DbReceipt` without resetting passwords or restoring revoked permissions. See `tenant/engine/admin/examples/provision.rs` for a complete example:

```sh
cargo run --manifest-path tenant/Cargo.toml -p anydb_admin_core --example provision
```

Physical database names and default login names use the format `db_<db_id>`. Ordinary business queries do not resolve resources by display name.

## Binding Logins to the Same User

The management program first authenticates to confirm that the target logins belong to the current organization, then calls `UserAdminSpi::user_bind` with `UserBindReq` to bind a login role to the target user ID:

```rust
admin
  .user_bind(UserBindReq {
    identity: &identity,
    org_id: Some(org_id),
    user_id,
    engine: EngineId::PG,
    role_id,
    budget,
  })
  .await?;
```

- Repeating an identical binding idempotently returns the existing commit record; rebinding a role to a different user is rejected.
- Role IDs are valid only within an engine; the same name or ID does not prove they belong to the same user.
- `UserAdminSpi::user_bind` returns a `MutationCommit` (carrying the commit timestamp and change flag). When writes occur, `KvAdminPlane::with_auth_change` notifies the host to invalidate or refresh its local authentication cache. Logged-in sessions must reauthenticate to obtain the new identity.
- User IDs are stored in the distributed KV store alongside login records and can be inspected via `UserAdminSpi::user_view` and `OrgAdminSpi::db_user_page`.
