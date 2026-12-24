# anydb_base

anydb 各層共用的基礎類型：組織與物件識別碼、權限位、鍵範圍、版本時間戳、PostgreSQL 數值類型、零拷貝 `Datum`、列式微批次以及統一錯誤。

該模組僅依賴 `anydb_int`，不涉及任何 I/O 操作。上層模組使用它來描述組織隔離、鍵空間邊界、網路傳輸類型以及失敗語義。

`OwnedDatum`、`SqlDecimal` 和時間戳類型被 SQL 引擎、`core/tuple` 行編碼以及 `kv/tikv` 解碼路徑並發使用。因此，高精度十進制和時間相關的依賴項在 crate 層面保持共享，不會按 SQL 方言拆分為不同特性。

## 按請求計量 CPU

`cpu::CpuMeter` 在異步任務開始和結束運行時讀取執行緒 CPU 時鐘。掛起等待網路與鎖的時間不計費。託管服務預設組的單次 CPU 限時為 1 秒。

`UsageSlice` 是工作核心交給收集器的固定 128 位元組記錄。`user_id` 為認證時的穩定資料庫使用者號，零表示未歸屬。`cpu_ns` 保留執行緒 CPU 納秒，按使用者彙總後再換算。登入角色和以微秒為單位的診斷計數不參與計費。

## 使用範例

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 組織 0 保留用於系統目錄；業務組織必須為非零值。
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // 左閉右開區間 [prefix, strinc(prefix))；全 0xFF 前綴可擴展至鍵空間末尾。
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL 數值類型支援 NaN 以及正負無限大。
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 列式微批次儲存固定寬度的列，並使用獨立的位圖記錄空值。
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## 介面

### 身分與權限

- `OrgId`：`u64` 類型的組織識別碼；`SYS` 對應 0，保留用於系統目錄。`check_user` 會拒絕系統組織。
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：四層命名空間及目錄物件識別碼。
- `RoleScope`：角色的管理範圍 — `ClusterSuperuser`、`OrgAdmin`、`DatabaseScoped`。該定義在整個程式庫中唯一；提供 `to_u8` / `from_u8` 方法用於元資料的編碼與解碼。
- `StorageEpoch`：儲存世代。`advance` 用於實現 O(1) 截斷並隔離過期任務。
- `PrivFlag`：對應 `USAGE`、`CREATE`、`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`TRUNCATE`、`REFERENCES`、`TRIGGER` 和 `MAINTAIN` 的權限位，支援按位操作以及 `ALL` 組合。

### 儲存層級結構

- `StorageTier`：`Hot`、`Hybrid`、`Cold`；熱路徑預設為 `Hot`。
- `TierWritePolicy`：`ReadWrite`、`AppendOnly`、`ReadOnly`。
- `TierPolicy`：`Copy` 的分層與寫入策略；`HOT_ONLY` 為零開銷預設值；`is_hot_only` 和 `allows_write` 為 `const fn`；`Cold` 或 `ReadOnly` 均拒絕寫入。

### 鍵範圍

- `KeyBound`：三種端點型別——`Unbounded`、`Included`、`Excluded`。
- `KeyRange`：半開區間 `[begin, end)`；提供 `new`、`checked`、`all`、`prefix_range`、`contains`、`is_empty` 及 `fingerprint`。
- `strinc`：前綴的直接後繼；空前綴或全 `0xFF` 前綴回傳 `None`。

### 版本與金鑰空間

- `Tso`：TiKV PD 分配的 64 位單調遞增時間戳預言機（46 位高位物理毫秒 + 18 位低位邏輯計數器）；提供 `compose`、`physical_ms`、`logical`、`to_be_bytes` / `from_be_bytes`。
- `KeyspaceId`：校驗 TiKV API v2 的 24 位叢集鍵空間 ID（上界 `MAX_KEYSPACE_ID = 0x00FF_FFFF`）；`api_v2_prefix` 輸出 4 位元組 `[b'x', b2, b1, b0]`；`api_v2_upper_bound` 回傳排他上界，最後一個鍵空間回傳 `[b'y']` 以符合 TiKV 非空 `end_key` 規則。
- `KeyPrefix`：棧內聯的物理鍵前綴（`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`）；提供 `from_keyspace`、`from_slice`、`pack` / `strip`、`pack_range` 及 `range`。
- `RootScope`：TiKV 叢集級根隔離作用域，包含 `Default`（`"anydb"`）、`Named`（透過 `named` 建構；校驗非空且不含 `'/'`）及 `Id(KeyspaceId)`。

### 數值與型別

- `PgNumeric`：有限小數及 `NaN`、`Infinity`、`-Infinity`；排序遵循 PostgreSQL；支援解析、格式化及半遠離零捨入。
- `SqlType`：PostgreSQL 19 內建型別、無號及寬泛擴展型別（`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`），以及 MariaDB 和 Oracle 的 `year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob`；`oid` / `from_oid` 雙向互轉，擴展型別還攜帶正向/反向陣列 OID 映射。
- `OidMap`：PostgreSQL 原生 OID 及固定擴展範圍 `EXT_BASE`。

### 資料模型

- `Datum<'a>`：借用文字、位元組串及數值實現零複製解碼；還包括 `Date`（自 Unix 紀元起的天數）、`Time` / `TimeTz`（微秒）、`Interval`、`Vector`、`Oid` 及 `Jsonb`。
- `OwnedDatum`：擁有文字、位元組串及向量，可重新借用為 `Datum`。
- 由月、日和微秒三個分量表示的 PostgreSQL `interval` 型別，其中月和日是基於日曆的時間量，而非固定時長的數值。
- 在一個 `SmallVec` 中直接內聯 16 個值的行結構。
- 包含固定寬度欄位緩衝區、空值位圖以及用於活動行選擇的 `SelVec`；`SelVec` 支援全選和位遮罩。

