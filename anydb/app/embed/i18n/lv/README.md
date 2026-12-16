# anydb

`anydb` ir anydb iebūvētā dziniekata crate: tā procesī apvieno "vienu Infra/CDC/GC kodolu + N SQL darbinieku kodolu", tieši izsaukot katalogu, izpildītāju un TiKV klijentu, apbraujot PostgreSQL Wire kodēšanu/atskodēšanu.

Tā risina divu kategoriju problēmas:

- Lietotnei vai testiem ir jāpalaista īsts daudzorganizāciju SQL dzinietis tajā pašā procesā bez tīkla vai protokola izmaksām;
- `anydbd` démonam ir nepieciešams atkārtoti izmantojams izpildes atbalsta pamatnes slānis: kodolu izvēle, piesaiste, starpkodolu nevalidācijas translācija, aprēķinu agregācija un sakopta slēgšana ir centralizēti šeit.

## Ātrā sākšana

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // pievieno 1 Infra kodolu, kopā 3 kodoli
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` katram šimam ir viena instances slota. Dubulta izveide atgriež `Error::DuplicateInstance`; instanci var atveidot pēc pirmās atbrīvošanas.

## Pamata tipi

- `AnyDbInstance`: pieder Infra kodols un `worker_core_cnt` darbinieku kodoli; atbildīgs par kodolu izvēli, kārtotu CDC nevalidācijas translāciju, aprēķiniem un vadības rindām.
- `SessionHandle`: `!Send` iebūvēta SQL roka, kas saistīta ar pašreizējo reaktoru. Teikumus izpilda caur `anydb_parser -> anydb_plan -> anydb_exec`; virtuālās tabulas tiek sintezētas ar `anydb_sysview`, un `EXPLAIN` tiek renderēta ar `anydb_gen`. Atbalsta daudzu tabulu JOIN, `WHERE`, agregācijas, loga funkcijas, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, skaidras transakcijas un paplašinātus protokola parametrus.
- `PgOrgAuth`: pieteikšanās noteikšana un savienojuma pieņemšana, balstoties uz `OrgPlane`, maršrutēšana secībā TLS SNI, `org` parametrs, `user@org` un noklusējuma org, un savienojumu ierobežojumu izpilde org/datubāzes/loma līmeņos, izmantojot `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementē `SqlSessionSpi`, ļaujot `pg/server` to tieši vadīt pa PG Wire savienojumiem.
- `EmbedReplBackend`: implementē `ReplBackend` no `pg/repl`; slotas un momentuzņēmuma ūdenszīmes izmanto optimistiskas Percolator transakcijas atomāram salīdzināšanai un ievietošanai, mainīgo plūsma tiek iegūta no tā paša taustiņu telpas CDC.
- `UsageFlushMsg`: `Copy` aprēķinu šķēle, ko no darbinieku kodoliem nosūta uz Infra kodolu caur `hio::chan`.

## Funkciju slēdži

Funkcija `pg` iespējo pilnu SQL izpildes ķēdi, 2. līmeni, pilnteksta meklēšanu un šķirošanas iespējas, piesaistot atkarības, piemēram, `sql/*`, `anydb_fts` un `anydb_partition`; `mariadb`, `oracle` un `valkey` pašlaik reģistrē tikai attiecīgos `EngineModuleSpi` deskriptorus, nepiesaistot SQL kaudzi.

Ja nepieciešams tikai ne-PostgreSQL dzinējs, izmantojiet `--no-default-features --features valkey` (vai `mariadb`, `oracle`): tad iestrādātais slānis nodrošina tikai konfigurāciju, moduļu deskriptorus, darbības laika metrikas un norēķinu segmentus, savukārt SQL tipi, piemēram, `AnyDbInstance` un `EmbedSqlSession`, netiek iekļauti kompilācijā.

## Konfigurācija

