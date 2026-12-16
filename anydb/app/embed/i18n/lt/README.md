# anydb

`anydb` yra integruoto variklio krepšys anydb: jis procese sujungia „vieną Infra/CDC/GC branduolį + N SQL darbuotojų branduolių", tiesiogiai kviesdamas katalogą, vykdytoją ir TiKV klientą, aplenkdamas PostgreSQL Wire kodavimą ir dekodavimą.

Jis sprendžia dvi problemų kategorijas:

- Programos ar testai turi vykdyti tikrą daugelio organizacijų SQL variklį tame pačiame procese, nesukeldami tinklo ar protokolo papildomos naštos;
- `anydbd` demonas reikalauja pakartotinai panaudojamo paleidimo pagrindo: branduolių parinkimas, susiejimas, tarpbranduolių negaliojimo skelbimas, sąskaitų apibendrinimas ir sklandus užbaigimas – visa tai centralizuota čia.

## Greitas pradėjimas

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // prideda 1 Infra branduolį, iš viso 3 branduoliai
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` turi po vieną instancijos vietą kiekvienam gijimui. Pakartotinis kūrimas grąžina `Error::DuplicateInstance`; instanciją galima sukurti iš naujo po to, kai pirmoji bus paleista.

## Branduolių tipai

- `AnyDbInstance`: valdo Infra branduolį ir `worker_core_cnt` darbuotojų branduolius; atsakingas už branduolių parinkimą, tvarkingą CDC negaliojimo skelbimą, sąskaitas ir valdymo eiles.
- `SessionHandle`: `!Send` integruotas SQL valdiklis, susietas su dabartiniu reaktoriumi. Teiginiai vykdomi per `anydb_parser -> anydb_plan -> anydb_exec`; virtualios lentelės sintetamos per `anydb_sysview`, o `EXPLAIN` atvaizduojamas per `anydb_gen`. Palaiko kelių lentelių JOIN, `WHERE`, apibendrinimą, langų funkcijas, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, aiškiai apibrėžtus sandorius ir išplėstus protokolo parametrus.
- `PgOrgAuth`: prisijungimo sprendimas ir ryšio priėmimas remiantis `OrgPlane`, maršrutizavimas TLS SNI, `org` parametro, `user@org` ir numatytosios organizacijos tvarka, taip pat ryšio ribų taikymas organizacijos/databazės/rolės lygmenimis per `SYS_CONN_LEASE`.
- `EmbedSqlSession`: įgyvendina `SqlSessionSpi`, leidžiant `pg/server` tiesiogiai jį valdyti per PG Wire ryšius.
- `EmbedReplBackend`: įgyvendina `ReplBackend` iš `pg/repl`; lizdai ir momentinių nuotraukų vandens ženklai naudoja optimistinius Percolator sandorius atomiškam palyginimui ir įrašymui, o pokyčių srautas gaunamas iš to paties raktų erdvės CDC.
- `UsageFlushMsg`: `Copy` sąskaitos fragmentas, siunčiamas iš darbuotojų branduolių į Infra branduolį per `hio::chan`.

## Funkcijų vartai

`pg` funkcija įjungia visą SQL vykdymo grandinę, 2-ojo lygio sluoksnį, visatekstinę paiešką ir skaidymo galimybes, įtraukdama priklausomybes, pavyzdžiui, `sql/*`, `anydb_fts` ir `anydb_partition`; `mariadb`, `oracle` ir `valkey` šiuo metu registruoja tik atitinkamus `EngineModuleSpi` deskriptorius, neįtraukdami SQL stako.

Kai reikalingas tik ne PostgreSQL variklis, naudokite `--no-default-features --features valkey` (arba `mariadb`, `oracle`): įterptasis sluoksnis tuomet atskleidžia tik konfigūraciją, modulio deskriptorius, veikimo metrikas ir apskaitos segmentus, o SQL tipai, pavyzdžiui, `AnyDbInstance` ir `EmbedSqlSession`, neįtraukiami į kompiliaciją.

## Konfigūracija

`AnyDbConfig` apima raktų erdvę, branduolių parinkimą, `work_mem`, TiKV 9 derinimą, gRPC suspaudimą, AutoID talpyklą, TLS, apskaitos duomenų išsiųstimą ir šaltojo lygio užuominas. Kai `pd_endpoint_li` yra tuščias, naudojamas procese veikiantis deterministinis imituotas klasteris; kai nėra tuščias, jungiamasi prie PD, nustatoma arba sukuriamas raktų erdvė, aptinkamos saugyklos ir užmezgamas realus TiKV klientas.

`tls_mode_explicit` registruoja, ar režimas buvo aiškiai nurodytas operatoriaus: tik dedukuotas režimas, kai yra sertifikatų, pakeliamas į `allow`, o aiškiai nurodytas `disabled` lieka nepakitęs. `auto_create_keyspace` nulemia, ar raktų erdvė bus sukurta, jei jos nėra.

Svarbūs apribojimai:

- `default_org_timeout` yra tik kūrimo metu naudojamas `CREATE ORG` šablonas; numatytoji reikšmė `0` reiškia, kad apribojimo nėra. Veikimo metu nėra bendro galutinio laikotarpio apribojimo.
- Sesijos laikotarpis nustatomas imant mažiausią nelygią nuliui reikšmę organizacijos, duomenų bazės, vaidmens ir sesijos lygmenyse; `SET ... = 0` arba per didelė reikšmė negali pakeisti nelygios nuliui aukštesnio lygio ribos.
- `autoid` numatytosios reikšmės: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` pagal nutylėjimą yra `None`.

## Teiginių vykdymo semantika

- `SimpleQuery` gali būti sudarytas iš kelių sakinių: `execute_simple` juos vykdo po vieną pagal analizatoriaus nustatytas ribas, grąžina kiekvieno sakinio rezultatą ir sustoja pasitaikius pirmajam klaidos atvejui. Klaida aiškiam sandoriui atšaukia einamąjį sandorį ir pereina į `Failed` būseną. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` išlaiko taškų gylį einamajame sandoryje; juos naudojant ne esant sandoriui grąžinama `25P01`. `BEGIN ISOLATION LEVEL ...` pradeda sandorį nurodytu izoliacijos lygiu; serializuojamuose sandoriuose rašymo poslinkis atmetamas fiksavimo metu atliekant predikatų patikrą ir grąžinama `40001`.
- Laukiantis portalas, atlikus pirmąjį `Execute`, suformuoja ir į talpyklą įrašo visas eilutes; vėlesni `Execute` kvietimai tik ištraukia fragmentą pagal poslinkį ir nebekartoja DML veiksmų. Laiko limitai tikrinami prieš pririšimą.
- Duomenis keičiantys CTE pirmiausia vykdo `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, grąžintas eilutes suformuoja į `VALUES` relaciją, o tada vykdo pagrindinį sakinį; CTE, keičiantys duomenis be `RETURNING`, nepalaikomi. Taikant neaiškius sandorius, visas sakinys fiksuojamas tame pačiame sandoryje.
- SQL žymenys suformuojami sandorio viduje naudojant `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` palaiko `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ir `BACKWARD`. `CLOSE` uždaro vieną žymenį arba visus žymenis. Nelaikomi žymenys uždariami fiksavimo arba atšaukimo metu. `WITH HOLD` grąžina `0A000`.
- Sakinių laiko žymos, tokios kaip `now()` ir `current_timestamp`, išlieka nuoseklios visose to paties sakinio eilutėse ir išraiškose.
- DML be `RETURNING` vis tiek generuoja `INSERT 0 N`, `UPDATE N` ir `DELETE N` pagal faktiškai paveiktų eilučių skaičių.
- `ON CONFLICT DO UPDATE` perrašo tik konfliktuojančios eilutės `SET` stulpelius. Išraiškose gali dalyvauti tiek `EXCLUDED`, tiek tikslinio stalo stulpeliai. Kai įjungta `anydb.on_conflict_defer_autoid`, pirminio rakto ir unikaliojo indekso konfliktai pirmiausia aptinkami prieš skiriant AutoID. Rašymo nesėkmė atšaukia paskutinį AutoID priskyrimą. Antrasis susidūrimas su tuo pačiu konfliktavimo objektu tame pačiame įsakyme grąžina `21000`. `DO UPDATE`, `DO SELECT` ir `MERGE` kiekvienas turi savo natūralų PostgreSQL klaidos pranešimą.

## Antrojo lygio galimybės

`SessionHandle` prieš planuotoją apdoroja plėtinių sakinių rinkinį:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ir parametrų neturintys `SELECT func()` yra kompiliuojami ir vykdomi per `anydb_plpgsql`. Dabartinis hostas vykdo tik valdymo srautus, priskyrimus, `RAISE` ir išraiškas. Funkcijos kūne įterptas SQL grąžina `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registruoja `anydb_trigger` deskriptorius. Prieš ir po `INSERT`/`UPDATE`/`DELETE`, teiginio lygio `BEFORE`/`AFTER` trigeriai suveikia vieną kartą kiekvienam įvykiui. Paprastojo ir išplėstinio užklausų protokolai dalijasi tuo pačiu trigerių keliu. Eilutės lygio ir perėjimo lentelės trigeriams vis dar reikia vykdytojo eilučių srauto.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` sukuria `anydb_partition` katalogą. `partition_for(table, key)` grąžina atitinkamą fizinę skiltį.
- `to_tsvector(...) @@ to_tsquery(...)` yra vertinamas tiesiogiai per `anydb_fts`. Parametrai skaidomi pagal viršutinio lygio kablelius. Žingsnyje esantys kableliai nesiskaidomi. `LISTEN`/`UNLISTEN`/`NOTIFY` perduodami per variklio sesijų klausymosi lentelę. `take_notification_li()` gauna ir perduoda pranešimus. `NOTIFY` perduodamas tik fiksavus sandorį. Laukiantys įrašai pašalinami atšaukus sandorį arba nepavykus teiginiui. `rls_visible(table, cmd, ...)` nustato eilučių matomumą naudojant `RlsPolicy`/`RlsPlan`.

## Topologija ir išjungimas

`new()` pasirenka branduolį per `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Kai `pin_cpu_li` nėra tuščias, naudojamas `Placement::PinList`. Jei procesoriaus pririšimas atmetamas ribotoje konteineryje, pasirinktas branduolys išlaikomas ir užregistruojamas vienas aiškus įspėjimas.

`run_topology()` naudoja `hio::run_each`, kad paleistų realius `N + 1` pririštus gijas. Kiekviena gija viduje iškviečia `pin_verify`. Infra branduolys renka `CoreState` iš visų darbininkų branduolių, perduoda iš `ChangeWatcher` išskirtus priėmimo galus atitinkamiems darbininkų branduoliams, užbaigia apskaitos intervalus ir atnaujina saugius GC taškus realiu klasteryje. Kiekvienas darbininkų branduolys sukuria savo variklį ir vykdo skambintojo pateiktą darbo ciklą.

Infra branduolys išskirtinai valdo sekancinio katalogo CDC duomenų grandinę, GC koordinavimą ir apskaitos užbaigimą. Darbiniai branduoliai nesidalija rašomo verslo būsenos duomenimis. `CdcPipeline` patvirtintus pakeitimus paverčia kompaktiškais `InvalidationKey` įrašais. `ChangeWatcher` juos tvirtinimo tvarka perduoda kiekvieno darbinio branduolio katalogo, organizacijos, AutoID ir skirsnių negaliojimo valdytojams. Kai darbinio branduolio žiedinė eilė būna pilna, atnaujinimai sujungiami į vieną visiško negaliojimo pranešimą ir perduodami po atkūrimo, be tylinio praradimo. Įterptas vienos gijos modulis ir `run_topology` naudoja tuos pačius `ChangeWatcher` galinius taškus.

Vienetinis lizdas yra proceso lygmens atominis ženklas. Antrasis egzempliorius tame pačiame procese grąžina `Error::DuplicateInstance`. Ženklas atleidžiamas išmetus pirmąjį egzempliorių. `shutdown()` nustoja priimti darbą ir atleidžia ženklą. Liktinių rankenių nesuformuojama.
