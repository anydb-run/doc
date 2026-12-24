# anydbd

`anydbd` is de service-daemon van anydb: op `N` werkcores bindt hij de PostgreSQL-listener, terwijl een afzonderlijke Infra-core catalogus-CDC, GC en facturering draagt, en tegelijkertijd het Prometheus-beheereinde aanbiedt.

Het is bedoeld voor scenario's waarin multi-organisationele PostgreSQL-compatibele services op één machine of in containers moeten draaien. Elke werkcore is gekoppeld aan een eigen `SO_REUSEPORT`-listener, zonder centrale planning; elke sessie hoort bij slechts één core.

Een echt cluster wordt gestart via `server::run_topology`: `anydb::run_topology` stelt een `N + 1`-koppelingstopologie op (Infra-core + werkcores), waarbij elke werkcore aan een eigen listener is gekoppeld en de eerste werkcore tegelijk de beheerinterface bedient.

Wanneer meerdere engine-functies tegelijkertijd zijn ingeschakeld, bindt dezelfde werkcore naast de PostgreSQL-listener ook standaardpoorten voor de overige engines volgens de `EngineModuleSpi`-descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`); alle protocollen delen dezelfde `hio`-eventloop. De protocolafhandeling van niet-PostgreSQL-engines wordt later aangesloten door hun eigen service-crate; de huidige assemblage is verantwoordelijk voor luisteren, aantal werkcores en nette afsluiting.

De `pg`-functie schakelt zowel de Wire-service als het beheereinde in; wanneer alleen `mariadb`, `oracle` of `valkey` is ingeschakeld, bindt `serve` uitsluitend de standaardpoort van de betreffende engine en is het beheereinde niet beschikbaar. Elke afzonderlijke functie kan onafhankelijk worden gecompileerd, zonder onnodige protocolstacks mee te trekken.

## Organisatiebeheer en compute-groepen

Bij een gespecialiseerde implementatie kan `ANYDB_VALKEY_PLANE=sys` worden ingesteld om de organisatiecatalogus open te stellen, of `usage` om de verbruiksopvraging van deze organisatie open te stellen. Beide worden afzonderlijk geïmplementeerd en gebruiken onafhankelijke sleutelruimtes en inloggegevens. Bij het opstarten moet `ANYDB_VALKEY_PASSWORD` worden opgegeven. Als geen bestemming is ingesteld, bieden gewone listeners deze commando's niet. `SELECT` kan de bestemming niet wijzigen. Zie [beheerinterface](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) voor details.

De gedeactiveerde status van een organisatie wordt in de systeemsleutelruimte bewaard. Als de PostgreSQL-catalogus en de systeemcatalogus gescheiden zijn, abonneren werknodes zich extra op organisatiemetagegevens en herstellen ze hun abonnementen volgens hun eigen voortgang. Valkey hergebruikt de stroom van systeemwijzigingen. Na indiening van de deactivatie sluiten nodes oude verbindingen pas wanneer ze een melding ontvangen. Voor afzonderlijk geïmplementeerde beheeraccounts en alleen-lezen verbruiksaccounts moeten rechten apart worden ingetrokken.

Het prototype gebruikt nieuwe formaten voor organisatie- en databaseregisters. Bij een versiewervisseling wordt een lege sleutelruimte gebruikt en worden compute-groepen en accountrechten opnieuw geïntialiseerd. De service migreert oude gegevens niet automatisch.

Stel zowel `ANYDB_POLICY_SOCKET` als `ANYDB_POLICY_PASSWORD` in, zodat de PostgreSQL- en Valkey-werkcores de beheerdatabase via lokale sockets kunnen lezen. Gebruik eerst `anydb_admin::AdminExt::set_policy_password` om een alleen-lezen account voor de service te activeren. Als een van de variabelen ontbreekt of leeg is, wordt een fout gemeld. Als beide niet zijn ingesteld, wordt de lokale standaardgroep gebruikt, met een CPU-tijdslimiet van 1 seconde per verzoek.

Elke werkcore cacheert tijdslimieten per organisatie en per gekoppelde gebruiker. Niet-gekoppelde gebruikers horen bij alleen-leesgroep 1. Het platform configureert de `group`-hash met numerieke groepsnummers; organisatieaccounts zijn alleen-lezen. De eerste lezing voert gelijktijdige verzoeken samen en hoeft bij een cache-hit niet op de beheerdatabase te wachten. Actieve gebruikers triggeren na 2,5 seconden in de cache een achtergrondverversing, en na 5 seconden moet een nieuwe waarde worden verkregen. Inactieve gebruikers triggeren geen polling.

Het lezen van groepen omvat een wachtrij met maximaal 2 seconden wachttijd; deze wachttijd wordt niet aan de bedrijfs-CPU toegerekend. Zonder een geldig beleid wordt de uitvoering geweigerd, en PostgreSQL rolt geopende transacties terug. Reeds gestarte verzoeken blijven hun oorspronkelijke budget hanteren. Het configureren van groepen wijzigt geen databaserechten of historisch verbruik.

## Aangepaste plug-ins

`ServerApp` laadt standaard alle ingebouwde extensies die door de huidige functie zijn ingeschakeld, en kan daar aangepaste extensies aan toevoegen. Toestandloze plug-ins worden bij het opstarten automatisch geïnstalleerd via `with_auto_plugin`; `with_plugin` registreert alleen de extensie en wacht op `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Voorbeeld van een aangepaste extensie")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plug-ins die binnen de core toestand vasthouden, zoals `Rc` of `Cell`, gebruiken `with_plugin_factory` of `with_auto_plugin_factory`; de factory-closure wordt over cores heen doorgegeven, de plug-ininstantie zelf hoeft niet `Send` te zijn en wordt door elke werkcore opnieuw opgebouwd:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Een volledig voorbeeld staat in `examples/custom_plugin.rs`.

