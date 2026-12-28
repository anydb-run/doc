# anydb_valkey_server

Stateless multi-core AnyDB Valkey(Redis) server that handles request scheduling, distributed `WATCH`/`MULTI`/`EXEC` transactions, sparse unbounded logical databases (`u64`), multi-organization ACL, and a Pub/Sub cluster event bus.

## Named Databases and Logical Databases

Named databases are provisioned via the system database's `ANYDB.DB.CREATE`. The business port accepts `AUTH username@orgname password`. The server validates the binding of organization, user, role, and database at login; subsequent commands reuse the session identity.

The default user starts at logical database 0; `SELECT n` switches within the current named database. Keys, scripts, subscriptions, and flush operations are all isolated per named database. Switching logical databases preserves the original metering window. Switching to a different named database requires re-authentication; upon success, prior subscriptions and watched keys are cleared. Queuing a login switch inside a transaction is prohibited.

Default users cannot manage organization accounts, modify service configuration, or establish replication links. Named databases currently accept only the dedicated user generated at creation time.

## Login Cache and Connection Quota

When distributed KV is used to store organization data, the first login loads identity and permissions by role. On a cache hit, repeated logins skip rescanning organization data. Each node caches identity independently, while the organization connection limit is shared across all nodes.

Idle connections receiving a `PING` also check for organization and user permission changes. When an organization is deactivated, a password is rotated, or a permission-change notification is interrupted, stale credentials cannot resume the connection directly. Other permission changes trigger a reload; only connections whose permissions still match are allowed to resume.

## Extended Data Commands

In `src/cmd_table/id.rs`, entries in the `commands!` macro are sorted by command name; each line declares the protocol name, internal ID, and execution module. The compiler checks name ordering and duplicates. New commands also require updates to `route.rs` routing, permission classification, and execution logic.

Run `./test.sh -p anydb_valkey_server --test command --test access` from the repository root to verify commands and permissions. When transactions, batch operations, or cross-node behavior are involved, also run the full test suite for the package.

## Command Time Limits and Ownership

The billing group is derived from the database user bound at login. When restoring access-control records, the user ID is retained only if the engine, role number, and name all match. Before execution, a stable user ID, login role, and billing database number are established; the pipeline meters each command individually. `AUTH` or `SELECT` does not alter the ownership of the preceding command. Slow logs retain request duration; CPU usage captures only thread consumption during task execution.

Thread CPU time is reported in nanoseconds. When a session spans an hour boundary, usage for the previous hour is flushed first. If queue congestion occurs during identity switch, database switch, parking, or connection close, pending billing data retains its original ownership and waits for the local queue to accept it. Once a stale node's write eligibility expires and the collector is shut down, business connections reject subsequent commands. Dedicated organization directories and usage-query services are not connected to the billing queue.

After enabling group time limits or usage statistics, consecutive `GET` commands and `PING` on idle connections are processed through the per-command execution path. `EXEC` replay and script sub-calls share the outer budget. Once an over-limit condition is detected, subsequent operations are stopped; already-committed writes are retained.

## Stream Deletion Metering

`XDEL` first locates segments by page, then batch-reads entries. Logical capacity deducts only successfully deleted fields and values; duplicate IDs, missing entries, and commit failures do not cause double-deduction. After a full segment is cleared, reclamation time is recorded separately. Batch deletion tests create real segments via `XADD` and verify counts separately for business transactions and reclamation writes.

## Connection-Level and Script-Level Protocol Policies

- Client ports serve in RESP2 by default, with dynamic switching via `HELLO 2` / `HELLO 3` and synchronized adaptation of the subscription-mode command whitelist, blocking replies, and push frame format.
- Server-side Lua and Function dispatch paths (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) launch the host bridge with RESP2 by default on each invocation; when a script calls `redis.setresp(3)` / `server.setresp(3)`, the host protocol version switches accordingly. Wire-protocol responses are ultimately written per the connection's own negotiated version, fully supporting RESP2 connections executing RESP3 functions and RESP3 connections executing RESP2 functions.
