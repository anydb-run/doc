# anydb_pg_repl

ਮਿਆਰੀ PostgreSQL 19 ਅਤੇ TiKV ਵਿਚਕਾਰ ਦੋ-ਦਿਸ਼ਾਵੀ ਤਾਰਕਿਕ ਪ੍ਰਤੀਕ੍ਰਿਤੀ।

ਬਾਹਰ-ਜਾਣ ਵਾਲੀ ਦਿਸ਼ਾ TiKV CDC ਨੂੰ `pgoutput` v1–v4 ਵਿੱਚ ਬਦਲਦੀ ਹੈ; ਬਿਨਾਂ ਕਿਸੇ ਬਦਲਾਅ ਵਾਲਾ PostgreSQL 19 ਸਟੈਂਡਬਾਈ ਸਿੱਧਾ `anydb` ਉੱਤੇ `CREATE SUBSCRIPTION` ਚਲਾ ਸਕਦਾ ਹੈ।

ਅੰਦਰ-ਆਉਣ ਵਾਲੀ ਦਿਸ਼ਾ ਮਿਆਰੀ ਮੁੱਖ ਡਾਟਾਬੇਸ ਤੋਂ ਡਾਟਾ ਲੈਂਦੀ ਹੈ, ਬਿਨਾਂ ਬਦਲੇ TOAST ਕਾਲਮਾਂ ਨੂੰ ਕਾਇਮ ਰੱਖਦੀ ਹੈ ਅਤੇ ਹਰ ਲਿਖਤ ਨੂੰ ਟੈਗ ਦਿੰਦੀ ਹੈ, ਤਾਂ ਜੋ ਬਾਹਰ-ਜਾਣ ਵਾਲਾ CDC ਉਸ ਲਿਖਤ ਨੂੰ ਮੁੜ ਮੁੱਖ ਡਾਟਾਬੇਸ ਵਿੱਚ ਨਾ ਭੇਜੇ।

## ਬਾਹਰ-ਜਾਣ ਵਾਲੀ ਦਿਸ਼ਾ

`LsnTsoCodec` ਇੱਕ TiKV ਕਮਿਟ ਟਾਈਮਸਟੈਂਪ ਨੂੰ ਤਿੰਨ PostgreSQL ਸਥਾਨਾਂ ਵਿੱਚ ਮੈਪ ਕਰਦਾ ਹੈ:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ਇਹ ਮੈਪਿੰਗ TSO ਦੇ ਹੇਠਲੇ 59 ਬਿੱਟਾਂ ਉੱਤੇ ਇੱਕ ਪੂਰਾ ਕ੍ਰਮ ਬਣਾਉਂਦੀ ਹੈ। ਸ਼ੁਰੂਆਤ ਵੇਲੇ `assert_commit_ts` ਉਸ ਟਾਈਮਸਟੈਂਪ ਨੂੰ ਰੱਦ ਕਰ ਦਿੰਦਾ ਹੈ ਜੋ ਵਿੰਡੋ ਤੋਂ ਬਾਹਰ ਹੋਵੇ।

`PrimaryKeepalive.wal_end` ਦਾ ਮੁੱਲ `(min_unflushed_commit_ts - 1) << 1` ਤੋਂ ਵੱਧ ਨਹੀਂ ਹੋ ਸਕਦਾ; ਹਾਰਟਬੀਟ ਉਨ੍ਹਾਂ ਲੈਣ-ਦੇਣਾਂ ਦੀ ਪੁਸ਼ਟੀ ਨਹੀਂ ਕਰੇਗੀ ਜੋ ਅਜੇ ਸਟੈਂਡਬਾਈ ਤੱਕ ਨਹੀਂ ਪਹੁੰਚੇ।

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ਅਤੇ `START_REPLICATION ... LOGICAL` ਨੂੰ ਸੰਭਾਲਦਾ ਹੈ। `systemid` ਲਈ `hash64(pd_cluster_id, keyspace_id)` ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ ਅਤੇ PD ਪਛਾਣਕਰਤਾ ਬਾਹਰ ਨਹੀਂ ਦਿੱਤਾ ਜਾਂਦਾ।

