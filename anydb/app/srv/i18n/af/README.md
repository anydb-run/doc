# anydbd

`anydbd` is die dienswagterproses van anydb: dit bind PostgreSQL-luisteraars aan `N` werkkerns, terwyl 'n afsonderlike Infra-kern catalog CDC, GC en fakturering dra, en terselfdertyd die Prometheus-bestuurspunt verskaf.

Dit is gerig op scenario's waarin 'n PostgreSQL-kompatibele diens vir meer as een organisasie op 'n enkele masjien of binne 'n container uitgevoer moet word. Elke werkkern is aan sy eie `SO_REUSEPORT`-luisteraar gekoppel; daar is geen sentrale skeduleerder nie. Elke sessie behoort slegs aan een kern.

Die werlike kluster-opstart gebruik `server::run_topology`: `anydb::run_topology` bou 'n `N + 1`-koppeltopologie (Infra-kern + werkkerns); elke werkkern is aan sy eie luisteraar gekoppel, en die eerste werkkern bedien ook die bestuurskant.

Wanneer verskeie enjin-kenmerke gelyktydig geaktiveer word, bind dieselfde werkkern, benewens die PostgreSQL-luisteraar, ook die standaardpoorte vir die oorblywende enjins volgens die `EngineModuleSpi`-beskrywer (MariaDB `3306`, Oracle `1521`, Valkey `6379`), en alle protokolle deel dieselfde `hio`-gebeurtenislus. Protokolhantering vir nie-PostgreSQL-enjins word later deur die onderskeie diens-crates bygeskakel; die huidige samestelling hanteer luistering, die aantal werkkerns en grasieuse afsluiting.

Die `pg`-kenmerk aktiveer sowel die Wire-diens as die bestuurspunt; wanneer slegs `mariadb`, `oracle` of `valkey` geaktiveer word, bind `serve` slegs die standaardpoort van die betrokke enjin en is die bestuurspunt nie beskikbaar nie. Elke enkele kenmerk kan onafhanklik gekompileer word sonder om onverwante protokolstapels in te sleep.

## Organisasiebeheer en berekeningsgroepe

In 'n toegewyde implementering kan `ANYDB_VALKEY_PLANE=sys` ingestel word om die organisasiekatalogus oop te stel, of `usage` om die verbruiknavrae van dié organisasie oop te stel. Die twee word afsonderlik geïmplementeer en gebruik onafhanklike sleutelruimtes en geloofwaardigheidsbewyse. `ANYDB_VALKEY_PASSWORD` moet tydens opstart verskaf word. Wanneer geen doeleindeteiken ingestel is nie, bied gewone luisteraars hierdie opdragte nie aan nie. `SELECT` kan die doeleindeteiken nie wissel nie. Sien [bestuurskoppelvlak](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) vir besonderhede.

Die gedeaktiveerde status van 'n organisasie word in die stelselsleutelruimte bewaar. Wanneer die PostgreSQL-katalogus en die stelselkatalogus geskei is, teken werkknope addisioneel by die organisasie-meta-inligting in en hervat die intekeninge volgens hul eie vordering. Valkey hergebruik die stelselveranderingsstroom. Nadat deaktivering ingedien is, sluit slegs elke knoop sy ou verbindings wanneer hy die kennisgewing ontvang. Bestuursrekeninge en verbruik-leesrekeninge wat afsonderlik geïmplementeer is, moet apart ontmagtig word.

Die prototipe gebruik nuwe formate vir organisasie- en databasisrekords. By 'n weergaswissel word 'n leë sleutelruimte gebruik, en die berekeningsgroepe en rekeningsregte word herskep. Die diens migreer nie ou data outomaties nie.

Stel `ANYDB_POLICY_SOCKET` en `ANYDB_POLICY_PASSWORD` albei in, sodat PostgreSQL- en Valkey-werkkerns die bestuursdatabasis via 'n plaaslike sokkel kan lees. Gebruik eers `anydb_admin::AdminExt::set_policy_password` om die skryfbeskermde diensrekening te aktiveer. Indien een van die veranderlikes ontbreek of leeg is, word 'n fout gegenereer. Indien geen van die twee ingestel is nie, word die plaaslike standaardgroep gebruik, met 'n CPU-limiet van 1 sekonde per versoek.

Elke werkkern onthou die tydlimiet per organisasie en per gekoppelde gebruiker. Ongekoppelde gebruikers behoort aan die skryfbeskermde groep 1. Die platform gebruik 'n numerieke groepsnommer om die `group`-hasj te konfigureer; organisasierekeninge is skryfbeskermde. Die eerste leesoperasie voeg gelyktydige versoeke saam; by 'n tref in die kas hoef daar nie na die bestuursdatabasis gewag te word nie. Aktiewe gebruikers aktiveer 'n agtergrondverversing nadat die kas 2,5 sekondes vol is, en moet die nuwe waarde verkry nadat 5 sekondes verloop het. Inaktiewe gebruikers aktiveer geen opvraging nie.