`AnyDbConfig` aptver atslēgvietni, kodola izvēli, `work_mem`, TiKV 9 optimizāciju, gRPC saspiešanu, AutoID kešatmiņu, TLS, norēķinu iztukšošanu un aukstā līmeņa pildvielas. Ja `pd_endpoint_li` ir tukša, tiek izmantots procesā esošs deterministisks simulēts klasteris; ja tā nav tukša, tiek izveidots savienojums ar PD, atrisināta vai izveidota atslēgvietne, atklātas krātuves un izveidots reāls TiKV klients.

`tls_mode_explicit` reģistrē, vai režīms tika tieši norādīts operatora darbībā: tikai nosecinātais režīms tiek paaugstināts uz `allow`, kad sertifikāti ir pieejami, savukārt tieši norādītais `disabled` paliek nemainīgs. `auto_create_keyspace` nosaka, vai atslēgvietni izveidot, ja tā trūkst.

Galvenie ierobežojumi:

- `default_org_timeout` ir tikai izveides laika veidne komandai `CREATE ORG`; noklusējuma vērtība `0` nozīmē, ka ierobežojuma nav. Darbības laikā globāls stingrs laika limitējums nav noteikts.
- Sesijas laika limitu nosaka, ņemot nullei nēdošo minimālo vērtību starp organizācijas, datubāzes, lomas un sesijas līmeņiem; `SET ... = 0` vai pārsniegta vērtība nevar pārrakstīt nullei nēdošo augstāka līmeņa limitu.
- `autoid` noklusējuma vērtības: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` noklusējuma vērtība ir `None`.

## Izteikumu izpildes semantika

- `SimpleQuery` var saturēt vairākus paziņojumus: `execute_simple` tos izpilda secīgi pēc parsētāja nodrošinātajām robežām, atgriež katra paziņojuma izvadi un apstājas pie pirmās kļūdas. Kļūda skaidrā darījumā atceļ pašreizējo darījumu un pāriet uz stāvokli `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` uztur saglabāšanas punktu dziļumu pašreizējā darījumā; to izmantošana ārpus darījuma atgriež `25P01`. `BEGIN ISOLATION LEVEL ...` sāk darījumu ar norādīto izolācijas līmeni; rakstīšanas novirze serializējamajos darījumos tiek noraidīta fiksācijas laikā ar predikātu validāciju un atgriež `40001`.
- Gaidošs portāls materializē un kešotnē saglabā visas rindas pirmajā `Execute`; turpmākie `Execute` izsaukumi tikai sagriež datus pēc nobīdes un neatkārto DML. Laika limitus pārbauda pirms piesaistes.
- Datus modificējoši CTE vispirms izpilda `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializē atgrieztās rindas `VALUES` attiecībā un pēc tam izpilda galveno paziņojumu; modificējoši CTE bez `RETURNING` nav atbalstīti. Neskaidros darījumos viss paziņojums tiek fiksēts tajā pašā darījumā.
- SQL kursori tiek materializēti darījumā ar `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` atbalsta `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` un `BACKWARD`. `CLOSE` aizver vienu kursoru vai visus kursorus. Neuzturētie kursori tiek aizvērti fiksācijas vai atcelšanas laikā. `WITH HOLD` atgriež `0A000`.
- Paziņojuma laika zīmes, piemēram, `now()` un `current_timestamp`, paliek konsekventas visās rindās un izteiksmēs tajā pašā paziņojumā.
- DML bez `RETURNING` joprojām ģenerē `INSERT 0 N`, `UPDATE N` un `DELETE N` atbilstoši faktiskajam ietekmēto rindu skaitam.
- `ON CONFLICT DO UPDATE` pārraksta tikai `SET` kolonnas no konfliktējošās rindas. Gan `EXCLUDED`, gan mērķa tabulas kolonnas var piedalīties izteiksmēs. Kad ir iespējots `anydb.on_conflict_defer_autoid`, primārās atslēgas un unikālā indeksa konflikti tiek atpazīti pirms AutoID piešķiršanas. Rakstīšanas kļūda atceļ pēdējo AutoID piešķiršanu. Otrais trāpījums tajā pašā konflikta mērķī tajā pašā komandā atgriež `21000`. `DO UPDATE`, `DO SELECT` un `MERGE` katrs nes savu PostgreSQL sākotnējo kļūdas paziņojumu.

