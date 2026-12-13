# anydb_pg_server

anydb:n PostgreSQL 19 -istunnon tilakone: tunnistautuminen ja kirjautuminen, SQL- ja replikointiprotokollien reititys, viisi aikakatkaisutyyppiä sekä tyhjien yhteyksien pysäköinti.

## Mitä ongelmaa ratkaistaan

`pg/net` hoitaa vain bittien lähettämisen ja vastaanottamisen sekä TLS-kättelyn. Moottori paljastaa ainoastaan SQL- ja replikointirajapinnat, joiden väliltä puuttuu vielä protokollan tilakone. Tämä crate täydentää puuttuvan kerroksen: se käsittää `StartupMessage`-viestin kirjautumispyynnöksi, suorittaa tenant-reitityksen kautta SCRAM-SHA-256-tunnistautumisen ja ohjaa sen jälkeen seuraavat paketit syntaksin perusteella joko `SqlSessionSpi`- tai `ReplHandlerSpi`-rajapinnalle.

Istunto pysyy aina siinä `hio`-ytimessä, joka vastaanotti yhteyden. Suoritusajassa ei käytetä ydinten välistä lukkoja, atomisia muuttujia eikä jaettua istuntotilaa; tyhjille yhteyksille ei säilytetä edes tehtäviä tai aikastimia.

## Arkkitehtuuri

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> tenant-, tietokanta- ja roolien metatiedot
      |
      +-- SqlSessionSpi      yksinkertaiset kyselyt, laajennetut kyselyt, suoritus ja peruutus
      +-- ReplHandlerSpi     replication=database-komennot sekä CopyBoth-virrat
```

`Server<S, R, A>` käyttää kolmea yleismuotoista SPI:tä: `S` suorittaa SQL-kyselyjä, `R` käsittelee replikointia ja `A` tulkkee kirjautumistiedot sekä tarkistaa yhteyskiintiöt. Lisäksi `SessionOpenSpi` luo `S`- ja `R`-instanssit onnistuneen tunnistautumisen jälkeen.

`Server::stat()` palauttaa kyseisen ytimen `ServerStat`-tiedot, joista `active()` kertoo rekisteröityjen istuntojen määrän ja `idle()` pysäköityjen yhteyksien määrän. Molemmat ovat `Cell`-laskureita, joten samalla reaktorilla toimiva hallintakomponentti voi lukea ne suoraan.

## Sileä sammutus

Kun `stop`-toiminto käynnistyy, vastaanottotehtävä poistuu ja `Server::run` suorittaa seuraavat vaiheet peräkkäin:

1. Se poimii jokaisen tyhjien yhteyksien luettelosta, lähettää `FATAL 57P01`-virheen (`terminating connection due to administrator command`), sulkee yhteyden ja vapauttaa paikan;
2. Se odottaa enintään `ServerCfg::shutdown_grace`-ajan (oletusarvo 30 sekuntia), että aktiiviset istunnot saavat työnsä päätökseen;
3. Ajanjakson umpeuduttua se kutsuu `CancelRegistry::abort_all`-metodia edelleen rekisteröidyille istunnoille, jotta suorittimet peruuttavat käynnissä olevat toiminnot;
4. Istunnot tarkkailevat keskeytysmerkkejä myös kahden ruudun välisen odotuksen aikana, joten sammutus tai peruutus voi herättää lukutoiminnan ja saada sen suorittamaan peruutuksen ensin. Edelleen estyneet istunnot peruutetaan tehtäväohjainten kautta, jotta sammutus ei jää loputtomaan odotukseen.

## Käyttö

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Rakennetaan kerran kutakin ydintä kohti; CancelCfg on valinnainen ja tarvitaan ydinten välisiin CancelRequest-pyyntöihin.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // Kutsuja määrittää listenerin net-kirjastolla. Katso examples ja integraatiotestit.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` muuntaa `Disabled`-asetuksen tilaksi, jossa ei käytetä varmenteita ja `SSLRequest`-viestiin vastataan `N`:llä. Se viivästyttää `Require`-asetuksen hylkäyksen aloituspaketin käsittelyvaiheeseen, jolloin asiakkaalle voidaan palauttaa `28000`-virhe sen sijaan, että yhteys katkaistaisiin välittömästi.

## Käynnistys ja kirjautuminen

`StartupMessage` tukee parametreja `user`, `database`, `options`, `tenant` sekä `replication=database`.

Pääversion on oltava 3. Jos sivuversio on suurempi kuin 3.2, se alennetaan 3.2:een ja ensin lähetetään `NegotiateProtocolVersion`. Myös tuntemattomat `_pq_.`-etuliitteiset käynnistysparametrit ilmoitetaan tämän viestin kautta, jotta asiakas voi päätellä, mitkä protokollalaajennukset eivät hyväksytty.

Tenant-lähde määritetään seuraavassa prioriteteissa:

1. TLS SNI:n `<tenant>.domain`;
2. `options -c tenant=...` tai `-c anydb.tenant=...`;
3. Yhdistetty roolinimi `<role>@<tenant>`;
4. Oletus tenant yksittäisen tenantin tai upotetun käyttöönoton määrityksestä.

