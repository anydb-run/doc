# anydbd

`anydbd` er tenarvaktaren for anydb: Han bind PostgreSQL-lyttaren til `N` arbeidskjernar, medan ein eigen Infra-kjerne handsamar catalog CDC, GC og fakturering, og samstundes stiller til rådvelde Prometheus-administrasjonssluttpunktet.

Den er meint for scenario der ein treng å køyre PostgreSQL-kompatible tenester for fleire organisasjonar på éin maskin eller i ein container. Kvar arbeidskjerne er knytt til sin eigen `SO_REUSEPORT`-lyttar, utan sentral styring; kvar økt høyrer berre til éin kjerne.

Ved oppstart av eit verkeleg kluster køyrer ein `server::run_topology`: `anydb::run_topology` opprettar ein `N + 1`-knytt topologi (Infra-kjerne + arbeidskjerner), der kvar arbeidskjerne er knytt til sin eigen lyttar. Den første arbeidskjerna tek òg imot administrasjonstenesta.

Når fleire motoreigenskapar er aktiverte samstundes, vil den same arbeidskjerna, i tillegg til å binde PostgreSQL-lyttaren, òg binde standardportar for dei andre motorene i samsvar med `EngineModuleSpi`-deskriptoren (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Alle protokollane deler den same `hio`-hendingsslynga. Protokollhandsaminga for motorar som ikkje er PostgreSQL, blir kople inn seinare av dei respektive tenestecrate-ane; den noverande samansetjinga handterer lytting, talet på arbeidskjernar og elegant nedstenging.

Eigenskapen `pg` aktiverer både Wire-tenesta og administrasjonssluttpunktet. Når berre `mariadb`, `oracle` eller `valkey` er aktivert, binder `serve` berre standardporten til den aktuelle motoren, og administrasjonssluttpunktet er ikkje tilgjengeleg. Kvar enkelt eigenskap kan kompilerast uavhengig, utan å trekkje inn unødvendige protokollstaplar.

## Organisasjonsstyring og berekningsgrupper

I ein dedikert distribusjon kan ein setje `ANYDB_VALKEY_PLANE=sys` for å opne organisasjonskatalogen, eller `usage` for å opne forbrukssøkingar for denne organisasjonen. Dei to distribuerast separat og nyttar kvar sin nøkkelrom og kvitteringar. Ved oppstart må ein oppgje `ANYDB_VALKEY_PASSWORD`. Dersom det ikkje er oppgjeve noko føremål, tilbyr vanlege lyttarar ikkje desse kommandoane. `SELECT` kan ikkje byte føremål. Sjå [administrasjonsgrensesnittet](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) for detaljar.

Uaktiv status for organisasjonar blir lagra i systemnøkkelrommet. Når PostgreSQL-katalogen og systemkatalogen er skilde, abonnerer arbeidsnodane i tillegg på organisasjonsmetadata og gjenoppretter abonnementet etter sin eigen framdrift. Valkey gjenbrukar straumen med systemendringar. Etter at ein deaktivering er sendt inn, stengjer nodane dei gamle sambanda først når dei får varsel. Administrasjonskontoar og forbrukslesarkontoar som er distribuerte separat, må miste tilgangane sine særskilt.

Prototypen nyttar nye format for organisasjons- og databaserekordar. Ved byte av versjon nyttar ein eit tomt nøkkelrom og initierer berekningsgruppene og kontotilgangane på nytt. Tenesta migrerer ikkje gamle data automatisk.

Set både `ANYDB_POLICY_SOCKET` og `ANYDB_POLICY_PASSWORD` slik at PostgreSQL- og Valkey-arbeidskjernene kan lese administrasjonsbiblioteket via lokale sokkeltilkoplingar. Aktiver først den berre-lesande kontoen for tenesta med `anydb_admin::AdminExt::set_policy_password`. Dersom éin av variablene manglar eller er tom, blir det rapportert feil. Dersom ingen av dei er sette, blir den lokale standardgruppa brukt, og CPU-tidsfristen for éin førespurnad er 1 sekund.

Kvar arbeidskjerne lagrar tidsfristen i hurtigminnet, delt på organisasjon og knytte brukarar. Uknytte brukarar får berre-lesande gruppe 1. Plattformen konfigurerer `group`-hasjen med gruppenummer, og organisasjonskontoar er berre-lesande. Ved første lesing slår ein saman samtidige førespurnader; ved treff i hurtigminnet treng ein ikkje vente på administrasjonsbiblioteket. Aktive brukarar utløyser ei bakgrunnsoppdatering når hurtigminnet har vore fullt i 2,5 sekund, og må hente ein ny verdi når det er fullt i 5 sekund. Inaktive brukarar utløyser ikkje rundspøring.

Lesing av grupper omfattar ei kø med maksimalt 2 sekundar ventetid, og ventetida tel ikkje med i forretnings-CPU-en. Dersom det ikkje finst ein gyldig policy, blir køyringa avvist, og PostgreSQL rullar tilbake opne transaksjonar. Førespurnader som alt er starta, held fram med det opphavlege budsjettet. Konfigurering av grupper endrar ikkje tilgangane til biblioteket eller historisk forbruk.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Start først PD og TiKV. Oppgi PD-adressa med `--pd-endpoint-li` eller i konfigurasjonsfila. Tenesta nyttar PD til å tolke nøkkelrommet og kople til TiKV. Ved første oppretting av nøkkelrommet må ein aktivere `--auto-create-keyspace`.

Stopp prosessen med `SIGTERM` eller `SIGINT`: Tenesta sluttar å ta imot nye tilkoplingar, og ledige tilkoplingar blir lukka etter å ha fått `FATAL 57P01`; økter som framleis er aktive, ventar i høgst `--shutdown-grace-ms`. Dersom tidsfristen blir overskriden, blir dei rulla tilbake med ein avbrotstoken og resursane frigjorde.

`anydb_conn{state="active"|"idle"}` på `/metrics` kjem frå kvar `ServerStat` og viser talet på noverande økter og ventande tilkoplingar, ikkje talet på utførte setningar.

### Feilsøkjingsbygg

I arbeidsområdet nyttar utviklings- og testbygg av `anydb_srv` optimalisering på nivå 1, medan feilsøkjingsassertionar og unntaksutpakking blir haldne att. Dette reduserer stack-utpakkingstabellen til heilprotokollbygget og hindrar at han overskrid forskyvingsområdet til det kompakte utpakkingsskjemaet i macOS.

Ein kan byggje tenestaren med `cargo build -p anydb_srv --all-features --bin anydbd` og deretter køyre `size -m target/debug/anydbd` for å sjå storleiken på `__eh_frame`.

## Kommandolinje

- `--config <PATH>`: Les konfigurasjonsfilen `.nt`.
- `--keyspace <NAME>`: Namnet på keyspace for API v2, standard `anydb`.
- `--keyspace-id <24-BIT>`: Eksplisitt keyspace-identifikator.
- `--auto-create-keyspace <true|false>`: Opprett keyspace via PD API v2 dersom det manglar, som standard aktivert; eksplisitt `false` overskriv standardverdien.
- `--worker-core-cnt <N>`: Talet på SQL-arbeidskjernar; i tillegg kjem éin Infra-kjerne.
- `--pin-cpu-li <0,2,4>`: Eksplisitt liste over CPU-bindingspunkt.
- `--default-org-timeout <MS>`: Mal for opprettingsperioden ved `CREATE ORG`. Standardverdien `0` tyder ingen avgrensing.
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

Prioriteten er fastsett slik: kommandolinje > `.nt`-fil > innebygd standard.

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

Både `autoid.max_entries` og `autoid.max_entry` kan brukast, og dei er likeverdige.

`default_org_timeout` påverkar berre malen for opprettingsperioden når `CREATE ORG` ikkje uttrykkeleg oppgjev ei avgrensing; det er ikkje ein hard øvre grense under køyring.

## Masseinnskriving av forbruk

`usage.flush_interval_ms` styrer intervallet mellom bakgrunnsinnskrivingar av forbruk til TiKV, med 60 sekund som standard. Førespurnader kontrollerer CPU-tidsfristen i sanntid etter berekningsgruppe. Dei to konfigurasjonane står uavhengige av kvarandre.

Forretningsbiblioteket summerer CPU-nanosekund per tråd etter stabile brukarnummer og fører ikkje-kjende brukarar opp i ei eiga post. Lagringa blir rekna ut frå den lokale nettoendringa i kvar prosess. Kvar minutt blir det kontrollert om endringa har nådd 128 MB; resten blir sendt inn ved neste heile UTC-time. Organisasjonskatalogen og den dedikerte databasen for forbrukssøkingar er ikkje kopla til faktureringskøen. Diagnostiske statistikkar som administrasjonstenesta viser etter rolle, blir ikkje lenger skrivne til faktureringsbiblioteket.

Den same samlaren slår saman inkrementa frå alle organisasjonane og byrjar å telje tid etter at den første posten er motteken. Kontinuerlege førespurnader utset ikkje innskrivinga. Når systemet er inaktivt, blir forbruket ikkje skrive til databasen; kvar node i kvar motor oppdaterer berre innleveringsframdrifta ved heile timar. Når talet på oppføringer som ventar på innskriving når halvparten av kapasiteten, ved eksplisitt oppdatering eller ved normal nedstenging, blir det prøvt å sende inn data tidlegare. Ei oppdatering blir delt inn i blokker per mål-nøkkelrom; ved feil blir batchnummeret brukt om att ved ny freist.

Ein PostgreSQL-tjeneste med éin hendingssløyve samlar inn inkrement med hjarteslag kvar 10. sekund og kontrollerer om tidsfristen er passert. Med standardkonfigurasjonen kan eit inkrement som nettopp gjekk glipp av eit hjarteslag, måtte vente om lag 70 sekund før innskrivinga startar. Ein fleirkjerneteneste vek samlaren når han mottar eit inkrement.

Når ein fleirkjernetjeneste for PostgreSQL blir stengd, ventar han til arbeidskjernene er ferdige og tek imot resterande inkrement. Valkey ventar på at skrivaren registrerer seg før forretningslyttaren startar, og ventar ved normal nedstenging i høgst 1 sekund på å tømme køen. Ved timeout prøver han likevel å sende inn data som alt er motteken, og held fast ved statusen for manglande rapportering. Uventa prosessavslutning kan føre til at ikkje-innsende inkrement går tapt. Kortare intervall kan redusere risikovindauget under normal drift, men aukar òg talet på innskrivingar.

## Publisering av forbruk per database

Ei tillitsvernande bakgrunnsteneste kallar `server::ledger::publish_database` og sender med forbrukslagringa til forretningsnøkkelrommet, tilkoplinga til faktureringsbiblioteket, ein katalogverifisert kvittering på at databasen er opna, og `end_hour`. Kvar database blir handsama i tidsrekkjefølgje av éi publiseringsoppgåve. Vanlege førespurnader koplar ikkje til faktureringsbiblioteket.

- `end_hour` er den siste timen som ikkje blir teken med i statistikken. Forbruket blir samla etter den naturlege UTC-månaden, og klokka null den første dagen i neste månad blir brukt til å avslutte rekneskapen for førre månad.
- Framdrifta til nodane blir lese automatisk frå TiKV-snapshotet til forretningsmotoren. Nodar som er under registrering, aktive eller manglar rapportering, blir alle tekne med i kontrollen. Dersom tidsfristen for førespurnaden går ut før stadfestingstida til den seinaste noden, blir publiseringa avvist. Bruk `TiKvUsageStore::source_progress` til feilsøking. Automatisk planlegging i bakgrunnen og reparasjon av manglande rapporteringar skal framleis integrerast.
- Standardbrukarar får framleis ein nullverdi sjølv når dei er inaktive. Utilordna forbruk blir ført i ei eiga post med brukarnummer null. Samanfattinga og detaljane for heile databasen kjem frå same lesing og kan ikkje fakturerast to gonger. Ved mislykka publisering blir det først prøvd på nytt med same batch.

Kjør `./app/admin/test.sh --ledger` i rotkatalogen til arkivet. Krev testbilde for Docker, `valkey-server` og `valkey-cli`. Du kan bruke `VALKEY_SERVER` for å angi programsti. Skriptet startar ein mellombels TiKV- og ein mellombels Valkey-instans, verifiserer to-node-gjenspeiling, kapasitet på tvers av månader, avvising av manglande rapportar og berre-lesjingsforespørsler, og ryddar opp ved avslutting. Dersom du oppgjev `ANYDB_TEST_PD`, gjenbrukar skriptet ein ekstern testklynge, og testdataa i klynga blir verande.

## Verifiser bakgrunnsrydding i Valkey

Kjør `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, og kontroller at opphopa oppgåver blir fjerna etter omstart, at arbeidet kan fortsetje straks kvar runde har nådd taket, og at skanninga stoppar i tomgang. Små datamengder blir sletta nøkkel for nøkkel, store datamengder kan samlast for rydding. Testen skjenar køya over oppgåver som skal ryddast opp, og talet på gonger ein sler heile segment kan ikkje brukast til å rekne ut talet på oppgåver som er handsama eller lagringsbruken.

## Administrasjonsside

- `GET /healthz`: klarleikskontroll, returnerer `ok`.
- `GET /livez`: levekontroll, returnerer `ok`.
- `GET /metrics`: Prometheus-tekst som inneheld talet på tilkoplingar, TSO-forsinking, TiKV `slow_score`, CDC-forsinking, faktureringsoppdateringar, tilbakeslag for paging/bucket, låseoppløysing, Region-omforsøk og replikeringsforsinking. Talet på tilkoplingar og førespurnader kjem frå sanntidstelljarar i arbeidskjernene og endrar seg straks etter førespurnaden.

Kvar tilkopling til administrasjonssida blir handsama i ei eiga oppgåve, lesing av førespurnadshovudet har tidsavgrensing, talet på samtidige er avgrensa, og trege klientar blokkerer ikkje `/metrics`, `/healthz` eller `/livez`.

## Nettverk og kjerne

Lyttaren slår på `SO_REUSEPORT` og `TCP_DEFER_ACCEPT`, og set keep-alive og best mogleg `TCP_USER_TIMEOUT` for tilkoplingane. Han nyttar berre sysctl-autotuninga for `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, og avgrensar ikkje `SO_RCVBUF`, for å unngå å slå av autotuninga av mottaksvindauget.
