# anydb_autoid

anydb の適応型オートインクリメント ID 割り当てと有界メモリウィンドウ。

各シーケンスはメモリ内に取得済みの ID 範囲を保持し、通常の挿入では TiKV にアクセスしません。ウィンドウが枯渇したときにのみ、条件付き更新を 1 回実行して次の範囲を取得します。ステップ長は 8 から開始し、1 分以内に枯渇した場合は倍増、アイドルタイムアウト後は実際の使用量に応じて縮小します。これによりバッチ挿入の RPC 数を最小限に抑えつつ、再起動や破棄後のギャップも極小に保ちます。

ウィンドウは固定容量の LRU に格納され、1 コアあたり最大 `65536` 個のシーケンスが常駐します。そのため、テナント数の増加がヒープメモリを押し上げることはありません。

## 使用方法

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // 競合リトライ時に未消費の最後の ID をその場で回収し、ギャップを残しません。
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // 複数行 INSERT は一度で連続区間を取得します。
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` は呼び出し側から渡されます。テストでは TTL の境界を正確に制御でき、本番環境では単調増加ミリ秒クロックを使用します。

## インターフェース

### ウィンドウとステップ

- `AutoIdKey`：`AutoIdKey::system(kind, tenant_id, db_id)` または `AutoIdKey::column(tenant_id, db_id, table_id, col_id)` で構築します。列シーケンスは 31 ビットのテーブル番号と 32 ビットの列番号を `seq_id` にエンコードし、システム識別フィールドは最上位ビットでマークします。`from_raw(tenant_id, db_id, seq_id)` は `SYS_AUTOID` から抽出した 3 要素の組から同じキーを再構築します。
- `AutoIdKind`：`Int2` / `Int4` / `Int8` は SQL シーケンスに対応します。`Oid`、`PhysTable`、`Tenant`、`Database`、`Schema`、`Table`、`Scope`、`View`、`Sequence`、`RowId`、`GinDoc`、`GcTask`、`DdlJob` はクラスター全体で共有される識別フィールドに対応します。
- `AutoIdCfg`：`max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- 初回起動時は `step = 8`。ウィンドウが TTL 内に枯渇した場合、`step = (step * 2).min(max_step)` となります。
- TTL が切れたがウィンドウが枯渇していない場合は残りの ID を破棄します。未消費またはアイドルが 2 TTL を超えた場合は 8 にリセット。消費済みが半分以上の場合は元のステップを維持し、しきい値付近の振動を避けます。それ以外の場合は `used.next_power_of_two()` に従い 1 段階縮小します。
- 取得のたびに `type_max - current` でクリップし、列型の上限を絶対に超えません。実際に枯渇した場合は `AutoIdErr::Overflow` を返し、SQLSTATE は `22003` です。

### 有界キャッシュ

- `BoundedAutoIdCache`：`hio_slab::Slab` スロット、侵入型 `u32` 双方向連結リスト、`ihash::HashMap` インデックスで構成。ヒット、挿入、淘汰いずれも O(1) です。
- `hio::try_register_reclaim` を登録し、メモリ圧力時に容量の半分まで削減します。`reclaim(target_cnt)` で手動削減も可能です。
- `sweep_expired(now_ms)` でアイドルウィンドウをクリーンアップします。`invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` は DROP とリモート DDL 無効化に、`clear()` はキャッシュ全体のクリアに使用します。
- 同一ホットキーの並行割り当てはローカル `SingleFlight` により 1 回のストレージ RPC に統合され、待機側は新しいウィンドウを共有します。

### バッチ処理とライフサイクル

- `alloc_batch(key, kind, count, now_ms)`：キャッシュ残量が十分なら直接分割します。不足時は `step.max(count.next_power_of_two()).max(count)` で一度に取得し、返す区間は連続かつ厳密に増加することを保証します。型の残量が不足した場合は `Overflow` を返し、キャッシュに残った ID は単行割り当て用に保持します。
- `try_rollback_last(key, allocated_id)`：その ID がローカルウィンドウ内で最後に納品された値のままである場合にのみ `next` をロールバックし、`ON CONFLICT` のリトライに供します。
- `rebase(key, kind, min_next_val, now_ms)`：ストレージの水位を単調に進め、返された水位でローカルウィンドウを同期します。明示的な `INSERT`、`setval`、`RESTART` の後は競合しません。ローカルウィンドウの末尾も水位に合わせて引き上げられ、型の上限に達した後は不要なストレージリクエストを発行しません。

### ストレージ

- キーは `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be` です。
- `TiKvAutoIdStore`：`SYS_AUTOID` 上で同じ `start_ts` を用いて先読後書を行います。存在しない行には `Assertion::NotExist`、存在する行には `Assertion::Exist` を使用します。競合後は 1–16 ミリ秒の有界ジッターバックオフでリトライし、最大 16 回、上限に達した場合は `40001` を返します。
- `AutoIdStore::fetch_add_budget`：呼び出し側のステートメント `TimeoutBudget` を読み取り・プリライト・コミットに引き継ぎ、各ラウンド開始時に期限を検証します。タイムアウト時は `57014` を返します。
- `MemAutoIdStore`：シングルスレッドのメモリ実装。テストとスタンドアロン実行用です。`pause_next_fetch()` はメモリ実装のみが公開する決定論的テストフックです。
- `SysIdAllocator`：同一の適応型ウィンドウキャッシュ上で、テーブル、スキーマ、ビュー、シーケンス、OID、行番号、GIN ドキュメント番号、GC タスク番号、DDL ジョブ番号の割り当てを提供します。すべてのステートレスノードが同一の水位行を共有します。
