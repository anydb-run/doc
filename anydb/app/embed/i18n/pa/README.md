# anydb

`anydb` anydb ਦਾ ਇੱਕ embedded engine crate ਹੈ: ਇਹ ਪ੍ਰਕਿਰਿਆ ਦੇ ਅੰਦਰ «ਇੱਕ Infra/CDC/GC ਕੋਰ + N SQL ਵਰਕਰ ਕੋਰ» ਤਿਆਰ ਕਰਦਾ ਹੈ, catalog, executor ਅਤੇ TiKV client ਨੂੰ ਸਿੱਧਾ ਕਾਲ ਕਰਦਾ ਹੈ ਅਤੇ PostgreSQL Wire encoding/decoding ਨੂੰ ਛੱਡ ਦਿੰਦਾ ਹੈ।

ਇਹ ਦੋ ਕਿਸਮਾਂ ਦੀਆਂ ਸਮੱਸਿਆਵਾਂ ਹੱਲ ਕਰਦਾ ਹੈ:

- ਜਦੋਂ application ਜਾਂ testing ਨੂੰ ਇੱਕੋ ਪ੍ਰਕਿਰਿਆ ਵਿੱਚ ਅਸਲ multi-tenant SQL engine ਚਲਾਉਣ ਦੀ ਲੋੜ ਹੋਵੇ, ਬਿਨਾਂ network ਅਤੇ protocol overhead ਪਾਏ;
- daemon `anydbd` ਨੂੰ ਇੱਕ reusable runtime base ਦੀ ਲੋੜ ਹੁੰਦੀ ਹੈ: core selection, binding, cross-core invalidation broadcast, billing aggregation ਅਤੇ graceful shutdown — ਸਭ ਇੱਥੇ ਕੇਂਦਰੀਕ੍ਰਿਤ ਹੁੰਦੇ ਹਨ।

## ਤੇਜ਼ ਸ਼ੁਰੂਆਤ

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ਇੱਕ ਹੋਰ Infra ਕੋਰ ਜੋੜੋ, ਕੁੱਲ 3 ਕੋਰ
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ਦਾ ਮੌਜੂਦਾ thread ਵਿੱਚ ਸਿਰਫ਼ ਇੱਕ instance slot ਹੁੰਦਾ ਹੈ। ਦੁਬਾਰਾ ਬਣਾਉਣ `Error::DuplicateInstance` ਵਾਪਸ ਕਰੇਗਾ; ਪਹਿਲੇ instance ਦਾ destruct ਹੋਣ ਤੋਂ ਬਾਅਦ ਨਵਾਂ instance ਮੁੜ ਬਣਾਇਆ ਜਾ ਸਕਦਾ ਹੈ।

## ਮੁੱਖ ਕਿਸਮਾਂ

