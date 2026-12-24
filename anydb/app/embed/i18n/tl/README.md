# anydb

Ang `anydb` ay embedded engine crate ng anydb: sa loob ng proseso, pinag-aarasan nito ang "isang Infra/CDC/GC core + N na SQL work core", direktang tinatawag ang directory, executor, at TiKV client, at nilalampasan ang encoding/decoding ng PostgreSQL Wire.

Nilulutas nito ang dalawang kategorya ng problema:

- Kailangang magpatakbo ang application o test ng isang tunay na multi-tenant SQL engine sa iisang proseso nang walang kailangang mangahas ng network o protocol overhead;
- Kailangan ng `anydbd` daemon ng isang reusable na runtime base: dito nakasentro ang core selection, binding, cross-core invalidation broadcast, billing aggregation, at graceful shutdown.

## Mabilis na Pagsisimula

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Magdagdag ng 1 Infra core, para sa kabuuang 3 core
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

May isang instance slot lamang ang bawat thread para sa `AnyDbInstance`. Ang paulit-ulit na paglikha ay magbabalik ng `Error::DuplicateInstance`; maaaring muling likhain lamang ito matapos pakawalan ang unang instance.

## Mga Uri ng Core

- `AnyDbInstance`: mayroon itong isang Infra core at `worker_core_cnt` na work core; responsable ito sa core selection, maayos na CDC invalidation broadcast, billing, at control queue.
- `SessionHandle`: isang `!Send` na embedded SQL handle na naka-bind sa kasalukuyang Reactor. Ang mga statement ay ipinapatupad sa pamamagitan ng `anydb_parser -> anydb_plan -> anydb_exec`; ang mga virtual table ay binubuo ng `anydb_sysview`, at ang `EXPLAIN` ay nire-render ng `anydb_gen`. Sinusuportahan nito ang multi-table JOIN, `WHERE`, aggregation, window function, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicit transaction, at extension protocol parameter.
- `PgOrgAuth`: batay sa `OrgPlane` na login parsing at connection admission. Nagro-route ito ayon sa pagkakasunod-sunod na TLS SNI, `org` parameter, `user@org`, at default tenant, at ipinapatupad nang mahigpit ang mga connection limit sa antas ng tenant/database/role sa pamamagitan ng `SYS_CONN_LEASE`.
- `EmbedSqlSession`: nagpapatupad ng `SqlSessionSpi` upang direktang makakonekta ang `pg/server` sa driver sa pamamagitan ng PG Wire.
- `EmbedReplBackend`: nagpapatupad ng `ReplBackend` sa `pg/repl`; ang mga slot at snapshot watermark ay gumagamit ng optimistic Percolator transaction para sa atomic na compare-and-set (CAS), at ang change stream ay nagmumula sa CDC ng iisang key space.
- `UsageFlushMsg`: isang `Copy` na billing slice na ipinapadala mula sa work core patungo sa Infra core sa pamamagitan ng `hio::chan`.

## Mga Feature Switch

Ang `pg` feature ay nag-e-enable ng kumpletong SQL execution chain, Tier-2, full-text search, at partitioning, at nagdadala ng mga dependency tulad ng `sql/*`, `anydb_fts`, at `anydb_partition`; samantalang ang `mariadb`, `oracle`, at `valkey` ay kasalukuyang nagre-register lamang ng kani-kanilang `EngineModuleSpi` descriptor at hindi nagdadala ng SQL stack.

Kapag kailangan lamang ng non-PostgreSQL engine, gamitin ang `--no-default-features --features valkey` (o `mariadb`, `oracle`): sa kasong ito, inilalantad lamang ng embedded layer ang configuration, module descriptor, runtime metrics, at billing slice, habang hindi isinasama sa build ang mga SQL type tulad ng `AnyDbInstance` at `EmbedSqlSession`.

## Configuration

Saklaw ng `AnyDbConfig` ang key space, core selection, work memory, TiKV 9 tuning, gRPC compression, AutoID cache, TLS, billing flush, at cold storage placeholder. Kapag walang laman ang `pd_endpoint_li`, gagamitin ang isang deterministic na simulated cluster sa loob ng proseso; kapag may laman ito, kokonekta ito sa PD, i-parse o lilikha ng key space, tutuklasin ang mga storage node, at magtatatag ng isang tunay na TiKV client.

