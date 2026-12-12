# anydbd

`anydbd` යනු anydb හි සේවා ඩේමන් ක්‍රියාවලියයි: `N` වැඩ කරන කෝර් මත PostgreSQL සවන්දෙන්නන් බඳින අතර, ස්වාධීන Infra කෝර් එකක් මගින් catalog CDC, GC සහ ගාස්තු ගණනය දරාගෙන, එසේම Prometheus කළමනාකරණ අන්තයද සපයයි.

මෙය තනි යන්ත්‍රයක හෝ කන්ටේනරයක් තුළ බහු-දායක PostgreSQL අනුකූල සේවා ධාවනය කිරීමට අවශ්‍ය අවස්ථා සඳහා යොමු වේ. සෑම වැඩ කරන කෝර් එකක්ම තමන්ගේම `SO_REUSEPORT` සවන්දෙන්නා බඳින අතර, මධ්‍යම කාලසටහන්කරණයක් නොමැත; සෑම සැසියක්ම අයත් වන්නේ එක් කෝර් එකකට පමණි.

සැබෑ පොකුරු ආරම්භය `server::run_topology` හරහා සිදු වේ: `anydb::run_topology` මගින් `N + 1` බන්ධන ටොපොලොජිය (Infra කෝර් + වැඩ කරන කෝර්) ගොඩනඟන අතර, සෑම වැඩ කරන කෝර් එකක්ම තමන්ගේම සවන්දෙන්නා බඳින අතර, පළමු වැඩ කරන කෝර් එකම කළමනාකරණ අන්තයද දරාගනී. `--mock` වින්‍යාසය තවමත් තනි-නූල් `serve` හරහා යන අතර, නිශ්චයාත්මක පරීක්ෂණ සෘජුවම මෙහෙයවීම සඳහා ය.

එකවර එන්ජින් විශේෂාංග කිහිපයක් සක්‍රීය කළ විට, එම වැඩ කරන කෝර් එකම PostgreSQL සවන්දෙන්නා බැඳීමට අමතරව, `EngineModuleSpi` විස්තරකයට අනුව අනෙකුත් එන්ජින් සඳහා පෙරනිමි වරායන් (MariaDB `3306`, Oracle `1521`, Valkey `6379`) බඳී, සියලුම ප්‍රොටෝකෝල එකම `hio` සිදුවීම් ලූපය බෙදාගනී. PostgreSQL නොවන එන්ජින් සඳහා ප්‍රොටෝකෝල හැසිරවීම ඒ ඒ සේවා crate මගින් පසුව සම්බන්ධ කෙරේ; වර්තමාන සම්පාදනය මගින් සවන්දීම, වැඩ කරන කෝර් ගණන සහ සුමට වසාදැමීම සිදු කරයි.

`pg` විශේෂාංගය එකවර Wire සේවාව සහ කළමනාකරණ අන්තය සක්‍රීය කරයි; `mariadb`, `oracle` හෝ `valkey` පමණක් සක්‍රීය කළ විට, `serve` බඳින්නේ අදාළ එන්ජිමේ පෙරනිමි වරාය පමණක් වන අතර, කළමනාකරණ අන්තය ලබාගත නොහැක. එක් එක් තනි විශේෂාංගය ස්වාධීනව සම්පාදනය කළ හැකි අතර, එකිනෙකා අදාළ නොවන ප්‍රොටෝකෝල තට්ටු ඇද නොගනී.

## අභිරුචි ප්ලගින