Onnodige ingebouwde extensies kunnen in `Cargo.toml` worden weggehaald, terwijl de benodigde engine-functies behouden blijven:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Welke van `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` en `hstore` zijn ingeschakeld, worden uitsluitend ingebouwd; niet-ingeschakelde extensies en hun afhankelijkheden komen niet in de binary terecht.

## Bouwen en uitvoeren

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Start eerst PD en TiKV. Geef het PD-adres op via `--pd-endpoint-li` of een configuratiebestand. De service lost via PD de sleutelruimte op en maakt verbinding met TiKV; bij het voor het eerst aanmaken van een sleutelruimte moet `--auto-create-keyspace` worden ingeschakeld.

Gebruik `SIGTERM` of `SIGINT` om het proces te stoppen: de service stopt met het accepteren van nieuwe verbindingen, en inactieve verbindingen worden na `FATAL 57P01` gesloten. Nog actieve sessies wachten maximaal `--shutdown-grace-ms`; na het verstrijken van deze tijd worden ze via een abort-token teruggedraaid en opgeruimd.

De `anydb_conn{state="active"|"idle"}`-waarden op `/metrics` zijn afkomstig uit de diverse `ServerStat`-objecten en geven het huidige aantal sessies en geparkeerde verbindingen weer, niet het aantal uitgevoerde instructies.

### Debugbuild

Binnen de werkruimte gebruiken de ontwikkel- en testbuilds van `anydb_srv` optimalisatie op niveau 1, waarbij debugasserties en exception-unwinding worden behouden. Zo wordt de stack-unwindingtabel van een complete protocolbuild kleiner, waardoor de offsetgrenzen van het compacte unwindformaat van macOS niet worden overschreden.

Gebruik `cargo build -p anydb_srv --all-features --bin anydbd` om de server te bouwen en voer daarna `size -m target/debug/anydbd` uit om de grootte van `__eh_frame` te bekijken.

## Opdrachtregel

