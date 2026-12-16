# anydb

Ang `anydb` ay ang embedded engine crate para sa anydb: binubuo nito ang "isang Infra/CDC/GC core + N SQL worker core" sa loob ng proseso, na direktang tumatawag sa catalog, executor, at TiKV client, at nilalampasan ang PostgreSQL Wire encode/decode.

Nilulutas nito ang dalawang kategorya ng problema:

- Kailangang magpatakbo ang mga application o test ng isang tunay na multi-org SQL engine sa iisang proseso nang walang network o protocol overhead;
- Kailangan ng `anydbd` daemon ng isang reusable na runtime substrate: ang pagpili ng core, binding, cross-core invalidation broadcast, billing aggregation, at graceful shutdown ay lahat sentralisado rito.

## Mabilis na Pagsisimula

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // nagdaragdag ng 1 Infra core, 3 core sa kabuuan
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Ang `AnyDbInstance` ay may iisang instance slot bawat thread. Ang paulit-ulit na paglikha ay nagbabalik ng `Error::DuplicateInstance`; maaaring muling likhain ang instance matapos i-drop ang unang instance.

## Mga Uri ng Core

- `AnyDbInstance`: may-ari ng Infra core at `worker_core_cnt` na worker core; responsable sa pagpili ng core, nakaayos na CDC invalidation broadcast, billing, at mga control queue.
- `SessionHandle`: isang `!Send` na embedded SQL handle na nakatali sa kasalukuyang reactor. Ang mga statement ay ipinapatupad sa pamamagitan ng `anydb_parser -> anydb_plan -> anydb_exec`; ang mga virtual table ay binubuo ng `anydb_sysview` at ang `EXPLAIN` ay inilalabas ng `anydb_gen`. Sinusuportahan nito ang multi-table JOIN, `WHERE`, aggregation, window functions, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, mga tahasang transaction, at mga pinalawak na parameter ng protocol.
- `PgOrgAuth`: pagtukoy sa login at pagtanggap ng koneksyon batay sa `OrgPlane`, na nagro-route ayon sa pagkakasunod-sunod ng TLS SNI, `org` parameter, `user@org`, at default na org, at nagpapatupad ng mga limitasyon sa koneksyon sa antas ng org/database/role sa pamamagitan ng `SYS_CONN_LEASE`.
- `EmbedSqlSession`: nagpapatupad ng `SqlSessionSpi`, na nagpapahintulot sa `pg/server` na direktang kontrolin ito sa pamamagitan ng mga PG Wire connection.
- `EmbedReplBackend`: nagpapatupad ng `ReplBackend` mula sa `pg/repl`; ang mga slot at snapshot watermark ay gumagamit ng optimistic Percolator transaction para sa atomic compare-and-put, na ang change stream ay kinukuha mula sa CDC ng parehong keyspace.
- `UsageFlushMsg`: isang `Copy` na billing slice na ipinapadala mula sa mga worker core patungo sa Infra core sa pamamagitan ng `hio::chan`.

## Mga Feature Gate

Ang `pg` na feature ay nag-e-enable sa buong SQL execution chain, Tier-2, full-text search, at mga kakayahan sa partitioning, habang kinakabig ang mga dependency tulad ng `sql/*`, `anydb_fts`, at `anydb_partition`; sa kasalukuyan, ang `mariadb`, `oracle`, at `valkey` ay nagre-register lamang ng kani-kanilang `EngineModuleSpi` descriptor nang hindi kinakabig ang SQL stack.

Kapag kailangan lamang ng isang non-PostgreSQL na engine, gamitin ang `--no-default-features --features valkey` (o `mariadb`, `oracle`): sa gayon, ang embedded layer ay maglalantad lamang ng configuration, mga module descriptor, runtime metric, at billing slice, habang hindi isasama sa compilation ang mga SQL type tulad ng `AnyDbInstance` at `EmbedSqlSession`.

## Configuration

Sinasaklaw ng `AnyDbConfig` ang keyspace, core selection, work_mem, pag-tune sa TiKV 9, gRPC compression, AutoID cache, TLS, billing flush, at mga placeholder para sa cold-tier. Kapag walang laman ang `pd_endpoint_li`, isang in-process na deterministic mock cluster ang ginagamit; kapag may laman ito, kumokonekta ito sa PD, nireresolba o nililikha ang keyspace, natutukoy ang mga store, at nagtatatag ng isang tunay na TiKV client.

