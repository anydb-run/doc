# anydbd

`anydbd` એ anydb નું સર્વિસ ડેમન છે: તે `N` વર્કર કોર પર PostgreSQL લિસનર બાઇન્ડ કરે છે, જ્યારે અલગ Infra કોર catalog CDC, GC અને બિલિંગ સંભાળે છે, અને સાથે જ Prometheus મેનેજમેન્ટ એન્ડપોઇન્ટ પણ પૂરું પાડે છે.

તે એવા સિનારિયો માટે છે જ્યાં એકલા મશીન અથવા કન્ટેનરમાં મલ્ટિ-ટેનન્ટ PostgreSQL-સુસંગત સર્વિસ ચલાવવાની જરૂર હોય. દરેક વર્કર કોર પોતાનો `SO_REUSEPORT` લિસનર બાઇન્ડ કરે છે; કેન્દ્રીય શેડ્યુલર હોતો નથી; દરેક સેશન માત્ર એક જ કોરનું હોય છે.

વાસ્તવિક ક્લસ્ટર શરૂ કરવા માટે `server::run_topology` વપરાય છે: `anydb::run_topology` `N + 1` બાઇન્ડિંગ ટોપોલોજી (Infra કોર + વર્કર કોર) સ્થાપિત કરે છે, દરેક વર્કર કોર પોતાનો લિસનર બાઇન્ડ કરે છે, અને પહેલો વર્કર કોર સાથે મેનેજમેન્ટ એન્ડપોઇન્ટ પણ સંભાળે છે. `--mock` કન્ફિગરેશન હજુ પણ સિંગલ-થ્રેડેડ `serve` વપરે છે, જે નિર્ધારિત પરીક્ષણોને સીધી રીતે ચલાવવા માટે ઉપયોગી છે.

એકસાથે અનેક એન્જિન ફીચર સક્રિય કરવામાં આવે ત્યારે, એક જ વર્કર કોર PostgreSQL લિસનર બાઇન્ડ કરવા ઉપરાંત `EngineModuleSpi` ડિસ્ક્રિપ્ટર પ્રમાણે બાકીના એન્જિનો માટે ડિફોલ્ટ પોર્ટ પણ બાઇન્ડ કરે છે (MariaDB `3306`, Oracle `1521`, Valkey `6379`); તમામ પ્રોટોકોલ એક જ `hio` ઇવેન્ટ લૂપ શેર કરે છે. non-PostgreSQL એન્જિનોનું પ્રોટોકોલ હેન્ડલિંગ તેમની રૂપેર સર્વિસ crate દ્વારા પછી જોડવામાં આવશે; વર્તમાન એસેમ્બલી લિસનિંગ, વર્કર કોરની સંખ્યા અને ગ્રેસફુલ શટડાઉન માટે જવાબદાર છે.

`pg` ફીચર Wire સર્વિસ અને મેનેજમેન્ટ એન્ડપોઇન્ટ બંને સક્રિય કરે છે; માત્ર `mariadb`, `oracle` અથવા `valkey` સક્રિય કરવામાં આવે ત્યારે `serve` ફક્ત તે એન્જિનનો ડિફોલ્ટ પોર્ટ બાઇન્ડ કરે છે અને મેનેજમેન્ટ એન્ડપોઇન્ટ ઉપલબ્ધ રહેતું નથી. દરેક એકલ ફીચર સ્વતંતર રીતે કમ્પાઇલ થઈ શકે છે અને અનસંધિત પ્રોટોકોલ સ્ટેક ખેંચતું નથી.

## કસ્ટમ પ્લગઇન

