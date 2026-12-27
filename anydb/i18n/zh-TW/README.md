<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="點擊試用 AnyDB 多協定分散式資料庫" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB 是一款完全以 Rust 撰寫的多協定資料庫，建構於統一的鍵值儲存介面、單核心共享無鎖執行環境，以及本機高密度儲存引擎之上。

它在統一的儲存引擎、多租戶與用量計量基礎上整合多種協定，因此不必為不同引擎維護各自獨立的執行個體。它支援數百萬個閒置連線的平滑擴縮與脫水暫停。

除了可作為獨立的主資料庫運作外，AnyDB 也能直接掛載為現有 PostgreSQL（PG）或 Valkey（Redis）主資料庫的複本，用於異地備份、唯讀分析卸載與增量遷移。MariaDB 與 Oracle 的同等能力仍在開發藍圖中。

## 協定支援

PostgreSQL 與 Valkey 在伺服器端預設啟用，並可視需要透過 Cargo feature flags 精簡。MariaDB 與 Oracle 不屬於預設功能集，必須明確啟用。每種協定各自監聽專屬連接埠，並透過 keyspace 前綴隔離其專用資料範圍，讓單一執行個體能承載多個工作區而不互相干擾。

- PostgreSQL（`pg`，預設啟用，預設連接埠 `5432`）：PostgreSQL 19 協定，以及基於 `pgoutput` 的雙向邏輯複寫。
- Valkey（`valkey`，預設啟用，預設連接埠 `6379`）：Valkey 9.2 協定（預設為 RESP2，可透過 `HELLO 3` 升級至 RESP3）、Lua 5.1／函式（預設為 RESP2，可透過 `setresp(3)` 啟用 RESP3），以及 `PSYNC2`／AOF 複寫。
- MariaDB（`mariadb`，預設停用，開發藍圖，預設連接埠 `3306`）：MariaDB 13.2 協定與雙向 Binlog 複寫。
- Oracle（`oracle`，預設停用，開發藍圖，預設連接埠 `1521`）：以 [IvorySQL](https://github.com/IvorySQL/IvorySQL) 為基礎的語意、TNS 協定與邏輯變更串流。

涵蓋開源應用與管理工具核心工作流程相容性的端到端回歸測試；詳情請參閱 [compat](https://atomgit.com/anydb/compat)。

## 複製與異地備份

透過擷取各協議的原生複製串流，AnyDB 得以在不修改既有主資料庫或應用程式碼的前提下，將資料同步為複製副本：

- 跨資料中心災難恢復備份：訂閱跨資料中心上游主資料庫的變更，並將其持久化至統一的鍵值儲存。
- 唯讀與報表卸載：承接唯讀業務查詢、統計匯出與備份拉取，以減輕來源端主資料庫的負載。
- 雙向複製迴圈防護與分階段切換：利用交易來源識別碼防止複製迴圈，支援雙寫比對與遷移期間的切換演練。

## 多租戶與治理

- 組織與資料庫隔離：支援 `u64` 組織識別碼與 `u64` 資料庫識別碼。閒置組織約消耗 1 KB 的原始資料，且不分配專用執行緒或記憶體池。
- 連線排程與狀態脫水：透過 [hio](https://crates.io/crates/hio) 實作每核心綁定與無鎖網路事件迴圈。閒置連線的狀態可進行脫水並暫停，以將記憶體基線控制在合理範圍內。
- 四層級逾時治理：取組織、資料庫、使用者與會話四層級中最小的非零值作為逾時上限，對慢查詢與長時間交易施加統一約束。
- 用量計量與成本分攤：各組織、資料庫與使用者的讀寫、運算及儲存用量均即時追蹤，以支援多組織計費系統。

## 超大型容器與中文分詞

- 數億級別的容器儲存：Valkey（Redis）中的 Hash、Set、ZSet、List、Stream 與 Bitmap 容器會被拆解為具版本控制的子鍵，並儲存於鍵值儲存中。大型容器透過版本切換搭配非同步背景清理機制進行刪除，而阻塞佇列的喚醒則由變更串流與核心間通知驅動。
- 中文分詞與全文搜尋：SQL 全文搜尋與 Valkey Search 皆使用 [mcut](https://crates.io/crates/mcut) 進行中文分詞，並搭配 [lexf](https://crates.io/crates/lexf) 進行詞形還原，以建立倒排索引。

## 路線圖：MariaDB 與 Oracle

本階段對使用者可見的交付範圍包含 PostgreSQL、Valkey 與共用基礎設施。MariaDB 和 Oracle 的協定、方言、系統視圖、複製機制以及相容性測試套件仍保留在程式碼庫與回歸測試閘道中，但並未納入預設發行版。

- `app/srv` 和 `app/embed` 的預設 Cargo 功能僅包含 `pg`、`valkey`、`builtin_all` 和 `pg_abi`；若要編譯 MariaDB 或 Oracle，必須明確啟用 `mariadb` 或 `oracle` 功能。
- 容器與本機開發設定中，`mariadb.enabled` 和 `oracle.enabled` 預設值為 `false`；專用整合配置文件可重新啟用這些功能。
- 相關任務卡片位於 `issue/next/` 下，並依相容性測試套件、管理、複製、生態系應用與效能等類別進行分類。目前主線開發流程尚未針對這些任務指派並行開發軌道。
- `./test.sh` 和 `./sh/clippy.sh` 仍使用 `--all-features`，因此兩個引擎的既有測試仍維持為回歸測試閘道，而非現行驗收標準。

若要重新啟用這些功能，必須先完成 PostgreSQL、Valkey 與共用基礎設施的 P0/P1 待辦項目，提供至少一條可重現的真實應用驗收路徑，並確認這些功能不會再次爭用共用執行器或協定路徑。

## 模組結構

- `core/`：協定無關的基礎類型、算術編碼、元組序列化、全文搜尋基礎設施與向量化表達式求值。
- `net/`：跨協定的共用網路基礎元件與聆聽器組裝。
- `kv/`：統一的儲存介面（`spi`）、緊緻格式、本機 LSM 引擎、MVCC 事務、分片路由、RPC 與非同步壓縮。
- `engine/`：目錄原資料、AutoID、索引、事務性儲存、線上 DDL、分區、全文搜尋、組織目錄、用量計費與變更資料擷取。
- `sql/`：SQL 方言、中間表示、計劃最佳化、執行器、虛擬機器與觸發器。
- `db/pg/`：PostgreSQL 協定、解析、綁定、網路存取、引擎、系統視圖與邏輯複製。
- `db/valkey/`：Valkey 協定、儲存、伺服器、複製、佇列、Lua、JSON 與搜尋。
- `db/mariadb/`, `db/oracle/`：已列入路線圖的 MariaDB 和 Oracle 協定與實作。
- `plugin/`：內建擴充插件與 PG C ABI 相容的適配器。
- `app/`：嵌入式執行環境、服務守護程序、管理介面與命令列工具。
- `dev/`：測試樁與開發輔助執行環境。
- `tests/`：核心相容性評估與端到端驗證測試案例。

## 使用容器快速開始

複製獨立的 [AnyDB 容器部署儲存庫](https://github.com/anydb-run/docker)，即可用單一指令啟動本機單節點或內建控制台的開發環境：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 最小單節點服務（資料持久化至 ./data/anydb）
./up.js

# 或啟動一鍵式本機開發環境，內含免密碼的 pgAdmin 4、phpMyAdmin 與 DbGate 控制台
./dev.js
```

若您位於中國大陸網路環境，可改用 AtomGit 位址 `https://atomgit.com/anydb/docker.git`；更多設定選項與參數的說明請參閱 [docker](https://atomgit.com/anydb/docker)。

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

在儲存庫根目錄執行 `./test.sh`，即可啟用所有功能、執行一般測試並彙總失敗結果。開發期間可使用 `-p` 選擇套件、以 `--test` 選擇測試群組，避免編譯無關的測試。您也可以在最後附加測試案例名稱的片段。

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey 的權限、指令、網路、管線與儲存測試案例分別位於 `access`、`command`、`network`、`pipeline` 與 `storage`。請將新的測試案例放入對應目錄，並在 `main.rs` 中註冊模組。需要獨立全域配置器的測試必須分開編譯。

管理介面有專屬的工作空間；執行 `./app/admin/test.sh` 可驗證本機權限與使用量讀寫。加上 `--all` 還會驗證實際的資料庫建立、計算群組與計量流程，但必須先建置 `anydbd`。

### 設定

設定檔採用 [NestedText](https://nestedtext.org/) 格式，並由 [serde_nt](https://crates.io/crates/serde_nt) 解析：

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
```

- `keyspace_prefix`：各引擎共用的鍵空間前綴。
- `node_id`：全域唯一的節點識別碼。
- `auto_create_keyspace`：鍵空間不存在時是否自動建立。
- `worker_core_cnt`：工作核心數量。系統會自動額外配置一個基礎設施核心，供 CDC 與 GC 使用。
- `admin_listen`：管理介面與監控指標的監聽位址。
- `default_org_timeout`: 新建組織的預設超時範本，單位為毫秒（`0` 表示無限制）。
- `tls_mode`: 傳輸安全模式；支援 `disabled`、`allow` 與 `require`，後兩者均需同時設定 `tls_cert` 與 `tls_key`。
- `pg`、`mariadb`、`oracle`、`valkey`：各引擎的獨立設定區塊；`enabled` 控制是否啟用聆聽器，`plain_listen` 設定純文字聆聽位址。
- `valkey.inline_value_max_byte`：內嵌值的最大大小；超過此限制的值將轉至分塊路徑。

## 預編譯發布與跨平台建置

每當推送 `pg-v*` 標籤時，工作流程會在 Linux 容器中並行為 Linux、macOS 及 Windows（MSVC）的六個目標建置發布套件（`anydb.pg-<os>-<arch>.tar.zst` 與 `SHA256SUMS.txt`），並將其發布至 GitHub Releases。

本機模擬建置、驗證與一鍵發布流程：

```bash
# 使用 Docker 在本機跨編譯並驗證所有目標（預設使用 ci/env/local.env 的鏡像來源）
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# 預覽或執行一鍵發布（更新 VERSION、提交、建立標籤，並透過 SSH 推送到 GitHub）
./dist.js --dry-run
./dist.js
```

關於層級式環境變數（`ci/env/base.env`、`ci/env/ci.env`、`ci/env/local.env`）、排程影像更新及工作流程腳本文件，請參閱[跨平台發布與持續整合](https://atomgit.com/anydb/anydb/blob/main/ci/README.md)。

關於效能壓力測試與比較結果，請參閱[bench](https://atomgit.com/anydb/bench)。
