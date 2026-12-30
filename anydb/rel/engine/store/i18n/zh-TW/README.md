# anydb_store

anydb 的行儲存與事務路由。

行資料按 TiKV Row Format v2 編碼並附帶 CRC32 校驗；`values` 內是去標籤的 v2 載荷（整數按最小寬度小端、浮點用 8 位元組可比編碼、文字與向量為原始位元組），與 TiKV `write_v2_as_datum` 對齊，校驗位元組則按 `encode_for_checksum` 的 `i64_le`、`u64_le`、`u32_le(len) || raw` 規範計算。校驗直接對原始載荷切片重算，部分欄投影不會解碼或複製未請求的欄。讀取時按欄掩碼投影，缺失欄自動取 `ColumnMeta::default_val`，因此 `ADD COLUMN DEFAULT <常數>` 不需要重寫存量行。

Mode A 共享表的每個讀寫鍵都帶 `_scope_id`，掃描區間鉗制在 `[0x04 || scope, 0x04 || (scope + 1))` 內，組織之間不會串讀。

事務層統一驅動悲觀、樂觀與流水線三種形態：單鍵點鎖使用 `WakeUpModeForceLock`，多鍵批鎖使用 `WakeUpModeNormal`；`FOR SHARE` / `FOR KEY SHARE` 映射為 TiKV 9 共享鎖，`FOR UPDATE` / `FOR NO KEY UPDATE` 映射為排他鎖，均支援 `NOWAIT`、`SKIP LOCKED`。

`READ COMMITTED` 預設開啟 `RcCheckTs`：衝突在 `TimeoutBudget` 內做有界重試；分頁掃描在刷新時間戳時重開整個掃描，避免同一語句跨頁看到不同快照。

`SAVEPOINT` 在本地區疊加層中按深度保存寫入、`NOTIFY` 與每個鍵的鎖強度，回滾子事務只釋放本層新加的列鎖；本層把外層共享鎖升級為排他鎖時，回滾會降級回共享鎖，外層鎖保持不動。待釋放鎖用哈希集合去重，回滾成本與本層鎖數成正比。

`SERIALIZABLE` 透過點讀鍵的 `Mutation::Lock` 與表級 `SYS_SSI_EPOCH` 版本行校驗，在提交時拒絕並發的寫偏斜並回傳 `40001`。讀集鎖與紀元行預寫都帶 `DoConstraintCheck`，避免 TiKV 9 跳過版本衝突檢查。直接呼叫 `SqlTxn::scan*` 時按區間前綴登記紀元：無符號或公共句柄主鍵與 Mode A 作用域在位元組上不可區分，因此同時登記無作用域與候選作用域兩個紀元，避免 Mode B 掃描漏掉表級幻讀。同一表或作用域的紀元只讀取一次。

## 使用

以下示例啟用 `mock` 特性，直接驅動行程內模擬叢集：

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // 寫入留在地區疊加層，提交時才進入 TiKV。
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## 介面

### 行儲存

- `TableStore::new`：綁定表描述與主鍵欄，校驗物理表號與 Mode A 作用域。
- `TableStore::row_key`、`row_range`：帶作用域的行鍵與區間。
- `TableStore::get`、`batch_get`、`scan`：按欄掩碼讀取，缺失欄補目錄預設值；`batch_get` 先查事務疊加層，其餘鍵合併為一次快照批讀，供 `BatchPointGet` 與 `IndexLookUp` 回表使用。
- `TableStore::scan_index`：掃描二級索引；`SERIALIZABLE` 下同時登記表級謂詞版本。鍵區間把 `Included` / `Excluded` 端點轉換為半開掃描邊界。
- `TableStore::put_row`、`insert`、`update`、`delete`：寫入與二級索引維護；`put_row` 不維護索引；`tier_policy` 拒絕寫入時回傳 `Error::ReadOnlyTier`（`25006`）。`insert` 為主行鍵與非降級 `NULL` 唯一索引鍵附加 `Assertion::NotExist`，重複插入由預寫拒絕。刪除與更新複用已讀出的原始行長度，刪除只解碼鍵與謂詞所需欄；覆蓋索引刪除只用 `IndexSpec::key_of` 建構鍵，因此 `INCLUDE` 欄不必進入刪除投影。
- `TableStore::prepare_backfill`：為線上建索引產生可複用的索引規格，供 DDL 回填逐行複用。
- `encode_row`、`decode_row`：Row v2 編解碼；載荷去標籤，`decode_row` 按 TiKV 規範對原始載荷重算 CRC32。

### 事務

- `SqlTxn::begin_mock`、`begin_tikv`：建立事務，`SqlTxnCfg` 指定隔離層級、併發模式、`txn_source` 與逾時預算。`begin_mock` 只在啟用 `mock` 特性時編譯；生產構建預設不引入行程內模擬叢集。
- `SqlTxn::get`、`batch_get`、`scan`、`put`、`delete`：點讀先查疊加層，再讀 TiKV 快照；`batch_get` 只把未命中疊加層的鍵送入一次批量快照讀；掃描分頁讀取並合併地區寫入，地區刪除不會讓結果少於 `limit`；流水線刷寫後的範圍掃描回傳不支援。
- `SqlTxn::lock_key_li`、`get_for_update`：按 `LockStrength` 與 `LockWait` 加鎖；`NoWait` 回傳 `55P03`，`SkipLocked` 跳過衝突鍵。
- `SqlTxn::savepoint`、`release_savepoint`、`rollback_to_savepoint`、`notify`：子事務寫入與通知緩衝；基礎深度不記錄疊加上層撤銷日誌，`RELEASE` 與 `ROLLBACK TO` 直接移出子事務日誌並併入父層，不為每個鍵做複製。
- `SqlTxn::flush_chunk`：僅在無悲觀鎖且無保存點時啟用流水線刷寫；刷寫後拒絕 `ROLLBACK TO SAVEPOINT`。
- `SqlTxn::commit`、`rollback`：提交前執行 SSI 校驗，回滾時立即釋放全部鎖。真實 TiKV 使用 `start_ts` 上的 `RcCheckTs` 點讀集一次性偵測並發提交，不再額外申請 PD 時間戳；模擬器查詢本機版本表。
- `SqlTxn::attach_schema_validator`：掛接節點本機租約證明；租約有效且版本一致時，提交將跳過目錄讀取，過期或版本不符時則回退至權威的目錄柵欄檢查。
- `SqlTxn::record_usage`、`usage_pending`、`TxnUsageBuf`：依保存點深度記錄 `UsageDelta`（行字節、索引字節、寫入行數）；`RELEASE` 合併、`ROLLBACK TO` 捨棄，僅在 `COMMIT` 的 `TxnOutcome.usage` 中折疊。

### 狀態與錯誤

- `IsolationLevel`：`ReadCommitted`、`RepeatableRead`、`Serializable`。
- `TxnStateTag`：`Idle`、`Active`、`Failed`；失敗後僅允許回滾，錯誤碼 `25P02`。
- `Error::sqlstate`：`40001` 序列化失敗、`55P03` 鎖不可用、`57014` 語句超時、`25P04` 事務超時、`25P03` 事務內閒置超時、`25006` 唯讀分層、`0A000` 不支援；包裝的目錄與索引錯誤沿用其自身 SQLSTATE，且與 `to_pg_diag().sqlstate` 一致。
