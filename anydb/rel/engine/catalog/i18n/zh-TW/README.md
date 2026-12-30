# anydb_catalog

anydb 的無限 `u64` 目錄、單軌 `phys_table_id` 實體佈局與毫秒級失效。

`OrgId -> DatabaseId -> SchemaId -> TableId` 四級命名空間沒有上限，原資料儲存在 `phys_table_id` 為 `1..=1023` 的保留系統表中，可依需點查單一物件，駐留記憶體只與熱點表數量相關。


## 使用

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

全域識別碼統一由 `anydb_autoid::SysIdAllocator` 分配，目錄層不再持有本機分配器。

## 介面

### 命名空間與系統表

- `SYS_META_DB`、`SYS_META_SCHEMA`、`SYS_META_OBJ`：按 `(org, database, schema, table)` 組織點查行。
- `SYS_META_OID`：`(org, database, oid) -> obj_key` 反向查詢；`1..=16383` 固定保留給內建引導物件，使用者物件由 `16384` 開始。
- CDC 原資料區間為 `[SYS_META_DB, 64)`，包含資料庫、模式、物件、反向 OID、角色表與組織系統表；`meta_stream_range` 以九位元組表前綴作為邊界，同時涵蓋 `_r` 行空間與 `_i` 索引空間。
- 協調表位於 `[64, 71]`：`SYS_SCHEMA_VER=64`、`SYS_SCHEMA_DIFF=65`、`SYS_NODE_LEASE=66`、`SYS_DDL_LEASE=67`、`SYS_ADVISORY_LOCK=68`、`SYS_SUB_LEASE=69`、`SYS_CANCEL_SIGNAL=70`、`SYS_CONN_LEASE=71`；高頻的 `SYS_SSI_EPOCH=72`。這些表都不會進入 CDC 原資料流。
- 非 CDC 系統區 `[128, 1024)`：`SYS_STATS=132`、`SYS_AUTOID=133`、`SYS_GC_TASK=134`、`SYS_HNSW_INTENT=135`、`SYS_USAGE_RAW_HOURLY=198`、`SYS_USAGE_DB_SUMMARY=201`、`SYS_USAGE_META_LEDGER=202`、`SYS_USAGE_USER_SUMMARY=203`、`SYS_USAGE_ORG_SUMMARY=204`、`SYS_USAGE_TABLE_END=205`；`is_system_key` 涵蓋整個區段，鍵編解碼以 `org_id_be || db_id_be || ... || node_id` 結尾，支援無鎖依節點更新。
- `SYS_AUTOID`：自動遞增視窗水位，鍵為 `(org, database, seq)`；`autoid_org_prefix` / `autoid_org_end` 提供按組織清理的精確區間。
- `SYS_GC_LEASE`：每個 Keyspace GC 協調者的租約。持有者為 128 位程序唯一識別碼，過期時間以 PD TSO 的實體毫秒為準；`Catalog::acquire_gc_lease` 使用同一個 `start_ts` 完成讀取、過期判定與 CAS 寫入，缺少該行時走 `Assertion::NotExist`。
- `SYS_NODE_LEASE`：節點心跳，記錄節點編號、租約持有者、已套用的 schema 版本與最舊活躍事務的 `start_ts`。

所有系統表都遵循 `b't' || encode_i64(id) || b"_r"`，可直接使用 TiKV 事務、Row v2 與 CDC。目錄與自動遞增層共用同一個提交核心：單區域且鍵數未超過上限時，嘗試一階段提交；命中 `already_committed_ts` 則直接成功；一階段未決時，只讀探測主鍵狀態；進入二階段後，不再針對副鍵發出回滾。

### 單軌 `phys_table_id` 實體佈局

- 實體表、模式、檢視、序列、OID、行號、GIN 文件號、GC 任務號與 DDL 作業號，統一由 `anydb_autoid` 的無狀態單調視窗分配，所有計算節點共用同一個水位行。

### 快取與失效

- `BoundedLru`：`hio_slab::Slab` 槽位搭配侵入式雙向串列，命中、插入與淘汰皆為 O(1)；槽位表與索引按需增長，閒置回收時裁減並釋放容器。
- `CatalogCache` 儲存 `Rc<TableMeta>` 與方言擴充，命中時零複製；`get_cached` 直接傳回共用條目。
- `CatalogInvalidation`：僅包含五個 `u64` 的 `Copy` 訊息，可透過 `hio` mesh 跨核心廣播；`table_id == 0` 表示清空整個快取，其餘情況只淘汰目標表。`apply_invalidation` 僅借用 `&self`。
- `MetaStream::invalidation`：將九位元組原資料區間內的 CDC 事件投影為失效訊息，非原資料鍵則零配置跳過。

### 原資料模型

- `ColumnMeta`：`col_id >= 1`，`default_val` 支援 Row v2 零重寫補欄，`attgenerated` 區分一般、儲存產生與虛擬產生欄位。
- `ConstraintMeta`：支援 PostgreSQL 17+ 的一等 `NOT NULL` 約束（`contype = 'n'`）以及 `conenforced`、`conperiod`。
- `IndexMeta`：儲存序號表示式位元組、`nulls_not_distinct`、`INCLUDE` 欄與線上狀態。
- `OrgMeta`：`timeout_ceiling` 是組織頂層權威，`max_conn` 限制組織連線數（`0` 為不限），`require_tls` 依組織強制 TLS。
- `DatabaseMeta`：除庫名、所有權者與排序資訊外，新增 `timeout_ceiling` 與 `max_conn`，寫入時不得寬於所屬組織。
- `RoleMeta`：依 `(org_id, role_id)` 儲存、`(org_id, name)` 建名稱索引；包含 `scope`、`allowed_db_id`、登入與建庫/建角色/稽核/複製旗標、`conn_limit`、`rolvaliduntil`、SCRAM 驗證子與 `timeout_ceiling`。不同組織可各自擁有 `app`、`readonly` 等同名角色。
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：寫入時校驗子層不寬於組織，越界回傳 SQLSTATE `42501`，同組織同名角色回傳 `42710`；建立與改名以不存在斷言保證名稱索引唯一，刪除與改名同步維護名稱索引。
- `TableMeta.tier_policy`：冷熱分層與寫策略，預設 `HOT_ONLY`。
- `DatabaseMeta`：補齊 `db_id`、`owner_role_id`、`datlocale`、`datlocprovider`、`encoding`、`collate`、`ctype`。
- 編碼只有一種規範緊湊格式：固定核心欄位後接可選方言 TLV 尾。陣列欄同時保留具體 `*Array` 與 `AnyArray + elem_type` 兩種表示，`elem_type` 無損往返。
- 所有複合寫操作在同一 `start_ts` 內完成讀取校驗與預寫；`register_table` 寫入前記錄觀察到的失效水位，提交後按新鮮度回填快取。