`START_REPLICATION` ਦੇ `streaming`, `two_phase` ਅਤੇ `messages` ਵਿਕਲਪ ਬਿਨਾਂ ਬਦਲੇ `StreamSetup` ਅਤੇ ਪਬਲਿਸ਼ਿੰਗ ਸਟ੍ਰੀਮ ਵਿੱਚ ਪਹੁੰਚਦੇ ਹਨ। `streaming` ਲਈ `proto_version` ਘੱਟੋ-ਘੱਟ 2, ਜਦਕਿ `two_phase` ਲਈ ਘੱਟੋ-ਘੱਟ 3 ਹੋਣਾ ਲਾਜ਼ਮੀ ਹੈ ਅਤੇ ਸਲਾਟ ਬਣਾਉਂਦੇ ਵੇਲੇ `two_phase` ਚਾਲੂ ਵੀ ਹੋਣਾ ਚਾਹੀਦਾ ਹੈ; ਨਹੀਂ ਤਾਂ ਪ੍ਰੋਟੋਕੋਲ ਤਰੁੱਟੀ ਵਾਪਸ ਆਉਂਦੀ ਹੈ।

ਸਲਾਟ ਦੀ ਸਥਿਤੀ `SYS_REPL_SLOT` ਵਿੱਚ ਲਿਖੀ ਜਾਂਦੀ ਹੈ ਅਤੇ ਲੀਜ਼ epoch ਵਿੱਚ ਲਗਾਤਾਰ ਵਾਧਾ ਹੁੰਦਾ ਹੈ। ਪ੍ਰਾਪਤ ਕਰਨਾ, ਪੁਸ਼ਟੀ ਕਰਨਾ ਅਤੇ ਜਾਰੀ ਕਰਨਾ—ਤਿੰਨੇ ਹੀ ਪੜ੍ਹੀਆਂ ਗਈਆਂ ਲਾਈਨਾਂ ਉੱਤੇ compare-and-put ਲਿਖਤਾਂ ਹਨ; ਦੋ ਵਰਕਰ ਇੱਕੋ epoch ਇੱਕੋ ਵੇਲੇ ਨਹੀਂ ਜਿੱਤ ਸਕਦੇ। ਪੁਰਾਣੇ ਵਰਕਰ ਨੂੰ `LeaseFenced` ਮਿਲੇਗਾ ਅਤੇ ਉਹ ਪਹਿਲਾਂ ਪੁਸ਼ਟੀ ਕੀਤੇ ਸਥਾਨ ਨੂੰ ਓਵਰਰਾਈਟ ਨਹੀਂ ਕਰੇਗਾ। ਹਰ `StandbyStatusUpdate` ਵਿੱਚ `confirmed_commit_ts - 1` ਨਾਲ PD ਦੇ `SetGCBarrier` ਨੂੰ ਕਾਲ ਕਰਕੇ GC Barrier ਲਗਾਇਆ ਜਾਂਦਾ ਹੈ; ਇਸਦੀ ਪਛਾਣ keyspace ਪ੍ਰੀਫਿਕਸ ਵਾਲਾ `anydb_ks{id}_slot_{id}` ਹੁੰਦੀ ਹੈ।

`SYS_REPL_SNAPSHOT` ਕਲਸਟਰ-ਪੱਧਰ `SNAPSHOT 'export' | 'use' | 'nothing'` ਦੇ ਰਿਕਾਰਡ ਸੰਭਾਲਦਾ ਹੈ; ਕਿਸੇ ਵੀ ਕੋਰ ਉੱਤੇ ਚੱਲ ਰਿਹਾ `tablesync` ਵਰਕਰ ਉਹੀ `snapshot_ts` ਪੜ੍ਹ ਸਕਦਾ ਹੈ। ਸਨੈਪਸ਼ਾਟ ਨਿਰਯਾਤ ਕਰਦੇ ਵੇਲੇ PD ਸਰਵਿਸ ਸੇਫ਼ਪੁਆਇੰਟ ਵੀ ਰਜਿਸਟਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਤਾਂ ਜੋ ਮੁੱਢਲਾ `COPY` ਪੂਰਾ ਹੋਣ ਤੋਂ ਪਹਿਲਾਂ ਉਸਨੂੰ GC ਵੱਲੋਂ ਹਟਾਇਆ ਨਾ ਜਾਵੇ।

