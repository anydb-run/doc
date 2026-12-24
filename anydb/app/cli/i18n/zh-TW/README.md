# anydb_cli

`anydb` 是 anydb 的統一命令列入口：它既是用於 PostgreSQL v3 的純 Rust 互動式客戶端，也是面向組織、資料庫、角色、複製與計費的綜合性維運工具。該二進位檔命名為 `anydb`，crate 命名為 `anydb_cli`，並刻意避免依賴 `app/embed`，以便能夠與嵌入式引擎並行建置。

協議層直接複用了 [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) 中的封包格式與 TLS 傳輸，以及 [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) 中的啟動封包、SCRAM-SHA-256、`RowDescription` 和 `DataRow` 的編碼/解碼。鍵空間與健康檢查命令透過 PD HTTP API v2 存取，無需啟動 TiKV 客戶端執行階段。

## 功能特性

- 在單核 `hio` 執行階段下，連線、TLS 及 PD HTTP 請求均在目前核心上處理，各執行緒之間不共享狀態。
- `clap_args` 負責命令列解析，並支援自動提供 `--version` / `--help`；每個子命令均有獨立的說明頁面。
- `serde_nt` 用於讀取 NestedText 設定；優先順序固定為：命令列 > 環境變數 > `.nt` 檔案 > 預設值。
- 身分驗證支援純文字、MD5 及 SCRAM-SHA-256（RFC 5802 / 7677）。
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` 與 `--no-tls` 用於控制傳輸安全；其中 `--no-tls` 的優先順序最高。
- 結果統一以對齊表格、CSV 或 JSON 格式輸出；在 JSON 中，整數、浮點數和布林值保留其原生類型，其餘所有值均以字串形式輸出。
- 當伺服器傳回 `42501` 時，程序將以非零結束碼終止，並印出一條可操作的 HINT 提示。

## 建置與執行

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

您也可以直接執行：

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## 全域選項

| 選項 | 說明 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd 位址，預設為 `127.0.0.1` |
| `--port <PORT>` | 埠位，預設為 `5432` |
| `--user <USER>` | 登入角色，可寫成 `role@org` 形式 |
| `--password <PASSWORD>` | 密碼；若未提供，則讀取 `PGPASSWORD` |
| `--database <DATABASE>` | 目標資料庫 |
| `--org <ORG>` | 會話組織；其優先順序高於 `role@org` 中的組織 |
| `--keyspace-prefix <PREFIX>` | API v2 鍵空間前綴，預設 `anydb` |
| `--pd <PD>` | PD HTTP 位址，預設為 `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | 強制使用純文字傳輸，忽略 `sslmode` |
| `--format <FORMAT>` | `table`、`json`、`csv`；預設 `table` |
| `--config <PATH>` | 讀取 `.nt` 設定檔 |

顯式提供的 `--keyspace-prefix` 會作為 `keyspace` 啟動參數傳遞給 anydbd，同時供 `keyspace` / `doctor` 子命令用於存取 PD API v2。

登入路由與 `pg/server` 保持一致：

1. `--org` 透過 `org` 啟動參數及 `options=-c org=...` 傳遞。
2. `--user role@org` 將複合角色名直接傳遞給伺服器進行解析。
3. TLS SNI 使用 `--host`；當憑證涵蓋 `<org>.domain` 約定時，伺服器會從最左側標籤解析出 org。

## 設定檔

NestedText 設定範例：

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` 僅在 `org create` / `org set-timeout` 中未顯式指定超時參數時，才作為 `statement_timeout` 的後備值。CLI 未設定全域硬性上限；實際生效的限制是 org、資料庫、角色和會話各層級中最小的非零值。

## 子指令

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` 可重複使用。在互動式模式下，語句以 `;` 結尾，`\q`、`quit` 或 `exit` 可結束會話。`RowDescription` 和 `DataRow` 由協議層直接解析；表格模式會收集行以計算欄寬；CSV / JSON 格式同樣支援。

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` 預設僅執行載入操作；若 keyspace 不存在，可新增 `--auto-create` 以發出 `POST /pd/api/v2/keyspaces` 請求。當狀態非 `ENABLED` 時，`state` 會傳回非零結束碼。

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` 會在目前會話中執行 `SET anydb.org`，但該設定在程序退出後不會保留；後續命令應顯式傳遞 `--org acme`。

