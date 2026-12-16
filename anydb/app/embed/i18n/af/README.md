# anydb

`anydb` is die ingebedde enjin-kraat vir anydb: dit stel "een Infra/CDC/GC-kern + N SQL-werknemerkerns" binne die proses saam, roep die katalogus, uitvoerder en TiKV-kliënt direk aan en vermy PostgreSQL Wire-kodering/ontkodering.

Dit hanteer twee kategorieë probleme:

- Toepassings of toetse moet 'n werklike multi-organisasie-SQL-enjin in dieselfde proses kan uitvoer sonder netwerk- of protokoloorhead;
- Die `anydbd`-demon benodig 'n herbruikbare loopwyse-substraat: kernkeuse, binding, kernoorheersende ongeldigheidsuitbreiding, faktureringstotaal en ordelike afsluiting word al hier gesentraliseer.

## Vinnige Begin

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // voeg 1 Infra-kern by, altesaam 3 kerne
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` het een instansiespleet per draad. Dubbele skepping lewer `Error::DuplicateInstance` terug; die instansie kan weer geskep word nadat die eerste een weggegooi is.

## Kerntipes

- `AnyDbInstance`: besit die Infra-kern en `worker_core_cnt` werknemerkerns; verantwoordelik vir kernkeuse, geordende CDC-ongeldigheidsuitbreiding, fakturering en beheerwagterye.
- `SessionHandle`: 'n `!Send`-ingebedde SQL-handvat wat aan die huidige reaktor gekoppel is. Stellings word uitgevoer via `anydb_parser -> anydb_plan -> anydb_exec`; virtuele tabelle word deur `anydb_sysview` gesintetiseer en `EXPLAIN` word deur `anydb_gen` weergegee. Ondersteun multi-tabel-JOIN, `WHERE`, aggregering, vensterfunksies, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisiete transaksies en uitgebreide protokolparameters.
- `PgOrgAuth`: aanmeldingsoplossing en verbindings-toelating gebaseer op `OrgPlane`, met roetekeuse in die volgorde van TLS SNI, `org`-parameter, `user@org` en die verstekorganisasie, en die handhawing van verbindingsbeperkings op organisasie-/databasis-/rolvlakke via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementeer `SqlSessionSpi`, wat `pg/server` in staat stel om dit direk oor PG Wire-verbindings aan te stuur.
- `EmbedReplBackend`: implementeer `ReplBackend` uit `pg/repl`; sleutels en snitwatermerke gebruik optimistiese Percolator-transaksies vir atomiese vergelyk-en-plaas, met die veranderingsstroom wat uit die CDC van dieselfde sleutelruimte verkry word.
- `UsageFlushMsg`: 'n `Copy`-faktureringsskyfie wat van werknemerkerns na die Infra-kern gestuur word via `hio::chan`.

## Funksiepoorte

Die `pg`-funksie aktiveer die volledige SQL-uitvoerketting, Tier-2, voltekstsoektog en partisioneringsmoontlikhede, en trek afhangighede soos `sql/*`, `anydb_fts` en `anydb_partition` in; `mariadb`, `oracle` en `valkey` registreer tans slegs hul onderskeie `EngineModuleSpi`-beskrywings sonder om die SQL-stapel in te trek.

Wanneer slegs 'n nie-PostgreSQL-motor benodig word, gebruik `--no-default-features --features valkey` (of `mariadb`, `oracle`): die ingeboude laag maak dan slegs konfigurasie, modulebeskrywings, tydstroommetriek en faktureringssnydae beskikbaar, terwyl SQL-tipes soos `AnyDbInstance` en `EmbedSqlSession` van kompilasie uitgesluit word.

## Konfigurasie

`AnyDbConfig` dek sleutelruimte, kernkeuse, work_mem, TiKV 9-afstemming, gRPC-kompressie, AutoID-kas, TLS, fakturering-afvoer en koue-laag-placeholder. Wanneer `pd_endpoint_li` leeg is, word 'n binne-proses deterministiese mock-kluier gebruik; wanneer nie-leeg, sluit dit by PD aan, los die sleutelruimte op of skep dit, ontdek die stores en vestig 'n werklike TiKV-kliënt.

`tls_mode_explicit` registreer of die modus uitdruklik deur die bediener gespesifiseer is: slegs 'n afgelei modus word na `allow` bevorder wanneer sertifikate beskikbaar is, terwyl 'n uitdruklike `disabled` ongewysig bly. `auto_create_keyspace` beheer of die sleutelruimte geskep word wanneer dit vermis.

Belangrike beperkings:

- `default_org_timeout` is slegs 'n skeptyd-sjabloon vir `CREATE ORG`; die verstek `0` beteken geen beperking nie. Daar is geen globale harde tydstroommaksimum by uitvoering nie.
- Sessietydperk word bepaal deur die nie-nul minimum oor die org-, databasis-, rol- en sessievlakke te neem; `SET ... = 0` of 'n oormaatwaarde kan 'n nie-nul bovlakbeperking nie oorskryf nie.
- `autoid` verstekwaardes: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` verstek na `None`.

## Stelling-uitvoeringsemantika

- K `SimpleQuery` kan verskeie stellings bevat: `execute_simple` voer hulle een vir een by die grense wat die ontleder verskaf uit, retour die output van elke stelling, en stop by die eerste mislukking. 'n Mislukking binne 'n eksplisiete transaksie ongedaan die huidige transaksie en tree in die `Failed`-toestand. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` handhaaf die savepoint-diepte binne die huidige transaksie; gebruik daarvan buite 'n transaksie retour `25P01`. `BEGIN ISOLATION LEVEL ...` begin 'n transaksie op die versoekte isolasievlak; skryf-skeef in serialiseerbare transaksies word by die vastleggingsmoment deur predikaat-validasie verwerp en retour `40001`.
- 'n Wagpende Portal materialiseer en kas alle rye by die eerste `Execute`; opeenvolgende `Execute`-oprope sny slegs af volgens verskuiwing en speel nie DML terug nie. Tyduite word voor koppel gesinspeel.
- Data-wysende CTEs voer eers `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` uit, materialiseer die teruggehoe rye in 'n `VALUES`-relasie, en voer dan die hoofstelling uit; wysende CTEs sonder `RETURNING` word nie ondersteun nie. Onder implisiete transaksies word die volledige stelling binne dieselfde transaksie vasgeleë.
- SQL-kursors word binne 'n transaksie via `DECLARE ... CURSOR FOR` materialiseer. `FETCH`/`MOVE` ondersteun `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` en `BACKWARD`. `CLOSE` sluit 'n enkele cursor of alle kursors. Nie-gehoude kursors word by vastlegging of terugrol gesluit. `WITH HOLD` retour `0A000`.
- Stellingstydstempels soos `now()` en `current_timestamp` bly konstant oor alle rye en uitdrukkings binne dieselfde stelling.
- DML sonder `RETURNING` genereer steeds `INSERT 0 N`, `UPDATE N` en `DELETE N` op grond van die werklike aantal aangedane rye.
- `ON CONFLICT DO UPDATE` oorskryf slegs die `SET`-kolomme van die in botsing-ry. Beide `EXCLUDED` en doeltabelkolomme kan in uitdrukkings deelneem. Wanneer `anydb.on_conflict_defer_autoid` ingeskakel is, word sleutel- en unikse-indeks-botsings eers opgespoor voordat AutoID toegewys word. 'n Skryfmislukking ongedaan die laaste AutoID-toewysing. 'n Tweede tref op dieselfde botsingsdoel binne dieselfde opdrag retour `21000`. `DO UPDATE`, `DO SELECT` en `MERGE` dra elk sy eie PostgreSQL-inheemse foutboodskap.

## Teg-2-funksies

`SessionHandle` verwerk 'n versameling uitbreidingsstellings voor die beplanner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` en parameterlose `SELECT func()` word deur `anydb_plpgsql` gekompileer en uitgevoer. Die huidige gasheer voer slegs beheervloei, toewysings, `RAISE` en uitdrukkings uit. SQL wat in 'n funksielichaam ingebed is, gee `0A000` terug.
- `CREATE TRIGGER`/`DROP TRIGGER` registreer beskrywers vir `anydb_trigger`. Voor en ná `INSERT`/`UPDATE`/`DELETE` word aanwyser-vlak `BEFORE`/`AFTER`-aanwysers een keer per gebeurtenis geaktiveer. Eenvoudige en uitgebreide navraagprotokolle deel dieselfde aanwyserpad. Ry-vlak- en oorgangstabelaanwysers vereis steeds die uitvoerder se ry-pyplyn.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` skep 'n `anydb_partition`-gids. `partition_for(table, key)` gee die ooreenstemmende fisiese partisie terug.
- `to_tsvector(...) @@ to_tsquery(...)` word direk deur `anydb_fts` geëvalueer. Parameters word op komma's op die boonste vlak verdeel. Komma's binne stringe word nie verdeel nie. `LISTEN`/`UNLISTEN`/`NOTIFY` word deur die enjin se sessie-luistertabel afgestuur. `take_notification_li()` haal kennisgewings op en lewer dit. `NOTIFY` word slegs by transaksie-kommittering afgelewer. Aanhangige items word by terugdraai of mislukking van 'n aanwyser weggegooi. `rls_visible(table, cmd, ...)` bepaal ry-sigbaarheid met behulp van `RlsPolicy`/`RlsPlan`.

## Topologie en afsluiting

`new()` kies 'n kern deur `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` te gebruik. Wanneer `pin_cpu_li` nie leeg is nie, word `Placement::PinList` gebruik. As CPU-koppeling in 'n beperkte houer verwerp word, word die gekose kern behou en word een uitdruklike waarskuwing aangeteken.

`run_topology()` gebruik `hio::run_each` om die werklike `N + 1` gekoppelde draade te begin. Elke draad roep binne-af `pin_verify` aan. Die Infra-kern versamel `CoreState` van alle werkerskerns, oorhandig die ontvangsendpunte wat van `ChangeWatcher` afgesplits is aan die ooreenstemmende werkerskerns, finaliseer faktureringsskyfies en vorder GC-veiligpunte op die werklike kluster. Elke werkerskern bou sy eie enjin en voer die werkslus uit wat deur die oproeper verskaf word.

Die Infra-kern besit uitsluitlik die bestelde katalogus-CDC-pyplyn, GC-koördinering en faktureringafsluiting. Werkkerne deel nie skryfbare sake-toestand nie. `CdcPipeline` projekteer bevestigde veranderings in kompakte `InvalidationKey`-inskrywings. `ChangeWatcher` lewer hulle in bevestigingsvolgorde aan elke werkker se katalogus-, org-, AutoID- en partisie-ongeldigheidsafhandelaars. Wanneer ’n werkker se ringry vol is, word opdaterings saamgevoeg tot ’n enkele volledige ongeldigverklaring en ná herstel afgelewer, sonder stille verlies. Die ingeboude enkel-draad-assemblage en `run_topology` deel dieselfde `ChangeWatcher`-eindpunte.

Die enkelvoudige gleuf is ’n prosesvlak-atoriese vlagslag. ’n Tweede instansie in dieselfde proses gee `Error::DuplicateInstance` terug. Die vlagslag word vrygestel nadat die eerste instansie weggegooi is. `shutdown()` hou op met die aanvaarding van werk en stel die vlagslag vry. Geen oorblywende handvatsels word gegenereer nie.