- `AnyDbInstance`: ਇਸ ਵਿੱਚ ਇੱਕ Infra ਕੋਰ ਅਤੇ `worker_core_cnt` ਵਰਕਰ ਕੋਰ ਹੁੰਦੇ ਹਨ; ਇਹ core selection, ਕ੍ਰਮਬੱਧ CDC invalidation broadcast, billing ਅਤੇ control queue ਲਈ ਜ਼ਿੰਮੇਵਾਰ ਹੈ।
- `SessionHandle`: ਇੱਕ `!Send` embedded SQL handle, ਜੋ ਮੌਜੂਦਾ reactor ਨਾਲ bound ਹੁੰਦਾ ਹੈ। Statements `anydb_parser -> anydb_plan -> anydb_exec` ਰਾਹੀਂ execute ਹੁੰਦੇ ਹਨ; virtual tables `anydb_sysview` ਦੁਆਰਾ ਸੰਜਾਈਆਂ ਜਾਂਦੀਆਂ ਹਨ, `EXPLAIN` ਨੂੰ `anydb_gen` ਰਾਹੀਂ render ਕੀਤਾ ਜਾਂਦਾ ਹੈ; multi-table JOIN, `WHERE`, aggregation, window functions, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicit transactions ਅਤੇ extended protocol parameters ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।
- `PgTenantAuth`: `TenantPlane` ਉੱਤੇ ਆਧਾਰਿਤ login parsing ਅਤੇ connection admission; TLS SNI, `tenant` parameter, `user@tenant` ਅਤੇ default tenant ਦੇ ਕ੍ਰਮ ਅਨੁਸਾਰ route ਕਰਦਾ ਹੈ, ਅਤੇ `SYS_CONN_LEASE` ਰਾਹੀਂ tenant/database/role ਦੇ ਤਿੰਨ ਪੱਧਰਾਂ ਉੱਤੇ connection count upper bound ਲਾਗੂ ਕਰਦਾ ਹੈ।
- `EmbedSqlSession`: `SqlSessionSpi` ਨੂੰ implement ਕਰਦਾ ਹੈ, ਤਾਂ ਜੋ `pg/server` PG Wire connection ਉੱਤੇ ਇਸਨੂੰ ਸਿੱਧਾ drive ਕਰ ਸਕੇ।
- `EmbedReplBackend`: `pg/repl` ਦੇ `ReplBackend` ਨੂੰ implement ਕਰਦਾ ਹੈ; slots ਅਤੇ snapshot watermarks ਨੂੰ optimistic Percolator transactions ਰਾਹੀਂ atomic compare-and-put ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਅਤੇ change stream ਇੱਕੋ keyspace ਦੇ CDC ਤੋਂ ਆਉਂਦਾ ਹੈ।
- `UsageFlushMsg`: `Copy` billing slice, ਜੋ `hio::chan` ਰਾਹੀਂ worker core ਤੋਂ Infra core ਵੱਲ ਭੇਜੀ ਜਾਂਦੀ ਹੈ।

## Feature gating

`pg` feature ਪੂਰੀ SQL execution chain, Tier-2, full-text search ਅਤੇ partitioning capabilities ਨੂੰ enable ਕਰਦਾ ਹੈ, ਅਤੇ `sql/*`, `anydb_fts`, `anydb_partition` ਆਦਿ dependencies ਨੂੰ pull ਕਰਦਾ ਹੈ; `mariadb`, `oracle` ਅਤੇ `valkey` ਇਸ ਵੇਲੇ ਸਿਰਫ਼ ਆਪਣੇ-ਆਪਣੇ `EngineModuleSpi` descriptors register ਕਰਦੇ ਹਨ, SQL stack ਨਹੀਂ ਲਿਆਉਂਦੇ।

ਜੇ ਸਿਰਫ਼ non-PostgreSQL engine ਦੀ ਲੋੜ ਹੋਵੇ, ਤਾਂ `--no-default-features --features valkey` (ਜਾਂ `mariadb`, `oracle`) ਵਰਤੋ: embedding layer ਸਿਰਫ਼ configuration, module descriptors, runtime metrics ਅਤੇ billing slices expose ਕਰਦਾ ਹੈ; `AnyDbInstance`, `EmbedSqlSession` ਆਦਿ SQL ਕਿਸਮਾਂ compilation ਵਿੱਚ ਸ਼ਾਮਲ ਨਹੀਂ ਹੁੰਦੀਆਂ।

## Configuration

`AnyDbConfig` keyspace, core selection, work_mem, TiKV 9 tuning, gRPC compression, AutoID caching, TLS, billing flush ਅਤੇ cold-layer placeholder ਨੂੰ override ਕਰਦਾ ਹੈ। ਜੇ `pd_endpoint_li` empty ਹੋਵੇ, ਤਾਂ in-process deterministic mock cluster ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ; ਜੇ non-empty ਹੋਵੇ, ਤਾਂ PD ਨਾਲ connect ਕਰਕੇ keyspace parse ਜਾਂ create ਕੀਤਾ ਜਾਂਦਾ ਹੈ, stores discover ਕੀਤੇ ਜਾਂਦੇ ਹਨ ਅਤੇ ਅਸਲ TiKV client ਬਣਾਇਆ ਜਾਂਦਾ ਹੈ।

