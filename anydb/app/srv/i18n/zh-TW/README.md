# anydbd

`anydbd` 是 anydb 的伺服守候程序：在 `N` 個工作核心上綁定 PostgreSQL 監聽器，由獨立的 Infra 核心承載 catalog CDC、GC 與計費，並同時提供 Prometheus 管理端。

它針對需要在單機或容器內運行多組織 PostgreSQL 相容服務的場景。每個工作核綁定自己的 `SO_REUSEPORT` 監聽器，沒有中央調度；每個會話只屬於一個核。

真實叢集啟動時會執行 `server::run_topology`：由 `anydb::run_topology` 建立 `N + 1` 綁定拓撲（Infra 核 + 工作核），每個工作核綁定自己的監聽器，首個工作核同時承載管理端。

同時啟用多個引擎功能時，同一個工作核心在綁定 PostgreSQL 監聽器之外，還會根據 `EngineModuleSpi` 描述符為其餘引擎綁定預設埠位（MariaDB `3306`、Oracle `1521`、Valkey `6379`），所有協定共用同一個 `hio` 事件迴圈。非 PostgreSQL 引擎的協定處理由各自的伺服 crate 後續接入，目前的組裝負責監聽、工作核心數量與優雅關閉。

`pg` 功能會同時啟用 Wire 伺服與管理端；只啟用 `mariadb`、`oracle` 或 `valkey` 時，`serve` 只會綁定對應引擎的預設埠位，管理端無法使用。各項單一功能均可獨立編譯，不會互相關聯地引入不相關的協定棧。

## 組織管理與計算組

專用部署可設定 `ANYDB_VALKEY_PLANE=sys` 開放組織目錄，或設定為 `usage` 開放本組織用量查詢。兩者分別部署，使用獨立的鍵空間與憑證。啟動時必須提供 `ANYDB_VALKEY_PASSWORD`。未設定用途時，一般監聽器不提供這些命令。`SELECT` 無法切換用途。詳見[管理介面](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)。

組織停用狀態保存在系統鍵空間。當 PostgreSQL 目錄與系統目錄分開時，工作節點會額外訂閱組織原數據，並依各自進度恢復訂閱。Valkey 會複用系統變更流。停用提交後，各節點接到通知才會關閉舊連線。單獨部署的管理帳號與用量讀取帳號需要另行撤權。

原型使用新的組織與資料庫記錄格式。切換版本時會使用空的鍵空間，重新初始化計算組與帳號權限。服務不會自動遷移舊資料。

同時設定 `ANYDB_POLICY_SOCKET` 與 `ANYDB_POLICY_PASSWORD`，讓 PostgreSQL 與 Valkey 工作核透過本機套接字讀取管理庫。先使用 `anydb_admin::AdminExt::set_policy_password` 啟用服務只讀帳號。變數缺任一項或值為空時會報錯。兩者均未設定時會使用本機預設組，單次請求的 CPU 時限為 1 秒。

每個工作核會按組織與已綁定的使用者快取時限。未綁定的使用者使用只讀組 1。平台以數字組號設定 `group` 雜湊，組織帳號為只讀。首次讀取時合併並發請求，快取命中時無需等待管理庫。活躍使用者在快取滿 2.5 秒後觸發背景刷新，滿 5 秒後必須取得新值。閒置使用者不會觸發輪詢。

組讀取包含排隊最多等待 2 秒，等待時間不計入業務 CPU。沒有有效策略時拒絕執行，PostgreSQL 會回滾已開啟的事務。已開始的請求會沿用原預算。設定組不會改變庫權限或歷史用量。

## 自訂外掛

`ServerApp` 預設會載入目前功能啟用的所有內建擴充，並可在其基礎上疊加自訂擴充。無狀態外掛由 `with_auto_plugin` 在啟動時自動安裝，`with_plugin` 則只註冊擴充，並等待 `CREATE EXTENSION`：

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "自訂擴充範例")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

持有 `Rc`、`Cell` 等核心內狀態的外掛可使用 `with_plugin_factory` 或 `with_auto_plugin_factory`，工廠封包會跨核心傳遞，外掛實例本身不要求 `Send`，改由每個工作核心重新建立：

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

