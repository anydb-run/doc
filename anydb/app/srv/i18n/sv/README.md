# anydbd

`anydbd` är anydbs tjänstedemon: den binder PostgreSQL-lyssnare till `N` arbetskärnor, där en separat Infra-kärna hanterar catalog CDC, GC och fakturering, samt tillhandahåller Prometheus-administrationssnittet.

Avsedd för scenarier där man behöver köra PostgreSQL-kompatibla tjänster för flera organisationer på en enskild maskin eller i containrar. Varje arbetskärna binder sin egen `SO_REUSEPORT`-lyssnare; det finns ingen central schemaläggare. Varje session tillhör exakt en kärna.

Virtuellt kluster startas via `server::run_topology`: `anydb::run_topology` bygger en `N + 1`-bindningstopologi (infrastrukturrkärna + arbetskärnor); varje arbetskärna binder sin egen lyssnare och den första arbetskärnan hanterar även admin-gränssnittet.

När flera motormekanismer aktiveras samtidigt binder samma arbetskärna, utöver PostgreSQL-lyssnaren, även standardportar för övriga motorer enligt `EngineModuleSpi`-beskrivaren (MariaDB `3306`, Oracle `1521`, Valkey `6379`); alla protokoll delar samma `hio`-händelseloop. Protokollhanteringen för icke-PostgreSQL-motorer ansluts senare av respektive tjänstekrate; den nuvarande konfigurationen ansvarar för lyssning, antal arbetskärnor och elegant avstängning.

Mekanismen `pg` aktiverar både Wire-tjänsten och administrationssnittet; när endast `mariadb`, `oracle` eller `valkey` är aktiverat binder `serve` endast motsvarande motors standardport och administrationssnittet är inte tillgängligt. Varje enskild mekanism kan kompileras oberoende utan att dra in irrelevanta protokollstackar.

## Organisationshantering och beräkningsgrupper

Vid en dedikerad driftsättning kan `ANYDB_VALKEY_PLANE=sys` ställas in för att öppna organisationskatalogen, eller `usage` för att öppna användningsförfrågningar för den egna organisationen. De två driftsätts separat och använder oberoende nyckelutrymmen och autentiseringsuppgifter. `ANYDB_VALKEY_PASSWORD` måste anges vid start. När inget användningsområde är satt exponeras inte dessa kommandon av vanliga lyssnare. `SELECT` kan inte byta användningsområde. Se [admin-API](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) för detaljer.

Organisationens inaktiveringsstatus lagras i systemets nyckelutrymme. När PostgreSQL-katalogen och systemkatalogen hålls åtskilda prenumererar arbetsnoderna dessutom på organisationsmetadata och återupptar prenumerationerna i egen takt. Valkey återanvänder systemets ändringsflöde. När en inaktivering har bekräftats stänger noderna gamla anslutningar först efter att ha mottagit en avisering. Separat driftsatte admin-konton och läskonton för användning måste berövas sina behörigheter var för sig.

Prototypen använder ett nytt postformat för organisationer och databaser. Vid versionsbyte används ett tomt nyckelutrymme, och beräkningsgrupper samt kontobebehörigheter initieras om. Tjänsten migrerar inte automatiskt befintlig data.

Ställ in både `ANYDB_POLICY_SOCKET` och `ANYDB_POLICY_PASSWORD` så att PostgreSQL- och Valkey-arbetskärnor kan läsa administrationsdatabasen via en lokal socket. Aktivera först ett skrivskyddat servicekonto med `anydb_admin::AdminExt::set_policy_password`. Om någon variabel saknas eller är tom uppstår ett fel. Är ingen av dem satt används den lokala standardgruppen med en CPU-tidsgräns på 1 sekund per förfrågan.

Varje arbetsnukleus cachar tidsgränsen per organisation och per anknuten användare. Oanknutna användare placeras i read-only-grupp 1. Plattformen konfigurerar `group`-hashen med numeriska gruppnummer; organisationskonton är read-only. Vid första läsningen slås samman samtidiga anrop; vid cachehit behövs ingen väntan på administrationsdatabasen. Aktiva användare utlöser en bakgrundsuppdatering när cachen är 2,5 sekunder gammal; efter 5 sekunder måste nya värden hämtas. Inaktiva användare utlöser ingen polling.

Gruppläsning inkluderar en köväntan på högst 2 sekunder; väntetiden räknas inte mot affärs-CPU:n. Utan en giltig policy nekas exekvering och PostgreSQL rullar tillbaka öppna transaktioner. Påbörjade anrop fortsätter med den ursprungliga budgeten. Gruppkonfiguration ändrar inte databasbehörigheter eller historisk förbrukning.

## Anpassade insticksprogram

