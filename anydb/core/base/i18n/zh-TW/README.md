# anydb_base

anydb 各層共用的基礎類型，包括組織與物件識別碼、權限位元、鍵值範圍、版本時間戳、PostgreSQL 數值類型、零拷貝 `Datum`、欄位式微批次以及統一錯誤處理。

它僅依賴 `anydb_int`，且不執行任何 I/O 操作。上層可利用它來描述組織隔離、鍵空間邊界、傳輸類型與錯誤語義。

`OwnedDatum`、`SqlDecimal` 與時間戳類型同時被 SQL 引擎、`core/tuple` 列編碼以及 `kv/tikv` 解碼路徑使用。因此，高精度數值與時間相關依賴仍維持在 crate 層級共用，不會依 SQL 方言拆分成不同功能模組。

## 使用方式

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 組織 0 保留給系統目錄；業務組織必須為非零值。
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // 半開區間 [prefix, strinc(prefix))；全為 0xFF 的前綴會延伸至鍵空間結尾。
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL 數值類型支援 NaN 以及正負無限大。
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 欄位式微批次儲存固定寬度的欄位，並使用獨立的位圖記錄空值。
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## 介面

### 身分與權限

- `OrgId`：`u64` 類型的組織識別碼；`SYS` 為 0，保留給系統目錄。`check_user` 會拒絕系統組織。
- `DatabaseId`、`SchemaId`、`TableId`、`ScopeId`、`ColId`、`IndexId`、`RoleId`、`Oid`：四階層命名空間與目錄物件識別碼（`ScopeId` 為 Mode A 共用範本提供前置隔離；`ColId` 同時也可作為 Fory Tag ID）。
- `RoleScope`：角色的管理範圍——`ClusterSuperuser`、`OrgAdmin`、`DatabaseScoped`。它在整個倉庫中僅有單一定義；`to_u8` / `from_u8` 可用於元資料的編碼與解碼。
- `StorageEpoch`：儲存世代。`advance` 可用於 O(1) 截斷操作，並隔離過期任務。
- `PrivFlag`：對應 `USAGE`、`CREATE`、`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`TRUNCATE`、`REFERENCES`、`TRIGGER` 與 `MAINTAIN` 的權限位元，支援位元運算以及 `ALL` 組合。

### 儲存層級結構

- `StorageTier`：`Hot`、`Hybrid`、`Cold`；熱路徑預設為 `Hot`。
- `TierWritePolicy`：`ReadWrite`、`AppendOnly`、`ReadOnly`。
- `TierPolicy`：`Copy` 的分層與寫入策略；`HOT_ONLY` 為零開銷預設；`is_hot_only` 與 `allows_write` 為 `const fn`；`Cold` 或 `ReadOnly` 均拒絕寫入。

### 金鑰範圍

- `KeyBound`：三種端點類型——`Unbounded`、`Included`、`Excluded`。
- `KeyRange`：半開區間 `[begin, end)`；提供 `new`、`checked`、`all`、`prefix_range`、`contains`、`is_empty` 與 `fingerprint`。
- `strinc`：前綴的緊接著手；空前綴或全 `0xFF` 前綴回傳 `None`。

### 版本與金鑰空間

- `Tso`：由 TiKV PD 分配的 64 位元單調時間戳記（高 46 位元為實體毫秒 + 低 18 位元為邏輯計數器）；提供 `compose`、`physical_ms`、`logical`、`to_be_bytes` / `from_be_bytes`。
- `KeyspaceId`：驗證 TiKV API v2 的 24 位元叢集金鑰空間 ID（上界 `MAX_KEYSPACE_ID = 0x00FF_FFFF`）；`api_v2_prefix` 輸出 4 位元組 `[b'x', b2, b1, b0]`；`api_v2_upper_bound` 給出排他上界，對最後一個金鑰空間回傳 `[b'y']` 以符合 TiKV 的 `end_key` 非空規則。
- `KeyPrefix`：行內堆疊（`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`）中的實體金鑰前綴；提供 `from_keyspace`、`from_slice`、`pack` / `strip`、`pack_range` 與 `range`。
- `RootScope`：TiKV 叢集層級的根隔離範圍，包含 `Default`（`"anydb"`）、`Named`（透過 `named` 建構；驗證非空且不含 `'/'`）與 `Id(KeyspaceId)`。

### 數值與型別

- `PgNumeric`：有限十進位數以及 `NaN`、`Infinity`、`-Infinity`；排序遵循 PostgreSQL；支援解析、格式化與遠離零的四捨五入。
- `SqlType`：PostgreSQL 19 內建型別、無符號與寬度擴展型別（`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`），以及 MariaDB 和 Oracle 的 `year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob`；`oid` / `from_oid` 為雙向映射，擴展型別亦附帶正向／反向陣列 OID 映射。
- `OidMap`：PostgreSQL 原生 OID 及固定擴展範圍 `EXT_BASE`。

### 資料模型

- `Datum<'a>`：以借用方式持有文字、位元組字串與數值，進行零複製解碼；另包含 `Date`（自 Unix 紀元起的日數）、`Time` / `TimeTz`（微秒）、`Interval`、`Vector`、`Oid` 與 `Jsonb`。
- `OwnedDatum`：擁有文字、位元組字串與向量的所有權，可再借用為 `Datum`。
- `PgInterval`：PostgreSQL `interval` 的三元素表示，分別以月、日與微秒計量，其中月與日為日曆量而非固定時長。
- `RowSlice<'a>`：在 `SmallVec` 內聯存儲 16 個值的行。
- `BatchChunk`：定寬欄位緩衝區、空值位圖，以及用於活躍行選擇的 `SelVec`；`SelVec` 支援全選與位掩碼。

