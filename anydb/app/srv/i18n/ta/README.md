# anydbd

`anydbd`  என்பது anydb-இன் சர்வர் டேமன்: `N` வேலை அணுக்களில் PostgreSQL லிஸ்ட்னர்களைப் பிணைக்கிறது; catalog CDC, GC மற்றும் கட்டணக்கணிப்பை ஒரு தனி Infra அணு ஏற்கிறது; அதே நேரத்தில் Prometheus மேலாண்மை முனையத்தையும் வழங்குகிறது.

இது ஒற்றை எந்திரம் அல்லது கான்டெய்னரில் பல-தீனன் PostgreSQL இணக்க சேவையை இயக்க வேண்டிய சூழல்களுக்கானது. ஒவ்வொரு வேலை அணுவும் தனது `SO_REUSEPORT` லிஸ்ட்னரைப் பிணைக்கிறது; மையப்படுத்தப்பட்ட ஸ்கெட்யூலிங் இல்லை; ஒவ்வொரு செயலியும் ஒரு அணுவுக்கு மட்டுமே சொந்தமானது.

உண்மையான க்ளஸ்டர் தொடக்கம் `server::run_topology` வழியாகச் செல்கிறது: `anydb::run_topology` மூலம் `N + 1` பிணைப்பு டோபாலஜி (Infra அணு + வேலை அணுக்கள்) உருவாக்கப்படுகிறது; ஒவ்வொரு வேலை அணுவும் தனது லிஸ்ட்னரைப் பிணைக்கிறது; முதல் வேலை அணு மேலாண்மை முனையத்தையும் ஏற்கிறது. `--mock` அமைப்பு இன்னும் ஒற்றை-ஸ்ரெட் `serve` வழியாகச் செல்கிறது; தீர்மானிப்பு சோதனைகளை நேரடியாக இயக்க உதவுகிறது.

பல இன்ஜின் அம்சங்கள் ஒரே நேரத்தில் இயக்கப்படும்போது, ஒரே வேலை அணு PostgreSQL லிஸ்ட்னரைப் பிணைப்பதோடு, `EngineModuleSpi` விவரணியின்படி மற்ற இன்ஜின்களுக்கான முன்னணு port-களையும் பிணைக்கிறது (MariaDB `3306`, Oracle `1521`, Valkey `6379`); அனைத்து புரோட்டோகால்களும் ஒரே `hio` நிகழ்வு-சுழற்சியைப் பகிர்ந்துகொள்கின்றன. PostgreSQL அல்லாத இன்ஜின்களின் புரோட்டோகால் செயலாக்கம் அவற்றின் சொந்த சேவை crate-களால் பின்னர் இணைக்கப்படும்; தற்போதைய அமைப்பு லிஸ்ட்னிங், வேலை அணுக்களின் எண்ணிக்கை மற்றும் மென்மையான நிறுத்தத்தைக் கவனிக்கிறது.

`pg` அம்சம் Wire சேவையையும் மேலாண்மை முனையத்தையும் ஒரே நேரத்தில் இயக்குகிறது; `mariadb`, `oracle` அல்லது `valkey` மட்டும் இயக்கப்படும்போது, `serve` தொடர்புடைய இன்ஜினின் முன்னணு port-ஐ மட்டுமே பிணைக்கிறது, மேலாண்மை முனையம் கிடைக்காது. ஒவ்வொரு தனி அம்சமும் தனியாகக் கட்டப்படலாம், தொடர்பில்லாத புரோட்டோகால் ஸ்டாக்குகளை இழுக்காது.

## தனிப்பயனாக்கப்பட்ட plugin-கள்

