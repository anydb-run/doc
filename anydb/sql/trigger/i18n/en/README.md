# anydb_trigger

anydb's SQL trigger engine: dispatch by name, post-rewrite revalidation, transition-table spill, replication-role filtering, and recursion protection.

Trigger definitions are ordered lexicographically by `tgname`; triggers in the same `(timing, granularity, event)` phase share a single dispatch. A plain table with no triggers performs one bitwise AND, and bulk writes incur no extra traversal for triggers.

After a `BEFORE` row trigger rewrites `NEW`, the engine sequentially recomputes generated columns, re-checks `NOT NULL` and `CHECK`, rebuilds secondary index keys, and reports partition routing; returning `NULL` yields `Action::Skip` and the entire row is discarded.

The executor's `DmlHostSpi` maps one-to-one to this chain: `before_row` performs the rewrite and returns `Keep` or `Skip`, followed by generated columns, `CHECK`, partition re-routing, foreign keys, and custom indexes, with `after_row` closing the chain.

Transition tables reside in `work_mem`; once exceeded, `anydb_frame`'s `Frame` seals segments and hands them to the host's `TransitionSpill`: small segments are stored as-is, larger segments get a CRC32 and are LZ4-compressed on demand. Replay decodes segment by segment; peak memory is roughly two sealed segments (one encoded, one decoded) plus the resident tail, independent of total transition-table row count.

All host interfaces are `!Send`; the trigger chain always stays on the `hio` core that owns the session.

## Scope

Transition tables serve both `AFTER ... FOR EACH STATEMENT` and `AFTER ... FOR EACH ROW` triggers. Restrictions on row-level transition tables over partitioned or inherited child tables are DDL-layer validation; this crate's `TableMeta` does not carry that information.

`AFTER ROW` events are queued by the executor; after all row modifications are completed and transition tables are collected, `after_row` is called in row order before `AFTER STATEMENT`. `WHEN` is evaluated at the time of this call, so a `WHEN` clause containing volatile functions behaves differently from PostgreSQL's row-time evaluation.

## Usage

```rust
// Table definitions, host-side and on-disk implementations are omitted; see examples/fire.rs for the full code.
use anydb_trigger::{
  ColId, Event, ReplRole, RowImage, StackGuard, TriggerRunner,
};

fn bump(
  meta: &TableMeta,
  set: &TriggerSet,
  host: &mut DemoHost,
  spill: &mut MemorySpill,
) -> Result<RowAction, Error<DemoError>> {
  let guard = StackGuard::new(64);
  let mut runner = TriggerRunner::new(meta, set, host, spill, &guard, ReplRole::Origin);

  let old = RowImage::new(vec![
    OwnedDatum::Int4(1),
    OwnedDatum::Int4(2),
    OwnedDatum::Int8(4),
  ]);
  let new = RowImage::new(vec![
    OwnedDatum::Int4(1),
    OwnedDatum::Int4(3),
    OwnedDatum::Int8(4),
  ]);

  // After the BEFORE UPDATE chain completes, generated columns, constraints, and index keys have been revalidated.
  runner.before_row(Event::Update, Some(&old), new, &[ColId::new(2)])
}
```

## Dispatch and Mask

`TriggerSet::new` validates all descriptions, sorts by `tgname`, builds 24 phase indexes, and generates a `TriggerMask` at the same time. The executor caches the mask alongside the table metadata:

```rust
let need = TriggerMask::of(Timing::Before, Level::Row, Event::Insert);
if !table_mask.intersects(need) {
  // No trigger in this phase; proceed directly along the normal write path.
}
```

`TriggerSet` indexes are strictly in ascending name order; `BEFORE`, `AFTER`, and `INSTEAD OF` within the same phase are each independent.

`UPDATE OF col_li` matches only the `SET` target column provided by the executor; when multiple events are combined with `OR`, the constraint still applies only to the `UPDATE` event among them. `WHEN (...)` is evaluated before the trigger function is called; the `WHEN` clause of a statement-level trigger does not access row values.

Invalid combinations during table creation are rejected with a SQLSTATE error code:

| Situation | SQLSTATE |
| --- | --- |
| Duplicate trigger name | `42710` |
| Empty trigger name, empty event, or empty function name | `42601` |
| Row-level `TRUNCATE`, statement-level `INSTEAD OF`, or `INSTEAD OF` with `WHEN` | `0A000` |
| `UPDATE OF` used for a non-`UPDATE` event | `42601` |
| Duplicate column in `UPDATE OF` | `42701` |
| Transition table used for a non-`AFTER` event | `42P17` |
| Transition table used for multiple events, `TRUNCATE`, or a column list | `0A000` |
| `OLD TABLE` used for `INSERT`, or `NEW TABLE` used for `DELETE` | `42P17` |
| `OLD TABLE` and `NEW TABLE` have the same name | `42P17` |
| Empty transition table alias | `42601` |

## Row-level Rewriting

`before_row` accepts only `INSERT` and `UPDATE`. Triggers in the chain are executed by name; a false `WHEN` causes the trigger to be skipped; if a function returns `NULL`, `RowAction::action = Action::Skip` is produced immediately and subsequent revalidation is not performed.

Surviving rows continue through:

1. Generated columns are recomputed, overwriting both stored and virtual columns;
2. `NOT NULL` is rechecked, covering both column flags and first-class `NOT NULL` constraints; failures report `23502`;
3. `CHECK` is rechecked; failures report `23514`;
4. Secondary index keys are rebuilt; expression indexes and partial indexes are recomputed whenever any column changes, while `DeleteOnly` indexes only delete old keys;
5. Partition routing; when a new `TableId` is returned, the executor is responsible for redirecting.

`RowAction::changed_col_li` is the set of maintained columns (`SET` target columns plus columns actually modified by triggers), used for generated columns and index maintenance; it cannot be passed back for `UPDATE OF` determination. `index_li` provides `old_key`/`new_key`; `DELETE` uses `before_delete`, and returning `Action::Skip` causes the deletion to be intercepted.

`INSTEAD OF` uses `instead_of_row` and returns an `Action`: if a trigger returns `NULL`, `Action::Skip` is produced immediately and the rest of the chain is stopped; rewritten rows from `INSERT`/`UPDATE` are passed to the next `INSTEAD OF` trigger and returned to the executor as `Action::Proceed(row)` for subsequent triggers and `RETURNING` to observe; `DELETE` has no new row to rewrite, so it returns `Action::Continue`. All three row entry points verify the correspondence between the event and the `OLD`/`NEW` row images (`INSERT` has only `NEW`, `UPDATE` has both, `DELETE` has only `OLD`); mismatches report `42804`, and when the event itself does not support row-level triggers, they report `XX000`.

## Transition Tables

```rust
let (need_old, need_new) = set.capture_needed(Event::Insert, role);
let mut capture = TransitionCapture::new(need_old, need_new, work_mem);
for row in new_row_li {
  runner.capture_row(&mut capture, None, Some(row))?;
}
runner.fire_statement(Timing::After, Event::Insert, &[], Some(&mut capture))?;
capture.clear(&mut spill)?;
```

`capture_needed` only counts the `AFTER` triggers (statement-level and row-level) that the current replication role would actually fire, avoiding needless collection. `TransitionTable` exposes `old_alias`, `new_alias`, `old_row_iter`, and `new_row_iter`; replay can be repeated, and sealed segments remain valid until `clear`. `capture_row` takes row ownership, so the batch path does not need to clone row by row.

When a row-level trigger declares `REFERENCING`, the executor first completes collection during the statement, then calls at statement end:

```rust
runner.after_row(Event::Update, Some(&old), Some(&new), &target_col_li, Some(&mut capture))?;
```

The engine passes the complete `TransitionTable` to the host via the `transition` parameter of `invoke_row`.

Per the Issue 37 policy, `INSERT ... ON CONFLICT DO UPDATE` carries no transition table. At planning time it calls:

```rust
set.check_on_conflict_update()?; // SQLSTATE 0A000
```

This check is independent of `session_replication_role`.

## Replication and Command ID

`session_replication_role` participates directly in trigger determination:

| Role | Enabled states that fire |
| --- | --- |
| `origin`, `local` | `ENABLE ORIGIN`, `ENABLE ALWAYS` |
| `replica` | `ENABLE REPLICA`, `ENABLE ALWAYS` |

Inbound writes from `pg/repl` therefore neither blindly bypass triggers nor mistakenly run triggers meant only for local writes.

`CommandId` uses a strict-less-than rule: a write command ID is visible only if it is less than the read command ID. Inserted and updated versions therefore do not appear in this statement's scan, and `INSERT INTO t SELECT ... FROM t` does not form a Halloween loop. Delete tombstones likewise take effect only when the write command ID is smaller, so rows deleted by this command remain visible to this command. Trigger functions use the outer command ID; `CommandTracker` advances only between top-level statements.

Each level of the trigger chain calls `StackGuard::enter`; exceeding the nesting limit returns `54001`; the token automatically rolls back the depth on `Drop`. PostgreSQL's `max_stack_depth` is measured in bytes, so the executor needs to convert it to a nesting count.

## Interface

`TriggerHost` handles all actions that require the executor:

- `eval_when` evaluates `WHEN`; for statement-level calls both row images are empty;
- `invoke_row` invokes row triggers, uniformly receiving `&TableMeta`, `RowView`, and an optional `&TransitionTable`;
- `invoke_statement` invokes statement triggers, likewise receiving `&TableMeta` and an optional `&TransitionTable`;
- `recompute_generated` recomputes generated columns;
- `check_expr` evaluates `CHECK`;
- `index_entry` generates index entries; partial indexes return `None`;
- `route_partition` decides partition rerouting;
- `checkpoint` cooperatively responds to cancellation and timeouts.

`TriggerRunner::with_abort` wires in the cancellation token; `TriggerSet::for_dialect::<D>` determines trigger order within the same-name phase according to the dialect's `TRIGGER_ORDER`.

`TransitionSpill` only moves bytes of already-sealed segments:

- `write(Vec<u8>)` stores one segment and returns a `SpillHandle`;
- `read` reads back one segment;
- `discard` reclaims one segment.

Errors from the two traits pass through as-is with SQLSTATE carried by `HostFailure`; the engine's own errors are given by `EngineError`, and `Error::sqlstate()` provides unified querying.
