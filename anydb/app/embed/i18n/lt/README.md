# anydb

`anydb` yra anydb įterptinio variklio crate: jis proceso viduje surenka „vieną Infra/CDC/GC branduolį + N SQL darbo branduolių“, tiesiogiai kviečia katalogą, vykdytoją ir TiKV klientą, apeidamas PostgreSQL Wire kodavimą ir dekodavimą.

Jis sprendžia dvi problemų kategorijas:

- Programai arba testui tame pačiame procese reikia veikti su tikru daugelio nuomininkų SQL varikliu, neprisiimant tinklo ar protokolo sąnaudų;
- `anydbd`

## Greita pradžia

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Pridėti 1 Infra branduolį, iš viso 3 branduoliai
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Kiekviename gijoje `AnyDbInstance` yra tik vienas instancijos lizdas. Pakartotinas kūrimas grąžina `Error::DuplicateInstance`; naują instanciją galima sukurti tik atlaisvinus pirmąją.

## Branduolių tipai

- `AnyDbInstance`: turi Infra branduolį ir `worker_core_cnt` darbo branduolių; atsako už branduolių pasirinkimą, nuoseklų CDC negaliojimo išsklaidymą, apskaitą ir kontrolinę eilę.
- `SessionHandle`: prie dabartinio Reactor surišta `!Send` integruota SQL rankena. Užklausos vykdomos per `anydb_parser -> anydb_plan -> anydb_exec`; virtualiąsias lenteles sudaro `anydb_sysview`, o `EXPLAIN` atvaizduoja `anydb_gen`. Palaikomas kelių lentelių JOIN, `WHERE`, agregavimas, langų funkcijos, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, aiškios transakcijos ir išplėstiniai protokolo parametrai.
- `PgOrgAuth`: loginio sprendimą ir jungčių prieigą, grindžiamą `OrgPlane`. Jungtys maršrutizuojamos pagal TLS SNI, `org` parametrą, `user@org`, numatytąjį nuomininką; per `SYS_CONN_LEASE` jungčių apribojimai griežtai pritaikomi nuomininko / duomenų bazės / vaidmens lygmenimis.
- `EmbedSqlSession`: įgyvendina `SqlSessionSpi`, kad `pg/server` galėtų tiesiogiai valdyti jungtį per PG Wire.
- `EmbedReplBackend`: įgyvendina `ReplBackend` iš `pg/repl`; lizdai ir snapšutų lygio ženkliukai realizuojami optimistine Percolator transakcija, atliekančia atominius palyginimo ir pakeitimo (CAS) veiksmus, o pokyčių srautas kyla iš to paties raktų erdvės CDC.
- `UsageFlushMsg`: darbo branduolių per `hio::chan` į Infra branduolį siunčiamas `Copy` apskaitos segmentas.

## Funkcijų jungikliai

`pg` funkcija leidžia įjungti visą SQL vykdymo grandinę, Tier-2, visateksčio paiešką ir skaidymą bei įtraukti tokias priklausomybes kaip `sql/*`, `anydb_fts` ir `anydb_partition`; o `mariadb`, `oracle` ir `valkey` šiuo metu registruoja tik atitinkamus `EngineModuleSpi` deskriptorius ir neįtraukia SQL krūvos.

Kai reikia tik ne PostgreSQL variklio, naudokite `--no-default-features --features valkey` (arba `mariadb`, `oracle`): tokiu atveju integruotasis sluoksnis atskleidžia tik konfigūraciją, modulio deskriptorius, veikimo metrikas ir apskaitos segmentus, o SQL tipai, tokie kaip `AnyDbInstance` ir `EmbedSqlSession`, nekompiliuojami.

## Konfigūracija

`AnyDbConfig` apima raktų erdvę, branduolių pasirinkimą, darbo atmintį, TiKV 9 optimizavimą, gRPC suspaudimą, AutoID talpyklą, TLS, apskaitos išvalymą ir šalto saugojimo užpildą. Kai `pd_endpoint_li` tuščias, naudojamas procese veikiantis deterministinis imituotas klasteris; kai netuščias, įsijungiama į PD, analizuojama arba kuriama raktų erdvė, aptinkami saugojimo mazgai ir sukurtas tikras TiKV klientas.