超時參數支援 `ms`、`s`、`m`、`h` 和 `d` 字尾，產生 `CREATE ORG ... WITH (...)` 或 `ALTER ORG ... SET (...)`。

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

當 `SET` 超過目前組織上限，或將組織內部上限設為 `0` 時，伺服器傳回 `42501`；CLI 會原樣顯示該錯誤，並建議降低數值或聯絡 `OrgAdmin`。`RESET` 會使子層重新繼承組織上限。

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

角色儲存於 `SYS_META_ROLE`（物理表 14）中，並按組織隔離；名稱相同的角色在其他組織中不可見。`--conn-limit` 和超時上限同樣受組織上限約束。

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` 透過 `ORDER BY <pk>`（即 `WHERE (pk...) > (last_pk...)`）執行鍵集分頁，以 O(1) 記憶體逐行流式計算 256 位確定性 XOF 雜湊（`ihash`）。每個區塊比較行數與雜湊值；首次發現差異時，輸出已驗證的行數並傳回非零結束碼。`--sslmode` / `--no-tls` 會同時套用於兩端。

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

針對 `pg_stat_org_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly` 和 `pg_billing_usage_daily` 的唯讀查詢。當全域格式為 `table` 時，`export` 會自動回退為 CSV；使用 `--format json` 可匯出為 JSON。

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

依次檢查 PD 版本、API v2 鍵空間狀態、Region 數量、Store 清單（如果 PD 提供了 `slow_score`，則一併檢查），以及 PostgreSQL 端口的純文字連線和 `SSLRequest` 回應。當 PD、TiKV（Region 數量或 Store 狀態）或 PostgreSQL 偵測失敗，或鍵空間遺失/已停用、Store 離線/被墓碑化、`slow_score` 超過 1 時，程式將傳回非零結束碼；但完整的診斷輸出仍會產生。

## TLS 相關說明

- `disable`：僅傳送純文字 `StartupMessage`。
- `allow`：先傳送純文字 `StartupMessage`；若伺服器拒絕（例如傳回 `28000`），則重新連線並透過 `SSLRequest` 升級至 TLS。與 libpq 的行為一致。
- `prefer`：先傳送 `SSLRequest`；若伺服器接受則升級至 TLS，若被拒絕或握手失敗則回退至純文字連線。
- `require`：必須升級 TLS，但不驗證憑證（與 libpq 的語義一致）。
- `verify-ca`：驗證憑證鏈，但不驗證主機名稱；`verify-full`：同時驗證憑證鏈和主機名稱。首先從 `SSL_CERT_FILE` 讀取根憑證；若找不到，則依次嘗試常見的系統憑證套件（Debian、RHEL、Alpine 及其他路徑），最終回退到 `SSL_CERT_DIR` 目錄。

## 已知限制

- `repl slot-status` 輸出的是 `pg_replication_slots` 中的原始 LSN；`pgoutput` 和 TiKV `ResolvedTs` 的端到端延遲需要直接連線到 TiKV/CDC 執行階段，而本 CLI 並未建立此類連線。
- `doctor` 會報告 PD、鍵空間、Region 總數、Store 健康狀況（包括 PD 提供的 `slow_score`）以及 PG 端口的可達性；表級 Region 分佈和熱點偵測需要額外的 PD 統計介面。

## 測試

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

測試涵蓋範圍：

- `clap_args` 解析、`serde_nt` 設定優先順序、`--sslmode` / `--no-tls` 以及 `role@org` 目標格式。
- SQL 產生、時長解析、JSON/CSV 格式化和雜湊分塊邏輯。
- 基於 `pg/net` 監聽器建構的輕量級 PG Wire 模擬回應器：支援純文字和 SCRAM-SHA-256 認證、`shell -c`、`billing current`、`org create` DDL 透傳驗證以及 `42501` 透傳。
- `sslmode=allow` 在純文字連線因 `28000` 錯誤被拒絕後，會重新連線並升級至 TLS；即使發生 `hash_page` 錯誤，連線仍可複用。
- 模擬 PD 和 PG 端點，以驗證當 Store 離線或過載、缺少 Region 計數，或所需的 TLS 被拒絕時，`doctor` 是否會傳回非零結束碼。
