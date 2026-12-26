# anydb_pg_repl

PostgreSQL 19 logical replication in both directions between a standard PostgreSQL 19 server and anydb.

The outbound side is a `ReplSinkSpi` client of the shared `anydb_cdc` pipeline: it turns the already ordered `LogicalBatch` into `pgoutput` v1-v4, so an unmodified PostgreSQL 19 subscriber can run `CREATE SUBSCRIPTION` against `anydb`.

The inbound side consumes a standard publisher, applies decoded batches through `ReplSourceSpi::apply_batch` with unchanged-TOAST preservation, and tags every write with `CdcOrigin::Replica` so the outbound CDC feed cannot echo it back.

- [Outbound](#outbound)
- [Frames](#frames)
- [Inbound](#inbound)
- [Backend boundary](#backend-boundary)
- [Limits](#limits)

## Outbound

`LsnTsoCodec` maps one commit timestamp to three PostgreSQL positions:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

The mapping is a total order for the low 59 TSO bits. `assert_commit_ts` rejects a timestamp outside that window during startup.

`PrimaryKeepalive.wal_end` never exceeds `(min_unflushed_commit_ts - 1) << 1`, so a heartbeat cannot acknowledge a transaction that has not reached the subscriber.

`ReplHandlerSpi` routes `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` and `START_REPLICATION ... LOGICAL`. `systemid` is `hash64(cluster_id, keyspace_id)`, not the raw cluster identifier.

The `streaming`, `two_phase` and `messages` options of `START_REPLICATION` reach `StreamSetup` and the publisher unchanged. `streaming` requires `proto_version` 2 or higher, and `two_phase` requires version 3 plus a slot created with `two_phase`, otherwise the command fails.

Slot state is persisted in `SYS_REPL_SLOT` with a monotonic lease epoch. Acquire, acknowledgement and release are compare-and-put writes against the observed row, so two workers cannot both win an epoch; a stale worker fails `LeaseFenced` instead of overwriting the confirmed position. Every `StandbyStatusUpdate` also installs a GC barrier at `confirmed_commit_ts - 1` through `update_service_safe_point`, identified by the keyspace-prefixed `anydb_ks{keyspace}_pg_o{org}_d{db}_slot_{slot}_gen_{gen}`.

`SYS_REPL_SNAPSHOT` stores `SNAPSHOT 'export' | 'use' | 'nothing'` bookkeeping cluster-wide, so a `tablesync` worker on another core reads the same `snapshot_ts`. Exporting also registers a service safe point so GC cannot collect the snapshot before the initial `COPY` finishes.

## Frames

The shared `ResolvedHeap` from `engine/cdc` merges the data feed with `SYS_META_OBJ` / `SYS_DDL_JOB` events in one `(commit_ts, start_ts)` order. Ordering, `OldValueCache` completion and the `txn_source` anti-loop filter are owned by `engine/cdc`; `PgReplSink` only encodes the wire frames and owns the slot lease.

- Extension columns (`i8..u128`, `vector`) announce `Type ('Y')` before the first `Relation ('R')` that references them.
- `Relation` sets only the `0x01` key flag; `NOT NULL` and defaults come from the subscriber catalog.
- The before-image comes from the pipeline's old-value-complete batch; a cold miss falls back to a read at `commit_ts - 1`. If it is still missing the stream fails; an update is never emitted as an insert.
- v4 abort records carry the 24-byte `abort_lsn` / `abort_time` body.
- Transactions are emitted item by item, so the frame queue is drained between rows and one stream buffers at most 64 MiB (`ReplConfig::max_buffer_len`).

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

`SslMode` accepts `disable`, `allow`, `prefer`, `require`, `verify-ca` and `verify-full`.

`PgReplSubscriber` runs `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, the initial `COPY`, and `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` exposes the last applied commit so the caller can persist it and call `resume_from` after a disconnect.

`PgReplSource` implements `ReplSourceSpi` and applies each decoded upstream record through `apply_batch`. `InboundState` turns the received messages into `InboundSink` writes. `Origin` and logical `Message` records are consumed without changing state, `BeginPrepare` opens a two-phase transaction and `Prepare` hands it to `InboundSink::prepare`. An `'u'` column reads the current row from the store before the write and keeps the stored value; it is never written as `NULL`.

The sink also receives `session_replication_role = replica`, and the source tags every transaction with `CdcOrigin::Replica(REPL_SOURCE_TAG)` (`REPL_INBOUND_SOURCE = 1` on the wire). Together with outbound `filter_loop`, this closes the two-way loop.

## Backend boundary

`ReplBackend` is the only storage contract. A deployment implements it over its keyspace client, catalog cache and GC safe-point client; `db/pg/repl` stays below `db/pg/server` and never depends on it.

`PgReplService` implements `ReplHandlerSpi`, so the server keeps ownership of the socket and routes mixed SQL and replication commands itself, as required by PostgreSQL 19 `tablesync`.

## Limits

- Physical replication commands (`BASE_BACKUP`, `UPLOAD_MANIFEST`) are rejected.
- A `DELETE` from a table with `REPLICA IDENTITY NOTHING` is rejected: `pgoutput` has no key tuple to ship.
- `prefer` dials TLS first and falls back to plaintext only when the server declines the upgrade; `allow` starts in plaintext and retries over TLS when the server rejects plaintext. An authentication failure is never retried.
- The engine is backend-generic; the storage adapter and the PostgreSQL 19 container E2E suite belong to the deployment and integration layers.
