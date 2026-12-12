# anydb

`anydb` yra anydb įterptinio variklio crate: procese surenka „vieną Infra/CDC/GC branduolį + N SQL darbo branduolių“, tiesiogiai kviečia katalogą, vykdytoją ir TiKV klientą, praleidždamas PostgreSQL Wire kodavimą ir dekodavimą.

Jis sprendžia dvi problemų rūšis:

- programai arba testui reikalingas tikras daugiabučio SQL variklis tame pačiame procese, be tinklo ir protokolų sąnaudų;
- Slaptajam procesui `anydbd` reikia pakartotinai panaudojamo paleidimo pagrindo: branduolio parinkimas, pririšimas, klaidų sklaida tarp branduolių, apskaitos suvedimas ir sklandus sustabdymas – visa tai sutelkta čia.

## Greita pradžia

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // pridėti dar 1 Infra branduolį, iš viso 3 branduoliai
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` dabartiniame gijoje turi tik vieną instancijos lizdą. Pakartotinis kūrimas grąžina `Error::DuplicateInstance`; pirmąją instanciją sunaikinus galima sukurti naują.

## Pagrindiniai tipai

- `AnyDbInstance`: turi Infra branduolį ir `worker_core_cnt` darbo branduolių; atsako už branduolio parinkimą, nuoseklią CDC klaidų sklaidą, apskaitą ir valdymo eiles.
- `SessionHandle`: `!Send` įtertinis SQL rankena, pririšta prie dabartinio reaktoriaus. Sakiniai vykdomi per `anydb_parser -> anydb_plan -> anydb_exec`, virtualūs lentelės sudaromi naudojant `anydb_sysview`, o `EXPLAIN` atvaizduoja `anydb_gen`; palaikomos kelių lentelių JOIN, `WHERE`, agregacijos, langų funkcijos, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, aiškios transakcijos ir papildomų protokolų parametrai.
- `PgTenantAuth`: prisijungimo analizė ir jungčių priėmimas, grindžiami `TenantPlane`; maršrutizavimas pagal TLS SNI, `tenant` parametrą, `user@tenant` ir numatytąjį tenantą, o per `SYS_CONN_LEASE` trijuose lygiuose – tenantas, duomenų bazė, vaidmuo – taikomas jungčių skaičiaus apribojimas.
- `EmbedSqlSession`: įgyvendina `SqlSessionSpi`, kad `pg/server` galėtų tiesiogiai valdyti PG Wire jungtį.
- `EmbedReplBackend`: įgyvendina `pg/repl` `ReplBackend`; lizdai ir momentinių nuotraukų lygis optimistiškai valdomi Percolator transakcijomis, atliekant atomines compare-and-put operacijas, o pakeitimų srautas gaunamas iš to paties keyspace CDC.
- `UsageFlushMsg`: `Copy` apskaitos gabalas, per `hio::chan` siunčiamas iš darbo branduolio į Infra branduolį.

## Savybių valdymas

`pg` savybė įjungia visą SQL vykdymo grandinę, Tier-2, visateksnę paiešką ir skaidymo galimybes, taip pat įtraukia `sql/*`, `anydb_fts`, `anydb_partition` ir kitas priklausomybes; `mariadb`, `oracle`, `valkey` šiuo metu registruoja tik atitinkamus `EngineModuleSpi` deskriptorius ir neįtraukia SQL krūvos.

Jei reikia tik ne PostgreSQL variklio, galima naudoti `--no-default-features --features valkey` (arba `mariadb`, `oracle`): įtertinis sluoksnis atskleidžia tik konfigūraciją, modulio deskriptorius, paleidimo metrikas ir apskaitos gabalus, o SQL tipai, tokie kaip `AnyDbInstance`, `EmbedSqlSession`, neįtraukiami į kompiliaciją.

## Konfigūracija

`AnyDbConfig` apima keyspace, branduolio parinkimą, work_mem, TiKV 9 optimizavimą, gRPC suspaudimą, AutoID talpyklą, TLS, apskaitos išvalymą ir šaltojo sluoksnio užpildą. Jei `pd_endpoint_li` tuščias, naudojamas procese veikiantis deterministinis mock klasteris; jei nenurodytas – jungiamasi su PD, analizuojamas arba kuriamas keyspace, aptinkami store ir užmezgamas tikras TiKV klientas.

`tls_mode_explicit` registruoja, ar režimas buvo aiškiai nurodytas operatoriaus: tik nustatytas režimas, esant visiems sertifikatams, gali būti pakeltas į `allow`; aiškiai nurodytas `disabled` lieka nepakitęs. `auto_create_keyspace` valdo, ar keyspace sukurti, jei jo nėra.

Svarbūs apribojimai:

- `default_tenant_timeout` yra tik `CREATE TENANT` kūrimo etapo šablonas; numatytoji reikšmė `0` reiškia, kad apribojimas netaikomas, o veikimo metu nėra jokio bendro griežto laiko apribojimo.
- Sesijos laiko limitas parenkamas kaip mažiausia nulinė reikšmė iš keturių lygių – tenantas, duomenų bazė, vaidmuo, sesija; `SET ... = 0` arba labai didelė reikšmė negali peržengti aukštesnio lygio nulinio apribojimo.
- `autoid` numatytos reikšmės: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` numatytoji reikšmė – `None`.

## Sakinių vykdymo semantika

- Vienas `SimpleQuery` gali apimti kelis sakinius: `execute_simple` juos vykdo po vieną pagal analizatoriaus nustatytas sakinių ribas, grąžina kiekvieno sakinio išvestį ir sustoja, jei nepavyksta pirmasis. Nepavykus veiksmui aiškioje transakcijoje, dabartinė transakcija atšaukiama ir pereinama į `Failed` būseną. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` dabartinės transakcijos viduje palaiko išsaugojimo taškų gylį, o naudojant juos už transakcijos ribų grąžinama `25P01`; `BEGIN ISOLATION LEVEL ...` pradeda transakciją su prašomu izoliacijos lygiu, o serijizuotose transakcijose rašymo poslinkis patvirtinimo metu atmetamas atliekant predikato patikrą ir grąžinama `40001`. Priežastis: trūksta vertimo
- Suspenduotas Portal pirmojo `Execute` metu materializuoja visas eilutes ir jas įkaso; vėlesni `Execute` tik išskaido duomenis pagal poslinkį ir nebeatlieka DML veiksmų. Laiko limitas tikrinamas prieš pririšimą. Priežastis: trūksta vertimo
- Duomenis keičiantys CTE pirmiausia vykdo `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, o grąžintas eilutes materializuoja kaip `VALUES` santykį ir tik tada vykdo pagrindinį sakinį; pakeitimų CTE be `RETURNING` nepalaikomi. Neaiškioje transakcijoje visas sakinys patvirtinamas vienoje transakcijoje. Priežastis: trūksta vertimo
- SQL rodykles transakcijos metu materializuoja `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` palaiko `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ir `BACKWARD`, o `CLOSE` uždaro vieną arba visas rodykles; fiksavimo ar atšaukimo metu uždarydamos nelaikomos rodyklės, o `WITH HOLD` grąžina `0A000`.
- `now()`, `current_timestamp` ir kiti sakinio laikas to paties sakinio eilutėse ir išraiškose išlieka vienodi.
- DML be `RETURNING` vis tiek generuoja `INSERT 0 N`, `UPDATE N`, `DELETE N` pagal faktiškai paveiktų eilučių skaičių.
- `ON CONFLICT DO UPDATE`, remdamasis konflikto eilute, perrašo tik `SET` stulpelius; `EXCLUDED` ir tikslo lentelės stulpeliai gali kartu dalyvauti išraiškoje. Įjungus `anydb.on_conflict_defer_autoid` pirmiausia aptinkami pagrindinio rakto ir unikaliosiosios indeksų konfliktai, tada priskiriamas AutoID, o įrašymo nesėkmė atšaukia paskutinį priskyrimą. Antrą kartą tame pačiame komandoje pataikius į tą patį konflikto tašką grąžinama `21000`; `DO UPDATE`, `DO SELECT` ir `MERGE` kiekvienas pateikia atitinkamą PostgreSQL pradinį pranešimą.

## 2 tipo galimybės

`SessionHandle` prieš planuotoją apdaro plėtinių sakinių grupę:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ir be parametrų `SELECT func()` kompiliuojami ir vykdomi per `anydb_plpgsql`. Dabartinis prieglobis vykdo tik valdymo srautą, priskyrimą, `RAISE` ir išraiškas; funkcijos kūne įterptas SQL grąžina `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registruoja `anydb_trigger` deskriptorius; prieš `INSERT`/`UPDATE`/`DELETE` ir po jų pagal įvykį po vieną kartą suveikia sakinių lygio `BEFORE`/`AFTER` trigeriai; paprastas ir plėstinis užklausų protokolas eina tuo pačiu trigerių keliu, o eilučių lygio ir perėjimo lentelės trigeriams vis tiek reikia vykdytojo eilučių konvejerio.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` sukuria `anydb_partition` katalogą, o `partition_for(table, key)` grąžina pataikytą fizinį skiltinį.
- `to_tsvector(...) @@ to_tsquery(...)` tiesiogiai įvertinamas per `anydb_fts`; parametrai skaidomi pagal viršutinio lygio kablelius, o eilučių viduje esantys kableliai neatskiriami; `LISTEN`/`UNLISTEN`/`NOTIFY` paskirstomi per variklio sesijų stebėjimo lentelę, o `take_notification_li()` paima ir perduoda pranešimą. `NOTIFY` perduodamas tik fiksavus transakciją; atšaukus arba sugedus sakiniui laikini įrašai išmetami. `rls_visible(table, cmd, ...)` eilučių matomumą nustato naudodamas `RlsPolicy`/`RlsPlan`.

## Topologija ir išjungimas

`new()` per `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` pasirenka branduolį; kai `pin_cpu_li` nėra tuščias, naudojamas `Placement::PinList`. Ribotoje talpykloje, kai CPU prisirišimas atsisakomas, išlaikomas pasirinktas branduolis ir užregistruojamas vienas aiškus įspėjimas.

`run_topology()` per `hio::run_each` paleidžia realiai `N + 1` prisirišusias gijas: kiekviena gija iškviečia `pin_verify`; Infra branduolys renka visų darbo branduolių `CoreState`, `ChangeWatcher` išskirtus priėmimo galinius taškus perduoda atitinkamiems darbo branduoliams, sutankina apskaitos skilnius ir realioje klasterio aplinkoje stumia GC saugos taškus. Kiekvienas darbo branduolys sukuria variklį ir vykdo kviestuvo pateiktą darbo ciklą.

Infra branduolys išskirtinai valdo tvarkingą katalogo CDC konvejerį, GC koordinavimą ir apskaitos sutankinimą; darbo branduoliai nesidalija rašomu verslo būsenos duomenimis. `CdcPipeline` patvirtintus pakeitimus paverčia kompaktiškais `InvalidationKey`, o `ChangeWatcher` pagal fiksavimo tvarką juos perduoda kiekvieno darbo branduolio katalogo, kliento, AutoID ir skiltinių negaliojimo tvarkyklėms; kai darbo branduolio žiedinė eilė perpildoma, pranešimai sujungiami į vieną visuminį negaliojimą ir, atkūrus, vėl perduodami – tylus praradimas nevyksta. Įterptas viengijis surinkimas ir `run_topology` naudoja tuos pačius `ChangeWatcher` galinius taškus.

Vieno egzemplioriaus lizdas yra proceso lygio atominis žymeklis: antrasis to paties proceso egzempliorius grąžina `Error::DuplicateInstance`, o sunaikinus pirmąjį egzempliorių žymeklis atleidžiamas. `shutdown()` sustabdo darbų priėmimą ir atleidžia žymeklį; likusių rankenų nebelieka.
