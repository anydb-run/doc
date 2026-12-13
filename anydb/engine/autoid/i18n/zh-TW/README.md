# anydb_autoid

anydb 的自適應自增 ID 分配與有界記憶體窗口。

每條序列在記憶體保留一段已領取的 ID，普通插入不再存取 TiKV；窗口耗盡時才用一次條件更新領取下一段。步長從 8 起步，若在 1 分鐘內耗盡則翻倍，閒置逾時後按實際用量收縮，既讓批次插入保持少量 RPC，也把重啟或逐出後的空洞壓到很小。

窗口儲放在固定容量的 LRU 中，單核最多常駐 `65536` 條序列，因此租戶數量增長不會推高堆記憶體。

## 使用

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // 衝突重試未消費的最後一個 ID 時原位回收，不留空洞。
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // 多行 INSERT 一次領取連續區間。
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` 由呼叫端傳入，測試可精確控制 TTL 邊界；生產環境用單調毫秒時鐘。

## 介面

### 窗口與步長

- `AutoIdKey`：由 `AutoIdKey::system(kind, tenant_id, db_id)` 或 `AutoIdKey::column(tenant_id, db_id, table_id, col_id)` 建構；欄序列把 31 位表編號與 32 位欄編號編碼進 `seq_id`，系統識別域用最高位標記。`from_raw(tenant_id, db_id, seq_id)` 從 `SYS_AUTOID` 解出的三元組重建同一個鍵。
- `AutoIdKind`：`Int2` / `Int4` / `Int8` 對應 SQL 序列；`Oid`、`PhysTable`、`Tenant`、`Database`、`Schema`、`Table`、`Scope`、`View`、`Sequence`、`RowId`、`GinDoc`、`GcTask`、`DdlJob` 對應叢集全域識別域。
- `AutoIdCfg`：`max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- 冷啟動 `step = 8`；窗口在 TTL 內耗盡則 `step = (step * 2).min(max_step)`。
- TTL 過期但窗口未耗盡時丟棄剩餘 ID：未消費或閒置超過兩個 TTL 重置為 8；已消費過半保持原步長，避免閾值附近振盪；否則按 `used.next_power_of_two()` 收縮一級。
- 每次領取都按 `type_max - current` 鉗制，絕不超過欄型上限；真正耗盡後回傳 `AutoIdErr::Overflow`，SQLSTATE 為 `22003`。

### 有界快取

- `BoundedAutoIdCache`：`hio_slab::Slab` 槽位、侵入式 `u32` 雙向串列與 `ihash::HashMap` 索引；命中、插入、淘汰均為 O(1)。
- 註冊 `hio::try_register_reclaim`，記憶體壓力時裁到半容量；`reclaim(target_cnt)` 可主動裁剪。
- `sweep_expired(now_ms)` 清理閒置窗口；`invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` 用於 DROP 與遠端 DDL 失效，`clear()` 清空全量快取。
- 同一熱鍵的並發分配經本機 `SingleFlight` 合併為一次儲存 RPC，等待者共享新窗口。

### 批次與生命週期

- `alloc_batch(key, kind, count, now_ms)`：快取餘量足夠時直接切分；不足時按 `step.max(count.next_power_of_two()).max(count)` 單次領取，保證回傳連續區間且嚴格遞增；型別餘量不足時回傳 `Overflow`，並保留快取中剩餘 ID 供單行分配。
- `try_rollback_last(key, allocated_id)`：僅當該 ID 仍是本機窗口最後一個已交付值時回退 `next`，供 `ON CONFLICT` 重試使用。
- `rebase(key, kind, min_next_val, now_ms)`：單調推進儲存水位，並用回傳水位同步本機窗口；顯式 `INSERT`、`setval`、`RESTART` 之後不會碰撞。本機窗口末端同步抬高到水位，到達型別上限後不再發起無謂的儲存請求。

### 儲存

- 鍵為 `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`。
- `TiKvAutoIdStore`：在 `SYS_AUTOID` 上按同一 `start_ts` 先讀後寫，缺失行使用 `Assertion::NotExist`，存在行使用 `Assertion::Exist`；衝突後按 1–16 毫秒的有界抖動退避重試，最多 16 輪，耗盡回傳 `40001`。
- `AutoIdStore::fetch_add_budget`：把呼叫端的語句 `TimeoutBudget` 傳入讀、預寫與提交，在每輪開始前檢查截止時間，逾時回傳 `57014`。
- `MemAutoIdStore`：單執行緒記憶體實作，供測試與單機執行；`pause_next_fetch()` 是僅記憶體實作暴露的確定性測試鉤子。
- `SysIdAllocator`：在同一個自適應窗口快取之上提供表、模式、檢視、序列、OID、行號、GIN 文件號、GC 任務號與 DDL 作業號分配；所有無狀態節點共享同一水位行。
