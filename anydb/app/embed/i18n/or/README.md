# anydb

`anydb` ହେଉଛି anydbର ଏମ୍ବେଡେଡ୍ ଇଞ୍ଜିନ୍ crate: ପ୍ରକ୍ରିୟା ଭିତରେ «ଏକ Infra/CDC/GC କୋର୍ + Nଟି SQL କାର୍ଯ୍ୟ କୋର୍» ସଂଯୁକ୍ତ କରେ, catalog, ଏକ୍ସେକୁଟର ଓ TiKV କ୍ଲାଇଏଣ୍ଟକୁ ସିଧାସଳଖ ଡାକେ, PostgreSQL Wire encode/decode କୁ ଛାଡ଼ିଦିଏ।

ଏହା ଦୁଇ ପ୍ରକାର ସମସ୍ୟା ସମାଧାନ କରେ:

- ଆପ୍ଲିକେସନ୍ କିମ୍ବା ଟେଷ୍ଟକୁ ସେହି ପ୍ରକ୍ରିୟା ଭିତରେ ବାସ୍ତବ multi-tenant SQL ଇଞ୍ଜିନ୍ ଚାଳିତ କରିବାକୁ ପଡ଼େ, ନେଟୱର୍କ ଓ ପ୍ରୋଟୋକଲ୍ ଓଭରହେଡ୍ ଟାଣିଆଏ ନାହିଁ;
- ଡାଏମନ୍ `anydbd` କୁ ଏକ ପୁନଃବ୍ୟବହାରଯୋଗ୍ୟ runtime ବେସ୍ ଦରକାର: କୋର୍ ଚୟନ, ବାଇଣ୍ଡିଂ, cross-core invalidation broadcast, billing aggregation ଓ graceful shutdown—ସବୁ ଏଠାରେ କେନ୍ଦ୍ରୀଭୂତ।

## ଦ୍ରୁତ ଆରମ୍ଭ

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ଆଉ 1ଟି Infra କୋର୍ ଯୋଡ଼ନ୍ତୁ, ମୋଟ 3ଟି କୋର୍
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ବର୍ତ୍ତମାନ threadରେ କେବଳ ଗୋଟିଏ instance slot ରଖେ। ପୁନରାବୃତ୍ତି ସୃଷ୍ଟି କଲେ `Error::DuplicateInstance` ଫେରେ; ପ୍ରଥମ instance drop ହେଲା ପରେ ପୁଣି ସୃଷ୍ଟି କରାଯାଇପାରିବ।

## ମୂଳ ପ୍ରକାର

- `AnyDbInstance`: Infra କୋର୍ ଓ `worker_core_cnt`ଟି କାର୍ଯ୍ୟ କୋର୍ ରଖେ; କୋର୍ ଚୟନ, କ୍ରମବଦ୍ଧ CDC invalidation broadcast, billing ଓ control queue ପାଇଁ ଦାୟୀ।
- `SessionHandle`: `!Send` ଏମ୍ବେଡେଡ୍ SQL handle, ବର୍ତ୍ତମାନ reactor ସହ ବନ୍ଧା। Statementଗୁଡ଼ିକ `anydb_parser -> anydb_plan -> anydb_exec` ମାଧ୍ୟମରେ execute ହୁଏ, virtual table `anydb_sysview` ଦ୍ୱାରା synthesize ହୁଏ, `EXPLAIN` `anydb_gen` ଦ୍ୱାରା render ହୁଏ; multi-table JOIN, `WHERE`, aggregation, window function, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicit transaction ଓ extended protocol parameter ସମର୍ଥିତ।
- `PgTenantAuth`: `TenantPlane`-ଆଧାରିତ login parsing ଓ connection admission, TLS SNI, `tenant` parameter, `user@tenant`, default tenant କ୍ରମରେ route କରେ, ଏବଂ `SYS_CONN_LEASE` ଦ୍ୱାରା tenant/db/role ତିନି layerରେ connection count limit ଲାଗୁ କରେ।
- `EmbedSqlSession`: `SqlSessionSpi` implement କରେ, `pg/server` PG Wire connection ଉପରେ ସିଧାସଳଖ drive କରିବା ପାଇଁ ଦିଏ।
- `EmbedReplBackend`: `pg/repl`ର `ReplBackend` implement କରେ; slot ଓ snapshot watermark optimistic Percolator transaction ଦ୍ୱାରା atomic compare-and-put ହୁଏ, change stream ସେହି keyspaceର CDCରୁ ଆସେ।
- `UsageFlushMsg`: `Copy` billing chunk, `hio::chan` ଦ୍ୱାରା କାର୍ଯ୍ୟ କୋର୍‌ରୁ Infra କୋର୍‌କୁ ପଠାଯାଏ।