`ServerApp` laddar som standard alla inbyggda utökningar som är aktiverade för den aktuella mekanismen, och man kan lägga till anpassade utökningar ovanpå dessa. Tillståndslösa insticksprogram installeras automatiskt vid start med `with_auto_plugin`, medan `with_plugin` endast registrerar utökningen och väntar på `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exempel på anpassad utökning")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Insticksprogram som håller tillstånd inuti kärnan, såsom `Rc` eller `Cell`, använder `with_plugin_factory` eller `with_auto_plugin_factory`. Fabrikskapseln överförs mellan kärnor, och själva insticksprograminstansen kräver inte `Send` eftersom den återskapas av varje arbetskärna:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Ett komplett exempel finns i `examples/custom_plugin.rs`.

Oönskade inbyggda utökningar kan tas bort i `Cargo.toml` samtidigt som de nödvändiga motormekanismerna behålls:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Endast de av `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` och `hstore` som är aktiverade inkluderas; icke-aktiverade utökningar och deras beroenden tas inte med i binärfilen.

## Byggning och körning

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Starta först PD och TiKV. Ange PD-adressen med `--pd-endpoint-li` eller i konfigurationsfilen. Tjänsten använder PD för att tolka nyckelutrymmet och ansluta till TiKV. Vid första skapandet av ett nyckelutrymme måste `--auto-create-keyspace` aktiveras.

Använd `SIGTERM` eller `SIGINT` för att stoppa processen: tjänsten slutar ta emot nya anslutningar, och inaktiva anslutningar stängs efter att ha fått `FATAL 57P01`; aktiva sessioner väntar i högst `--shutdown-grace-ms` och återställs sedan via en avbrotts-token för resursåtervinning.

`/metrics`-värdet `anydb_conn{state="active"|"idle"}` hämtas från varje `ServerStat` och återspeglar antalet aktuella sessioner och väntande anslutningar, inte antalet exekverade instruktioner.

### Felsökningsbyggnation

I arbetsområdet aktiveras optimering på nivå 1 för `anydb_srv` utvecklings- och testbyggningar, med bevarade debuggassertioner och exception unrolling. Detta minskar stackunrolling-tabellen i fulla protokollbyggningar och förhindrar att den överskrider offset-området för macOS kompakta unwind-format.

Servern kan byggas med `cargo build -p anydb_srv --all-features --bin anydbd`. Kör sedan `size -m target/debug/anydbd` för att se storleken på `__eh_frame`.

## Kommandorad

- `--config <PATH>`: Läser konfigurationsfilen `.nt`.
- `--keyspace <NAME>`: Namn på keyspace för API v2, standard `anydb`.
- `--keyspace-id <24-BIT>`: Explicit keyspace-identifierare.
- `--auto-create-keyspace <true|false>`: Skapar keyspace via PD API v2 om det saknas, som standard aktiverat; explicit `false` skriver över standardvärdet.
- `--worker-core-cnt <N>`: Antal SQL-arbetskärnor; dessutom 1 Infra-kärna.
- `--pin-cpu-li <0,2,4>`: Explicit lista över CPU-bindningar.
- `--default-org-timeout <MS>`: skapandeperiodsmall för `CREATE ORG`; standardvärdet `0` innebär ingen begränsning.
- `--tls-mode <disabled|allow|require>`: Säkerhetsläge för överföring; explicit `disabled` skrivs inte om till `allow` av certifikatpar.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Serverns certifikat och privata nyckel.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Adresser för okrypterad respektive separat TLS-lyssning; båda aktiveras samtidigt.
- `--admin-listen <ADDR>`: Adress för administrationssnittet, standard `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port i namnet på den lokala socketfilen.
- `--uds-dir <DIR>`: Katalog för lokala sockets; om den anges lyssnas även `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Tidsperiod för elegant avstängning, standard `30000`.
- `--grpc-compression <none|gzip>` samt `--grpc-gzip-level`, `--grpc-compress-min-byte` och `--grpc-max-decode-byte`: TiKV gRPC-komprimering.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` och `--autoid-ttl-ms`: AutoID-cache.
- `--pd-endpoint-li <A,B>`: Komma-separerade PD-adresser.

Prioriteten är fastställd: kommandorad > `.nt`-fil > inbyggd standard.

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

`autoid.max_entries` och `autoid.max_entry` kan båda användas; de är ekvivalenta.

`default_org_timeout` påverkar endast skapandeperiodsmallen för `CREATE ORG` när ingen tidsgräns uttryckligen anges; det är inte en hård gräns under körning.

## Massinskrivning av förbrukning

`usage.flush_interval_ms` styr intervallet för bakgrundsskrivning av förbrukning till TiKV, standard 60 sekunder. Frågor kontrollerar CPU-tidsgränser i realtid per beräkningsgrupp. De två konfigurationerna är oberoende.

Affärsdatabasen sammanställer trädens CPU-nanosekunder per stabil användar-ID; oidentifierbara användare listas separat. Lagringen beräknas utifrån varje process' lokala nettoförändringar; en gång per minut kontrolleras om förändringen når 128 MB, och resten skickas vid nästa heltimme UTC. Organisationskatalogen och den dedikerade förbrukningsfrågedatabasen ansluts inte till faktureringskön. Diagnostiska statistiker som administrationsgränssnittet visar per roll skrivs inte längre till faktureringsdatabasen.

