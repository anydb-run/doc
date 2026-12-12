# anydb_pg_server

anydb's PostgreSQL 19 session state machine: authentication and login, SQL and replication protocol dispatch, five timeout categories, and parking of idle connections.

## What problem does this solve?

`pg/net` handles only byte I/O and TLS handshakes, while the engine exposes only SQL and replication interfaces. Between them lies a protocol state machine that this crate supplies: it parses `StartupMessage` into a login request, routes it through the tenant to complete SCRAM-SHA-256 authentication, and then dispatches subsequent packets to `SqlSessionSpi` or `ReplHandlerSpi` based on syntax.

A session always stays on the `hio` core that accepted the connection. At runtime there are no cross-core locks, atomic counters, or shared session state; idle connections retain neither tasks nor timers.

## Architecture

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> tenant, database, and role metadata
      |
      +-- SqlSessionSpi      simple queries, extended queries, execution, and rollback
      +-- ReplHandlerSpi     replication=database commands and CopyBoth streams
```

`Server<S, R, A>` is generic over three SPIs: `S` executes SQL, `R` handles replication, and `A` parses login metadata and validates connection quotas. `SessionOpenSpi` additionally creates instances of `S` and `R` after authentication succeeds.

`Server::stat()` returns the `ServerStat` for this core, where `active()` is the number of registered sessions and `idle()` is the number of parked connections. Both are `Cell` counters that the management side on the same reactor can read directly.

## Graceful shutdown

After `stop` is triggered, the acceptor task exits. `Server::run` proceeds as follows:

1. It takes each connection from the idle table, sends `FATAL 57P01` (`terminating connection due to administrator command`), then closes and releases the slot;
2. It waits up to `ServerCfg::shutdown_grace` (default 30 seconds) for active sessions to complete;
3. On timeout, it calls `CancelRegistry::abort_all` on still-registered sessions to cause their executors to roll back;
4. Sessions waiting between frames also listen for abort tokens, so shutdown or cancellation can wake them to perform a rollback first. Sessions that remain blocked are then canceled by the task handle, ensuring that shutdown does not wait indefinitely.

## Usage

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Construct once per core; CancelCfg is optional and used for cross-core CancelRequest.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // The caller configures and binds the listener using net; see examples and integration tests.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` converts `Disabled` into "no certificate, `SSLRequest` replies with `N`," and postpones rejection for `Require` until the startup packet stage, allowing the server to return `28000` to the client rather than disconnecting immediately.

## Startup and login

`StartupMessage` supports `user`, `database`, `options`, `tenant`, and `replication=database`.

The major version must be 3; if the minor version exceeds 3.2, it falls back to 3.2 and first sends `NegotiateProtocolVersion`. Unknown startup parameters beginning with `_pq_.` are also reported through this message, allowing clients to determine which protocol extensions were not accepted.

Tenant sources are resolved in priority order:

1. `<tenant>.domain` from TLS SNI;
2. `options -c tenant=...` or `-c anydb.tenant=...`;
3. A composite role name `<role>@<tenant>`;
4. The default tenant configured for single-tenant or embedded deployments.

`EngineAuthSpi` returns the tenant-isolated role, database, and timeout limits by `(tenant_id, name)`. It then validates `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` and returns `53300` if the limit is exceeded.

Authentication always uses SCRAM-SHA-256, with the verifier taken from the role's `TenantRole.credential`. If the role's `rolvaliduntil` (`TenantRole.valid_until_us`) has expired, the connection is also rejected with `28P01`; clients cannot distinguish this from an incorrect password. On success, the server sends, in PG 19 order, `server_version=19.0`, `server_version_num=190000`, the encoding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings`, and `is_superuser`, followed by `BackendKeyData` and the first `ReadyForQuery`.

`SessionIdentity` is written once during authentication and shared between active and parked sessions as an `Rc<SessionIdentity>`. The database name it contains is a bare name, matching `pg_database.datname` in the catalog.

## Query protocol

Simple queries are split on top-level semicolons using the `anydb_parser` tokenizer, so semicolons inside quoted strings, dollar-quoted literals, comments, or escaped strings are not mistakenly split. An error in a single statement stops all subsequent statements.

Extended queries support `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush`, and `Sync`. On error, packets are ignored until `Sync` is received; when `Execute` reaches `max_row`, it returns `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` returns `25001` outside a transaction block and, inside a transaction, delegates to the executor to associate a cluster-wide snapshot.

## Replication dispatching

`replication=database` connections are not fully handed off to the replication layer. Each simple query fragment is first checked to see whether it is a replication command: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION`, and similar commands are routed to `ReplHandlerSpi`, while the rest remain SQL. The same connection can sequentially execute `BEGIN`, `COPY ... TO STDOUT`, and `START_REPLICATION` to accommodate `CreateSubscription` and tablesync in PG 19.