Itinatala ng `tls_mode_explicit` kung ang mode ay hayagang tinukoy ng operator: tanging ang isang inferred mode lamang ang itataas sa `allow` kapag may mga certificate, habang ang isang hayagang `disabled` ay mananatiling hindi nababago. Kinokontrol ng `auto_create_keyspace` kung lilikhain ang keyspace kapag wala ito.

Mga limitasyon sa key:

- Ang `default_org_timeout` ay isang template lamang sa oras ng paglikha para sa `CREATE ORG`; ang default na `0` ay nangangahulugang walang limitasyon. Walang pandaigdigang hard cap sa timeout sa runtime.
- Ang session timeout ay tinutukoy sa pamamagitan ng pagkuha ng non-zero na minimum sa mga antas ng org, database, role, at session; hindi kayang lampasan ng `SET ... = 0` o ng isang napakalaking value ang isang non-zero na upper-level cap.
- Mga default para sa `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ang `cold_store` ay may default na `None`.

## Mga Semantika ng Pagsasagawa ng Statement

- Ang isang `SimpleQuery` ay maaaring maglaman ng maraming pahayag: isinasagawa ng `execute_simple` ang mga ito nang isa-isa sa mga hangganan na ibinigay ng parser, ibinabalik ang output ng bawat pahayag, at humihinto sa unang pagkabigo. Ang pagkabigo sa loob ng isang tahasang transaksyon ay nagre-rollback sa kasalukuyang transaksyon at pumapasok sa estado ng `Failed`. Pinapanatili ng `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ang lalim ng savepoint sa loob ng kasalukuyang transaksyon; ang paggamit sa mga ito sa labas ng transaksyon ay nagbabalik ng `25P01`. Sinisimulan ng `BEGIN ISOLATION LEVEL ...` ang isang transaksyon sa hinihiling na antas ng isolation; ang write-skew sa mga serializable na transaksyon ay tinatanggihan sa oras ng commit sa pamamagitan ng predicate validation at nagbabalik ng `40001`.
- Ang isang pending Portal ay nagmu-materialize at nagka-cache ng lahat ng row sa unang `Execute`; ang mga sumunod na tawag sa `Execute` ay nag-i-slice lamang batay sa offset at hindi nagsasagawa ulit ng DML. Sinusuri ang mga timeout bago ang binding.
- Ang mga CTE na nagbabago ng data ay unang nagsasagawa ng `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, nagmu-materialize ng mga ibinalik na row sa isang `VALUES` relation, at pagkatapos ay nagsasagawa ng pangunahing pahayag; hindi suportado ang mga CTE na nagbabago nang walang `RETURNING`. Sa ilalim ng mga implicit na transaksyon, ang buong pahayag ay nagci-commit sa loob ng iisang transaksyon.
- Ang mga SQL cursor ay nagma-materialize sa loob ng isang transaksyon sa pamamagitan ng `DECLARE ... CURSOR FOR`. Sinusuportahan ng `FETCH`/`MOVE` ang `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, at `BACKWARD`. Isinasara ng `CLOSE` ang isang cursor o lahat ng cursor. Ang mga cursor na hindi hawak ay isinasara sa commit o rollback. Ang `WITH HOLD` ay nagbabalik ng `0A000`.
- Ang mga timestamp ng pahayag tulad ng `now()` at `current_timestamp` ay nananatiling pare-pareho sa lahat ng row at expression sa loob ng iisang pahayag.
- Ang DML na walang `RETURNING` ay nagbu-bunga pa rin ng `INSERT 0 N`, `UPDATE N`, at `DELETE N` batay sa aktwal na bilang ng mga row na naapektuhan.
- Ang `ON CONFLICT DO UPDATE` ay pinapalitan lamang ang mga column ng `SET` mula sa nagkakasalungat na row. Parehong maaaring makilahok ang `EXCLUDED` at mga column ng target-table sa mga expression. Kapag naka-enable ang `anydb.on_conflict_defer_autoid`, unang natutukoy ang mga salungatan sa primary-key at unique-index bago italaga ang AutoID. Ang isang pagkabigo sa pagsulat ay nagre-rollback sa huling pagtatalaga ng AutoID. Ang pangalawang pagtama sa parehong target ng salungatan sa loob ng parehong command ay nagbabalik ng `21000`. Ang `DO UPDATE`, `DO SELECT`, at `MERGE` ay bawat isa ay may sariling orihinal na mensahe ng error ng PostgreSQL.

