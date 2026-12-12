# anydbd

Ang `anydbd` ay ang service daemon ng anydb: sa `N` na worker core, ibinabound nito ang PostgreSQL listener; ang isang hiwalay na Infra core naman ang humahawak ng catalog CDC, GC, at billing, at sabay nito ay nag-o-offer ng Prometheus management endpoint.

Para ito sa mga scenario na kailangang magpatakbo ng multi-tenant na serbisyong tugma sa PostgreSQL sa isang machine o container. Bawat worker core ay may sariling `SO_REUSEPORT` listener, at walang sentral na scheduler; bawat session ay kabilang lamang sa isang core.

Ang aktwal na cluster startup ay dumadaan sa `server::run_topology`: itinatag ng `anydb::run_topology` ang `N + 1` na binding topology (Infra core + mga worker core), kung saan bawat worker core ay may sariling listener, at ang unang worker core ay hahawak din ng management endpoint. Ang `--mock` configuration ay gumagamit pa rin ng single-thread na `serve`, upang maaaring direktang i-drive ng mga deterministic test.

Kapag sabay-sabay na in-enable ang maraming engine feature, bukod sa pag-bind ng PostgreSQL listener, magbabound din ang parehong worker core ng default port para sa iba pang engine ayon sa `EngineModuleSpi` descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Lahat ng protocol ay magbabahagi ng iisang `hio` event loop. Ang protocol handling para sa mga non-PostgreSQL engine ay isasaksak sa susunod ng kani-kanilang service crate; sa kasalukuyang assembly, ang responsibilidad ay nasa listening, bilang ng worker core, at graceful shutdown.

Ang `pg` feature ay sabay na nag-e-enable ng Wire service at management endpoint; kapag `mariadb`, `oracle`, o `valkey` lang ang in-enable, i-bi-bind lang ng `serve` ang default port ng kaukulang engine at hindi magiging available ang management endpoint. Bawat single feature ay maaaring mag-compile nang hiwalay nang hindi kumukuha ng mga hindi kaugnay na protocol stack.

## Mga custom na plugin

Sa default, i-lo-load ng `ServerApp` ang lahat ng built-in extension na in-enable ng kasalukuyang feature, at maaari ring magdagdag ng custom extension rito. Ang stateless plugin ay awtomatikong i-install ng `with_auto_plugin` sa startup; ang `with_plugin` naman ay magrerehistro lang ng extension at maghihintay sa `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Halimbawa ng custom na extension")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Para sa mga plugin na may estado sa loob ng core tulad ng `Rc` o `Cell`, gamitin ang `with_plugin_factory` o `with_auto_plugin_factory`. Ang factory closure ay ipinapasa sa pagitan ng mga core, at hindi kailangang maging `Send` ang mismong plugin instance dahil muling bubuuin ito ng bawat worker core:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Tingnan ang `examples/custom_plugin.rs` para sa kumpletong halimbawa.

Ang mga hindi kailangang built-in extension ay maaaring alisin sa `Cargo.toml`, habang pinapanatili ang mga kinakailangang engine feature:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Anong mga feature mula sa `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, at `hstore` na in-enable, iyon lamang ang maaaring ma-compile; ang mga hindi in-enable na extension at ang mga dependency nito ay hindi maisasama sa binary.

## Pag-build at pagpapatakbo

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

Ginagamit ng `--mock` ang isang in-process na deterministic cluster, na angkop para sa development at integration testing. Kapag walang flag na ito, babasahin nito ang `--pd-endpoint-li`, at pagkatapos ay i-resolve ng PD ang keyspace, tuklasin ang mga store, at magtatag ng isang aktwal na TiKV client.

