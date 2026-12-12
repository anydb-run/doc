# anydbd

`anydbd` on anydb:n palvelun vartio-ohjelma: se sitoo PostgreSQL-kuuntelijat `N` työsäikeelle, erillinen Infra-säie käsittelee catalog CDC:n, GC:n ja laskutuksen sekä tarjoaa samalla Prometheus-hallintapäätepisteen.

Palvelu on tarkoitettu tilanteisiin, joissa yhdellä laitteella tai kontissa on ajettava useamman vuokran PostgreSQL-yhteensopiva palvelu. Jokainen työsäie sitoutuu omaan `SO_REUSEPORT`-kuuntelijaansa, eikä keskitettyä ajoitusta ole; jokainen istunto kuuluu vain yhdelle säikeelle.

Todellisen klusterin käynnistys tapahtuu `server::run_topology`-funktiolla: `anydb::run_topology` luo `N + 1` sidonnan topologian (Infra-säie + työsäikeet), jokainen työsäie sitoutuu omaan kuuntelijaansa, ja ensimmäinen työsäie vastaa myös hallintapäätepisteestä. `--mock`-määritys käyttää edelleen yksisäkeistä `serve`-toimintoa determinististen testien suorittamista varten.

Kun useita moottoritoimintoja otetaan käyttöön samanaikaisesti, sama työsäie sitoo PostgreSQL-kuuntelijan lisäksi muiden moottorien oletusportit `EngineModuleSpi`-kuvausten mukaisesti (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Kaikki protokollat jakavat saman `hio`-tapahtumasyklin. PostgreSQL-ulkopuolisten moottorien protokollien käsittely liitetään myöhemmin omiin palvelukoreihinsa; nykyinen kokoonpano vastaa kuuntelusta, työsäikeiden määrästä ja hienovaraisesta sammutuksesta.

`pg`-toiminto ottaa käyttöön sekä Wire-palvelun että hallintapäätepisteen. Kun käytössä on vain `mariadb`, `oracle` tai `valkey`, `serve` sitoutuu ainoastaan kyseisen moottorin oletusporttiin, eikä hallintapäätepistettä ole saatavilla. Jokainen yksittäinen toiminto voidaan kääntää erikseen ilman tarpeettomien protokollakasojen hankkimista.

## Mukautetut lisäosat

`ServerApp` lataa oletusarvoisesti kaikki nykyisillä toiminnoilla käytettävissä olevat sisäänrakennetut laajennukset ja voi lisäksi käyttää mukautettuja laajennuksia. Tilattomat lisäosat asennetaan automaattisesti käynnistyksen yhteydessä `with_auto_plugin`-toiminnolla, kun taas `with_plugin` ainoastaan rekisteröi laajennuksen ja odottaa `CREATE EXTENSION`-komentoa:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Mukautetun laajennuksen esimerkki")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Lisäosissa, jotka säilyttävät säiekohtaista tilaa kuten `Rc`- tai `Cell`-tymiä, käytetään `with_plugin_factory`- tai `with_auto_plugin_factory`-toimintoja. Tehtaan suljettu funktio välitetään säikeiden välillä, eikä itse lisäosan tarvitse toteuttaa `Send`-rajapintaa; jokainen työsäie luo sen instanssin uudelleen:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Täydellinen esimerkki on tiedostossa `examples/custom_plugin.rs`.

Tarpeettomat sisäänrakennetut laajennukset voidaan poistaa `Cargo.toml`-tiedostosta samalla, kun tarvittavat moottoritoiminnot säilytetään:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Käännä mukaan vain ne `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` ja `hstore` -laajennukset, jotka otetaan käyttöön; käyttämättömät laajennukset ja niiden riippuvuudet eivät sisälly suoritettavaan tiedostoon.

## Kääntäminen ja suoritus

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` käyttää prosessin sisäistä determinististä klusteria, mikä soveltuu hyvin kehitykseen ja integraatiotesteihin. Ilman tätä parametria ohjelma lukee `--pd-endpoint-li`-parametrin, jonka avulla PD hakee keyspace-tiedot, löytää tallennuspaikat ja luo todellisen TiKV-asiakkaan.

Prosessin sammutus tapahtuu lähettämällä `SIGTERM`- tai `SIGINT`-signaali: palvelu lopettaa uusien yhteyksien vastaanottamisen, ja vapaat yhteydet suljetaan saatuaan `FATAL 57P01`-virheen. Edelleen aktiiviset istunnot odotetaan enintään `--shutdown-grace-ms`-määräajan, jonka jälkeen ne keskeytetään keskeytystokenin avulla ja resurssit vapautetaan.

`/metrics`-päätepisteen `anydb_conn{state="active"|"idle"}`-arvot poimitaan eri `ServerStat`-tietueista ja kuvaavat nykyisten istuntojen sekä odottavien yhteyksien määrää, eivät lausekkeiden suoritusmääriä.

## Komentorivi

- `--config <PATH>`: lukee `.nt`-määritystiedoston.
- `--keyspace <NAME>`: API v2 -keyspacen nimi; oletusarvo on `anydb`.
- `--keyspace-id <24-BIT>`: eksplisiittinen keyspace-tunniste.
- `--auto-create-keyspace <true|false>`: luo keysacen PD API v2:n kautta, jos sitä ei löydy; oletusarvo on päällä. Eksplisiittinen `false` korvaa oletusarvon.
- `--worker-core-cnt <N>`: SQL-työsäikeiden määrä; lisäksi käytetään yhtä Infra-säiettä.
- `--pin-cpu-li <0,2,4>`: eksplisiittinen CPU-sidontalistaus.
- `--default-tenant-timeout <MS>`: `CREATE TENANT`-luontiprosessin oletusaikakatkaisu; `0` tarkoittaa rajatonta aikaa.
- `--tls-mode <disabled|allow|require>`: siirtotietoturvan toimintatila; eksplisiittinen `disabled` ei muutu `allow`-tilaksi varmenteparin käsittelyn yhteydessä.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: palvelimen varmenne ja yksityisavain.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: selkokielisen ja erillisen TLS-kuuntelun osoitteet; molemmat ovat voimassa samanaikaisesti.
- `--admin-listen <ADDR>`: hallintapäätepisteen osoite; oletusarvo on `127.0.0.1:9187`.
- `--pg-port <PORT>`: paikallisen soketin tiedostoon sisältyvä portti.
- `--uds-dir <DIR>`: paikallisten sokettien hakemisto; määritettäessä kuunnellaan lisäksi `.s.PGSQL.<port>`-soketteja.
- `--shutdown-grace-ms <MS>`: sammutuksen armoaika; oletusarvo on `30000`.
- `--grpc-compression <none|gzip>` sekä `--grpc-gzip-level`, `--grpc-compress-min-byte` ja `--grpc-max-decode-byte`: TiKV:n gRPC-puristusasetukset.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` ja `--autoid-ttl-ms`: AutoID-välimuistin asetukset.
- `--pd-endpoint-li <A,B>`: pilkuin erotetut PD-osoitteet.
- `--mock`: käyttää prosessin sisäistä determinististä klusteria.

Etusijajärjestys on kiinteä: komentorivi > `.nt`-tiedosto > sisäänrakennettu oletusarvo.

## Konfiguraatiotiedosto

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

Sekä `autoid.max_entries` että `autoid.max_entry` ovat käytettävissä, ja ne ovat keskenään ekvivalentteja.

`default_tenant_timeout` vaikuttaa ainoastaan `CREATE TENANT`-operaation luontimallipohjaan, kun rajaa ei määritellä eksplisiittisesti; se ei ole suoritusajan ehdoton yläraja.

## Hallintapääte

- `GET /healthz`: Valmiustarkistus, palauttaa `ok`.
- `GET /livez`: Toimintavarmistustarkistus, palauttaa `ok`.
- `GET /metrics`: Prometheus-tekstimuotoiset metrikat, jotka sisältävät yhteysmäärän, TSO-viiveen, TiKV:n `slow_score`-arvon, CDC-viiveen, laskutuksen tyhjennystoiminnan, paging-/bucket-taantuman, lukkojen tarkastelun, Region-uusintayritykset ja kopiointiviiveen. Yhteysmäärä ja pyyntöjen lukumäärä perustuvat työydinten reaaliaikaisiin laskureihin ja muuttuvat välittömästi kyselyn jälkeen.

Jokainen hallintapääteyhteys käsitellään omassa tehtävässä. Lukuvaatimusten otsikoille asetetaan aikakatkaisu, ja samanaikaisten yhteyksien määrälle on yläraja. Hitaat asiakkaat eivät estä `/metrics`-, `/healthz`- tai `/livez`-pyyntöjä.

## Verkko ja ydin

Kuuntelija ottaa käyttöön `SO_REUSEPORT`- ja `TCP_DEFER_ACCEPT`-asetukset sekä määrittää yhteyksille keep-aliven ja parhaan mahdollisen `TCP_USER_TIMEOUT`-arvon. Se luottaa ainoastaan sysctl:n automaattiseen optimointiin (`tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`), eikä rajoita `SO_RCVBUF`-asetusta, jotta vastaanottoikkunan automaattinen optimointi ei poistuisi käytöstä.