## Mga kakayahan ng Tier-2

Pinoproseso ng `SessionHandle` ang isang hanay ng mga pahayag ng extension bago ang planner:

- Ang `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, at ang `SELECT func()` na walang parameter ay kinokompila at isinasagawa ng `anydb_plpgsql`. Ang kasalukuyang host ay nagsasagawa lamang ng control flow, mga assignment, `RAISE`, at mga expression. Ang SQL na naka-embed sa loob ng isang function body ay nagbabalik ng `0A000`.
- Ang `CREATE TRIGGER`/`DROP TRIGGER` ay nagrerehistro ng mga descriptor para sa `anydb_trigger`. Bago at pagkatapos ng `INSERT`/`UPDATE`/`DELETE`, ang mga statement-level na `BEFORE`/`AFTER` trigger ay tumitibok nang isang beses bawat event. Ang simple at extended query protocol ay gumagamit ng parehong trigger path. Ang mga row-level at transition-table trigger ay nangangailangan pa rin ng row pipeline ng executor.
- Ang `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ay lumilikha ng isang `anydb_partition` na direktoryo. Ang `partition_for(table, key)` ay nagbabalik ng tumutugmang pisikal na partition.
- Ang `to_tsvector(...) @@ to_tsquery(...)` ay direktang sinusuri ng `anydb_fts`. Ang mga parameter ay hinahati batay sa mga kuwit sa top-level. Ang mga kuwit sa loob ng mga string ay hindi hinahati. Ang `LISTEN`/`UNLISTEN`/`NOTIFY` ay ipinapadala sa pamamagitan ng session listening table ng engine. Kinukuha at inihahatid ng `take_notification_li()` ang mga notification. Ang `NOTIFY` ay inihahatid lamang sa oras ng transaction commit. Ang mga nakabinbing item ay itinatapon sa oras ng rollback o pagkabigo ng statement. Tinutukoy ng `rls_visible(table, cmd, ...)` ang visibility ng row gamit ang `RlsPolicy`/`RlsPlan`.

## Topolohiya at pag-shutdown

Pinipili ng `new()` ang isang core sa pamamagitan ng `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Kapag hindi walang laman ang `pin_cpu_li`, ginagamit ang `Placement::PinList`. Kung tinanggihan ang CPU binding sa isang restricted container, pinapanatili ang napiling core at isang malinaw na babala ang nire-record.

Ginagamit ng `run_topology()` ang `hio::run_each` upang simulan ang aktwal na `N + 1` na naka-bound na mga thread. Bawat thread ay tumatawag sa loob nito ng `pin_verify`. Kinokolekta ng Infra core ang `CoreState` mula sa lahat ng worker core, ipinapasa ang mga receive endpoint na hinati mula sa `ChangeWatcher` sa kaukulang mga worker core, tinatapos ang mga billing slice, at inuusad ang mga GC safe point sa aktwal na cluster. Bawat worker core ay bumubuo ng sarili nitong engine at pinapatakbo ang work loop na ibinigay ng tumatawag.

Ang Infra core ang eksklusibong may-ari ng nakasunod-sunod na catalog CDC pipeline, koordinasyon ng GC, at pagsasara ng billing. Hindi nagbabahagi ang mga worker core ng maaaring isulat na business state. Inilalapat ng `CdcPipeline` ang mga nakumpirmang pagbabago sa mga compact na `InvalidationKey` entry. Inihahatid ng `ChangeWatcher` ang mga ito ayon sa pagkakasunod-sunod ng commit sa mga catalog, org, AutoID, at partition invalidation handler ng bawat worker core. Kapag puno na ang ring queue ng isang worker core, pinagsasama ang mga update sa isang solong full invalidation at inihahatid pagkatapos ng recovery, nang walang tahimik na pagkawala. Ang naka-embed na single-threaded assembly at ang `run_topology` ay nagbabahagi ng parehong `ChangeWatcher` endpoints.

Ang singleton slot ay isang process-level na atomic flag. Ang pangalawang instance sa parehong proseso ay nagbabalik ng `Error::DuplicateInstance`. Palalayain ang flag pagkatapos ma-drop ang unang instance. Ititigil ng `shutdown()` ang pagtanggap ng trabaho at palalayain ang flag. Walang naiwang handle na nabubuo.
