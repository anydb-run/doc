# anydbd

`anydbd` anydb ਦਾ ਸਰਵਿਸ ਡੈਮਨ ਹੈ: ਇਹ `N` ਵਰਕ ਕੋਰਾਂ ’ਤੇ PostgreSQL ਲਿਸਨਰਾਂ ਨੂੰ ਬਾਈਂਡ ਕਰਦਾ ਹੈ, ਇੱਕ ਸੁਤੰਤਰ Infra ਕੋਰ ’ਤੇ catalog CDC, GC ਅਤੇ ਬਿਲਿੰਗ ਚਲਾਉਂਦਾ ਹੈ, ਅਤੇ ਨਾਲ ਹੀ Prometheus ਮੈਨੇਜਮੈਂਟ ਐਂਡਪੁਆਇੰਟ ਵੀ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

ਇਹ ਉਨ੍ਹਾਂ ਸਥਿਤੀਆਂ ਲਈ ਹੈ ਜਿੱਥੇ ਇੱਕੋ ਮਸ਼ੀਨ ਜਾਂ ਕੰਟੇਨਰ ਅੰਦਰ ਕਈ-ਟੈਨੈਂਟ PostgreSQL-ਅਨੁਕੂਲ ਸਰਵਿਸਾਂ ਚਲਾਉਣ ਦੀ ਲੋੜ ਹੁੰਦੀ ਹੈ। ਹਰ ਵਰਕ ਕੋਰ ਆਪਣੇ `SO_REUSEPORT` ਲਿਸਨਰ ਨਾਲ ਬਾਈਂਡ ਹੁੰਦਾ ਹੈ, ਕੋਈ ਕੇਂਦਰੀ ਸ਼ਡਿਊਲਰ ਨਹੀਂ ਹੁੰਦਾ; ਹਰ ਸੈਸ਼ਨ ਸਿਰਫ਼ ਇੱਕ ਕੋਰ ਨਾਲ ਸੰਬੰਧਿਤ ਹੁੰਦਾ ਹੈ।

ਅਸਲੀ ਕਲਸਟਰ ਲਾਂਚ ਕਰਨ ਵੇਲੇ `server::run_topology` ਚੱਲਦਾ ਹੈ: `anydb::run_topology` ਇੱਕ `N + 1` ਬਾਈਂਡਿੰਗ ਟੋਪੋਲੋਜੀ (Infra ਕੋਰ + ਵਰਕ ਕੋਰ) ਬਣਾਉਂਦਾ ਹੈ। ਹਰ ਵਰਕ ਕੋਰ ਆਪਣੇ ਲਿਸਨਰ ਨਾਲ ਬਾਈਂਡ ਹੁੰਦਾ ਹੈ, ਅਤੇ ਪਹਿਲਾ ਵਰਕ ਕੋਰ ਮੈਨੇਜਮੈਂਟ ਐਂਡਪੁਆਇੰਟ ਵੀ ਚਲਾਉਂਦਾ ਹੈ। `--mock` ਕਾਨਫ਼ਿਗਰੇਸ਼ਨ ਫਿਰ ਵੀ ਸਿੰਗਲ-ਥ੍ਰੈੱਡ `serve` ਚਲਾਉਂਦੀ ਹੈ, ਤਾਂ ਜੋ ਨਿਰਧਾਰਤਾਤਮਕ ਟੈਸਟਾਂ ਨੂੰ ਸਿੱਧਾ ਚਲਾਇਆ ਜਾ ਸਕੇ।