## feature gating

`pg` feature ସମ୍ପୂର୍ଣ୍ଣ SQL execution chain, Tier-2, full-text search ଓ partitioning ability enable କରେ, ଏବଂ `sql/*`, `anydb_fts`, `anydb_partition` ଆଦି dependency pull କରେ; `mariadb`, `oracle`, `valkey` ବର୍ତ୍ତମାନ କେବଳ ନିଜ ନିଜ `EngineModuleSpi` descriptor register କରନ୍ତି, SQL stack ଆଣନ୍ତି ନାହିଁ।

କେବଳ non-PostgreSQL ଇଞ୍ଜିନ୍ ଦରକାର ହେଲେ `--no-default-features --features valkey` (କିମ୍ବା `mariadb`, `oracle`) ବ୍ୟବହାର କରାଯାଇପାରେ: embed layer କେବଳ config, module descriptor, runtime metrics ଓ billing chunk expose କରେ, `AnyDbInstance`, `EmbedSqlSession` ଆଦି SQL ପ୍ରକାର compileରେ ଅଂଶ ନିଏ ନାହିଁ।

## configuration

`AnyDbConfig` keyspace, କୋର୍ ଚୟନ, work_mem, TiKV 9 tuning, gRPC compression, AutoID cache, TLS, billing flush ଓ cold-layer placeholder cover କରେ। `pd_endpoint_li` ଖାଲି ଥିଲେ in-process deterministic mock cluster ବ୍ୟବହୃତ; ନ ଖାଲି ଥିଲେ PD ସହ connect, keyspace parse କିମ୍ବା create, store discover କରି ବାସ୍ତବ TiKV client ସ୍ଥାପନ କରେ।

`tls_mode_explicit` mode ଓପରେଟର ଦ୍ୱାରା explicit ଦିଆଯାଇଛି କି ନାହିଁ ତାହା record କରେ: କେବଳ inferred mode certificate ସମ୍ପୂର୍ଣ୍ଣ ଥିବାବେଳେ `allow`କୁ upgrade ହୁଏ, explicit `disabled` ଅପରିବର୍ତ୍ତିତ ରହେ। `auto_create_keyspace` keyspace ନଥିଲେ create କରିବ କି ନାହିଁ ନିୟନ୍ତ୍ରଣ କରେ।

ପ୍ରମୁଖ ସୀମାବଦ୍ଧତା:

- `default_tenant_timeout` କେବଳ `CREATE TENANT`ର creation-phase template, default `0` ଅର୍ଥ limit ନାହିଁ; runtimeରେ କୌଣସି global timeout hard limit ନାହିଁ।
- session timeout tenant, db, role, session—ଚାରି layerରୁ non-zero minimum ନିଆଯାଏ, `SET ... = 0` କିମ୍ବା ଅତ୍ୟଧିକ ବଡ଼ ମୂଲ୍ୟ ମଧ୍ୟ ଉପର layerର non-zero limit ଟପିପାରିବ ନାହିଁ।
- `autoid` default `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`।
- `cold_store` default `None`।

## ଷ୍ଟେଟ୍ମେଣ୍ଟ ଚାଳନା ସିମାଣ୍ଟିକ୍ସ

