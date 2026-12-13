# AnyDB 容器化部署與映像發布

提供面向 AnyDB 的多架構容器映像、本地演示編排集群以及公網發布工具。

映像基於最小動態運行時封裝，兼顧緊湊體積與外部擴展能力，開箱即可對接 TiKV 集群體驗 PostgreSQL、MariaDB 與 Valkey 協定服務。

## 目錄說明

- `.dockerignore`：建置上下文白名單，僅放行編譯產物與預設設定目錄
- `.env`：演示編排使用的預設映像標籤與宿主機映射埠環境變數
- `Dockerfile`：面向跨架構產物打包的輕量運行時映像定義
- `Dockerfile.source`：面向無交叉編譯環境的獨立多階段原始碼建置定義
- `dist.js`：基於 Bun 的跨架構編譯與公網儲存庫推送腳本
- `docker-compose.yml`：單節點演示集群編排檔案，顯式掛載持久化資料目錄
- `conf/anydb.nt`：容器內主服務設定模板，預設對接同網路內的 PD 節點
- `conf/pd.toml`：單副本 PD 服務設定
- `conf/tikv.toml`：開啟第二代介面與 TTL 的 TiKV 儲存設定

## 映像選型與建置策略

- 運行底層採用 [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) 非特權變體，僅保留最小運行時動態函式庫與憑證，剔除命令解譯器與封裝管理器，在縮減體積的同時保留動態載入外部 PostgreSQL 擴展的能力
- 編譯期啟用全量連結時最佳化、單編譯單元、直接中止例外策略與符號裁減，在宿主機經交叉編譯產出雙架構可執行檔案後直接裝入底層映像
- 處理器指令基線方面，桌面及伺服器平台要求支援 AVX2 與 AES 指令集，嵌入式與高密度伺服器平台要求支援擴展加密與向量指令集

## 啟動演示集群

以下編排會同時拉起元資料調度節點、分散式鍵值儲存節點以及主服務，並將持久化資料目錄直接掛載至宿主機工作目錄，便於觀察磁碟寫入並在重建容器後保留狀態。

1. 建立宿主機持久化掛載目錄並背景啟動集群：

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. 宿主機與容器資料卷映射關係如下：

- `./data/pd` 掛載至調度節點 `/pd-data`，用於持久保存集群拓撲與時間戳分配狀態
- `./data/tikv` 掛載至儲存節點 `/tikv-data`，用於持久保存底層鍵值與日誌資料

3. 檢查集群健康狀態與內建偵測探针：

```bash
# 查看容器運行與健康檢查狀態
docker compose ps

# 運行內建診斷工具，校驗元資料節點、儲存引擎與協定監聽連通性
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# 存取管理端健康與存活探针
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. 連接各協定監聽埠進行讀寫體驗：

```bash
# 連接 PostgreSQL 協定埠
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# 連接 MariaDB 協定埠
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# 連接 Valkey 協定埠
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. 查看持久化目錄、停止與重置資料：

```bash
# 檢查宿主機掛載目錄下的持久化資料檔案
ls -lh data/tikv data/pd

# 僅停止並卸載容器，保留宿主機磁碟資料以便下次恢復
docker compose down

# 需要全新初始化集群時清理本地資料目錄
rm -rf data/pd data/tikv
```

若宿主機啟用了獨立命名的守護程式上下文，請附加 `--context` 參數或匯出對應環境變數後再執行編排命令。

## 編譯與發布到公網

### 環境要求

- 執行發布腳本所需的 Bun 運行時
- 工具鏈設定指定版本的夜間版 Rust 編譯器及標準函式庫原始碼元件
- 用於跨架構交叉編譯的 Zig 與包裝建置器
- 已提前完成目標公共映像儲存庫驗證登入的容器引擎環境

### 一鍵發布流程

進入容器目錄後，可視需求執行預覽、正式公網推送或本地單架構驗證：

```bash
cd anydb/docker/anydb

# 預覽識別到的上下文、儲存庫名稱、版本號與待執行命令序列
./dist.js --dry-run

# 交叉編譯雙架構產物，製作混合清單映像並推送至公網儲存庫
./dist.js

# 僅在本地建置當前架構映像用於驗證，不向公網推送
./dist.js --no-push --platforms linux/arm64
```

常用腳本選項說明：

- `--image`：覆蓋目標映像儲存庫名稱，未傳時優先讀取環境變數或當前已登入帳號預設儲存庫
- `--tag`：追加指定發布的映像標籤，預設同時發布版本標籤、版本加提交摘要標籤與預設最新標籤
- `--platforms`：覆蓋目標建置平台清單，預設涵蓋常見個人電腦與雲主機處理器架構
- `--glibc`：覆蓋目標基礎函式庫最低相容版本後綴
- `--context`：顯式指定容器引擎上下文名稱，未傳時自動逐一偵測存活節點
- `--builder`：覆蓋多架構建置器實例名稱
- `--skip-build`：跳過編譯器建置步驟，直接重用本地目標目錄中已有的發行產物重新封裝
- `--no-push`：關閉公網推送動作，單平台建置時直接裝入本地映像庫
- `--dry-run`：僅列印解析結果與指令計畫，不觸發實際編譯或映像推送

### 獨立原始碼多階段建置

在無預裝交叉編譯器的持續整合環境，可在程式碼工作區根目錄執行標準多階段描述檔案完成封包推送：

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
