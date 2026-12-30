# 线上集群

从单机迈向线上集群，无需更换镜像或引入外部协调组件。

只需为每台主机准备一份 [NestedText](https://nestedtext.org/) 配置目录并放到 `/etc/anydb`，即可部署三节点对称高可用集群，或进一步按角色拆分为存算分离架构。

线上环境同时支持两种安装方式：通过 GitHub Releases 下载 Linux 二进制包并交由 systemd 托管，或直接使用官方 Docker 镜像运行容器。

## 安装二进制（推荐线上裸机）

以下示例从 GitHub Releases 下载对应架构的压缩包并校验 SHA-256 摘要，请将 `VERSION` 替换为目标发布版本号（如 `v0.1.0`），将 `ARCH` 替换为 `x86_64` 或 `aarch64`：

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

压缩包统一解包到 `anydb/` 子目录，避免污染当前工作目录，内部结构如下：

- `anydb/anydbd`：服务端主程序
- `anydb/anydb`：命令行客户端与运维工具
- `anydb/conf/`：默认单机配置目录（含 `node.nt`、`obj.nt`、`pg.nt`、`s3.nt`、`valkey.nt`）
- `anydb/anydb.service`：systemd 服务单元模板
- `anydb/LICENSE`：开源许可证

将二进制、配置目录与 systemd 服务单元安装到系统路径，并创建数据目录：

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

生产环境请通过 `/etc/default/anydb` 或 systemd 覆盖文件（`sudo systemctl edit anydb`）设置 `ANYDB_POSTGRESQL_PASSWORD`，避免将口令硬编码进单元文件；根租户 `adb1` 管理令牌请在首次部署后通过 `anydb init` 获取。

各配置文件字段含义与默认值见 [配置文件参考](./config.md)。

## 端口与网络规划

默认使用的端口及其用途如下：

- `5432/tcp`：PostgreSQL 协议入口，供 `psql` 与标准驱动连接。
- `6379/tcp`：Valkey 协议入口，供兼容 Redis 的客户端连接（按租户资源编号与 `adb1` 令牌认证）。
- `9000/tcp`：S3 对象存储 HTTP 网关，默认开启 SigV4 签名校验。
- `9187/tcp`：`admin_listen` 运维管理入口，提供 `/livez`、`/healthz` 探针、`/metrics` 监控指标与管理接口；线上环境请绑定内网或本机地址，避免直接暴露到公网。
- `9200` 至 `9202/udp`：节点间 QUIC 通信端口，自 `peer_listen` 起连续占用三个 UDP 端口，部署前请在集群内网防火墙放通。

## 场景一：三节点对称高可用集群

假设三台内网主机分别为 `10.0.0.1`（节点 1）、`10.0.0.2`（节点 2）、`10.0.0.3`（节点 3），共同组成三副本见证共识与 `2+1` 纠删码对象池，容忍单节点宕机不丢数据、不断服务。

在节点 1 上创建配置目录 `./conf`，写入以下五个文件：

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

`./conf/valkey.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:6379
```

在节点 2 与节点 3 上使用相同目录，仅将 `node.nt` 中的 `node_id`、`admin_listen` 与 `peer_listen` 分别改为节点 2（`2`、`10.0.0.2:9187`、`10.0.0.2:9200`）和节点 3（`3`、`10.0.0.3:9187`、`10.0.0.3:9200`）。

三台主机按以下任一方式启动服务。

方式 A：裸机 systemd 启动

将配置复制到 `/etc/anydb`，在 `/etc/default/anydb` 写入数据库口令后启动：

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

也可以直接在前台验证启动命令：

```sh
anydbd --conf-dir /etc/anydb
```

方式 B：Docker 容器启动

在三台主机分别挂载本地配置与数据目录，以宿主机网络模式启动容器：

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

三台节点全部启动后，验证节点就绪状态与见证共识状态：

先从节点响应中的一次性根租户 `adb1` 令牌获取管理凭据，再执行以下管理接口查询。

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

纯见证节点仅挂载本机 `0600` 权限的 `admin.sock`，本地初始化、恢复与排障通过该套接字完成，不暴露对外管理 HTTP。

此时向任意节点的 `5432`、`6379` 或 `9000` 端口写入数据，都会经由分片路由与对象层自动完成跨节点持久化；业务侧在前端挂接常规四层负载均衡器即可对外提供统一入口。

## 场景二：按角色拆分为存算分离集群

当业务吞吐继续增长时，可以把有状态存储与无状态计算入口拆开部署，各层独立扩缩。

- 独立无状态协议网关（例如节点 4 `10.0.0.4`）：

  在 `node.nt` 中关闭本地存储与共识，只保留指向后端集群的路由列表，并在配置目录中仅放置 `pg.nt` 或 `s3.nt`。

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

- 独立异步压实节点：

  在低成本机器上配置 `compact.nt`，运行 `anydbd --roles compact` 或独立守护进程 `anydb-compactd`。

  将 LSM 合并与垃圾回收移出在线查询节点。

- 跨机房双向 TLS 加固：

  节点跨公网通信时，必须在 `node.nt` 的 `tls` 段配置完整的 `peer_ca_cert`、`peer_cert` 与 `peer_key`，启用节点间 QUIC 双向认证与加密。

- Linux 裸 NVMe 直写：

  生产存储节点可在 `obj.nt` 的 `nvme_li` 中声明裸块设备路径。

  首次初始化空白裸盘，须通过 `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` 显式核准设备身份，避免误写系统盘。

## 下一步

- [初始化与凭据管理](./init.md)：在集群节点通过 `admin_uds` 与 `anydb init` 完成全引擎统一初始化。
- [PostgreSQL 开通与权限](../pg/provision.md)：连接数据库、管理多组织资源、使用内置扩展与查询用量。
- [对象存储开通与部署](../storage/provision.md)：获取访问密钥并通过 AWS CLI 或 SDK 读写对象。
- [对象存储在线扩容与运维](../storage/ops.md)：预检、热扩容、权重引流与优雅排空。
- [函数运行时开通与部署](../fn/provision.md)：部署函数、管理密钥与配置触发器。
- [配置文件参考](./config.md)：查阅所有 `.nt` 配置文件与环境变量的完整说明。
- [架构总览](../arch/overview.md)：了解分层设计、多租户治理与各层整合方式（详见 [对象存储层](../arch/storage.md) 与 [关系数据库层](../arch/db.md)）。