完整範例請見 `examples/custom_plugin.rs`。

不需要的內建擴充可在 `Cargo.toml` 中裁減，同時保留所需的引擎功能：

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

只編入啟用的 `pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore` 中的項目；未啟用的擴充及其依賴不會進入二進位檔案。

## 建置與執行

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

先啟動 PD 與 TiKV。透過 `--pd-endpoint-li` 或設定檔指定 PD 位址。服務會經 PD 解析鍵空間並連接 TiKV，首次建立鍵空間時需開啟 `--auto-create-keyspace`。

停止進程時可使用 `SIGTERM` 或 `SIGINT`：伺服會停止接收新連線，閒置連線收到 `FATAL 57P01` 後關閉；仍然活躍的會話最多等待 `--shutdown-grace-ms`，超時後透過中斷記號回滾並回收。

`/metrics` 的 `anydb_conn{state="active"|"idle"}` 取自各 `ServerStat`，反映目前的會話與停放連線數量，而非語句執行次數。

### 偵錯構建

在工作區內，`anydb_srv` 的開發與測試構建啟用第一級最佳化，保留偵錯斷言與例外展開。如此可縮小完整協定構建的堆疊展開表，避免超出 macOS 緊湊展開格式的偏移範圍。

可使用 `cargo build -p anydb_srv --all-features --bin anydbd` 構建伺服器端，再執行 `size -m target/debug/anydbd` 查看 `__eh_frame` 的大小。

## 命令列

- `--config <PATH>`：讀取 `.nt` 設定檔。
- `--keyspace <NAME>`：API v2 keyspace 名稱，預設為 `anydb`。
- `--keyspace-id <24-BIT>`：明確指定的 keyspace 識別碼。
- `--auto-create-keyspace <true|false>`：keyspace 不存在時會透過 PD API v2 建立，預設開啟；明確設定為 `false` 會覆蓋預設值。
- `--worker-core-cnt <N>`：SQL 工作核心數量；此外另有 1 個 Infra 核心。
- `--pin-cpu-li <0,2,4>`：明確指定的 CPU 綁定清單。
- `--default-org-timeout <MS>`：`CREATE ORG` 建立期的預設範本，預設值 `0` 表示不限。
- `--tls-mode <disabled|allow|require>`：傳輸安全模式；明確設定為 `disabled` 時，不會被憑證對改為 `allow`。
- `--tls-cert <PATH>` / `--tls-key <PATH>`：伺服端憑證與私鑰。
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`：純文字與獨立 TLS 監聽位址；兩者會同時生效。
- `--admin-listen <ADDR>`：管理端位址，預設為 `127.0.0.1:9187`。
- `--pg-port <PORT>`：本機 socket 檔案名稱中的埠位。
- `--uds-dir <DIR>`：本機 socket 目錄；設定後會額外監聽 `.s.PGSQL.<port>`。
- `--shutdown-grace-ms <MS>`：關閉寬限期，預設為 `30000`。
- `--grpc-compression <none|gzip>` 以及 `--grpc-gzip-level`、`--grpc-compress-min-byte`、`--grpc-max-decode-byte`：TiKV gRPC 壓縮。
- `--autoid-max-entries`、`--autoid-min-step`、`--autoid-max-step`、`--autoid-max-step-i32`、`--autoid-ttl-ms`：AutoID 快取。
- `--pd-endpoint-li <A,B>`：以逗號分隔的 PD 位址。

優先順序固定為：命令列 > `.nt` 檔案 > 內建預設。

## 設定檔

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` 與 `autoid.max_entry` 皆可採用，兩者等價。

`default_org_timeout` 只影響 `CREATE ORG` 未明確給出限額時的建立期範本，並非執行期的硬性上限。

## 用量批次寫入

`usage.flush_interval_ms` 控制背景向 TiKV 寫入用量的間隔，預設值為 60 秒。查詢會按計算組即時檢查 CPU 時限。兩項設定彼此獨立。

