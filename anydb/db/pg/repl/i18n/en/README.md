# anydb_pg_repl

Bidirectional logical replication between standard PostgreSQL 19 and TiKV.

The outbound direction converts TiKV CDC into `pgoutput` v1–v4; an unmodified PostgreSQL 19 replica can run `CREATE SUBSCRIPTION` against `anydb` directly.

The inbound direction consumes a standard primary, preserves unchanged TOAST columns, and tags every write to prevent outbound CDC from bouncing writes back to the primary.

## Outbound

`LsnTsoCodec` maps a TiKV commit timestamp to three PostgreSQL positions:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

The mapping forms a total order over the low 59 bits of the TSO. At startup, `assert_commit_ts` rejects timestamps outside the window.

`PrimaryKeepalive.wal_end` does not exceed `(min_unflushed_commit_ts - 1) << 1`; heartbeats never acknowledge transactions not yet delivered to the replica.

`ReplHandlerSpi` handles `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, and `START_REPLICATION ... LOGICAL`. `systemid` is set to `hash64(pd_cluster_id, keyspace_id)`, not exposing the PD identity.

The `streaming`, `two_phase`, and `messages` options on `START_REPLICATION` pass through verbatim into `StreamSetup` and the publish stream. `streaming` requires `proto_version` ≥ 2; `two_phase` requires ≥ 3 and that `two_phase` was enabled at slot creation, otherwise a protocol error is returned.

Slot state is written to `SYS_REPL_SLOT`; the lease epoch increases monotonically. Acquisition, acknowledgment, and release are all compare-and-put writes against the previously read row, so two workers can never win the same epoch simultaneously; a stale worker receives `LeaseFenced` and will not overwrite an already-acknowledged position. Each `StandbyStatusUpdate` calls PD `SetGCBarrier` with `confirmed_commit_ts - 1` to install a GC barrier, identified by the keyspace-prefixed `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` stores cluster-level records of `SNAPSHOT 'export' | 'use' | 'nothing'`, so that the `tablesync` worker on any core can read the same `snapshot_ts`. When exporting a snapshot, a PD service safe point is also registered to prevent the initial `COPY` from being GC-reclaimed before it completes.

## Frame

`ResolvedHeap` merges data streams with `SYS_META_OBJ` / `SYS_DDL_JOB` events into a single sequence ordered by `(commit_ts, start_ts)`.

- Mode A's `TRUNCATE` emits `Truncate ('T')` at its own commit timestamp, carrying the statement's `CASCADE` and `RESTART IDENTITY` option bits, registers retired old scopes, and suppresses the deferred-deletion key for `old_scope_id`.
- Extension types (`i8..u128`, `vector`) send `Type ('Y')` before the first `Relation ('R')` that references them.
- `Relation` sets only the `0x01` primary-key flag; `NOT NULL` and default values are provided by the replica catalog.
- A cold-miss `OldValue` is looked up at `commit_ts - 1`; if it is still missing, an error is raised—updates are never treated as inserts.
- v4 abort records carry 24 bytes of `abort_lsn` / `abort_time`.
- Transactions are emitted row by row; the send queue is flushed between rows, and a single stream buffers at most 64 MiB (`ReplConfig::max_buffer_len`).

## Inbound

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

`SslMode` accepts `disable`, `allow`, `prefer`, `require`, `verify-ca`, and `verify-full`.

`PgReplSubscriber` sequentially executes `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, the initial `COPY`, and `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` gives the last persisted commit position, which the caller can persist and pass to `resume_from` after reconnecting.

`InboundState` applies received messages to `InboundSink`. `Origin` records the latest upstream source position and is consumed; `Message` is consumed without altering state; `BeginPrepare` opens a two-phase transaction, and `Prepare` delegates to `InboundSink::prepare`. When a `'u'` column is encountered, the current row is first read from TiKV and the original value is written back—it is never written as `NULL`.

The persistence hook also receives `session_replication_role = replica`; the engine stamps every transaction with `REPL_INBOUND_SOURCE = 1`, which, combined with the outbound `filter_loop`, forms a bidirectional zero-loop.

## Backend boundary

`ReplBackend` is the sole storage contract. The deployment layer implements it with a keyspace client, a catalog cache, and a PD client; `pg/repl` sits under `pg/server` and depends only on `pg/spi`.

`PgReplService` implements `ReplHandlerSpi`. The connection remains held by the server side, which mixes and routes SQL and replication commands per PostgreSQL 19 `tablesync` requirements.

## Limitations

- Reject physical replication commands (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` on tables with `REPLICA IDENTITY NOTHING` is rejected: `pgoutput` cannot supply the key tuple.
- `prefer` attempts TLS first and falls back to plaintext only when the server refuses the upgrade; `allow` attempts plaintext first and retries with TLS when the server rejects plaintext. Authentication failures are not retried.
- The engine is decoupled from the backend; end-to-end testing of the TiKV adapter with a PostgreSQL 19 container belongs to the deployment and integration layer.
