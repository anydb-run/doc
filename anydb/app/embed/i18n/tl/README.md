# anydb

Ang `anydb` ay embedded engine crate para sa anydb: sa loob ng isang proseso, binubuo nito ang 「isang Infra/CDC/GC core + N na SQL work core」, direktang tumatawag sa catalog, executor, at TiKV client, at nilalaktawan ang pag-encode at pag-decode ng PostgreSQL Wire.

Nilulutas nito ang dalawang uri ng problema:

- Kailangang patakbuhin ng application o test ang isang tunay na multi-tenant SQL engine sa iisang proseso nang walang idinadagdag na network at protocol overhead;
- Kailangan ng daemon na `anydbd` ang isang reusable na runtime foundation: dito nakasentro ang pagpili ng core, pag-bind, cross-core invalidation broadcast, pagsasama ng billing, at graceful shutdown.

## Mabilis na Pagsisimula

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // magdagdag pa ng 1 na Infra core, para sa kabuuang 3 core
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

May isang instance slot lamang ang `AnyDbInstance` sa kasalukuyang thread. Ang paulit-ulit na paglikha ay magbabalik ng `Error::DuplicateInstance`; matapos ma-drop ang unang instance, muling maalikha ito.

## Mga Pangunahing Type

- `AnyDbInstance`: nagtataglay ng isang Infra core at `worker_core_cnt` na work core; responsable sa pagpili ng core, maayos na CDC invalidation broadcast, billing, at control queue.
- `SessionHandle`: `!Send` na embedded SQL handle na naka-bind sa kasalukuyang reactor. Ang mga statement ay ipinapatupad sa pamamagitan ng `anydb_parser -> anydb_plan -> anydb_exec`; ang virtual table ay binubuo ng `anydb_sysview`, at ang `EXPLAIN` ay nire-render ng `anydb_gen`; sinusuportahan nito ang multi-table JOIN, `WHERE`, aggregation, window function, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicit transaction, at extension protocol parameter.
- `PgTenantAuth`: pag-parse ng login at admission sa koneksyon batay sa `TenantPlane`. Nagro-route ito ayon sa pagkakasunod-sunod ng TLS SNI, `tenant` parameter, `user@tenant`, at default tenant, at ipinapatupad ang limitasyon sa bilang ng koneksyon sa tatlong antas—tenant/database/role—gamit ang `SYS_CONN_LEASE`.
- `EmbedSqlSession`: nagpapatupad ng `SqlSessionSpi` para direktang mapatakbo ng `pg/server` sa isang PG Wire na koneksyon.
- `EmbedReplBackend`: nagpapatupad ng `ReplBackend` ng `pg/repl`; ang slot at snapshot watermark ay sumasailalim sa atomic compare-and-put sa pamamagitan ng optimistic Percolator transaction, at ang change stream ay nagmumula sa CDC ng parehong keyspace.
- `UsageFlushMsg`: isang `Copy` billing slice na ipinapadala mula sa work core patungo sa Infra core sa pamamagitan ng `hio::chan`.

## Mga Feature Gate

Ang `pg` feature ay nag-e-enable ng kumpletong SQL execution chain, Tier-2, full-text search, at partitioning capabilities, at kinukuha ang mga dependency tulad ng `sql/*`, `anydb_fts`, at `anydb_partition`; ang `mariadb`, `oracle`, at `valkey` ay kasalukuyang nagre-register lamang ng kani-kanilang `EngineModuleSpi` descriptor at hindi nagdadala ng SQL stack.

Kung kailangan lamang ng non-PostgreSQL engine, maaaring gamitin ang `--no-default-features --features valkey` (o `mariadb`, `oracle`): sa embedded layer, ang mga configuration, module descriptor, runtime metric, at billing slice lamang ang inilalantad; hindi isinasama sa build ang mga SQL type tulad ng `AnyDbInstance` at `EmbedSqlSession`.

## Configuration

Sakop ng `AnyDbConfig` ang keyspace, core selection, work_mem, TiKV 9 tuning, gRPC compression, AutoID cache, TLS, billing flush, at cold-layer placeholder. Kung walang laman ang `pd_endpoint_li`, gagamitin ang isang deterministic mock cluster sa loob ng proseso; kung may laman, kokonektahin nito ang PD, ipe-parse o lilikha ng keyspace, matutukoy ang mga store, at magtatatag ng isang tunay na TiKV client.

