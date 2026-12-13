# anydb_sysview

PostgreSQL 19 的虛擬系統目錄：實時合成 `pg_catalog` 與 `information_schema`，不落盤、不複製、不等待同步。

它解決多租戶情境下系統表膨脹的問題：一百萬張表不會產生一百萬列實體目錄，客戶端看到的物件始終與目前目錄一致。

## 掃描

`VirtualSysTableScan` 依區塊串流輸出列。枚舉時記憶體恆定；條件 `oid = X`、`attrelid = X` 或 `(relnamespace, relname)` 會被解析為一次 `SYS_META_OID` 點查，不會遍歷整個命名空間。

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth` 的 `RoleScope` 決定實體可見範圍：資料庫層級角色只讀取目前資料庫，租戶管理員讀取整個租戶，叢集超級使用者跨租戶。跨租戶隔離不依賴 SQL `WHERE`。

靜態字典在編譯期生成：`pg_type`、`pg_proc`、`pg_operator`、`pg_am`、`pg_cast`、`pg_language`、`pg_collation`、`pg_tablespace` 等，查詢不配置堆記憶體。

## 目錄涵蓋

- 核心目錄包含 PG 17/18/19 欄位演進：`pg_constraint.contype = 'n'`、`conenforced`、`conperiod`、`pg_database.datlocale`、`pg_class.relallfrozen`、`pg_class.relrowsecurity` 反映表的列安全開關、`pg_attribute.attgenerated`，以及隱式 `tableoid`、`xmin`。
- 序列、約束、預設值、策略與觸發器的 OID 由同一張快照級分配表依固定順序生成：FNV-1a 種子加線性探測，先保留已儲存的 OID，多個物件永不重號。
- `pg_roles`、`pg_user`、`pg_authid` 與 `pg_db_role_setting` 由租戶角色目錄合成：連線上限、有效期與權限標誌取自角色中繼資料，資料庫與角色的超時上限分別投影為設定列；來源未提供角色中繼資料時回退為會話自身角色。
- `pg_database.datconnlimit` 反映資料庫連線上限，`0`（繼承/不限）對應為 `-1`。
- 監控視圖涵蓋 pgAdmin 4 儀表板與物件樹：`pg_stat_activity`、`pg_stat_gssapi`、`pg_stat_ssl`、`pg_stat_database`、`pg_stat_all_tables`、`pg_statio_all_*`、`pg_statio_all_sequences`、`pg_stat_replication`、`pg_stat_subscription`、`pg_stat_subscription_stats` 等。`rolbypassrls` 反映角色的真實 `BYPASSRLS` 屬性，超級使用者回退為真。
- 完整 `information_schema`：`tables`、`columns`、`views`、`schemata`、`table_constraints`、`key_column_usage`、`routines`、`parameters`、`triggers`、`sequences` 等。
- `pg_trigger` 由外鍵產生內部觸發器列，`pg_policy`/`pg_policies` 投影策略命令、寬鬆或限制模式與角色清單，`pg_policies.schemaname` 由表所屬模式解析；`information_schema.triggers` 與 `information_schema.sequences` 由表與序列目錄實時合成。

## 計費視圖

`pg_stat_tenant_usage`（9001）至 `pg_billing_current`（9005）為唯讀虛擬視圖，每租戶零儲存。

`storage_byte_sec` 使用 `u128` 與延遲結轉：閒置資料庫不寫入空桶，讀取時以目前邏輯大小乘以經過的秒數。`pg_stat_tenant_usage` 將同一租戶的全部可見資料庫彙總為一行；`pg_billing_current` 的 `storage_gb_month`、`storage_gib_month` 同樣基於結轉後的位元組秒計算。

## 系統函數

`SysFuncEval` 評估 `version()`、`current_database()`、`current_setting()`、`set_config()`、`format_type()`、`pg_get_expr()`、`pg_get_viewdef()`、`pg_get_triggerdef()`、`pg_get_ruledef()`、`pg_get_partkeydef()`、`pg_get_partbounddef()`、`pg_size_pretty()`、權限與描述函數等。觸發器、規則與分區描述符透過 `MetaSource` 的選填方法依 OID 查詢，索引與約束搜尋涵蓋會話的可見作用域（租戶管理員與叢集超級使用者可跨資料庫），缺失時傳回未找到錯誤。`pg_get_viewdef` 同時接受視圖 OID；`pg_database_size` 在目前可見資料庫中搜尋，並計入索引位元組。`set_config` 的修改在同一會話內可見。
