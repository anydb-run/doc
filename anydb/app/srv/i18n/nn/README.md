# anydbd

`anydbd` er tenarvaktaren for anydb: Han bind PostgreSQL-lyttaren til `N` arbeidskjernar, medan ein eigen Infra-kjerne handsamar catalog CDC, GC og fakturering, og samstundes stiller til rådvelde Prometheus-administrasjonssluttpunktet.

Han er meint for scenario der ein treng å køyre fleirbrukar-tenester kompatible med PostgreSQL på éin maskin eller i ein container. Kvar arbeidskjerne bind sin eigen `SO_REUSEPORT`-lyttar, utan sentral styring; kvar økt høyrer berre til éin kjerne.

I eit verkeleg klaster startar oppstarten via `server::run_topology`: `anydb::run_topology` opprettar ein `N + 1`-bindings-topologi (Infra-kjerne + arbeidskjernar). Kvar arbeidskjerne bind sin eigen lyttar, og den første arbeidskjerna tek òg imot administrasjonssluttpunktet. Konfigurasjonen `--mock` køyrer framleis ein eintråda `serve`, slik at deterministiske testar kan styre han direkte.

Når fleire motoreigenskapar er aktiverte samstundes, vil den same arbeidskjerna, i tillegg til å binde PostgreSQL-lyttaren, òg binde standardportar for dei andre motorene i samsvar med `EngineModuleSpi`-deskriptoren (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Alle protokollane deler den same `hio`-hendingsslynga. Protokollhandsaminga for motorar som ikkje er PostgreSQL, blir kople inn seinare av dei respektive tenestecrate-ane; den noverande samansetjinga handterer lytting, talet på arbeidskjernar og elegant nedstenging.

Eigenskapen `pg` aktiverer både Wire-tenesta og administrasjonssluttpunktet. Når berre `mariadb`, `oracle` eller `valkey` er aktivert, binder `serve` berre standardporten til den aktuelle motoren, og administrasjonssluttpunktet er ikkje tilgjengeleg. Kvar enkelt eigenskap kan kompilerast uavhengig, utan å trekkje inn unødvendige protokollstaplar.

## Eigne tillegg

`ServerApp` lastar som standard alle dei innebygde utvidingane som er aktiverte for den gjeldande eigenskapen, og kan leggje eigne utvidingar ovanpå. Tilstandslause tillegg blir installerte automatisk ved oppstart med `with_auto_plugin`, medan `with_plugin` berre registrerer utvidinga og ventar på `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Døme på eiga utviding")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Tillegg som inneheld tilstand innanfor kjerna, til dømes med `Rc` eller `Cell`, bruker `with_plugin_factory` eller `with_auto_plugin_factory`. Fabrikk-lambdaen blir overført mellom kjernar, og sjølve tilleggsinstansen treng ikkje vere `Send`; kvar arbeidskjerne byggjer han på nytt:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Fullstendig døme finst i `examples/custom_plugin.rs`.

Innebygde utvidingar ein ikkje treng, kan fjernast i `Cargo.toml`, medan dei nødvendige motoreigenskapane blir haldne att:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Berre dei av `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` og `hstore` som er aktiverte, blir kompilerte inn. Utvidingar som ikkje er aktiverte, og avhengnadane deira, kjem ikkje med i binærfila.

## Bygg og køyr

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` nyttar eit deterministisk klaster inne i prosessen, noko som eignar seg til utvikling og integrasjonstestar. Utan dette parameteren les han `--pd-endpoint-li`, og bruker PD til å analysere keyspace, oppdage store og opprette ein verkeleg TiKV-klient.

Stopp prosessen med `SIGTERM` eller `SIGINT`: Tenesta sluttar å ta imot nye tilkoplingar, og ledige tilkoplingar blir lukka etter å ha fått `FATAL 57P01`; økter som framleis er aktive, ventar i høgst `--shutdown-grace-ms`. Dersom tidsfristen blir overskriden, blir dei rulla tilbake med ein avbrotstoken og resursane frigjorde.

`anydb_conn{state="active"|"idle"}` på `/metrics` kjem frå kvar `ServerStat` og viser talet på noverande økter og ventande tilkoplingar, ikkje talet på utførte setningar.

## Kommandolinje

- `--config <PATH>`: Les konfigurasjonsfilen `.nt`.
- `--keyspace <NAME>`: Namnet på keyspace for API v2, standard `anydb`.
- `--keyspace-id <24-BIT>`: Eksplisitt keyspace-identifikator.
- `--auto-create-keyspace <true|false>`: Opprett keyspace via PD API v2 dersom det manglar, som standard aktivert; eksplisitt `false` overskriv standardverdien.
- `--worker-core-cnt <N>`: Talet på SQL-arbeidskjernar; i tillegg kjem éin Infra-kjerne.
- `--pin-cpu-li <0,2,4>`: Eksplisitt liste over CPU-bindingspunkt.
- `--default-tenant-timeout <MS>`: Tidsfristmal for `CREATE TENANT`, standard `0` som tyder ubegrensa.
- `--tls-mode <disabled|allow|require>`: Sikkerheitsmodus for overføring; eksplisitt `disabled` blir ikkje endra til `allow` av sertifikatteikn.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Sertifikat og privat nøkkel for tenestaren.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Adresser for lytting med klartekst og separat TLS; begge kan vere aktive samstundes.
- `--admin-listen <ADDR>`: Adressa for administrasjonssluttpunktet, standard `127.0.0.1:9187`.
- `--pg-port <PORT>`: Porten i namnet på den lokale sokkelfila.
- `--uds-dir <DIR>`: Katalog for lokale soklar; dersom han er sett, blir det òg lytta på `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Tidsfrist for elegant nedstenging, standard `30000`.
- `--grpc-compression <none|gzip>` og `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC-komprimering.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID-cache.
- `--pd-endpoint-li <A,B>`: PD-adresser skilde med komma.
- `--mock`: Bruk eit deterministisk klaster inne i prosessen.

Prioriteten er fastsett slik: kommandolinje > `.nt`-fil > innebygd standard.

## Konfigurasjonsfil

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

Både `autoid.max_entries` og `autoid.max_entry` kan brukast, og dei er likeverdige.

`default_tenant_timeout` påverkar berre opprettingssjablongen når `CREATE TENANT` ikkje uttrykkeleg oppgjev ein grense, og er ikkje ein hard øvre grense under køyring.

## Administrasjonsside

- `GET /healthz`: klarleikskontroll, returnerer `ok`.
- `GET /livez`: levekontroll, returnerer `ok`.
- `GET /metrics`: Prometheus-tekst som inneheld talet på tilkoplingar, TSO-forsinking, TiKV `slow_score`, CDC-forsinking, faktureringsoppdateringar, tilbakeslag for paging/bucket, låseoppløysing, Region-omforsøk og replikeringsforsinking. Talet på tilkoplingar og førespurnader kjem frå sanntidstelljarar i arbeidskjernene og endrar seg straks etter førespurnaden.

Kvar tilkopling til administrasjonssida blir handsama i ei eiga oppgåve, lesing av førespurnadshovudet har tidsavgrensing, talet på samtidige er avgrensa, og trege klientar blokkerer ikkje `/metrics`, `/healthz` eller `/livez`.

## Nettverk og kjerne

Lyttaren slår på `SO_REUSEPORT` og `TCP_DEFER_ACCEPT`, og set keep-alive og best mogleg `TCP_USER_TIMEOUT` for tilkoplingane. Han nyttar berre sysctl-autotuninga for `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, og avgrensar ikkje `SO_RCVBUF`, for å unngå å slå av autotuninga av mottaksvindauget.