Groeplesing sluit 'n touwag van hoogstens 2 sekondes in; die wagtyd word nie by die bedryfs-CPU ingesluit nie. Sonder 'n geldige beleid word uitvoering geweier, en PostgreSQL dra oop transaksies terug. Reeds beginde versoeke behou hul oorspronklike begroting. Groepkonfigurasie verander nie databasisregte of historiese verbruik nie.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Begin eers PD en TiKV. Spesifiseer die PD-adres met `--pd-endpoint-li` of in die konfigurasiebestand. Die diens ontleed die sleutelruimte via PD en maak dan verbinding met TiKV; by die eerste skepping van 'n sleutelruimte moet `--auto-create-keyspace` geaktiveer word.

Stop die proses met `SIGTERM` of `SIGINT`: die diens stop om nuwe verbindings te aanvaar, en ledige verbindings word gesluit nadat hulle `FATAL 57P01` ontvang het; sessies wat nog aktief is, wag hoogstens `--shutdown-grace-ms`, en na die tydsverloop word hulle deur die kansellasietoken teruggerol en vrygestel.

Die `anydb_conn{state="active"|"idle"}` op `/metrics` kom uit elke `ServerStat` en weerspieël die huidige sessies en geparkeerde verbindings, nie die telling van uitgevoerde stellings nie.

### Ontwikkelingsbou

In die werksomgewing aktiveer die ontwikkelings- en toetsboue van `anydb_srv` optimalisering op vlak 1, terwyl ontledings-assertions en uitsondering-ontplooiing behoue word. Dit verklein die stapelontplooiingstabel vir die volledige protokolbou en voorkom dat die verskuiwingsreikwys van macOS se kompakte ontplooiingsformaat oorskry word.

Bou die bediener met `cargo build -p anydb_srv --all-features --bin anydbd`, en voer dan `size -m target/debug/anydbd` uit om die grootte van `__eh_frame` te besigtig.

## Opdragreël

- `--config <PATH>`: Lees die `.nt`-konfigurasielêer.
- `--keyspace <NAME>`: API v2-keyspace-naam, standaard `anydb`.
- `--keyspace-id <24-BIT>`: 'n Eksplisiete keyspace-identifiseerder.
- `--auto-create-keyspace <true|false>`: Skep die keyspace via PD API v2 wanneer dit ontbreek, standaard aangeskakel; 'n eksplisiete `false` skryf die standaardwaarde oor.
- `--worker-core-cnt <N>`: Aantal SQL-werkkerns; daar is ook 1 Infra-kern.
- `--pin-cpu-li <0,2,4>`: Eksplisiete lys van CPU-bindings.
- `--default-org-timeout <MS>`: die skep-sjabloon vir `CREATE ORG`; die standaard `0` beteken geen beperking nie.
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

Die prioriteit is vasgestel as: opdragreël > `.nt`-lêer > ingeboude verstek.

## Konfigurasielêer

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

`autoid.max_entries` en `autoid.max_entry` is albei beskikbaar en is ekwivalent.

`default_org_timeout` beïnvloed slegs die skep-sjabloon wanneer `CREATE ORG` nie uitdruklik 'n limiet verskaf nie; dit is nie 'n harde uitvoeringslimiet nie.

## Grootskaalse verbruikskrywing

`usage.flush_interval_ms` beheer die interval waarteen die agtergrond verbruik na TiKV skryf; die standaard is 60 sekondes. Navrae kontroleer die CPU-limiet in reële tyd per berekeningsgroep. Die twee konfigurasies is onafhanklik.

Die bedryfsdatabasis som die CPU-nanosekondes van draade per stabiele gebruikersnommer op; onherkenbare gebruikers word afsonderlik gelys. Berging word bereken volgens die plaaslike netto verandering per proses; elke minuut word nagegaan of die toename of afname 128 MB bereik het, en die res word by die volgende volle UTC-uur ingedien. Die organisasiekatalogus en die afsonderlike verbruiknavrae-databasis word nie aan die faktureringsry gekoppel nie. Die diagnostiese statistieke wat die bestuurskant per rol vertoon, word nie meer na die faktureringsdatabasis geskryf nie.

Dieselfde versamelaar voeg die inkremente van alle organisasies saam en begin die tydmeting nadat die eerste item ontvang is. Voortgesette navrae stel die indiening nie uit nie. Tydens onaktiwiteit word geen databasisverbruik geskryf nie; elke knoop van elke enjin werk slegs die indieningsvordering by die volgende volle uur by. Wanneer wagitems die helfte van die kapasiteit bereik, by 'n uitdruklike verversing of by 'n normale afsluiting, word 'n vroeë indiening probeer. 'n Enkele verversing word per teikensleutelruimte in blokke verdeel; by mislukking word die batchnommer hergebruik vir 'n herpoging.