`ServerApp` இயல்பாகத் தற்போதைய அம்சத்தில் இயக்கப்படும் அனைத்து உள்ளமைந்த விரிவாக்கங்களையும் ஏற்கிறது, மேலும் அவற்றின் மீது தனிப்பயனாக்கப்பட்ட விரிவாக்கங்களைச் சேர்க்கலாம். நிலை இல்லாத plugin-களை `with_auto_plugin` தொடக்க நேரத்தில் தானாக நிறுவுகிறது; `with_plugin` விரிவாக்கத்தைப் பதிவு செய்து `CREATE EXTENSION`-க்காகக் காத்திருக்கிறது:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "தனிப்பயனாக்கப்பட்ட விரிவாக்க எடுத்துக்காட்டு")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` போன்ற அணு-உள்ள நிலைகளைக் கொண்ட plugin-களுக்கு `with_plugin_factory` அல்லது `with_auto_plugin_factory`-ஐப் பயன்படுத்தவும்; factory closure-கள் அணுக்களுக்கு இடையே கடத்தப்படுகின்றன; plugin instance-கள் `Send`-ஐத் தேவைப்படுவதில்லை; ஒவ்வொரு வேலை அணுவும் அவற்றை மீண்டும் உருவாக்குகிறது:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

முழு எடுத்துக்காட்டுக்கு `examples/custom_plugin.rs`-ஐப் பார்க்கவும்.

தேவையற்ற உள்ளமைந்த விரிவாக்கங்களை `Cargo.toml`-ல் நீக்குவதோடு, தேவையான இன்ஜின் அம்சங்களையும் தக்கவைத்துக்கொள்ளலாம்:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` ஆகியவற்றில் எவை இயக்கப்படுகின்றனவோ அவற்றை மட்டுமே கட்டவும்; இயக்கப்படாத விரிவாக்கங்களும் அவற்றின் சார்புகளும் binary-க்குள் சேர்க்கப்படாது.