Ginagamit ang `tls_mode_explicit` para itala kung ang mode na ito ay tahasang tinukoy ng operator: kapag may available na certificate, ang mode lamang na nahinuha ang itataas sa `allow`, habang mananatili ang tahasang tinukoy na `disabled`. Ginagamit ang `auto_create_keyspace` para kontrolin kung awtomatikong lilikha ng key space kapag wala ito.

Mga Constraint sa Key:

- Ang `default_org_timeout` ay nagsisilbi lamang bilang template kapag nililikha ang `CREATE ORG`; ang default na `0` ay nangangahulugang walang limitasyon. Walang global na hard upper limit para sa timeout sa runtime.
- Ang session timeout ay tinutukoy ng pinakamababang non-zero value sa mga antas ng organization, database, role, at session; ang `SET ... = 0` o sobrang malaking value ay hindi kayang lampasan ang non-zero na limitasyon ng mas mataas na antas.
- Mga default value para sa `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ang `cold_store` ay default na `None`.

## Mga Semantika ng Pagsasagawa ng Statement

- Ang `SimpleQuery` ay maaaring maglaman ng maraming statement: isinasagawa ng `execute_simple` ang mga ito nang isa-isa ayon sa mga boundary na ibinigay ng parser, ibinabalik ang output ng bawat statement, at humihinto sa unang pagkabigo. Ang pagkabigo sa loob ng isang explicit transaction ay magro-rollback ng kasalukuyang transaction at magdudulot ng `Failed` state. Ang `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ay nagpapanatili ng savepoint depth sa loob ng kasalukuyang transaction; ang paggamit sa mga ito sa labas ng transaction ay magbabalik ng `25P01`. Ang `BEGIN ISOLATION LEVEL ...` ay magbubukas ng transaction sa hinihiling na isolation level; ang write skew sa isang serializable transaction ay tatanggihan sa commit sa pamamagitan ng predicate check at magbabalik ng `40001`.
- Ang mga pending Portal ay i-ma-materialize at i-cache ang lahat ng row sa unang `Execute`; ang mga kasunod na `Execute` call ay kukuha lamang ng resulta ayon sa offset at hindi muling ipapatupad ang DML. Sinusuri ang timeout bago ang binding.
- Ang data-modification CTE ay unang isinasagawa ang `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, i-ma-materialize ang mga ibinalik na row bilang isang `VALUES` relation, at pagkatapos ay isasagawa ang pangunahing statement; hindi sinusuportahan ang mga modification CTE na walang `RETURNING`. Sa ilalim ng isang implicit transaction, ang buong statement ay iko-commit sa iisang transaction.
- Ang SQL cursor ay nagma-materialize sa loob ng transaction gamit ang `DECLARE ... CURSOR FOR`. Sinusuportahan ng `FETCH`/`MOVE` ang `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, at `BACKWARD`. Isinasara ng `CLOSE` ang isang cursor o lahat ng cursor. Isinasara ang mga cursor na hindi hawak kapag nag-commit o nag-rollback. Ang `WITH HOLD` ay nagbabalik ng `0A000`.
- Ang mga timestamp ng statement (tulad ng `now()` at `current_timestamp`) ay nananatiling pareho sa lahat ng row at expression sa loob ng iisang statement.
- Ang DML na walang `RETURNING` ay bubuo pa rin ng `INSERT 0 N`, `UPDATE N`, at `DELETE N` batay sa aktwal na bilang ng mga apektadong row.
- Ang `ON CONFLICT DO UPDATE` ay nag-o-overwrite lamang sa mga column sa `SET` clause gamit ang mga value ng nag-conflict na row. Maaaring isangbahagi sa pagkalkula ng expression ang `EXCLUDED` at ang mga column ng target table. Kapag naka-enable ang `anydb.on_conflict_defer_autoid`, tinitingnan muna ang mga conflict sa primary key at unique index bago mag-allocate ng AutoID. Kapag nabigo ang pagsulat, iro-rollback ang pinakahuling AutoID allocation. Ang pangalawang pagtama sa parehong conflict target sa loob ng iisang command ay nagbabalik ng `21000`. Ang `DO UPDATE`, `DO SELECT`, at `MERGE` ay may kanya-kanyang orihinal na error message ng PostgreSQL.

