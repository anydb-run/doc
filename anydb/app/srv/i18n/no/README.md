# anydbd

`anydbd` er anydb sin tjenestedaemon: Den binder PostgreSQL-lyttere til `N` arbeidskjerner, mens en dedikert Infra-kjerne håndterer katalog-CDC, GC og fakturering, og samtidig tilbyr en Prometheus-administrasjonssluttstilling.

Den er rettet mot scenarier der flere organisasjonbaserte PostgreSQL-kompatible tjenester skal kjøre på én maskin eller i en container. Hver arbeidskjerne binder sin egen `SO_REUSEPORT`-lytter, uten en sentral orkestrator; hver sesjon tilhører bare én kjerne.

Oppstart av et reelt kluster går via `server::run_topology`: `anydb::run_topology` etablerer en `N + 1`-bindingstopologi (Infra-kjerne + arbeidskjerner), hver arbeidskjerne binder sin egen lytter, og den første arbeidskjernen bærer i tillegg administrasjonsenden.

Når flere motoregenskaper aktiveres samtidig, binder samme arbeidskjerne, i tillegg til den PostgreSQL-lytteren, standardportene for de øvrige motorene i henhold til `EngineModuleSpi`-deskriptoren (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Alle protokollene deler den samme `hio`-hendelsesløkken. Protokollhåndtering for ikke-PostgreSQL-motorer kobles inn av de respektive tjenestecrates i senere fase; den aktuelle konfigurasjonen dekker lytting, antall arbeidskjerner og elegant nedstenging.

Egenskapen `pg` aktiverer både Wire-tjenesten og administrasjonssluttstillingen. Når bare `mariadb`, `oracle` eller `valkey` er aktivert, binder `serve` kun standardporten for den aktuelle motoren, og administrasjonssluttstillingen er utilgjengelig. Hver enkelt egenskap kan kompileres uavhengig uten å trekke inn unødvendige protokollstabler.

## Organisasjonsadministrasjon og beregningsgrupper

En dedikert distribusjon kan sette `ANYDB_VALKEY_PLANE=sys` for å åpne organisasjonskatalogen, eller `usage` for å åpne bruksforespørsler for organisasjonen. De to distribueres separat og bruker uavhengige nøkkelrom og legitimasjon. `ANYDB_VALKEY_PASSWORD` må oppgis ved oppstart. Når ingen formål er angitt, tilbyr vanlige lyttere ikke disse kommandoene. `SELECT` kan ikke skifte formål. Se [administrasjonsgrensesnittet](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) for detaljer.

Organisasjonens deaktiverte status lagres i systemets nøkkelrom. Når PostgreSQL-katalogen og systemkatalogen er adskilt, abonnerer arbeidsnodene i tillegg på organisasjonsmetadata og gjenopptar abonnementet etter egen fremdrift. Valkey gjenbruker systemets endringsstrøm. Etter at deaktiveringen er sendt inn, lukker nodene bare de gamle tilkoblingene når de mottar en varsling. Separat distribuerte administrasjonskontoer og kontoer for brukslesing må fratas rettighetene sine hver for seg.

Prototypen bruker nye formater for organisasjons- og databaseregistreringer. Ved versjonsskift brukes et tomt nøkkelrom, og beregningsgruppene og kontorettighetene initialiseres på nytt. Tjenesten migrerer ikke gamle data automatisk.

Sett både `ANYDB_POLICY_SOCKET` og `ANYDB_POLICY_PASSWORD` slik at PostgreSQL- og Valkey-arbeidskjernene kan lese administrasjonsbiblioteket via en lokal sokkel. Aktiver først den bare-lesende tjenestekontoen med `anydb_admin::AdminExt::set_policy_password`. Manglende eller tomme variabler gir en feil. Hvis ingen av dem er angitt, brukes den lokale standardgruppen, og CPU-tidsfristen for én forespørsel er 1 sekund.

Hver arbeidskjerne holder en mellovgitt over tidsfrister per organisasjon og knyttede brukere. Ikke-knyttede brukere tilhører bare-lesegruppe 1. Plattformen konfigurerer `group`-hasjen med numeriske gruppenumre; organisasjonskontoer er bare-lesende. Første lesing slår samtidige forespørsler sammen; ved mellovgitreff trengs det ikke å vente på administrasjonsbiblioteket. Aktive brukere utløser en bakgrunnsoppdatering når mellovgitten er 2,5 sekunder gammel, og etter 5 sekunder må en ny verdi hentes. Inaktive brukere utløser ikke polling.

Gruppeløp inneholder køventing i opp til 2 sekunder; ventetiden regnes ikke med i forretnings-CPU-en. Utan en gyldig policy avslås kjøringen, og PostgreSQL ruller tilbake åpne transaksjoner. Påbegynte forespørsler beholder det opprinnelige budsjettet. Gruppering endrer ikke bibliotekrettigheter eller historisk forbruk.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Start først PD og TiKV. Angi PD-adressen med `--pd-endpoint-li` eller i konfigurasjonsfilen. Tjenesten løser nøkkelrommet via PD og kobler til TiKV; ved første opprettelse av nøkkelrommet må `--auto-create-keyspace` aktiveres.

For å stoppe prosessen bruker man `SIGTERM` eller `SIGINT`: Tjenesten slutter å akseptere nye tilkoblinger, inaktive tilkoblinger lukkes etter mottatt `FATAL 57P01`; aktive økter ventes i opptil `--shutdown-grace-ms`, og ved timeout tilbakestilles de via avbrytingstoken og ressursene gjenvinnes.

`anydb_conn{state="active"|"idle"}` på `/metrics` hentes fra hver `ServerStat` og gjenspeiler antallet gjeldende økter og parkerte tilkoblinger, ikke antall utførte setninger.

### Feilsøkningsbygg

I arbeidsområdet aktiverer utviklings- og testbyggene for `anydb_srv` optimalisering på nivå 1 og beholder feilsøkingsassertjoner og unntaksutvikling. Dette reduserer stakk-utviklingstabellen for bygg med full protokollstøtte og hindrer at den overskrider forskyvningsområdet i macOS' kompakte utviklingsformat.

Bygg serverdelen med `cargo build -p anydb_srv --all-features --bin anydbd`, deretter kjør `size -m target/debug/anydbd` for å se størrelsen på `__eh_frame`.

## Kommandolinje

- `--config <PATH>`: Lese `.nt`-konfigurasjonsfil.
- `--keyspace <NAME>`: Keyspace-navn for API v2, standard `anydb`.
- `--keyspace-id <24-BIT>`: Eksplisitt keyspace-identifikator.
- `--auto-create-keyspace <true|false>`: Opprett keyspace via PD API v2 ved manglende keyspace; standard er aktivert. Eksplisitt `false` overskrider standardverdien.
- `--worker-core-cnt <N>`: Antall SQL-arbeidskjerner; i tillegg kommer én Infra-kjerne.
- `--pin-cpu-li <0,2,4>`: Eksplisitt liste over CPU-er å binde til.
- `--default-org-timeout <MS>`: Mal for opprettelsesperioden ved `CREATE ORG`; standardverdien `0` betyr ubegrenset.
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

Prioriteten er fast: kommandolinje > `.nt`-fil > innebygd standard.

## Konfigurasjonsfil

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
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
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` og `autoid.max_entry` kan begge brukes; de er likeverdige.

`default_org_timeout` påvirker bare malen for opprettelsesperioden når `CREATE ORG` ikke uttrykkelig angir en grense; det er ikke en hard øvre grense under kjøring.

## Masseinnskriving av forbruk

`usage.flush_interval_ms` styrer intervallet for bakgrunnsinnskriving av forbruk til TiKV, standard 60 sekunder. Forespørsler kontrollerer CPU-tidsfristen i sanntid per beregningsgruppe. De to innstillingene er uavhengige.

Forretningsbiblioteket summerer trådenes CPU-nanosekunder etter stabile bruker-ID-er; brukere som ikke kan identifiseres føres i en egen post. Lagring beregnes ut fra den lokale nettoendringen per prosess, kontrolleres en gang per minutt for om endringen har nådd 128 MB; resten venter til neste hele UTC-time for å bli sendt inn. Organisasjonskatalogen og spesialbiblioteket for bruksforespørsler kobles ikke til faktureringskøen. Diagnostiske statistikk som administrasjonsenden viser per rolle, skrives ikke lenger til faktureringsbiblioteket.

Den samme samleren slår sammen økningene fra alle organisasjonene og begynner å telle tiden etter den første posten. Vedvarende forespørsler forskylder ikke innskrivingen. Når det er inaktivt, skrives det ikke databaseforbruk; hver node i hver motor oppdaterer bare innskrivingsfremskrittet ved hele timer. Når antallet ventende poster når halvparten av kapasiteten, ved uttrykkelig oppdatering eller ved normal nedstenging, gjøres et tidlig forsøk på innskriving. En oppdatering deles inn i blokker per mål-nøkkelrom; ved feil gjenbrukes batchnummeret ved nytt forsøk.

En PostgreSQL-tjeneste med én enkelt hendelsesløkke henter økninger med hvert hjerteslag på 10 sekunder og sjekker om fristen har gått. Med standardoppsettet kan en økning som nettopp gikk glipp av et hjerteslag måtte vente i rundt 70 sekunder før innskrivingen begynner. En flerkjernertjeneste vekker samleren så snart den mottar en økning.

Når en flerkjernert PostgreSQL-tjeneste stenges av, ventes det til arbeidskjernene er ferdige og mottar resterende økninger. Valkey venter på at skriveenden registrerer seg før forretningslytteren starter; ved normal nedstenging ventes det i maksimalt 1 sekund for å tømme køen. Ved tidsutløp forsøkes likevel å sende inn mottatte data, og mangelfull rapportsituasjon beholdes. Uventet avslutning av en prosess kan føre til tap av uleverte økninger. Kortere intervall reduserer risikoen under normal drift, men øker også antallet innskrivinger.

## Publisering av forbruk per database

En pålitelig bakgrunnsarbeider kaller `server::ledger::publish_database` og sender forbrukslagringen fra forretningsnøkkelrommet, forbindelsen til faktureringsbiblioteket, en bekreftelse på databaseregistrering verifisert gjennom katalogen, samt `end_hour`. Hver database behandles i tidsserie av én publiseringsoppgave. Vanlige forespørsler kobler ikke til faktureringsbiblioteket.

- `end_hour` er skjæringspunktstimen som ikke inngår i statistikken. Forbruket summeres per UTC-kalendermåned; midnatt den første dagen i påfølgende måned brukes til å avlegge forrige måneds regnskap.
- Nodenes fremdrift leses automatisk fra et TiKV-øyeblikksbilde av forretningsmotoren. Noder under registrering, aktive noder og noder uten rapportering deltar alle i avstemningen. Publisering avslås hvis skjæringspunktet for forespørselen overskrider bekreftelsestiden til den tregeste noden. Bruk `TiKvUsageStore::source_progress` for å feilsøke. Automatisk planlegging i bakgrunnen og reparasjon av manglende rapporter skal fremdeles integreres.
- Standardbrukere beholder nullverdier selv når de er inaktive. Ikke tilskrevet forbruk føres i en egen post med bruker-ID null. Sammenstillingen for hele databasen og detaljene kommer fra samme lesing; dobbelt fakturering er ikke tillatt. Ved mislykket publisering forsøkes samme batch først.

Kjør `./app/admin/test.sh --ledger` i repoteketens rotkatalog. Krever Docker-testbildet, `valkey-server` og `valkey-cli`. Programstien kan angis med `VALKEY_SERVER`. Skriptet starter en midlertidig TiKV- og Valkey-instans, verifiserer gjenspilling mellom to noder, kapasitet på tvers av måneder, avvisning ved manglende rapportering og bare-lese-forespørsler, og rydder opp etter avslutning. Hvis du angir `ANYDB_TEST_PD`, gjenbrukes et eksternt testklynge, og testdataene i klynget beholdes.

## Verifiser Valkeys bakgrunnsinnhenting

Kjør `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` og kontroller om opphopede oppgaver etter omstart kan tømmes, om prosessen kan fortsette umiddelbart etter at oppgavegrensen er nådd i hver runde, og om skanningen kan stanses ved inaktivitet. Små datamengder slettes nøkkel for nøkkel; store datamengder kan samles og hentes inn. Testen må verifisere køen for oppgaver som skal hentes inn; antallet behandlede oppgaver eller lagringsbruken kan ikke beregnes ut fra antallet ganger en hel blokk har blitt slettet.

## Administrasjonsgrensesnitt

- `GET /healthz`: klarhetskontroll, returnerer `ok`.
- `GET /livez`: levedyktighetskontroll, returnerer `ok`.
- `GET /metrics`: Prometheus-tekst som inneholder antall tilkoblinger, TSO-forsinkelse, TiKV `slow_score`, CDC-forsinkelse, faktureringsoppdatering, paging/bucket-tilbakefall, låsoppløsning, Region-omprøving og replikeringsforsinkelse. Antall tilkoblinger og forespørselsantall kommer fra sanntidstellere i arbeidskjernene og endres umiddelbart etter forespørselen.

Hver administrasjonstilkobling behandles i en egen oppgave. Lesing av forespørselshoder har en tidsavbruddsgrense, antall samtidige tilkoblinger er begrenset, og langsomme klienter blokkerer ikke `/metrics`, `/healthz` eller `/livez`.

## Nettverk og kjerne

Lyskjeren aktiverer `SO_REUSEPORT` og `TCP_DEFER_ACCEPT`, og konfigurerer keep-alive samt best-effort `TCP_USER_TIMEOUT` for tilkodingene. Den benytter kun autojusteringen av sysctl-verdiene `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, begrenser ikke `SO_RCVBUF` og unngår dermed å deaktivere autojustering av mottaksvinduet.
