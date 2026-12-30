# 線上集群

從單機邁向線上集群，無需更換映像檔或引入外部協調元件。

只需為每台主機準備一份 [NestedText](https://nestedtext.org/) 設定目錄並放到 `/etc/anydb`，即可部署三節點對稱高可用集群，或進一步按角色拆分為存算分離架構。

線上環境同時支援兩種安裝方式：透過 GitHub Releases 下載 Linux 二進位套件並交由 systemd 託管，或直接使用官方 Docker 映像檔執行容器。

## 安裝二進位（推薦線上裸機）

以下範例從 GitHub Releases 下載對應架構的壓縮包並校驗 SHA-256 摘要，請將 `VERSION` 替換為目標發布版本號（如 `v0.1.0`），將 `ARCH` 替換為 `x86_64` 或 `aarch64`：

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

壓縮包統一解包到 `anydb/` 子目錄，避免污染目前工作目錄，內部結構如下：

- `anydb/anydbd`：服務端主程式
- `anydb/anydb`：命令列用戶端與維運工具
- `anydb/conf/`：預設單機設定目錄（含 `node.nt`、`obj.nt`、`pg.nt`、`s3.nt`）
- `anydb/anydb.service`：systemd 服務單元範本
- `anydb/LICENSE`：開源授權條款

將二進位、設定目錄與 systemd 服務單元安裝到系統路徑，並建立資料目錄：

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

生產環境請透過 `/etc/default/anydb` 或 systemd 覆寫檔案（`sudo systemctl edit anydb`）設定 `ANYDB_POSTGRESQL_PASSWORD`，避免將口令硬編碼進單元檔；根租戶 `adb1` 管理令牌請在首次部署後透過 `anydb init` 取得。

各設定檔欄位含義與預設值見 [設定檔參考](./config.md)。

## 埠號與網路規劃

除對外埠號（`5432`、`9000`、`9187`）外，節點間 QUIC 通訊會佔用自 `peer_listen` 起的連續三個 UDP 埠號（預設 `9200` 至 `9202`）。

部署前請在集群內網防火牆放通這組 UDP 埠號。

`admin_listen` 提供健康檢查、監控指標與管理介面，線上環境請綁定內網或本機位址，避免直接暴露到公網。

## 情境一：三節點對稱高可用集群

假設三台內網主機分別為 `10.0.0.1`（節點 1）、`10.0.0.2`（節點 2）、`10.0.0.3`（節點 3），共同組成三副本見證共識與 `2+1` 糾刪碼物件池，容忍單節點宕機不丟資料、不斷服務。

在節點 1 上建立設定目錄 `./conf`，寫入以下四個檔案：

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

在節點 2 與節點 3 上使用相同目錄，僅將 `node.nt` 中的 `node_id`、`admin_listen` 與 `peer_listen` 分別改為節點 2（`2`、`10.0.0.2:9187`、`10.0.0.2:9200`）和節點 3（`3`、`10.0.0.3:9187`、`10.0.0.3:9200`）。

三台主機按以下任一方式啟動服務。

方式 A：裸機 systemd 啟動

將設定複製到 `/etc/anydb`，在 `/etc/default/anydb` 寫入資料庫口令後啟動：

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

也可以直接在前景驗證啟動指令：

```sh
anydbd --conf-dir /etc/anydb
```

方式 B：Docker 容器啟動

在三台主機分別掛載本地設定與資料目錄，以主機網路模式啟動容器：

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

三台節點全部啟動後，驗證節點就緒狀態與見證共識狀態：

先從節點回應中的一次性根租戶 `adb1` 令牌取得管理憑證，再執行以下管理介面查詢。

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

此時向任意節點的 `5432` 或 `9000` 埠號寫入資料，都會經由分片路由與物件層自動完成跨節點持久化；業務側在前端掛接常規四層負載平衡器即可對外提供統一入口。

## 情境二：按角色拆分為存算分離集群

當業務吞吐量持續增長時，可以把有狀態儲存與無狀態計算入口拆開部署，各層獨立擴縮。

- 獨立無狀態協定網關（例如節點 4 `10.0.0.4`）：

  在 `node.nt` 中關閉本地儲存與共識，只保留指向後端集群的路由清單，並在設定目錄中僅放置 `pg.nt` 或 `s3.nt`。

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- 獨立非同步壓實節點：

  在低成本機器上設定 `compact.nt`，執行 `anydbd --roles compact` 或獨立守護程序 `anydb-compactd`。

  將 LSM 合併與垃圾回收移出線上查詢節點。

- 跨機房雙向 TLS 加固：

  節點跨公網通訊時，必須在 `node.nt` 的 `tls` 段設定完整的 `peer_ca_cert`、`peer_cert` 與 `peer_key`，啟用節點間 QUIC 雙向驗證與加密。

- Linux 裸 NVMe 直寫：

  生產儲存節點可在 `obj.nt` 的 `nvme_li` 中宣告裸區塊裝置路徑。

  首次初始化空白裸碟，須透過 `--roles obj --init-raw-cluster <32位十六進位集群標識> --init-raw-device <主要裝置號:次要裝置號:位元組數>` 明確核准裝置身分，避免誤寫系統碟。

## 下一步

- [初始化與憑證管理](./init.md)：在集群節點透過 `admin_uds` 與 `anydb init` 完成全引擎統一初始化。
- [PostgreSQL 開通與權限](../pg/provision.md)：連接資料庫、管理多組織資源、使用內建擴充套件與查詢用量。
- [物件儲存開通與部署](../storage/provision.md)：取得存取金鑰並透過 AWS CLI 或 SDK 讀寫物件。
- [物件儲存線上擴容與維運](../storage/ops.md)：預檢、熱擴容、權重導流與優雅排空。
- [函式執行時開通與部署](../fn/provision.md)：部署函式、管理金鑰與設定觸發器。
- [設定檔參考](./config.md)：查閱所有 `.nt` 設定檔與環境變數的完整說明。
- [架構總覽](../arch/overview.md)：了解分層設計、多租戶治理與各層整合方式（詳見 [物件儲存層](../arch/storage.md) 與 [關係資料庫層](../arch/db.md)）。
