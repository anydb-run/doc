# anydb_cli

`anydb` 是 anydb 的統一命令列入口：它既是支援 PostgreSQL v3 的純 Rust 互動式客戶端，也是針對組織、資料庫、角色、複製與計費的一站式操作工具。其二進位檔命名為 `anydb`，crate 命名為 `anydb_cli`，且刻意避免依賴 `app/embed`，以便能與內嵌引擎平行建置。

協定層直接複用 [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) 的封裝與 TLS 傳輸，以及 [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) 的啟動封包、SCRAM-SHA-256、`RowDescription` 與 `DataRow` 編解碼。鍵空間與健康檢查命令透過 PD HTTP API v2 存取，無需啟動 TiKV 客戶端執行階段。

## 功能

- 在單核心 `hio` 執行環境下，連線、TLS 與 PD HTTP 請求均由目前核心處理，各執行緒之間無共享狀態。
- `clap_args` 負責命令列解析，並支援自動產生 `--version` / `--help`；每個子命令都有專屬的說明頁面。
- `serde_nt` 負責讀取 NestedText 設定；優先順序固定為命令列 > 環境變數 > `.nt` > 預設值。
- 認證支援純文字、MD5 與 SCRAM-SHA-256（RFC 5802 / 7677）。
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` 與 `--no-tls` 可用來控制傳輸安全性；`--no-tls` 的優先順序最高。
- 結果一律以對齊表格、CSV 或 JSON 輸出；JSON 中的整數、浮點數與布林值會保留其原生類型，其他所有值則以字串形式輸出。
- 當伺服器傳回 `42501` 時，程序會以非零代碼結束，並印出可供操作的 HINT。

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
| `--user <USER>` | 登入角色，可寫成 `role@org` 格式 |
| `--password <PASSWORD>` | 密碼；若未提供，則從 `PGPASSWORD` 讀取 |
| `--database <DATABASE>` | 目標資料庫 |
| `--org <ORG>` | 工作階段組織；優先於 `role@org` 中的組織 |
| `--keyspace-prefix <PREFIX>` | API v2 鍵空間字首，預設為 `anydb` |
| `--pd <PD>` | PD HTTP 位址，預設為 `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | 強制使用純文字通訊，忽略 `sslmode` 設定 |
| `--format <FORMAT>` | `table`、`json`、`csv`；預設為 `table` |
| `--config <PATH>` | 讀取 `.nt` 設定檔 |

明確提供的 `--keyspace-prefix` 會作為 `keyspace` 啟動參數傳送至 anydbd，同時也會由 `keyspace` / `doctor` 子指令使用，以存取 PD API v2。

登入路由與 `pg/server` 保持一致：

1. `--org` 會透過 `org` 啟動參數以及 `options=-c org=...` 傳遞。
2. `--user role@org` 會將複合角色名稱直接傳送至伺服器進行解析。
3. TLS SNI 使用 `--host`；當憑證覆寫 `<org>.domain` 慣例時，伺服器會從最左側標籤解析出 org。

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

`default_org_timeout` 僅當 `org create` / `org set-timeout` 中未明確指定超時參數時，才會作為 `statement_timeout` 的預設值。CLI 未設定全局硬性上限；實際限制為 org、資料庫、角色與會話各層級中最小的非零值。