## கட்டமைத்தல் மற்றும் இயக்கம்

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` in-process தீர்மானிப்பான் க்ளஸ்டரைப் பயன்படுத்துகிறது; உருவாக்கம் மற்றும் ஒருங்கிணைப்பு சோதனைகளுக்கு ஏற்றது. இந்த அளவுமதிப்பு இல்லாதபோது `--pd-endpoint-li`-ஐப் படிக்கிறது, PD வழியாக keyspace-ஐப் பிரித்து, store-களைக் கண்டறிந்து உண்மையான TiKV client-ஐ உருவாக்குகிறது.

செயல்முறையை நிறுத்த `SIGTERM` அல்லது `SIGINT`-ஐப் பயன்படுத்தவும்: சேவை புதிய இணைப்புகளை ஏற்க நிறுத்துகிறது; idle இணைப்புகள் `FATAL 57P01`-ஐப் பெற்ற பிறகு மூடப்படுகின்றன; இன்னும் செயலில் உள்ள session-கள் அதிகபட்சம் `--shutdown-grace-ms` வரை காத்திருக்கும்; காலம் கடந்த பிறகு நிறுத்தல் token மூலம் rollback செய்து மீட்கப்படும்.

`/metrics`-இன் `anydb_conn{state="active"|"idle"}` ஒவ்வொரு `ServerStat`-லிருந்தும் பெறப்படுகிறது; தற்போதைய session-கள் மற்றும் நிறுத்தப்பட்ட இணைப்புகளின் எண்ணிக்கையைப் பிரதிபலிக்கிறது, statement execution count-ஐ அல்ல.

## கட்டளை வரி

- `--config <PATH>`: `.nt` அமைப்பு கோப்பைப் படிக்கிறது.
- `--keyspace <NAME>`: API v2 keyspace பெயர்; இயல்புநிலை `anydb`.
- `--keyspace-id <24-BIT>`: வெளிப்படையான keyspace அடையாளம்.
- `--auto-create-keyspace <true|false>`: keyspace இல்லாதபோது PD API v2 வழியாக உருவாக்கப்படும்; இயல்புநிலை இயக்கப்பட்டது; வெளிப்படையான `false` இயல்புநிலை மதிப்பை மாற்றும்.
- `--worker-core-cnt <N>`: SQL வேலை அணுக்களின் எண்ணிக்கை; மேலும் 1 Infra அணு உள்ளது.
- `--pin-cpu-li <0,2,4>`: வெளிப்படையான CPU பிணைப்புப் பட்டியல்.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` உருவாக்கக் காலத்திற்கான மாதிரி; இயல்புநிலை `0` எல்லை இல்லை என்பதைக் குறிக்கிறது.
- `--tls-mode <disabled|allow|require>`: பரிமாற்ற பாதுகாப்பு முறை; வெளிப்படையான `disabled` சான்று ஜோடிகளால் `allow`-ஆக மாற்றப்படாது.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: சர்வர் சான்று மற்றும் தனியார் சாவி.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: plain மற்றும் தனி TLS லிஸ்ட்னேஷன் முகவரிகள்; இரண்டும் ஒரே நேரத்தில் செயல்படும்.
- `--admin-listen <ADDR>`: மேலாண்மை முனைய முகவரி; இயல்புநிலை `127.0.0.1:9187`.
- `--pg-port <PORT>`: local socket கோல்பெயரில் port.
- `--uds-dir <DIR>`: உள்ளூர் socket நிரல்; அமைக்கப்பட்ட பிறகு `.s.PGSQL.<port>`-ஐ கூடுதலாக லிஸ்ட்ன் செய்யும்.
- `--shutdown-grace-ms <MS>`: நிறுத்தல் grace period; இயல்புநிலை `30000`.
- `--grpc-compression <none|gzip>` மற்றும் `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC compression.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID cache.
- `--pd-endpoint-li <A,B>`: காமா-பிரித்த PD முகவரிகள்.
- `--mock`: in-process தீர்மானிப்பான் க்ளஸ்டரைப் பயன்படுத்துகிறது.

முன்னுரிமை நிலையாக: கமாண்ட் லைன் > `.nt` கோப்பு > உள்ளமைந்த இயல்புநிலை.

## கான்பிகரேஷன் கோப்பு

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

`autoid.max_entries` மற்றும் `autoid.max_entry` இரண்டும் பயன்படுத்தக்கூடியவை; அவை சமமானவை.

`default_tenant_timeout` என்பது `CREATE TENANT`-இல் வரம்பு தெளிவாகக் குறிப்பிடப்படாதபோது உருவாக்கக் காலத்தின் வார்ப்புருவை மட்டுமே பாதிக்கும்; இது இயக்க நேரத்தில் செயல்படும் கடுமையான மேல்வரம்பு அல்ல.

## நிர்வாக இடைமுகம்

- `GET /healthz`: தயார்நிலைச் சரிபார்ப்பு; `ok` திருப்பித் தரும்.
- `GET /livez`: உயிர்நிலைச் சரிபார்ப்பு; `ok` திருப்பித் தரும்.
- `GET /metrics`: Prometheus உரை வடிவம்; இணைப்பு எண்ணிக்கை, TSO தாமதம், TiKV `slow_score`, CDC தாமதம், கட்டண எழுதுதல், paging/bucket பின்னடைவு, பூட்டுப் பகுப்பாய்வு, Region மறுமுயற்சி, நகலெடுத்தல் தாமதம் ஆகியவற்றை உள்ளடக்கும். இணைப்பு எண்ணிக்கையும் கோரிக்கை எண்ணிக்கையும் பணி கருக்களின் நிகழ்நேர எண்ணிகளிலிருந்து பெறப்படுவதால், கேள்வி எடுக்கப்பட்டவுடன் உடனடியாக மாறும்.

ஒவ்வொரு நிர்வாக இடைமுக இணைப்பும் தனித்தனிப் பணியில் செயலாக்கப்படும்; வாசிப்புத் தலைப்புகளுக்கு காலவரையும், ஒரே நேர இணைப்புகளுக்கு மேல்வரம்பும் உள்ளது; மெதுவாகச் செயல்படும் வாடிக்கையாளர்கள் `/metrics`, `/healthz` அல்லது `/livez` ஆகியவற்றைத் தடுத்து நிறுத்த மாட்டார்கள்.

## நெட்வொர்க் மற்றும் கருவி

கேட்பானில் `SO_REUSEPORT` மற்றும் `TCP_DEFER_ACCEPT` இயக்கப்பட்டுள்ளன; மேலும் இணைப்புகளுக்கு keep-alive மற்றும் முழுமுயற்சி `TCP_USER_TIMEOUT` அமைக்கப்பட்டுள்ளது. `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` ஆகியவற்றின் sysctl தானியங்கிச் சீரமைப்பை மட்டுமே நம்புகிறது; `SO_RCVBUF`-ஐ கட்டுப்படுத்தாமல், ஏற்புச் சாளரத் தானியங்கிச் சீரமைப்பை முடக்காமல் வைக்கிறது.