`ServerApp` පෙරනිමියෙන් වර්තමාන විශේෂාංගය මගින් සක්‍රීය කරන සියලුම අභ්‍යන්තර දිගු පූරණය කරන අතර, ඒ මතට අභිරුචි දිගු එකතු කළ හැක. තත්ත්ව රහිත ප්ලගින ආරම්භයේදී `with_auto_plugin` මගින් ස්වයංක්‍රීයව ස්ථාපනය වන අතර, `with_plugin` සිදු කරන්නේ දිගු ලියාපදිංචි කිරීම පමණක් වන අතර, `CREATE EXTENSION` සඳහා රැඳී සිටී:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "අභිරුචි දිගු උදාහරණය")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` වැනි කෝර-ආන්තික ස්ථිතිය රඳවා ගන්නා ප්ලගිනු සඳහා `with_plugin_factory` හෝ `with_auto_plugin_factory` භාවිතා කරන්න; ෆැක්ටරි ක්ලෝස්ජරය කෝර අතර ගමන් කරන අතර, ප්ලගිනු උදාහරණයට `Send` අවශ්‍ය නොවන අතර සෑම වෘත්තික කෝරයක්ම ඒවා නැවත ගොඩනඹයි:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

සම්පූර්ණ උදාහරණයක් `examples/custom_plugin.rs` ලේඛනයේ දැක්වේ.

අවශ්‍ය නොවන සම්මත විස්තාර `Cargo.toml` හි ඉවත් කළ හැක; අවශ්‍ය ජිනේරා විශේෂාංශ රැකගනිමින්:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` අතරින් කුමක් සක්‍රිය කරයිද යන අනුව ඒවායින් පමණක් සංස්කරණයට ඇතුළත් වේ; සක්‍රිය නොකළ විස්තාර සහ ඒවායේ විරඳීම් බයිනරියට ඇතුළත් නොවේ.