## 子指令

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` 可重複使用。在互動模式下，語句以 `;` 結尾，而 `\q`、`quit` 或 `exit` 會結束會話。`RowDescription` 和 `DataRow` 由協定層直接解析；表格模式會收集資料行以計算欄寬；亦支援 CSV / JSON 格式。

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` 預設僅執行載入；若鍵空間不存在，請加上 `--auto-create` 以發出 `POST /pd/api/v2/keyspaces` 請求。當狀態非 `ENABLED` 時，`state` 會傳回非零的結束碼。

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` 會於目前會話中執行 `SET anydb.org`，但設定不會在程序結束後保留；後續指令應明確傳遞 `--org acme` 參數。

超時數參數支援 `ms`、`s`、`m`、`h` 和 `d` 字尾，會產生 `CREATE ORG ... WITH (...)` 或 `ALTER ORG ... SET (...)`。

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

當 `SET` 超過目前組織上限，或將組織內上限設為 `0` 時，伺服器會回傳 `42501`；CLI 會原封不動地顯示該錯誤碼，並建議調低數值或聯絡 `OrgAdmin`。執行 `RESET` 會使子層重新繼承組織上限。

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

角色儲存於 `SYS_META_ROLE`（實體表 14）中，且會按組織隔離；名稱相同的角色在其他組織中會不可見。`--conn-limit` 與超時數上限同樣受組織上限約束。

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` 會透過 `ORDER BY <pk>`（即 `WHERE (pk...) > (last_pk...)`）進行鍵集分頁，並以 O(1) 記憶體逐行串流計算 256 位元的確定性 XOF 雜湊（`ihash`）。每個區塊都會比對資料筆數與雜湊；一旦發現第一個差異，就會輸出已驗證的資料筆數，並回傳非零的結束碼。`--sslmode` / `--no-tls` 會同時套用至兩端。

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

針對 `pg_stat_org_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly` 和 `pg_billing_usage_daily` 執行唯讀查詢。當全域格式為 `table` 時，`export` 會自動改用 CSV；如需匯出為 JSON，請使用 `--format json`。

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

依序檢查 PD 版本、API v2 鍵空間狀態、區域數量、儲存節點清單（若 PD 提供 `slow_score`，則一併納入），以及 PostgreSQL 埠位的純文字連線狀態與 `SSLRequest` 回應。當 PD、TiKV（區域數量或儲存節點狀態）或 PostgreSQL 偵測失敗，或鍵空間遺失／停用、儲存節點離線／已被墓碑化、或 `slow_score` 超過 1 時，將傳回非零退出碼；完整的診斷輸出仍會產生。

## TLS 相關說明

- `disable`：僅傳送純文字 `StartupMessage`。
- `allow`：先傳送純文字 `StartupMessage`；若伺服器拒絕（例如傳回 `28000`），則重新連線並透過 `SSLRequest` 升級至 TLS。與 libpq 行為一致。
- `prefer`：先傳送 `SSLRequest`；若伺服器接受則升級至 TLS，若遭拒絕或握手失敗則回退至純文字。
- `require`：必須進行 TLS 升級，但不驗證憑證（與 libpq 語意一致）。
- `verify-ca`：驗證憑證鏈但不驗證主機名稱；`verify-full`：同時驗證憑證鏈與主機名稱。系統會先從 `SSL_CERT_FILE` 讀取根憑證；否則依序偵測常見的系統憑證套件（Debian、RHEL、Alpine 及其他路徑），最終後備為 `SSL_CERT_DIR` 目錄。

## 已知限制

- `repl slot-status` 會輸出 `pg_replication_slots` 中的原始 LSN；`pgoutput` 與 TiKV `ResolvedTs` 的端到端延遲需要直接連線至 TiKV/CDC 執行階段，而本 CLI 並未建立此類連線。
- `doctor` 會回報 PD、鍵空間、總區域數量、儲存節點健康狀態（含 PD 提供的 `slow_score`）以及 PG 埠位可達性；各表的區域分佈與熱點偵測則需依賴額外的 PD 統計介面。

## 測試

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

測試涵蓋範圍：

- `clap_args` 解析、`serde_nt` 設定優先順序、`--sslmode` / `--no-tls`，以及 `role@org` 目標格式設定。
- SQL 產生、持續時間解析、JSON/CSV 格式化，以及雜湊分塊邏輯。
- 基於 `pg/net` 監聽器構建的輕量級模擬 PG Wire 回應器：支援純文字與 SCRAM-SHA-256 驗證、`shell -c`、`billing current`、`org create` DDL 直通驗證，以及 `42501` 錯誤透傳。
- `sslmode=allow` 在純文字因 `28000` 遭拒絕後，會重新連線並升級至 TLS；即使發生 `hash_page` 錯誤，連線仍可持續使用。
- 模擬 PD 和 PG 端點，以驗證當 Store 離線或超載、缺少 Region 數量，或所需的 TLS 被拒絕時，`doctor` 是否會傳回非零退出碼。