`tls_mode_explicit` ਦਰਜ ਕਰਦਾ ਹੈ ਕਿ mode operator ਦੁਆਰਾ explicit ਤੌਰ ’ਤੇ ਦਿੱਤਾ ਗਿਆ ਸੀ ਜਾਂ ਨਹੀਂ: ਸਿਰਫ਼ inferred mode ਹੀ certificates ਪੂਰੇ ਹੋਣ ’ਤੇ `allow` ਵਿੱਚ upgrade ਹੁੰਦਾ ਹੈ; explicit `disabled` ਬਦਲਿਆ ਨਹੀਂ ਜਾਂਦਾ। `auto_create_keyspace` ਨਿਰਧਾਰਤ ਕਰਦਾ ਹੈ ਕਿ keyspace ਮੌਜੂਦ ਨਾ ਹੋਣ ’ਤੇ ਉਸਨੂੰ create ਕੀਤਾ ਜਾਵੇ ਜਾਂ ਨਹੀਂ।

ਮੁੱਖ constraints:

- `default_tenant_timeout` ਸਿਰਫ਼ `CREATE TENANT` ਦੇ creation phase ਲਈ template ਹੈ; default `0` ਦਾ ਅਰਥ ਹੈ ਕੋਈ limit ਨਹੀਂ। Runtime ਵਿੱਚ ਕੋਈ global hard timeout upper bound ਨਹੀਂ ਹੁੰਦਾ।
- Session timeout tenant, database, role ਅਤੇ session ਦੇ ਚਾਰ ਪੱਧਰਾਂ ਵਿੱਚੋਂ non-zero minimum ਲੈਂਦਾ ਹੈ; `SET ... = 0` ਜਾਂ ਬਹੁਤ ਵੱਡਾ value ਵੀ ਉੱਪਰਲੇ non-zero upper bound ਨੂੰ ਪਾਰ ਨਹੀਂ ਕਰ ਸਕਦਾ।
- `autoid` ਦੇ default values ਹਨ `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` ਅਤੇ `max_step_i32 = 4096`।
- `cold_store` ਦਾ default `None` ਹੈ।

## ਕਥਨ ਚਲਾਉਣ ਦੇ ਅਰਥ

