# anydbd

`anydbd` er anydb's service-dæmon: Den binder PostgreSQL-lyttes til `N` arbejdscores, lader en separat Infra-core håndtere catalog CDC, GC og fakturering, og tilbyder samtidig Prometheus-administrationssnittet.

Den er designet til scenarier, hvor man skal køre PostgreSQL-kompatible tjenester for flere organisationer på én enkelt maskine eller i en container. Hvert arbejdskerne binder sin egen `SO_REUSEPORT`-lytter, og der er ingen central koordinering; hver session tilhører kun ét kerne.

Virkelig cluster-opstart sker via `server::run_topology`: `anydb::run_topology` opretter en `N + 1`-bindingstopologi (Infra-kerne + arbejdskerne), hvor hvert arbejdskerne binder sin egen lytter, og det første arbejdskerne samtidig bærer administrationsendepunktet.

Når flere motoregenskaber aktiveres samtidig, binder den samme arbejdscore ud over PostgreSQL-lytteren også standardporte for de øvrige motorer ifølge `EngineModuleSpi`-deskriptoren (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Alle protokoller deler den samme `hio`-eventloop. Behandlingen af protokoller for ikke-PostgreSQL-motorer tilsluttes senere af deres respektive service-crates; den aktuelle opsætning håndterer lytning, antallet af arbejdscores og elegant nedlukning.

Egenskaben `pg` aktiverer både Wire-tjenesten og administrationssnittet. Når kun `mariadb`, `oracle` eller `valkey` aktiveres, binder `serve` kun den pågældende motors standardport, og administrationssnittet er ikke tilgængeligt. Hver enkelt egenskab kan kompileres uafhængigt uden at trække irrelevante protokollstakke ind.

## Organisationer og beregningsgrupper

I dedikerede installationer kan `ANYDB_VALKEY_PLANE=sys` sættes for at åbne organisationskataloget, eller `usage` for at åbne brugsspørgsler for den aktuelle organisation. De to leveres separat og bruger uafhængige nøgleområder og legitimationsoplysninger. Ved opstart skal `ANYDB_VALKEY_PASSWORD` angives. Hvis der ikke er angivet et formål, tilbyder almindelige lyttere ikke disse kommandoer. `SELECT` kan ikke skifte formål. Se [administrationsgrænsefladen](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) for detaljer.

Organisationers deaktiverede status gemmes i systemets nøgleområde. Når PostgreSQL-kataloget og systemkataloget holdes adskilt, abonnerer arbejdsnoderne yderligere på organisationsmetadata og genoptager abonnementerne efter hver deres fremskridtsstatus. Valkey genbruger systemets ændringsstrøm. Efter at en deaktivering er bekræftet, lukker noderne først de gamle forbindelser, når de modtager en meddelelse. Separat leverede administrationskonti og brugslæsekonti skal fratages rettigheder særskilt.

Prototypen bruger nye formater for organisations- og databaseregistre. Ved versionskifte bruges et tomt nøgleområde, og beregningsgrupper samt kontorettigheder initialiseres på ny. Tjenesten migrerer ikke automatisk gamle data.

Hvis både `ANYDB_POLICY_SOCKET` og `ANYDB_POLICY_PASSWORD` angives, kan PostgreSQL- og Valkey-arbejdskerne læse administrationsdatabasen via lokale sokler. Aktiver først tjenestens read-only-konto med `anydb_admin::AdminExt::set_policy_password`. Manglende eller tomme variabler giver en fejl. Hvis ingen af dem er angivet, bruges den lokale standardgruppe, og CPU-grænsen for en enkelt anmodning er 1 sekund.

Hvert arbejdskerne cachelagrer tidsgrænser pr. organisation og pr. bound bruger. Ubundne brugere tilhører read-only-gruppe 1. Plattformen konfigurerer `group`-hashen med numeriske gruppenumre, og organisationskonti er read-only. Ved første læsning slås samtidige anmodninger sammen, og ved cache-træf behøves der ikke at ventes på administrationsdatabasen. Aktive brugere udløser en baggrundsopdatering, når cachen har været fuld i 2,5 sekunder, og skal hente en ny værdi, når der er gået 5 sekunder. Inaktive brugere udløser ikke pollning.

Gruppelæsning omfatter kø med maksimal ventetid på 2 sekunder; ventetiden medregnes ikke i forretnings-CPU. Hvis der ikke findes en gyldig politik, afvises udførelsen, og PostgreSQL ruller åbne transaktioner tilbage. Allerede igangsatte anmodninger fortsætter med deres oprindelige budget. Konfiguration af grupper ændrer ikke database-rettigheder eller historisk forbrug.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Start først PD og TiKV. Angiv PD-adressen via `--pd-endpoint-li` eller konfigurationsfilen. Tjenesten bruger PD til at opklare nøgleområdet og forbinde til TiKV. Ved første oprettelse af nøgleområdet skal `--auto-create-keyspace` aktiveres.

Nedluk en proces med `SIGTERM` eller `SIGINT`: Tjenesten ophører med at modtage nye forbindelser, og inaktive forbindelser lukkes efter at have modtaget `FATAL 57P01`; stadig aktive sessioner ventes der højst `--shutdown-grace-ms` på. Ved timeout annulleres de via en afbrydelsestoken, og ressourcerne genindvindes.

`/metrics`-måleren `anydb_conn{state="active"|"idle"}` hentes fra hver `ServerStat` og afspejler antallet af aktuelle sessioner og ventende forbindelser, ikke antallet af udførte sætninger.

### Debug-build

I arbejdsområdet aktiverer udviklings- og testbuilds af `anydb_srv` optimering på niveau 1, mens debug-assertions og undtagelsesudrulning bevares. Det reducerer stack-udrulningstabellen for et build med fuld protokolunderstøttelse og undgår, at den overskrider offset-området for macOS' kompakte udrulningsformat.

Serveren kan builds med `cargo build -p anydb_srv --all-features --bin anydbd`, hvorefter `size -m target/debug/anydbd` kan køres for at se størrelsen på `__eh_frame`.

## Kommandolinje

- `--config <PATH>`: Læs `.nt`-konfigurationsfilen.
- `--keyspace <NAME>`: Navnet på keyspace for API v2; standard er `anydb`.
- `--keyspace-id <24-BIT>`: En explicit keyspace-identifikator.
- `--auto-create-keyspace <true|false>`: Opret keyspace via PD API v2, hvis den mangler; standard er aktiveret. En explicit `false` overskrider standardværdien.
- `--worker-core-cnt <N>`: Antallet af SQL-arbejdscores; derudover bruges 1 Infra-core.
- `--pin-cpu-li <0,2,4>`: Explicit liste over CPU'er, der skal bindes til.
- `--default-org-timeout <MS>`: Skabelon for oprettelsesperioden ved `CREATE ORG`. Standardværdien `0` betyder ubegrænset.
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

Prioriteten er fast: kommandolinje > `.nt`-fil > indbyggede standardværdier.

## Konfigurationsfil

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

Både `autoid.max_entries` og `autoid.max_entry` kan bruges; de to er ækvivalente.

`default_org_timeout` påvirker kun oprettelsesskabelonen, når `CREATE ORG` ikke eksplicit angiver en tidsgrænse; det er ikke en hård grænse under kørsel.

## Batchindskrivning af forbrugsdata

`usage.flush_interval_ms` styrer intervallet, hvormed baggrunden skriver forbrugsdata til TiKV. Standardværdien er 60 sekunder. Forespørgsler kontrollerer CPU-grænsen i realtid ud fra beregningsgruppen. De to konfigurationer er uafhængige.

Forretningsdatabaserne sammenfatter trådenes CPU-tid i nanosekunder efter stabile brugernumre; brugere, der ikke kan identificeres, føres i en egen post. Lageret beregnes ud fra den lokale nettændring i hver proces. Hvert minut kontrolleres det, om ændringen har nået 128 MB, og resten indsendes ved næste helt UTC-tidspunkt. Kataloget for organisationer og den dedikerede database til brugsspørgsler er ikke knyttet til faktureringskøen. De diagnostiske statistikker, som administrationsgrænsefladen viser efter rolle, skrives ikke længere til faktureringsdatabasen.

Den samme indsamler slår sammen de inkrementelle data fra alle organisationer og begynder at tælle tid, efter den første post er modtaget. Vedvarende forespørgsler udskyder ikke indsendelsen. Når systemet er inaktivt, skrives der ikke forbrugsdata til databasen; hver node i hver motor opdaterer kun indsendelsesfremskridtet ved helt UTC-tidspunkter. Hvis antallet af ventende poster når halvdelen af kapaciteten, eller der udløses en eksplicit opdatering eller normal nedlukning, forsøges indsendelsen tidligere. En opdatering opdeles i blokke efter mål-nøgleområde; ved fejl genbruges batchnummeret til et nyt forsøg.

En PostgreSQL-tjeneste med én eventloop indsamler inkrementelle data hvert 10. sekund sammen med heartbeats og kontrollerer, om tidsgrænsen er overskredet. Med standardkonfigurationen kan inkrementelle data, der netop har savnet en heartbeat, blive ventet på i omkring 70 sekunder, før de begynder at blive skrevet. En flerkernetjeneste vækker indsamleren, så snart den modtager inkrementelle data.

Når en flerkernet PostgreSQL-tjeneste lukkes, ventes der, til arbejdskerne har afsluttet og modtaget de resterende inkrementelle data. Valkey venter, til skriveenden har registreret sig, før forretningslytterne startes, og ved normal nedlukning ventes der højst 1 sekund på at tømme køen. Ved timeout forsøges det stadig at indsende de modtagne data, og statussen for manglende rapportering bevares. Unormal procesafslutning kan medføre tab af ikke-indsendte inkrementelle data. Et kortere interval kan reducere risikovinduet under normal drift, men øger også antallet af skriverier.

## Udgivelse af forbrug pr. database

En betroet baggrundsrutine kalder `server::ledger::publish_database` og angiver forbrugslageret for forretningsnøgleområdet, forbindelsen til faktureringsdatabasen, den katalogverificerede kvittering for databaseåbning samt `end_hour`. Hver database behandles af én udgivelsesopgave i tidsmæssig rækkefølge. Almindelige forespørgsler opretter ikke forbindelse til faktureringsdatabasen.

- `end_hour` er den afsluttende time, som ikke medtages i statistikken. Forbruget akkumuleres efter UTC-kalendermåneden, og den første dag i den følgende måned kl. 00.00 bruges til at afslutte den foregående måneds regnskab.
- Nodernes fremskridt læses automatisk fra TiKV-søjlebilleder fra forretningsmotoren. Noder i statussen registrering, aktive noder og noder med manglende rapportering medtages alle i kontrolprocessen. Udgivelsen afvises, hvis forespørgselens tidsgrænse overskrider den langsomste nodes bekræftelsestid. Fejlfinding udføres med `TiKvUsageStore::source_progress`. Automatisk baggrundsplanlægning og fejlretning af manglende rapporter skal endnu integreres.
- Standardbrugere bevares med en nulværdi, selv når de er inaktive. Ikke-tilordnet forbrug føres separat under brugernummer nul. Sammenfatningen og detaljerne for hele databasen stammer fra den samme læsning og må ikke faktureres dobbelt. Ved fejl i udgivelsen forsøges den samme batch først igen.

Kør `./app/admin/test.sh --ledger` i lagerets rodkatalog. Kræver Docker-testimage, `valkey-server` og `valkey-cli`. Stien til programmet kan angives med `VALKEY_SERVER`. Scriptet starter en midlertidig TiKV- og Valkey-instans, verificerer gentagelse mellem to noder, kapacitet på tværs af måneder, afvisning af manglende rapporter og read-only-forespørgsler, og rydder op ved afslutning. Hvis `ANYDB_TEST_PD` angives, genbruges et eksternt testcluster, og testdataene i clusteret bevares.

## Verificer Valkeys baggrundsrydning

Kør `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, og kontroller, at ophobede opgaver ryddes efter genstart, at nye opgaver kan påbegyndes straks efter at grænsen for hver cyklus er nået, og at scanningen standser, når systemet er inaktivt. Data inden for små områder slettes nøgle for nøgle, mens data inden for store områder kan ryddes samlet. Testen verificerer køen for data, der skal ryddes; antallet af behandlede opgaver eller lagerforbruget kan ikke beregnes ud fra antallet af gange, hvor hele sektioner er slettet.

## Administrationsgrænseflade

- `GET /healthz`: Klarhedskontrol, returnerer `ok`.
- `GET /livez`: Livskontrol, returnerer `ok`.
- `GET /metrics`: Prometheus-tekst, der omfatter antal forbindelser, TSO-forsinkelse, TiKV `slow_score`, CDC-forsinkelse, faktureringsopdateringer, tilbagefald for paging/buckets, låseparsning samt Region-genforsøg og replikeringsforsinkelse. Antallet af forbindelser og forespørgsler stammer fra realtidsmodtællere i arbejdstrådene og ændrer sig umiddelbart efter forespørgslen.

Hver forbindelse til administrationsgrænsefladen behandles i en separat opgave. Læsning af forespørgselsoverskrifter har en tidsgrænse, og antallet af samtidige forbindelser er begrænset. Langsomme klienter blokerer ikke `/metrics`, `/healthz` eller `/livez`.

## Netværk og kernel

Listeneren aktiverer `SO_REUSEPORT` og `TCP_DEFER_ACCEPT` og konfigurerer keep-alive samt en forsøgsvis `TCP_USER_TIMEOUT` for forbindelser. Den benytter udelukkende sysctl'ernes automatiske justering af `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, begrænser ikke `SO_RCVBUF` og undgår dermed at deaktivere den automatiske justering af modtagevinduet.
