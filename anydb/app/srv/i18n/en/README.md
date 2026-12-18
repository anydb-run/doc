# anydbd

`anydbd` is the service daemon for anydb: it binds PostgreSQL listeners on `N` worker cores, with a dedicated Infra core handling catalog CDC, GC, and billing, while also exposing a Prometheus management endpoint.

It targets scenarios where multi-organization PostgreSQL-compatible services must run on a single host or inside a container. Each worker core binds its own `SO_REUSEPORT` listener; there is no central scheduler, and each session belongs to a single core.

Real cluster startup goes through `server::run_topology`: `anydb::run_topology` establishes an `N + 1` bound topology (Infra core + worker cores), each worker core binds its own listener, and the first worker core also hosts the admin side.

When multiple engine features are enabled simultaneously, a worker core binds default ports for the remaining engines (MariaDB `3306`, Oracle `1521`, Valkey `6379`) in addition to the PostgreSQL listener, per the `EngineModuleSpi` descriptors. All protocols share the same `hio` event loop. Protocol handling for non-PostgreSQL engines is wired in by their respective service crates later; the current assembly is responsible for listening, worker core count, and graceful shutdown.

The `pg` feature enables both the Wire service and the management endpoint; when only `mariadb`, `oracle`, or `valkey` is enabled, `serve` binds only the corresponding engine's default port and the management endpoint is unavailable. Each single feature can be compiled independently without pulling in unrelated protocol stacks.

## Organization management and compute groups

A dedicated deployment can set `ANYDB_VALKEY_PLANE=sys` to expose the organization directory, or `usage` to expose organization-scoped usage queries. The two are deployed separately and use independent keyspaces and credentials. `ANYDB_VALKEY_PASSWORD` must be provided at startup. When no purpose is set, regular listeners do not provide these commands. `SELECT` cannot switch purposes. See [Admin API](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) for details.

Organization disabled status is stored in the system keyspace. When the PostgreSQL directory is separate from the system directory, worker nodes additionally subscribe to organization metadata and resume subscriptions according to their respective progress. Valkey reuses the system change stream. After disabling is committed, each node closes old connections only after receiving notification. Separately deployed admin accounts and usage read accounts need to have their permissions revoked separately.

The prototype uses a new organization and database record format. When switching versions, use an empty keyspace and reinitialize compute groups and account permissions. The service does not automatically migrate old data.

Set both `ANYDB_POLICY_SOCKET` and `ANYDB_POLICY_PASSWORD` to let PostgreSQL and Valkey worker cores read the admin database through a local socket. First use `anydb_admin::AdminExt::set_policy_password` to provision a read-only service account. An error is reported if either variable is missing or empty. When neither is set, the local default group is used, with a per-request CPU time limit of 1 second.

Each worker core caches time limits by organization and bound user. Unbound users use read-only group 1. The platform configures the `group` hash with numeric group numbers; organization accounts are read-only. The first read merges concurrent requests, and cache hits need not wait for the admin database. Active users trigger a background refresh after the cache has been full for 2.5 seconds, and must obtain new values after 5 seconds. Idle users do not trigger polling.

A group read includes a queue wait of up to 2 seconds; this wait is not charged to business CPU. When no valid policy exists, execution is refused and PostgreSQL rolls back any open transaction. In-flight requests retain their original budget. Configuring a group does not alter database permissions or historical usage.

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
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Whichever of `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` are enabled, only those are compiled in; disabled extensions and their dependencies are excluded from the binary.

## Build and Run

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Start PD and TiKV first. Specify the PD address via `--pd-endpoint-li` or the configuration file. The service resolves the keyspace through PD and connects to TiKV; `--auto-create-keyspace` must be enabled when creating a keyspace for the first time.

Stop the process with `SIGTERM` or `SIGINT`: the service stops accepting new connections, idle connections receive `FATAL 57P01` and close; active sessions wait at most `--shutdown-grace-ms` before being rolled back via abort tokens and reclaimed on timeout.

The `anydb_conn{state="active"|"idle"}` metric on `/metrics` is taken from each `ServerStat`, reflecting current session and parked connection counts rather than statement execution counts.

### Debug Builds

Within the workspace, development and test builds of `anydb_srv` enable level-1 optimization while preserving debug assertions and exception unwinding. This keeps the stack-unwind table for full-protocol builds small and avoids exceeding the offset range of macOS's compact unwind format.

Build the server with `cargo build -p anydb_srv --all-features --bin anydbd`, then run `size -m target/debug/anydbd` to inspect the size of `__eh_frame`.

## CLI