`ServerApp` ડિફોલ્ટ રીતે વર્તમાન ફીચર દ્વારા સક્રિય તમામ બિલ્ટ-ઇન એક્સ્ટેન્શન લોડ કરે છે અને તેમના પર કસ્ટમ એક્સ્ટેન્શન પણ ઉમેરી શકાય છે. સ્ટેટલેસ પ્લગઇન `with_auto_plugin` દ્વારા શરૂઆતના સમયે સ્વચાલિત રીતે ઇન્સ્ટોલ થાય છે, જ્યારે `with_plugin` ફક્ત એક્સ્ટેન્શન રજિસ્ટર કરે છે અને `CREATE EXTENSION` ની રાહ જુએ છે:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "કસ્ટમ એક્સ્ટેન્શનનું ઉદાહરણ")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` વગેરે જેવા કોર-આંતરિક સ્ટેટ ધરાવતા પ્લગઇન માટે `with_plugin_factory` અથવા `with_auto_plugin_factory` વપરાય છે; ફેક્ટરી ક્લોઝર કોર વચ્ચે પાસ કરવામાં આવે છે, પ્લગઇન ઇન્સ્ટાન્સ પોતે `Send` હોવું જરૂરી નથી, અને દરેક વર્કર કોર તેની પુનઃરચના કરે છે:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

સંપૂર્ણ ઉદાહરણ માટે `examples/custom_plugin.rs` જુઓ.

જરૂરિયાત ન હોય એવા બિલ્ટ-ઇન એક્સ્ટેન્શન `Cargo.toml` માંથી કાઢી શકાય છે, જ્યારે જરૂરી એન્જિન ફીચર જાળવ્યા રહે છે:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` માંથી જે સક્રિય કરવામાં આવે છે, ફક્ત તે જ કમ્પાઇલમાં સામેલ થાય છે; સક્રિય ન કરાયેલા એક્સ્ટેન્શન અને તેમની નિર્ભરતાઓ બાઈનરીમાં પ્રવેશતી નથી.

