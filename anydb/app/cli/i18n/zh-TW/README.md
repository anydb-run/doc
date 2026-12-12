# anydb_cli

`anydb` 是 anydb 的統一命令列入口：既是純 Rust 實作的 PostgreSQL v3 互動式客戶端，也是租戶、資料庫、角色、複製與計費的一站式維運工具。二進位檔名稱為 `anydb`，crate 名稱為 `anydb_cli`，刻意不依賴 `app/embed`，因此可以與嵌入式引擎並行建置。

協定層直接複用 [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) 的封幀與 TLS 傳輸、[`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) 的啟動封包、SCRAM-SHA-256、`RowDescription` 與 `DataRow` 編解碼。keyspace 與巡檢命令透過 PD HTTP API v2 存取，不需要啟動 TiKV 客戶端執行時。

## 功能

- 單核 `hio` 執行時，連線、TLS 與 PD HTTP 請求都在目前核心上完成，沒有跨執行緒共用狀態。
- `clap_args` 負責命令列解析，支援自動 `--version` / `--help`；每個子命令都有獨立的說明頁。
- `serde_nt` 讀取 NestedText 設定；優先順序固定為 命令列 > 環境變數 > `.nt` > 預設值。
- 認證支援 cleartext、MD5 與 SCRAM-SHA-256（RFC 5802 / 7677）。
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` 與 `--no-tls` 控制傳輸安全；`--no-tls` 優先順序最高。
- 結果統一輸出為對齊表格、CSV 或 JSON；JSON 中的整數、浮點數與布林值保留原生類型，其餘則以字串輸出。
- `42501` 由伺服器端傳回時，程序會以非零代碼結束，並印出可供操作的 HINT。

## 建置與執行

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

也可以直接執行：

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## 全域選項

| 選項 | 說明 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd 位址，預設 `127.0.0.1` |
| `--port <PORT>` | 埠，預設 `5432` |
| `--user <USER>` | 登入角色，可以寫成 `role@tenant` |
| `--password <PASSWORD>` | 密碼；未提供時會讀取 `PGPASSWORD` |
| `--database <DATABASE>` | 目標資料庫 |
| `--tenant <TENANT>` | 會話租戶；優先於 `role@tenant` 中的租戶 |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace 字首，預設 `anydb` |
| `--pd <PD>` | PD HTTP 位址，預設 `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | 強制使用純文字，忽略 `sslmode` |
| `--format <FORMAT>` | `table`、`json`、`csv`，預設 `table` |
| `--config <PATH>` | 讀取 `.nt` 設定檔 |

明確指定的 `--keyspace-prefix` 會作為啟動參數 `keyspace` 傳送至 anydbd，同時供 `keyspace` / `doctor` 子命令存取 PD API v2。

登入路由與 `pg/server` 一致：

1. `--tenant` 透過啟動參數 `tenant` 與 `options=-c tenant=...` 傳遞。
2. `--user role@tenant` 會直接把複合角色名稱交給伺服器端解析。
3. TLS SNI 使用 `--host`；當憑證依照 `<tenant>.domain` 的約定進行覆寫時，伺服器端會以最左側標籤取得租戶。

## 設定檔

NestedText 設定範例：

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` 只在 `tenant create` / `tenant set-timeout` 未明確指定任何超時參數時，才會作為 `statement_timeout` 的最後保障。CLI 不會套用任何全域硬性上限，最終限制會由租戶、資料庫、角色與會話四層中取非零的最小值。

## 子命令

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` 可以重複使用。互動模式以 `;` 結束語句，`\q`、`quit`、`exit` 則會結束程式。`RowDescription` 與 `DataRow` 直接由協定層解析，表格模式會收集資料行以計算欄寬；CSV / JSON 同樣支援。

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` 預設只進行載入；如果缺少該參數，加上 `--auto-create` 會執行 `POST /pd/api/v2/keyspaces`。當狀態不是 `ENABLED` 時，`state` 會傳回非零結束代碼。

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` 會在目前會話中執行 `SET anydb.tenant`，程式結束後不會保留；後續命令請明確傳入 `--tenant acme`。

超時參數支援 `ms`、`s`、`m`、`h`、`d` 字尾，會產生 `CREATE TENANT ... WITH (...)` 或 `ALTER TENANT ... SET (...)`。

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` 超出目前租戶上限，或將租戶內上限設為 `0` 時，伺服器端會傳回 `42501`；CLI 會原樣顯示並提示降低數值，或聯絡 `TenantAdmin`。`RESET` 會讓下層重新繼承租戶上限。

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

角色存放在 `SYS_META_ROLE`（實體表 14）中，並按租戶隔離；名稱相同的角色在其他租戶中不可見。`--conn-limit` 與超時上限同樣受到租戶上限約束。

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` 依照 `ORDER BY <pk>` 進行 keyset 分頁（`WHERE (pk...) > (last_pk...)`），逐行串流計算 256 位確定性 XOF 雜湊（`ihash`），記憶體佔用為 O(1)。每個區塊比較列數與雜湊，第一處差異會輸出已校驗列數並傳回非零結束碼。`--sslmode` / `--no-tls` 對兩端同時生效。

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

唯讀查詢 `pg_stat_tenant_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly` 與 `pg_billing_usage_daily`。`export` 在全域格式為 `table` 時自動改用 CSV，可透過 `--format json` 匯出 JSON。

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

依序檢查 PD 版本、API v2 keyspace 狀態、Region 數量、Store 清單（含 `slow_score`，若 PD 提供），以及 PostgreSQL 端口的明文連線與 `SSLRequest` 回應。PD、TiKV（Region 數量或 Store 狀態）或 PostgreSQL 偵測失敗，以及 keyspace 缺失、未啟用、Store 離線、已墓碑化或 `slow_score` 高於 1 時傳回非零結束碼，診斷結果仍會完整輸出。

## TLS 說明

- `disable`：只傳送明文 `StartupMessage`。
- `allow`：先傳送明文 `StartupMessage`；伺服器端拒絕（如 `28000`）時重新連線並透過 `SSLRequest` 升級 TLS。與 libpq 一致。
- `prefer`：先傳送 `SSLRequest`，伺服器端接受則升級 TLS，拒絕或握手失敗則回退明文。
- `require`：必須升級 TLS，但不驗證憑證（與 libpq 語意一致）。
- `verify-ca`：驗證憑證鏈但不驗證主機名稱；`verify-full`：同時驗證憑證鏈與主機名稱。根憑證優先讀取 `SSL_CERT_FILE`，否則依序偵測常見系統憑證集（Debian、RHEL、Alpine 等路徑），最後回退到 `SSL_CERT_DIR` 目錄。

## 已知邊界

- `repl slot-status` 輸出 `pg_replication_slots` 的原始 LSN；`pgoutput` 端到端延遲與 TiKV `ResolvedTs` 需直連 TiKV/CDC 執行階段，本 CLI 不建立該連線。
- `doctor` 提供 PD、keyspace、Region 總數、Store 健康狀態（含 PD 暴露的 `slow_score`）與 PG 端口可達性；逐表 Region 分布與熱點需額外的 PD 統計介面。

## 測試

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

測試涵蓋：

- `clap_args` 解析、`serde_nt` 設定優先順序、`--sslmode` / `--no-tls` 與 `role@tenant` 目標格式化。
- SQL 產生、時長解析、JSON/CSV 格式化與雜湊分塊邏輯。
- 使用 `pg/net` 監聽器搭建的輕量 mock PG Wire 應答器：cleartext 與 SCRAM-SHA-256 驗證、`shell -c`、`billing current`、`tenant create` DDL 原樣校驗，以及 `42501` 透傳。
- `sslmode=allow` 在明文被 `28000` 拒絕後重連升級 TLS；`hash_page` 出錯後連線仍可重用。
- 模擬 PD 與 PG 端點，驗證離線或高負載 Store、缺失 Region 數量、必需 TLS 被拒時 `doctor` 傳回非零結束碼。