## ਫ੍ਰੇਮ

`ResolvedHeap` ਡਾਟਾ ਸਟ੍ਰੀਮ ਅਤੇ `SYS_META_OBJ` / `SYS_DDL_JOB` ਈਵੈਂਟਾਂ ਨੂੰ `(commit_ts, start_ts)` ਅਨੁਸਾਰ ਮਿਲਾ ਕੇ ਇੱਕ ਕ੍ਰਮਬੱਧ ਲੜੀ ਬਣਾਉਂਦਾ ਹੈ।

- ਮੋਡ A ਵਿੱਚ `TRUNCATE` ਆਪਣੇ ਕਮਿਟ ਟਾਈਮਸਟੈਂਪ ਉੱਤੇ `Truncate ('T')` ਭੇਜਦਾ ਹੈ; ਇਸ ਵਿੱਚ ਸਟੇਟਮੈਂਟ ਦੇ `CASCADE` ਅਤੇ `RESTART IDENTITY` ਵਿਕਲਪਾਂ ਦੇ ਬਿੱਟ ਸ਼ਾਮਲ ਹੁੰਦੇ ਹਨ, ਪੁਰਾਣੇ ਸਕੋਪ ਨੂੰ ਰਿਟਾਇਰ ਕਰਕੇ ਰਜਿਸਟਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ `old_scope_id` ਦੀ ਦੇਰੀ ਨਾਲ ਹੋਣ ਵਾਲੀ ਡਿਲੀਟ ਕੀ ਨੂੰ ਬਲਾਕ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- ਵਿਸਤਾਰਿਤ ਕਿਸਮਾਂ (`i8..u128`, `vector`) ਨੂੰ ਉਸਨੂੰ ਰੈਫਰ ਕਰਨ ਵਾਲੀ ਪਹਿਲੀ `Relation ('R')` ਤੋਂ ਪਹਿਲਾਂ `Type ('Y')` ਭੇਜੀ ਜਾਂਦੀ ਹੈ।
- `Relation` ਸਿਰਫ਼ `0x01` ਪ੍ਰਾਇਮਰੀ ਕੀ ਫਲੈਗ ਸੈੱਟ ਕਰਦਾ ਹੈ; `NOT NULL` ਅਤੇ ਡਿਫਾਲਟ ਮੁੱਲ ਸਟੈਂਡਬਾਈ ਡਾਇਰੈਕਟਰੀ ਵੱਲੋਂ ਦਿੱਤੇ ਜਾਂਦੇ ਹਨ।
- ਕੋਲਡ ਮਿਸ ਹੋਏ `OldValue` ਨੂੰ `commit_ts - 1` ਉੱਤੇ ਮੁੜ ਖੋਜਿਆ ਜਾਂਦਾ ਹੈ; ਜੇ ਫਿਰ ਵੀ ਨਾ ਮਿਲੇ ਤਾਂ ਤਰੁੱਟੀ ਆਉਂਦੀ ਹੈ ਅਤੇ ਅਪਡੇਟ ਨੂੰ ਕਦੇ ਵੀ ਇੰਸਰਸ਼ਨ ਨਹੀਂ ਮੰਨਿਆ ਜਾਂਦਾ।
- v4 ਐਬੋਰਟ ਰਿਕਾਰਡ ਵਿੱਚ 24 ਬਾਈਟ ਦਾ `abort_lsn` / `abort_time` ਹੁੰਦਾ ਹੈ।
- ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਹਰ ਲਾਈਨ ਵੱਖਰੇ ਤੌਰ ਉੱਤੇ ਬਣਾਉਂਦਾ ਹੈ ਅਤੇ ਹਰ ਲਾਈਨ ਵਿਚਕਾਰ ਸੈਂਡ ਕਤਾਰ ਖਾਲੀ ਕਰ ਦਿੰਦਾ ਹੈ; ਇੱਕ ਸਟ੍ਰੀਮ ਵੱਧ ਤੋਂ ਵੱਧ 64 MiB (`ReplConfig::max_buffer_len`) ਬਫਰ ਕਰ ਸਕਦੀ ਹੈ।