ਇੱਕੋ ਵੇਲੇ ਕਈ ਇੰਜਣ ਫੀਚਰ ਚਾਲੂ ਕਰਨ ’ਤੇ, ਇੱਕੋ ਵਰਕ ਕੋਰ PostgreSQL ਲਿਸਨਰ ਨੂੰ ਬਾਈਂਡ ਕਰਨ ਤੋਂ ਇਲਾਵਾ, `EngineModuleSpi` ਡਿਸਕ੍ਰਿਪਟਰ ਅਨੁਸਾਰ ਬਾਕੀ ਇੰਜਣਾਂ ਲਈ ਡਿਫਾਲਟ ਪੋਰਟ ਵੀ ਬਾਈਂਡ ਕਰਦਾ ਹੈ (MariaDB `3306`, Oracle `1521`, Valkey `6379`)। ਸਾਰੇ ਪ੍ਰੋਟੋਕੋਲ ਇੱਕੋ `hio` ਇਵੈਂਟ ਲੂਪ ਸਾਂਝਾ ਕਰਦੇ ਹਨ। ਗੈਰ-PostgreSQL ਇੰਜਣਾਂ ਦੇ ਪ੍ਰੋਟੋਕੋਲ ਹੈਂਡਲਿੰਗ ਨੂੰ ਬਾਅਦ ਵਿੱਚ ਉਨ੍ਹਾਂ ਦੇ ਸੰਬੰਧਿਤ ਸਰਵਿਸ ਕ੍ਰੇਟਾਂ ਰਾਹੀਂ ਜੋੜਿਆ ਜਾਂਦਾ ਹੈ; ਮੌਜੂਦਾ ਅਸੈਂਬਲੀ ਲਿਸਨਿੰਗ, ਵਰਕ ਕੋਰਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਸੁਚਾਰੂ ਬੰਦੀ ਲਈ ਜ਼ਿੰਮੇਵਾਰ ਹੈ।

`pg` ਫੀਚਰ ਚਾਲੂ ਹੋਣ ’ਤੇ Wire ਸਰਵਿਸ ਅਤੇ ਮੈਨੇਜਮੈਂਟ ਐਂਡਪੁਆਇੰਟ ਦੋਵੇਂ ਚਾਲੂ ਹੁੰਦੇ ਹਨ; ਸਿਰਫ਼ `mariadb`, `oracle` ਜਾਂ `valkey` ਚਾਲੂ ਹੋਣ ’ਤੇ, `serve` ਸਿਰਫ਼ ਸੰਬੰਧਿਤ ਇੰਜਣ ਦੇ ਡਿਫਾਲਟ ਪੋਰਟ ਨੂੰ ਬਾਈਂਡ ਕਰਦਾ ਹੈ ਅਤੇ ਮੈਨੇਜਮੈਂਟ ਐਂਡਪੁਆਇੰਟ ਉਪਲਬਧ ਨਹੀਂ ਹੁੰਦਾ। ਹਰ ਇਕੱਲਾ ਫੀਚਰ ਸੁਤੰਤਰ ਤੌਰ ’ਤੇ ਕੰਪਾਈਲ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ ਅਤੇ ਇੱਕ-ਦੂਜੇ ਦੇ ਗੈਰ-ਸੰਬੰਧਿਤ ਪ੍ਰੋਟੋਕੋਲ ਸਟੈਕ ਨੂੰ ਨਹੀਂ ਖਿੱਚਦਾ।

## ਕਸਟਮ ਪਲੱਗਇਨ