`tls_mode_explicit` fiksuoja, ar režimas nurodytas operatoraus aiškiai: kai sertifikatai prieinami, tik išvedamas režimas pakeliamas į `allow`, o aiškiai nurodytas `disabled` lieka nepakitęs. `auto_create_keyspace` valdo, ar raktų erdvei nesant ji sukurianti automatiškai.

Raktų apribojimai:

- `default_org_timeout` tarnauja tik kaip šablonas `CREATE ORG` kūrimo metu; numatytoji reikšmė `0` reiškia, kad apribojimų nėra. Veikimo metu globalaus griežto laiko limito nėra.
- Sesijos laiko limitą lemia mažiausia nelitinė reikšmė organizacijos, duomenų bazės, vaidmens ir sesijos lygmenimis; `SET ... = 0` arba per didelė reikšmė negali pataisyti nelitinės viršutinio lygmens ribos.
- `autoid` numatytosios reikšmės: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` pagal numatymą yra `None`.

## Teiginių vykdymo semantika

- `SimpleQuery` gali apimti kelias užklausas: `execute_simple` jas vykdo po vieną pagal analizatoriaus pateiktas ribas, grąžina kiekvienos užklausos išvestį ir sustabdą pri artame klaidos punkte. Klaida aiškioje transakcijoje atšaukia dabartinę transakciją ir perkelia į `Failed` būseną. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` dabartinėje transakcijoje išlaiko išsaugojimo taškų gylį; naudojant juos ne transakcijos metu grąžinama `25P01`. `BEGIN ISOLATION LEVEL ...` pradeda transakciją su prašomu izoliacijos lygiu; serijizuojamoje transakcijoje rašymo nukrypimai atmetami patvirtinimo metu atliekant predikatų patikrą ir grąžinama `40001`.
- Nenbaigta Portal pirmojo `Execute` metu materializuoja ir talpina visus eilutes; vėlesni `Execute` kvietimai tik išskiria rezultatus pagal poslinkį ir nekartojami DML. Laiko limitas tikrinamas prieš susiejimą.
- Duomenų keitimo CTE pirmiausia vykdo `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializuoja grąžinamas eilutes kaip `VALUES` santykį, o tada vykdo pagrindinę užklausą; modifikuojantys CTE be `RETURNING` nepalaikomi. Neaiškioje transakcijoje visa užklausa patvirtinama vienoje transakcijoje.
- SQL rodyklės transakcijos metu materializuojamos per `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` palaiko `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ir `BACKWARD`. `CLOSE` uždaro vieną arba visas rodykles. Rodyklės, kurios nebuvo su `WITH HOLD`, uždaromos patvirtinus arba atšokus transakciją. `WITH HOLD` grąžina `0A000`.
- Instrukcijos laiko žymos (pvz., `now()` ir `current_timestamp`) išlieka nuoseklios visose tos pačios instrukcijos eilutėse ir išraiškose.
- DML be `RETURNING` vis tiek pagal faktiškai paveiktų eilučių skaičių generuoja `INSERT 0 N`, `UPDATE N` ir `DELETE N`.
- `ON CONFLICT DO UPDATE` tik perrašo `SET` sakinio stulpelius konflikto eilutės vertėmis. Tiek `EXCLUDED`, tiek tikslinio stalo stulpeliai gali dalyvauti išraiškų skaičiavime. Įjungus `anydb.on_conflict_defer_autoid`, pirmiausia tikrinami pagrindinio rakto ir unikaliojo indekso konfliktai, o tada skiriamas AutoID. Nepavykus įrašyti, atšaukiamas paskutinis AutoID priskyrimas. Antrasis to paties konflikto taikinio pataikymas toje pačioje komandoje grąžina `21000`. `DO UPDATE`, `DO SELECT` ir `MERGE` kiekvienas pateikia natyvią PostgreSQL klaidos žinutę.