'n Enkeëlus-PostgreSQL-diens versamel inkremente en kontroleer of die tydperk verstryk het, elke 10 sekondes saam met die hartklopsein. By die standaardkonfigurasie kan 'n inkrement wat pas die hartklopsein gemis het, tot byna 70 sekondes moet wag voordat skryf begin. 'n Meerkernediens wek die versamelaar op wanneer dit inkremente ontvang.

By 'n meerkern-PostgreSQL-afsluiting wag die diens totdat die werkkerns voltooi en die oorblywende inkremente ontvang word. Valkey wag totdat skrywerskante geregistreer is voordat die bedryfsluister begin; by 'n normale afsluiting wag dit hoogstens 1 sekonde om die tou leeg te maak. By 'n oortyding word die ontvangde data tog ingedien en die ontbrekende-verslagstatus behoue. 'n Ongebruikelike prosesafsluiting kan oningediende inkremente verloor. 'n Korter interval verklein die risikovenster tydens normale bedryf, maar verhoog ook die aantal skryfoperasies.

## Publikering van verbruik per databasis

'n Betroubare agtergrondproses roep `server::ledger::publish_database` aan en verskaf die verbruikberging van die bedryfssleutelruimte, die faktureringsdatabasisverbinding, die deur die katalogus geverifieerde databasis-ontsluitingsbon en `end_hour`. Elke databasis word deur een publikeringstaak in chronologiese volgorde verwerk. Gewone navrae maak nie verbinding met die faktureringsdatabasis nie.

- `end_hour` is die sluitingsuur wat nie by die statistiek ingesluit word nie. Die telling word per UTC-kalendmaand opgebou; om middernag op die eerste dag van die volgende maand word die vorige maand afgesluit.
- Die knoopvordering word outomaties uit 'n TiKV-snuiter van die bedryfsenjin gelees. Geregistreerde, aktiewe en ontbrekende-verslag-knope neem almal aan die verifikasie deel. Indien die versoek se sluitingstyd die bevestigingstyd van die stadigste knoop oorskry, word publikering geweier. Gebruik `TiKvUsageStore::source_progress` vir diagnostiek. Outomatiese agtergrondskeul en herstel van ontbrekende verslae moet nog ingebou word.
- Selfs inaktiewe verstekgebruikers behou 'n nulwaarde. Nietoegeskryfde verbruik word in 'n afsonderlike kolom as gebruikersnommer nul gelys. Die databasistotaal en die besonderhede kom uit dieselfde leesoperasie en mag nie dubbel aangeteken word nie. By 'n publikeringssekering word dieselfde batch eers hergebruik.

Voer `./app/admin/test.sh --ledger` in die repo se wortelkatalogus uit. Die Docker-toetsbeeld, `valkey-server` en `valkey-cli` word benodig. `VALKEY_SERVER` kan gebruik word om die program se pad aan te dui. Die skrip start tydelike TiKV en Valkey om dubbelknooppunt-herspeel, kapasiteit oor maandgrense, weiering weens ontbrekende verslae en slegs-lees-navrae te verifieer, en ruim daarna op. As `ANYDB_TEST_PD` aangedui word, word 'n eksterne toetskluster hergebruik en die toetsdata daarin behou.

## Verifieer Valkey se agtergrond-herwinning

Voer `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` uit en kontroleer of opgehoopte take ná 'n herstart skoongemaak kan word, of elke ronde onmiddellik kan voortgaan nadat die maksimum bereik is, en of skandering tydens onaktiwiteit gestaak kan word. Klein datavolumes word sleutel vir sleutel uitgevee; groot datavolumes kan saamgevoeg en herwin word. Die toets verifieer die herwinningsry; die aantal verwerkte take of die bergingsgebruik mag nie afgelei word uit die aantal kere wat 'n hele segment nie uitgevee kon word nie.

## Bestuurskant

- `GET /healthz`: gereedheidskontrole, gee `ok` terug.
- `GET /livez`: lewenskontrole, gee `ok` terug.
- `GET /metrics`: Prometheus-tekst, insluitend aantal verbindings, TSO-vertraging, TiKV se `slow_score`, CDC-vertraging, faktureringsopskrywing, paging/bucket-terugval, slotontleding, Region-hernierings en replikasievertraging. Die aantal verbindings en versoektellings kom van werkkerne se werklike-telers en verander onmiddellik ná die navraag.

Elke bestuurskantverbinding word in 'n onafhanklike taak verwerk; leesversoekkoppe het 'n tydperklimiet, en die aantal gelyktydige verbindings is beperk. Stadige kliënte sal `/metrics`, `/healthz` of `/livez` nie blokkeer nie.

## Netwerk en kern

Die aanhoorder skakel `SO_REUSEPORT` en `TCP_DEFER_ACCEPT` in en stel keep-alive asook 'n best-moes `TCP_USER_TIMEOUT` vir verbindings in. Dit staat slegs op outomatiese sysctl-aanpassing van `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, beperk nie `SO_RCVBUF` nie, om te voorkom dat outomatiese aanpassing van die ontvangsvenster afgeskakel word.