- ଗୋଟିଏ `SimpleQuery`ରେ ଏକାଧିକ statement ରହିପାରେ: `execute_simple` parser ଦିଆଥିବା statement boundary ଅନୁସାରେ ଗୋଟିଏ ପରେ ଗୋଟିଏ execute କରେ, ପ୍ରତ୍ୟେକ statementର output ଫେରାଏ, ପ୍ରଥମ statement fail ହେଲେ ଅଟକିଯାଏ। Explicit transaction ଭିତରେ fail ହେଲେ ବର୍ତ୍ତମାନ transaction rollback ହୋଇ `Failed` stateକୁ ଯାଏ। `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ବର୍ତ୍ତମାନ transaction ଭିତରେ savepoint depth maintain କରେ, transaction ବାହାରେ ବ୍ୟବହାର କଲେ `25P01` ଫେରେ; `BEGIN ISOLATION LEVEL ...` request-krit isolation level ଅନୁସାରେ transaction ଆରମ୍ଭ କରେ, serializable transactionର write skew commit ବେଳେ predicate validation ଦ୍ୱାରା reject ହୋଇ `40001` ଫେରେ।
- pending Portal ପ୍ରଥମ `Execute` ବେଳେ ସମସ୍ତ row materialize କରି cache କରେ; ପରବର୍ତ୍ତୀ `Execute` କେବଳ offset ଅନୁସାରେ slice କରେ, DML ପୁନର୍ବାର execute କରେ ନାହିଁ। Timeout check binding ପୂର୍ବରୁ ହୁଏ।
- data-modifying CTE ପ୍ରଥମେ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` execute କରି returning rowଗୁଡ଼ିକୁ `VALUES` relation ଭାବେ materialize କରେ, ତା'ପରେ ମୁଖ୍ୟ statement execute କରେ; `RETURNING` ବିନା modifying CTE ସମର୍ଥିତ ନାହିଁ। Implicit transaction ଅଧୀନରେ ସମଗ୍ର statement ସେହି transaction ଭିତରେ commit ହୁଏ।
- SQL କର୍ସରକୁ `DECLARE ... CURSOR FOR` ଦ୍ୱାରା ଟ୍ରାନ୍ଜାକ୍ସନ୍ ଭିତରେ ମେଟେରିଆଲାଇଜ୍ କରାଯାଏ; `FETCH`/`MOVE` `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ଏବଂ `BACKWARD`କୁ ସମର୍ଥନ କରେ, ଆଉ `CLOSE` ଏକକ କିମ୍ବା ସମସ୍ତ କର୍ସରକୁ ବନ୍ଦ କରେ; କମିଟ୍ କିମ୍ବା ରୋଲ୍‌ବ୍ୟାକ୍ ସମୟରେ ଅଧିକାରରେ ନଥିବା କର୍ସରଗୁଡ଼ିକ ବନ୍ଦ ହୁଏ, ଆଉ `WITH HOLD` `0A000` ଫେରାଏ।
- `now()`, `current_timestamp` ପରି ଷ୍ଟେଟମେଣ୍ଟ ସମୟ ଏକେ ଷ୍ଟେଟମେଣ୍ଟର ସମସ୍ତ ଧାଡ଼ି ଓ ଏକ୍ସପ୍ରେସନ୍ ମଧ୍ୟରେ ସମାନ ରହେ।
- `RETURNING` ବିହୀନ DML ମଧ୍ୟ ପ୍ରକୃତ ପ୍ରଭାବିତ ଧାଡ଼ି ସଂଖ୍ୟା ଅନୁସାରେ `INSERT 0 N`, `UPDATE N`, `DELETE N` ଉତ୍ପନ୍ନ କରେ।
- `ON CONFLICT DO UPDATE` ସଂଘର୍ଷ ଘଟିଥିବା ଧାଡ଼ିରୁ ଆରମ୍ଭ କରି କେବଳ `SET` କଲମ୍‌ଗୁଡ଼ିକୁ ଓଭରରାଇଟ୍ କରେ; `EXCLUDED` ଓ ଲକ୍ଷ୍ୟ ଟେବୁଲ୍‌ର କଲମ୍‌ଗୁଡ଼ିକ ଏକାସାଙ୍ଗେ ଏକ୍ସପ୍ରେସନ୍‌ରେ ଅଂଶ ନେଇପାରନ୍ତି। `anydb.on_conflict_defer_autoid` ସକ୍ରିୟ କଲେ ପ୍ରଥମେ ପ୍ରାଇମାରି କି ୟୁନିକ୍ ଇଣ୍ଡେକ୍ସର ସଂଘର୍ଷ ଯାଞ୍ଚ କରାଯାଏ, ତା'ପରେ AutoID ବଣ୍ଟନ କରାଯାଏ; ଲେଖିବା ବିଫଳ ହେଲେ ଶେଷ ଥର ବଣ୍ଟିତ AutoID ପଛକୁ ନେଇଆସାଯାଏ। ଏକେ କମାଣ୍ଡରେ ସମାନ ସଂଘର୍ଷ ଲକ୍ଷ୍ୟରେ ଦ୍ୱିତୀୟ ଥର ମେଳ ଖାଇଲେ `21000` ଫେରାଏ; `DO UPDATE`, `DO SELECT` ଏବଂ `MERGE` ପ୍ରତ୍ୟେକେ PostgreSQLର ମୂଳ ସୂଚନା ସହିତ ଆସେ।

## Tier-2 କ୍ଷମତା

`SessionHandle` ପ୍ଲାନର୍‌ରୁ ପୂର୍ବରୁ ବିସ୍ତାରିତ ଷ୍ଟେଟମେଣ୍ଟଗୁଡ଼ିକର ଏକ ସମୂହକୁ ପ୍ରକ୍ରିୟା କରେ:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ଏବଂ ପାରାମିଟର ବିହୀନ `SELECT func()`କୁ `anydb_plpgsql` ଦ୍ୱାରା କମ୍ପାଇଲ୍ ଓ ନିର୍ବାହ କରାଯାଏ। ବର୍ତ୍ତମାନର ହୋଷ୍ଟ କେବଳ କଣ୍ଟ୍ରୋଲ୍ ଫ୍ଲୋ, ଆସାଇନ୍‌ମେଣ୍ଟ, `RAISE` ଏବଂ ଏକ୍ସପ୍ରେସନ୍‌ଗୁଡ଼ିକ ନିର୍ବାହ କରେ; ଫଙ୍କସନ୍ ଶରୀର ଭିତରେ ଅନ୍ତର୍ନିହିତ SQL ଥିଲେ `0A000` ଫେରାଏ।
- `CREATE TRIGGER` / `DROP TRIGGER` `anydb_trigger`ର ଡିସ୍କ୍ରିପ୍ଟର୍‌ଗୁଡ଼ିକୁ ପଞ୍ଜୀକୃତ କରେ; `INSERT`/`UPDATE`/`DELETE`ର ପୂର୍ବ ଓ ପରେ ଇଭେଣ୍ଟ ଅନୁସାରେ ପ୍ରତ୍ୟେକେ ଥର ଷ୍ଟେଟମେଣ୍ଟ-ସ୍ତରୀୟ `BEFORE`/`AFTER` ଟ୍ରିଗ୍ଗର୍ ଚାଲେ। ସରଳ କ୍ୱେରି ଓ ବିସ୍ତାରିତ କ୍ୱେରି ପ୍ରୋଟୋକଲ୍ ଏକେ ଟ୍ରିଗର୍ ପଥ ଅନୁସରଣ କରେ; ରୋ-ସ୍ତରୀୟ ଓ transition table ଟ୍ରିଗର ପାଇଁ ଏବେ ମଧ୍ୟ ଏକ୍ଜିକ୍ୟୁଟର୍‌ର ରୋ ପାଇପ୍‌ଲାଇନ୍ ଆବଶ୍ୟକ।
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` `anydb_partition` କ୍ୟାଟାଲଗ୍ ସୃଷ୍ଟି କରେ, ଆଉ `partition_for(table, key)` ମେଳ ଖାଇଥିବା ଫିଜିକାଲ୍ ପାର୍ଟିସନ୍‌କୁ ଫେରାଏ।
- `to_tsvector(...) @@ to_tsquery(...)`କୁ ସିଧାସଳଖ `anydb_fts` ଦ୍ୱାରା ମୂଲ୍ୟାୟନ କରାଯାଏ; ପାରାମିଟରଗୁଡ଼ିକୁ ଶୀର୍ଷ-ସ୍ତରୀୟ କମା ଦ୍ୱାରା ବିଭକ୍ତ କରାଯାଏ, ଷ୍ଟ୍ରିଙ୍ଗ୍ ଭିତରର କମାଗୁଡ଼ିକୁ ବିଭକ୍ତ କରାଯାଏ ନାହିଁ। `LISTEN`/`UNLISTEN`/`NOTIFY`କୁ ଇଞ୍ଜିନ୍‌ର ସେସନ୍ ଲିସେନିଂ ଟେବୁଲ୍ ମାଧ୍ୟମରେ ବଣ୍ଟନ କରାଯାଏ, ଆଉ `take_notification_li()` ସେଗୁଡ଼ିକୁ ନେଇ ଡେଲିଭରି କରେ। `NOTIFY` କେବଳ ଟ୍ରାନ୍ଜାକ୍ସନ୍ କମିଟ୍ ହେଲେ ଡେଲିଭରି ହୁଏ; ରୋଲ୍‌ବ୍ୟାକ୍ କିମ୍ବା ଷ୍ଟେଟମେଣ୍ଟ ବିଫଳ ହେଲେ ସଂରକ୍ଷିତ ଆଇଟମ୍‌ଗୁଡ଼ିକ ବାଦ୍ ଦିଆଯାଏ। `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` ବ୍ୟବହାର କରି ରୋର ଦୃଶ୍ୟମାନତା ନିର୍ଣ୍ଣୟ କରେ।

