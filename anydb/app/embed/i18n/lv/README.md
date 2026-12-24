# anydb

`anydb` ir anydb iegultā dzinēja crate: tā iekš procesa saliek "vienu Infra/CDC/GC kodolu + N SQL darba kodolus", tieši izsaukot direktoriju, izpildītāju un TiKV klientu, apejot PostgreSQL Wire kodēšanu/dekodēšanu.

Tā risina divu kategoriju problēmas:

- Lietotnei vai testam tajā pašā procesā ir jāpalaist reāls daudzūnitas SQL dzinējs, neuzņemot tīkla vai protokola izmaksas;
- `anydbd` demonam ir nepieciešama atkārtoti izmantojama izpildlaika bāze: kodolu atlase, piesaiste, kļūdu izplatīšana starp kodoliem, maksājumu apkopošana un korekta izslēgšana ir koncentrētas šeit.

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

`AnyDbInstance` katram pavedienam ir tikai viena instances vieta. Atkārtota izveide atgriezīs `Error::DuplicateInstance`; atkārtoti izveidot būs iespējams tikai pēc pirmās instances atbrīvošanas.

## Pamata tipi

- `AnyDbInstance`: tam ir Infra kodols un `worker_core_cnt` darba kodoli; tas ir atbildīgs par kodolu atlasi, secīgu CDC kļūdu izplatīšanu, maksājumiem un vadības rindām.
- `SessionHandle`: ar pašreizējo Reaktoru piesaistīts `!Send` iegultais SQL rokturis. Darbības tiek izpildītas secībā `anydb_parser -> anydb_plan -> anydb_exec`; virtuālās tabulas veido `anydb_sysview`, bet `EXPLAIN` renderē `anydb_gen`. Atbalstītas vairāku tabulu JOIN, `WHERE`, agregācijas, loga funkcijas, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, skaidras transakcijas un paplašinātā protokola parametri.
- `PgOrgAuth`: autentifikācijas analīze un savienojuma piekļuves kontrole, pamatojoties uz `OrgPlane`; maršrutēšana notiek pēc TLS SNI, `org` parametra, `user@org` un noklusējuma klienta secības, un ar `SYS_CONN_LEASE` tiek stingri piemēroti savienojumu ierobežojumi klienta/datu bāzes/rola līmenī.
- `EmbedSqlSession`: īsteno `SqlSessionSpi`, ļaujot `pg/server` tieši izmantot PG Wire savienojuma draiveri.
- `EmbedReplBackend`: īsteno `pg/repl` moduļa `ReplBackend`; slota un momentuzņēmuma ūdens līmeni īsteno optimistiska Percolator transakcija, izmantojot atomāru salīdzināšanas un iestatīšanas darbību (CAS), bet pārmaiņu straume nāk no viena un tā paša atslēgu telpas CDC.
- `UsageFlushMsg`: darba kodola caur `hio::chan` uz Infra kodolu sūtīta `Copy` maksājumu šķēle.

## Funkciju ieslēgšana

`pg` funkcija iespējo pilnu SQL izpildes ķēdi, Tier-2, pilnteksta meklēšanu un sadaļojuma funkcijas, kā arī ievieš tādas atkarības kā `sql/*`, `anydb_fts` un `anydb_partition`; savukārt `mariadb`, `oracle` un `valkey` pašlaik reģistrē tikai attiecīgos `EngineModuleSpi` deskriptorus un neievieš SQL slāni.

Ja nepieciešams tikai ne PostgreSQL dzinējs, izmantojiet `--no-default-features --features valkey` (vai `mariadb`, `oracle`): šādā gadījumā iegultais slānis atklāj tikai konfigurāciju, moduļu deskriptorus, izpildlaika rādītājus un maksājumu šķēles, bet SQL tipi, piemēram, `AnyDbInstance` un `EmbedSqlSession`, netiek kompilēti.

## Konfigurācija

`AnyDbConfig` aptver atslēgu telpu, kodolu atlasi, darba atmiņu, TiKV 9 optimizāciju, gRPC saspiešanu, AutoID kešatmiņu, TLS, maksājumu izrakstīšanu un aukstās glabāšanas vietošanas vietas. Ja `pd_endpoint_li` ir tukšs, tiek izmantota procesā iekšēja deterministiska klastera simulācija; ja tas nav tukšs, tiek izveidots savienojums ar PD, analizēta vai izveidota atslēgu telpa, atrasti glabāšanas mezgli un izveidots reāls TiKV klients.

