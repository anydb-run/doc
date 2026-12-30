# anydbd

`anydbd` is the service daemon for anydb: it binds PostgreSQL listeners on `N` worker cores, with a dedicated Infra core handling catalog CDC, GC, and billing, while also exposing a Prometheus management endpoint.

It targets scenarios where multi-organization PostgreSQL-compatible services must run on a single host or inside a container. Each worker core binds its own `SO_REUSEPORT` listener; there is no central scheduler, and each session belongs to a single core.

A real cluster startup goes through `server::run_topology`: it establishes an `N + 1` bind topology (Infra core + worker cores), where each worker core binds its own listener and the first worker core also hosts the management endpoint.

When multiple engine roles are enabled simultaneously, a worker core binds default ports for the remaining engines in addition to the PostgreSQL listener, per the compiled `EngineModuleDesc` descriptors from `anydb::module_li()`. All protocols share the same `hio` event loop.

The `role-sql` feature enables both the Wire service and the management endpoint; `role-kv`, `role-obj`, `role-s3`, `role-consensus`, `role-worker`, `role-cron`, and `role-compact` assemble the symmetric storage, `HybridCache`, `quepaxa` witness consensus, S3 gateway, and background worker planes on the same per-core runtime.

## Resource Groups

`AnyDbConfig` carries six resource group names: `resource_group_external`, `resource_group_oltp_high`, `resource_group_olap_batch`, `resource_group_throttled`, `resource_group_internal`, and `resource_group_internal_bg`. `ResourceGroupPolicy` validates them before any listener serves a connection: an empty name, the reserved `default` name, or two layers sharing one name is rejected as a configuration error.

The policy is built only from server configuration and exposes no setter, so a client protocol parameter cannot override the group of a request. `group_for(TrafficClass)` maps each traffic class to its configured group name.

## Custom Plugins

`ServerApp` loads all built-in extensions enabled by the current feature by default and can layer custom extensions on top. Stateless plugins are auto-installed at startup via `with_auto_plugin`, while `with_plugin` only registers the extension and waits for `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Custom extension example")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugins that hold intra-core state such as `Rc` or `Cell` use `with_plugin_factory` or `with_auto_plugin_factory`; the factory closure is passed across cores, plugin instances themselves do not require `Send`, and are rebuilt per worker core:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

See the full example in `examples/custom_plugin.rs`.

Unwanted built-in extensions can be trimmed in `Cargo.toml` while retaining required engine features:

```toml
anydb_srv = { default-features = false, features = ["role-sql", "role-kv", "role-obj", "pg_trgm", "hstore"] }
```

Whichever of `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` are enabled, only those are compiled in; disabled extensions and their dependencies are excluded from the binary.

## Build and Run

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --conf-dir /etc/anydb --data-dir /var/lib/anydb --worker-core-cnt 2
```

A single node runs hyperconverged (`sql` + `kv` + `obj`) directly on `data_dir` (or `node.nt` + `obj.nt` + `pg.nt` inside `--conf-dir`), with no external coordinator required. Multi-node clusters connect over QUIC `peer_listen` (`N` for KV RPC, `N+1` for Obj RPC, `N+2` for `quepaxa` consensus) using `consensus.witness_li` and `consensus.seed_li` in `node.nt`.

Stop the process with `SIGTERM` or `SIGINT`: the service stops accepting new connections, idle connections receive `FATAL 57P01` and close; active sessions wait at most `--shutdown-grace-ms` before being rolled back via abort tokens and reclaimed on timeout.

The `anydb_conn{state="active"|"idle"}` metric on `/metrics` is taken from each `ServerStat`, reflecting current session and parked connection counts rather than statement execution counts.

### Debug Builds

Within the workspace, development and test builds of `anydb_srv` enable level-1 optimization while preserving debug assertions and exception unwinding. This keeps the stack-unwind table for full-protocol builds small and avoids exceeding the offset range of macOS's compact unwind format.

Build the server with `cargo build -p anydb_srv --all-features --bin anydbd`, then run `size -m target/debug/anydbd` to inspect the size of `__eh_frame`.

## CLI