### 逾時

- `TimeoutKind`：五種逾時類別——陳述式、交易、交易閒置、鎖等待与会話閒置。`sqlstate` 和 `message` 分別對應 PostgreSQL 19 的 SQLSTATE 與原始訊息文字；`is_fatal` 用以區分 `ERROR` 與 `FATAL`。
- `TimeoutCeiling`：在組織、資料庫或角色層級設定的硬性上限。`strict_multi_org` 提供多組織隔預設值；`0` 表示該層級無限制。`validate_child` 拒絕子層級比父層級寬鬆的設定；`validate_explicit_set` 拒絕超出範圍的值，以及在父層級非零時顯式設定 `0`（應改用 `RESET` 繼承）；`clamp_to` 在執行時將現有設定收緊至父層級上限。
- `TimeoutCfg`：會話請求的逾時值；`0` 表示未請求，且無法繞過任何非零上限。
- `EffectiveTimeout`：`resolve` 從會話請求、組織、資料庫與角色四個層級中取得最小的非零值；`lock_ttl_cap_ms` 僅由後三個層級決定，不設程序層級的全域上限。
- `resolve_conn_limit`：從組織、資料庫與角色層級中選取最小的有效連線上限；`0` 或負值表示該層級無限制或繼承。若三個層級均未設定上限，則回傳 `0`。
- `TimeoutBudget`：針對陳述式、交易與鎖的三組 `Instant` 截止時間，對外提供 `effective_deadline`、`remaining_ms`、`remaining_dur` 與 `expired_kind`。平手時，鎖逾時優先；交易逾時因屬 `FATAL` 故最先呈現。

### 錯誤與工具

- `Error`：分類錯誤。`sqlstate` 對應 PostgreSQL SQLSTATE，`is_retryable` 標記可重試的衝突，`to_pg_diag` 轉換為網路封包層診斷資訊。
- `PgDiag`：對應 PostgreSQL v3 `ErrorResponse` 的 `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` 欄位；提供 `with_detail`、`with_hint`、`with_position`、`with_object` 以及常見錯誤情境的建構函式。
- `pg_err`: 由 `tool/pgErrSync.js` 根據 PostgreSQL 19 生成的 269 個 SQLSTATE 常數與 3,603 個錯誤訊息範本；`lookup_errmsg_sqlstate` 以文字片段比對訊息，並回傳 SQLSTATE。
- `Result<T>`: 一個始終使用 `Error` 的結果別名。
- `crc32`, `now_us`: 記錄校驗碼與具有微秒級解析度的粗粒度時鐘。