- `--config <PATH>`: Load a `.nt` configuration file.
- `--keyspace <NAME>`: API v2 keyspace name, defaults to `anydb`.
- `--keyspace-id <24-BIT>`: Explicit keyspace identifier.
- `--auto-create-keyspace <true|false>`: Create the keyspace via PD API v2 when missing, enabled by default; an explicit `false` overrides the default.
- `--worker-core-cnt <N>`: Number of SQL worker cores; plus 1 Infra core.
- `--pin-cpu-li <0,2,4>`: Explicit CPU affinity list.
- `--default-org-timeout <MS>`: creation-time template for `CREATE ORG`; the default `0` means no limit.
- `--tls-mode <disabled|allow|require>`: Transport security mode; an explicit `disabled` is not overridden to `allow` by a certificate pair.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Server certificate and private key.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Plaintext and dedicated TLS listen addresses; both take effect simultaneously.
- `--admin-listen <ADDR>`: Management endpoint address, defaults to `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port embedded in the local socket filename.
- `--uds-dir <DIR>`: Local socket directory; when set, additionally listens on `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Grace period for shutdown, defaults to `30000`.
- `--grpc-compression <none|gzip>` and `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC compression.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID cache.
- `--pd-endpoint-li <A,B>`: Comma-separated PD addresses.

Priority is fixed as: command line > `.nt` file > built-in defaults.

## Configuration file

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Both `autoid.max_entries` and `autoid.max_entry` are available and equivalent.

`default_org_timeout` only affects the creation-time template for `CREATE ORG` when no explicit quota is specified; it is not a runtime hard limit.

## Batch usage writes

`usage.flush_interval_ms` controls the interval for background usage writes to TiKV, defaulting to 60 seconds. Queries check the CPU time limit in real time by compute group. The two configurations are independent.

The business database aggregates thread CPU nanoseconds by stable user ID, with unrecognized users listed separately. Storage is calculated from each process's local net change, checking once per minute whether the increase or decrease reaches 128 MB, and the remainder is submitted at the top of the UTC hour. The dedicated databases for the organization directory and usage queries are not connected to the billing queue. Diagnostic statistics displayed by role on the admin side are no longer written to the billing database.

The same collector merges increments from all organizations and starts timing after receiving the first one. Continuous queries do not delay submission. When idle, no database usage is written; each node of each engine only updates submission progress on the hour. Submission is attempted early when pending entries reach half capacity, on explicit flush, or during normal shutdown. A flush is chunked by target keyspace, and after a failure it retries reusing the batch number.

A single-event-loop PostgreSQL service collects increments with each heartbeat every 10 seconds and checks whether they are due. Under the default configuration, an increment that has just missed a heartbeat may wait about 70 seconds before writing begins. Multi-core services wake the collector when increments arrive.

During multi-core PostgreSQL shutdown, it waits for worker cores to finish and receive remaining increments. Valkey waits for the write side to register before the business listener, and on normal shutdown waits at most 1 second to drain the queue. On timeout, it still attempts to submit the received data and retains the missing-report status. Abnormal process exit may lose unsubmitted increments. Shortening the interval can reduce the risk window during normal operation, but it also increases the number of writes.

## Publishing per-database usage

A trusted backend calls `server::ledger::publish_database`, passing the usage store of the business keyspace, the billing database connection, the database-opening receipt verified by the directory, and `end_hour`. Each database is processed in chronological order by one publishing task. Regular queries do not connect to the billing database.

- `end_hour` is the cutoff hour not included in the statistics. Accumulation is by UTC calendar month; 00:00 on the first day of the following month is used to close the previous month.
- Node progress is automatically read from the TiKV snapshot of the business engine. Registering, active, and missing-report nodes all participate in the check. Publishing is rejected when the requested cutoff time exceeds the slowest node's confirmation time. Use `TiKvUsageStore::source_progress` to troubleshoot. Background automatic scheduling and missing-report repair are still pending integration.
- Default users retain a zero value even when idle. Unattributed usage is listed separately as user ID zero. Whole-database summaries and details come from the same read and cannot be billed twice. On publication failure, retry the same batch first.

Run `./app/admin/test.sh --ledger` from the repository root. Requires the Docker test image, `valkey-server`, and `valkey-cli`. Use `VALKEY_SERVER` to specify the program path. The script starts temporary TiKV and Valkey, verifies two-node replay, cross-month capacity, missing-report rejection, and read-only queries, then cleans up on exit. Setting `ANYDB_TEST_PD` reuses an external test cluster and retains its test data.

## Verifying Valkey background reclamation

Run `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` to check whether backlog tasks can be cleared after restart, whether processing can continue immediately after reaching the per-round limit, and whether scanning stops when idle. Small-range data is deleted key by key, while large-range data can be reclaimed in merged batches. The test checks the pending-reclamation queue; the number of processed tasks or storage usage cannot be inferred from the number of whole-range deletions.

## Management endpoints

- `GET /healthz`: Readiness check, returns `ok`.
- `GET /livez`: Liveness check, returns `ok`.
- `GET /metrics`: Prometheus text format, including connection count, TSO latency, TiKV `slow_score`, CDC latency, billing flushes, paging/bucket fallbacks, lock resolution, Region retries, and replication latency. Connection and request counts come from real-time counters on worker threads and change immediately after the query.

Each management endpoint connection is handled in an independent task. Read request headers have timeouts, and concurrency is capped. Slow clients will not block `/metrics`, `/healthz`, or `/livez`.

## Network and kernel

The listener enables `SO_REUSEPORT` and `TCP_DEFER_ACCEPT`, and sets keep-alive and best-effort `TCP_USER_TIMEOUT` for connections. It relies solely on automatic tuning of the sysctls `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, does not clamp `SO_RCVBUF`, and avoids disabling automatic receive-window tuning.
