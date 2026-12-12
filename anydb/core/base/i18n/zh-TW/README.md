# anydb_base

anydb 各層共用的基礎類型：租戶與物件標識、權限位、鍵區間、版本戳、PostgreSQL 數值、零複製 `Datum`、列式微批次與統一錯誤。

它只依賴 `anydb_int`，不做 IO。上層用它描述租戶隔離、鍵空間邊界、線上類型與失敗語義。

`OwnedDatum`、`SqlDecimal` 與時間戳類型同時被 SQL 引擎、`core/tuple` 行編碼和 `kv/tikv` 解碼路徑使用，因此高精度十進制與時間依賴保持在 crate 級共享，不按 SQL 方言拆分特性。

## 使用

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 號租戶保留給系統目錄，業務租戶必須非零。
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // 半開區間 [prefix, strinc(prefix))；全 0xFF 前綴延伸到鍵空間末尾。
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric 支援 NaN 與正負無窮。
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 列式微批次保存定寬列，並用獨立位圖記錄空值。
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## 介面

### 標識與權限

- `TenantId`：`u64` 租戶標識，`SYS` 為 0 並保留給系統目錄；`check_user` 拒絕系統租戶。
- `DatabaseId`、`SchemaId`、`TableId`、`ScopeId`、`ColId`、`IndexId`、`RoleId`、`Oid`：四級命名空間與目錄物件標識（`ScopeId` 用於 Mode A 共享範本前導隔離，`ColId` 同時用作 Fory Tag ID）。
- `RoleScope`：角色行政廣度，`ClusterSuperuser`、`TenantAdmin`、`DatabaseScoped`，全倉庫唯一定義，`to_u8` / `from_u8` 供元資料編解碼。
- `StorageEpoch`：儲存代際，`advance` 用於 O(1) 截斷與隔離舊任務。
- `PrivFlag`：`USAGE`、`CREATE`、`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`TRUNCATE`、`REFERENCES`、`TRIGGER`、`MAINTAIN` 權限位，支援位運算與 `ALL` 組合。

### 儲存分層

- `StorageTier`：`Hot`、`Hybrid`、`Cold`，熱路徑預設 `Hot`。
- `TierWritePolicy`：`ReadWrite`、`AppendOnly`、`ReadOnly`。
- `TierPolicy`：`Copy` 的分層與寫策略，`HOT_ONLY` 為零開銷預設值，`is_hot_only` 與 `allows_write` 為 `const fn`；`Cold` 或 `ReadOnly` 均拒絕寫入。

### 鍵區間

- `KeyBound`：`Unbounded`、`Included`、`Excluded` 三種端點。
- `KeyRange`：半開區間 `[begin, end)`，提供 `new`、`checked`、`all`、`prefix_range`、`contains`、`is_empty` 與 `fingerprint`。
- `strinc`：前綴的緊鄰後繼；空前綴或全 `0xFF` 前綴返回 `None`。

### 版本與鍵空間

- `Tso`：TiKV PD 分配的 64 位單調 Timestamp Oracle（高 46 位物理毫秒 + 低 18 位邏輯計數器），提供 `compose`、`physical_ms`、`logical`、`to_be_bytes` / `from_be_bytes`。
- `KeyspaceId`：校驗 TiKV API v2 的 24-bit 叢集 keyspace ID（上限 `MAX_KEYSPACE_ID = 0x00FF_FFFF`），`api_v2_prefix` 輸出 4 位元組 `[b'x', b2, b1, b0]`；`api_v2_upper_bound` 給出排他上界，末位 keyspace 返回 `[b'y']` 以匹配 TiKV 的非空 `end_key` 規則。
- `KeyPrefix`：內聯棧儲存的物理鍵前綴（`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`），提供 `from_keyspace`、`from_slice`、`pack` / `strip`、`pack_range` 與 `range`。
- `RootScope`：TiKV 叢集級根隔離域，包含 `Default`（`"anydb"`）、`Named`（`named` 構造並校驗非空且不含 `'/'`）與 `Id(KeyspaceId)`。

### 數值與類型

- `PgNumeric`：有限十進制加 `NaN`、`Infinity`、`-Infinity`，排序遵循 PostgreSQL；支援解析、格式化與半遠離零捨入。
- `SqlType`：PostgreSQL 19 內建類型、無符號與高位寬擴展類型（`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`），以及 MariaDB 與 Oracle 的 `year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob`；`oid` / `from_oid` 雙向映射，擴展類型同時提供陣列 OID 的正反映射。
- `OidMap`：PostgreSQL 原生 OID 與固定擴展區間 `EXT_BASE`。

### 資料模型

- `Datum<'a>`：借用文字、位元組串與數值，零複製解碼；另有 `Date`（Unix 紀元天數）、`Time` / `TimeTz`（微秒）、`Interval`、`Vector`、`Oid` 與 `Jsonb`。
- `OwnedDatum`：擁有文字、位元組串與向量，可重新借出為 `Datum`。
- `PgInterval`：PostgreSQL `interval` 的月、日與微秒三段表示，月與日是日曆量而非固定時長。
- `RowSlice<'a>`：`SmallVec` 內聯 16 個值的行。
- `BatchChunk`：定寬列緩衝、空值位圖與 `SelVec` 活躍行選擇；`SelVec` 支援全選與位掩碼。

### 超時

- `TimeoutKind`：語句、事務、事務內閒置、鎖等待與會話閒置五種超時，`sqlstate` 與 `message` 對應 PostgreSQL 19 的 SQLSTATE 和原文，`is_fatal` 區分 `ERROR` 與 `FATAL`。
- `TimeoutCeiling`：租戶、資料庫或角色任一層施加的硬上限，`strict_multi_tenant` 給出多租戶隔離的預設值；`0` 表示該層不設限。`validate_child` 拒絕寬於父層的子層配置，`validate_explicit_set` 在父層非零時同時拒絕越界值與顯式 `0`（改用 `RESET` 繼承），`clamp_to` 在執行時依父層收緊既有配置。
- `TimeoutCfg`：會話請求的超時值，`0` 表示未請求，不能繞過任何非零上限。
- `EffectiveTimeout`：`resolve` 取會話請求與租戶、資料庫、角色四層中的最小非零值；`lock_ttl_cap_ms` 只由後三層決定，不存在行程級全域上限。
- `resolve_conn_limit`：取租戶、資料庫、角色三層中最小的有效連線上限，`0` 與負數表示該層不限或繼承，三層都不設限時返回 `0`。
- `TimeoutBudget`：語句、事務與鎖三組 `Instant` 截止時間，提供 `effective_deadline`、`remaining_ms`、`remaining_dur` 與 `expired_kind`；平局時鎖優先，事務超時因 `FATAL` 優先上報。

### 錯誤與工具

- `Error`：分類錯誤，`sqlstate` 映射 PostgreSQL SQLSTATE，`is_retryable` 標記可重試衝突，`to_pg_diag` 轉為線上診斷。
- `PgDiag`：映射 PostgreSQL v3 `ErrorResponse` 的 `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` 欄位，提供 `with_detail`、`with_hint`、`with_position`、`with_object` 及高頻報錯建構器。
- `pg_err`：由 `tool/pgErrSync.js` 從 PostgreSQL 19 生成的 269 個 SQLSTATE 常數與 3603 條報錯範本；`lookup_errmsg_sqlstate` 依字面量片段匹配訊息並返回 SQLSTATE。
- `Result<T>`：固定使用 `Error` 的結果別名。
- `crc32`、`now_us`：記錄校驗與微秒級粗粒度時鐘。
