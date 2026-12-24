# anydb

`anydb` on anydb sisseehitatud silindrikrate: see koostab protsessi sees „ühe Infra/CDC/GC tuuma + N SQL töötuuma", kutsub otse kataloogi, teostajat ja TiKV klienti, vältides PostgreSQL Wire kodeerimist/dekodeerimist.

See lahendab kahe liigi probleeme:

- Rakendus või test peab käivitama sama protsessis tõelise mitüürendlusega SQL silindri ilma võrgu- või protokulikulu kandmata;
- `anydbd` daemon vajab korduvkasutusa runtime baasi: tuuma valik, sidumine, tuumadevaheline kehtetuksülestuse edastus, arvestuse agregatsioon ja korralik seiskamine on kõik selles koondatud.

## Kiirstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // lisab 1 Infra tuuma, kokku 3 tuuma
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` – iga lõigul on ainult üks instantsislot. Korduv loomine tagastab `Error::DuplicateInstance`; esimese instantsi vabastamise järel on võimalik luua uus.

## Tuumatüübid

- `AnyDbInstance`: omab Infra tuuma ja `worker_core_cnt` töötuuma; vastutab tuuma valiku, järjekorras CDC kehtetuksülestuse edastuse, arvestuse ja juhtimiskeskuse eest.
- `SessionHandle`: `!Send` sisseehitatud SQL käepide, mis on seotud aktuaalse reaktoriga. Laused execute `anydb_parser -> anydb_plan -> anydb_exec` kaudu; virtuaaltarbeduühendused luuakse `anydb_sysview` abil, `EXPLAIN` renderdatakse `anydb_gen` abil. Toetab mitme tabeli JOIN-i, `WHERE`, agregaate, aknafunktsioone, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, selgeid transaktsioone ja laiendatud protokoli parameetreid.
- `PgOrgAuth`: `OrgPlane`-põhane sisselogimise lõike ja ühenduse lubamine; juhitakse järjekorras TLS SNI, `org` parameeter, `user@org`, vaikimisi tenant; ühenduse piirangud rakendatakse `SYS_CONN_LEASE` kaudu tenanti/andmebaasi/rolli tasemel.
- `EmbedSqlSession`: realiseerib `SqlSessionSpi`, võimaldades `pg/server`-il ühendust otse PG Wire protokolliga kasutada.
- `EmbedReplBackend`: realiseerib `pg/repl` `ReplBackend`-i; slotted ja snapshot tase kasutavad optimistlikku Percolator transaktsiooni, et teha aatomne võrdlus-ja-asendus (CAS), muuduste voo allikas on sama kiihuruumi CDC.
- `UsageFlushMsg`: töötuuma saadab `hio::chan` kaudu Infra tuumale `Copy` arvestuse viilud.

## Funktsioonide lülid

`pg` funktsioon aktiveerib täieliku SQL teostusahela, Tier-2, täistekstotsingu ja partitsioneerimise, viies sisse sõltuvused `sql/*`, `anydb_fts` ja `anydb_partition`; samas `mariadb`, `oracle` ja `valkey` registreerivad praegu ainult oma `EngineModuleSpi` descriptorid, ilma SQL stacku importimata.

Kui vajad ainult mitte-PostgreSQL silindreid, kasuta `--no-default-features --features valkey` (või `mariadb`, `oracle`): sel juhul sisseehitatud kiht avab ainult konfiguratsiooni, moodulideskriptoreid, runtime mõõdikuid ja arvestuse viile, samas `AnyDbInstance` ja `EmbedSqlSession` jms SQL tüübid ei kompileeri.

## Konfiguratsioon

`AnyDbConfig` hõlmab kiihuruumi, tuuma valikut, töömuudu, TiKV 9 optimeerimist, gRPC kompressiooni, AutoID vahemälu, TLS, arvestuse väljutamist ja külmahoidla placeholderi. Kui `pd_endpoint_li` on tühi, kasutatakse protsessisisest deterministlikku simulatsiooni; kui mittetühi, ühendub PD-ga, tuvastatakse või luuakse kiihuruum, avastatakse salvestusnõuded ja luuakse tõeline TiKV klient.

`tls_mode_explicit` dokumenteerib, kas see režiim määratleti operaatori poolt selgesõnaliselt: kui sertifikaat on olemas, ainult järeldatud režiim tõstetakse `allow`-iks, selgesõnaline `disabled` jääb samaks. `auto_create_keyspace` kontrollib, kas luua kiihuruum automaatselt, kui see puudub.

Kiihi piirangud:

- `default_org_timeout` toimib ainult `CREATE ORG` loomiseks esivanemaks; vaikimisi `0` tähendab piiramata. Runtime'is puudub globaalne ühendusetähtaja ülemine piir.
- Sessiooni tähtaja määratleb organisatsiooni, andmebaasi, rolli ja sessiooni tasemete nullist erinevate väärtuste vähim; `SET ... = 0` või liialt suur väärtus ei suuda nullist erinevat ülemist piiri katkestada.
- `autoid` vaikimisi väärtused: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` vaikimisi väärtus on `None`.

## Lausetäitmise semantika

- `SimpleQuery` võib sisaldada mitut lauset: `execute_simple` teostab need ükshaaval, kasutades parseri poolt määratletud piire, tagastab iga lause väljundi ja peatab esimesel vigal. Selgesõnalise transaktsiooni sees vigad põhjustavad käimasoleva transaktsiooni tagasivõtmise ja `Failed` oleku. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` haldab salvepunkti sügavust käimasolevas transaktsioonis; nende kasutamise transaktsiooni välist tagastab `25P01`. `BEGIN ISOLATION LEVEL ...` alustab transaktsiooni nõutud isoleerituse tasemel; seeriatuvatavate transaktsioonide kirjekalded võidetakse predikaadi kontrolliga ja tagastatakse `40001`.
- Ootel olevad Portalid materjaliiseeritakse ja vahemällu pannakse kõik read esimesel `Execute` kutsel; järgmised `Execute` kõnnid lihtsalt viilutavad tulemusi nihke alusel, taaskirjutamata DML-i. Tähtaja kontrollitakse sidumise eel.
- Andmete muutmise CTE teostab esmalt `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materjaliiseerib tagastatud read `VALUES` suhtena, seejärel teostab pealauset; muudvat CTE-t ilma `RETURNING`-ita ei toetata. Impliitses transaktsioonis kinnitatakse kogu lause ühes transaktsioonis.
- SQL kursorid materialiseeritakse transaktsiooni sees `DECLARE ... CURSOR FOR` kaudu. `FETCH`/`MOVE` toetab suunamisi `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ja `BACKWARD`. `CLOSE` suletab ühe või kõik kursorid. Hoidmiseta kursorid suletakse transaktsiooni kinnitamisel või tagasivõtmisel. `WITH HOLD` tagastab `0A000`.
- Lausetaseme ajatümpel (nt `now()` ja `current_timestamp`) jääb ühe ja sama lause kõikides ridades ja avaldistes samaks.
- `RETURNING`-ita DML-d toodavad ikkagi tegelike mõjutatud ridade arvu põhjal `INSERT 0 N`, `UPDATE N` ja `DELETE N`.
- `ON CONFLICT DO UPDATE` kirjutab `SET`-lause veergudele ainult konflikti reast tulenevad väärtused. Nii `EXCLUDED` kui ka sihttaula veerud saavad osaleda avaldiste arvutuses. Kui `anydb.on_conflict_defer_autoid` on lubatud, tuvastatakse kõigepealt põhi- ja unikaalindexi konfliktid, seejärel jagatakse AutoID-d. Kirjutamise ebaõnnestumisel viimase AutoID jaotuse tagasivõtmine. Sama käsu sees teine peale minek samale konflikti sihtmile tagastab `21000`. `DO UPDATE`, `DO SELECT` ja `MERGE` kandavad kõik Postgresqli natiivseid veateateid.

## Teise taseme võimed

`SessionHandle` töötleb plaanerist varem laienstud lausekogumit:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ning argumetita `SELECT func()` kompileeritakse ja käivitatakse `anydb_plpgsql` kaudu. Praegune peremees käivitab ainult juhtimisluba, määramisi, `RAISE`-i ja avaldusi. Funktsioonikorpusesse sissepaitav SQL tagastab `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registreerib `anydb_trigger`-ile kirjeldajaid. `INSERT`/`UPDATE`/`DELETE` eel- ja järgseina aktiveeritakse lausetasemelised `BEFORE`/`AFTER`-trikkerid iga sündmuse korral üks kord. Lihtne päringuprotokoll ja laienstud päringuprotokoll jagavad sama trikkerite rada. Ridade tasemelised trikkerid ja üleminekulaudade trikkerid vajavad endiselt täitja ridade voolu toetust.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` loob `anydb_partition` kaataloogi. `partition_for(table, key)` tagastab sobiva füüsilise partitsiooni.
- `to_tsvector(...) @@ to_tsquery(...)` hindatakse `anydb_fts` abil otse. Argumendid eraldatakse ülejoonelise koma järgi, stringis olevad komad ei tee eraldist. `LISTEN`/`UNLISTEN`/`NOTIFY` jaotatakse mootori sessiooni kuulamistaula kaudu. `take_notification_li()` hankib ja edastab teavitusi. `NOTIFY` edastatakse ainult transaktsiooni kinnitamisel. Tagasivõtmisel või lause vimal hüljatakseootlemata teavitusi. `rls_visible(table, cmd, ...)` määrab ridade nähtavuse `RlsPolicy`/`RlsPlan` abil.

## Topoloogia ja sulgemine

`new()` valib tuumad `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` kaudu. Kui `pin_cpu_li` on mittenull, kasutatakse `Placement::PinList`-i. Kui piiratud konteineris CPU kinnitamine keeldub, jääb valitud tuum kehtima ja logitakse selge hoiatus.

`run_topology()` käivitab `hio::run_each` kaudu tegeliku `N + 1` kinnitatud lõigu. Iga lõik kutsub sisemalt `pin_verify`. Infra-tuum kogub kõigilt töötavatelt tuumadelt `CoreState`-i, edastab `ChangeWatcher` poolt lahutatud vastuvõtu otsad vastavale töötavale tuulele, lõpetab arvelus lõigud ja edendab GC turvalisuspunkte tegelikus klastris. Iga töötav tuum ehitab oma mootori ja töötab kutsuja poolt antud töötsükli.

Infra-tuum omab eksklusiivselt järjestatud kausta CDC voolikut, GC koordineerimist ja arvestusarve sulgemist. Töötavate tuumade vahel ei jagata kirjutatavat ärisüsteemi seisundit. `CdcPipeline` projitseerib kinnitatud muudatused kompaktseteks `InvalidationKey`-iks. `ChangeWatcher` jagab kirjeid kinnitajärjekorras iga töötava tuuma kausta, organisatsiooni, AutoID ja partitsiooni kehtetuks tehja protsessidele. Kui mõne töötava tuuma ringkue on täis, liidetakse uuendused üheks täielikuks kehtetusesteksustamiseks ja edastatakse taastumisel, mitte hüljatakse vaikimisi. Sissepaitav ühe lõigu assembler ja `run_topology` jagavad samaid `ChangeWatcher`-i otsi.

Singleton-saal on protsessitasemeline atomaarne lipp. Sama protsessis teise eksemplari loomisel tagastatakse `Error::DuplicateInstance`. Esimese eksemplari vabastamisel lipp kehtetuks. `shutdown()` peatab ülesannete vastu võtmise ja vabastab lipu, jättes maha jääkide käepidemeta.
