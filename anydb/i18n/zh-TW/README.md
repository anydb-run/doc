# AnyDB

AnyDB 是一款分散式、多協定資料庫，完全以 Rust 編寫。其建構於 [TiKV](https://github.com/tikv/tikv) 鍵值儲存與無鎖每核心排程之上，目前以 PostgreSQL（PG）與 Valkey（Redis）為主線，同時持續強化共用的組織結構、型錄、交易、索引與垃圾回收基礎設施。MariaDB（MySQL）與 Oracle（IvorySQL）保留其實作與測試，但預設停用並移至發展路線圖。

它將多個協定整合於單一的分散式儲存、多租用戶與計量基礎設施之上，免除為不同引擎維護獨立叢集的需求。同時支援平滑的水平擴展，規模可達數千萬級別，並可承載數百萬個閒置連線。

除了作為獨立的主資料庫運行外，AnyDB 還可直接附加為現有 PostgreSQL（PG）或 Valkey（Redis）主資料庫的複本，用於離站備份、唯讀分析卸載及增量遷移。MariaDB 與 Oracle 的同類功能仍列於發展路線圖中。

## 協定支援

伺服器預設啟用 PostgreSQL 與 Valkey，並可透過 Cargo 特性旗標進行選擇性裁減。MariaDB 與 Oracle 不屬於預設特性集，需明確選取啟用。每個協定監聽獨立端口，並使用可配置的權首隔離自身的 Keyspace，使單一 TiKV 叢集得以承載多個 AnyDB 執行個體而互不干擾。

| 協定 | 預設端口 | 特性旗標 | 預設狀態 | 相容性與複製範圍 |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | 已啟用 | PostgreSQL 19 協定及透過 `pgoutput` 的雙向邏輯複製 |
| Valkey(Redis) | `6379` | `valkey` | 已啟用 | Valkey 9.2 協定（預設 RESP2，可透過 `HELLO 3` 升級至 RESP3）、Lua 5.1/Function（預設 RESP2，可透過 `setresp(3)` 啟用 RESP3），以及 `PSYNC2`/AOF 複製 |
| MariaDB(MySQL) | `3306` | `mariadb` | 已停用，路線圖 | MariaDB 11.8 協定及雙向 Binlog 複製 |
| Oracle(IvorySQL) | `1521` | `oracle` | 已停用，路線圖 | 基於 [IvorySQL](https://github.com/IvorySQL/IvorySQL) 的語義、TNS 協定及邏輯變更串流 |

涵蓋與開源應用程式及管理工具之核心工作流相容性的端到端回歸測試，可在 [compat](https://atomgit.com/anydb/compat) 中找到。

## 複本與離站備份

透過擷取各協議的原生複製串流，AnyDB 得以作為複製節點同步資料，而無需修改現有的主資料庫或應用程式程式碼：

- 異地災難恢復備份：訂閱跨資料中心之上游主節點的變更，並將這些變更集中持久化至同一個 TiKV 叢集。
- 唯讀與報表負載分流：處理唯讀業務查詢、統計匯出與備份拉取，以減輕來源主節點的負載。
- 雙向迴圈防護與分階段切換：利用交易來源識別碼防止複製迴圈，並支援遷移期間的雙寫比對與切換演練。

## 多租戶與治理

- 組織與資料庫隔離：支援 `u64` 組織識別碼與 `u64` 資料庫識別碼。閒置組織僅消耗約 1 KB 元資料，且不配置專用執行緒或空的 Region。
- 連線排程與脫水機制：透過 [hio](https://crates.io/crates/hio) 實作每核心固定綁定與無鎖網路事件迴圈。閒置連線狀態可進行脫水與掛起，以將記憶體底限控制在可接受範圍內。
- 四層級超時治理：以組織、資料庫、使用者與會話層級中最小的非零值作為超時上限，對慢速查詢與長時間執行的交易提供統一的約束。
- 用量計量與成本攤分：提供按組織、資料庫與使用者劃分的讀寫、運算與儲存用量即時統計，便於建立多組織計費系統。

## 大規模容器與中文字詞切割

- 數億個容器的儲存：Valkey（Redis）中的 Hash、Set、ZSet、List、Stream 與 Bitmap 容器會被拆分為帶版本的子鍵並儲存於 TiKV。大型容器透過版本切換搭配非同步背景清理來刪除，而阻塞佇列的喚醒則由變更串流與核心間通知驅動。
- 中文字詞切割與全文搜尋：SQL 全文搜尋與 Valkey Search 皆使用 [mcut](https://crates.io/crates/mcut) 進行中文字詞切割，並使用 [lexf](https://crates.io/crates/lexf) 進行詞形正規化，以建立倒排索引。

## 發展路線：MariaDB 與 Oracle

本階段對使用者可見的交付範圍為 PostgreSQL、Valkey 及共享基礎設施。MariaDB 與 Oracle 的協定、方言、系統檢視、複製及相容性套組仍保留於儲存庫與回歸門檻中，但不屬於預設發行版：

- `app/srv` 與 `app/embed` 的預設 Cargo features 僅包含 `pg`、`valkey`、`builtin_all` 與 `pg_abi`；要建置 MariaDB 或 Oracle 須明確指定 `mariadb` 或 `oracle` feature。
- 容器與本機開發配置將 `mariadb.enabled` 與 `oracle.enabled` 預設為 `false`；專用的整合配置可重新開啟。
- 其任務卡片位於 `issue/next/` 下，依相容性套組、管理、複製、生態系應用與效能分類。目前主線不為其排定併行開發軌道。
- `./test.sh` 與 `./sh/clippy.sh` 持續使用 `--all-features`，因此兩個引擎的既有測試仍作為無回歸門檻，而非當前的驗收目標。

重新啟用需要清空 PostgreSQL、Valkey 及共享基礎設施的 P0/P1 待辦事項，提供至少一條可重現的真實應用驗收路徑，並確認它們不會再次接管共用的執行器或協定路徑。

## 模組結構

| 目錄 | 職責 |
| --- | --- |
| `core/` | 協定無關型別、算術編碼、元組序列化與向量化運算式評估 |
| `codec/` | 二進位編碼與程式碼產生工具 |
| `kv/` | TiKV gRPC 傳輸層、流量控制、Keyspace 句柄與交易協調 |
| `engine/` | Catalog 中繼資料、AutoID、索引、交易式儲存、線上 DDL、分割與全文搜尋 |
| `pg/` | PostgreSQL 連線協定、網路進入、SPI、邏輯複製與伺服器 |
| `sql/` | SQL 解析、最佳化器、執行計畫產生、系統檢視、程序語言與觸發器 |
| `plugin/` | 內建延伸外掛與 PG C ABI 相容性適配器 |
| `app/` | 嵌入式執行時、服務守護程序與命令列工具 |
| `tests/` | 核心相容性評估與端對端驗證測試用例 |

## 使用容器快速開始

複製獨立的 [AnyDB 容器部署儲存庫](https://github.com/anydb-run/docker)，即可一鍵啟動示範集群或內建主控台的本機開發環境：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 最小核心集群（資料持久化掛載於 ./data/pd 和 ./data/tikv）
./up.js

# 或使用一鍵本地開發環境啟動，包含免密碼的 pgAdmin 4 和 phpMyAdmin 主控台
./dev.js
```

位於中國大陸網路環境時，可使用 AtomGit 網址 `https://atomgit.com/anydb/docker.git` 替代；更多設定選項與參數資訊請參見 [docker](https://atomgit.com/anydb/docker)。

## 建置與執行

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

設定檔採用 [NestedText](https://nestedtext.org/) 格式，並由 [serde_nt](https://crates.io/crates/serde_nt) 解析：

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`：API v2 金鑰空間名稱。
- `auto_create_keyspace`：若金鑰空間不存在，是否自動透過 PD 建立。
- `worker_core_cnt`：工作者核心數。系統會自動額外分配一個基礎設施核心用於 CDC 與 GC。
- `plain_listen`：明碼服務的監聽位址。
- `admin_listen`：管理介面與監控指標的監聽位址。
- `default_org_timeout`：新建立組織的預設逾時範本，單位為毫秒（`0` 表示無限制）。
- `tls_mode`：傳輸安全模式；支援 `disabled`、`allow` 與 `require`。
- `tikv.pd_endpoint_li`：以逗號分隔的 PD 節點位址列表。

效能壓力測試與對比結果請參見 [bench](https://atomgit.com/anydb/bench)。