## ਅੰਦਰ-ਆਉਣ ਵਾਲੀ ਦਿਸ਼ਾ

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` ਅਤੇ `verify-full` ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ।

`PgReplSubscriber` ਕ੍ਰਮਵਾਰ `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, ਮੁੱਢਲਾ `COPY` ਅਤੇ `START_REPLICATION ... (origin 'none', proto_version '4')` ਚਲਾਉਂਦਾ ਹੈ। `applied_lsn` ਡਿਸਕ ਉੱਤੇ ਲਿਖੇ ਗਏ ਆਖ਼ਰੀ ਕਮਿਟ ਸਥਾਨ ਨੂੰ ਦਰਸਾਉਂਦਾ ਹੈ; ਕਾਲ ਕਰਨ ਵਾਲਾ ਇਸਨੂੰ ਸਥਾਈ ਤੌਰ ਉੱਤੇ ਸੰਭਾਲ ਸਕਦਾ ਹੈ ਅਤੇ ਮੁੜ ਕਨੈਕਟ ਹੋਣ ਤੋਂ ਬਾਅਦ `resume_from` ਵਿੱਚ ਭੇਜ ਸਕਦਾ ਹੈ।

`InboundState` ਪ੍ਰਾਪਤ ਸੁਨੇਹਿਆਂ ਨੂੰ `InboundSink` ਉੱਤੇ ਲਾਗੂ ਕਰਦਾ ਹੈ। `Origin` ਨਵੀਨਤਮ ਅੱਪਸਟ੍ਰੀਮ ਸਰੋਤ ਸਥਾਨ ਰਿਕਾਰਡ ਕਰਕੇ ਉਸਨੂੰ ਕੰਜ਼ਿਊਮ ਕਰਦਾ ਹੈ; `Message` ਕੰਜ਼ਿਊਮ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਪਰ ਸਥਿਤੀ ਨਹੀਂ ਬਦਲਦੀ; `BeginPrepare` ਦੋ-ਪੜਾਅ ਵਾਲੀ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਸ਼ੁਰੂ ਕਰਦਾ ਹੈ ਅਤੇ `Prepare` ਬਾਅਦ ਵਿੱਚ `InboundSink::prepare` ਨੂੰ ਸੌਂਪ ਦਿੰਦਾ ਹੈ। `'u'` ਕਾਲਮ ਮਿਲਣ ’ਤੇ ਪਹਿਲਾਂ TiKV ਦੀ ਮੌਜੂਦਾ ਲਾਈਨ ਪੜ੍ਹੀ ਜਾਂਦੀ ਹੈ ਅਤੇ ਫਿਰ ਮੂਲ ਮੁੱਲ ਮੁੜ ਲਿਖਿਆ ਜਾਂਦਾ ਹੈ; `NULL` ਕਦੇ ਵੀ ਨਹੀਂ ਲਿਖਿਆ ਜਾਂਦਾ।

ਡਿਸਕ-ਲਿਖਤ ਹੁਕ ਵੇਲੇ `session_replication_role = replica` ਵੀ ਮਿਲਦਾ ਹੈ; ਇੰਜਣ ਹਰ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਉੱਤੇ `REPL_INBOUND_SOURCE = 1` ਟੈਗ ਲਗਾਉਂਦਾ ਹੈ, ਜੋ ਬਾਹਰ-ਜਾਣ ਵਾਲੇ `filter_loop` ਨਾਲ ਮਿਲ ਕੇ ਦੋ-ਦਿਸ਼ਾਵੀ ਜ਼ੀਰੋ-ਰਿਟਰਨ ਲੂਪ ਬਣਾਉਂਦਾ ਹੈ।

## ਬੈਕਐਂਡ ਸੀਮਾ

