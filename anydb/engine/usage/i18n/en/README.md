# anydb_usage

Cross-organization usage accounting, hourly folding, O(1) summary queries, and stock reconciliation engine backed by R03 isomorphic static tables (`usage_delta`, `usage_meta_delta`, `usage_rollup`, and `usage_pub`). Frontend requests deliver increments via `UsageSink` / `UsageSender` into local queues, and background `UsageCollector` instances persist folded batches to the KV store through `KvUsageStore`. Diagnostic metrics such as login roles, network traffic, and read/write counts stay in the admin in-memory view.

## Real-Time and Monthly Summary Queries

`KvUsageStore` exposes O(1) point lookups and lazy-accrual monthly queries in `src/ops.rs` (all gated by `TimeoutBudget` and `AbortToken`):

- `KvUsageStore::read_db_summary`: O(1) lookup of a single database's real-time space summary (`DbSummary`, filtering out retired tombstones).
- `KvUsageStore::read_user_space`: O(1) lookup of a user's real-time space usage under a tenant and engine (`UserSpaceSummary`).
- `KvUsageStore::read_org_space`: O(1) lookup of a tenant's real-time space summary (`OrgSpaceSummary`).
- `KvUsageStore::read_user_month` and `KvUsageStore::read_org_month`: take `UsageCtx` and lazily accrue idle hours against the current space watermark up to `as_of_hour`, returning `MonthSummary`.

## Increment Buffering and Hourly Folding

- Services obtain `UsageSink` and `UsageReceiver` from `channel` / `channel_pair` (converting via `UsageReceiver::into_collector` to `UsageCollector`); `UsageCollector::flush_in` computes the next flush wait interval, and `finish_input` drains remaining queued batches during graceful shutdown.
- `KvUsageStore::fold_sealed_hours` re-reads still-live delta rows via `read_many_txn` inside a `retry_cas` transaction, folds them into database, owner, tenant, and ancestor summaries (`OrgRollupState`), and deletes the consumed delta keys in the same atomic transaction.
- Queue backpressure and local buffering use `LocalUsageMap` / `LocalMetaUsageMap` chunked batch commits; in-memory deltas not yet flushed before an ungraceful exit are not persisted.

## Stock Reconciliation and Incarnation Isolation

- `KvUsageStore::reconcile_bottommost_stock` and `recalculate_prefix_stock` handle bottommost stock reconciliation and bounded-memory prefix recalculation, guarding against stale job replays via `GRANULARITY_RECONCILE_WM` and updating database, owner, leaf tenant, and ancestor summaries atomically.
- `KvUsageStore::reconcile_bucket_incarnation`, `retire_bucket_incarnation`, and `read_effective_org_space` provide `incarnation`-isolated bucket delta accounting and tombstone protection.

## Running Tests

Run from the root of the AnyDB repository:

```bash
./test.sh --module tenant -p anydb_usage
```