- `--config <PATH>`: leest het `.nt`-configuratiebestand.
- `--keyspace <NAME>`: de keyspace-naam voor API v2, standaard `anydb`.
- `--keyspace-id <24-BIT>`: een expliciete keyspace-identificator.
- `--auto-create-keyspace <true|false>`: creëert de keyspace via PD API v2 als deze ontbreekt, standaard ingeschakeld; een expliciete `false` overschrijft de standaardwaarde.
- `--worker-core-cnt <N>`: het aantal SQL-werkcores; daarnaast is er 1 Infra-core.
- `--pin-cpu-li <0,2,4>`: een expliciete lijst voor CPU-binding.
- `--default-org-timeout <MS>`: creatieperiode-sjabloon voor `CREATE ORG`; de waarde `0` betekent standaard geen limiet.
- `--tls-mode <disabled|allow|require>`: de transportbeveiligingsmodus; een expliciete `disabled` wordt niet door een certificaatpaar omgezet naar `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: het certificaat en de privésleutel van de server.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adres voor onversleuteld respectievelijk afzonderlijk TLS-luisteren; beide kunnen tegelijkertijd actief zijn.
- `--admin-listen <ADDR>`: adres voor het beheereinde, standaard `127.0.0.1:9187`.
- `--pg-port <PORT>`: de poort in de naam van het lokale socketbestand.
- `--uds-dir <DIR>`: map voor lokale sockets; als deze is ingesteld, wordt ook `.s.PGSQL.<port>` beluisterd.
- `--shutdown-grace-ms <MS>`: de afsluitingsgraciperiode, standaard `30000`.
- `--grpc-compression <none|gzip>` en `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC-compressie.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID-cache.
- `--pd-endpoint-li <A,B>`: door komma's gescheiden PD-adressen.

De prioriteit is vast: opdrachtregel > `.nt`-bestand > ingebouwde standaardwaarde.

## Configuratiebestand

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

`autoid.max_entries` en `autoid.max_entry` zijn beide beschikbaar en equivalent.

`default_org_timeout` beïnvloedt alleen het creatieperiode-sjabloon voor `CREATE ORG` wanneer geen expliciete limiet wordt opgegeven, en is geen harde limiet tijdens uitvoering.

## Batchschrijven van verbruik

`usage.flush_interval_ms` bepaalt het interval voor het achtergrondschrijven van verbruik naar TiKV, standaard 60 seconden. Bij verzoeken wordt per compute-groep in realtime de CPU-tijdslimiet gecontroleerd. De twee configuraties zijn onafhankelijk.

De bedrijfsdatabase telt de thread-CPU-nanoseconden op per stabiel gebruikersnummer; niet-herkenbare gebruikers worden apart vermeld. De opslag wordt berekend op basis van de lokale nettowijziging per proces; minuutlijks wordt gecontroleerd of de toename of afname 128 MB bereikt, en het resterende bedrag wordt op het hele UTC-uur ingediend. De organisatiecatalogus en de specifieke database voor verbruiksopvragingen zijn niet aangesloten op de factureringswachtrij. De rollenspecifieke diagnostische statistieken op de beheerinterface worden niet meer in de factureringsdatabase geschreven.

Dezelfde collector voegt de incrementen van de organisaties samen en start de timing nadat de eerste is ontvangen. Voortdurende verzoeken stellen de indiening niet uit. In inactieve perioden wordt geen databaseverbruik geschreven; elke node van elke engine werkt de indieningsvoortgang alleen op het hele uur bij. Als het aantal te schrijven items de helft van de capaciteit bereikt, bij een expliciete verversing of bij een normale afsluiting, wordt vooraf een poging tot indiening gedaan. Een verversing wordt per doel-sleutelruimte in blokken verdeeld; na een mislukking wordt het batchnummer opnieuw gebruikt voor een herpoging.

Een PostgreSQL-service met één eventloop verzamelt elke 10 seconden samen met de heartbeat de incrementen en controleert of ze verlopen. Met de standaardconfiguratie kan een increment die net een heartbeat heeft gemist, ongeveer 70 seconden moeten wachten voordat het wordt geschreven. Een multicore-service wekt de collector op zodra een increment wordt ontvangen.

Bij de afsluiting van een multicore-PostgreSQL-wacht de service totdat de werkcores zijn afgerond en de resterende incrementen zijn ontvangen. Valkey wacht vóór de bedrijfslistener totdat de schrijver is geregistreerd; bij een normale afsluiting wordt maximaal 1 seconde gewacht om de wachtrij te legen. Na een timeout wordt nog steeds geprobeerd de ontvangen gegevens in te dienen, en wordt de ontbrekende-rapportstatus behouden. Een abnormale beëindiging van een proces kan niet-ingediende incrementen laten verloren gaan. Een korter interval verkleint het risicofenster tijdens normale werking, maar verhoogt ook het aantal schrijfoperaties.

