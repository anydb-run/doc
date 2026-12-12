# anydbd

`anydbd` is the service daemon for anydb: it binds PostgreSQL listeners on `N` worker cores, with a dedicated Infra core handling catalog CDC, GC, and billing, while also exposing a Prometheus management endpoint.

It targets scenarios where multi-tenant PostgreSQL-compatible services need to run on a single host or inside a container. Each worker core binds its own `SO_REUSEPORT` listener with no central scheduler; each session belongs to exactly one core.

A real cluster startup goes through `server::run_topology`: `anydb::run_topology` establishes an `N + 1` bind topology (Infra core + worker cores), where each worker core binds its own listener and the first worker core also hosts the management endpoint. The `--mock` configuration still uses single-threaded `serve`, driven directly by deterministic tests.

When multiple engine features are enabled simultaneously, a worker core binds default ports for the remaining engines (MariaDB `3306`, Oracle `1521`, Valkey `6379`) in addition to the PostgreSQL listener, per the `EngineModuleSpi` descriptors. All protocols share the same `hio` event loop. Protocol handling for non-PostgreSQL engines is wired in by their respective service crates later; the current assembly is responsible for listening, worker core count, and graceful shutdown.

The `pg` feature enables both the Wire service and the management endpoint; when only `mariadb`, `oracle`, or `valkey` is enabled, `serve` binds only the corresponding engine's default port and the management endpoint is unavailable. Each single feature can be compiled independently without pulling in unrelated protocol stacks.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` uses an in-process deterministic cluster, suitable for development and integration testing. Without this flag, it reads `--pd-endpoint-li`, resolves the keyspace via PD, discovers stores, and establishes a real TiKV client.

Stop the process with `SIGTERM` or `SIGINT`: the service stops accepting new connections, idle connections receive `FATAL 57P01` and close; active sessions wait at most `--shutdown-grace-ms` before being rolled back via abort tokens and reclaimed on timeout.

The `anydb_conn{state="active"|"idle"}` metric on `/metrics` is taken from each `ServerStat`, reflecting current session and parked connection counts rather than statement execution counts.

## CLI

- `--config <PATH>`: Load a `.nt` configuration file.
- `--keyspace <NAME>`: API v2 keyspace name, defaults to `anydb`.
- `--keyspace-id <24-BIT>`: Explicit keyspace identifier.
- `--auto-create-keyspace <true|false>`: Create the keyspace via PD API v2 when missing, enabled by default; an explicit `false` overrides the default.
- `--worker-core-cnt <N>`: Number of SQL worker cores; plus 1 Infra core.
- `--pin-cpu-li <0,2,4>`: Explicit CPU affinity list.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` creation-period template; default `0` means unlimited.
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
- `--mock`: Use an in-process deterministic cluster.

Priority is fixed as: command line > `.nt` file > built-in defaults.

## Configuration file

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Both `autoid.max_entries` and `autoid.max_entry` are available and equivalent.

`default_tenant_timeout` only affects the creation-time template when `CREATE TENANT` does not explicitly specify a limit; it is not a hard runtime upper bound.

## Management endpoints

- `GET /healthz`: Readiness check, returns `ok`.
- `GET /livez`: Liveness check, returns `ok`.
- `GET /metrics`: Prometheus text format, including connection count, TSO latency, TiKV `slow_score`, CDC latency, billing flushes, paging/bucket fallbacks, lock resolution, Region retries, and replication latency. Connection and request counts come from real-time counters on worker threads and change immediately after the query.

Each management endpoint connection is handled in an independent task. Read request headers have timeouts, and concurrency is capped. Slow clients will not block `/metrics`, `/healthz`, or `/livez`.

## Network and kernel

The listener enables `SO_REUSEPORT` and `TCP_DEFER_ACCEPT`, and sets keep-alive and best-effort `TCP_USER_TIMEOUT` for connections. It relies solely on automatic tuning of the sysctls `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, does not clamp `SO_RCVBUF`, and avoids disabling automatic receive-window tuning.
