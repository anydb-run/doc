# anydbd

`anydbd` er anydb's service-dæmon: Den binder PostgreSQL-lyttes til `N` arbejdscores, lader en separat Infra-core håndtere catalog CDC, GC og fakturering, og tilbyder samtidig Prometheus-administrationssnittet.

Den er beregnet til scenarier, hvor man skal køre PostgreSQL-kompatible tjenester med flere lejere på én maskine eller i en container. Hver arbejdscore binder sin egen `SO_REUSEPORT`-lyttes, og der findes ingen central koordinering; hver session tilhører kun én core.

Opstart i et rigtigt cluster forløber via `server::run_topology`: `anydb::run_topology` opretter en `N + 1`-bindings-topologi (Infra-core + arbejdscores), hvor hver arbejdscore binder sin egen lyttes, og den første arbejdscore samtidig håndterer administrationssnittet. Konfigurationen `--mock` kører stadig med en enkelttrådet `serve`, så deterministiske tests kan styre den direkte.

Når flere motoregenskaber aktiveres samtidig, binder den samme arbejdscore ud over PostgreSQL-lytteren også standardporte for de øvrige motorer ifølge `EngineModuleSpi`-deskriptoren (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Alle protokoller deler den samme `hio`-eventloop. Behandlingen af protokoller for ikke-PostgreSQL-motorer tilsluttes senere af deres respektive service-crates; den aktuelle opsætning håndterer lytning, antallet af arbejdscores og elegant nedlukning.

Egenskaben `pg` aktiverer både Wire-tjenesten og administrationssnittet. Når kun `mariadb`, `oracle` eller `valkey` aktiveres, binder `serve` kun den pågældende motors standardport, og administrationssnittet er ikke tilgængeligt. Hver enkelt egenskab kan kompileres uafhængigt uden at trække irrelevante protokollstakke ind.

## Brugerdefinerede plugins

`ServerApp` indlæser som standard alle indbyggede udvidelser, der aktiveres af den aktuelle egenskab, og kan ovenpå dem tilføje brugerdefinerede udvidelser. Tilstandsløse plugins installeres automatisk ved opstart med `with_auto_plugin`, mens `with_plugin` kun registrerer udvidelsen og venter på `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Eksempel på brugerdefineret udvidelse")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugins, der indeholder tilstand inden for en core såsom `Rc` eller `Cell`, bruger `with_plugin_factory` eller `with_auto_plugin_factory`. Fabrikslukningen overføres på tværs af cores, og selve plugininstansen behøver ikke at opfylde `Send`; den genopbygges af hver arbejdscore:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Et komplet eksempel findes i `examples/custom_plugin.rs`.

Unødvendige indbyggede udvidelser kan fjernes i `Cargo.toml`, mens de nødvendige motoregenskaber bevares:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kun de af `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` og `hstore`, der aktiveres, inkluderes; ikke-aktiverede udvidelser og deres afhængigheder medtages ikke i binæren.

## Bygning og kørsel

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` bruger et deterministisk cluster inde i processen, hvilket egner sig til udvikling og integrationstest. Uden dette parameter læses `--pd-endpoint-li`, hvorefter PD analyserer keyspace, opdager stores og opretter en rigtig TiKV-klient.

Nedluk en proces med `SIGTERM` eller `SIGINT`: Tjenesten ophører med at modtage nye forbindelser, og inaktive forbindelser lukkes efter at have modtaget `FATAL 57P01`; stadig aktive sessioner ventes der højst `--shutdown-grace-ms` på. Ved timeout annulleres de via en afbrydelsestoken, og ressourcerne genindvindes.

`/metrics`-måleren `anydb_conn{state="active"|"idle"}` hentes fra hver `ServerStat` og afspejler antallet af aktuelle sessioner og ventende forbindelser, ikke antallet af udførte sætninger.

## Kommandolinje

- `--config <PATH>`: Læs `.nt`-konfigurationsfilen.
- `--keyspace <NAME>`: Navnet på keyspace for API v2; standard er `anydb`.
- `--keyspace-id <24-BIT>`: En explicit keyspace-identifikator.
- `--auto-create-keyspace <true|false>`: Opret keyspace via PD API v2, hvis den mangler; standard er aktiveret. En explicit `false` overskrider standardværdien.
- `--worker-core-cnt <N>`: Antallet af SQL-arbejdscores; derudover bruges 1 Infra-core.
- `--pin-cpu-li <0,2,4>`: Explicit liste over CPU'er, der skal bindes til.
- `--default-tenant-timeout <MS>`: Tidsgrænse for oprettelse af en tenant med `CREATE TENANT`; standard er `0`, hvilket betyder ingen grænse.
- `--tls-mode <disabled|allow|require>`: Sikkerhedstilstand for transport; en explicit `disabled` overskrives ikke til `allow` af certifikater.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Servercertifikat og privat nøgle.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Adresser for henholdsvis klartekst- og separat TLS-lytning; begge gælder samtidig.
- `--admin-listen <ADDR>`: Adresse for administrationssnittet; standard er `127.0.0.1:9187`.
- `--pg-port <PORT>`: Porten i navnet på den lokale socketfil.
- `--uds-dir <DIR>`: Katalog for lokale sockets; hvis angivet, lyttes der desuden på `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Graceful nedlukningsperiode; standard er `30000`.
- `--grpc-compression <none|gzip>` samt `--grpc-gzip-level`, `--grpc-compress-min-byte` og `--grpc-max-decode-byte`: TiKV gRPC-komprimering.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` og `--autoid-ttl-ms`: AutoID-cache.
- `--pd-endpoint-li <A,B>`: PD-adresser adskilt med komma.
- `--mock`: Brug et deterministisk cluster inde i processen.

Prioriteten er fast: kommandolinje > `.nt`-fil > indbyggede standardværdier.

## Konfigurationsfil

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

Både `autoid.max_entries` og `autoid.max_entry` kan bruges; de to er ækvivalente.

`default_tenant_timeout` påvirker kun skabelonen for oprettelsesperioden, når `CREATE TENANT` ikke eksplicit angiver en grænse. Det er ikke en fast øvre grænse under kørsel.

## Administrationsgrænseflade

- `GET /healthz`: Klarhedskontrol, returnerer `ok`.
- `GET /livez`: Livskontrol, returnerer `ok`.
- `GET /metrics`: Prometheus-tekst, der omfatter antal forbindelser, TSO-forsinkelse, TiKV `slow_score`, CDC-forsinkelse, faktureringsopdateringer, tilbagefald for paging/buckets, låseparsning samt Region-genforsøg og replikeringsforsinkelse. Antallet af forbindelser og forespørgsler stammer fra realtidsmodtællere i arbejdstrådene og ændrer sig umiddelbart efter forespørgslen.

Hver forbindelse til administrationsgrænsefladen behandles i en separat opgave. Læsning af forespørgselsoverskrifter har en tidsgrænse, og antallet af samtidige forbindelser er begrænset. Langsomme klienter blokerer ikke `/metrics`, `/healthz` eller `/livez`.

## Netværk og kernel

Listeneren aktiverer `SO_REUSEPORT` og `TCP_DEFER_ACCEPT` og konfigurerer keep-alive samt en forsøgsvis `TCP_USER_TIMEOUT` for forbindelser. Den benytter udelukkende sysctl'ernes automatiske justering af `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, begrænser ikke `SO_RCVBUF` og undgår dermed at deaktivere den automatiske justering af modtagevinduet.
