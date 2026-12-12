# anydb

`anydb` on anydb:n upotettu moottorikrate: se kootaan prosessin sisälle muodostamaan ”yksi Infra/CDC/GC-ydin + N SQL-työydintä”, joka kutsuu suoraan luetteloa, suorittajaa ja TiKV-asiakasohjelmaa ohittaen PostgreSQL Wire -koodauksen ja -purkamisen.

Se ratkaisee kaksi ongelmaluokkaa:

- Sovelluksen tai testin on ajettava todellinen monivuokraajainen SQL-moottori samassa prosessissa ilman verkkotason ja protokollatason lisäkuormaa;
- Taustaprosessi `anydbd` tarvitsee uudelleenkäytettävän ajonaikaisalustan: ytimen valinta, sitominen, ydinten välinen hylkimisen levitys, laskutuksen yhteenlaskeminen ja siisti sammutus keskittyvät tähän.

## Nopea aloitus

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Lisätään 1 Infra-ydin, yhteensä 3 ydintä
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`-tyypillä on nykyisessä säikeessä vain yksi instanssipaikka. Uudelleenluonti palauttaa virheen `Error::DuplicateInstance`; ensimmäisen instanssin purkamisen jälkeen sen voi luoda uudelleen.

## Keskeiset tyypit

- `AnyDbInstance`: sisältää Infra-ytimen ja `worker_core_cnt` työydintä; vastaa ytimen valinnasta, järjestyksessä tapahtuvasta CDC-hylkimisen levityksestä, laskutuksesta ja ohjausjonoista.
- `SessionHandle`: `!Send`-tyyppinen upotettu SQL-käsittelykäsittelty, joka sidotaan nykyiseen reaktoriin. Lauseet suoritetaan ketjussa `anydb_parser -> anydb_plan -> anydb_exec`, virtuaalityypit syntetisoidaan moduulilla `anydb_sysview` ja `EXPLAIN` renderöidään moduulilla `anydb_gen`; tukee useiden taulujen JOIN-operaatioita, `WHERE`-ehtoja, aggregaatioita, ikkafunktioita, `ORDER BY`-järjestelyjä, `MERGE`-operaatioita, `COPY ... TO` -latauksia, `UPDATE`-päivityksiä, `DELETE`-poistoja, `ON CONFLICT`-toimia, eksplisiittisiä transaktioita sekä laajennusprotokollan parametreja.
- `PgTenantAuth`: `TenantPlane`-perustainen kirjautumisen purkaminen ja yhteyden hyväksyntä. Reititys tapahtuu järjestyksessä TLS SNI, `tenant`-parametri, `user@tenant`, oletusvuokraaja, ja `SYS_CONN_LEASE` toteuttaa yhteyksien enimmäismäärän rajoituksen vuokraajan, tietokannan ja roolin kolmella tasolla.
- `EmbedSqlSession`: toteuttaa `SqlSessionSpi`-rajapinnan, jonka `pg/server` käyttää suoraan PG Wire -yhteyksien ohjaamiseen.
- `EmbedReplBackend`: toteuttaa `pg/repl`-moduulin `ReplBackend`-rajapinnan. Paikat ja kuvapinnan vesintasa ylläpidetään optimistisilla Percolator-transaktioilla atomisen compare-and-put-operaation avulla; muutostietovirta tulee samasta keyspace-avaruudesta CDC:n kautta.
- `UsageFlushMsg`: `Copy`-laskutussiivus, joka lähetetään työydistä Infra-ytimeen `hio::chan`-kanavan kautta.

## Ominaisuushallinta

`pg`-ominaisuus ottaa käyttöön täydellisen SQL-suoritusketjun, Tier-2-tason, kokotekstihakuun ja osiointiin liittyvät kyvyt sekä tuo mukaan riippuvuudet kuten `sql/*`, `anydb_fts` ja `anydb_partition`. `mariadb`, `oracle` ja `valkey` rekisteröivät tällä hetkellä vain omat `EngineModuleSpi`-kuvaajansa eivätkä tuo SQL-työstackia mukaan.

Jos tarvitaan vain ei-PostgreSQL-moottoreita, käytä `--no-default-features --features valkey` (tai `mariadb`, `oracle`): upotuskerros paljastaa vain määritykset, moduulikuvaukset, ajonaikaiset mittarit ja laskutussiivut; `AnyDbInstance`, `EmbedSqlSession` ja muut SQL-tyypit eivät käänny mukaan.

## Määritykset

`AnyDbConfig` kattaa keyspace-avaruuden, ytimen valinnan, work_memin, TiKV 9 -optimoinnin, gRPC-puristuksen, AutoID-välimuistin, TLS:n, laskutuksen tyhjentämisen ja kylmäkerroksen paikanvarauksen. Jos `pd_endpoint_li` on tyhjä, käytetään prosessin sisäistä determinististä mock-klusteria; muussa tapauksessa muodostetaan yhteys PD:hen, puretaan tai luodaan keyspace, löydetään tallennuspaikat ja perustetaan todellinen TiKV-asiakasohjelma.

`tls_mode_explicit` kirjaa, onko tilan määränyt operaattori eksplisiittisesti: vain päätelty tila nostetaan arvoon `allow`, kun varmenteet ovat täydelliset; eksplisiittisesti asetettu `disabled` säilyy ennallaan. `auto_create_keyspace` määrää, luodaanko keyspace automaattisesti, jos sitä ei löydy.

Keskeiset rajoitukset:

- `default_tenant_timeout` on vain `CREATE TENANT`-operaation luontivaiheen malli, oletusarvo `0` tarkoittaa rajoittamatonta; ajonaikaisesti mitään globaalia kovaa aikarajaa ei ole.
- Istunnon aikaraja määräytyy ottamalla vuokraajan, tietokannan, roolin ja istunnon neljältä tasolta pienin nollasta poikkeava arvo; `SET ... = 0` tai erittäin suuri arvo eivät voi ohittaa ylemmän tason nollasta poikkeavaa ylärajaa.
- `autoid`-oletusarvot: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` on oletusarvoltaan `None`.

## Lauseiden suoritussemantiikka

- Yksi `SimpleQuery` voi sisältää useita lauseita: `execute_simple` suorittaa ne yksi kerrallaan tulkitsijan määrittämien lauserajojen mukaisesti, palauttaa kunkin lauseen tulosteen ja pysähtyy ensimmäisen epäonnistuneen lauseen kohdalla. Eksplisiittisen transaktion sisäinen epäonnistuminen peruuttaa nykyisen transaktion ja siirtää tilan `Failed`-tilaan. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ylläpitävät tallennuspisteiden syvyyttä nykyisen transaktion sisällä; käyttö transaktion ulkopuolella palauttaa virheen `25P01`. `BEGIN ISOLATION LEVEL ...` aloittaa transaktion pyydetyllä eristystasolla; serialisointitason kirjoitusten vinoutuminen hylätään commit-vaiheessa predikaattitarkistuksella ja palautetaan virhe `40001`.
- Odottava Portal materiaaloidaan kaikki rivit ja välimuistoidaan ensimmäisen `Execute`-kutsun yhteydessä; myöhemmät `Execute`-kutsut käyttävät vain siirtymäarvoihin perustuvaa siivua eivätkä toista DML-operaatioita. Aikaraja tarkistetaan sitomisen ennen.
- Tietojenmuokkaavat CTE:t suorittavat ensin `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materiaaloivat palautetut rivit `VALUES`-relaatioksi ja vasta sen jälkeen suorittavat päälausen; tietojenmuokkaavat CTE:t ilman `RETURNING`-osaa eivät ole tuettuja. Implisiittisessä transaktiossa koko lause kommitoidaan samassa transaktiossa.
- SQL-kursorit materialisoidaan transaktion sisällä `DECLARE ... CURSOR FOR` -lauseella; `FETCH`/`MOVE` tukevat `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ja `BACKWARD` -toimintoja, ja `CLOSE` sulkee yksittäisen tai kaikki kursorit. Commitissa tai rollbackissa kaikki ei pidetyt kursorit suljetaan, ja `WITH HOLD` palauttaa `0A000`.
- `now()`, `current_timestamp` ja vastaavat lauseen ajan määrittelyt pysyvät samoina saman lauseen kaikissa riveissä ja lausekkeissa.
- DML-lauseet ilman `RETURNING`-osaa generoivat yhä todellisen vaikuttamien rivien määrän perusteella muodot `INSERT 0 N`, `UPDATE N` ja `DELETE N`.
- `ON CONFLICT DO UPDATE` käsittelee konfliktiriviä ja korvaa ainoastaan `SET`-osion sarakkeet; `EXCLUDED`-tietueen ja kohdetaulun sarakkeet voivat osallistua lausekkeeseen samanaikaisesti. Kun `anydb.on_conflict_defer_autoid` on käytössä, tarkistetaan ensin primääriavaimen ja ainutlaatuisten indeksien konfliktit, minkä jälkeen varataan AutoID. Kirjoitusvirheen sattuessa viimeisin varaus kumotaan. Jos sama konfliktikohde osuu toistamiseen saman komennon sisällä, palautetaan `21000`. `DO UPDATE`, `DO SELECT` ja `MERGE` sisältävät kukin PostgreSQL:n alkuperäisen ilmoituksen.

## Tason 2-ominaisuudet

`SessionHandle` käsittelee joukon laajennuslauseita suunnittelijavaiheen edellä:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` sekä parametrittomat `SELECT func()` -lauseet käännetään ja suoritetaan `anydb_plpgsql` -moduulilla. Nykyinen isäntä suorittaa ainoastaan ohjausvirran, muuttujien määrittelyt, `RAISE`-lauseet ja lausekkeet; funktion rungon sisään upotettu SQL palauttaa `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` rekisteröi `anydb_trigger` -kuvaajan; `INSERT`/`UPDATE`/`DELETE` laukaisee tapahtumakohtaisesti kerran lausetason `BEFORE`/`AFTER` -triggerit ennen ja jälkeen. Yksinkertaiset ja laajennetut kyselyprotokollat käyttävät samaa trigger-reittiä, mutta rivitasoiset triggerit ja transition table -triggerit edellyttävät edelleen suorittimen riviputkistoa.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` luo `anydb_partition` -hakemiston, ja `partition_for(table, key)` palauttaa osuvan fyysisen osion.
- `to_tsvector(...) @@ to_tsquery(...)` arvioidaan suoraan `anydb_fts` -moduulilla; argumentit erotetaan ylimmän tason pilkuilla, eikä merkkijonojen sisällä olevia pilkkuja jaeta. `LISTEN`/`UNLISTEN`/`NOTIFY` välitetään moottorin sisäisen istuntoseurantataulun kautta, ja `take_notification_li()` noutaa toimitettavat ilmoitukset. `NOTIFY` toimitetaan ainoastaan transaktion commitin yhteydessä; rollback tai lausevirhe hylkää väliaikaisesti tallennetut kohteet. `rls_visible(table, cmd, ...)` määrittää rivien näkyvyyden `RlsPolicy`/`RlsPlan` -mekanismeilla.

## Topologia ja sammutus

`new()` valitsee ytimen `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` -toiminnolla; jos `pin_cpu_li` ei ole tyhjä, käytetään `Placement::PinList` -asetusta. Kun rajoitettu konttori hylkää CPU-sidonnat, valittu ydin säilytetään ja kirjataan yksi selkeä varoitus.

`run_topology()` käynnistää `hio::run_each` -toiminnolla `N + 1` sidottua säiettä: jokainen säie kutsuu sisällään `pin_verify` -toiminnon, Infra-ydin kerää kaikkien työydinten `CoreState` -tiedot, luovuttaa `ChangeWatcher` -moduulin erottamat vastaanottopisteet vastaaville työydimille, purkaa laskutussuoritteet ja edistää GC-turvallisuuspisteitä todellisessa klusterissa. Jokainen työydin perustaa oman moottorin ja suorittaa kutsujan tarjoaman työkierron.

Infra-ydin hallitsee yksinomaan järjestyksessä toimivan catalog CDC -putkistoa, GC-koordinaatiota ja laskutuksen purkamisen; työydinten välillä ei jaeta kirjoitettavissa olevaa liiketoiminnallista tilaa. `CdcPipeline` muuntaa commitoidut muutokset kompakteiksi `InvalidationKey` -tunnisteiksi, ja `ChangeWatcher` toimittaa ne commit-järjestyksessä kunkin työydin catalog-, tenant-, AutoID- ja osion vanhentumiskäsittelijöille. Kun työydin rengasjono täyttyy, päivitykset yhdistetään yhdeksi täydelliseksi vanhentamiseksi ja toimitetaan uudelleen palautumisen jälkeen; paketteja ei hiljaisesti hylätä. Sisäänrakennettu yksisäieinen koostaminen ja `run_topology` käyttävät samoja `ChangeWatcher` -vastaanottopisteitä.

Yksittäinen instanssipaikka on prosessitason atominen tunniste: saman prosessin toinen instanssi palauttaa `Error::DuplicateInstance`, ja ensimmäinen instanssi vapauttaa tunnisteen tuhoutumisen yhteydessä. `shutdown()` lopettaa työtehtävien vastaanoton ja vapauttaa tunnisteen ilman jäljelle jääviä käsittelytunnuksia.