## 2. līmeņa iespējas

`SessionHandle` pirms plānotāja apstrādā paplašinājumu paziņojumu kopu:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` un bezparametru `SELECT func()` tiek kompilēti un izpildīti ar `anydb_plpgsql`. Pašreizējais hostis izpilda tikai vadības plūsmu, piešķirumus, `RAISE` un izteiksmes. Funkcijas ķermenī ievietots SQL atgriež `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` reģistrē `anydb_trigger` deskriptorus. Pirms un pēc `INSERT`/`UPDATE`/`DELETE` darbībām vaicājuma līmeņa `BEFORE`/`AFTER` trigeri tiek aktivizēti vienu reizi uz katru notikumu. Vienkāršā un paplašinātā vaicājuma protokoli izmanto vienu un to pašu trigeru ceļu. Rindu līmeņa un pārejas tabulu trigeriem joprojām ir nepieciešama izpildītāja rindu plūsma.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` izveido `anydb_partition` direktoriju. `partition_for(table, key)` atgriež atbilstošo fizisko nodalījumu.
- `to_tsvector(...) @@ to_tsquery(...)` tiek tieši izvērtēts ar `anydb_fts`. Parametri tiek sadalīti pēc augšlīmeņa komatiem. Komati vīsnēs netiek sadalīti. `LISTEN`/`UNLISTEN`/`NOTIFY` tiek pārsūtīti caur dzinēja sesijas klausīšanās tabulu. `take_notification_li()` izgūst un piegādā paziņojumus. `NOTIFY` tiek piegādāts tikai transakcijas apstiprināšanas laikā. Pendējošie elementi tiek atmetami atpakaļgaitas vai izteikuma kļūdas gadījumā. `rls_visible(table, cmd, ...)` nosaka rindu redzamību, izmantojot `RlsPolicy`/`RlsPlan`.

## Topoloģija un noslēgšana

`new()` izvēlas kodolu ar `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ja `pin_cpu_li` nav tukšs, tiek izmantots `Placement::PinList`. Ja CPU saistīšana tiek noraidīta ierobežotā konteinerā, izvēlētais kodols tiek saglabāts un reģistrēts viens skaidrs brīdinājums.

`run_topology()` izmanto `hio::run_each`, lai palaiktu patiesās `N + 1` saistītās šķiedras. Katra šķiedra iekšēji izsauc `pin_verify`. Infra kodols savāc `CoreState` no visiem darba kodoliem, nodod no `ChangeWatcher` sadalītos saņemšanas galapunktus atbilstošajiem darba kodoliem, noslēdz maksājumu šķēles un virza GC drošos punktus reālajā klasterī. Katrs darba kodols izveido savu dzinēju un izpilda darba ciklu, ko sniedz izsaukējs.

Infra kodols ekskluzīvi pieder organizētajai kataloga CDC datplūsmai, GC koordinācijai un norēķinu pabeigšanai. Darba kodoli nedala sarakstāmo biznesa stāvokli. `CdcPipeline` pārnes apstiprinātās izmaiņas uz kompaktiem `InvalidationKey` ierakstiem. `ChangeWatcher` komita secībā piegādā tās katra darba kodola kataloga, organizācijas, AutoID un sadaļas invalidizācijas apstrādātājiem. Kad darba kodola gredzena rinda ir pilna, atjauninājumi tiek apvienoti vienā pilnā invalidizācijā un piegādāti pēc atjaunošanas bez klusa datu zuduma. Iegultā vienpavediena salikums un `run_topology` izmanto tos pašus `ChangeWatcher` galapunktus.

Vienīgā slots ir procesa līmeņa atomārs karodziņš. Otrs eksemplārs tajā pašā procesā atgriež `Error::DuplicateInstance`. Karodziņš tiek atbrīvots pēc tā, kā pirmais eksemplārs tiek iznīcināts. `shutdown()` pārtrauc darba uzņemšanu un atbrīvo karodziņu. Nerodas nekādas atlikušas roktavas.