## Antriniai gebėjimai

`SessionHandle` prieš planuotoją apdoroja išplėstinių instrukcijų rinkinį:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ir `SELECT func()` be parametrų kompiliuojami ir vykdomi naudojant `anydb_plpgsql`. Dabartinis prieglobėlis vykdo tik valdymo srautus, priskyrimus, `RAISE` ir išraiškas. Į funkcijos kūną įterpta SQL grąžina `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registruoja deskriptorius `anydb_trigger`. Prieš `INSERT`/`UPDATE`/`DELETE` ir po jų instrukcijos lygio `BEFORE`/`AFTER` trigeriai suveikia kiekvieno įvykio metu. Paprastosios užklausos protokolas ir išplėstinės užklausos protokolas naudoja tą patį trigerių kelią. Eilučių lygio trigeriams ir perėjimo lentelių trigeriams vis dar reikia vykdytojo eilučių konvejerio palaikymo.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` sukuria `anydb_partition` katalogą. `partition_for(table, key)` grąžina atitinkamą fizinį skiltinį.
- `to_tsvector(...) @@ to_tsquery(...)` tiesiogiai įvertinamas naudojant `anydb_fts`. Parametrai skirstomi pagal viršutinio lygio kablelius; kableliai eilučių viduje neapdorojami. `LISTEN`/`UNLISTEN`/`NOTIFY` paskirstomi per variklio sesijų stebėjimo lentelę. `take_notification_li()` gauna ir pateikia pranešimus. `NOTIFY` pateikiamas tik patvirtinus transakciją. Atliekant atšaukimą arba nepavykus instrukcijai, laukiantys elementai pašalinami. `rls_visible(table, cmd, ...)` nustato eilučių matomumą naudodamas `RlsPolicy`/`RlsPlan`.

## Topologija ir uždarymas

`new()` pasirenka branduolį naudodamas `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Jei `pin_cpu_li` nėra tuščias, naudojamas `Placement::PinList`. Jei ribotoje aplinkoje CPU susiejimas atmetamas, pasirinktas branduolis paliekamas ir žurnale užrašomas aiškus įspėjimas.

`run_topology()` naudodamas `hio::run_each` paleidžia realius `N + 1` susietų gijų. Kiekvienos gijos viduje kviečiamas `pin_verify`. Infra struktūros branduolys renka `CoreState` iš visų darbo branduolių, perduoda `ChangeWatcher` atskirtus priėmimo galinius taškus atitinkamiems darbo branduoliams, užbaigia skaičiavimo skilinius ir realiuose klasteriuose stumia GC saugos taškus. Kiekvienas darbo branduolys sukuria savo variklį ir vykdo kviestuvo pateiktą darbo ciklą.

Infra struktūros branduolys išskirtinai valdo tvarkingą katalogo CDC kanalą, GC koordinavimą ir sąskaitų apskaitą. Darbo branduoliai nesidalija rašomu verslo būsenos duomenimis. `CdcPipeline` patvirtintus pakeitimus paverčia kompaktiškais `InvalidationKey` įrašais. `ChangeWatcher` pagal patvirtinimo tvarką paskirsto šiuos įrašus kiekvieno darbo branduolio katalogo, organizacijos, AutoID ir skiltinių nebegaliojimo tvarkytuvams. Kai kurio darbo branduolio žiedinė eilutė užpildyta, atnaujinimai sujungiami į vieną visiško nebegaliojimo pranešimą ir pateikiami atkūrus sistemą, todėl tyliai nepradingsta. Įterptas viengijinis assembleris ir `run_topology` naudoja tą patį `ChangeWatcher` galinį tašką.

Vieno egzemplioriaus lizdas yra proceso lygmens atominis vėžulys. Bandant tame pačiame procese sukurti antrą egzempliorių, grąžinama `Error::DuplicateInstance`. Išleidus pirmąjį egzempliorių, šis vėžulys taip pat atšaukiamas. `shutdown()` nustoja priimti užduotis ir atšaukia šį vėžulį, nepalikdamas jokių likusių rankenų.
