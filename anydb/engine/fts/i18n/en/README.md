# anydb_fts

anydb's three secondary capabilities: full-text search, row-level security, and cluster event notification.

The three subsystems are independent of one another and all follow a single-core ownership model: sessions, plan caches, and storage handles are not shared across threads; cross-core communication goes exclusively through `hio_mesh`.

## Full-Text Search

`TsVector` stores tokens, positions, and weights in lexicographic order; `TsQuery` supports `&`, `|`, `!`, and `<->` positional phrases.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

The English configuration drops stop words but position counters still advance, so phrase gaps across stop words match PostgreSQL. Tokenization performs only ASCII case folding; multi-byte characters are preserved as raw bytes.

The inverted index does not place an entire posting list into a single key. All rows share the `t{phys}_i{idx}{scope}` prefix; `ShardedGin::with_prefix` allows non-SQL engines to switch to the `v{org}{db}V{ver}` logical prefix:

- `\x00 || term || \x01 || u48 shard`: compressed shard; value is a `roaring::RoaringBitmap`, each shard holds at most `2^16` document offsets.
- `\x02 || doc_id`: compact document-to-handle row; `\x03 || type || handle`: handle-to-document-number.
- `\x04 || term || \x01 || doc_id`: `+1` / `-1` deltas for online writes.
- `\x06 || doc_id`: full `tsvector`, read only during exact phrase or sort verification.
- `\x07 || doc_id`: BM25 statistics row encoding document length and per-term frequency, so ranking need not re-read the full vector.

Document numbers are assigned by the `GinDoc` sequence in `anydb_autoid` and never roll back across restarts, deletions, or compactions.

Boolean evaluation first compiles the query into a postfix program, then executes it iteratively without allocating a boxed future per node. `Not` uses a streaming complement scan over document rows instead of materializing all documents up front; negative terms in `And` are subtracted directly from the preceding result. Negated phrases and weighted negations still require exact positional or weight verification, so the full candidate set is retained and narrowed by table-lookup checks. Table-lookup verification reads vectors and handles in `SCAN_PAGE`-sized batches, so broad queries do not hold all vectors in memory at once.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

In production, `TiKvGinStore` binds `GinStore` to the current `SqlTxn`; every read/write method first checks and applies the caller's `TimeoutBudget`, returning `Error::Timeout` before issuing a batch request if the budget has expired. The remaining implementations of `GinStore` are available for embedding and testing.

## Row-Level Security

`RlsPolicy` maps to a row in `pg_policy`. `RlsPlanner::compile` compiles an `RlsRequest` into `using`, `check`, a security barrier, and a plan cache key.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

The combination rules match PostgreSQL: `PERMISSIVE` policies are `OR`-ed first, `RESTRICTIVE` policies are `AND`-ed second, and the two groups are `AND`-ed together. Default deny applies when no permissive policy is applicable. An empty `role_li` on a policy means `PUBLIC`.

`WITH CHECK` applies to `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE`, and `COPY FROM`. If an update statement omits `WITH CHECK`, it falls back to `USING`. A validation failure returns `Error::RlsViolation` with SQLSTATE `42501`; the error reports the first policy that actually contributed a `WITH CHECK` expression, not one that only participated in `USING` or was used solely for `SELECT`.

The `LEAKPROOF` barrier splits the policy predicate into two parts:

- `barrier.pushdown` contains only leakproof expressions and can be safely pushed down to storage or indexes;
- `barrier.local` contains the remaining expressions and must be evaluated above the barrier.

User-supplied non-leakproof conditions are never evaluated before the policy predicate; `1 / (secret - 10)` cannot see rows hidden by the policy. `AND` is split term by term, and if any `OR` branch is non-leakproof, the entire `OR` stays local.

In Mode A, the `_scope_id` predicate is always added to `using` and `check`, and is positioned under `BYPASSRLS`. Superusers can only cross rows within the same database, not across organizations.

The plan cache key `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` includes the effective role after resolving the view's security context, plus the Mode A scope baked into the predicate. A `SECURITY DEFINER` view matches policies as the owner role and explicitly carries the owner's `bypass_rls`/`is_owner` flags via `SecurityMode::definer`, so even a caller holding `BYPASSRLS` or table-owner identity cannot escalate privileges through the function; `SECURITY INVOKER` uses the caller's own flags.

