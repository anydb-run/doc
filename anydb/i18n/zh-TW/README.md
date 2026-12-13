# AnyDB

AnyDB 是純 Rust 撰寫的分散式多協定資料庫，基於 [TiKV](https://github.com/tikv/tikv) 鍵值儲存與每核無鎖排程建置，原生相容 PostgreSQL(PG)、MariaDB(MySQL)、Oracle(IvorySQL) 與 Valkey(Redis) 四種協定。

它將多種協定收斂到同一套分散式儲存、多租戶與計量底座之上，避免為不同引擎分別維護叢集；同時支援千萬級規模以下的平滑橫向擴展與百萬級閒置連線託管。

除作為獨立主庫執行外，AnyDB 也可以直接掛載為現有 PostgreSQL(PG)、MariaDB(MySQL)、Oracle、Valkey(Redis) 主庫的從庫，用於異地備份、唯讀分析分流與漸進式遷移。

## 協定支援

伺服器端預設啟用全部協定，可透過 Cargo 特性開關依需求裁剪；各協定監聽獨立埠，並按可設定前綴隔離各自 Keyspace，因此單套 TiKV 叢集可以承載多個互不干擾的 AnyDB 實例。

| 協定 | 預設埠 | 特性開關 | 相容與複製範圍 |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 協定與 `pgoutput` 雙向邏輯複製 |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 協定與 Binlog 雙向複製 |
| Oracle(IvorySQL) | `1521` | `oracle` | 參考 [IvorySQL](https://github.com/IvorySQL/IvorySQL) 語義、TNS 協定與邏輯變更流 |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 協定（預設 RESP2，支援 `HELLO 3` 升級 RESP3）、Lua 5.1/Function（預設 RESP2，支援 `setresp(3)` 啟用 RESP3）與 `PSYNC2`/AOF 複製 |

主流程相容性與開源應用、管理端工具的端對端回歸測試位於 [compat](https://atomgit.com/anydb/compat)。

## 從庫與異地備份

透過各協定原生複製流接入，AnyDB 可以在不更改既有業務主庫與應用程式碼的前提下作為從庫同步資料：

- 異地容災備份：跨機房訂閱上游主庫變更，集中持久化到同一套 TiKV 叢集。
- 唯讀與報表分流：承接業務唯讀查詢、統計匯出與備份拉取，減輕源主庫壓力。
- 雙向防回圈與灰階切換：透過交易來源標識避免回圈複製，支援遷移期間雙寫比對與切換演練。

## 多租戶與治理

- 租戶與資料庫隔離：支援 `u64` 級租戶與 `u64` 級資料庫標識；閒置租戶僅佔用約 1 KB 中繼資料，不分配獨立執行緒或空 Region。
- 連線排程與脫水：基於 [hio](https://crates.io/crates/hio) 實現每核綁定與無鎖網路事件迴圈，閒置連線狀態可脫水停放以控制記憶體地板。
- 四級逾時治理：按租戶、資料庫、使用者、工作階段四層取最小非零值作為逾時上限，統一約束慢查詢與長交易。
- 用量分帳：按租戶、按資料庫、按使用者即時統計讀寫、運算與儲存用量，便於搭建多租戶計費體系。

## 海量容器與中文分詞

- 億級容器儲存：Valkey(Redis) 下的 Hash、Set、ZSet、List、Stream、Bitmap 按版本化子鍵拆分存放在 TiKV 中，大容器刪除透過版本切換配合後台非同步清理完成，阻塞佇列借助變更流與核間通知喚醒。
- 中文分詞與全文檢索：SQL 全文檢索與 Valkey 搜尋共用 [mcut](https://crates.io/crates/mcut) 中文分詞及 [lexf](https://crates.io/crates/lexf) 詞形歸併建置倒排索引。

## 模組結構

| 目錄 | 職責 |
| --- | --- |
| `core/` | 協定無關的型別、算術編碼、元組序列化與向量化運算式求值 |
| `codec/` | 二進位編碼與程式碼生成工具 |
| `kv/` | TiKV gRPC 傳輸層、流控、Keyspace 句柄與交易協調 |
| `engine/` | 目錄中繼資料、AutoID、索引、交易儲存、線上 DDL、分區與全文檢索 |
| `pg/` | PostgreSQL 線協定、網路接入、SPI、邏輯複製與伺服器端 |
| `sql/` | SQL 解析、最佳化器、執行計劃生成、系統檢視、程序語言與觸發器 |
| `plugin/` | 內建外掛模組與 PG C ABI 相容適配 |
| `app/` | 嵌入式執行階段、服務守護程序與命令列工具 |
| `tests/` | 核心相容性評測與端對端校驗用例 |

## 容器快速啟動

複製獨立的 [AnyDB 容器部署儲存庫](https://github.com/anydb-run/docker) 即可一鍵體驗演示叢集或含內建控制台的本機開發環境：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 最小演示叢集（資料持久化掛載在 ./data/pd 與 ./data/tikv）
mkdir -p data/pd data/tikv && docker compose up -d

# 或啟動含免密 pgAdmin 控制台的本機一鍵開發環境
cd dev && ./up.js
```

國內網路可改用 AtomGit 位址 `https://atomgit.com/anydb/docker.git`；更多配置與參數說明見 [docker](https://atomgit.com/anydb/docker)。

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

設定檔採用 [NestedText](https://nestedtext.org/) 格式（由 [serde_nt](https://crates.io/crates/serde_nt) 解析）：

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`：API v2 Keyspace 名稱。
- `auto_create_keyspace`：Keyspace 缺失時是否透過 PD 自動建立。
- `worker_core_cnt`：工作核心數量，另外自動分配 1 個基礎設施核心負責 CDC 與 GC。
- `plain_listen`：明文服務監聽位址。
- `admin_listen`：管理端與監控指標監聽位址。
- `default_tenant_timeout`：新建租戶預設逾時範本（毫秒，`0` 表示不限制）。
- `tls_mode`：傳輸安全模式，支援 `disabled`、`allow`、`require`。
- `tikv.pd_endpoint_li`：逗號分隔的 PD 節點位址列表。

效能壓測與對比結果見 [bench](https://atomgit.com/anydb/bench)。
