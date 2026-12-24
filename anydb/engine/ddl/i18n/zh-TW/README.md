# anydb_ddl

anydb 的線上 DDL 與實體化檢視重新整理層。

`DdlJob` 依 `hash64(org_id)` 分散至 `SYS_DDL_JOB` 的多個分片，不同組織的 `CREATE`、`ALTER`、`DROP` 各走各的鍵，沒有全域鎖，也沒有熱點行。

`TRUNCATE` 與 `DROP TABLE` 只在一個目錄事務中交換實體表號或作用域、移除表描述，並把舊的行區間與所有索引區間寫入 GC 佇列。區間銷毀由每個 Keyspace 的 `GcCoordinator` 驅動：僅當 PD API v2 的 GC 安全點與服務安全點都超過 `drop_ts` 後，才呼叫 `unsafe_destroy_range`，因此前台耗時與表大小無關。

`CREATE INDEX` 依 `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` 四階段推進：`WriteOnly` 起新寫入維護索引，`WriteReorg` 期間以有界事務回填存量行，只有 `Public` 對最佳化器可見，每個階段的進度都寫入 `SYS_DDL_JOB`。

`ADD COLUMN DEFAULT <常量>` 只更新 `ColumnMeta::default_val` 並遞增 `table_version`；讀取端依預設值補欄，無需掃描。`random()`、序列等易變預設值改為有界批次回填。

`ALTER TABLE` 只重寫目錄描述與 OID 映射，禁止變更實體表號或作用域；變更實體身分必須使用 `TRUNCATE`。

共用 Region 的 Mode A 表使用 `StaleRead(target_ts)` 加事務差異回寫，不凍結 Region；僅獨佔實體表在管理員授權且 `target_ts >= gc_safe_point` 時呼叫 Region 級 flashback。

實體化檢視支援原子換表全量重新整理，以及基於唯一鍵外連接的並行重新整理。並行重新整理依唯一鍵分頁讀取兩側快照，以有界事務提交最小差異，不把任一快照整體讀入記憶體。CDC 增量維護只接受代數可維護的查詢，並以 `SYS_IVM_LEASE` 單寫者租約閘欄多節點重新整理。

所有目錄寫入與其 `commit_ts` 同事務提交，CDC 觀察到的結構變更與 DML 嚴格依提交順序排列。

## 使用

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // 同一組織的 DDL 串行，其他分片不受影響。
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## 介面

### 分片佇列

- `DdlQueue::new`、`shard_of`：依組織散列至固定分片。
- `DdlQueue::submit`、`next`、`pending`、`complete`：寫入、讀取與刪除分片內的任務。
- `DdlQueue::try_lease`：租用單個分片；不同分片可以同時被租用。

### 表重建與回收

- `DdlExecutor::truncate_table`：Mode B 分配新實體表號，Mode A 推進作用域，傳回舊區間對應的 GC 任務。
- `DdlExecutor::drop_table`：移除表描述與 OID 映射，並登記所有區間。
- `DdlExecutor::alter_table`：遞增表版本並原子重寫描述與 OID 映射；實體身分變化會被拒絕。
- `DdlExecutor::create_index`：線上建立索引，傳回最終描述、回填行數、`job_id` 與分片；失敗時把任務標記為 `Failed`，已提交的階段可據此續跑。
- `DdlOutcome.reset_byte_li` / `ResetTableByte`：`DROP`、`TRUNCATE` 在提交時清零對應表的邏輯位元組計數，計費側無需等待漂移對帳。
- `GcQueue::enqueue`、`drain`、`advance_and_drain`：僅在安全點超過 `drop_ts` 後刪除區間。
- `GcQueue::acquire_lease`：透過目錄行的比較並寫取得或續租；並行競爭時只有一個核心成功，過期租約以更高 `lease_epoch` 閘欄。
- `prefix_next`、`table_range`：無溢出的區間上界，`i64::MAX` 時結束於 `b'u'`。

### 欄與恢復

- `DdlExecutor::add_column`：常數預設值直接寫目錄；易變預設值傳回 `BackfillJob`。
- `DdlExecutor::run_backfill`：沿本地 Region 快取切分掃描任務，以批次重寫存量行；請求帶 `not_fill_cache` 與 `internal_ddl` 來源，寫衝突時縮小批次重試，批次間協同讓出調度，整體受 `TimeoutBudget` 約束。
- `DdlExecutor::flashback_shared`：`StaleRead` 掃描加差異回寫，行與所有二級索引在同一事務恢復，不凍結 Region。
- `DdlExecutor::flashback_isolated`：驗證管理員授權與安全點後，呼叫 `RegionFlashbackHook`。
- `load_table`：依目錄物件鍵讀取最新的表描述。

### 實體化檢視與增量維護

- `MatView`：檢視識別、名稱、可見實體表、單調重新整理代數、是否已填充與候選唯一索引清單；`MatView::new` 建立已填充檢視，`MatView::new_without_data` 建立未填充檢視。
- `UniqueIndex`、`UniqueIndexSpec`：並行重新整理所需的唯一索引描述；只有有效、非部分、非延遲、非表達式的簡單欄位唯一索引可用於差異配對。
- `validate_concurrent`：拒絕未填充檢視或缺少合適唯一索引的並行重新整理，傳回 `55000`。
- `refresh_full`：原子交換 `phys_table_id`，將舊表區間交給 `DestroyHost` 延遲回收，並推進重新整理代數。
- `refresh_concurrently`：依唯一鍵分頁讀取新舊快照，以有界事務提交最小差異；`begin_refresh` 先佔用依檢視的刷新圍欄，第二個併行刷新直接收到 `RefreshEpochChanged`，中途失敗則釋放圍欄並標記檢視需要全量重載，避免可見表停留在未標記的半刷新狀態。
- `MatViewHost`：負責換表、共享讀取時間戳、分頁快照掃描、單事務差異套用、刷新圍欄佔用與失敗釋放的宿主角色；差異套用必須校驗 `expected_phys_table_id` 與 `expected_refresh_epoch`。
- `ViewShape`、`action_for`：判斷查詢是否可增量維護；單表過濾投影、有界主外鍵內連接與 `COUNT`/`SUM`/`AVG` 產生 `Delta`，其餘情況則回退至全量刷新。
- `ivm_lease_key`：增量維護租約位於 `SYS_IVM_LEASE`，鍵由組織、資料庫與檢視組成。
- `acquire`、`renew`、`mark_applied`、`release`：以比較並寫維護租約；`acquire` 拒絕零所有者哨兵（回傳 `22023`），過期租約由較高 epoch 接管的實體接手，舊寫者於下一次寫入時被圍欄攔截。
