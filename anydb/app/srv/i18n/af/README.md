# anydbd

`anydbd` is die dienswagterproses van anydb: dit bind PostgreSQL-luisteraars aan `N` werkkerns, terwyl 'n afsonderlike Infra-kern catalog CDC, GC en fakturering dra, en terselfdertyd die Prometheus-bestuurspunt verskaf.

Dis gemik op scenario's waar veelhuurder PostgreSQL-versoenbare dienste op 'n enkele masjien of binne 'n houer moet loop. Elke werkkern bind aan sy eie `SO_REUSEPORT`-luisteraar, sonder sentrale skedulering; elke sessie behoort aan slegs een kern.

'n Werklike kluster begin via `server::run_topology`: `anydb::run_topology` bou 'n `N + 1`-bindingstopologie (Infra-kern + werkkerns), elke werkkern bind aan sy eie luisteraar, en die eerste werkkern dra terselfdertyd die bestuurspunt. Die `--mock`-konfigurasie gebruik steeds die enkelvoudige `serve`, sodat deterministiese toetse dit direk kan aandryf.

Wanneer verskeie enjin-kenmerke gelyktydig geaktiveer word, bind dieselfde werkkern, benewens die PostgreSQL-luisteraar, ook die standaardpoorte vir die oorblywende enjins volgens die `EngineModuleSpi`-beskrywer (MariaDB `3306`, Oracle `1521`, Valkey `6379`), en alle protokolle deel dieselfde `hio`-gebeurtenislus. Protokolhantering vir nie-PostgreSQL-enjins word later deur die onderskeie diens-crates bygeskakel; die huidige samestelling hanteer luistering, die aantal werkkerns en grasieuse afsluiting.

Die `pg`-kenmerk aktiveer sowel die Wire-diens as die bestuurspunt; wanneer slegs `mariadb`, `oracle` of `valkey` geaktiveer word, bind `serve` slegs die standaardpoort van die betrokke enjin en is die bestuurspunt nie beskikbaar nie. Elke enkele kenmerk kan onafhanklik gekompileer word sonder om onverwante protokolstapels in te sleep.

## Pasgemaakte inproppe

`ServerApp` laai standaard al die ingeboude uitbreidings wat deur die huidige kenmerke geaktiveer word, en pasgemaakte uitbreidings kan daarby gevoeg word. Toestandlose inproppe word deur `with_auto_plugin` outomaties tydens opstart geïnstalleer, terwyl `with_plugin` slegs die uitbreiding registreer en op `CREATE EXTENSION` wag:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Voorbeeld van 'n pasgemaakte uitbreiding")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Inproppe wat kerninterne toestande soos `Rc` en `Cell` hou, gebruik `with_plugin_factory` of `with_auto_plugin_factory`; die fabrieksluiting word tussen kerns oorgedra, en die inprop-instantie self hoef nie `Send` te wees nie, want elke werkkern bou dit weer op:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

'n Volledige voorbeeld is in `examples/custom_plugin.rs` te sien.

Onnodige ingeboude uitbreidings kan in `Cargo.toml` weggelaat word, terwyl die benodigde enjin-kenmerke behou word:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Slegs die uitbreidings wat uit `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` en `hstore` geaktiveer is, word ingesluit; nie-geaktiveerde uitbreidings en hul afhanklikhede beland nie in die binêre lêer nie.