Para patahimik ang proseso, gamitin ang `SIGTERM` o `SIGINT`: hihinto ang serbisyo sa pagtanggap ng mga bagong koneksyon, at ang mga idle na koneksyon ay makakatanggap ng `FATAL 57P01` bago isara; ang mga aktibong session ay maghihintay nang hanggang `--shutdown-grace-ms`, at pagkatapos ng timeout ay i-roll back at ire-recycle gamit ang cancellation token.

Ang `anydb_conn{state="active"|"idle"}` sa `/metrics` ay kinukuha mula sa bawat `ServerStat` at ipinapakita ang kasalukuyang bilang ng session at mga nakapark na koneksyon, hindi ang bilang ng mga naisagawang statement.

## Mga command-line option

- `--config <PATH>`: Basahin ang `.nt` configuration file.
- `--keyspace <NAME>`: Pangalan ng keyspace para sa API v2; default ay `anydb`.
- `--keyspace-id <24-BIT>`: Tahasang keyspace identifier.
- `--auto-create-keyspace <true|false>`: Kung wala ang keyspace, gagawin ito gamit ang PD API v2; naka-on sa default; kung tahasang itakda sa `false`, papalitan nito ang default.
- `--worker-core-cnt <N>`: Bilang ng SQL worker core; mayroon ding 1 na Infra core.
- `--pin-cpu-li <0,2,4>`: Tahasang listahan ng CPU binding.
- `--default-tenant-timeout <MS>`: Template para sa creation period ng `CREATE TENANT`; default na `0` ay nangangahulugang walang limitasyon.
- `--tls-mode <disabled|allow|require>`: Transport security mode; kung tahasang itakda sa `disabled`, hindi ito babaguhin ng certificate pair tungo sa `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Server certificate at private key.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Plain-text at hiwalay na TLS listen address; parehong epektibo kung parehong itinakda.
- `--admin-listen <ADDR>`: Address ng management endpoint; default ay `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port sa pangalan ng local socket file.
- `--uds-dir <DIR>`: Directory para sa local socket; kapag itinakda, magli-listen din sa `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Grace period para sa shutdown; default ay `30000`.
- `--grpc-compression <none|gzip>` at `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC compression.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID cache.
- `--pd-endpoint-li <A,B>`: Mga address ng PD na pinaghihiwalay ng kuwit.
- `--mock`: Gumamit ng in-process na deterministic cluster.

Ang priyoridad ay nakasulat: command line > `.nt` file > built-in na default.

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

Parehong magagamit ang `autoid.max_entries` at `autoid.max_entry`, at magkatumbas ang dalawa.

Ang `default_tenant_timeout` ay nakakaapekto lamang sa template ng creation period kapag hindi hayagang tinukoy ang limitasyon sa `CREATE TENANT`; hindi ito ang hard upper bound sa runtime.

## Management endpoint

- `GET /healthz`: readiness check, nagbabalik ng `ok`.
- `GET /livez`: liveness check, nagbabalik ng `ok`.
- `GET /metrics`: Prometheus na text format, kabilang ang bilang ng koneksyon, TSO latency, `slow_score` ng TiKV, CDC latency, billing flush, paging/bucket fallback, lock resolution, Region retry, at replication latency. Ang bilang ng koneksyon at request count ay galing sa real-time counter ng mga worker core, at agad itong magbabago pagkatapos ng query.

Bawat koneksyon sa management endpoint ay pinoproseso sa hiwalay na task. May timeout ang pagbasa ng request header, may limitasyon ang bilang ng concurrent connections, at hindi haharangan ng mabagal na client ang `/metrics`, `/healthz`, o `/livez`.

## Network at kernel

Pinapagana ng listener ang `SO_REUSEPORT` at `TCP_DEFER_ACCEPT`, at itinakda ang keep-alive at best-effort na `TCP_USER_TIMEOUT` para sa mga koneksyon. Umaasa lamang ito sa awtomatikong pag-tune ng sysctl para sa `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, hindi kinukulong ang `SO_RCVBUF`, at iniiwasan ang pag-disable ng receive window auto-tuning.