Itinatala ng `tls_mode_explicit` kung ang mode ay tahasang itinakda ng operator: ang mode lamang na na-infer ang itataas sa `allow` kapag kumpleto ang mga certificate; ang tahasang `disabled` ay mananatili. Kinokontrol ng `auto_create_keyspace` kung lilikha ng keyspace kapag wala ito.

Mga pangunahing limitasyon:

- Ang `default_tenant_timeout` ay template lamang para sa panahon ng paglikha ng `CREATE TENANT`; ang default na `0` ay nangangahulugang walang limitasyon; walang global na hard timeout sa runtime.
- Ang session timeout ay kumukuha ng pinakamababang non-zero value mula sa apat na antas—tenant, database, role, at session. Kahit na ang `SET ... = 0` o napakalaking value ay hindi malalampasan ang non-zero na limitasyon sa mas mataas na antas.
- Ang default para sa `autoid` ay `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ang default para sa `cold_store` ay `None`.

## Semantika ng Pagpapatupad ng Statement

- Ang isang `SimpleQuery` ay maaaring maglaman ng maraming statement: isinasagawa ng `execute_simple` ang mga ito isa-isa ayon sa mga boundary na tinukoy ng parser, ibinabalik ang output ng bawat statement, at humihinto sa unang nabigong statement. Ang pagkabigo sa loob ng isang explicit transaction ay magre-rollback sa kasalukuyang transaction at magdadala nito sa `Failed` state. Pinapanatili ng `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ang lalim ng mga save point sa loob ng kasalukuyang transaction; kung gagamitin sa labas ng transaction, magbabalik ito ng `25P01`; ang `BEGIN ISOLATION LEVEL ...` ay magbubukas ng transaction ayon sa hinihiling na isolation level, at ang write skew sa serializable transaction ay tatanggihan sa commit sa pamamagitan ng predicate check at magbabalik ng `40001`.
- Ang isang suspended Portal ay i-ma-materialize at i-cache ang lahat ng row sa unang `Execute`; sa mga sumunod na `Execute`, kukunin lamang nito ang mga slice ayon sa offset at hindi muling isasagawa ang DML. Sinusuri ang timeout bago ang binding.
- Para sa mga data-modifying CTE, unang isinasagawa ang `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, at ang mga na-return na row ay ini-ma-materialize bilang isang `VALUES` relation bago isagawa ang pangunahing statement; hindi sinusuportahan ang mga modifying CTE na walang `RETURNING`. Sa ilalim ng isang implicit transaction, ang buong statement ay iko-commit sa iisang transaction.
- Ang SQL cursor ay nagma-materialize sa loob ng transaction gamit ang `DECLARE ... CURSOR FOR`; sinusuportahan ng `FETCH`/`MOVE` ang `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, at `BACKWARD`, habang isinasara ng `CLOSE` ang isang cursor o lahat ng cursor; isinasara ang mga cursor na hindi hawak kapag nag-commit o nag-rollback, at nagbabalik ng `0A000` ang `WITH HOLD`.
- Ang oras mula sa mga pahayag tulad ng `now()` at `current_timestamp` ay nananatiling pareho sa lahat ng row at expression sa loob ng iisang pahayag.
- Ang DML na walang `RETURNING` ay nagbu-bunga pa rin ng `INSERT 0 N`, `UPDATE N`, at `DELETE N` ayon sa aktwal na bilang ng mga apektadong row.
- Ang `ON CONFLICT DO UPDATE` ay nagsisimula sa conflict row at tanging sinasaklaw ang mga column sa `SET`; maaaring sabay na gamitin sa expression ang `EXCLUDED` at ang mga column ng target table. Kapag naka-enable ang `anydb.on_conflict_defer_autoid`, tinitingnan muna ang conflict sa primary key at unique index bago mag-allocate ng AutoID; kung mabigo ang pagsulat, ibinabalik ang huling allocation. Ang pangalawang pagtama sa parehong conflict target sa loob ng iisang command ay nagbabalik ng `21000`, at ang `DO UPDATE`, `DO SELECT`, at `MERGE` ay may kanya-kanyang orihinal na mensahe mula sa PostgreSQL.