`tls_mode_explicit` tiek izmantots, lai reģistrētu, vai šo režīmu ir skaidri norādījis operators: ja sertifikāti ir pieejami, tikai secinātais režīms tiek paaugstināts līdz `allow`, savukārt skaidri norādītais `disabled` paliek nemainīgs. `auto_create_keyspace` kontrolē, vai atslēgu telpa tiek automātiski izveidota, ja tā nav.

Atslēgu ierobežojumi:

- `default_org_timeout` tiek izmantots tikai kā veidne, izveidojot `CREATE ORG`; noklusējuma `0` nozīmē, ka ierobežojuma nav. Izpildlaikā globāla stingra maksimālā termiņa robeža nepastāv.
- Sesijas termiņu nosaka mazākā nullei nevienāda vērtība starp klienta, datu bāzes, rola un sesijas līmeņiem; `SET ... = 0` vai pārmērīga vērtība nevar pārspraut augstāka līmeņa nullei nevienādu ierobežojumu.
- `autoid` noklusējuma vērtības: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` noklusējuma vērtība ir `None`.

## Izteikumu izpildes semantika

- `SimpleQuery` var saturēt vairākas darbības: `execute_simple` tās izpilda pa vienam atbilstoši analizatora norādītajām robežām, atgriežot katra vaicājuma izvadi, un apstājas pie pirmās kļūdas. Kļūda skaidrā transakcijā atceļ pašreizējo transakciju un pāriet uz stāvokli `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` pašreizējās transakcijas ietvaros uztur glabāšanas punkta dziļumu; izmantojot tos ārpus transakcijas, tiek atgriezts `25P01`. `BEGIN ISOLATION LEVEL ...` sāk transakciju ar pieprasīto izolācijas līmeni; serializējamās transakcijas rakstīšanas novirzes tiek atteiktas nodošanas laikā, izmantojot predikātu validāciju, un tiek atgriezts `40001`.
- Apstrādei gaidošais portāls pirmās `Execute` reizes laikā materializē un kešatmiņā saglabā visas rindas; turpmāki `Execute` izsaukumi tikai nogriež rezultātu pēc nobīdes, neatkārtojot DML. Termiņa pārsniegšana tiek pārbaudīta pirms piesaistes.
- Datu modifikācijas CTE vispirms izpilda `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializējot atgrieztās rindas kā `VALUES` relāciju, un pēc tam izpilda galveno darbību; modifikācijas CTE bez `RETURNING` netiek atbalstīti. Implicītā transakcijā viss vaicājums tiek nodots vienā transakcijā.
- SQL kursori tiek materializēti darījumā, izmantojot `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` atbalsta `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` un `BACKWARD`. `CLOSE` aizver vienu kursoru vai visus kursorus. Kursori bez `WITH HOLD` tiek aizvērti, fiksējot vai atceļot darījumu. `WITH HOLD` atgriež `0A000`.
- Instrukcijas laika zīmogi (piem., `now()` un `current_timestamp`) paliek konsekventi starp visām rindām un izteiksmēm vienā un tajā pašā instrukcijā.
- DML bez `RETURNING` joprojām ģenerē `INSERT 0 N`, `UPDATE N` un `DELETE N` atbilstoši faktiski ietekmēto rindu skaitam.
- `ON CONFLICT DO UPDATE` ar konfliktējošās rindas vērtībām pārklāj tikai `SET` apakšdaļas kolonnas. Gan `EXCLUDED`, gan mērķa tabulas kolonnas var piedalīties izteiksmju aprēķinā. Ja ir iespējots `anydb.on_conflict_defer_autoid`, vispirms tiek konstatēti primārās atslēgas un unikālo indeksu konflikti, un tikai pēc tam tiek piešķirts AutoID. Rakstīšanas kļūda atceļ pēdējo AutoID piešķiršanu. Otrreizējā trāpīšana uz to pašu konfliktējošo mērķi vienā un tajā pašā komandā atgriež `21000`. `DO UPDATE`, `DO SELECT` un `MERGE` katrs nes līdzi PostgreSQL dzimto kļūdas paziņojumu.