## Bou en uitvoer

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` gebruik 'n deterministiese kluster binne die proses en is geskik vir ontwikkeling en integrasietoetse. Sonder hierdie parameter word `--pd-endpoint-li` gelees, waarna PD die keyspace ontleed, die store ontdek en 'n werklike TiKV-kliënt bou.

Stop die proses met `SIGTERM` of `SIGINT`: die diens stop om nuwe verbindings te aanvaar, en ledige verbindings word gesluit nadat hulle `FATAL 57P01` ontvang het; sessies wat nog aktief is, wag hoogstens `--shutdown-grace-ms`, en na die tydsverloop word hulle deur die kansellasietoken teruggerol en vrygestel.

Die `anydb_conn{state="active"|"idle"}` op `/metrics` kom uit elke `ServerStat` en weerspieël die huidige sessies en geparkeerde verbindings, nie die telling van uitgevoerde stellings nie.

## Opdragreël

- `--config <PATH>`: Lees die `.nt`-konfigurasielêer.
- `--keyspace <NAME>`: API v2-keyspace-naam, standaard `anydb`.
- `--keyspace-id <24-BIT>`: 'n Eksplisiete keyspace-identifiseerder.
- `--auto-create-keyspace <true|false>`: Skep die keyspace via PD API v2 wanneer dit ontbreek, standaard aangeskakel; 'n eksplisiete `false` skryf die standaardwaarde oor.
- `--worker-core-cnt <N>`: Aantal SQL-werkkerns; daar is ook 1 Infra-kern.
- `--pin-cpu-li <0,2,4>`: Eksplisiete lys van CPU-bindings.
- `--default-tenant-timeout <MS>`: Die skeppingstydsjabloon vir `CREATE TENANT`; die standaard `0` beteken geen beperking nie.
- `--tls-mode <disabled|allow|require>`: Oordragveiligheidsmodus; 'n eksplisiete `disabled` word nie deur die sertifikaatpaar na `allow` herskryf nie.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Die bediener se sertifikaat en private sleutel.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Luisteradresse vir gewone teks en afsonderlike TLS; albei is gelyktydig aktief.
- `--admin-listen <ADDR>`: Die bestuurspuntadres, standaard `127.0.0.1:9187`.
- `--pg-port <PORT>`: Die poort in die naam van die plaaslike socketlêer.
- `--uds-dir <DIR>`: Die gids vir plaaslike sockets; wanneer dit ingestel is, word daar ook na `.s.PGSQL.<port>` geluister.
- `--shutdown-grace-ms <MS>`: Grasieperiode vir afsluiting, standaard `30000`.
- `--grpc-compression <none|gzip>` en `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC-kompressie.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID-kas.
- `--pd-endpoint-li <A,B>`: Deur komma's geskeide PD-adresse.
- `--mock`: Gebruik 'n deterministiese kluster binne die proses.

Die prioriteit is vasgestel as: opdragreël > `.nt`-lêer > ingeboude verstek.

## Konfigurasielêer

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

`autoid.max_entries` en `autoid.max_entry` is albei beskikbaar en is ekwivalent.

`default_tenant_timeout` beïnvloed slegs die skeppingsmal wanneer `CREATE TENANT` nie uitdruklik 'n limiet opgee nie; dit is nie 'n harde limiet tydens uitvoering nie.

## Bestuurskant

- `GET /healthz`: gereedheidskontrole, gee `ok` terug.
- `GET /livez`: lewenskontrole, gee `ok` terug.
- `GET /metrics`: Prometheus-tekst, insluitend aantal verbindings, TSO-vertraging, TiKV se `slow_score`, CDC-vertraging, faktureringsopskrywing, paging/bucket-terugval, slotontleding, Region-hernierings en replikasievertraging. Die aantal verbindings en versoektellings kom van werkkerne se werklike-telers en verander onmiddellik ná die navraag.

Elke bestuurskantverbinding word in 'n onafhanklike taak verwerk; leesversoekkoppe het 'n tydperklimiet, en die aantal gelyktydige verbindings is beperk. Stadige kliënte sal `/metrics`, `/healthz` of `/livez` nie blokkeer nie.

## Netwerk en kern

Die aanhoorder skakel `SO_REUSEPORT` en `TCP_DEFER_ACCEPT` in en stel keep-alive asook 'n best-moes `TCP_USER_TIMEOUT` vir verbindings in. Dit staat slegs op outomatiese sysctl-aanpassing van `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, beperk nie `SO_RCVBUF` nie, om te voorkom dat outomatiese aanpassing van die ontvangsvenster afgeskakel word.
