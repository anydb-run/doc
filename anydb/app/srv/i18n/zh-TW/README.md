# anydbd

`anydbd` 是 anydb 的伺服守候程序：在 `N` 個工作核心上綁定 PostgreSQL 監聽器，由獨立的 Infra 核心承載 catalog CDC、GC 與計費，並同時提供 Prometheus 管理端。

它適用於需要在單一主機或容器內運行多租戶 PostgreSQL 相容伺服器的場景。每個工作核心綁定自己的 `SO_REUSEPORT` 監聽器，沒有中央調度；每個會話只屬於一個核心。

真實叢集啟動時會執行 `server::run_topology`：由 `anydb::run_topology` 建立 `N + 1` 綁定拓撲（Infra 核心 + 工作核心），每個工作核心綁定自己的監聽器，第一個工作核心同時承載管理端。`--mock` 設定仍會執行單執行緒 `serve`，供確定性測試直接驅動。

同時啟用多個引擎功能時，同一個工作核心在綁定 PostgreSQL 監聽器之外，還會根據 `EngineModuleSpi` 描述符為其餘引擎綁定預設埠位（MariaDB `3306`、Oracle `1521`、Valkey `6379`），所有協定共用同一個 `hio` 事件迴圈。非 PostgreSQL 引擎的協定處理由各自的伺服 crate 後續接入，目前的組裝負責監聽、工作核心數量與優雅關閉。

`pg` 功能會同時啟用 Wire 伺服與管理端；只啟用 `mariadb`、`oracle` 或 `valkey` 時，`serve` 只會綁定對應引擎的預設埠位，管理端無法使用。各項單一功能均可獨立編譯，不會互相關聯地引入不相關的協定棧。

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` 使用進程內確定性叢集，適合開發與整合測試。不含此參數時，會讀取 `--pd-endpoint-li`，經由 PD 解析 keyspace、發現 store 並建立真實的 TiKV 客戶端。

停止進程時可使用 `SIGTERM` 或 `SIGINT`：伺服會停止接收新連線，閒置連線收到 `FATAL 57P01` 後關閉；仍然活躍的會話最多等待 `--shutdown-grace-ms`，超時後透過中斷記號回滾並回收。

`/metrics` 的 `anydb_conn{state="active"|"idle"}` 取自各 `ServerStat`，反映目前的會話與停放連線數量，而非語句執行次數。

## 命令列

- `--config <PATH>`：讀取 `.nt` 設定檔。
- `--keyspace <NAME>`：API v2 keyspace 名稱，預設為 `anydb`。
- `--keyspace-id <24-BIT>`：明確指定的 keyspace 識別碼。
- `--auto-create-keyspace <true|false>`：keyspace 不存在時會透過 PD API v2 建立，預設開啟；明確設定為 `false` 會覆蓋預設值。
- `--worker-core-cnt <N>`：SQL 工作核心數量；此外另有 1 個 Infra 核心。
- `--pin-cpu-li <0,2,4>`：明確指定的 CPU 綁定清單。
- `--default-tenant-timeout <MS>`：`CREATE TENANT` 建立階段的預設值，預設 `0` 表示不限。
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
- `--mock`：使用進程內確定性叢集。

優先順序固定為：命令列 > `.nt` 檔案 > 內建預設。

## 設定檔

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` 與 `autoid.max_entry` 皆可採用，兩者等價。

`default_tenant_timeout` 只會影響 `CREATE TENANT` 未明確指定上限時的建立期範本，並非執行階段的硬性上限。

## 管理端

- `GET /healthz`：就緒檢查，回傳 `ok`。
- `GET /livez`：存活檢查，回傳 `ok`。
- `GET /metrics`：Prometheus 文字格式資料，包含連線數、TSO 延遲、TiKV `slow_score`、CDC 延遲、計費寫入、paging/bucket 回退、鎖解析、Region 重試與複製延遲。連線數與請求計數來自工作核心的實時計數器，查詢後會立即產生變化。

每個管理端連線都在獨立任務中處理，讀取請求標頭設有超時，並行數設有上限；慢速客戶端不會阻塞 `/metrics`、`/healthz` 或 `/livez`。

## 網路與核心

監聽器啟用 `SO_REUSEPORT` 與 `TCP_DEFER_ACCEPT`，並為連線設定 keep-alive 與盡可能的 `TCP_USER_TIMEOUT`。僅依賴 `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` 的 sysctl 自動調整，不會限制 `SO_RCVBUF`，以避免關閉接收視窗的自動調整功能。