## සංස්කරණය සහ ධාවනය

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` ක්‍රියාකාරී ආභ්‍යන්තර නිර්ණයක ක්ලස්ටරයක් භාවිතා කරයි; සංවර්ධන සහ ඒකාබද්ධ පරීක්ෂණ සඳහා සුදුසුය. මෙම පරාමිතිය නොදැමුවහොත් `--pd-endpoint-li` කියවා, PD ඔස්සේ keyspace විශ්ලේෂණය කර, store සොයා ගෙන, සැබෑ TiKV පාරිභෝගිකයෙකු ගොඩනඟයි.

ප්‍රක්‍රියාව නවත්වීමට `SIGTERM` හෝ `SIGINT` භාවිතා කරයි: සේවය නව සම්බන්ධතා ලබා ගැනීම නවත්වයි, නිෂ්ක්‍රීය සම්බන්ධතා `FATAL 57P01` ලැබීමෙන් පසු වසා දමයි; තවමත් සක්‍රීය සැසි උපරිම වශයෙන් `--shutdown-grace-ms` කාලයක් බලා සිටී, කාලය ඉක්මවුවහොත් අවලංගු කිරීමේ ටෝකනයක් මගින් ප්‍රතිපලනය කර නැවත ලබා ගනී.

`/metrics` හි `anydb_conn{state="active"|"idle"}` විවිධ `ServerStat` වලින් ලැබෙන අතර, එය වාක්‍ය ක්‍රියාත්මක කිරීම් ගණය වනවාට වඩා වත්මන් සැසි සහ නැවතුම් සම්බන්ධතා සංඛ්‍යාව පරාවර්තනය කරයි.

## ප්‍රවේශ පේළිය

- `--config <PATH>`: `.nt` සැකසුම් ගොනුව කියවයි.
- `--keyspace <NAME>`: API v2 keyspace නාමය, ඉතිරි තත්ත්වය `anydb`.
- `--keyspace-id <24-BIT>`: පැහැදිලි keyspace සනාක්ෂණය.
- `--auto-create-keyspace <true|false>`: keyspace නොමැති විට PD API v2 හරහා නිර්මාණය කෙරේ, ඉතිරි තත්ත්වය වියත්; පැහැදිලි `false` ඉතිරි තත්ත්වය වෙනස් කරයි.
- `--worker-core-cnt <N>`: SQL වැඩ කේන්ද්‍ර ගණන; තවත් Infra කේන්ද්‍රයක් 1ක් ඇත.
- `--pin-cpu-li <0,2,4>`: පැහැදිලි CPU බැඳීමේ ලැයිස්තුව.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` නිර්මාණ කාලය සඳහා ආකෘතිය; ඉතිරි තත්ත්වය `0` යනු සීමාවක් නොමැති බවයි.
- `--tls-mode <disabled|allow|require>`: ගමන් රක්ෂණ ආකාරය; පැහැදිලි `disabled` මුද්‍රණ යුගලයක් විසින් `allow` බවට වෙනස් නොකරනු ලැබේ.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: සේවා දායක මුද්‍රණය සහ පෞද්ගලික යතුර.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: පැහැදිලි පෙළ සහ ස්වාධීන TLS ෆ්‍යුරුම් ලෙමින්; දෙකම එකවරම ක්‍රියාත්මක වේ.
- `--admin-listen <ADDR>`: ප්‍රතිකාරක ලෙමින්, ඉතිරි තත්ත්වය `127.0.0.1:9187`.
- `--pg-port <PORT>`: දේශීය socket ගොනු නාමය තුළ ඇති පෝර්ටය.
- `--uds-dir <DIR>`: දේශීය socket ආකෘතිය; සැකසූ පසු අමතරව `.s.PGSQL.<port>` ෆ්‍යුරුම් කරයි.
- `--shutdown-grace-ms <MS>`: නවැවීමේ ප්‍රතිපාත්‍රීත කාලය, ඉතිරි තත්ත්වය `30000`.
- `--grpc-compression <none|gzip>` සහ `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC සම්පීඩනය.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID කැශය.
- `--pd-endpoint-li <A,B>`: කොමාවලින් වෙන් කරන PD ලෙමින්.
- `--mock`: ප්‍රවාහක තුළ නිර්ණයාත්මක ක්ලස්ටරයක් භාවිතා කරයි.

ප්‍රමුඛතා පහත පරිදි ස්ථිරවී ඇත: කමාන්ඩ් පෙළ > `.nt` ගොනුව > අභ්‍යන්තර පෙරනිමිය.

## විනිශ්චය ගොනුව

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

`autoid.max_entries` සහ `autoid.max_entry` යන දෙකම භාවිත කළ හැකි අතර, ඒවා සමාන වේ.

`default_tenant_timeout` බලපාන්නේ `CREATE TENANT` හි පැහැදිලිව සීමාවක් නොදක්වා ඇති විට නිර්මාණ කාලීන ආකෘතියට පමණක් වන අතර, ක්‍රියාකාරී කාලීන දැඩි උපරිමයක් නොවේ.

## කළමනාකරණ අන්තය

- `GET /healthz`: සූදානම්කම් පරීක්ෂාවක් වන අතර `ok` ආපසු ලබා දෙයි.
- `GET /livez`: ජීවිත පරීක්ෂාවක් වන අතර `ok` ආපසු ලබා දෙයි.
- `GET /metrics`: Prometheus පෙළ ආකාරයේ දත්ත වන අතර, සම්බන්ධතා සංඛ්‍යාව, TSO ප්‍රමාදය, TiKV `slow_score`, CDC ප්‍රමාදය, ගාස්තුකරණ ලිවීම්, paging/bucket පසුබැසීම්, ලොක් විශ්ලේෂණය, Region නැවත උත්සාහ කිරීම් සහ පිටපත්කරණ ප්‍රමාද ඇතුළත් වේ. සම්බන්ධතා සංඛ්‍යාව සහ ඉල්ලීම් ගණන වැඩ කෝර් ප්‍රාණවත් ගණකවලින් ලබා ගන්නා බැවින්, ප්‍රශ්නයක් කළ පසු ඒවා වහාම වෙනස් වේ.

සෑම කළමනාකරණ අන්ත සම්බන්ධතාවක්ම ස්වාධීන කාර්යයක් තුළ සැකසේ. කියවීමේ ඉල්ලීම් හැඩතල සඳහා කාලසීමාවක් ඇති අතර, සමකාලීන සම්බන්ධතා සංඛ්‍යාවට උපරිම සීමාවක් ඇත. මන්දගාමී පාරිභෝගිකයන් `/metrics`, `/healthz` හෝ `/livez` අවහිර නොකරයි.

## ජාලය සහ කර්නලය

නිරීක්ෂකය `SO_REUSEPORT` සහ `TCP_DEFER_ACCEPT` සක්‍රිය කරන අතර, සම්බන්ධතා සඳහා keep-alive සහ හැකි තරම් `TCP_USER_TIMEOUT` සකසයි. `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` යන sysctl ස්වයංක්‍රීය සමතුලිත කිරීම් මත පමණක් රඳා පවතින අතර, `SO_RCVBUF` සීමා නොකරන බැවින් පිළිගැනීමේ කවුළුවේ ස්වයංක්‍රීය සමතුලිත කිරීම අවහිර නොවේ.
