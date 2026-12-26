<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/zh-TW/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/zh-TW/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/zh-TW/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/zh-TW/mobile.24.svg" width="100%" alt="點擊試用 AnyDB 多協議分散式資料庫" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB 是一個完全使用 Rust 編寫的分散式多協定資料庫。它基於 [TiKV](https://github.com/tikv/tikv) 鍵

它將多種協定整合到統一的分散式儲存、多租戶和用量計量基礎之上，無需為不同引擎維護獨立叢集。它支援平滑的水平擴展，可擴展至數千萬級規模，並能承載數百萬個閒置連線。

除作為獨立主資料庫運行外，AnyDB 還可直接掛載為現有 PostgreSQL (PG) 或 Valkey (Redis) 主資料庫的副本，用於異地備份、唯讀分析卸載及增量遷移。MariaDB 和 Oracle 的同等能力仍在路線圖中。

## 協定支援

PostgreSQL 和 Valkey 預設在伺服器端啟用，可透過 Cargo 特性旗標按需裁剪。MariaDB 和 Oracle 不屬於預設特性集，需顯式開啟。每個協定監聽獨立連接埠，並透過可設定前綴隔離其專屬鍵空間，使單一 TiKV 叢集可託管多個 AnyDB 實例而互不干擾。

| 協定 | 預設連接埠 | 特性旗標 | 預設狀態 | 相容性與複製範圍 |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | 已啟用 | PostgreSQL 19 協定及基於 `pgoutput` 的雙向邏輯複製 |
| Valkey(Redis) | `6379` | `valkey` | 已啟用 | Valkey 9.2 協定（預設 RESP2，透過 `HELLO 3` 升級至 RESP3）、Lua 5.1/函式（預設 RESP2，透過 `setresp(3)` 啟用 RESP3）及 `PSYNC2`/AOF 複製 |
| MariaDB(MySQL) | `3306` | `mariadb` | 已停用，路線圖 | MariaDB 13.2 協定及雙向 Binlog 複製 |
| Oracle(IvorySQL) | `1521` | `oracle` | 已停用，路線圖 | 基於 [IvorySQL](https://github.com/IvorySQL/IvorySQL) 的語義、TNS 協定及邏輯變更串流 |

涵蓋與開源應用及管理工具核心工作流程相容性的端到端回歸測試，詳見 [compat](https://atomgit.com/anydb/compat)。

## 副本與異地備份

透過擷取各協定的原生複製串流，AnyDB 能夠以副本方式同步資料，而無需修改現有主資料庫或應用程式碼：

- 異地災備備份：訂閱跨資料中心的上游主庫變更，並將其集中持久化至同一 TiKV 叢集。
- 唯讀與報表負載分流：處理唯讀業務查詢、統計匯出及備份拉取，以減輕來源主庫負載。
- 雙向迴路防止與分階段割接：利用交易來源識別碼防止複製迴路，支援遷移期間的雙寫比對與割接演練。

## 多租戶與治理

- 組織與資料庫隔離：支援 `u64` 組織識別碼和 `u64` 資料庫識別碼。閒置組織僅消耗約 1 KB 中繼資料，不會分配專用執行緒或空 Region。
- 連線排程與狀態脫水：藉助 [hio](https://crates.io/crates/hio) 實現每核綁定與無鎖網路事件迴圈。閒置連線狀態可被脫水並掛起，以將記憶體基準控制在合理範圍內。
- 四級逾時治理：取組織、資料庫、使用者與工作階段層級中最小的非零值作為逾時上限，對慢查詢與長交易施加統一約束。
- 用量計量與成本分攤：按組織、資料庫與使用者即時統計讀寫、計算及儲存用量，便於建構多組織計費系統。

## 超大規模容器與中文分詞

- 數億級容器儲存：Valkey (Redis) 中的 Hash、Set、ZSet、List、Stream 和 Bitmap 容器會被拆分為帶版本的子鍵並存入 TiKV。大型容器透過版本切換結合非同步背景清理進行刪除，而阻塞佇列的喚醒由變更流與核間通知驅動。
- 中文分詞與全文搜尋：SQL 全文搜尋和 Valkey Search 均使用 [mcut](https://crates.io/crates/mcut) 進行中文分詞，並使用 [lexf](https://crates.io/crates/lexf) 進行詞形正規化以建構倒排索引。

## 路線圖：MariaDB 與 Oracle

本階段面向使用者的交付範圍包括 PostgreSQL、Valkey 以及共享基礎元件。MariaDB 和 Oracle 的協定、方言、系統檢視、複製及相容性套件仍保留在程式碼庫和回歸測試閘門中，但不會包含在預設發行版中：

- `app/srv` 和 `app/embed` 的預設 Cargo 特性僅包含 `pg`、`valkey`、`builtin_all` 和 `pg_abi`；建構 MariaDB 或 Oracle 需要明確啟用 `mariadb` 或 `oracle` 特性。
- 容器和本機開發設定預設將 `mariadb.enabled` 和 `oracle.enabled` 設為 `false`；專門的整合設定可重新啟用它們。
- 相關任務卡片位於 `issue/next/` 目錄下，按相容性套件、管理、複製、生態系統應用和效能等類別分組。目前主線尚未為它們分配並行的開發通道。
- `./test.sh` 和 `./sh/clippy.sh` 仍使用 `--all-features`，因此針對兩種引擎的現有測試仍作為回歸測試閘門，而非目前的驗收目標。

若要重新啟用它們，需先完成 PostgreSQL、Valkey 和共享基礎元件的 P0/P1 積壓任務，提供至少一條可重現的真實應用驗收路徑，並確認它們不會再次佔用共享執行器或協定路徑。

## 模組結構

| 目錄 | 職責 |
| --- | --- |
| `core/` | 協定無關類型、幀編解碼、算術編碼、元組序列化、全文基礎結構和向量化表達式求值 |
| `net/` | 跨協定共用網路原語與監聽器裝配 |
| `kv/` | TiKV gRPC 傳輸層、協處理器、流量控制、Keyspace 控制代碼和交易協調 |
| `engine/` | 目錄中繼資料、AutoID、索引、交易儲存、線上 DDL、分割區、全文搜尋、組織目錄、用量計量與變更擷取 |
| `sql/` | SQL 方言、中間表示、計劃優化、執行器、虛擬機和觸發器 |
| `db/pg/` | PostgreSQL 協議、解析、綁定、網路存取、引擎、系統檢視和邏輯複製 |
| `db/valkey/` | Valkey 協議、儲存、伺服器、複製、佇列、Lua、JSON 和搜尋 |
| `db/mariadb/`、`db/oracle/` | 路線圖中的 MariaDB 與 Oracle 協議及實現 |
| `plugin/` | 內置擴展外掛程式和 PG C ABI 相容適配器 |
| `app/` | 嵌入式執行時、服務守護程序、管理介面和命令列工具 |
| `dev/` | 測試替身與開發輔助執行時 |
| `tests/` | 核心相容性評估和端到端驗證測試用例 |

## 使用容器快速入門

複製獨立的 [AnyDB 容器部署倉庫](https://github.com/anydb-run/docker)，即可一鍵啟動示範叢集或內置控制台的本地開發環境：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 最小核心叢集（資料持久化掛載至 ./data/pd 和 ./data/tikv）
./up.js

# 或透過一鍵式本地開發環境啟動，該環境包含免密碼的 pgAdmin 4 和 phpMyAdmin 控制台
./dev.js
```

對於中國大陸地區的網路，可使用 AtomGit 位址 `https://atomgit.com/anydb/docker.git` 替代；有關設定選項和參數的更多資訊，請參閱 [docker](https://atomgit.com/anydb/docker)。

## 建置與執行

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### 執行測試

在倉庫根目錄執行 `./test.sh`，啟用全部功能，執行常規測試並彙總失敗項目。開發時用 `-p` 選取套件、`--test` 選取測試組，避免編譯無關測試。結尾可加測試用例片段。

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey 的權限、命令、網路、流水線和儲存用例分別位於 `access`、`command`、`network`、`pipeline` 和 `storage` 下。新增用例放入對應目錄，在 `main.rs` 註冊模組。需要獨立全域配置器的測試請單獨編譯。

管理介面有獨立的工作區，執行 `./app/admin/test.sh` 檢查本地權限和用量讀寫。加入 `--all` 可同時驗證真實開庫、計算組和計量流程，需先建置 `anydbd`。

### 設定

設定檔案採用 [NestedText](https://nestedtext.org/) 格式，並由 [serde_nt](https://crates.io/crates/serde_nt) 解析：

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`：各引擎共用的 API v2 鍵空間前綴。
- `node_id`：全域唯一的計算節點編號。
- `auto_create_keyspace`：若鍵空間不存在，是否透過 PD 自動建立。
- `worker_core_cnt`：工作核心數。系統會自動額外分配一個基礎設施核心用於 CDC 和 GC。
- `admin_listen`：管理介面和監控指標的監聽位址。
- `default_org_timeout`：新建立組織預設的超時模板，單位為毫秒（`0` 表示無限制）。
- `tls_mode`：傳輸安全模式；支援 `disabled`、`allow` 和 `require`，後兩者需要同時設定 `tls_cert` 與 `tls_key`。
- `pg`、`mariadb`、`oracle`、`valkey`：各引擎獨立設定區段，`enabled` 控制監聽開關，`plain_listen` 設定明文監聽位址。
- `valkey.inline_value_max_byte`：值內聯儲存上限，超過後轉入分塊路徑。
- `tikv.pd_endpoint_li`：PD 節點位址的逗號分隔清單。

## 預編譯發布與跨平台建置

每次推送 `pg-v*` 標籤時，工作流會在 Linux 容器中並發建置 Linux、macOS 與 Windows（MSVC）六個目標的發布包（`anydb.pg-<os>-<arch>.tar.zst` 與 `SHA256SUMS.txt`），並發布至 GitHub Releases。

本地預演建置、校驗與一鍵發布流程：

```bash
# 本地 Docker 交叉編譯並校驗全部目標（預設使用 ci/env/local.env 映像源）
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# 預覽或執行一鍵發布（更新 VERSION、提交、打標並通過 SSH 推送 GitHub）
./dist.js --dry-run
./dist.js
```

分層環境變數（`ci/env/base.env`、`ci/env/ci.env`、`ci/env/local.env`）、定時映像更新與工作流腳本說明見 [跨平台發布與持續整合](https://atomgit.com/anydb/anydb/blob/main/ci/README.md)。

有關效能壓力測試和對比結果，請參閱 [bench](https://atomgit.com/anydb/bench)。