`INSERT ... ON CONFLICT DO UPDATE` and `MERGE` statements may traverse multiple branches. `RlsPlan::branch_check_li` and `branch_using_li` keep independent predicates for each action; `enforce_branch` and `visible_branch` validate only the branch actually executed, while `enforce` retains the conservative `AND` of all branches.

`FilterPlan::barrier` indicates whether a barrier is still required after merging the policy predicate with user conditions; the flag remains true as long as user conditions are non-leakproof, even if all policy predicates are leakproof.

## Cluster Notifications

`NotifyBuffer` buffers `NOTIFY` within a transaction:

- Payload is capped at 8000 bytes; channel name at 63 bytes;
- `(channel, payload)` pairs are deduplicated within the same transaction;
- `SAVEPOINT` records the depth; `RELEASE` merges inner notifications into the parent level; `ROLLBACK TO` discards only the inner level;
- `commit_buffer` writes the liveness notification into the `MutationOverlay` of the same transaction only when the caller issues `COMMIT`.

The key for `SYS_NOTIFY_LOG` is:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

All scans and GC start from the `(org_id, database_id)` prefix, making them invisible across organizations. Time buckets are partitioned every 60 seconds by TSO physical milliseconds; GC only deletes entire buckets and does not touch the current bucket.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` receives the startup `now_tso` at construction and begins subscribing from that timestamp without replaying earlier history. Each `poll` rescans from this watermark and deduplicates by persisted key: keys are sorted by `start_ts`, but transactions are visible in commit order. If key order were used as the watermark, late-committed long transactions would be permanently skipped. The dedup set is the price of this correctness; `advance_since_ts` advances the watermark to the GC-safe commit boundary and purges all keys below it, keeping the set size bounded under long-running subscriptions.

`poll` places the `'A'` frame into the target session queue, then wakes the corresponding Worker Core via the `CoreWakeGate` in `WakeMatrix`. A running core does not issue system calls; only a sleep edge triggers an actual wake. `drain_core_frame_li` hands all pending frames of a core to the Infra Core, which dispatches them over the mesh. The `SessionNotifyQueue` is ultimately held by the Worker Core itself, which invokes `ready_for_query` to release it.

Frames for each session are emitted only at the `ReadyForQuery('I')` boundary. `T` or `E` boundaries continue to be buffered, so notifications are never injected between multiple `DataRow` rows.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Usage Constraints

- Each index and channel subscription set is owned by a single core; writers do not share memory, and cross-core delivery is performed via `hio_mesh`.
- Document positions use `u16`, allowing a single document to represent up to 16383 token positions.
- Tokenization folds only ASCII case; the tokenizer performs no stemming, and the `english` configuration filters only stopwords.
- Positional-phrase operands must be tokens or phrase chains; a boolean subexpression participating in `<->` cannot yield a position range.
- `NotifyHub` subscribes at the Hub-level watermark and relies on key-based deduplication to guarantee that late-committed transactions are not lost; the persisted log itself is not a commit-ordered queue.
- `drain_core_frame_li` is the cross-core handoff point: frames leave the Hub mapping and traverse the mesh to reach the Worker that owns the session.
- GC operates in whole time-bucket units; the current bucket is never cleaned up early.

## Tests

`engine/fts/tests/` covers:

- Cross-shard high-frequency term intersection and compressed merge. Tests assign document IDs starting before shard boundaries, verifying automatic merge, manual delta clearing, and hit-set consistency before and after merge;
- Phrase `<->` and distance `<N>`, tombstones and rebuild;
- RLS permissive/strict combinations, default-deny, `42501` from `WITH CHECK`, ON CONFLICT/`MERGE` branch validation, `LEAKPROOF` barriers, Pattern A scoping and plan-cache keys;
- Notification deduplication, `SAVEPOINT` rollback, commit/rollback write logs, organization and database isolation, no replay of startup history, late-commit transactions, cross-core frame handoff, sleeping-core wakeup, `ReadyForQuery('I')` frame boundary.