## ଟପୋଲୋଜି ଓ ବନ୍ଦକରଣ

`new()` `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` ମାଧ୍ୟମରେ କୋର୍ ବାଛେ; `pin_cpu_li` ଶୂନ୍ୟ ନୁହେଁ ଥିଲେ `Placement::PinList` ବ୍ୟବହାର କରାଯାଏ। ପ୍ରତିବନ୍ଧିତ କଣ୍ଟେନର୍ CPU ବାଇଣ୍ଡିଂକୁ ଅସ୍ୱୀକାର କଲେ ବାଛିଥିବା କୋର୍‌କୁ ରଖାଯାଏ ଏବଂ ଥରେ ସ୍ପଷ୍ଟ ସତର୍କ ସୂଚନା ରେକର୍ଡ କରାଯାଏ।

`run_topology()` `hio::run_each` ବ୍ୟବହାର କରି ପ୍ରକୃତ `N + 1`ଟି ବାଇଣ୍ଡ୍‌ଡ୍ ଥ୍ରେଡ୍ ଆରମ୍ଭ କରେ: ପ୍ରତ୍ୟେକ ଥ୍ରେଡ୍ ଭିତରେ `pin_verify` କରାଯାଏ; Infra କୋର୍ ସମସ୍ତ ୱର୍କର୍ କୋର୍‌ର `CoreState` ସଂଗ୍ରହ କରେ, `ChangeWatcher`ରୁ ବିଭକ୍ତ ରିସିଭ୍ ଏଣ୍ଡପଏଣ୍ଟଗୁଡ଼ିକୁ ସମ୍ପୃକ୍ତ ୱର୍କର୍ କୋର୍‌କୁ ଦିଏ, ବିଲିଂ ସ୍ଲାଇସ୍‌ଗୁଡ଼ିକୁ ସଂହତ କରେ ଏବଂ ପ୍ରକୃତ କ୍ଲଷ୍ଟର୍‌ରେ GC ସେଫ୍‌ପଏଣ୍ଟକୁ ଆଗକୁ ବଢ଼ାଏ। ପ୍ରତ୍ୟେକ ୱର୍କର୍ କୋ ନିଜେ ଇଞ୍ଜିନ୍ ସ୍ଥାପନ କରି କଲର୍‌ଦ୍ୱାରା ପ୍ରଦାନ କରାଯାଇଥିବା ୱର୍କ ଲୁପ୍ ଚଳାଏ।

