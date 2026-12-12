# anydb

`anydb` ir anydb iegultā dzinēja crate: procesā iekšā apvieno «vienu Infra/CDC/GC kodolu + N SQL darba kodolus», tieši izsaukot katalogu, izpildītāju un TiKV klientu, izlaižot PostgreSQL Wire kodēšanu un dekodēšanu.

Tas atrisina divu veidu problēmas:

- Lietotnei vai testiem tajā pašā procesā jādarbina reāls daudzu klientu SQL dzinējs, neiekļaujot tīkla un protokola papildu slodzi;
- Dežurprocesam `anydbd` ir nepieciešama atkārtoti izmantojama izpildlaika bāze: kodola izvēle, piesaiste, kļūdu paziņojumi starp kodoliem, uzskaites datu apkopošana un korekta izslēgšana ir centralizēta šeit.

## Ātrs sākums

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // pievieno vēl 1 Infra kodolu, kopā 3 kodoli
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` pašreizējam pavedienam ir tikai viena instances vieta. Atkārtota radīšana atgriež `Error::DuplicateInstance`; pēc pirmās instances destrukciju to var radīt no jauna.

## Galvenie tipi

- `AnyDbInstance`: tam ir Infra kodols un `worker_core_cnt` darba kodoli; atbild par kodola izvēli, secīgu CDC kļūdu paziņojumu izplatīšanu, uzskaiti un vadības rindu.
- `SessionHandle`: `!Send` iegultais SQL rokturis, piesaistīts pašreizējam reactoram. Vaicājumi tiek izpildīti secībā `anydb_parser -> anydb_plan -> anydb_exec`, virtuālās tabulas veido `anydb_sysview`, bet `EXPLAIN` renderē `anydb_gen`; atbalstītas vairāku tabulu JOIN, `WHERE`, agregācijas, loga funkcijas, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicītas transakcijas un paplašinātā protokola parametri.
- `PgTenantAuth`: autentifikācijas analīze un savienojuma pieņemšana, pamatojoties uz `TenantPlane`; maršrutēšana notiek secībā pēc TLS SNI, `tenant` parametra, `user@tenant` un noklusējuma klienta, bet ar `SYS_CONN_LEASE` tiek piemēroti savienojumu skaita ierobežojumi trīs līmeņos — klientam, datubāzei un lomai.
- `EmbedSqlSession`: īsteno `SqlSessionSpi`, ļaujot `pg/server` tieši vadīt PG Wire savienojumu.
- `EmbedReplBackend`: īsteno `pg/repl` `ReplBackend`; slota un momentuzņēmuma līmenis tiek atomāri salīdzināts un ierakstīts, izmantojot optimistiskas Percolator transakcijas, bet izmaiņu straume nāk no tā paša keyspace CDC.
- `UsageFlushMsg`: `Copy` uzskaites šķēlums, ko caur `hio::chan` nosūta no darba kodola uz Infra kodolu.

## Iespēju slēdži

`pg` iespēja aktivizē pilnu SQL izpildes ķēdi, Tier-2, pilnteksta meklēšanu un nodalījumu iespējas, kā arī pievieno atkarības `sql/*`, `anydb_fts`, `anydb_partition` u. c.; `mariadb`, `oracle` un `valkey` pašlaik reģistrē tikai attiecīgos `EngineModuleSpi` deskriptorus, neiekļaujot SQL kaudzi.

Ja nepieciešams tikai ne-PostgreSQL dzinējs, var izmantot `--no-default-features --features valkey` (vai `mariadb`, `oracle`): iegultais slānis atklāj tikai konfigurāciju, moduļu deskriptorus, izpildlaika rādītājus un uzskaites šķēlumus, bet SQL tipi, piemēram, `AnyDbInstance` un `EmbedSqlSession`, netiek kompilēti.

## Konfigurācija

`AnyDbConfig` nosaka keyspace, kodola izvēli, work_mem, TiKV 9 optimizāciju, gRPC saspiešanu, AutoID kešatmiņu, TLS, uzskaites datu izrakstīšanu un aukstā slāņa pildvielu. Ja `pd_endpoint_li` ir tukšs, tiek izmantots procesā iekšējs deterministisks mock klasteris; ja nav tukšs, tiek izveidots savienojums ar PD, izveidots vai izveidots keyspace, atrasti store un izveidots reāls TiKV klients.

`tls_mode_explicit` reģistrē, vai režīmu ir eksplicīti norādījis operators: tikai secinātais režīms, ja sertifikāti ir pilnīgi, tiek paaugstināts līdz `allow`, bet eksplicīti norādītais `disabled` paliek nemainīgs. `auto_create_keyspace` nosaka, vai keyspace jāizveido, ja tas nav atrasts.

Galvenie ierobežojumi:

- `default_tenant_timeout` ir tikai `CREATE TENANT` izveides posma veidne; noklusējuma `0` nozīmē neierobežotu laiku, un izpildlaikā nav nekāda globāla stingra laika ierobežojuma.
- Sesijas laika ierobežojums tiek noteikts kā mazākā no četriem līmeņiem — klientam, datubāzei, lomai un sesijai —, kas nav nulle; `SET ... = 0` vai ļoti liela vērtība nevar pārsniegt augstākā līmeņa nullei neesošo ierobežojumu.
- `autoid` noklusējuma vērtības ir `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` un `max_step_i32 = 4096`.
- `cold_store` noklusējuma vērtība ir `None`.

## Vaicājumu izpildes semantika

- Viena `SimpleQuery` var ietvert vairākus vaicājumus: `execute_simple` tos izpilda pa vienam atbilstoši parsera noteiktajām robežām, atgriežot katra vaicājuma rezultātu un apstājoties pie pirmās kļūdas. Kļūda eksplicītā transakcijā atceļ pašreizējo transakciju un pāriet uz stāvokli `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` uztur saglabāto punktu dziļumu pašreizējā transakcijā; izmantojot ārpus transakcijas, tiek atgriezts `25P01`; `BEGIN ISOLATION LEVEL ...` sāk transakciju ar pieprasīto izolācijas līmeni; serializējamās transakcijas rakstīšanas nobīde tiek atspiesta nodošanas laikā ar predikāta validāciju un atgriež `40001`.
- Apturēts Portal pilnībā materializē visas rindas un tās kešatmiņā pirmās `Execute` reizes laikā; turpmākie `Execute` izpildījumi izmanto tikai šķēlumu pēc nobīdes un neatkārto DML. Laika ierobežojums tiek pārbaudīts pirms piesaistes.
- Datu mainošie CTE vispirms izpilda `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializējot atgrieztās rindas kā `VALUES` relāciju, un pēc tam izpilda galveno vaicājumu; CTE bez `RETURNING` netiek atbalstīti. Neskaidrā transakcijā viss vaicājums tiek nodots vienā transakcijā.
- SQL kursorus materializē transakcijas ietvaros ar `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` atbalsta `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` un `BACKWARD`; `CLOSE` aizver vienu vai visus kursorus; commit vai rollback laikā tiek aizvērti nav-turētie kursori; `WITH HOLD` atgriež `0A000`.
- `now()`, `current_timestamp` un līdzīgas instrukcijas laika vērtības ir konsekventas visās tās pašas instrukcijas rindās un izteikumos.
- DML bez `RETURNING` joprojām ģenerē `INSERT 0 N`, `UPDATE N`, `DELETE N` atbilstoši faktiski ietekmēto rindu skaitam.
- `ON CONFLICT DO UPDATE` no konfliktējošās rindas pārraksta tikai `SET` kolonnas; `EXCLUDED` un mērķa tabulas kolonnas var vienlaikus piedalīties izteikumos; ieslēdzot `anydb.on_conflict_defer_autoid`, vispirms tiek pārbaudīti primārās atslēgas un unikālo indeksu konflikti, pēc tam tiek piešķirts AutoID; ja ierakstīšana neizdodas, pēdējais AutoID piešķīrums tiek atcelts. Ja tajā pašā komandā otrais mēģinājums skar to pašu konfliktējošo mērķi, tiek atgriezts `21000`; `DO UPDATE`, `DO SELECT` un `MERGE` katra nes savu oriģinālo PostgreSQL brīdinājumu.

## Tier-2 iespējas

`SessionHandle` pirms plānotāja apstrādā paplašinājuma instrukciju kopu:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` un `SELECT func()` bez parametriem tiek kompilēti un izpildīti ar `anydb_plpgsql`. Pašreizējais saimnieks izpilda tikai vadības plūsmu, piešķiršanu, `RAISE` un izteikumus; iekšā ievietota SQL funkcijas ķermenī atgriež `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` reģistrē `anydb_trigger` deskriptoru; pirms un pēc `INSERT`/`UPDATE`/`DELETE` notikuma reizi tiek aktivizēti instrukcijas līmeņa `BEFORE`/`AFTER` trigeri; vienkāršās un paplašinātās vaicājumu protokoli izmanto vienu un to pašu trigeru ceļu, bet rindu līmeņa un transition table trigeriem joprojām nepieciešama izpildītāja rindu caurplūde.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` izveido `anydb_partition` direktoriju; `partition_for(table, key)` atgriež atbilstošo fizisko nodalījumu.
- `to_tsvector(...) @@ to_tsquery(...)` tiek novērtēts tieši ar `anydb_fts`; parametri tiek sadalīti pēc augstākā līmeņa komatiem, bet komati virkņu iekšienē netiek atdalīti; `LISTEN`/`UNLISTEN`/`NOTIFY` tiek izplatīti, izmantojot dzinēja sesiju klausīšanās tabulu; `take_notification_li()` tos izņem un piegādā. `NOTIFY` tiek piegādāts tikai transakcijas commit laikā; rollback vai instrukcijas neveiksmes gadījumā pagaidu ieraksti tiek izdzēsti. `rls_visible(table, cmd, ...)` nosaka rindu redzamību, izmantojot `RlsPolicy`/`RlsPlan`.

## Topoloģija un izslēgšana

`new()` izvēlas kodolu, izmantojot `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; ja `pin_cpu_li` nav tukšs, tiek izmantots `Placement::PinList`. Ja ierobežotā konteinerī nav atļauts piesaistīt CPU, izvēlētais kodols tiek saglabāts un tiek reģistrēts viens skaidrs brīdinājums.

`run_topology()` ar `hio::run_each` palīdzību sāk reālus `N + 1` piesaistītus pavedienus: katrs viednis iekšā izsauk `pin_verify`; Infra kodols apkopo visu darba kodolu `CoreState`, nodo `ChangeWatcher` sadalītos saņemšanas galapunktus attiecīgajiem darba kodoliem, nostiprina maksājumu šķēles un reālajā klasterī virza GC drošības punktus. Katrs darba kodols izveido dzinēju un izpilda izsaukēja nodrošināto darba ciklu.

Infra kodols ekskluzīvi pārvalda sakārtoto kataloga CDC caurplūdi, GC koordināciju un maksājumu nostiprināšanu; darba kodoli nesadaļa sarakstāmo lietu stāvokli. `CdcPipeline` pārvērš jau commitētās izmaiņas kompaktos `InvalidationKey`; `ChangeWatcher` pēc commit secības piegādā tos katra darba kodola kataloga, klienta, AutoID un nodalījumu invalidizācijas apstrādātājiem. Ja darba kodola apļveida rinda ir pilna, invalidizācijas tiek apvienotas vienā pilnā invalidizācijā un pēc atjaunošanas piegādātas; paketes netiek klusām zaudētas. Iegultais viena pavediena komplekts un `run_topology` izmanto tos pašus `ChangeWatcher` galapunktus.

Viena eksemplāra ligzda ir procesa līmeņa atomārs marķieris: otrais eksemplārs tajā pašā procesā atgriež `Error::DuplicateInstance`, bet pēc pirmā eksemplāra dekonstrukcijas marķieris tiek atbrīvots. `shutdown()` pārtrauc darba uzņemšanu un atbrīvo šo marķieri; atlikušas rokturu instances nerodas.
