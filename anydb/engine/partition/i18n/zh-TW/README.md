# anydb_partition

anydb 的宣告式分區層。

`RANGE`、`LIST`、`HASH` 與多層子分區共用一份分區目錄。每個分區擁有獨立的 `phys_table_id`，`DROP PARTITION` 只需銷毀一個物理區間，耗時與歷史行數無關。

分區裁剪不依賴 TiKV 尚未實作的 `TypePartitionTableScan`：規劃器先按謂詞裁剪，再把命中分區展開為有界併發的 `Append`。範圍路由是連續邊界上的二分搜尋，清單路由是一次正規化元組搜尋，雜湊路由是一次取模搜尋。

跨分區 `UPDATE` 在來源、目標物理表不同時禁止一階段提交，統一走一筆 Percolator 交易。實作檢視刷新與 CDC 增量維護見 `anydb_ddl`。

## 使用

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // 命中一個分區時只發一次掃描；命中上萬分區時窗口仍不超過預算。
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## 介面

### 分區目錄

- `SchemeCfg`、`PartitionScheme::new`：宣告分區鍵、策略與根表身份；建構時驗證邊界寬度、型別與重疊。
- `PartitionMeta`：分區名、邏輯表號、物理表號、可選的 `TierPolicy` 覆蓋與生命週期狀態。
- `PartitionDirectory::route`：按每一層的分區鍵路由到葉子分區，供 `INSERT`/`UPDATE` 使用。
- `PartitionDirectory::prune`：按 `PartPred` 裁剪，回傳按範圍順序排列的葉子清單；`Detached` 分區自動排除。
- `PartitionDirectory::attach`、`create_default`：新增分區前掃描 `DEFAULT` 分區的既有行，命中新邊界或明確分區時拒絕。
- `PartitionDirectory::set_tier_policy`：按分區覆蓋表級策略；`Hash` 分區拒絕基於範圍的自動分層。
- `begin_detach`、`poll_detach`、`drop_partition`：兩階段摘除；先拒絕新寫入並等待該分區及其子樹下每個葉子物理表的舊交易排空，再銷毀這些物理表，失敗後可重複呼叫。
- `PartitionDirectory::publication_identity`：`publish_via_partition_root` 為真時邏輯表號取根表，物理表號始終指向葉子分區。

### 扇出與有序早停

- `FanoutBudget`：包裝 `kv/flow` 的自適應窗口，`max_in_flight` 決定單窗併發上限。
- `AppendPlan::execute`：按窗口提交掃描，宿主在窗口內併發執行，窗口數隨分區數線性增長，同時在途掃描數保持有界。
- `AppendPlan::execute_stream`：每完成一頁就把它交給呼叫方消費，不保留歷史分區行；回呼回傳 `ControlFlow::Break` 時立即停止，不再掃描後續分區，並在每輪窗口開始時檢查語句預算。
- `OrderedAppendPlan`：當 `ORDER BY` 以完整範圍分區鍵開頭且沒有殘餘過濾謂詞時，按分區順序掃描並提前終止；預設分區、非範圍策略或非對齊排序自動退回普通 `Append`。短頁未耗盡會被視為宿主違約。

### 跨分區行移動

- `MovePlan`：來源/目標路徑、兩層分區鍵、舊行與新行及其索引項、需要複檢的唯一約束。
- `move_row`：鎖定舊行並驗證其值與計畫中的舊行一致，刪除舊行與索引，驗證目標邊界與唯一約束，插入新行與索引，按 PostgreSQL 順序觸發 `BEFORE UPDATE`、`BEFORE/AFTER DELETE`、`BEFORE/AFTER INSERT` 與 `RETURNING`；`BEFORE UPDATE` 事件同時攜帶 OLD 與 NEW 值。鎖定值不一致時回傳 `40001`，避免移動已被併發修改的行。
- 來源、目標物理表不同時 `MoveTxnReq::forbid_one_pc` 恆為真；後端仍回傳一階段提交時報錯。
- `MoveHost`：交易內加上鎖、讀寫行與索引、唯一性探測、觸發器的 `!Send` 宿主角色。