`ReplBackend` ਹੀ ਇੱਕਲਾ ਸਟੋਰੇਜ ਕਾਂਟ੍ਰੈਕਟ ਹੈ। ਡਿਪਲਾਇਮੈਂਟ ਪਰਤ keyspace ਕਲਾਇੰਟ, ਡਾਇਰੈਕਟਰੀ ਕੈਸ਼ ਅਤੇ PD ਕਲਾਇੰਟ ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਇਸਨੂੰ ਲਾਗੂ ਕਰਦੀ ਹੈ; `pg/repl` `pg/server` ਦੇ ਅਧੀਨ ਹੈ ਅਤੇ ਸਿਰਫ਼ `pg/spi` ਉੱਤੇ ਨਿਰਭਰ ਕਰਦਾ ਹੈ।

`PgReplService` `ReplHandlerSpi` ਨੂੰ ਲਾਗੂ ਕਰਦਾ ਹੈ; ਕਨੈਕਸ਼ਨ ਅਜੇ ਵੀ ਸਰਵਰ ਕੋਲ ਰਹਿੰਦਾ ਹੈ ਅਤੇ ਉਹ PostgreSQL 19 `tablesync` ਦੀਆਂ ਲੋੜਾਂ ਅਨੁਸਾਰ SQL ਅਤੇ ਨਕਲ ਨਿਰਦੇਸ਼ਾਂ ਨੂੰ ਮਿਲਾ ਕੇ ਰੂਟ ਕਰਦਾ ਹੈ।

## ਸੀਮਾਵਾਂ

- ਭੌਤਿਕ ਡੁਪਲਿਕੇਸ਼ਨ ਨਿਰਦੇਸ਼ਾਂ (`BASE_BACKUP`, `UPLOAD_MANIFEST`) ਨੂੰ ਰੱਦ ਕਰੋ।
- `REPLICA IDENTITY NOTHING` ਵਾਲੀਆਂ ਤਾਲਿਕਾਵਾਂ ਉੱਤੇ `DELETE` ਰੱਦ ਕੀਤਾ ਜਾਵੇਗਾ: `pgoutput` ਕੁੰਜੀ-ਟੁਪਲ ਨਹੀਂ ਦੇ ਸਕਦਾ।
- `prefer` ਪਹਿਲਾਂ TLS ਵਰਤਦਾ ਹੈ ਅਤੇ ਸਿਰਫ਼ ਸਰਵਰ ਦੁਆਰਾ ਅੱਪਗ੍ਰੇਡ ਰੱਦ ਕੀਤੇ ਜਾਣ ’ਤੇ ਖੁੱਲ੍ਹੇ ਟੈਕਸਟ ਵੱਲ ਵਾਪਸ ਆਉਂਦਾ ਹੈ; `allow` ਪਹਿਲਾਂ ਖੁੱਲ੍ਹਾ ਟੈਕਸਟ ਵਰਤਦਾ ਹੈ ਅਤੇ ਸਰਵਰ ਦੁਆਰਾ ਖੁੱਲ੍ਹਾ ਟੈਕਸਟ ਰੱਦ ਕੀਤੇ ਜਾਣ ’ਤੇ TLS ਨਾਲ ਮੁੜ ਕੋਸ਼ਿਸ਼ ਕਰਦਾ ਹੈ। ਪ੍ਰਮਾਣੀਕਰਨ ਅਸਫਲ ਹੋਣ ’ਤੇ ਮੁੜ ਕੋਸ਼ਿਸ਼ ਨਹੀਂ ਕੀਤੀ ਜਾਂਦੀ।
- ਇੰਜਣ ਅਤੇ ਬੈਕਐਂਡ ਨੂੰ ਵੱਖ ਕੀਤਾ ਗਿਆ ਹੈ; TiKV ਐਡੈਪਟਰ ਅਤੇ PostgreSQL 19 ਕੰਟੇਨਰ ਦਾ ਸਿਰੇ-ਤੋਂ-ਸਿਰੇ ਟੈਸਟ ਡਿਪਲਾਇਮੈਂਟ ਅਤੇ ਇੰਟੀਗ੍ਰੇਸ਼ਨ ਪਰਤ ਦਾ ਹਿੱਸਾ ਹੈ।