## બિલ્ડ અને રન

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` પ્રોસેસ-આંતરિક નિર્ધારિત ક્લસ્ટર વપરે છે, જે વિકાસ અને ઇન્ટેગ્રેશન ટેસ્ટિંગ માટે યોગ્ય છે. આ પેરામીટર વિના તે `--pd-endpoint-li` વાંચે છે, PD મારફત keyspace પદ્ધર્શિત કરે છે, store શોધે છે અને વાસ્તવિક TiKV ક્લાયન્ટ સ્થાપિત કરે છે.

પ્રોસેસ બંધ કરવા માટે `SIGTERM` અથવા `SIGINT` વપરો: સર્વિસ નવા કનેક્શન સ્વીકારવાનું બંધ કરે છે, ખાલી કનેક્શન `FATAL 57P01` મેળવ્યા પછી બંધ કરવામાં આવે છે; હજુ સક્રિય સેશન મહત્તમ `--shutdown-grace-ms` સુધી રાહ જુએ છે, ટાઈમઆઉટ પછી એબોર્ટ ટોકન દ્વારા રોલબેક કરીને રિસોર્સ પાછા લેવામાં આવે છે.

`/metrics` પરનું `anydb_conn{state="active"|"idle"}` દરેક `ServerStat` માંથી લેવાય છે અને તે વર્તમાન સેશન અને પાર્ક કરેલા કનેક્શનની સંખ્યા દર્શાવે છે, સ્ટેટમેન્ટ એક્ઝિક્યુશનની ગણતરી નહીં.

## કમાન્ડ લાઈન

- `--config <PATH>`: `.nt` કન્ફિગરેશન ફાઇલ વાંચે છે.
- `--keyspace <NAME>`: API v2 keyspace નામ, ડિફોલ્ટ `anydb`.
- `--keyspace-id <24-BIT>`: સ્પષ્ટ keyspace ઓળખ.
- `--auto-create-keyspace <true|false>`: keyspace ગેરહાજર હોય ત્યારે PD API v2 મારફત તે બનાવવામાં આવે છે; ડિફોલ્ટ રીતે સક્રિય છે; સ્પષ્ટ `false` ડિફોલ્ટ મૂલ્યને ઓવરરાઇટ કરે છે.
- `--worker-core-cnt <N>`: SQL વર્કર કોરની સંખ્યા; ઉપરાંત 1 Infra કોર પણ છે.
- `--pin-cpu-li <0,2,4>`: સ્પષ્ટ CPU બાઈન્ડિંગ યાદી.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` સર્જન-કાળ માટેનું ટેમ્પલેટ; ડિફોલ્ટ `0` નો અર્થ કોઈ મર્યાદા નથી.
- `--tls-mode <disabled|allow|require>`: ટ્રાન્સમિશન સિક્યુરિટી મોડ; સ્પષ્ટ `disabled` સર્ટિફિકેટ જોડ દ્વારા `allow` માં બદલાતું નથી.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: સર્વરનું સર્ટિફિકેટ અને પ્રાઈવેટ કી.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: પ્લેઈનટেক્સ્ટ અને અલગ TLS લિસનિંગ સરનામું; બંને એકસાથે અસરકારક રહે છે.
- `--admin-listen <ADDR>`: મેનેજમેન્ટ એન્ડપોઇન્ટનું સરનામું, ડિફોલ્ટ `127.0.0.1:9187`.
- `--pg-port <PORT>`: લોકલ સોકેટ ફાઇલના નામમાં વપરાતો પોર્ટ.
- `--uds-dir <DIR>`: લોકલ સોકેટ ડિરેક્ટરી; સેટ કરવામાં આવે તો વધારાના `.s.PGSQL.<port>` પર પણ લિસન કરે છે.
- `--shutdown-grace-ms <MS>`: શટડાઉન ગ્રેસ પીરિયડ, ડિફોલ્ટ `30000`.
- `--grpc-compression <none|gzip>` તથા `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC કમ્પ્રેશન.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID કૅશ.
- `--pd-endpoint-li <A,B>`: કોમા-વિભાજિત PD સરનામું.
- `--mock`: પ્રોસેસ-આંતરિક નિર્ધારિત ક્લસ્ટર વપરે છે.

પ્રાથમિકતા સ્થિર રીતે આ પ્રમાણે છે: કમાન્ડ લાઇન > `.nt` ફાઇલ > અંતર્નિહિત ડિફૉલ્ટ.

## કૉન્ફિગરેશન ફાઇલ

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

`autoid.max_entries` અને `autoid.max_entry` બંને ઉપયોગમાં લઈ શકાય છે; બંને સમતુલ્ય છે.

`default_tenant_timeout` માત્ર `CREATE TENANT`માં સ્પષ્ટપણે મર્યાદા ન આપવામાં આવે ત્યારે બનાવાતા ટેનન્ટના ટેમ્પ્લેટને અસર કરે છે; તે રનટાઇમની કડક મહત્તમ મર્યાદા નથી.

## મેનેજમેન્ટ એન્ડપોઇન્ટ

- `GET /healthz`: તૈયારી ચકાસણી, `ok` પાછું આપે છે.
- `GET /livez`: જીવંતતા ચકાસણી, `ok` પાછું આપે છે.
- `GET /metrics`: Prometheus ટેક્સ્ટ, જેમાં કનેક્શન સંખ્યા, TSO વિલંબ, TiKV `slow_score`, CDC વિલંબ, બિલિંગ રાઇટ-અપ, paging/bucket રોલબૅક, લૉક રિઝોલ્યુશન, Region રિટ્રાય અને રેપ્લિકેશન વિલંબનો સમાવેશ થાય છે. કનેક્શન સંખ્યા અને અનુરોધ ગણતરી કાર્યકર્તા કોરના રિયલ-ટાઇમ કાઉન્ટરમાંથી મળે છે; ક્વેરી પછી તેઓ તરત જ બદલાઈ જાય છે.

દરેક મેનેજમેન્ટ એન્ડપોઇન્ટ કનેક્શનને અલગ ટાસ્કમાં સંભાળવામાં આવે છે. રીડ હેડર માટે ટાઇમઆઉટ અને સમકાલીન કનેક્શનની મહત્તમ સંખ્યા નક્કી છે; ધીમા ક્લાયન્ટ `/metrics`, `/healthz` અથવા `/livez`ને અવરોધતા નથી.

## નેટવર્ક અને કર્નેલ

લિસનરમાં `SO_REUSEPORT` અને `TCP_DEFER_ACCEPT` સક્રિય છે, તેમજ કનેક્શન માટે keep-alive અને શક્ય હોય તેટલી `TCP_USER_TIMEOUT` સેટ કરવામાં આવે છે. તે માત્ર `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` જેવા sysctlના સ્વચાલિત ટ્યુનિંગ પર નિર્ભર રહે છે, `SO_RCVBUF`ને મર્યાદિત કરતું નથી અને રિસીવ વિન્ડોના સ્વચાલિત ટ્યુનિંગને બંધ કરવાનું ટાળે છે.