The stream returned by `START_REPLICATION` is encoded as `CopyBothResponse`, `CopyData`, `CopyDone`, and `CommandComplete` messages, while simultaneously reading `StandbyStatusUpdate` messages sent by the subscriber.

## Timeout

All five GUCs are computed by `EffectiveTimeout::resolve(session, tenant, database, role)`, with each layer taking the minimum non-zero value. `0` merely indicates that the layer has no setting; it cannot disable the upper-layer limit. There is no global runtime hard ceiling.

| GUC | SQLSTATE | Level |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; timed only during actual lock waits, takes precedence when expiring simultaneously with a statement |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Timeouts, cancellations, and disconnections all trigger `AbortToken` first, then invoke `abort_and_rollback()` to release pessimistic locks and uncommitted transactions.

Limits for tenant, database, and role are written into the immutable `SessionIdentity` at login; after each `SET`, values are re-resolved against these limits. An authenticated connection must log in again to detect post-hoc downward adjustments to metadata limits.

The session also exposes `anydb.on_conflict_defer_autoid` (default `on`), answered directly by `SET`, `SHOW`, and `RESET`.

## Idle Connections

A session dehydrates when it is in `ReadyForQuery('I')` and both read and write buffers are empty:

- The socket, together with a compact `PgIdleSession`, is parked in `anydb_net::IdleConnPool`. This structure is capped at 112 bytes; authentication info is shared via `Rc<SessionIdentity>` without duplicating identity.
- Parked connections do not retain executor tasks, timers, or active cancellation registrations; only the abort source and a fixed-length key are kept in `IdleCancel`.
- `GucDelta` and `PrepTable` are held on demand via `Box`; during deep sleep they are serialized into `DehydratedOverlay` and decoded back on restore.
- Once per second a coarse scan enforces `idle_session_timeout`; on a match the connection is reclaimed and `FATAL 57P05` is sent.
- When the connection becomes readable again it is retrieved from the idle set, the executor is reopened, GUCs and named prepared statements are restored, and message processing resumes. Both the retrieval and close paths reuse the listener's `StreamCfg` rather than falling back to defaults.

Local sockets have no parking path, so `ServerCfg.idle_park` is automatically disabled for them and the session stays active.

## Cancellation

Active connections store a fixed-length MAC of the key in `CancelRegistry`. Protocol 3.0 uses a 4-byte key; protocol 3.2 uses a derived 16-byte key. All verification is constant-time.

Idle connections do not retain a `CancelRegistry` entry; they keep only a parked item containing the abort source and a fixed-length key. When a `CancelRequest` arrives, the key is re-derived and compared using `pid`, `conn_epoch`, and protocol version. The cancellation is dispatched via `CancelHub` to the core the connection is pinned to, waking the waiting statement. Parked connections receive `57014` on the next scan and are closed.

## Transport Security

- `Disabled`: no certificate; `SSLRequest` is answered with `N`, plaintext is accepted.
- `Allow`: the same listener accepts both plaintext and TLS, supporting PG 17's direct-TLS `0x16` start byte and kernel TLS offloading.
- `Require`: a plaintext startup is rejected with `28000`; a tenant's `require_tls` also returns `28000`.

SNI is passed in by the transport integration layer at `serve_conn` time. The current `pg/net` listener does not expose SNI; production entry points route via the default tenant or `options`/composite role names; tests pass SNI directly to override priority.

## Tests

Integration tests use real loopback TCP and TLS connections and implement mock executors for three SPIs:

- startup, parameter bursts, `user@tenant`, `options`, SNI, SCRAM, and `28P01`;
- multi-statement stop-on-error, full `ErrorResponse` fields, extended-query `'E'` state with `Sync` recovery, `PortalSuspended`;
- interleaving SQL and replication commands on the same `replication=database` connection;
- all five timeouts, tenant limits and zero-value bypass, FATAL close;
- both active and parked paths for `CancelRequest`, wrong key, protocols 3.0 and 3.2;
- parking and reclaim in `IdleTcpSet`, GUC and prepared-statement restoration, deep-sleep page serialization;
- TLS upgrade, direct TLS, and `Disabled` answering `N`.

Run:

```text
cargo nextest run -p anydb_pg_server
```