`ServerApp` ਡਿਫਾਲਟ ਤੌਰ ’ਤੇ ਮੌਜੂਦਾ ਫੀਚਰਾਂ ਦੁਆਰਾ ਚਾਲੂ ਕੀਤੇ ਸਾਰੇ ਅੰਦਰੂਨੀ ਐਕਸਟੈਂਸ਼ਨ ਲੋਡ ਕਰਦਾ ਹੈ ਅਤੇ ਉਨ੍ਹਾਂ ਉੱਤੇ ਕਸਟਮ ਐਕਸਟੈਂਸ਼ਨ ਵੀ ਜੋੜ ਸਕਦਾ ਹੈ। ਬਿਨਾਂ-ਸਟੇਟ ਵਾਲੇ ਪਲੱਗਇਨ `with_auto_plugin` ਦੁਆਰਾ ਲਾਂਚ ਵੇਲੇ ਆਪਣੇ ਆਪ ਇੰਸਟਾਲ ਹੋ ਜਾਂਦੇ ਹਨ, ਜਦਕਿ `with_plugin` ਸਿਰਫ਼ ਐਕਸਟੈਂਸ਼ਨ ਰਜਿਸਟਰ ਕਰਦਾ ਹੈ ਅਤੇ `CREATE EXTENSION` ਦੀ ਉਡੀਕ ਕਰਦਾ ਹੈ:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "ਕਸਟਮ ਐਕਸਟੈਂਸ਼ਨ ਉਦਾਹਰਨ")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` ਆਦਿ ਵਰਗੀ ਕੋਰ-ਅੰਦਰੂਨੀ ਸਟੇਟ ਰੱਖਣ ਵਾਲੇ ਪਲੱਗਇਨਾਂ ਲਈ `with_plugin_factory` ਜਾਂ `with_auto_plugin_factory` ਵਰਤੋਂ; ਫੈਕਟਰੀ ਕਲੋਜ਼ਰ ਕੋਰਾਂ ਵਿਚਕਾਰ ਪਾਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਪਲੱਗਇਨ ਇੰਸਟੈਂਸ ਨੂੰ `Send` ਹੋਣ ਦੀ ਲੋੜ ਨਹੀਂ ਹੁੰਦੀ ਅਤੇ ਹਰ ਵਰਕ ਕੋਰ ਇਸਨੂੰ ਮੁੜ ਬਣਾਉਂਦਾ ਹੈ:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

ਪੂਰੀ ਉਦਾਹਰਨ ਲਈ `examples/custom_plugin.rs` ਵੇਖੋ।

ਜਿਨ੍ਹਾਂ ਅੰਦਰੂਨੀ ਐਕਸਟੈਂਸ਼ਨਾਂ ਦੀ ਲੋੜ ਨਹੀਂ, ਉਨ੍ਹਾਂ ਨੂੰ `Cargo.toml` ਵਿੱਚ ਕੱਟਿਆ ਜਾ ਸਕਦਾ ਹੈ, ਜਦਕਿ ਲੋੜੀਂਦੇ ਇੰਜਣ ਫੀਚਰਾਂ ਨੂੰ ਕਾਇਮ ਰੱਖਿਆ ਜਾ ਸਕਦਾ ਹੈ:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` ਅਤੇ `hstore` ਵਿੱਚੋਂ ਜਿਹੜੇ ਚਾਲੂ ਕੀਤੇ ਜਾਣ, ਸਿਰਫ਼ ਉਹੀ ਬਿਲਡ ਵਿੱਚ ਸ਼ਾਮਲ ਹੋਣਗੇ; ਚਾਲੂ ਨਾ ਕੀਤੇ ਐਕਸਟੈਂਸ਼ਨ ਅਤੇ ਉਨ੍ਹਾਂ ਦੀਆਂ ਨਿਰਭਰਤਾਵਾਂ ਬਾਈਨਰੀ ਵਿੱਚ ਨਹੀਂ ਆਉਣਗੀਆਂ।