Infra କୋ କ୍ରମବଦ୍ଧ catalog CDC ପାଇପ୍‌ଲାଇନ୍, GC ସମନ୍ୱୟ ଓ ବିଲିଂ ସଂହତକରଣକୁ ଏକାଧିକାରେ ପରିଚାଳନା କରେ; ୱର୍କର୍ କୋର୍‌ଗୁଡ଼ିକ ମଧ୍ୟରେ ଲେଖନୀୟ ବିଜ୍ଞାପନ ସ୍ଥିତି ସେୟାର୍ କରାଯାଏ ନାହିଁ। `CdcPipeline` କମିଟ୍ ହୋଇଥିବା ପରିବର୍ତ୍ତନଗୁଡ଼ିକୁ ସଂହତ `InvalidationKey`ରେ ପ୍ରକ୍ଷେପ କରେ, ଆଉ `ChangeWatcher` କମିଟ୍ କ୍ରମ ଅନୁସାରେ ସେଗୁଡ଼ିକୁ ପ୍ରତ୍ୟେକ ୱର୍କର୍ କୋର୍‌ର catalog, ଟେନାଣ୍ଟ, AutoID ଓ ପାର୍ଟିସନ୍ ଇନ୍‌ଭାଲିଡେସନ୍ ପ୍ରୋସେସର୍‌କୁ ଡେଲିଭରି କରେ। ୱର୍କର୍ କୋର୍‌ର ରିଙ୍ଗ୍ କ୍ୟୁ ପୂର୍ଣ୍ଣ ହେଲେ ସେଗୁଡ଼ିକୁ ଏକଥରରେ ସମ୍ପୂର୍ଣ୍ଣ ଇନ୍‌ଭାଲିଡେସନ୍‌ରେ ମର୍ଜ କରାଯାଏ; ପୁନରୁଦ୍ଧାର ପରେ ପୁଣି ଡେଲିଭରି କରାଯାଏ, କୌଣସି ପ୍ୟାକେଟ୍ ନିରବରେ ହରାଯାଏ ନାହିଁ। ଏମ୍ବେଡେଡ୍ ସିଙ୍ଗଲ୍-ଥ୍ରେଡ୍ ଆସେମ୍ବ୍ଲି ଓ `run_topology` ଏକେ `ChangeWatcher` ଏଣ୍ଡପଏଣ୍ଟ ସେଟ୍ ବ୍ୟବହାର କରେ।

ସିଙ୍ଗଲଟନ୍ ସ୍ଲଟ୍ ଏକ ପ୍ରୋସେସ୍-ସ୍ତରୀୟ ଆଟମିକ୍ ମାର୍କର୍: ଏକେ ପ୍ରୋସେସ୍‌ରେ ଦ୍ୱିତୀୟ ଇନ୍‌ଷ୍ଟାନ୍ସ `Error::DuplicateInstance` ଫେରାଏ, ଆଉ ପ୍ରଥମ ଇନ୍‌ଷ୍ଟାନ୍ସ ଡିଷ୍ଟ୍ରକ୍ଟ ହେବା ପରେ ଏହା ମୁକ୍ତ ହୁଏ। `shutdown()` କାର୍ଯ୍ୟ ଗ୍ରହଣ ବନ୍ଦ କରେ ଏବଂ ଏହି ମାର୍କର୍‌କୁ ମୁକ୍ତ କରେ; କୌଣସି ଅବଶିଷ୍ଟ ହ୍ୟାଣ୍ଡଲ୍ ରହେ ନାହିଁ।