`EngineAuthSpi` palauttaa `(tenant_id, name)`-avaimella tenant-eristetyt roolit, tietokannat ja aikakatkaisurajat. Sen jälkeen tarkistetaan arvo `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`, ja ylityksen yhteydessä palautetaan `53300`.

Tunnistautumisessa käytetään aina SCRAM-SHA-256:tta, ja tarkistuskoodi otetaan roolin `TenantRole.credential`-kentästä. Jos roolin `rolvaliduntil` (`TenantRole.valid_until_us`) voimassaoloaika on umpeutunut, yhteys hylätään myös `28P01`-virheellä. Asiakas ei pysty erottamaan tästä, johtuiko hylkäys väärästä salasanasta vai vanhentuneista tunnustiedoista. Onnistuneen tunnistautumisen jälkeen lähetetään PG 19 -järjestyksessä `server_version=19.0`, `server_version_num=190000`, koodaus, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ja `is_superuser`, minkä jälkeen lähetetään `BackendKeyData` ja ensimmäinen `ReadyForQuery`.

`SessionIdentity` kirjoitetaan kerran tunnistautumisen yhteydessä, ja sitä jaetaan `Rc<SessionIdentity>`-viittauksena aktiivisten ja pysäköityjen istuntojen välillä. Sen sisältämä tietokannan nimi on pelkkä nimi ja vastaa hakemistossa olevaa `pg_database.datname`-arvoa.

## Kyselyprotokolla

Yksinkertaiset kyselyt jaetaan ylätasolla esiintyvien puolipisteiden mukaan. Jaossa käytetään `anydb_parser`-kirjaston leksikointityökalua, joten lainausmerkkien, dollariviittauksien, kommenttien ja eskaapamerkkien sisältämien merkkijonojen puolipisteet eivät aiheuta virheellistä jakamista. Yksikin virhe keskeyttää kaikkien seuraavien lauseiden käsittelyn.

Laajennetut kyselyt tukevat `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` ja `Sync`-toimintoja. Virheen jälkeen kaikki paketit ohitetaan seuraavaan `Sync`-viestiin asti. Jos `Execute` saavuttaa `max_row`-rajan, palautetaan `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` palauttaa transaktiokomennon ulkopuolella `25001`-virheen, mutta transaktion sisällä se välittää komennon suorittimelle, joka yhdistää sen koko klusterin snapshottiin.

## Replikoinnin reititys

