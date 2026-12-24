# anydb

`anydb` on anydb:n upotettu moottorin krate: se kokoaa prosessin sisään "yden Infra/CDC/GC-ysdin + N SQL-työydintä", kutsuu suoraan luetteloa, suorittajaa ja TiKV-asiakasta, ohi PostgreSQL Wiren koodauksen ja koodinpurun.

Se ratkaisee kahdenlaisia ongelmia:

- Sovellus tai testi vaatii todellisen monivuokra-asiakkaan SQL-moottorin ajamista samassa prosessissa ilman verkko- tai protokolli kustannuksia;
- `anydbd`-daemoniin tarvitaan uudelleenkäytettävä ajonkunnan perusta: ydinten valinta, sitominen, ydinten välinen mitätöinnin leviyttäminen, laskutusaggregointi ja tyylikäs sammutus keskitetään tähän.

## Pikaopas

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // lisätään 1 Infra-ysdin, yhteensä 3 ydintä
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`:ssa on jokaisella jännolla vain yksi instanssipaikka. Toistuva luonti palauttaa `Error::DuplicateInstance`; ensimmäinen instanssi on vapautettava ennen uudelleenluontia.

## Ydintyypit

- `AnyDbInstance`: omistaa Infra-ysden ja `worker_core_cnt` työydintä; vastaa ydinten valinnasta, jäsennellyn CDC-mitätöinnin leviyttämisestä, laskutuksesta ja hallintajonosta.
- `SessionHandle`: `!Send` upotettu SQL-käsike, joka on sidottu nykyiseen Reactoriin. Lauseet suoritetaan ketjussa `anydb_parser -> anydb_plan -> anydb_exec`; virtuaalitaulut syö `anydb_sysview` ja `EXPLAIN` renderöi `anydb_gen`. Tukee monitaulu-JOIN:ia, `WHERE`:tä, aggregointia, ikkunatoimintoja, `ORDER BY`:tä, `MERGE`:ä, `COPY ... TO`:ta, `UPDATE`:a, `DELETE`:ä, `ON CONFLICT`:ia, eksplisiittisiä transaktioita ja laajennuspöytön parametreja.
- `PgOrgAuth`: `OrgPlane`-pohjainen kirjautumisen tulkinta ja yhteyden myöntäminen; reitittää TLS SNI:n, `org`-parametrin, `user@org`:n ja oletusvuokra-asiakkaan järjestyksessä, ja pannaan yhteyserajoitukset täytäntöön `SYS_CONN_LEASE`:llä vuokra-asiakas/tietokanta/rooli-tasolla.
- `EmbedSqlSession`: toteuttaa `SqlSessionSpi`:n, jotta `pg/server` voidaan ajaa suoraan PG Wire-yhteyden kautta.
- `EmbedReplBackend`: toteuttaa `pg/repl`-paketissa määritellyn `ReplBackend`-rajapinnan; siivut ja snapshot-viivat toteutetaan optimistisilla Percolator-transaktioilla atomisen vertaa-jaka-meneiselle (CAS) toiminnon, ja muutosvirta perustuu samaan avainavaruuteen perustuvaan CDC:hin.
- `UsageFlushMsg`: työsydämen `hio::chan`-kanavan kautta Infra-ysdelle lähetettävä `Copy`-laskutusviiva.

## Ominaisuuksien laskarit

`pg`-ominaisuus voi ottaa käyttöön täyden SQL-suoritusketjun, Tier-2:n, täysitekstin haku- ja ositusominaisuudet sekä tuoda `sql/*`, `anydb_fts` ja `anydb_partition` riippuvuudet; `mariadb`, `oracle` ja `valkey` rekisteröivät tällä hetkellä vain omat `EngineModuleSpi`-kuvaustensa eivätkä ne tuo SQL-pinoa.

Jos vain ei-PostgreSQL-moottori vaaditaan, käytä `--no-default-features --features valkey` (tai `mariadb`, `oracle`): upotettu kerros paljastaa vain konfiguraation, moduulikuvaustuksen, ajonkunnan metrikat ja laskutusviivan, eikä SQL-tyyppejä kuten `AnyDbInstance` ja `EmbedSqlSession` koota.

## Määritykset

`AnyDbConfig` kattaa avainavaruuden, ydinten valinnan, työmuistin, TiKV 9 säädön, gRPC-pakkauksen, AutoID-väliovituksen, TLS:n, laskutuksen purkun ja kylmän tallennuksen paikkausmerkin. Kun `pd_endpoint_li` on tyhjä, käytetään prosessin sisäistä määrällistä simuloitua klustera; kun ei-tyhjä, yhdistetään PD:hen, tulkitaan tai luodaan avainavaruus, havaitaan tallennuskytkimet ja luodaan todellinen TiKV-asiakas.

`tls_mode_explicit` kirjaa, onko tila määritetty eksplisiittisesti operaattorin toimesta: kun todistus on käytettävissä, vain inferoitu tila nostetaan `allow`:ksi, ja eksplisiittisesti määritetty `disabled` säilyy. `auto_create_keyspace` hallitsee, luodaanko avainavaruus automaattisesti, jos se puuttuu.

Avainrajoitukset:

- `default_org_timeout` toimii ainoastaan `CREATE ORG`:n luomismallina; oletusarvo `0` tarkoittaa rajattomuutta. Ajonkunnassa ei ole globaalia aikakatkaisun kovan ylärajan.
- Istunnon aikakatkaisu määrätään organisaation, tietokannan, roolin ja istunnon tasoista pienimmällä nollasta poikkeavalla arvolla; `SET ... = 0` tai liian suuri arvo ei voi ohittaa ylemmän tason nollasta poikkeavaa ylärajan.
- `autoid` oletusarvot: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` on oletuksena `None`.

## Lauseiden suoritusmerkitys

- `SimpleQuery` voi sisältää useita lauseita: `execute_simple` suorittaa ne jäsennäjän tarjoamilla rajoilla, palauttaa jokaisen lauseen tulostuksen ja pysähtyy ensimmäisessä epäonnistumisessa. Eksplisiittisen transaktiossa tapahtunut epäonnistuminen kumottaa nykyisen transaktiossi ja siirtää sen `Failed`-tilaan. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ylläpitävät tallennuspistojen syvyyden nykyisessä transaktiossa; niiden käyttö transaktiossa palauttaa `25P01`. `BEGIN ISOLATION LEVEL ...` aloittaa transaktiossa pyydetyn eristyksen tason; serialisoitavissa transaktiossa kirjoituspoikkeama hylätään predikaattitestauksella commit-hetkellä ja palauttaa `40001`.
- Odottava portaali materialisoi ja väliovittaa kaikki rivit ensimmäisessä `Execute`-kutsussa; myöhemmät `Execute`-kutsut vain leikkaavat tulosta siirron mukaan eivätkä toista DML:ää. Aikakatkaisu tarkistetaan sitouttamisen edellä.
- Datamuutos-CTE suorittaa ensin `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialisoi palautetut rivit `VALUES`-suhteeksi ja suorittaa sitten päälauset; muutos-CTE ilman `RETURNING`:tä ei ole tuettua. Implisiittisessä transaktiossa koko lauset commitoitaa samassa transaktiossa.
- SQL-kursorit materialisoidaan transaktiossa komennolla `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` tukevat asentoja `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ja `BACKWARD`. `CLOSE` sulkee yhden kursorin tai kaikki kursorit. Kursorit ilman `WITH HOLD`-ominaisuutta suljetaan committauksen tai rollbackin yhteydessä. `WITH HOLD` palauttaa koodin `0A000`.
- Lauseen aikaleimat (kuten `now()` ja `current_timestamp`) pysyvät samoina kaikkien samassa lauseessa olevien rivien ja lausekkeiden välillä.
- Myös DML-lauseet ilman `RETURNING`-osaa tuottavat todellisten vaikuttamien rivimäärien perusteella viestit `INSERT 0 N`, `UPDATE N` ja `DELETE N`.
- `ON CONFLICT DO UPDATE` korvaa `SET`-osion sarakkeet ainoastaan ristiriidassa olevien rivien arvoilla. Sekä `EXCLUDED`-taulun että kohdetaulun sarakkeet voivat osallistua lausekkeiden laskemiseen. Kun `anydb.on_conflict_defer_autoid` on käytössä, pää- ja ainutlaatuisuusindeksien ristiriidat tarkistetaan ennen AutoID:n määrittämistä. Kirjoitusvirhe peruuttaa viimeisimmän AutoID-määrityksen. Toistuva osuminen samaan ristiriitakohdevaiheeseen samassa komennossa palauttaa koodin `21000`. `DO UPDATE`, `DO SELECT` ja `MERGE` tuottavat kukin PostgreSQLin omat virheilmoituksensa.

## Toissijaiset ominaisuudet

`SessionHandle` käsittelee joukon laajennuslauseita ennen optimointia:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` sekä parametriton `SELECT func()` käännetään ja suoritetaan moduulilla `anydb_plpgsql`. Isäntäsuoritin käsittelee tällä hetkellä ainoastaan ohjausvirtaa, arvonmäärityksiä, `RAISE`-lauseita ja lausekkeita. Funktiokehoon upotetut SQL-lauseet palauttavat koodin `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` rekisteröi kuvaukset moduulille `anydb_trigger`. `INSERT`/`UPDATE`/`DELETE`-lauseiden ennen ja jälkeen suoritettavat lauseetason `BEFORE`/`AFTER`-triggereitä kutsutaan kerran jokaisen tapahtuman yhteydessä. Yksinkertainen kyselyprotokolla ja laajennettu kyselyprotokolla käyttävät samaa triggeripolkua. Rivitason triggerit ja siirtymätaulujen triggerit vaativat edelleen suorittimen riviputkistotuen.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` luo hakemiston nimeltä `anydb_partition`. `partition_for(table, key)` palauttaa avaimen mukaisen fyysisen osion.
- `to_tsvector(...) @@ to_tsquery(...)` arvioidaan suoraan moduulilla `anydb_fts`. Parametrit erotetaan ylimmän tason pilkuilla, mutta merkkijonojen sisäisiä pilkkuja ei eroteta. `LISTEN`/`UNLISTEN`/`NOTIFY`-ilmoitukset levitetään moottorin istuntovalvonnan taulun kautta. `take_notification_li()` hakee ja toimittaa ilmoitukset. `NOTIFY`-ilmoitukset toimitetaan vasta transaktion committauksen yhteydessä. Rollback tai lauseen epäonnistuminen poistaa käsittelyjä olevat kohteet. `rls_visible(table, cmd, ...)` määrittää rivien näkyvyyden käyttäen `RlsPolicy`/`RlsPlan`-tietoja.

## Topologia ja sulkeminen

`new()` valitsee ytimen komennolla `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Jos `pin_cpu_li` ei ole tyhjä, käytetään `Placement::PinList`-asetusta. Jos CPU-sidonta hylätään rajoitetussa kontissa, valittu ydin säilytetään ja siitä kirjataan selkeä varoitustieto.

`run_topology()` käynnistää `hio::run_each`-mekanismin avulla todelliset `N + 1` sidottua säiettä. Jokainen säie kutsuu sisällään `pin_verify`-funktiota. Infra-ydin kerää kaikkien työydinien `CoreState`-tiedot, luovuttaa `ChangeWatcher`-moduulin erottamat vastaanottopääteet vastaaville työydinille, viimeistelee laskutusviipaleet ja vie GC:n turvalliset pisteet eteenpäin todellisessa klusterissa. Jokainen työydin rakentaa oman moottorinsa ja suorittaa kutsujan tarjoaman työkierron.

Infra-ydin hallitsee yksinomaan järjestyksessä toimivaa hakemiston CDC-putkistoa, GC-koordinaatiota ja laskutuksen selvitystä. Työydinien välillä ei jaeta kirjoitettavissa olevaa liiketoimintaa. `CdcPipeline` muuntaa committatut muutokset kompakteiksi `InvalidationKey`-merkinnöiksi. `ChangeWatcher` jakaa merkinnät committausjärjestyksessä työydinien hakemisto-, organisaatio-, AutoID- ja osioiden vanhentamiskäsittelijoille. Jos jonkin työydinrenkaan jono täyttyy, päivitykset yhdistetään yhdeksi täydelliseksi vanhentamisilmoitukseksi ja toimitetaan palautumisen jälkeen ilman hiljaista häviämistä. Sisäänrakennettu yksisäieinen suorituspolku jakaa saman `ChangeWatcher`-pisteen kuin `run_topology`.

Singleton-luukku on prosessitason atomilippu. Jos samaan prosessiin yritetään luoda toinen instanssi, palautetaan `Error::DuplicateInstance`. Kun ensimmäinen instanssi vapautetaan, myös lippu poistetaan. `shutdown()` lopettaa tehtävien vastaanoton ja vapauttaa lipun ilman, että jäljelle jää mitään käsittelytunnuksia.