## ਬਿਲਡ ਅਤੇ ਰਨ

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` ਪ੍ਰੋਸੈਸ-ਅੰਦਰੂਨੀ ਨਿਰਧਾਰਤਾਤਮਕ ਕਲਸਟਰ ਵਰਤਦਾ ਹੈ, ਜੋ ਡਿਵੈਲਪਮੈਂਟ ਅਤੇ ਇੰਟੀਗ੍ਰੇਸ਼ਨ ਟੈਸਟਾਂ ਲਈ ਢੁਕਵਾਂ ਹੈ। ਇਸ ਪੈਰਾਮੀਟਰ ਤੋਂ ਬਿਨਾਂ, ਇਹ `--pd-endpoint-li` ਪੜ੍ਹਦਾ ਹੈ, PD ਰਾਹੀਂ keyspace ਪਾਰਸ ਕਰਦਾ ਹੈ, store ਖੋਜਦਾ ਹੈ ਅਤੇ ਇੱਕ ਅਸਲ TiKV ਕਲਾਇੰਟ ਬਣਾਉਂਦਾ ਹੈ।

ਪ੍ਰੋਸੈਸ ਨੂੰ ਬੰਦ ਕਰਨ ਲਈ `SIGTERM` ਜਾਂ `SIGINT` ਵਰਤੋਂ: ਸਰਵਿਸ ਨਵੇਂ ਕਨੈਕਸ਼ਨ ਲੈਣਾ ਬੰਦ ਕਰ ਦਿੰਦੀ ਹੈ; ਖਾਲੀ ਕਨੈਕਸ਼ਨਾਂ ਨੂੰ `FATAL 57P01` ਮਿਲਣ ਤੋਂ ਬਾਅਦ ਬੰਦ ਕਰ ਦਿੱਤਾ ਜਾਂਦਾ ਹੈ; ਜਾਰੀ ਸੈਸ਼ਨ ਵੱਧ ਤੋਂ ਵੱਧ `--shutdown-grace-ms` ਦੇਰੀ ਕਰਦੇ ਹਨ, ਅਤੇ ਟਾਈਮਆਉਟ ਤੋਂ ਬਾਅਦ ਐਬੋਰਟ ਟੋਕਨ ਰਾਹੀਂ ਰੋਲਬੈਕ ਕਰਕੇ ਸਰੋਤ ਵਾਪਸ ਲੈ ਲਏ ਜਾਂਦੇ ਹਨ।

`/metrics` ਦੇ `anydb_conn{state="active"|"idle"}` ਹਰ `ServerStat` ਤੋਂ ਲਏ ਜਾਂਦੇ ਹਨ ਅਤੇ ਮੌਜੂਦਾ ਸੈਸ਼ਨਾਂ ਅਤੇ ਰੁਕੇ ਹੋਏ ਕਨੈਕਸ਼ਨਾਂ ਦੀ ਗਿਣਤੀ ਦਰਸਾਉਂਦੇ ਹਨ, ਨਾ ਕਿ ਨਿਰਧਾਰਤ ਕਥਨਾਂ ਦੀ ਗਿਣਤੀ।

## ਕਮਾਂਡ-ਲਾਈਨ

- `--config <PATH>`: `.nt` ਕਾਨਫ਼ਿਗਰੇਸ਼ਨ ਫ਼ਾਈਲ ਪੜ੍ਹਦਾ ਹੈ।
- `--keyspace <NAME>`: API v2 keyspace ਦਾ ਨਾਮ, ਡਿਫਾਲਟ `anydb`।
- `--keyspace-id <24-BIT>`: ਸਪਸ਼ਟ keyspace ਆਈਡੀ।
- `--auto-create-keyspace <true|false>`: keyspace ਮੌਜੂਦ ਨਾ ਹੋਣ ’ਤੇ PD API v2 ਰਾਹੀਂ ਬਣਾਓ; ਡਿਫਾਲਟ ਤੌਰ ’ਤੇ ਚਾਲੂ, ਸਪਸ਼ਟ `false` ਡਿਫਾਲਟ ਨੂੰ ਓਵਰਰਾਈਟ ਕਰਦਾ ਹੈ।
- `--worker-core-cnt <N>`: SQL ਵਰਕ ਕੋਰਾਂ ਦੀ ਗਿਣਤੀ; ਇਸ ਤੋਂ ਇਲਾਵਾ 1 Infra ਕੋਰ ਹੁੰਦਾ ਹੈ।
- `--pin-cpu-li <0,2,4>`: CPU ਬਾਈਂਡਿੰਗ ਦੀ ਸਪਸ਼ਟ ਸੂਚੀ।
- `--default-tenant-timeout <MS>`: `CREATE TENANT` ਦੀ ਕ੍ਰੀਏਸ਼ਨ ਮਿਆਦ ਲਈ ਟੈਂਪਲੇਟ; ਡਿਫਾਲਟ `0` ਦਾ ਅਰਥ ਹੈ ਕੋਈ ਸੀਮਾ ਨਹੀਂ।
- `--tls-mode <disabled|allow|require>`: ਟ੍ਰਾਂਸਮਿਸ਼ਨ ਸੁਰੱਖਿਆ ਮੋਡ; ਸਪਸ਼ਟ `disabled` ਨੂੰ ਸਰਟੀਫਿਕੇਟ ਜੋੜੇ ਦੁਆਰਾ `allow` ਵਿੱਚ ਨਹੀਂ ਬਦਲਿਆ ਜਾਵੇਗਾ।
- `--tls-cert <PATH>` / `--tls-key <PATH>`: ਸਰਵਰ ਸਰਟੀਫਿਕੇਟ ਅਤੇ ਪ੍ਰਾਈਵੇਟ ਕੀ।
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: ਪਲੇਨ-ਟੈਕਸਟ ਅਤੇ ਸੁਤੰਤਰ TLS ਲਿਸਨਿੰਗ ਪਤੇ; ਦੋਵੇਂ ਇੱਕੋ ਸਮੇਂ ਕਾਰਗਰ ਹੁੰਦੇ ਹਨ।
- `--admin-listen <ADDR>`: ਮੈਨੇਜਮੈਂਟ ਐਂਡਪੁਆਇੰਟ ਦਾ ਪਤਾ, ਡਿਫਾਲਟ `127.0.0.1:9187`।
- `--pg-port <PORT>`: ਲੋਕਲ socket ਫ਼ਾਈਲ ਨਾਮ ਵਿੱਚ ਵਰਤਿਆ ਜਾਣ ਵਾਲਾ ਪੋਰਟ।
- `--uds-dir <DIR>`: ਲੋਕਲ socket ਡਾਇਰੈਕਟਰੀ; ਸੈੱਟ ਕਰਨ ’ਤੇ ਵਾਧੂ ਤੌਰ ’ਤੇ `.s.PGSQL.<port>` ਨੂੰ ਲਿਸਨ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `--shutdown-grace-ms <MS>`: ਬੰਦੀ ਦੀ ਸਹਿਣਸ਼ੀਲਤਾ ਮਿਆਦ, ਡਿਫਾਲਟ `30000`।
- `--grpc-compression <none|gzip>` ਅਤੇ `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC ਕੰਪ੍ਰੈਸ਼ਨ।
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID ਕੈਸ਼।
- `--pd-endpoint-li <A,B>`: ਕੋਮਾ ਨਾਲ ਵੱਖ ਕੀਤੇ PD ਪਤੇ।
- `--mock`: ਪ੍ਰੋਸੈਸ-ਅੰਦਰੂਨੀ ਨਿਰਧਾਰਤਾਤਮਕ ਕਲਸਟਰ ਵਰਤੋ।

