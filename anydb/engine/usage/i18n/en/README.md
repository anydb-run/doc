# anydb_usage

Batch-write CPU time and storage changes across organizations into TiKV. Frontend requests hand off only increments to the local queue. PostgreSQL and Valkey services use `UsageReceiver::into_metered`, writing only billing details and commit progress. Diagnostic metrics such as login roles, network traffic, and read/write counts remain in the admin-side in-memory view.

## Aggregate CPU by user

Accumulate actual thread CPU nanoseconds by organization, engine, database instance, UTC hour, and database user ID. Multiple connections, roles, and nodes using the same user ID are merged. Different organizations, engines, or instances sharing the same user ID are tracked independently. Requests with no bound user ID are listed separately. System requests and dedicated admin databases are not billed.

`TiKvUsageStore::cpu_usage` reads a full hour interval for a database by `UsagePeriod`, inclusive of the start and exclusive of the end. A single key-range paginated read retrieves all users' accumulated nanoseconds; `None` in the return

`cpu_usage`, `storage_usage`, and `database_usage` are low-level reconciliation interfaces that use the interval supplied by the caller. Billing uses `confirmed_usage` and also verifies persistent progress.

## Full-database reconciliation

`TiKvUsageStore::database_usage` reads CPU and capacity from the same TiKV snapshot. CPU is read only for the specified interval. For capacity, the database's change history is read in pages by holder and hour, and the balance is restored using the net change before the start of the period. Across pages, only the calculation state of the current holder and the aggregated user readings are retained.

For example, if 24 bytes were written last month and no operations occurred on the first day of this month, the usage remains 24 byte·days for the whole day. When reading in the background, this period is accounted for without writing hourly records for an idle database. Historical changes are also used to restore the beginning balance and must be fully retained before carryover records are introduced.

The return value distinguishes `Share` by user ID. CPU belongs to the executor, and capacity belongs to the holder. Unassigned items are listed separately. Reading usage does not write to TiKV; the more historical changes there are, the more reads are required for recalculation.

## Refresh

- `UsageCollector::flush_in` returns the time until the next commit. When registered writers are idle, they wait only for the next UTC hour mark, without starting a separate timer for each organization. All organizations using the same collector share a single deadline.
- PostgreSQL's details and write progress are located under `<prefix>_pg`, and Valkey's under `<prefix>_valkey`. Changes in each target key space are sorted by key and submitted in chunks. When a submitted batch is retried, completed chunks are skipped. The retry interval is the smaller of the configured period and 5 seconds, without waiting for new requests.
- In a mixed deployment, PostgreSQL and Valkey each aggregate usage across all worker cores. Both share the admin-side view and record commit progress independently. The admin-side view is for observation only and cannot be booked again.

When the queue is full, PostgreSQL retries before the next metering. If it is still full on retry, new statements are rejected to prevent an embedded caller from waiting for its own queue to free up within the same task. When Valkey switches identity or database, it retains the old ownership and waits for queue space before delivering. Waiting time is not counted toward CPU. When persistence fails and pending CPU details reach a threshold, the collector pauses taking new data from the queue and resubmits the original batch. When PostgreSQL shuts down, it drains the remaining data in the queue via `finish_input`, then submits the final batch. Batch retries can only handle still-recoverable records and cannot recover in-memory data not submitted before an abnormal process exit.

## Write only changed storage usage

Each process independently accumulates local capacity changes. CPU is submitted in batches every minute by default. Net storage increases or decreases are submitted at the minute boundary when they reach 128 MB. Other changes wait until the next UTC hour mark. Databases with no changes generate no records. Normal exit, explicit refresh, and capacity pressure can trigger early submission.

## Multi-node deduplication

Deduplication applies only to retries of the same batch. If two nodes each consume 5 milliseconds, the total is 10 milliseconds even if the values are identical. If two nodes each increase by 80 MB, the increases remain on their respective machines and wait for the hour mark to submit; no cross-node query is initiated to determine whether they exceed 128 MB.