## Publicatie van verbruik per database

Een vertrouwde achtergrondcomponent roept `server::ledger::publish_database` aan en geeft de verbruiksopslag van de bedrijfssleutelruimte, de verbinding met de factureringsdatabase, het door de catalogus geverifieerde ontvangstbewijs voor het openen van de database en `end_hour` mee. Elke database wordt door één publicatietaak in chronologische volgorde verwerkt. Gewone verzoeken maken geen verbinding met de factureringsdatabase.

- `end_hour` is het afsluitende uur dat niet in de statistieken wordt meegerekend. Het verbruik wordt per natuurlijke UTC-maand opgeteld; op de eerste van de volgende maand om middernacht wordt de vorige maand afgesloten.
- De voortgang van de nodes wordt automatisch gelezen uit een TiKV-snapshot van de bedrijfsengine. Nodes in registratie, actieve nodes en niet-rapporterende nodes nemen allemaal deel aan de controle. Als de eindtijd van het verzoek later is dan de bevestigingstijd van de traagste node, wordt de publicatie geweigerd. Gebruik `TiKvUsageStore::source_progress` voor diagnostiek. Automatische planning op de achtergrond en het herstellen van ontbrekende rapporten moeten nog worden geïntegreerd.
- Standaardgebruikers behouden ook in inactieve perioden een nulwaarde. Niet-toegewezen verbruik wordt apart vermeld onder gebruikersnummer nul. De totale som en de details van een hele database komen uit dezelfde lezing en mogen niet dubbel worden gefactureerd. Als de publicatie mislukt, wordt eerst dezelfde batch opnieuw geprobeerd.

Voer `./app/admin/test.sh --ledger` uit in de rootmap van de repository. Vereist het Docker-testimage, `valkey-server` en `valkey-cli`. Met `VALKEY_SERVER` kunt u het programmepad opgeven. Het script start een tijdelijke TiKV- en Valkey-instantie en valideert twee-knooppunt-herschijning, capaciteit over maandgrenzen, afwijzing bij ontbrekende rapporten en alleen-lezen-query's. Na afloop wordt alles opgeruimd. Als u `ANYDB_TEST_PD` opgeeft, wordt een extern testcluster hergebruikt en blijven de testgegevens daarin behouden.

## Valkey's achtergrondinruiming valideren

Voer `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` uit en controleer of opgestapelde taken na een herstart worden opgeruimd, of de verwerking direct kan doorgaan nadat de limiet per ronde is bereikt, en of het scannen stopt bij inactiviteit. Gegevens over een klein bereik worden sleutel voor sleutel verwijderd; gegevens over een groot bereik kunnen samengevoegd worden voor inruiming. De test controleert de wachtrij voor inruiming; het aantal verwerkte taken of de opslagruimte mag niet worden afgeleid uit het aantal keer dat een volledig segment kan worden verwijderd.

## Beheerinterface

- `GET /healthz`: gereedheidscheck, retourneert `ok`.
- `GET /livez`: levenscheck, retourneert `ok`.
- `GET /metrics`: Prometheus-tekst, inclusief het aantal verbindingen, TSO-vertraging, TiKV `slow_score`, CDC-vertraging, factureringsschrijvingen, paging-/bucket-terugval, vergrendelingsanalyse, Region-herpogingen en replicatievertraging. Het aantal verbindingen en het aantal verzoeken zijn gebaseerd op realtime-tellers van de werkcores en veranderen onmiddellijk na een query.

Elke beheerinterfaceverbinding wordt verwerkt in een aparte taak. Leesverzoeken hebben een time-out en het aantal gelijktijdige verzoeken is beperkt. Trage clients blokkeren `/metrics`, `/healthz` of `/livez` niet.

## Netwerk en kernel

De listener schakelt `SO_REUSEPORT` en `TCP_DEFER_ACCEPT` in en stelt voor verbindingen keep-alive en een best-effort `TCP_USER_TIMEOUT` in. Er wordt uitsluitend vertrouwd op de automatische afstelling van sysctl voor `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, zonder `SO_RCVBUF` te beperken, om te voorkomen dat de automatische afstelling van het ontvangstvenster wordt uitgeschakeld.