ਪ੍ਰਾਥਮਿਕਤਾ ਨਿਰਧਾਰਤ ਹੈ: ਕਮਾਂਡ-ਲਾਈਨ > `.nt` ਫ਼ਾਈਲ > ਅੰਦਰੂਨੀ ਡਿਫਾਲਟ।

## ਕਾਨਫ਼ਿਗਰੇਸ਼ਨ ਫ਼ਾਈਲ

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

`autoid.max_entries` ਅਤੇ `autoid.max_entry` ਦੋਵੇਂ ਵਰਤੇ ਜਾ ਸਕਦੇ ਹਨ; ਦੋਵੇਂ ਸਮਤੁੱਲ ਹਨ।

`default_tenant_timeout` ਕੇਵਲ ਉਸ ਸਰਜਣੀ ਟੈਂਪਲੇਟ ਨੂੰ ਪ੍ਰਭਾਵਿਤ ਕਰਦਾ ਹੈ ਜਦੋਂ `CREATE TENANT` ਵਿੱਚ ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ ਸੀਮਾ ਨਹੀਂ ਦਿੱਤੀ ਜਾਂਦੀ; ਇਹ ਰਨਟਾਈਮ ਦੀ ਕੋਈ ਕੱਟੜ ਉੱਪਰੀ ਸੀਮਾ ਨਹੀਂ ਹੈ।