`replication=database`-yhteyttä ei siirretä kokonaisuudessaan replikointikerrokselle. Jokainen yksinkertainen kyselyosuus tarkistetaan ensin replikointikomennoksi: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` ja vastaavat ohjautuvat `ReplHandlerSpi`-komponentille, kun taas muut pysyvät SQL-kyselyinä. Samalla yhteydellä voidaan suorittaa peräkkäin `BEGIN`, `COPY ... TO STDOUT` ja `START_REPLICATION`, jotta tuetaan PG 19:n `CreateSubscription`-toimintoa ja tablesyncia.

`START_REPLICATION`-komennon palauttama virta koodataan muodoilla `CopyBothResponse`, `CopyData`, `CopyDone` ja `CommandComplete`, samalla kun tilauksen puolelta vastaanotetaan `StandbyStatusUpdate`-viestejä.

## Aikakatkot

Kaikki viisi GUC-arvoa lasketaan funktion `EffectiveTimeout::resolve(session, tenant, database, role)` avulla, ja jokainen kerros ottaa pienimmän nollasta poikkeavan arvon. `0` tarkoittaa vain sitä, ettei kyseiselle kerrokselle ole asetettu arvoa, eikä se voi poistaa ylempien kerrosten ylärajaa; järjestelmällä ei ole yleistä kovaa suoritusajan ylärajaa.

| GUC | SQLSTATE | Taso |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; aikaa mitataan vain todellisen lukkojonotuksen aikana, ja jos se päättyy samaan aikaan lauselon kanssa, lukkoa koskeva aikakatko valitaan ensisijaisesti |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Aikakatkot, peruutukset ja katkaisut käynnistävät ensin `AbortToken`-ilmoituksen ja kutsuvat sen jälkeen `abort_and_rollback()`-funktiota vapauttaakseen pessimistiset lukot sekä vahvistamattomat transaktiot.

Vuokralaisen, tietokannan ja roolin ylärajat kirjoitetaan kirjautumisen yhteydessä muuttumattomaan `SessionIdentity`-tietorakenteeseen. Jokaisen `SET`-komennon jälkeen rajat lasketaan uudelleen näiden ylärajojen perusteella. Todennetun yhteyden on kirjauduttava uudelleen, jotta se havaitsee myöhemmin alennetut metatietojen ylärajat.

Istunto tarjoaa lisäksi `anydb.on_conflict_defer_autoid`-asetuksen (oletusarvo `on`), jota voidaan muuttaa suoraan komennoilla `SET`, `SHOW` ja `RESET`.

## Joutimassa olevat yhteydet

Istunto kuivataan, kun se on tilassa `ReadyForQuery('I')` ja sekä luku- että kirjoituspuskurit ovat tyhjiä:

- socket ja kompakti `PgIdleSession`-tietorakenne siirretään yhdessä `anydb_net::IdleConnPool`-pooliin; tietorakenteen enimmäiskoko on 112 tavua, ja todennustiedot jaetaan `Rc<SessionIdentity>`-viittauksella ilman identiteetin kopiointia;
- Pooliin sijoitetut yhteydet eivät säilytä suorittimen tehtäviä, ajastimia tai aktiivisten peruutusten rekisteröintiä, vaan `IdleCancel`-tietorakenteeseen tallennetaan vain keskeytyslähde ja kiinteän kokoinen avain;
- `GucDelta` ja `PrepTable` pidetään tarpeen mukaan `Box`-säiliöissä; syvässä lepotilassa ne serialisoidaan muotoon `DehydratedOverlay` ja deserialisoidaan palautettaessa;
- Kerran sekunnissa suoritetaan karkea tarkastus `idle_session_timeout`-asetuksen mukaisesti; osuman jälkeen yhteys noudetaan uudelleen ja lähetetään `FATAL 57P05`;
- Kun yhteys on jälleen luettavissa, se noudetaan joutimassa olevien yhteyksien joukosta, suoritin avataan uudelleen, GUC-asetukset ja nimetyt valmiit lausunnot palautetaan, minkä jälkeen viestien käsittely jatkuu. Nouto- ja sulkemispoluilla käytetään kuuntelijan `StreamCfg`-asetuksia eikä paluuta oletusasetuksiin tehdä.

Paikallisilla socketeilla ei ole pooliin sijoittamisen polkua, joten `ServerCfg.idle_park` poistuu niistä automaattisesti käytöstä ja istunnot pysyvät aktiivisina.

## Peruutus

Aktiiviset yhteydet tallentavat `CancelRegistry`-rekisteriin avaimen kiinteän kokoisen MAC-arvon. Protokollaversiossa 3.0 käytetään 4 tavun avainta ja versiossa 3.2 johdettua 16 tavun avainta; kaikki tarkistukset suoritetaan vakioajassa.

Joutimassa olevat yhteydet eivät säilytä `CancelRegistry`-kohdetta, vaan ainoastaan sijoitettu kohde, joka sisältää keskeytyslähteen ja kiinteän kokoisen avaimen: kun `CancelRequest` saapuu, avain johdetaan uudelleen ja verrataan `pid`:n, `conn_epoch`:n sekä protokollaversion perusteella. Peruutus toimitetaan `CancelHub`-komponentin kautta yhteyden ytimeen ja herättää odottavan lausunnon; sijoitettu yhteys vastaanottaa seuraavalla tarkastuskerralla virheen `57014` ja sulkeutuu.

## Siirtoturvallisuus

- `Disabled`: Ei varmenteita; `SSLRequest` vastaa `N` ja selkokoodattu tieto hyväksytään.
- `Allow`: Sama kuuntelija hyväksyy sekä selkokoodatun että TLS-yhteyden; tuki kattaa PG 17:n suoran TLS:n `0x16`-alkutunnuksen sekä ytimen TLS-offloadingin.
- `Require`: Selkokoodattu käynnistys palauttaa `28000`; myös vuokralaisen `require_tls` palauttaa `28000`.

SNI välitetään siirtointegroinnin toimesta `serve_conn`-kutsun yhteydessä. Nykyinen `pg/net`-kuuntelija ei paljasta SNI-arvoa, joten tuotantopäätepisteet reitittävät oletusvuokralaisen tai `options`-/yhdistettyjen roolinimien perusteella; testauksessa SNI välitetään suoraan ja se ohittaa prioriteetit.

## Testaus

Integraatiotestit käyttävät todellisia TCP- ja TLS-yhteyksiä loopback-verkkoliitäntään sekä toteuttavat kolmen SPI:n simuloidut suorittimet:

- käynnistys, parametrien äkilliset päivitykset, `user@tenant`, `options`, SNI, SCRAM ja `28P01`;
- useiden lausuntojen pysähtyminen virheen kohdatessa, täydelliset `ErrorResponse`-kentät, laajennetun kyselyn `'E'`-tila ja `Sync`-palautus sekä `PortalSuspended`;
- `replication=database`-tilassa samalla yhteydellä yhdistellään SQL- ja replikointikomentoja;
- viisi aikakatkoa, vuokralaisten ylärajat ja nolla-arvojen ohitus sekä FATAL-sulkeminen;
- `CancelRequest`-viestin aktiivisen ja sijoitetun yhteyden polut, virheelliset avaimet sekä protokollaversiot 3.0 ja 3.2;
- `IdleTcpSet`-pooliin sijoittaminen ja sieltä noutaminen, GUC-asetusten ja valmiiden lausuntojen palauttaminen sekä syvän lepotilan sivujen serialisointi;
- TLS-päivitys, suora TLS sekä `Disabled`-tilan `N`-vastaus.

Suoritus:

```text
cargo nextest run -p anydb_pg_server
```
