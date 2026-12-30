# anydb_index

anydb 的二級索引、聚簇值、向量索引與線上回填。

鍵值編碼嚴格對齊 TiKV 9 `IndexScanExecutor`：唯一聚簇索引寫入 `IndexValueForClusteredIndexVersion1`，一般索引把手柄追加到鍵尾，PostgreSQL 的 `NULLS DISTINCT` 與 `NULLS NOT DISTINCT` 都有確定語義。部分索引與表達式索引在寫入前本地求值，`INCLUDE` 覆蓋欄存入本地值，由 `KvScan` 解碼而不下推給 TiKV。

向量索引提供 KV 鄰接表與 `VectorFloat32` 二進位佈局，依 Mode A 的 `[0x04, scope]` 分區，支援 L2、餘弦與內積檢索。線上建索引使用 `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` 狀態機，僅 `Public` 對最佳化器可見。

## 使用

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // 解碼回鍵欄、INCLUDE 欄與句柄，無需回表。
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## 介面

### 鍵與值

- `index_key`：`t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`。
- `Handle`：`Int` 固定八位元組；`Common`（含全部 Mode A 表）使用版本化標頭 `tail_len | 125 | 1 | 127 | u16_be(len)`。
- `IndexSpec::entry`：依 `UNIQUE NULLS [NOT] DISTINCT` 決定是否追加句柄以及值標記；`IndexSpec::key_of` 只編碼鍵，供刪除與覆蓋索引重用。
- `IndexSpec` 首次使用時快取共享鍵前綴，後續項目與解碼不再重複驗證佈局。
- `IndexSpec::decode`：還原鍵欄、`INCLUDE` 欄與句柄。
- `supports_tikv_index_pushdown`：存在 `INCLUDE` 欄時回傳 `false`。

### 部分索引與表達式索引

- `ExprPlan`：由 `compile_expr` 從目錄中的位元組編譯，重用 `anydb_expr` 的扁平 IR 求值。
- `Maintainer::on_update`：述詞在 `false/NULL <-> true` 間變化時，只增刪對應的項目。

### 向量索引

- `KvHnsw`：鄰接行、向量行、墓碑行與待合併佇列的鍵區間，Mode A 作用域天然隔離。
- `KvHnswIndex::put_node`、`enqueue`、`flush_delta`、`mark_tombstone`、`search`：寫入、合併、墓碑與檢索；檢索在稀疏圖上用有界鄰域補全，不會退化為全量向量掃描。
- `KvHnswIndex::with_logical_prefix`：以呼叫端邏輯前綴替換 SQL 實體表前綴，供 Valkey Search 等非 SQL 引擎在獨立組織與回收域共用同一實作。
- `KvHnswIndex::with_hnsw_params`：指定首次寫入設定行時使用的 `M` 與 `EF_CONSTRUCTION`。
- `UpperLayerCache`：基於 `BoundedLru` 的鄰接行唯讀快取；命中時不額外讀取墓碑行，合併只使被改寫的鍵失效。

### 線上回填

- `IndexState`：`Absent`、`DeleteOnly`、`WriteOnly`、`WriteReorg`、`Public`。
- `Maintainer::on_insert`、`on_delete`、`backfill`：依狀態決定是否維護寫入與刪除。
- `write_reorg_batch`：在一個 TiKV 交易中寫入有界數量的歷史項目；一階段提交回傳 `one_pc_commit_ts` 時直接結束，不補發 `Commit`。兩階段提交取 `min_commit_ts` 與 `tso` 的較大值，提交失敗會盡力回滾鎖。`NULLS DISTINCT` 降級項目不再附加 `Assertion::NotExist`，重複回填不會誤判唯一衝突。