If two nodes each increase by 128 MB, the total should increase by 256 MB. TiKV batch-reads commit progress and changed rows in the same transaction, merges them, and writes atomically. Timeout retries reuse the original batch number. Submitted chunks are skipped, and conflicting chunks are reread. Each writer must have a unique node ID, and the same business change is assigned to only one writer.

- Local estimation continues to use the net change reported by the session and assigns it to an hour based on collection time. PostgreSQL temporarily counts row data; index deletions lack the complete original value size. Valkey string overwrites calculate the net difference from the old length read by the write transaction; when multiple keys with the same name are set in a batch, only the last value is counted. Capacity with unclear ownership is listed separately. Changes already offset before session reporting cannot be restored.
- When each change can be obtained, pass the holder, commit time, and byte counts before and after the change to `StorageBatch::record`. Call `advance` for the minute confirmed by the source, then call the collector's `flush`. Only one source is selected for the same batch of changes.
- `TiKvUsageStore::storage_usage` returns the ending capacity and cumulative byte-milliseconds based on the starting capacity and confirmed whole-hour intervals. The query skips idle periods and calculates directly from the balance and interval. If 100 MB is added and then cleared half an hour later, provided both changes have been reported, it counts as 50 MB·hours.

## Determine whether reporting is complete

Each node of each engine reuses one commit-progress row. On service startup, `register_writer` is called to register the current process's timestamp with TiKV. Worker cores receive business requests after registration completes. Batch sequence numbers increment separately by target key space, and replay does not depend on the processing order of other engines. During rolling releases, each concurrently running writer requires a unique node ID.

At each hour mark, `flush_metered` first processes queued data and updates progress only after all chunks are submitted. Even if the node has no usage, only this row is updated. The collector confirms based on delivered increments. CPU delivered after the period has been closed is assigned to an hour that has not yet been closed, and capacity estimates are booked at collection time. Changes that have not yet been delivered or have already been offset cannot be restored.

`source_progress` returns the node ID and status. The hour is the cutoff value not included in the confirmed interval.

- `Starting` indicates that the node ID has been registered, and the confirmation times of the nodes for this engine are being checked. Usage cannot be written at this time. If the check fails, it can be retried with the same node ID, without creating a gap out of nowhere.
- `Active` indicates that writing is allowed. After a node disconnects, progress stops at the last confirmed position.
- `Closed` indicates that shutdown submission is complete. If active writers remain, there is no need to wait for closed nodes. When all nodes are closed, at most the last confirmed full hour is read.
- `Gap` indicates abnormal takeover, incomplete shutdown draining, or loss of capacity records. Collection can continue afterward; restarting does not automatically clear the gap.
- `Unknown` indicates the presence of unregistered writes. If there are no registration records or the source is unknown, confirmation is rejected.

`confirmed_usage` reads all nodes and per-database usage of the engine within the same TiKV snapshot. The confirmation time is the minimum across active and under-reported nodes. Nodes still in registration can only constrain this time; they cannot independently prove zero usage. A gap on any single node blocks all organizations under the same engine from publishing subsequent periods. When troubleshooting, first verify the node number, time, and raw details; preserve the submission progress and suspend settlement for affected periods. Gap repair and reconfirmation are not yet wired up.

This release adjusted the binary format for submission progress. The prototype integration test used an empty test key space. Reading the old format will raise an error; you cannot simply delete progress entries and replay old batches.

Unsubmitted in-memory data, duplicate collection of the same event by multiple nodes, and replay after restart with a changed batch number all require upstream calibration. Estimated data is not settled directly.

## Read example

`examples/read_cpu.rs` demonstrates a trusted backend reading a confirmed interval. The example only reads an existing key space and does not create resources. Downstream users should query through an authorized read-only billing interface; do not distribute TiKV credentials.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

The output first lists node progress entries starting with `source`, followed on each line by the database user ID and CPU nanoseconds in order. A user ID of zero means unattributed. Hour numbers start from the Unix epoch; the confirmation time in the example should be replaced with the actual cutoff at which the source has fully reported.