## ਪ੍ਰਬੰਧਨ ਪਾਸਾ

- `GET /healthz`: ਤਿਆਰੀ ਜਾਂਚ, `ok` ਵਾਪਸ ਕਰਦੀ ਹੈ।
- `GET /livez`: ਜੀਵਿਤ-ਹੋਣ ਦੀ ਜਾਂਚ, `ok` ਵਾਪਸ ਕਰਦੀ ਹੈ।
- `GET /metrics`: Prometheus ਟੈਕਸਟ, ਜਿਸ ਵਿੱਚ ਕਨੈਕਸ਼ਨਾਂ ਦੀ ਗਿਣਤੀ, TSO ਦੇਰੀ, TiKV `slow_score`, CDC ਦੇਰੀ, ਬਿਲਿੰਗ ਫਲੱਸ਼, paging/bucket ਰਿਗਰੈਸ਼ਨ, ਲੌਕ ਪਾਰਸਿੰਗ, Region ਰੀਟ੍ਰਾਈ ਅਤੇ ਰਿਪਲੀਕੇਸ਼ਨ ਦੇਰੀ ਸ਼ਾਮਲ ਹਨ। ਕਨੈਕਸ਼ਨਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਅਨੁਰੋਧਾਂ ਦੀ ਗਿਣਤੀ ਵਰਕਰ ਕੋਰਾਂ ਦੇ ਰੀਅਲ-ਟਾਈਮ ਕਾਊਂਟਰਾਂ ਤੋਂ ਆਉਂਦੀ ਹੈ ਅਤੇ ਪੁੱਛਗਿੱਛ ਤੋਂ ਬਾਅਦ ਤੁਰੰਤ ਬਦਲ ਜਾਂਦੀ ਹੈ।

ਹਰੇਕ ਪ੍ਰਬੰਧਨ ਕਨੈਕਸ਼ਨ ਨੂੰ ਇੱਕ ਵੱਖਰੇ ਟਾਸਕ ਵਿੱਚ ਸੰਭਾਲਿਆ ਜਾਂਦਾ ਹੈ; ਪੜ੍ਹਨ ਵਾਲੇ ਅਨੁਰੋਧਾਂ ਦੇ ਹੈੱਡਰ ਲਈ ਟਾਈਮਆਊਟ ਹੁੰਦਾ ਹੈ ਅਤੇ ਸਮਾਂਤਰ ਕਨੈਕਸ਼ਨਾਂ ਦੀ ਗਿਣਤੀ ਉੱਤੇ ਉੱਪਰੀ ਸੀਮਾ ਹੁੰਦੀ ਹੈ। ਹੌਲੇ ਕਲਾਇੰਟ `/metrics`, `/healthz` ਜਾਂ `/livez` ਨੂੰ ਬਲਾਕ ਨਹੀਂ ਕਰਦੇ।

## ਨੈੱਟਵਰਕ ਅਤੇ ਕਰਨਲ

ਲਿਸਨਰ `SO_REUSEPORT` ਅਤੇ `TCP_DEFER_ACCEPT` ਚਾਲੂ ਕਰਦਾ ਹੈ, ਅਤੇ ਕਨੈਕਸ਼ਨਾਂ ਲਈ keep-alive ਤੇ ਯਥਾਸੰਭਵ `TCP_USER_TIMEOUT` ਸੈੱਟ ਕਰਦਾ ਹੈ। ਇਹ ਕੇਵਲ `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` ਦੇ sysctl ਆਪਣੇ-ਆਪੀ ਟਿਊਨਿੰਗ ਉੱਤੇ ਨਿਰਭਰ ਕਰਦਾ ਹੈ, `SO_RCVBUF` ਨੂੰ ਸੀਮਿਤ ਨਹੀਂ ਕਰਦਾ, ਤਾਂ ਜੋ ਰਿਸੀਵ ਵਿੰਡੋ ਦੀ ਆਪਣੇ-ਆਪੀ ਟਿਊਨਿੰਗ ਬੰਦ ਨਾ ਹੋਵੇ।