Samma samlare slår samman inkrement från olika organisationer och börjar mäta tiden efter den första posten. Kontinuerliga frågor skjuter inte upp inslämningen. Vid inaktivitet skrivs ingen databasförbrukning; varje nod i varje motor uppdaterar sin inslämningsstatus endast vid heltimmar. När antalet väntande poster når hälften av kapaciteten, vid explicit uppdatering eller normal avstängning, försöker systemet skicka in data i förväg. En uppdatering delas upp i block per målnyckelutrymme; vid misslyckande återanvänds batchnumret för ett nytt försök.

En PostgreSQL-tjänst med en enda eventloop samlar in inkrement var 10:e sekund tillsammans med hjärtslagen och kontrollerar om de har förfallit. Med standardkonfigurationen kan ett inkrement som precis missat ett hjärtslag behöva vänta upp till cirka 70 sekunder innan inskrivning påbörjas. En flerkärnig tjänst väcker samlaren så snart ett inkrement mottas.

Vid avstängning av en flerkärnig PostgreSQL-tjänst väntas det på att arbetsnukleerna slutför sina uppgifter och tar emot återstående inkrement. Valkey väntar på att skriberaren registrerar sig innan affärslyssnandet startar; vid normal avstängning väntas högst 1 sekund på att töma kön. Vid timeout försöker den ändå skicka in mottagen data och behåller statusen för utebliven rapportering. En process som avslutas onormalt kan förlora oinskickade inkrement. Ett kortare intervall minskar riskfönstret under normal drift men ökar antalet inskrivningar.

## Publicering av förbrukning per databas

En betrodd bakgrundstjänst anropar `server::ledger::publish_database` med förbrukningslagringen för affärsnyckelutrymmet, anslutningen till faktureringsdatabasen, bekräftelsen på databasöppning verifierad via katalogen samt `end_hour`. Varje databas hanteras i tidsordning av en publiceringsuppgift. Vanliga frågor ansluter inte till faktureringsdatabasen.

- `end_hour` är den sista timmen som inte inkluderas i statistiken. Förbrukningen ackumuleras per UTC-kalendermånad; midnatt den första dagen i nästa månad används för att stänga föregående månad.
- Nodstatusen läses automatiskt från en TiKV-snapshot i affärsmotorn. Noder i registreringsfas, aktiva noder och noder med utebliven rapportering deltar alla i kontrollen. Om anropets tidsgräns överskrider den långsammaste nodens bekräftelsetid nekas publiceringen. Använd `TiKvUsageStore::source_progress` för felsökning. Automatisk planering och återställning av uteblivna rapporter i bakgrunden återstår att integrera.
- Standardanvändare behåller ett nollvärde även vid inaktivitet. Förbrukning som inte tilldelats någon användare listas separat med användar-ID 0. Sammanställning på databasnivå och detaljposter hämtas från samma läsning och får inte tas betalt för dubbelt. Vid misslyckad publicering försöks först om samma batch.

Kör `./app/admin/test.sh --ledger` i lagerets rotkatalog. Kräver testavbildning i Docker samt `valkey-server` och `valkey-cli`. Programmets sökväg kan anges med `VALKEY_SERVER`. Skriptet startar tillfälliga instanser av TiKV och Valkey, verifierar återuppspelning med två noder, kapacitet över månadsskiften, avvisning vid saknad rapportering och skrivskyddade frågor. Rensar sig efter avslut. Om `ANYDB_TEST_PD` anges återanvänds ett externt testkluster, och testdata i klustret behålls.

## Verifiera Valkeys bakgrundsinhämtning

Kör `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` och kontrollera att upparbetade uppgifter rensas efter omstart, att bearbetning kan fortsätta omedelbart efter att varje runda nått sin övre gräns samt att skanningen upphör vid inaktivitet. Data i små områden raderas nyckel för nyckel, medan data i stora områden kan samlas ihop och återvinnas i omgångar. Testet verifierar kön för återvinning: antalet bearbetade uppgifter eller lagringsanvändning får inte härledas utifrån antalet gånger en hel sektion raderats.

## Administrationsgränssnitt

- `GET /healthz`: beredskapskontroll som returnerar `ok`.
- `GET /livez`: livskontroll som returnerar `ok`.
- `GET /metrics`: Prometheus-text som inkluderar antal anslutningar, TSO-fördröjning, TiKV `slow_score`, CDC-fördröjning, debiteringsuppdateringar, tillbakagång för paging/bucket, låsupplösning, Region-omförsök samt replikeringsfördröjning. Antalet anslutningar och anropsräkningar hämtas från realtidsräknare i arbetskärnorna och ändras omedelbart efter en fråga.

Varje anslutning till administrationsgränssnittet hanteras i en separat uppgift. Läsning av anfrågehuvuden har en tidsgräns, antalet samtidiga anslutningar är begränsat, och långsamma klienter blockerar inte `/metrics`, `/healthz` eller `/livez`.

## Nätverk och kärna

Lyssnaren aktiverar `SO_REUSEPORT` och `TCP_DEFER_ACCEPT` samt ställer in keep-alive och en best-effort-`TCP_USER_TIMEOUT` för anslutningarna. Den förlitar sig enbart på sysctl-automatisk optimering av `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` utan att begränsa `SO_RCVBUF`, för att undvika att stänga av automatisk optimering av mottagningsfönstret.
