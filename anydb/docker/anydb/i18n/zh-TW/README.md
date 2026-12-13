# AnyDB 容器映像檔建置與公開網域發布

提供針對 AnyDB 的多架構容器映像檔定義、基礎服務設定以及自動化編譯與推送工具。

映像檔以極簡動態執行時基底封裝而成，在縮減體積的同時，仍保留動態載入外部擴充模組的能力，開箱即能與分散式鍵值儲存叢集對接，並提供相容協定服務。

## 目錄說明

- `.dockerignore`：建置情境白名單，僅放行交叉編譯產物與預設設定目錄
- `Dockerfile`：面向跨架構產物打包的輕量運行時映像定義
- `Dockerfile.source`：面向無交叉編譯環境的獨立多階段原始碼建置定義
- `dist.js`：基於 Bun 的跨架構編譯、公開網域倉庫推送與簡介頁同步指令碼
- `conf/anydb.nt`：打包至映像檔中的預設伺服器端設定範本

## 快速啟動容器叢集

日常體驗、示範編排，以及內含管理控制台的本機一鍵開發環境，已拆分為獨立子倉庫，請直接複製該部署倉庫以啟動：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 啟動輕量示範叢集（自動掛載 ./data/pd 與 ./data/tikv）
mkdir -p data/pd data/tikv
docker compose up -d

# 或使用一鍵開發除錯指令碼，啟動內建控制台的完整本機環境
cd dev && ./up.js
```

無法存取 GitHub 時，可改用 AtomGit 位址複製：`https://atomgit.com/anydb/docker.git`。更多目錄與選項說明請見 [容器部署倉庫](https://github.com/anydb-run/docker)。

## 映像選型與建置策略

- 執行時基底採用 [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) 的非特權變體，僅保留最簡執行時動態函式庫與憑證，移除命令解釋器與套件管理器，同時保留動態載入外部擴充模組的能力
- 編譯期啟用全量連結時最佳化、單編譯單元、直接中止例外策略與符號裁減，在宿主機經交叉編譯產出雙架構可執行檔案後直接裝入底層映像
- 處理器指令基線方面，桌面及伺服器平台要求支援 AVX2 與 AES 指令集，嵌入式與高密度伺服器平台要求支援擴展加密與向量指令集

## 編譯與發布到公網

### 環境要求

- 執行發布腳本所需的 Bun 運行時
- 工具鏈設定指定版本的夜間版 Rust 編譯器及標準函式庫原始碼元件
- 用於跨架構交叉編譯的 Zig 與包裝建置器
- 已提前完成目標公共映像儲存庫驗證登入的容器引擎環境

### 一鍵發布流程

進入映像檔打包目錄後，可視需要執行預覽、正式公開網域推送、僅更新簡介頁，或本機單一架構驗證：

```bash
cd anydb/docker/anydb

# 預覽識別到的上下文、儲存庫名稱、版本號與待執行命令序列
./dist.js --dry-run

# 交叉編譯雙架構產物，建立混合清單映像檔，推送至公開網域倉庫並同步英文簡介頁
./dist.js

# 僅同步倉庫英文簡介頁至 Docker Hub，不觸發映像檔編譯與推送
./dist.js --readme-only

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
- `--readme`：明確指定用於更新 Docker Hub 倉庫簡介頁的文件路徑（預設優先使用部署倉庫根目錄文件，超過限制時則回退至內建的純英文原始文件）
- `--readme-only`：僅同步更新 Docker Hub 倉庫簡介頁，跳過編譯與映像檔推送
- `--no-readme`：推送映像檔後跳過同步 Docker Hub 倉庫簡介頁
- `--dry-run`：僅列印解析結果與指令計畫，不觸發實際編譯或映像推送

### 獨立原始碼多階段建置

在未預裝交叉編譯器的持續整合環境中，可在主程式碼工作區根目錄執行標準多階段描述檔，以完成打包與推送：

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
