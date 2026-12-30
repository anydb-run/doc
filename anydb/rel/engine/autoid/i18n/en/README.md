# anydb_autoid

Adaptive auto-increment ID allocation and bounded memory window for anydb.

Each sequence retains a batch of claimed IDs in memory so that ordinary inserts no longer touch the KV store; the next batch is claimed with a single conditional update only when the window is exhausted. The step starts at 8 and doubles if the window is exhausted within a minute, then shrinks to match actual usage after an idle timeout—keeping batch inserts to a handful of RPCs while also minimizing gaps after restarts or evictions.

Windows are stored in a fixed-capacity LRU, with at most `65536` sequences resident per core, so an increase in the number of organizations does not raise heap memory usage.

## Usage

The following example illustrates the bounded window and rollback APIs using the in-memory `MemAutoIdStore` test fixture:

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // When a conflict retry leaves the last allocated ID unconsumed, reclaim it in place without leaving a gap.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // A multi-row INSERT claims a contiguous range in one go.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` is passed in by the caller so tests can precisely control TTL boundaries; production uses a monotonic millisecond clock.

## Interface

### Window and Step

- `AutoIdKey`: constructed via `AutoIdKey::system(kind, org_id, db_id)` or `AutoIdKey::column(org_id, db_id, table_id, col_id)`; column sequences encode a 31-bit table number and a 32-bit column number into `seq_id`, with the system identifier field using the highest bit as a marker. `from_raw(org_id, db_id, seq_id)` reconstructs the same key from the triple extracted from `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` correspond to SQL sequences; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, and `DdlJob` correspond to cluster-global identifier domains.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Cold start sets `step = 8`; if the window is exhausted within the TTL, `step = (step * 2).min(max_step)`.
- When the TTL expires but the window is not exhausted, the remaining IDs are discarded: if unconsumed or idle for more than two TTLs, reset to 8; if more than half consumed, keep the current step to avoid oscillation near the threshold; otherwise shrink by one level via `used.next_power_of_two()`.
- Every claim is clamped to `type_max - current` so it never exceeds the column type upper bound; true exhaustion returns `AutoIdErr::Overflow` with SQLSTATE `22003`.

### Bounded Cache

- `BoundedAutoIdCache`: `hio_slab::Slab` slots, an intrusive `u32` doubly-linked list, and an `ihash::HashMap` index; hit, insert, and eviction are all O(1).
- Registers `hio::try_register_reclaim` to trim to half capacity under memory pressure; `reclaim(target_cnt)` allows proactive trimming.
- `sweep_expired(now_ms)` sweeps idle windows; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` are used for invalidation on DROP and remote DDL, and `clear()` empties the entire cache.
- Concurrent allocations on the same hot key are coalesced via a local `SingleFlight` into a single storage RPC; waiters share the new window.

### Batch and Lifecycle

- `alloc_batch(key, kind, count, now_ms)`: when the cache has sufficient headroom, simply carves it out; otherwise claims once via `step.max(count.next_power_of_two()).max(count)`, guaranteeing a contiguous, strictly increasing range; if type headroom is insufficient, returns `Overflow` and retains the remaining IDs in the cache for single-row allocation.
- `try_rollback_last(key, allocated_id)`: rolls back `next` only if the ID is still the last delivered value in the local window, for use by `ON CONFLICT` retries.
- `rebase(key, kind, min_next_val, now_ms)`: monotonically advances the storage watermark and syncs the local window with the returned value; no collisions after explicit `INSERT`, `setval`, or `RESTART`. The local window tail is raised to the watermark, and once the type upper bound is reached, no further unnecessary storage requests are issued.

### Storage

- The key is `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `KvAutoIdStore`: on `SYS_AUTOID`, reads then writes under the same `start_ts`; missing rows use `Assertion::NotExist`, existing rows use `Assertion::Exist`. On conflict, retries with bounded jittered backoff of 1–16 ms, up to 16 rounds; exhaustion returns `40001`.
- `AutoIdStore::fetch_add`: passes the caller's statement `TimeoutBudget` through read, pre-write, and commit, checking the deadline before each round; timeout returns `57014`.
- `MemAutoIdStore` (in `tests/support/mod.rs`): a single-threaded in-memory test store for unit tests and deterministic backoff verification; `pause_next_fetch()` is a deterministic test hook exposed only by the test fixture.
- `SysIdAllocator`: provides allocation of table, schema, view, sequence, OID, row number, GIN document number, GC task number, and DDL job number on top of the same adaptive window cache; all stateless nodes share the same watermark row.