## Kakayahan ng Tier-2

Pinoproseso ng `SessionHandle` ang isang grupo ng mga extended statement bago ang planner:

- Ang `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, at `SELECT func()` na walang parameter ay kinocompile at isinasagawa ng `anydb_plpgsql`. Sa kasalukuyang host, control flow, assignment, `RAISE`, at expression lamang ang isinasagawa; ang SQL na naka-embed sa loob ng function body ay magbabalik ng `0A000`.
- Ang `CREATE TRIGGER`/`DROP TRIGGER` ay nagpaparehistro ng descriptor para sa `anydb_trigger`. Bago at pagkatapos ng `INSERT`/`UPDATE`/`DELETE`, isang beses na pinapagana ang mga statement-level `BEFORE`/`AFTER` trigger ayon sa event. Ang simpleng query at extended query protocol ay dumadaan sa iisang trigger path; ang row-level at transition table trigger ay nangangailangan pa rin ng row pipeline ng executor.
- Ang `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ay gumagawa ng `anydb_partition` directory, at ibinabalik ng `partition_for(table, key)` ang pisikal na partition na natugma.
- Ang `to_tsvector(...) @@ to_tsquery(...)` ay direktang sinusuri ng `anydb_fts`. Ang mga parameter ay hinahati ayon sa mga kuwit sa top level, at hindi hinihiwalay ang mga kuwit sa loob ng string. Ang `LISTEN`/`UNLISTEN`/`NOTIFY` ay ipinapamahagi sa pamamagitan ng session listener table sa loob ng engine, at kinukuha at inihahatid ito ng `take_notification_li()`. Ang `NOTIFY` ay inihahatid lamang kapag na-commit ang transaction; ang mga nakaimbak na item ay itinatapon kapag nag-rollback o nabigo ang pahayag. Tinutukoy ng `rls_visible(table, cmd, ...)` ang visibility ng row gamit ang `RlsPolicy`/`RlsPlan`.

## Topology at Pag-shutdown

Pumipili ang `new()` ng core gamit ang `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; kapag hindi null ang `pin_cpu_li`, ginagamit ang `Placement::PinList`. Kung tinatanggihan ng restricted container ang pag-bind sa CPU, pinapanatili ang napiling core at nagtatala ng isang malinaw na alerto.

Ginagamit ng `run_topology()` ang `hio::run_each` para simulan ang aktwal na `N + 1` na bound thread. Sa loob ng bawat thread, tinatawag ang `pin_verify`; kinokolekta ng Infra core ang `CoreState` ng bawat worker core, ipinapasa ang receive endpoint na hango sa `ChangeWatcher` sa kaukulang worker core, isinasagawa ang billing compaction, at isinusulong ang GC safety point sa aktwal na cluster. Ang bawat worker core ay gumagawa ng sarili nitong engine at nagpapatakbo ng work loop na ibinigay ng caller.

Eksklusibong hawak ng Infra core ang ordered catalog CDC pipeline, GC coordination, at billing compaction; hindi nagbabahagi ng writable business state ang mga worker core. Ipinoproject ng `CdcPipeline` ang mga na-commit na pagbabago bilang siksik na `InvalidationKey`, at ipinapadala ng `ChangeWatcher` ang mga ito ayon sa pagkakasunod-sunod ng commit sa catalog, tenant, AutoID, at partition invalidation processor ng bawat worker core. Kapag napuno ang ring buffer ng worker core, pinagsasama-sama ang mga ito sa isang buong invalidation at ipinapadala muli pagkatapos makabawi, nang hindi tahimik na nawawala ang mga packet. Ang embedded single-threaded assembly at `run_topology` ay gumagamit ng parehong set ng `ChangeWatcher` endpoint.

Ang singleton slot ay isang process-level atomic marker: ang pangalawang instance sa parehong proseso ay nagbabalik ng `Error::DuplicateInstance`, at pinalalaya ito pagkatapos ma-destruct ang unang instance. Itinitigil ng `shutdown()` ang pagtanggap ng trabaho at pinalalaya ang marker na ito; walang naiiwang handle.
