# anydbd

`anydbd` is the service daemon for anydb: it binds PostgreSQL listeners on `N` worker cores, a separate Infra core handles catalog CDC, GC and billing, and a Prometheus management endpoint is provided at the same time.

It targets scenarios that need to run multi-tenant PostgreSQL-compatible services on a single machine or inside a container. Each worker core binds its own `SO_REUSEPORT` listener; there is no central scheduler, and each session belongs to exactly one core.

Real cluster startup goes through `server::run_topology`: `anydb::run_topology` establishes an `N + 1` binding topology (Infra core + worker cores); each worker core binds its own listener, and the first worker core also hosts the management endpoint. The `--mock` configuration still uses single-threaded `serve` for direct deterministic testing.

When multiple engine features are enabled simultaneously, a worker core binds default ports for the remaining engines according to the `EngineModuleSpi` descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`) in addition to its PostgreSQL listener; all protocols share the same `hio` event loop. Protocol handling for non-PostgreSQL engines will be integrated later by their respective service crates; the current assembly handles listening, worker-core count, and graceful shutdown.

The `pg` feature enables both the Wire service and the management endpoint; when only `mariadb`, `oracle`, or `valkey` is enabled, `serve` binds only the corresponding engine's default port and the management endpoint is unavailable. Each single feature compiles independently without pulling in unrelated protocol stacks.

## Custom plugins

`ServerApp` loads all built-in extensions enabled by the current features by default, and custom extensions can be layered on top. Stateless plugins are automatically installed at startup by `with_auto_plugin`, whereas `with_plugin` only registers the extension and waits for `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Sampla leathnú custaimithe")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugins that hold in-core state such as `Rc` or `Cell` use `with_plugin_factory` or `with_auto_plugin_factory`; the factory closure is passed across cores, the plugin instances themselves do not require `Send`, and are reconstructed on each worker core:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

See `examples/custom_plugin.rs` for a complete example.

Unneeded built-in extensions can be trimmed in `Cargo.toml` while retaining the required engine features:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Only the extensions you enable from `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, and `hstore` are compiled in; disabled extensions and their dependencies are not included in the binary.

## Build and run

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` uses an in-process deterministic cluster, suitable for development and integration testing. Without this flag, it reads `--pd-endpoint-li`, resolves the keyspace through PD, discovers stores, and establishes a real TiKV client.

To stop the process, use `SIGTERM` or `SIGINT`: the service stops accepting new connections, idle connections are closed after receiving `FATAL 57P01`, and still-active sessions wait for at most `--shutdown-grace-ms`, after which they are rolled back and reclaimed via an abort token.

The `anydb_conn{state="active"|"idle"}` on `/metrics` is taken from each `ServerStat` and reflects the current number of sessions and parked connections, not statement execution counts.

## Command line

- `--config <PATH>`: reads a `.nt` configuration file.
- `--keyspace <NAME>`: the API v2 keyspace name, default `anydb`.
- `--keyspace-id <24-BIT>`: an explicit keyspace identifier.
- `--auto-create-keyspace <true|false>`: creates the keyspace via PD API v2 if missing; enabled by default, and explicit `false` overrides the default.
- `--worker-core-cnt <N>`: the number of SQL worker cores; there is also 1 Infra core.
- `--pin-cpu-li <0,2,4>`: an explicit CPU pinning list.
- `--default-tenant-timeout <MS>`: the `CREATE TENANT` creation-period template; `0` by default means no limit.
- `--tls-mode <disabled|allow|require>`: the transport security mode; an explicit `disabled` is not rewritten to `allow` by a certificate pair.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: the server certificate and private key.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: plaintext and separate TLS listen addresses; both take effect simultaneously.
- `--admin-listen <ADDR>`: the management endpoint address, default `127.0.0.1:9187`.
- `--pg-port <PORT>`: the port in the local socket filename.
- `--uds-dir <DIR>`: the local socket directory; when set, additionally listens on `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: the shutdown grace period, default `30000`.
- `--grpc-compression <none|gzip>` and `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC compression.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID cache.
- `--pd-endpoint-li <A,B>`: comma-separated PD addresses.
- `--mock`: uses an in-process deterministic cluster.

Is é an tosaíocht seasta: líne-niomhail > comhad `.nt` > réamhshocruithe ionsuite.

## Comhad cumraíochta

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

Tá `autoid.max_entries` agus `autoid.max_entry` in úsáid araon, agus tá siad coibhéiseach.

Ní dhéanann `default_tenant_timeout` ach tionchar ar theimpléad tréimhse cruthaithe nuair nach ndeontar teorainn go sainráite i `CREATE TENANT`; ní teorainn chrua í le linn rith.

## Ceanais bhainistíochta

- `GET /healthz`: seiceáil réidhshocraithe, a thugann `ok` ar ais.
- `GET /livez`: seiceáil maireachtála, a thugann `ok` ar ais.
- `GET /metrics`: téacs Prometheus, lena n-áirítear líon na gceangal, moill TSO, `slow_score` TiKV, moill CDC, scríobh amach táille, cúlú paging/bucket, réiteach ghlac, athiarratais Region agus moill athchóipeála. Tagann líon na gceangal agus líon na n-iarratas ó chuntairí réamhaimseartha na gcroí oibre, agus athraíonn siad láithreach tar éis an cheiste.

Déantar gach ceangal ceannais bhainistíochta a láimhseáil i dtasc neamhspleách; tá srian ama ag baint le léamh ceannairí iarratais, tá uasteorainn le haghaidh comhuaineachta, agus ní chuireann cláintí mall bac ar `/metrics`, `/healthz` nó `/livez`.

## Líonra agus croí

Cuireann an t-éisteachtóir `SO_REUSEPORT` agus `TCP_DEFER_ACCEPT` i bhfeidhm, agus socraíonn sé keep-alive agus `TCP_USER_TIMEOUT` ar bhunbhais saor do na ceangail. Bíonn sé ag brath ar choigeartú uathoibríoch sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` amháin, gan `SO_RCVBUF` a chuingiú, chun coigeartú uathoibríoch fhuinneog a ghlacadh a chosaint ó bheith á mhúchadh.
