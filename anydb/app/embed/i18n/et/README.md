# anydb

`anydb` on anydbi sisseehitatud mootori crate: see koondab protsessi sees «ühe Infra/CDC/GC tuuma + N SQL-töötuuma», kutsub otse katalogit, täitjat ja TiKV klienti ning vahelejätab PostgreSQL Wire kodeerimise ja dekodeerimise.

See lahendab kahte tüüpi probleeme:

- Rakendus või test peab saama samas protsessis käitada päris mitmetenantset SQL-mootorit ilma võrgu- ja protokollihädaühenduseta;
- Demoonil `anydbd` on vaja taaskasutatavat käitumisasja: tuuma valimine, sidumine, tuumadevaheline türistamisleiviit, tasustamise koondamine ja korralik väljalülitamine on kõik koondatud siia.

## Kiire alustamine

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Lisa veel 1 Infra-tuum, kokku 3 tuuma
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`-l on praeguses jooksus ainult üks instantsipesa. Korduv loomine tagastab `Error::DuplicateInstance`; pärast esimese instantsi destruktorit saab selle uuesti luua.

## Põhitüübid

- `AnyDbInstance`: omab Infra-tuuma ja `worker_core_cnt` töötuuma; vastutab tuuma valimise, järjestatud CDC türistamisleiviidu, tasustamise ja juhtimisjärjekorra eest.
- `SessionHandle`: `!Send` sisseehitatud SQL-käepide, mis on seotud praeguse reactoriga. Laused täidetakse läbi `anydb_parser -> anydb_plan -> anydb_exec`; virtuaaltabelid sünteesib `anydb_sysview` ja `EXPLAIN` renderdab `anydb_gen`; toetab mitme tabeli JOIN-i, `WHERE`-t, agregeerimist, akenfunktsioone, `ORDER BY`-t, `MERGE`-t, `COPY ... TO`-d, `UPDATE`-t, `DELETE`-t, `ON CONFLICT`-i, eksplitsiitseid transaktsioone ja laiendatud protokolliparameetreid.
- `PgTenantAuth`: `TenantPlane`-i põhinev sisselogimise tõlgendamine ja ühenduse lubamine; suunab järjekorras TLS SNI, `tenant`-parameetri, `user@tenant` ja vaikemarenti alusel ning rakendab `SYS_CONN_LEASE` kaudu ühenduste ülempiiri marenti/andmebaasi/rolli kolmel tasemel.
- `EmbedSqlSession`: rakendab `SqlSessionSpi`-t, et `pg/server` saaks seda PG Wire ühenduse kaudu otse juhtida.
- `EmbedReplBackend`: rakendab `pg/repl` `ReplBackend`-i; pesad ja hetkeseisude veeandmed uuendatakse optimistliku Percolator-transaktsiooni abil aatomse võrdluse-kirjeoperatsiooni kaudu ning muudatuste voog pärineb samast keyspace-i CDC-st.
- `UsageFlushMsg`: `Copy` tasustamistükk, mis saadetakse `hio::chan` kaudu töötuumalt Infra-tuumale.

## Omaduste kontroll

`pg` omadus lubab täieliku SQL-i täitmisketi, Tier-2, täistekstisõelu ja jagamise võimalused ning tõmbab kaasa sõltuvused nagu `sql/*`, `anydb_fts` ja `anydb_partition`; `mariadb`, `oracle` ja `valkey` registreerivad praegu ainult oma `EngineModuleSpi` kirjeldajaid ega too SQL-i virna sisse.

Kui on vaja ainult mitte-PostgreSQL-i mootorit, võib kasutada `--no-default-features --features valkey` (või `mariadb` või `oracle`): sisseehitatud kiht avaldab ainult konfiguratsiooni, moodulikirjeldusi, käitumismärgiduid ja tasustamistükke; SQL-i tüübid nagu `AnyDbInstance` ja `EmbedSqlSession` ei kuulu kompilatsiooni.

## Konfiguratsioon

`AnyDbConfig` hõlmab keyspace-i, tuuma valimist, work_mem-i, TiKV 9 optimeerimist, gRPC-kompressiooni, AutoID puhvrit, TLS-i, tasustamise väljapuhastamist ja külmlaigri hoidikut. Kui `pd_endpoint_li` on tühi, kasutatakse protsessisisest deterministlikku mock-klasterit; kui see pole tühi, ühendutakse PD-ga, tõlgendatakse või luuakse keyspace, avastatakse talletid ja loodakse reaalne TiKV klient.

`tls_mode_explicit` salvestab, kas režiimi määras operaatör eksplitsiitselt: ainult tuletatud režiim tõstetakse sertifikaatide olemasolul tasemele `allow`; eksplitsiitne `disabled` jääb muutumatuks. `auto_create_keyspace` määrab, kas keyspace luuakse automaatselt, kui see puudub.

Olulised piirangud:

- `default_tenant_timeout` on ainult `CREATE TENANT` loomiseaegne mall; vaikimisi `0` tähendab piiranguteta; käitusajal puudub globaalne range üleajapiirang.
- Istungi üleajapiirang valitakse marenti, andmebaasi, rolli ja istungi neljalt tasemelt nullist erineva miinimumina; `SET ... = 0` või ülisuur väärtus ei saa ületada kõrgema taseme nullist erinevat üleajapiirangut.
- `autoid` vaikimisi väärtused: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` on vaikimisi `None`.

## Lausete täitmisseemantika

- Üks `SimpleQuery` võib sisaldada mitut lauset: `execute_simple` täidab laused analüüsija antud lausepiiride järgi ükshaaval, tagastab iga lause väljundi ja peatub esimese ebaõnnestumise kohal. Eksplitsiitse transaktsiooni sees toimuv ebaõnnestumine teeb praeguse transaktsiooni tagasi ja viib olekusse `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` hoiavad praeguse transaktsiooni seesalvete sügavust; transaktsioonivälisel kasutamisel tagastatakse `25P01`; `BEGIN ISOLATION LEVEL ...` alustab transaktsiooni nõutud isoleerimistasemega; serialiseeritava transaktsiooni kirjutuskõrvalekalded lükatakse kinnitamisel predikaadikontrolli tõttu tagasi ja tagastatakse `40001`.
- Pooleliolev Portal materjaliseerib esimese `Execute` korral kõik read ja salvestab need vahemällu; järgmised `Execute`-id lõikavad ainult nihke alusel ega taasesita DML-i. Aegumist kontrollitakse sidumise eel.
- Andmeid muutvaid CTE-sid täidetakse esmalt `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` kaudu, materjaliseeritakse tagastatud read `VALUES`-suhteks ja alles seejärel täidetakse pealause; `RETURNING`-ita muutvaid CTE-sid ei toetata. Implitsiitse transaktsiooni korral kinnitatakse kogu laus ühes transaktsioonis.
- SQL-i kursorid materialiseeritakse transaktioonis `DECLARE ... CURSOR FOR` kaudu; `FETCH`/`MOVE` toetavad suundi `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ja `BACKWARD`; `CLOSE` sulgeb ühe või kõik kursorid; commit'is või rollback'is sulguvad kursorid, mida ei hoida, ning `WITH HOLD` tagastab `0A000`.
- `now()`, `current_timestamp` ja sarnased lausetasandi ajaväärtused jäävad ühe lause kõigi ridade ja väljendite vahel konsistentseks.
- Mitte-`RETURNING` DML-ile genereeritakse endiselt tegelikult mõjutatud ridade arvu põhjal `INSERT 0 N`, `UPDATE N` ja `DELETE N`.
- `ON CONFLICT DO UPDATE` alustab konfliktiridadest ja kirjutab üle ainult `SET` veerdude väärtused; `EXCLUDED` ja sihttabeli veered võivad mõlemad osaleda väljendis. Kui `anydb.on_conflict_defer_autoid` on lubatud, tuvastatakse esmalt põhi- ja unikaalindeksite konfliktid ning seejärel eraldatakse AutoID; kirjutamise ebaõnnestumise korral tagastatakse viimati eraldatud väärtus. Sama käsu sees sama konflikti sihtmärgi teine tabamine tagastab `21000`; `DO UPDATE`, `DO SELECT` ja `MERGE` kannavad igaüks oma PostgreSQLi algse tõrkekirje.

## 2. taseme võimekused

`SessionHandle` töötleb enne planeerijat ühe laienduslausete rühma:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ja parameetriteta `SELECT func()` kompileeritakse ning täidetakse `anydb_plpgsql` abil. Käesolev host täidab ainult juhtimisvoo, omistusi, `RAISE`-i ja väljendeid; funktsioonikehasse sisse põimitud SQL tagastab `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registreerib `anydb_trigger` kirjeldajad; `INSERT`/`UPDATE`/`DELETE` käivitab sündmuse järgi igaüks ühe kord lausetasandi `BEFORE`/`AFTER` käivitaja; liht- ja laiendatud päringuprotokollid kasutavad sama käivitajateed, samas readtasandi ja üleminekutabeli käivitajad vajavad endiselt täitja readpiipjoont.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` loob `anydb_partition` kataloogi ja `partition_for(table, key)` tagastab tabatud füüsilise partitsiooni.
- `to_tsvector(...) @@ to_tsquery(...)` arvutatakse otse `anydb_fts` abil; parameetrid jaotatakse peatasandi koma järgi, stringides olevad komad ei eraldata. `LISTEN`/`UNLISTEN`/`NOTIFY` edastatakse mootori siseses sessiooni jälgimistabelis ning `take_notification_li()` võtab teavitused vastu. `NOTIFY` edastatakse ainult transaktiooni commit'is; rollback'is või lause ebaõnnestumisel visatakse ajutised kirjed ära. `rls_visible(table, cmd, ...)` määrab read nähtavuse `RlsPolicy`/`RlsPlan` abil.

## Topoloogia ja väljalülitamine

`new()` valib tuuma `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` kaudu; kui `pin_cpu_li` pole null, kasutatakse `Placement::PinList`. Piiratud konteineris CPU sidumisest keeldumisel säilitatakse valitud tuum ja logitakse üks selge hoiatus.

`run_topology()` käivitab `hio::run_each` abil tegelikud `N + 1` sidunditud tööjoont: iga tööjoone sees kutsutakse `pin_verify`, Infra-tuum kogub kõigilt töötuumadelt `CoreState`, annab `ChangeWatcher`-ilt eraldatud vastuvõtupunktid vastavatele töötuumadele, tihendab arveldusviilud ning viib tegelikus klastris edasi GC turvapunkte. Iga töötuum loob oma mootri ja käivitab kutsuja pakutud töötsükli.

Infra-tuum haldab eksklusiivselt järjestatud kataloogi CDC piipjoa, GC koordineerimise ja arvelduse tihendamise; töötuumade vahel ei jagata kirjutatavat teenindusolekut. `CdcPipeline` projitseerib kinnitatud muudatused kompaktseteks `InvalidationKey`-deks ning `ChangeWatcher` edastab need commit'ide järjekorras iga töötuuma kataloogi, rendit, AutoID ja partitsiooni kehtetuksmuutmise töötlejale. Kui töötuuma ringmälu täitub, liidetakse muudatused üheks täielikuks kehtetuksmuutmiseks ning pärast taastumist edastatakse need uuesti, ilma vaikides pakette kaotamata. Sisemine ühejooneline konfiguratsioon ja `run_topology` kasutavad sama `ChangeWatcher`-i punktide komplekti.

Üksikinstantsi pesa on protsessitasandi aatomiline märgis: sama protsessi teine instants tagastab `Error::DuplicateInstance` ning esimese instantsi destruktor vabastab selle märgi. `shutdown()` lõpetab töö vastuvõtmise ja vabastab märgi; jääke käepidmeid ei teki.