- ਇੱਕ `SimpleQuery` ਵਿੱਚ ਕਈ statements ਹੋ ਸਕਦੇ ਹਨ: `execute_simple` parser ਦੁਆਰਾ ਦਿੱਤੇ statement boundaries ਅਨੁਸਾਰ ਇੱਕ-ਇੱਕ ਕਰਕੇ execute ਕਰਦਾ ਹੈ, ਹਰ statement ਦਾ output ਵਾਪਸ ਕਰਦਾ ਹੈ ਅਤੇ ਪਹਿਲੀ failure ’ਤੇ ਰੁਕ ਜਾਂਦਾ ਹੈ। Explicit transaction ਵਿੱਚ failure ਮੌਜੂਦਾ transaction ਨੂੰ rollback ਕਰਕੇ `Failed` state ਵਿੱਚ ਲੈ ਜਾਂਦੀ ਹੈ। `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ਮੌਜੂਦਾ transaction ਅੰਦਰ savepoint depth ਨੂੰ maintain ਕਰਦੇ ਹਨ; transaction ਤੋਂ ਬਾਹਰ ਵਰਤਣ `25P01` ਵਾਪਸ ਕਰਦਾ ਹੈ। `BEGIN ISOLATION LEVEL ...` requested isolation level ਅਨੁਸਾਰ transaction ਸ਼ੁਰੂ ਕਰਦਾ ਹੈ; serializable transaction ਦੇ write skew ਨੂੰ commit ਵੇਲੇ predicate validation ਰਾਹੀਂ reject ਕਰਕੇ `40001` ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- Pending portal ਪਹਿਲੀ `Execute` ਵੇਲੇ ਸਾਰੀਆਂ rows ਨੂੰ materialize ਕਰਕੇ cache ਕਰਦਾ ਹੈ; ਬਾਅਦ ਦੀਆਂ `Execute` calls ਸਿਰਫ਼ offset-based slicing ਕਰਦੀਆਂ ਹਨ ਅਤੇ DML ਨੂੰ ਮੁੜ execute ਨਹੀਂ ਕਰਦੀਆਂ। Timeout binding ਤੋਂ ਪਹਿਲਾਂ check ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- Data-modifying CTE ਪਹਿਲਾਂ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` execute ਕਰਦਾ ਹੈ, returned rows ਨੂੰ `VALUES` relation ਵਜੋਂ materialize ਕਰਦਾ ਹੈ, ਫਿਰ main statement execute ਕਰਦਾ ਹੈ; `RETURNING` ਤੋਂ ਬਿਨਾਂ modifying CTE ਦਾ ਸਮਰਥਨ ਨਹੀਂ ਹੈ। Implicit transaction ਵਿੱਚ ਪੂਰਾ statement ਇੱਕੋ transaction ਅੰਦਰ commit ਹੁੰਦਾ ਹੈ।
- SQL ਕਰਸਰ `DECLARE ... CURSOR FOR` ਰਾਹੀਂ ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ ਦੇ ਅੰਦਰ ਭੌਤਿਕ ਰੂਪ ਲੈਂਦਾ ਹੈ; `FETCH`/`MOVE` `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ਅਤੇ `BACKWARD` ਦਾ ਸਮਰਥਨ ਕਰਦੇ ਹਨ, ਅਤੇ `CLOSE` ਇੱਕ ਜਾਂ ਸਾਰੇ ਕਰਸਰ ਬੰਦ ਕਰਦਾ ਹੈ; ਕਮਿਟ ਜਾਂ ਰੋਲਬੈਕ ਦੌਰਾਨ `WITH HOLD` ਬਿਨਾਂ ਕਰਸਰ ਬੰਦ ਕੀਤੇ ਜਾਂਦੇ ਹਨ, ਅਤੇ `WITH HOLD` `0A000` ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `now()` ਅਤੇ `current_timestamp` ਵਰਗੇ ਸਟੇਟਮੈਂਟ ਟਾਈਮ, ਇੱਕੋ ਸਟੇਟਮੈਂਟ ਦੀਆਂ ਸਾਰੀਆਂ ਲਾਈਨਾਂ ਅਤੇ ਐਕਸਪ੍ਰੈਸ਼ਨਾਂ ਵਿਚਕਾਰ ਇੱਕੋ ਜਿਹੇ ਰਹਿੰਦੇ ਹਨ।
- `RETURNING` ਤੋਂ ਬਿਨਾਂ DML ਅਸਲ ਪ੍ਰਭਾਵਿਤ ਲਾਈਨਾਂ ਦੇ ਅਨੁਸਾਰ `INSERT 0 N`, `UPDATE N`, ਅਤੇ `DELETE N` ਜਨਰੇਟ ਕਰਦਾ ਹੈ।
- `ON CONFLICT DO UPDATE` ਟੱਕਰ ਵਾਲੀ ਲਾਈਨ ਤੋਂ ਸ਼ੁਰੂ ਹੋ ਕੇ ਸਿਰਫ਼ `SET` ਕਾਲਮਾਂ ਨੂੰ ਹੀ ਓਵਰਰਾਈਟ ਕਰਦਾ ਹੈ; `EXCLUDED` ਅਤੇ ਟਾਰਗੇਟ ਟੇਬਲ ਦੇ ਕਾਲਮ ਦੋਵੇਂ ਐਕਸਪ੍ਰੈਸ਼ਨ ਵਿੱਚ ਇਕੱਠੇ ਹਿੱਸਾ ਲੈ ਸਕਦੇ ਹਨ। `anydb.on_conflict_defer_autoid` ਚਾਲੂ ਕਰਨ 'ਤੇ, ਪਹਿਲਾਂ ਪ੍ਰਾਇਮਰੀ ਕੀ ਅਤੇ ਯੂਨੀਕ ਇੰਡੈਕਸ ਟੱਕਰਾਂ ਦੀ ਪੜਤਾਲ ਕੀਤੀ ਜਾਂਦੀ ਹੈ, ਫਿਰ AutoID ਅਲਾਟ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਲਿਖਣ ਵਿੱਚ ਅਸਫਲਤਾ ਹੋਣ 'ਤੇ ਆਖਰੀ ਅਲਾਟਮੈਂਟ ਰਿਵਾਈਂਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। ਇੱਕੋ ਕਮਾਂਡ ਵਿੱਚ ਉਸੇ ਟੱਕਰ ਟਾਰਗੇਟ ਨਾਲ ਦੂਜੀ ਵਾਰ ਮੇਲ ਖਾਣ 'ਤੇ `21000` ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਅਤੇ `DO UPDATE`, `DO SELECT`, ਤੇ `MERGE` ਹਰੇਕ PostgreSQL ਦੀ ਮੂਲ ਸੁਝਾਅ ਸੁਨੇਹਾ ਲੈ ਕੇ ਆਉਂਦੇ ਹਨ।

## Tier-2 ਸਮਰੱਥਾਵਾਂ

`SessionHandle` ਪਲੈਨਰ ਤੋਂ ਪਹਿਲਾਂ ਵਿਸਥਾਰਿਤ ਸਟੇਟਮੈਂਟਾਂ ਦਾ ਇੱਕ ਸਮੂਹ ਸੰਭਾਲਦਾ ਹੈ:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ਅਤੇ ਬਿਨਾਂ ਪੈਰਾਮੀਟਰ ਵਾਲੇ `SELECT func()` ਨੂੰ `anydb_plpgsql` ਕੰਪਾਈਲ ਅਤੇ ਚਲਾਉਂਦਾ ਹੈ। ਮੌਜੂਦਾ ਹੋਸਟ ਸਿਰਫ਼ ਕੰਟਰੋਲ ਫਲੋ, ਅਸਾਈਨਮੈਂਟ, `RAISE` ਅਤੇ ਐਕਸਪ੍ਰੈਸ਼ਨ ਚਲਾਉਂਦਾ ਹੈ; ਫੰਕਸ਼ਨ ਬਾਡੀ ਵਿੱਚ ਅੰਦਰੂਨੀ SQL `0A000` ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `CREATE TRIGGER` / `DROP TRIGGER` `anydb_trigger` ਦੇ ਡਿਸਕ੍ਰਿਪਟਰ ਰਜਿਸਟਰ ਕਰਦੇ ਹਨ; `INSERT`/`UPDATE`/`DELETE` ਤੋਂ ਪਹਿਲਾਂ ਅਤੇ ਬਾਅਦ ਵਿੱਚ ਘਟਨਾ ਅਨੁਸਾਰ ਇੱਕ-ਇੱਕ ਵਾਰ ਸਟੇਟਮੈਂਟ-ਪੱਧਰੀ `BEFORE`/`AFTER` ਟ੍ਰਿਗਰ ਚਾਲੂ ਹੁੰਦੇ ਹਨ; ਸਧਾਰਨ ਕਵੇਰੀ ਅਤੇ ਵਿਸਥਾਰਿਤ ਕਵੇਰੀ ਪ੍ਰੋਟੋਕੋਲ ਦੋਵੇਂ ਇੱਕੋ ਟ੍ਰਿਗਰ ਪਾਥ ਤੋਂ ਲੰਘਦੇ ਹਨ, ਜਦਕਿ ਲਾਈਨ-ਪੱਧਰੀ ਅਤੇ transition table ਟ੍ਰਿਗਰਾਂ ਲਈ ਅਜੇ ਵੀ ਐਕਜ਼ੀਕਿਊਟਰ ਲਾਈਨ ਪਾਈਪਲਾਈਨ ਲੋੜੀਂਦੀ ਹੈ।
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` `anydb_partition` ਡਾਇਰੈਕਟਰੀ ਬਣਾਉਂਦਾ ਹੈ, ਅਤੇ `partition_for(table, key)` ਮੇਲ ਖਾਂਦੀ ਭੌਤਿਕ ਪਾਰਟੀਸ਼ਨ ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `to_tsvector(...) @@ to_tsquery(...)` ਸਿੱਧਾ `anydb_fts` ਦੁਆਰਾ ਮੁਲਾਂਕਿਤ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਪੈਰਾਮੀਟਰਾਂ ਨੂੰ ਟਾਪ-ਲੇਵਲ ਕੋਮਾ ਅਨੁਸਾਰ ਵੰਡਿਆ ਜਾਂਦਾ ਹੈ, ਪਰ ਸਟ੍ਰਿੰਗ ਦੇ ਅੰਦਰਲੇ ਕੋਮਾ ਨਹੀਂ ਵੱਖ ਹੁੰਦੇ। `LISTEN`/`UNLISTEN`/`NOTIFY` ਇੰਜਣ ਦੇ ਅੰਦਰੂਨੀ ਸੈਸ਼ਨ ਲਿਸਨਿੰਗ ਟੇਬਲ ਰਾਹੀਂ ਵੰਡੇ ਜਾਂਦੇ ਹਨ, ਅਤੇ `take_notification_li()` ਉਨ੍ਹਾਂ ਨੂੰ ਕੱਢ ਕੇ ਡਿਲੀਵਰ ਕਰਦਾ ਹੈ। `NOTIFY` ਸਿਰਫ਼ ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ ਕਮਿਟ ਕਰਨ 'ਤੇ ਡਿਲੀਵਰ ਹੁੰਦਾ ਹੈ; ਰੋਲਬੈਕ ਜਾਂ ਸਟੇਟਮੈਂਟ ਅਸਫਲਤਾ 'ਤੇ ਟੈਂਪਰਰੀ ਸਟੋਰ ਕੀਤੇ ਆਈਟਮ ਰੱਦ ਕਰ ਦਿੱਤੇ ਜਾਂਦੇ ਹਨ। `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਲਾਈਨਾਂ ਦੀ ਦਿਸ਼ਣੀਯੋਗਤਾ ਨਿਰਧਾਰਤ ਕਰਦਾ ਹੈ।

## ਟੋਪੋਲੋਜੀ ਅਤੇ ਸ਼ਟਾਡਾਊਨ

`new()` `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` ਰਾਹੀਂ ਕੋਰ ਚੁਣਦਾ ਹੈ; ਜੇ `pin_cpu_li` ਖਾਲੀ ਨਹੀਂ ਹੈ, ਤਾਂ `Placement::PinList` ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ। ਪਾਬੰਦੀ ਵਾਲੇ ਕੰਟੇਨਰ ਦੁਆਰਾ CPU ਬਾਈਂਡਿੰਗ ਇਨਕਾਰ ਕੀਤੇ ਜਾਣ 'ਤੇ ਚੁਣਿਆ ਗਿਆ ਕੋਰ ਬਰਕਰਾਰ ਰਹਿੰਦਾ ਹੈ ਅਤੇ ਇੱਕ ਸਪਸ਼ਟ ਚੇਤਾਵਨੀ ਰਿਕਾਰਡ ਕੀਤੀ ਜਾਂਦੀ ਹੈ।

`run_topology()` `hio::run_each` ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਅਸਲੀ `N + 1` ਬਾਈਂਡ ਕੀਤੇ ਥ੍ਰੈੱਡ ਸ਼ੁਰੂ ਕਰਦਾ ਹੈ: ਹਰ ਥ੍ਰੈੱਡ ਦੇ ਅੰਦਰ `pin_verify` ਕਾਲ ਕੀਤੀ ਜਾਂਦੀ ਹੈ, Infra ਕੋਰ ਹਰ ਵਰਕ ਕੋਰ ਦਾ `CoreState` ਇਕੱਠਾ ਕਰਦਾ ਹੈ, `ChangeWatcher` ਵੱਲੋਂ ਵੱਖ ਕੀਤੇ ਰਿਸੀਵਰ ਐਂਡਪੁਆਇੰਟ ਸੰਬੰਧਿਤ ਵਰਕ ਕੋਰਾਂ ਨੂੰ ਸੌਂਪਦਾ ਹੈ, ਬਿਲਿੰਗ ਸਲਾਈਸਾਂ ਨੂੰ ਸੰਘਣਾ ਕਰਦਾ ਹੈ, ਅਤੇ ਅਸਲ ਕਲਸਟਰ ਉੱਤੇ GC ਸੇਫ਼ਟੀ ਪੁਆਇੰਟ ਅੱਗੇ ਵਧਾਉਂਦਾ ਹੈ। ਹਰ ਵਰਕ ਕੋਰ ਆਪਣਾ ਇੰਜਣ ਸਥਾਪਿਤ ਕਰਕੇ ਕਾਲਰ ਵੱਲੋਂ ਦਿੱਤੇ ਵਰਕ ਲੂਪ ਨੂੰ ਚਲਾਉਂਦਾ ਹੈ।

Infra ਕੋਰ ਕ੍ਰਮਬੱਧ catalog CDC ਪਾਈਪਲਾਈਨ, GC ਸਮਨੁਕੂਲਤਾ ਅਤੇ ਬਿਲਿੰਗ ਸੰਘਣੀਕਰਨ ਨੂੰ ਵਿਸ਼ੇਸ਼ ਤੌਰ 'ਤੇ ਸੰਭਾਲਦਾ ਹੈ; ਵਰਕ ਕੋਰ ਇੱਕ-ਦੂਜੇ ਦੇ ਵਿੱਚ ਲਿਖਣਯੋਗ ਬਿਜ਼ਨਸ ਸਟੇਟ ਸਾਂਝਾ ਨਹੀਂ ਕਰਦੇ। `CdcPipeline` ਕਮਿਟ ਹੋਏ ਬਦਲਾਅਾਂ ਨੂੰ ਸੰਘਣੇ `InvalidationKey` ਵਿੱਚ ਪ੍ਰੋਜੈਕਟ ਕਰਦਾ ਹੈ, ਅਤੇ `ChangeWatcher` ਕਮਿਟ ਕ੍ਰਮ ਅਨੁਸਾਰ ਉਨ੍ਹਾਂ ਨੂੰ ਹਰ ਵਰਕ ਕੋਰ ਦੇ catalog, ਟੈਨੈਂਟ, AutoID ਅਤੇ ਪਾਰਟੀਸ਼ਨ ਇਨਵੈਲਿਡੇਸ਼ਨ ਪ੍ਰੋਸੈਸਰਾਂ ਤੱਕ ਪਹੁੰਚਾਉਂਦਾ ਹੈ। ਵਰਕ ਕੋਰ ਦੀ ਰਿੰਗ ਕਤਾਰ ਭਰ ਜਾਣ 'ਤੇ ਉਨ੍ਹਾਂ ਨੂੰ ਇੱਕ ਪੂਰੀ ਇਨਵੈਲਿਡੇਸ਼ਨ ਵਿੱਚ ਮਿਲਾ ਦਿੱਤਾ ਜਾਂਦਾ ਹੈ; ਰਿਕਵਰੀ ਤੋਂ ਬਾਅਦ ਉਨ੍ਹਾਂ ਨੂੰ ਮੁੱਢ ਮੁੜ ਡਿਲੀਵਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ ਪੈਕੇਟ ਚੁੱਪਚਾਪ ਨਹੀਂ ਗੁਆਏ ਜਾਂਦੇ। ਇੰਬੈਡਿਡ ਸਿੰਗਲ-ਥ੍ਰੈੱਡ ਅਸੈਂਬਲੀ ਅਤੇ `run_topology` ਇੱਕੋ `ChangeWatcher` ਐਂਡਪੁਆਇੰਟ ਸੈੱਟ ਵਰਤਦੇ ਹਨ।

ਸਿੰਗਲਟਨ ਸਲਾਟ ਪ੍ਰੋਸੈਸ-ਪੱਧਰੀ ਐਟਾਮਿਕ ਨਿਸ਼ਾਨ ਹੈ: ਇੱਕੋ ਪ੍ਰੋਸੈਸ ਦਾ ਦੂਜਾ ਇੰਸਟੈਂਸ `Error::DuplicateInstance` ਵਾਪਸ ਕਰਦਾ ਹੈ, ਅਤੇ ਪਹਿਲੇ ਇੰਸਟੈਂਸ ਦੇ ਡਿਸਟ੍ਰਕਟ ਹੋਣ 'ਤੇ ਨਿਸ਼ਾਨ ਰਿਲੀਜ਼ ਹੋ ਜਾਂਦਾ ਹੈ। `shutdown()` ਕੰਮ ਪ੍ਰਾਪਤ ਕਰਨਾ ਬੰਦ ਕਰਦਾ ਹੈ ਅਤੇ ਇਸ ਨਿਸ਼ਾਨ ਨੂੰ ਰਿਲੀਜ਼ ਕਰਦਾ ਹੈ; ਕੋਈ ਬਚਿਆ ਹੋਇਆ ਹੈਂਡਲ ਨਹੀਂ ਪੈਦਾ ਹੁੰਦਾ।
