# anydb

`anydb` on anydb:n sisäänrakennettu moottorikokoelma: se kokoaa prosessin sisälle "yhden Infra/CDC/GC-ydintä + N SQL-työydintä", kutsuu suoraan luettelon, suorittajan ja TiKV-asiakkaan, ohittaen PostgreSQL Wire -koodauksen ja -purkamisen.

Se ratkaisee kahdenlaisia ongelmia:

- Sovellusten tai testien on mahdollista suorittaa todellinen moniorganisaation SQL-moottori samassa prosessissa ilman verkkoi- tai protokollakustannuksia;
- `anydbd`-demoni tarvitsee uudelleenkäytettävän ajonaikaisen alustan: ydinten valinta, sitominen, ydinten välinen päivitysten levittäminen, laskutuksen yhteenlaskeminen ja asteittainen sammutus ovat kaikki keskitetty täällä.

## Pika-aloitus

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // lisää 1 Infra-ydintä, yhteensä 3 ydintä
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`-tapauksella on yksi instanssipaikka per säie. Toisen luominen palauttaa `Error::DuplicateInstance`; instanssi voidaan luoda uudelleen sen jälkeen, kun ensimmäinen on vapautettu.

## Ydintyypit

- `AnyDbInstance`: omistaa Infra-ydintä ja `worker_core_cnt` työydintä; vastaa ydinten valinnasta, järjestyksessä tapahtuvasta CDC-päivitysten levittämisestä, laskutuksesta sekä ohjausjonoista.
- `SessionHandle`: `!Send`-tyyppinen sisäänrakennettu SQL-käsittely, joka on sidottu nykyiseen reaktoriin. Lauseet suoritetaan kaavalla `anydb_parser -> anydb_plan -> anydb_exec`; virtuaalityyppien taulut syntetisoidaan `anydb_sysview`-moduulilla ja `EXPLAIN`-tulos muodostetaan `anydb_gen`-moduulilla. Tuki on monitaulu-JOINEille, `WHERE`-ehdoille, aggregaatioille, ikkunatehtäville, `ORDER BY`-järjestykselle, `MERGE`-operaatiolle, `COPY ... TO`-latauksille, `UPDATE`-päivityksille, `DELETE`-poistoille, `ON CONFLICT`-toimille, eksplisiittisille transaktioille sekä laajennetuille protokollaparametreille.
- `PgOrgAuth`: kirjautumisen ratkaisu ja yhteyden hyväksyminen `OrgPlane`-tietojen perusteella; reititys TLS SNI:n, `org`-parametrin, `user@org`-muodon ja oletusorganisaation järjestyksessä; yhteyksien rajojen pakottaminen organisaation, tietokannan ja roolin tasoilla `SYS_CONN_LEASE`-mekanismin avulla.
- `EmbedSqlSession`: toteuttaa `SqlSessionSpi`-rajapinnan, jolloin `pg/server` voi ohjata sitä suoraan PG Wire -yhteyksien kautta.
- `EmbedReplBackend`: toteuttaa `pg/repl`-moduulin `ReplBackend`-rajapinnan; luukut ja kuvien vesimerkit käyttävät optimistisia Percolator-transaktioita atomiseen vertailuun ja asettamiseen, ja muutostieto saadaan samalta avainavaruudelta CDC-lähdealueelta.
- `UsageFlushMsg`: `Copy`-tyyppinen laskutusviesti, joka lähetetään työydimiltä Infra-ydintä kohti `hio::chan`-kanavan kautta.

## Ominaisuusportit

The `pg`-ominaisuus ottaa käyttöön täyden SQL-suoritusketjun, Tier-2-tason, kokotekstihakun ja osiointiominaisuudet, ja tuo mukaan riippuvuuksia kuten `sql/*`, `anydb_fts` ja `anydb_partition`; `mariadb`, `oracle` ja `valkey` rekisteröivät tällä hetkellä vain omat `EngineModuleSpi`-kuvauksensa tuomatta SQL-työkalupakettia käyttöön.

Jos tarvitaan vain muu kuin PostgreSQL-moottori, käytä komentoa `--no-default-features --features valkey` (tai `mariadb` tai `oracle`): upotettu kerros näyttää tällöin ainoastaan määritykset, moduulikuvaukset, ajoajan mittarit ja laskutussuoritteet, kun taas SQL-tyypit kuten `AnyDbInstance` ja `EmbedSqlSession` jätetään pois käännöksestä.

## Määritykset

`AnyDbConfig` kattaa avainavaruuden, ydinvalinnan, work_memin, TiKV 9 -optimoinnin, gRPC-puristuksen, AutoID-välimuistin, TLS:n, laskutuksen tyhjentämisen ja kylmän tason paikanvaraukset. Kun `pd_endpoint_li` on tyhjä, käytetään prosessin sisäistä determinististä mock-klusteria; kun se ei ole tyhjä, sovellus muodostaa yhteyden PD:hen, ratkaisee tai luo avainavaruuden, löytää tallennuspaikat ja perustaa todellisen TiKV-asiakkaan.

`tls_mode_explicit` tallentaa, onko operaattori määritellyt tilan nimenomaisesti: vain päätelty tila nostetaan arvoon `allow`, kun varmenteet ovat saatavilla, kun taas nimenomainen arvo `disabled` ei muutu. `auto_create_keyspace` määrää, luodaanko avainavaruus, jos sitä ei ole.

Tärkeimmät rajoitukset:

- `default_org_timeout` toimii ainoastaan luontiajan mallina komennon `CREATE ORG` yhteydessä; oletusarvo `0` tarkoittaa, että rajoitusta ei ole. Ajoajassa ei ole yleistä kovaa aikakattoa.
- Istunnon aikakatto määräytyy ottamalla nollasta poikkeava pienin arvo organisaation, tietokannan, roolin ja istunnon tasoista; `SET ... = 0` tai liian suuri arvo eivät voi ohittaa ylempänä tasolla asetettua nollasta poikkeavaa ylärajaa.
- `autoid`-oletusarvot: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` on oletusarvoltaan `None`.

## Lauseiden suoritusmerkitys

- A `SimpleQuery` voi sisältää useita lauseita: `execute_simple` suorittaa ne yksi kerrallaan parserin määrittämien lauserajojen kohdalla, palauttaa kunkin lauseen tulosteen ja pysähtyy ensimmäisessä virheessä. Virhe eksplisiittisessä transaktiossa kumoottaa nykyisen transaktion ja siirtää tilan tilaan `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ylläpitävät savepoint-syvyyttä nykyisen transaktion sisällä; niiden käyttö transaktioiden ulkopuolella palauttaa koodin `25P01`. `BEGIN ISOLATION LEVEL ...` aloittaa transaktion pyydetyllä eristystasolla; kirjoitusvääristymä serialisoitavissa transaktioissa hylätään commit-hetkellä predikaattivahvistuksella ja palauttaa koodin `40001`.
- Odottaa oleva Portal materialisoi ja cachaa kaikki rivit ensimmäisessä `Execute`-kutsussa; myöhemmät `Execute`-kutsut leikkaavat vain offsetin perusteella eivätkä suorita DML-toimintoja uudelleen. Aikakatkaisut tarkistetaan ennen sitomista.
- Dataa muuttavat CTE-lausekkeet suorittavat ensin `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialisoivat palautetut rivit `VALUES`-suhdeeksi ja suorittavat sitten päälauskeen; muuttavia CTE-lajeita ilman `RETURNING`-lauseketta ei tueta. Implisiittisissä transaktioissa koko lause sitoutetaan samassa transaktiossa.
- SQL-kursorit materialisoidaan transaktiossa komennolla `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` tukevat arvoja `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ja `BACKWARD`. `CLOSE` sulkee yhden kursorin tai kaikki kursorit. Pitämättömät kursorit suljetaan commit- tai rollback-toiminnossa. `WITH HOLD` palauttaa koodin `0A000`.
- Lause-timestampit, kuten `now()` ja `current_timestamp`, pysyvät samansuunnassa kaikkien rivien ja lausekkeiden välillä samassa lauseessa.
- DML-toiminto ilman `RETURNING` tuottaa silti tulosteen `INSERT 0 N`, `UPDATE N` tai `DELETE N` varsinaisen vaikutettujen rivien määrän perusteella.
- `ON CONFLICT DO UPDATE` ohittaa vain ristiriidassa olevan rivin `SET`-sarakkeet. Sekä `EXCLUDED`- että kohdetaulun sarakkeet voivat osallistua lausekkeisiin. Kun `anydb.on_conflict_defer_autoid` on käytössä, ensisijaisen avaimen ja uniikki-indeksin konfliktit havaitaan ennen AutoID:n myöntämistä. Kirjoitusvirhe kumoottaa viimeisimmän AutoID-määräyksen. Toinen osumaa samaan konfliktikohteeseen samassa komenessa palauttaa koodin `21000`. `DO UPDATE`, `DO SELECT` ja `MERGE` tuovat kullakin omat PostgreSQL-luonnolliset virheviestinsä.

## Taso 2 -ominaisuudet

`SessionHandle` käsittelee sarjan laajennuslauseita ennen suunittelijaa:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ja parametritoton `SELECT func()` käännetään ja suoritetaan moduulilla `anydb_plpgsql`. Nykyinen isäntä käsittelee vain ohjausvirran, muuttujamäärittelyjen, `RAISE`-lausujen ja lausekkeiden. Funktioruumiin upotettu SQL palauttaa koodin `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` rekisteröi kuvaukset moduulille `anydb_trigger`. `INSERT`/`UPDATE`/`DELETE`-operaatioiden edellään ja jälkeensä lausuntotason `BEFORE`/`AFTER`-triggerit käynnistyvät kerran tapahtumaa kohden. Yksinkertainen ja laajennettu kyselyprotokolla käyttävät samaa triggerireittiä. Rivitasoiset ja siirtymätaulukoihin perustuvat triggerit edellyttävät edelleen suorittimen riviputkea.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` luo hakemiston nimeltä `anydb_partition`. `partition_for(table, key)` palauttaa vastaavan fyysisen osion.
- `to_tsvector(...) @@ to_tsquery(...)` arvioidaan suoraan moduulilla `anydb_fts`. Parametrit jaetaan päätasolla esiintyvien pilkkujen kohdalta. Merkkijonojen sisällä olevia pilkkuja ei jaeta. `LISTEN`/`UNLISTEN`/`NOTIFY` välitetään moottorin istuntokuuntelutaulukon kautta. `take_notification_li()` hakee ja toimittaa ilmoitukset. `NOTIFY`-ilmoitus toimitetaan vasta transaktion vahvistamisen yhteydessä. Kesken jääneet kohteet hylätään peruutuksen tai lausekkeen epäonnistumisen yhteydessä. `rls_visible(table, cmd, ...)` määrittää rivien näkyvyyden käyttäen `RlsPolicy`/`RlsPlan`-tietorakenteita.

## Topologia ja sammutus

`new()` valitsee ytimen komponentilla `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Kun `pin_cpu_li` ei ole tyhjä, käytetään `Placement::PinList`-asetusta. Jos CPU-sidonta hylätään rajoitetussa kontissa, valittu ydin säilytetään ja kirjataan yksi eksplisiittinen varoitus.

`run_topology()` käyttää komponenttia `hio::run_each` käynnistääkseen varsinaiset `N + 1` sidottua säiettä. Jokainen säie kutsuu sisäisesti komponenttia `pin_verify`. Infra-ydin kerää `CoreState`-tiedot kaikilta työntekijäytimiltä, luovuttaa `ChangeWatcher`-komponentista erotellut vastaanottopäätepisteet vastaaville työntekijäytimille, viimeistelee laskutussuoritukset ja siirtää GC:n turvallisia kohtia eteenpäin todellisessa klusterissa. Jokainen työntekijäydin rakentaa oman moottorinsa ja suorittaa soveltajan tarjoaman työkierron.

Infra-ydin omistaa yksinomaan tilatun luettelon CDC-putken, GC-koordinaation ja laskutuksen lopullistamisen. Työydinmoduulit eivät jaa kirjoitettavaa liiketoimintatietoa. `CdcPipeline` muuntaa vahvistetut muutokset kompakteiksi `InvalidationKey`-merkinnöiksi. `ChangeWatcher` välittää ne vahvistusjärjestyksessä kunkin työydinmoduulin luettelon, organisaation, AutoID:n ja osion invalidointikäsittelijöille. Kun työydinmoduulin rengasjono on täynnä, päivitykset yhdistetään yhdeksi täydelliseksi invalidoinniksi, joka toimitetaan palautumisen jälkeen ilman hiljaista tietojen menetystä. Sisäänrakennettu yksijuksinen kokoonpano ja `run_topology` käyttävät samoja `ChangeWatcher`-päätepisteitä.

Yksittäinen paikka on prosessitason atominen lippu. Toinen instanssi samassa prosessissa palauttaa `Error::DuplicateInstance`. Lippu vapautetaan sen jälkeen, kun ensimmäinen instanssi on hävitetty. `shutdown()` lopettaa työn vastaanottamisen ja vapauttaa lipun. Jäljelle jäävää hallintakäsittelyä ei muodostu.