## Mga kakayahan sa ikalawang antas

Pinoproseso ng `SessionHandle` ang isang grupo ng mga extended statement bago ang planner:

- Ang `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, at ang walang-argumentong `SELECT func()` ay kinocompile at isinasagawa ng `anydb_plpgsql`. Ang kasalukuyang host ay nagsasagawa lamang ng control flow, assignment, `RAISE`, at mga expression. Ang SQL na naka-embed sa loob ng function body ay magbabalik ng `0A000`.
- Ang `CREATE TRIGGER`/`DROP TRIGGER` ay nagpaparehistro ng mga descriptor para sa `anydb_trigger`. Bago at pagkatapos ng `INSERT`/`UPDATE`/`DELETE`, ang mga statement-level `BEFORE`/`AFTER` trigger ay pumipigil nang isang beses sa bawat event. Ang simple query protocol at extended query protocol ay may karaniwang trigger path. Ang mga row-level trigger at transition-table trigger ay nangangailangan pa rin ng row-pipeline support mula sa executor.
- Ang `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ay lumilikha ng isang `anydb_partition` directory. Ang `partition_for(table, key)` ay nagbabalik ng tumutugmang physical partition.
- Ang `to_tsvector(...) @@ to_tsquery(...)` ay direktang sinusuri ng `anydb_fts`. Ang mga argumento ay hinihiwalay batay sa mga kuwit sa top level; ang mga kuwit sa loob ng string ay hindi hinihiwalay. Ang `LISTEN`/`UNLISTEN`/`NOTIFY` ay ipinapamahagi sa pamamagitan ng session-listening table ng engine. Kinukuha at ipinopondra ng `take_notification_li()` ang mga notification. Ang `NOTIFY` ay ipinopondra lamang kapag na-commit na ang transaction. Ang mga nabibilang na item ay itinatapon kapag nag-rollback o nabigo ang statement. Ginagamit ng `rls_visible(table, cmd, ...)` ang `RlsPolicy`/`RlsPlan` para matukoy ang row visibility.

## Topology at pagsasara

Pumipili ang `new()` ng core gamit ang `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Kapag hindi empty ang `pin_cpu_li`, ginagamit ang `Placement::PinList`. Kung tinanggihan ang CPU binding sa loob ng isang restricted container, pananatilihin ang napiling core at tatalain ang isang malinaw na warning log.

Ginagamit ng `run_topology()` ang `hio::run_each` para simulan ang aktwal na `N + 1` na bound thread. Sa loob ng bawat thread, tinatawag ang `pin_verify`. Kinokolekta ng Infra core ang `CoreState` mula sa lahat ng worker core, ipinapasa ang mga receive endpoint na hiniwalay ng `ChangeWatcher` sa kaukulang worker core, kinukumpleto ang mga billing slice, at isinusulong ang GC safe point sa aktwal na cluster. Bawat worker core ay bumubuo ng sarili nitong engine at pinapatakbo ang work loop na ibinigay ng caller.

Eksklusibong hawak ng Infra core ang ordered directory CDC pipeline, GC coordination, at billing settlement. Walang shared na writable business state sa pagitan ng mga worker core. Ipinopro-project ng `CdcPipeline` ang mga na-commit na pagbabago bilang mga compact na `InvalidationKey` entry. Ayon sa pagkakasunod-sunod ng commit, ipinapamahagi ng `ChangeWatcher` ang mga entry sa mga directory, organization, AutoID, at partition-invalidation handler ng bawat worker core. Kapag napuno ang ring queue ng isang worker core, ang mga update ay pagsasamahin sa isang full invalidation notification at ipinopondra pagkatapos ng recovery; hindi ito tahimik na mawawala. Ang embedded single-threaded assembly at ang `run_topology` ay gumagamit ng parehong `ChangeWatcher` endpoint.

Ang singleton slot ay isang process-level atomic flag. Kapag lumikha ng pangalawang instance sa loob ng parehong process, magbabalik ito ng `Error::DuplicateInstance`. Pagkatapos ma-release ang unang instance, aalisin ang flag. Ititigil ng `shutdown()` ang pagtanggap ng mga task at ire-release ang flag, walang natitirang handle.
