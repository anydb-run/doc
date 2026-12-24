# anydbd

`anydbd` on anydb:n palvelun vartio-ohjelma: se sitoo PostgreSQL-kuuntelijat `N` työsäikeelle, erillinen Infra-säie käsittelee catalog CDC:n, GC:n ja laskutuksen sekä tarjoaa samalla Prometheus-hallintapäätepisteen.

Palvelu on suunnattu tilanteisiin, joissa yhdellä koneella tai kontissa on ajettava useiden organisaatioiden PostgreSQL-yhteensopivia palveluita. Jokainen työsäie sitoutuu omaan `SO_REUSEPORT`-kuuntelijaansa ilman keskitettyä sovittajaa; kukin istunto kuuluu vain yhdelle säikeelle.

Todellisen klusterin käynnistys käyttää `server::run_topology`-reittiä: `anydb::run_topology` luo `N + 1`-sidosverkoston (Infra-säie + työsäikeet), joista kukin työsäie sitoutuu omaan kuuntelijaansa, ja ensimmäinen työsäie vastaa myös hallintapäätepisteestä.

Kun useita moottoritoimintoja otetaan käyttöön samanaikaisesti, sama työsäie sitoo PostgreSQL-kuuntelijan lisäksi muiden moottorien oletusportit `EngineModuleSpi`-kuvausten mukaisesti (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Kaikki protokollat jakavat saman `hio`-tapahtumasyklin. PostgreSQL-ulkopuolisten moottorien protokollien käsittely liitetään myöhemmin omiin palvelukoreihinsa; nykyinen kokoonpano vastaa kuuntelusta, työsäikeiden määrästä ja hienovaraisesta sammutuksesta.

`pg`-toiminto ottaa käyttöön sekä Wire-palvelun että hallintapäätepisteen. Kun käytössä on vain `mariadb`, `oracle` tai `valkey`, `serve` sitoutuu ainoastaan kyseisen moottorin oletusporttiin, eikä hallintapäätepistettä ole saatavilla. Jokainen yksittäinen toiminto voidaan kääntää erikseen ilman tarpeettomien protokollakasojen hankkimista.

## Organisaatiohallinta ja laskentaryhmät

Erillisessä käyttöönotossa `ANYDB_VALKEY_PLANE=sys` voi avata organisaatiohakemiston tai `usage` voi avata kyseisen organisaation käyttömäärien tarkastelun. Nämä otetaan käyttöön erikseen, ja ne käyttävät erillisiä avainavarastoja ja tunnustietoja. Käynnistyksen yhteydessä `ANYDB_VALKEY_PASSWORD` on annettava. Jos käyttötarkoitusta ei ole määritetty, tavalliset kuuntelijat eivät tarjoa näitä komentoja. `SELECT` ei voi vaihtaa käyttötarkoitusta. Katso [hallintaliittymä](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Organisaation poistettu tila tallennetaan järjestelmän avainavarastoon. Kun PostgreSQL-hakemisto ja järjestelmähakemisto pidetään erillään, työsolmut seuraavat lisäksi organisaatioiden metatietoja ja jatkavat tilausten palauttamista oman etenemisensä mukaisesti. Valkey käyttää uudelleen järjestelmän muutostietovirtaa. Kun organisaation poistaminen on vahvistettu, solmut sulkevat vanhat yhteydet vasta saatuansa ilmoituksen. Erillisessä käyttöönotossa hallintotileiltä ja käyttömäärien lukutileiltä on peruutettava oikeudet erikseen.

Prototyypissä käytetään uusia organisaatio- ja tietokantatietueiden muotoja. Versiota vaihdettaessa käytetään tyhjää avainavarastoa, ja laskentaryhmät sekä käyttäjäoikeudet alustetaan uudelleen. Palvelu ei siirrä vanhoja tietoja automaattisesti.

Kun sekä `ANYDB_POLICY_SOCKET` että `ANYDB_POLICY_PASSWORD` on määritetty, PostgreSQL- ja Valkey-työsäikeet voivat lukea hallintokirjastoa paikallisen soketin kautta. Ota ensin palvelun vain-luku-tileille käyttöoikeus komennolla `anydb_admin::AdminExt::set_policy_password`. Jos jokin muuttujista puuttuu tai on tyhjä, ilmenee virhe. Jos kumpaakaan ei ole määritetty, käytetään paikallista oletusryhmää, ja yhden pyynnön CPU-rajaksi tulee 1 sekunti.

Kukin työsäie välimuistii aikarajoja organisaation ja siihen sidottujen käyttäjien perusteella. Sidottamattomat käyttäjät kuuluvat vain-luku-ryhmään 1. Alusta määrittää `group`-hashtausnumeerot numeroryhmien avulla, ja organisaation tilet ovat vain-luku-tilassa. Ensimmäisen lukukerran yhteydessä samanaikaiset pyynnöt yhdistetään, ja välimuistiosuman osuessa kohdalle hallintokirjastoa ei tarvitse odottaa. Aktiivisten käyttäjien kohdalla taustapäivitys käynnistyy, kun välimuisti on ollut täynnä 2,5 sekuntia, ja uusi arvo on haettava viimeistään 5 sekunnin kuluttua. Lepotilassa olevat käyttäjät eivät käynnistä kyselyä.

Ryhmälukemiseen sisältyy enintään 2 sekunnin jonotus, jota ei lasketa liiketoiminnan CPU-kulutukseen. Jos voimassa olevaa käytäntöä ei ole, suoritus estetään, ja PostgreSQL peruuttaa avoinna olevat transaktiot. Jo alkaneet pyynnöt jatkavat alkuperäisellä budjetilla. Ryhmän määrittäminen ei muuta kirjaston käyttöoikeuksia eikä aiempia käyttömääriä.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Käynnistä ensin PD ja TiKV. Määritä PD-osoite parametrilla `--pd-endpoint-li` tai konfiguraatiotiedostossa. Palvelu hakee avainavaraston tiedot PD:n kautta ja muodostaa yhteyden TiKV:hen. Kun avainavarasto luodaan ensimmäistä kertaa, `--auto-create-keyspace` on otettava käyttöön.

Prosessin sammutus tapahtuu lähettämällä `SIGTERM`- tai `SIGINT`-signaali: palvelu lopettaa uusien yhteyksien vastaanottamisen, ja vapaat yhteydet suljetaan saatuaan `FATAL 57P01`-virheen. Edelleen aktiiviset istunnot odotetaan enintään `--shutdown-grace-ms`-määräajan, jonka jälkeen ne keskeytetään keskeytystokenin avulla ja resurssit vapautetaan.

`/metrics`-päätepisteen `anydb_conn{state="active"|"idle"}`-arvot poimitaan eri `ServerStat`-tietueista ja kuvaavat nykyisten istuntojen sekä odottavien yhteyksien määrää, eivät lausekkeiden suoritusmääriä.

### Vianmääritysrakennukset

Työalueella `anydb_srv`:n kehitys- ja testirakennuksissa käytetään ensimmäisen tason optimointia, mutta vianmääritysvaateet ja poikkeusten laajennukset säilytetään. Näin kokonaisprotokollarakennuksen pinolaajennustaulukko pienenee, jotta se ei ylittäisi macOSin kompaktin laajennusmuodon siirtymärajaa.

Palvelin voidaan rakentaa komennolla `cargo build -p anydb_srv --all-features --bin anydbd`, minkä jälkeen `size -m target/debug/anydbd` näyttää `__eh_frame`-alueen koon.

## Komentorivi

- `--config <PATH>`: lukee `.nt`-määritystiedoston.
- `--keyspace <NAME>`: API v2 -keyspacen nimi; oletusarvo on `anydb`.
- `--keyspace-id <24-BIT>`: eksplisiittinen keyspace-tunniste.
- `--auto-create-keyspace <true|false>`: luo keysacen PD API v2:n kautta, jos sitä ei löydy; oletusarvo on päällä. Eksplisiittinen `false` korvaa oletusarvon.
- `--worker-core-cnt <N>`: SQL-työsäikeiden määrä; lisäksi käytetään yhtä Infra-säiettä.
- `--pin-cpu-li <0,2,4>`: eksplisiittinen CPU-sidontalistaus.
- `--default-org-timeout <MS>`: `CREATE ORG`-luontivaiheen malli. Oletusarvo `0` tarkoittaa rajatonta aikaa.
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

Etusijajärjestys on kiinteä: komentorivi > `.nt`-tiedosto > sisäänrakennettu oletusarvo.

## Konfiguraatiotiedosto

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

Sekä `autoid.max_entries` että `autoid.max_entry` ovat käytettävissä, ja ne ovat keskenään ekvivalentteja.

`default_org_timeout` vaikuttaa vain `CREATE ORG`-luontivaiheen malliin, kun rajaa ei ole annettu eksplisiittisesti. Se ei ole suoritusajan ehdoton yläraja.

## Käyttömäärien eräkirjaus

`usage.flush_interval_ms` määrittää taustaprosessin välin, jolla käyttömäärät kirjoitetaan TiKV:hen. Oletusarvo on 60 sekuntia. Kyselyt tarkistavat CPU-rajat reaaliajassa laskentaryhmittäin. Nämä kaksi asetusta toimivat toisistaan riippumatta.

Liiketoimintakirjasto summaa säikeiden CPU-nanosekunnit vakailla käyttäjänumeroilla, ja tunnistamattomat käyttäjät lasketaan omassa sarakkeessaan. Tallennus lasketaan kunkin prosessin paikallisen nettomuutoksen perusteella; kerran minuutissa tarkistetaan, onko muutos saavuttanut 128 MB, ja ylimääräinen määrä lähetetään vasta UTC:n täystunnin yhteydessä. Organisaatiohakemiston ja käyttömäärien tarkastelun erillisiä kirjastoja ei liitetä veloitusjonoon. Hallintapäätepisteen roolikohtaiset diagnostiikkatilastot eivät enää tallennu veloituskirjastoon.

Sama kerääjä yhdistää eri organisaatioiden lisäykset ja aloittaa ajastuksen saadessaan ensimmäisen lisäyksen. Jatkuvat kyselyt eivät viivästytä lähetyksiä. Lepotilassa käyttömääriä ei kirjoiteta tietokantaan, ja jokaisen moottorin jokainen solmu päivittää lähetysprogres­sinsa vain täystuntien yhteydessä. Ennen täyttä tuntia lähetys yritetään, jos kirjoitettavien kohteiden määrä saavuttaa puolet kapasiteetista, jos tehdään eksplisiittinen tyhjennys tai palvelu sammutetaan normaalisti. Yksi tyhjennys jaetaan kohdeavainavaraston mukaan lohkoiksi, ja epäonnistumisen jälkeen sama eränumero käytetään uudelleen.

Yhdellä tapahtumalohkolla toimiva PostgreSQL-palvelu kerää lisäykset sykkeen mukaisesti 10 sekunnin välein ja tarkistaa, onko määräaika umpeutunut. Oletusasetuksilla juuri sykkeen menettänyt lisäys voi joutua odottamaan kirjoittamisen aloittamista jopa noin 70 sekuntia. Monisäiepalvelu herättää kerääjän heti saadessaan lisäyksen.

Kun monisäie-PG sammutetaan, se odottaa työsäikeiden suorituksen päättymistä ja vastaanottaa jäljelle jääneet lisäykset. Valkey odottaa kirjoittavan osapuolen rekisteröitymistä ennen liiketoiminnan kuuntelun aloittamista ja odottaa normaalin sammutuksen yhteydessä enintään 1 sekunnin jonon tyhjentämistä. Ajan ylittyessä se yrittää silti lähettää vastaanotetut tiedot ja säilyttää puuttuvan raportoinnin tilan. Prosessin äkillinen poistuminen voi johtaa lähettämättömien lisäysten menettämiseen. Lyhyempi väli pienentää normaalin toiminnan riskiaikaa, mutta lisää myös kirjoituskertoja.

## Kunkin tietokannan käyttömäärien julkaiseminen

Luotettava taustajärjestelmä kutsuu `server::ledger::publish_database` ja antaa sille liiketoiminnan avainavaraston käyttömäärien tallennuspaikan, veloituskirjaston yhteyden, hakemistolla vahvistetun tietokannan avaamisvahvistuksen sekä `end_hour`-parametrin. Jokainen tietokanta käsitellään erillisellä julkaisutehtävällä ajallisesti järjestyksessä. Tavalliset kyselyt eivät muodosta yhteyttä veloituskirjastoon.

- `end_hour` määrittää viimeisen tunnin, jota ei sisällytetä tilastointiin. Arvot lasketaan UTC:n mukaisina kalenterikuukausina, ja seuraavan kuukauden ensimmäinen päivä kello 00.00 käytetään edellisen kuukauden lopputilitykseen.
- Solmujen eteneminen luetaan automaattisesti liiketoimintamoottorin TiKV-kuvasta. Rekisteröityneet, aktiiviset ja raportoinnista puuttuvat solmut osallistuvat kaikki tarkastukseen. Julkaiseminen estetään, jos pyynnön määräaika ylittää hitaimman solmun vahvistusajan. Ongelma voidaan selvittää komennolla `TiKvUsageStore::source_progress`. Taustajärjestelmän automaattinen ajoitus ja puuttuvan raportoinnin korjaus on vielä liitettävä järjestelmään.
- Oletuskäyttäjille tallennetaan nolla-arvo myös lepotilassa. Määrittämättömät käyttömäärät lasketaan omassa sarakkeessa käyttäjänumerolla nolla. Koko tietokannan yhteenveto ja yksityiskohdat saadaan samalta lukukerralta, joten niitä ei saa laskea uudelleen. Julkaisun epäonnistuessa samaa erää yritetään ensin uudelleen.

Suorita `./app/admin/test.sh --ledger` varaston juurihakemistossa. Tarvitaan Docker-testikuvaa sekä `valkey-server` ja `valkey-cli`. Ohjelman polun voi määrittää muuttujalla `VALKEY_SERVER`. Skripti käynnistää väliaikaiset TiKV- ja Valkey-instanssit, tarkistaa kahden solmun uudelleen toiston, kuukausirajan ylittävän kapasiteetin, puuttuvan raportoinnin hylkäämisen ja vain-luku-kyselyt. Kun skripti päättyy, resurssit puhdistetaan. Kun `ANYDB_TEST_PD` määritetään, ulkoista testiklusteria käytetään uudelleen ja sen sisältämä testidata säilytetään.

## Valkeyn taustapuhdistuksen tarkistus

Suorita `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` ja tarkista, tyhjenevätkö uudelleenkäynnistyksen jälkeen kertyneet tehtävät, jatkuvatko kierrokset välittömästi rajan saavutettua sekä pysähtyykö skannaaminen välittömästi kun järjestelmä on tyhjillään. Pienet tietomäärät poistetaan avain kerrallaan, suuret tietomäärät voidaan puhdistaa yhdistettynä. Testi tarkistaa puhdistettavien tietojen jonon; käsiteltyjen tehtävien määrää tai tallennustilan käyttöä ei voi päätellä poistettujen kokonaisten osuuksien lukumäärästä.

## Hallintapääte

- `GET /healthz`: Valmiustarkistus, palauttaa `ok`.
- `GET /livez`: Toimintavarmistustarkistus, palauttaa `ok`.
- `GET /metrics`: Prometheus-tekstimuotoiset metrikat, jotka sisältävät yhteysmäärän, TSO-viiveen, TiKV:n `slow_score`-arvon, CDC-viiveen, laskutuksen tyhjennystoiminnan, paging-/bucket-taantuman, lukkojen tarkastelun, Region-uusintayritykset ja kopiointiviiveen. Yhteysmäärä ja pyyntöjen lukumäärä perustuvat työydinten reaaliaikaisiin laskureihin ja muuttuvat välittömästi kyselyn jälkeen.

Jokainen hallintapääteyhteys käsitellään omassa tehtävässä. Lukuvaatimusten otsikoille asetetaan aikakatkaisu, ja samanaikaisten yhteyksien määrälle on yläraja. Hitaat asiakkaat eivät estä `/metrics`-, `/healthz`- tai `/livez`-pyyntöjä.

## Verkko ja ydin

Kuuntelija ottaa käyttöön `SO_REUSEPORT`- ja `TCP_DEFER_ACCEPT`-asetukset sekä määrittää yhteyksille keep-aliven ja parhaan mahdollisen `TCP_USER_TIMEOUT`-arvon. Se luottaa ainoastaan sysctl:n automaattiseen optimointiin (`tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`), eikä rajoita `SO_RCVBUF`-asetusta, jotta vastaanottoikkunan automaattinen optimointi ei poistuisi käytöstä.