### 逾時

- 五種逾時類別——語句、事務、事務內閒置、鎖定等待和會話閒置。`sqlstate` 和 `message` 對應 PostgreSQL 19 的 SQLSTATE 和原始訊息文字；`is_fatal` 用於區分 `ERROR` 與 `FATAL`。
- 在組織、資料庫或角色層級施加的硬性上限。`strict_multi_org` 為多組織隔離提供預設值；`0` 表示該層級無限制。`validate_child` 會拒絕比父層級更寬容的子層級設定；`validate_explicit_set` 會拒絕超出範圍的數值以及父層級非零時顯式設定的 `0`（如需繼承請使用 `RESET`）；`clamp_to` 在執行時收緊現有設定，使其符合父層級上限。
- 會話請求的逾時值；`0` 表示未請求，且無法繞過任何非零上限。
- `resolve` 選取會話請求、組織、資料庫和角色四個層級中最小的非零值；`lock_ttl_cap_ms` 僅由後三個層級決定，不設程序層級全域上限。
- `resolve_conn_limit`: 選取組織、資料庫和角色層級中最小的有效連線數上限；`0` 或負值表示該層級無限制或繼承上層級。若三個層級均未設定限制，則傳回 `0`。
- 包含語句、事務和鎖定三組 `Instant` 截止時間，提供 `effective_deadline`、`remaining_ms`、`remaining_dur` 和 `expired_kind`。並列時鎖定逾時優先；事務逾時首先觸發，因為其等級為 `FATAL`。

### 錯誤與工具

- 分類錯誤。`sqlstate` 對應 PostgreSQL SQLSTATE，`is_retryable` 標記可重試衝突，`to_pg_diag` 將其轉換為網路傳輸診斷資訊。
- 映射 PostgreSQL v3 `ErrorResponse` 中的 `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` 欄位；提供 `with_detail`、`with_hint`、`with_position`、`with_object` 及常見錯誤場景的構造函式。
- `pg_err`：由 `tool/pgErrSync.js` 從 PostgreSQL 19 生成的 269 個 SQLSTATE 常數和 3,603 條錯誤訊息範本；`lookup_errmsg_sqlstate` 透過文字片段比對訊息並傳回 SQLSTATE。
- `Result<T>`：一個始終使用 `Error` 的結果別名。
- `crc32`、`now_us`：記錄校驗和以及具有微秒級精度的粗粒度時鐘。