業務庫會按穩定使用者編號彙總執行緒 CPU 納秒數，無法識別的使用者則單列顯示。儲存空間會根據各程序的本地淨變化計算，每分鐘檢查一次增減量是否達到 128 MB，餘額則等到 UTC 整點時提交。組織目錄與用量查詢專用庫不接入計費佇列。管理端依角色顯示的診斷統計不再寫入計費庫。

同一個收集器會合併各組織的增量，收到第一筆資料後開始計時。持續查詢不會延遲提交。閒置時不寫入資料庫用量，每個引擎的每個節點只在整點更新提交進度。待寫條目達到容量的一半、執行明確刷新或正常關閉時，會提前嘗試提交。每次刷新會依目標鍵空間分區塊進行，失敗後會沿用批次編號重新嘗試。

單一事件迴圈的 PostgreSQL 服務每 10 秒隨心跳收取增量並檢查是否已到期。預設配置下，剛錯過心跳的增量可能需要等待約 70 秒才會開始寫入。多核服務會於收到增量時喚醒收集器。

多核 PostgreSQL 停止時會等待工作核完成並接收剩餘增量。Valkey 會在業務監聽啟動前等待寫入端登記，正常停止時最多等待 1 秒以清空佇列。即使逾時仍會嘗試提交已收到的資料，並保留缺報狀態。程序異常結束時可能遺失尚未提交的增量。縮短間隔可以降低正常運作時的風險窗口，但也會增加寫入次數。

## 發布各庫用量

可信背景呼叫 `server::ledger::publish_database`，並傳入業務鍵空間的用量儲存、計費庫連線、經目錄驗證的開庫回執以及 `end_hour`。每個庫由一個發布任務按時間順序處理。一般查詢不會連接計費庫。

- `end_hour` 為不納入統計的截止小時。資料會按 UTC 自然月累計，次月一日零點用於結算上月。
- 從業務引擎的 TiKV 快照自動讀取節點進度。登記中、活動中與缺報的節點都會參與核對。當請求的截止時間超過最慢節點的確認時間時，會拒絕發布。可使用 `TiKvUsageStore::source_progress` 進行排查。背景自動調度與缺報修復功能仍待接入。
- 預設使用者即使閒置也會保留零值。未歸屬的用量會以使用者編號零單列顯示。全庫彙總與明細來自同一筆讀取，不得重複計費。發布失敗時會先針對同一批次重新嘗試。

在倉庫根目錄執行 `./app/admin/test.sh --ledger`。需要 Docker 測試映像、`valkey-server` 和 `valkey-cli`。可使用 `VALKEY_SERVER` 指定程式路徑。腳本啟動臨時 TiKV 和 Valkey，驗證雙節點重播、跨月容量、缺報拒絕與唯讀查詢，退出後清理。指定 `ANYDB_TEST_PD` 會複用外部測試叢集並保留其中的測試資料。

## 驗證 Valkey 後台回收

執行 `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`，檢查重新啟動後積壓的任務能否清空、每輪達到上限後能否立即繼續，以及閒置時能否停止掃描。小範圍資料逐鍵刪除，大範圍資料可合併回收。測試時需核對待回收佇列，不能從整段刪除的次數推估已處理的任務數量或儲存用量。

## 管理端

- `GET /healthz`：就緒檢查，回傳 `ok`。
- `GET /livez`：存活檢查，回傳 `ok`。
- `GET /metrics`：Prometheus 文字格式資料，包含連線數、TSO 延遲、TiKV `slow_score`、CDC 延遲、計費寫入、paging/bucket 回退、鎖解析、Region 重試與複製延遲。連線數與請求計數來自工作核心的實時計數器，查詢後會立即產生變化。

每個管理端連線都在獨立任務中處理，讀取請求標頭設有超時，並行數設有上限；慢速客戶端不會阻塞 `/metrics`、`/healthz` 或 `/livez`。

## 網路與核心

監聽器啟用 `SO_REUSEPORT` 與 `TCP_DEFER_ACCEPT`，並為連線設定 keep-alive 與盡可能的 `TCP_USER_TIMEOUT`。僅依賴 `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` 的 sysctl 自動調整，不會限制 `SO_RCVBUF`，以避免關閉接收視窗的自動調整功能。