## Otrā līmeņa iespējas

`SessionHandle` pirms plānotāja apstrādā paplašināto instrukciju kopu:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` un `SELECT func()` bez parametriem tiek kompilēti un izpildīti ar `anydb_plpgsql`. Pašreizējais saimnieks izpilda tikai vadības plūsmu, piešķiršanu, `RAISE` un izteiksmes. Funkcijas ķermenī ievietota SQL atgriež `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` reģistrē aprakstītājus `anydb_trigger`. Pirms `INSERT`/`UPDATE`/`DELETE` un pēc tiem instrukcijas līmeņa `BEFORE`/`AFTER` trigeri tiek aktivizēti reizi par katru notikumu. Vienkāršā vaicājuma protokols un paplašinātā vaicājuma protokols izmanto vienu un to pašu trigeru ceļu. Rindu līmeņa trigeriem un pārejas tabulu trigeriem joprojām nepieciešams izpildītāja rindu cauruļvada atbalsts.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` izveido `anydb_partition` katalogu. `partition_for(table, key)` atgriež atbilstošo fizisko nodalījumu.
- `to_tsvector(...) @@ to_tsquery(...)` tiek novērtēts tieši ar `anydb_fts`. Parametri tiek sadalīti pēc augšlīmeņa komatiem; komati virkņu iekšpusē netiek izmantoti dalīšanai. `LISTEN`/`UNLISTEN`/`NOTIFY` tiek izplatīti, izmantojot dzinēja sesijas klausīšanās tabulu. `take_notification_li()` iegūst un piegādā paziņojumus. `NOTIFY` tiek piegādāts tikai tad, kad darījums ir fiksēts. Atcelšanas vai instrukcijas kļūdas gadījumā gaidītie elementi tiek izmesti. `rls_visible(table, cmd, ...)` izmanto `RlsPolicy`/`RlsPlan`, lai noteiktu rindu redzamību.

## Topoloģija un izslēgšana

`new()` izvēlas kodolu, izmantojot `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ja `pin_cpu_li` nav tukšs, tiek izmantots `Placement::PinList`. Ja ierobežotā konteinerā CPU piesaiste tiek noraidīta, izvēlētais kodols tiek saglabāts un tiek pierakstīts skaidrs brīdinājuma žurnāla ieraksts.

`run_topology()` ar `hio::run_each` palīdzību uzsāk faktiskos `N + 1` saistītos pavedienus. Katra pavediena iekšienē tiek izsaukts `pin_verify`. Infra kodols no visiem darba kodoliem apkopo `CoreState`, nodo `ChangeWatcher` atdalītos saņemšanas galapunktus attiecīgajiem darba kodoliem, pabeidž maksu segmentāciju un reālajā klasterī virza GC drošības punktus. Katrs darba kodols izveido savu dzinēju un izpilda izsaukēja nodrošināto darba ciklu.

Infra kodols ekskluzīvi pārvalda secīgo kataloga CDC cauruļvadus, GC koordināciju un maksājumu norēķinus. Starp darba kodoliem netiek dalīts rakstāms biznesa stāvoklis. `CdcPipeline` pārvērš fiksētās izmaiņas kompaktos `InvalidationKey` ierakstos. `ChangeWatcher` pēc fiksēšanas secības izplata ierakstus darba kodolu kataloga, organizācijas, AutoID un nodalījumu novecošanas apstrādātājiem. Ja kāda darba kodola apļveida rinda ir pilna, atjauninājumi tiek apvienoti vienā pilnā novecošanas paziņojumā un tiek piegādāti pēc atjaunošanas — tie netiek klusām zaudēti. Iegultais vienpavediena asmens kods un `run_topology` izmanto vienus un tos pašus `ChangeWatcher` galapunktus.

Viena eksemplāra ligzda ir procesa līmeņa atomārs karogs. Ja tajā pašā procesā tiek izveidots otrais eksemplārs, tiek atgriezts `Error::DuplicateInstance`. Pēc pirmā eksemplāra atbrīvošanas šis karogs tiek noņemts. `shutdown()` pārtrauc uzdevumu saņemšanu un atbrīvo šo karogu, neatstājot nekādus atlikušus apakšliktenis.