- `--conf-dir <PATH>` (alias `--config-dir`): Directory containing `node.nt` and optional role `.nt` configs (defaults to `ANYDB_CONF_DIR` or `/etc/anydb`).
- `--keyspace-prefix <NAME>`: Logical keyspace prefix shared by every engine, defaults to `anydb`.
- `--data-dir <PATH>`: Local storage directory path for `DiskObjStore`, KV WAL/SST, and `quepaxa` consensus logs.
- `--node-id <N>`: Globally unique node identifier.
- `--worker-core-cnt <N>`: Number of SQL/KV worker cores; plus 1 Infra core.
- `--pin-cpu-li <0,2,4>`: Explicit CPU affinity list.
- `--roles <LIST>`: Comma-separated active node roles (`sql`, `kv`, `obj`, `s3`, `consensus`, `worker`, `cron`, `compact`, `dns`, `mail`).
- `--peer-listen <ADDR>`: Internal QUIC peer RPC listener base address (KV on `N`, Obj on `N+1`, consensus on `N+2`).
- `--peer-endpoint-li <A,B>`: Comma-separated cluster peer node endpoints.
- `--kv-peer-li <A,B>` / `--obj-peer-li <A,B>`: Comma-separated remote KV or Object RPC peer endpoints.
- `--default-org-timeout <MS>`: Creation-time template for `CREATE ORG`; default `0` means no limit.
- `--tls-mode <disabled|allow|require>`: Transport security mode; an explicit `disabled` is not overridden to `allow` by a certificate pair.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Server certificate and private key.
- `--pg-enabled <true|false>`, `--pg-plain-listen <ADDR>`, `--pg-tls-listen <ADDR>`: PostgreSQL listener controls (matching `--valkey-*`, `--mariadb-*`, `--oracle-*` flags exist per engine).
- `--s3-enabled <true|false>`, `--s3-listen <ADDR>`, `--dns-enabled <true|false>`, `--mail-enabled <true|false>`: Gateway and auxiliary service toggles.
- `--admin-listen <ADDR>`: Management endpoint address, defaults to `127.0.0.1:9100`.
- `--uds-dir <DIR>`: Local socket directory; when set, additionally listens on `.s.PGSQL.<port>` using the configured PostgreSQL port.
- `--admin-uds <PATH>` / `--node-key <PATH>`: Local `0600` admin UDS socket path (`init` / `recover-root`) and node private key for HMAC verification.
- `--shutdown-grace-ms <MS>`: Grace period for shutdown, defaults to `30000`.
- `--autoid-max-entry`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID cache tuning.

Priority is fixed as: command line > `.nt` file > built-in defaults.

## Configuration file

Configuration is loaded from `--conf-dir` (`node.nt` is required; `pg.nt`, `obj.nt`, `valkey.nt`, `s3.nt`, `compact.nt`, `worker.nt`, `cron.nt`, `dns.nt`, `mail.nt` are optional):

```nt
# node.nt
node_id: 1
keyspace_prefix: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9100
peer_listen: 127.0.0.1:19200
tls_mode: disabled
consensus:
  seed_li:
    - 127.0.0.1:19200
    - 127.0.0.1:29200
    - 127.0.0.1:39200
  witness_li:
    - 1@127.0.0.1:19202
    - 2@127.0.0.1:29202
    - 3@127.0.0.1:39202
  shard_count: 16
autoid:
  max_entry: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

```nt
# pg.nt
enabled: true
plain_listen: 0.0.0.0:5432
default_org_timeout: 0
```

```nt
# obj.nt
enabled: true
```

`default_org_timeout` only affects the creation-time template for `CREATE ORG` when no explicit quota is specified; it is not a runtime hard limit.

## Management endpoints

- `GET /healthz`: Readiness check; returns `200 ok` once initialized and serving, or `503 uninitialized` / `503 draining`.
- `GET /livez`: Liveness check, returns `200 ok`.
- `GET /metrics`: Prometheus text format, including `anydb_up`, `anydb_node_info`, `anydb_core_cnt`, `anydb_conn`, `anydb_billing_flush_total`, `anydb_billing_request_total`, and `anydb_uptime_seconds`. Connection and request counts come from real-time counters on worker threads and change immediately after the query.

Each management endpoint connection is handled in an independent task. Read request headers have timeouts, and concurrency is capped. Slow clients will not block `/metrics`, `/healthz`, or `/livez`.

All `/api/v1/` management routes authenticate with a root or tenant `adb1` API token supplied as `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`. A successful `anydb init` or `anydb recover-root` returns a one-time root-tenant token. Tokens can also be issued, listed, and revoked through `auth.create_token`, `auth.list_tokens`, `auth.revoke_token`, or `GET`/`POST`/`DELETE /api/v1/token`. The effective capability is the intersection of the principal grant and the token scope, and both the engine scope and capability scope must satisfy the route requirement; issuance applies monotonic attenuation against the caller engine scope, resource binding, and capability bits. `/api/v1/point-stats/reset`, `/api/v1/witness/*`, and `/api/v1/obj/pool/*` require a root-tenant cluster administrator, while ordinary tenant administrators only manage tokens of their own tenant. Static admin tokens and deploy tokens are no longer accepted.

## Network and kernel

The listener enables `SO_REUSEPORT` and `TCP_DEFER_ACCEPT`, and sets keep-alive and best-effort `TCP_USER_TIMEOUT` for connections. It relies solely on automatic tuning of the sysctls `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, does not clamp `SO_RCVBUF`, and avoids disabling automatic receive-window tuning.
