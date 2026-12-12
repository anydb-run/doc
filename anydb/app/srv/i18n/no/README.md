# anydbd

`anydbd` er anydb sin tjenestedaemon: Den binder PostgreSQL-lyttere til `N` arbeidskjerner, mens en dedikert Infra-kjerne håndterer katalog-CDC, GC og fakturering, og samtidig tilbyr en Prometheus-administrasjonssluttstilling.

Den er beregnet på scenarier der man trenger å kjøre en multi-tenant PostgreSQL-kompatibel tjeneste på én maskin eller i én containe. Hver arbeidskjerne binder sin egen `SO_REUSEPORT`-lytter; det finnes ingen sentral orkestrering. Hver økt tilhører nøyaktig én kjerne.

Oppstart i et reelt klaster går via `server::run_topology`: `anydb::run_topology` etablerer en `N + 1`-bindings-topologi (Infra-kjerne + arbeidskjerner). Hver arbeidskjerne binder sin egen lytter, og den første arbeidskjernen håndterer samtidig administrasjonssluttstillingen. `--mock`-konfigurasjonen bruker fortsatt enkelttrådet `serve` for deterministisk testing.

Når flere motoregenskaper aktiveres samtidig, binder samme arbeidskjerne, i tillegg til den PostgreSQL-lytteren, standardportene for de øvrige motorene i henhold til `EngineModuleSpi`-deskriptoren (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Alle protokollene deler den samme `hio`-hendelsesløkken. Protokollhåndtering for ikke-PostgreSQL-motorer kobles inn av de respektive tjenestecrates i senere fase; den aktuelle konfigurasjonen dekker lytting, antall arbeidskjerner og elegant nedstenging.

Egenskapen `pg` aktiverer både Wire-tjenesten og administrasjonssluttstillingen. Når bare `mariadb`, `oracle` eller `valkey` er aktivert, binder `serve` kun standardporten for den aktuelle motoren, og administrasjonssluttstillingen er utilgjengelig. Hver enkelt egenskap kan kompileres uavhengig uten å trekke inn unødvendige protokollstabler.

## Egendefinerte tillegg

`ServerApp` laster som standard alle innebygde utvidelser som er aktivert av den gjeldende egenskapen, og man kan legge egendefinerte utvidelser ovenpå. Tilstandsrike tillegg installeres automatisk ved oppstart med `with_auto_plugin`, mens `with_plugin` bare registrerer utvidelsen og venter på `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Eksempel på egendefinert utvidelse")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Tillegg som inneholder kjernetilstand som `Rc` og `Cell`, bruker `with_plugin_factory` eller `with_auto_plugin_factory`. Fabrikk-closuren overføres mellom kjerner; selve tilleggsinstansen krever ikke `Send` og gjenopprettes for hver arbeidskjerne:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Se `examples/custom_plugin.rs` for fullstendig eksempel.

Innebygde utvidelser som ikke trengs kan kuttes i `Cargo.toml` mens de nødvendige motoregenskapene beholdes:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kun de av `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` og `hstore` som er aktivert, kompileres med; deaktiverte utvidelser og deres avhengigheter tas ikke med i binærfilen.

## Bygging og kjøring

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` bruker et in-prosess deterministisk klaster, egnet for utvikling og integrasjonstesting. Uten denne parameteren leses `--pd-endpoint-li`, keyspaceen slås opp via PD, store-ne oppdages og en reell TiKV-klient etableres.

For å stoppe prosessen bruker man `SIGTERM` eller `SIGINT`: Tjenesten slutter å akseptere nye tilkoblinger, inaktive tilkoblinger lukkes etter mottatt `FATAL 57P01`; aktive økter ventes i opptil `--shutdown-grace-ms`, og ved timeout tilbakestilles de via avbrytingstoken og ressursene gjenvinnes.

`anydb_conn{state="active"|"idle"}` på `/metrics` hentes fra hver `ServerStat` og gjenspeiler antallet gjeldende økter og parkerte tilkoblinger, ikke antall utførte setninger.

## Kommandolinje

- `--config <PATH>`: Lese `.nt`-konfigurasjonsfil.
- `--keyspace <NAME>`: Keyspace-navn for API v2, standard `anydb`.
- `--keyspace-id <24-BIT>`: Eksplisitt keyspace-identifikator.
- `--auto-create-keyspace <true|false>`: Opprett keyspace via PD API v2 ved manglende keyspace; standard er aktivert. Eksplisitt `false` overskrider standardverdien.
- `--worker-core-cnt <N>`: Antall SQL-arbeidskjerner; i tillegg kommer én Infra-kjerne.
- `--pin-cpu-li <0,2,4>`: Eksplisitt liste over CPU-er å binde til.
- `--default-tenant-timeout <MS>`: Standardmal for opprettelsestid for `CREATE TENANT`; standard `0` betyr ubegrenset.
- `--tls-mode <disabled|allow|require>`: Sikkerhetsmodus for overføring; eksplisitt `disabled` overskrives ikke til `allow` av sertifikattegn par.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Serversertifikat og privat nøkkel.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Adresser for klartekst- og separat TLS-lytting; begge er aktive samtidig.
- `--admin-listen <ADDR>`: Adresse for administrasjonssluttstillingen, standard `127.0.0.1:9187`.
- `--pg-port <PORT>`: Porten i navnet på den lokale sokkelfilen.
- `--uds-dir <DIR>`: Katalog for lokale sokler; ved angivelse lyttes det i tillegg på `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Tidsfrist for nedstenging, standard `30000`.
- `--grpc-compression <none|gzip>` samt `--grpc-gzip-level`, `--grpc-compress-min-byte` og `--grpc-max-decode-byte`: TiKV gRPC-komprimering.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` og `--autoid-ttl-ms`: AutoID-mellomlager.
- `--pd-endpoint-li <A,B>`: Kommaadskilte PD-adresser.
- `--mock`: Bruk et in-prosess deterministisk klaster.

Prioriteten er fast: kommandolinje > `.nt`-fil > innebygd standard.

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

`autoid.max_entries` og `autoid.max_entry` kan begge brukes; de er likeverdige.

`default_tenant_timeout` påvirker bare opprettelsessmaleren når `CREATE TENANT` ikke uttrykkelig angir en grenseverdi, og er ikke en hard øvre grense under kjøring.

## Administrasjonsgrensesnitt

- `GET /healthz`: klarhetskontroll, returnerer `ok`.
- `GET /livez`: levedyktighetskontroll, returnerer `ok`.
- `GET /metrics`: Prometheus-tekst som inneholder antall tilkoblinger, TSO-forsinkelse, TiKV `slow_score`, CDC-forsinkelse, faktureringsoppdatering, paging/bucket-tilbakefall, låsoppløsning, Region-omprøving og replikeringsforsinkelse. Antall tilkoblinger og forespørselsantall kommer fra sanntidstellere i arbeidskjernene og endres umiddelbart etter forespørselen.

Hver administrasjonstilkobling behandles i en egen oppgave. Lesing av forespørselshoder har en tidsavbruddsgrense, antall samtidige tilkoblinger er begrenset, og langsomme klienter blokkerer ikke `/metrics`, `/healthz` eller `/livez`.

## Nettverk og kjerne

Lyskjeren aktiverer `SO_REUSEPORT` og `TCP_DEFER_ACCEPT`, og konfigurerer keep-alive samt best-effort `TCP_USER_TIMEOUT` for tilkodingene. Den benytter kun autojusteringen av sysctl-verdiene `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, begrenser ikke `SO_RCVBUF` og unngår dermed å deaktivere autojustering av mottaksvinduet.
