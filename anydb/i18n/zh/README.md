<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="点击试用 AnyDB 分布式数据库" />
    </picture>
  </a>
</p>

# AnyDB

人工智能时代，数据库的主要使用者，正在从人类变成智能体。

一次对话、一个任务、一次应用生成，数据库随时随地创建，持续增长。

这种无限数据库的新模式，直接击穿了传统数据库架构：

- 扛不住的海量微库：

  传统数据库按实例分配进程、共享内存与连接池，空跑也要占用大量内存。

  面对随时创建、长期休眠的无限微库，硬件与账单都算不过账。

- 运维复杂度高：

  写一个完整网站，要分别配置数据库、对象存储、域名、证书、邮件与定时任务。

  随着开发成本不断降低，「一句话做一个网站」成为常态。给智能体搭建环境、申请与配置各类 API 密钥，正在成为新的主要运维成本。

  多套服务各自为政，难以围绕单个项目统一授权、隔离与一键回收。

- 缺少机器调用护栏：

  智能体自动建表、生成查询，流量高度突发。

  缺少租户隔离、多级超时、配额限制与实耗计量，单个失控任务就能拖垮整片集群。

- 开发与生产割裂：

  本地跑一套单机轻库，线上换一套重型集群并外挂协调与存储组件。

  两套环境架构不同，迁移与排障成本居高不下。

AnyDB 为此而生，用纯 Rust 从零构建。

轻量多租户、四级超时、配额治理与实时用量计量，全部下沉到统一内核。

空闲组织几乎不占常驻线程与内存，空闲连接可脱水归还物理页。

同一套自研对称对象存储与分布式键值引擎之上，原生提供 PostgreSQL（内置向量与中文全文检索）与 S3 对象存储。

按需还可启用定时任务、无服务器脚本、DNS、域名证书与邮件能力。

单机部署，是无外部依赖的超融合程序。

多机扩展，同一份镜像即可按角色拆分为存算分离集群，按需弹性扩缩。

## 技术架构

AnyDB 采用自底向上的单向分层架构，上层只依赖下层契约，消除模块间循环耦合。

```text
+-------------------------------------------------------------------+
|  协议与边缘入口层   PostgreSQL · S3 网关 · DNS · 邮件 · 定时 · 脚本 |
+-------------------------------------------------------------------+
|  关系与多租户层     SQL 优化执行 · 目录/索引/在线DDL · 组织与计量   |
+-------------------------------------------------------------------+
|  键值与缓存层       分布式 LSM 与 MVCC 事务 · 混合缓存 · 独立压实   |
+-------------------------------------------------------------------+
|  集群与共识层       QuePaxa 见证共识 · 租约纪元 · 一致性分片路由    |
+-------------------------------------------------------------------+
|  对称对象存储层     本地段直写/裸盘 · 纠删码条带 · WAL复制与自愈    |
+-------------------------------------------------------------------+
|  运行时与算法底座   hio 每核无锁事件循环 · QUIC/mTLS · 零拷贝编解码 |
+-------------------------------------------------------------------+
```

### 运行时与基础算法层

底座运行在自研的 [hio](https://atomgit.com/anydb/hio) 每核单线程异步运行时与 `alg` 算法库之上。

- 每核无锁调度：

  各工作核独享事件循环、内存池与连接监听，热路径无原子锁竞争。

- 原生驱动与内存回收：

  Linux 优先使用 `io_uring` 并自动回退至 `epoll`，兼容 macOS 与 Windows。

  空闲连接可脱水挂起，及时归还物理内存。

- 零拷贝传输：

  节点间基于 QUIC 与双向 TLS 通信，配合紧凑二进制编解码降低网络开销。

### 对称对象存储层

`obj` 层直接管理本地目录或 Linux 裸块设备，是系统唯一的持久化底座。

- 段追加写入：

  数据以不可变段顺序落盘，附带校验与设备身份标记，防止盘符变化导致误写。

- 纠删码与自愈：

  多节点按池切分数据块与校验块，配合日志复制保证持久性。

  单盘或节点故障后，后台自动重建缺失分片。

### 见证共识与分片路由层

`cluster` 层负责成员管理、租约与分片路由，不依赖独立的重型元数据中心。

- 轻量见证共识：

  内置 `quepaxa` 维护拓扑、纪元与分片租约，故障切换不脑裂。

- 一致性路由：

  使用 `memento_hash` 映射分片，扩缩容仅迁移必要区间。

### 分布式键值、混合缓存与独立压实层

`kv`、`cache` 与 `compact` 在对象层之上构建强一致的分布式事务键值引擎。

- 面向对象 LSM 与 MVCC：

  基于混合逻辑时钟提供快照隔离与跨分片事务，有序数据直接沉淀到对象层。

- 混合缓存：

  `HybridCache` 组合内存与本地 NVMe 区域缓存，承接热点读写。

- 独立异步压实：

  LSM 合并与垃圾回收拆分为无状态压实角色，可交由 `anydb-compactd` 在独立低成本机器运行，不干扰在线查询。

### 关系引擎与协议入口层

全部对外服务共享同一套键值与对象接口，以原生协议接入现有生态。

- PostgreSQL 兼容引擎（`rel`、`sql`、`db/pg`、`plugin`）：

  原生实现线协议、优化器、向量化执行、在线结构变更与逻辑复制。

  内置 `pgvector`、`pg_trgm`、`pgcrypto`、`uuid-ossp`、`citext`、`hstore` 与中文全文检索，并支持 `pg_abi` 外部扩展。

- S3 对象存储网关（`proto/s3`）：

  原生提供 SigV4 鉴权、分片上传、版本控制、服务端加密与生命周期清理。

  小对象自动打包，元数据落键值层，数据块直落对象层。

- 边缘与运维协议（`proto/dns`、`proto/mail`、`proto/cert`、`cron`、`worker`）：

  按需启用权威 DNS、邮件收发、证书管理、分布式定时任务与基于 `workerd` 的无服务器脚本。

- 远期规划：

  后续将在同一套底座上扩展 Valkey、MariaDB 与 Oracle 协议支持。

### 多租户治理层

`tenant` 层贯穿所有协议，为多组织共享集群提供隔离与计量。

- 轻量隔离：

  按组织与数据库切分键空间和权限边界，空闲组织几乎不占常驻线程与内存。

- 超时与配额：

  按组织、数据库、角色与会话多级限制慢查询与并发，统一约束 PostgreSQL 与 S3 配额。

- 实时计量：

  按组织持续统计计算、读写与存储消耗，便于对接计费。

## 各层如何整合

分层不意味着层层网络转发。AnyDB 通过三套机制把多层能力整合成一个整体。

- 契约与静态组装：

  各层边界定义在 `spi` 中，编译期通过静态泛型链装配已启用引擎，热路径无动态分派。

- 同进程与跨节点透明切换：

  单机时，各层在同进程内零序列化直连。

  多机拆分时，同一套接口自动切换为 QUIC 远程调用。

- 编译裁剪与目录编排：

  `anydbd` 支持按 Cargo 特性裁剪体积，运行时由 `--conf-dir` 中的 `.nt` 文件决定本机角色。

  一份镜像既可启动全能单节点，也可拆分为纯存储、见证、压实或无状态网关。

## 单机开发教程

官方镜像发布在 [Docker Hub](https://hub.docker.com/r/anydb/anydb)（`anydb/anydb`），提供 Linux AMD64 与 ARM64 双架构，基于非特权 `distroless` 构建。

镜像内置服务端 `anydbd`、客户端 `anydb` 与默认单节点配置，启动即启用对象存储、PostgreSQL、S3 网关与管理监控接口。

### 一条命令启动

拉取镜像并启动带持久卷的单节点实例，将口令替换为你的密码：

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

默认暴露的本地端口如下：

- `127.0.0.1:5432`：PostgreSQL 协议入口，默认用户名与库名均为 `anydb`。
- `127.0.0.1:9000`：S3 对象存储入口，默认开启 SigV4 签名校验。
- `127.0.0.1:9187`：运维管理入口，提供 `/livez` 存活探测、`/healthz` 就绪探测与 `/metrics` 监控指标。

若希望将数据直接挂到宿主机目录，建议传入与当前用户一致的 `--user` 以避免非特权容器（默认 UID `65532`）写权限不足：

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### 检查节点健康状态

确认节点就绪并查看指标输出：

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

也可以直接运行镜像内置的诊断命令检测 PostgreSQL 协议栈：

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### 连接数据库并验证持久化

镜像自带客户端 `anydb`，即使宿主机没有安装 `psql` 也可以直接建表查询：

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

本机装有 `psql` 或任意语言 PostgreSQL 驱动时，直接按标准方式连接：

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

重启容器，确认数据已持久化到下层对象段存储中：

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### 体验多组织管理与 S3 网关

用内置客户端创建组织并查看组织列表：

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

检测同节点 S3 网关端口。匿名访问根路径会按 S3 规范返回 `403 AccessDenied`，说明鉴权链路已生效：

```sh
curl -i http://127.0.0.1:9000/
```

为组织签发访问密钥后，即可将任意兼容 S3 的 SDK 或命令行工具端点指向 `http://127.0.0.1:9000`，在同一实例内读写对象。

### 使用 Compose 编排本地开发环境

本地长期开发推荐使用 `compose.yaml` 管理口令、数据卷与健康检查：

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

启动并等待健康检查通过：

```sh
docker compose up -d --wait
docker compose ps
```

如需带有免密网页控制台（pgAdmin 4、DbGate 等）或原生 PostgreSQL 对照环境的一键编排，可直接使用独立的 [容器部署仓库](https://github.com/anydb-run/docker)（国内镜像：[AtomGit](https://atomgit.com/anydb/docker)）：

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## 集群部署教程

从单机迈向集群，不需要更换镜像或引入外部协调组件。

只需为每台主机准备一份 [NestedText](https://nestedtext.org/) 配置目录并挂载到 `/etc/anydb`，即可拉起三节点高可用集群，或进一步拆分为存算分离架构。

### 端口与网络规划

除对外端口（`5432`、`9000`、`9187`）外，节点间 QUIC 通信会占用自 `peer_listen` 起的连续三个 UDP 端口（默认 `9200` 至 `9202`）。

部署前请在集群内网防火墙放通这组 UDP 端口。

### 场景一：三节点对称高可用集群

假设三台内网主机分别为 `10.0.0.1`（节点 1）、`10.0.0.2`（节点 2）、`10.0.0.3`（节点 3），共同组成三副本见证共识与 `2+1` 纠删码对象池，容忍单节点宕机不丢数据、不断服务。

在节点 1 上创建配置目录 `./conf`，写入以下四个文件：

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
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

在节点 2 与节点 3 上使用相同目录，仅将 `node.nt` 中的 `node_id` 与 `peer_listen` 分别改为 `2` / `10.0.0.2:9200` 和 `3` / `10.0.0.3:9200`。

三台主机分别挂载本地配置与数据目录，以宿主机网络模式启动容器：

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

三台节点全部启动后，验证节点就绪状态与见证共识成员：

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

此时向任意节点的 `5432` 或 `9000` 端口写入数据，都会经由分片路由与对象层自动完成跨节点持久化；业务侧在前端挂接常规四层负载均衡器即可对外提供统一入口。

### 场景二：按角色拆分为存算分离集群

当业务吞吐继续增长时，可以把有状态存储与无状态计算入口拆开部署，各层独立扩缩。

- 独立无状态协议网关（例如节点 4 `10.0.0.4`）：

  在 `node.nt` 中关闭本地存储与共识，只保留指向后端集群的路由列表，并在配置目录中仅放置 `pg.nt` 或 `s3.nt`。

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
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

### 配置项速查

`node.nt` 常用字段说明：

- `node_id`：集群内唯一的节点编号。
- `worker_core_cnt`：工作核心数，系统会为每个工作核绑定独立事件循环，并额外保留基础设施核心处理后台回收与变更流。
- `pin_cpu_li`：可选的 CPU 核心绑定列表（如 `1,2,3,4`），用于生产环境核间隔离。
- `keyspace_prefix`：各引擎共享的键空间逻辑前缀。
- `data_dir`：本地对象段与目录元数据落盘路径。
- `admin_listen`：健康检查、监控指标与管理接口监听地址。
- `peer_listen`：节点间 QUIC 内部通道监听地址。
- `consensus`：集群标识 `cluster_id`、共识成员 `consensus_peer_li`、种子地址 `seed_li`、见证列表 `witness_li` 与初始分片数 `shard_count`。
- `tls`：客户端与节点间传输安全配置，包含 `mode`（`disabled`、`allow`、`require`）、`cert`、`key` 以及节点间双向认证的 `peer_ca_cert`、`peer_cert`、`peer_key`。
- 可选角色文件：同目录内可按需增减 `obj.nt`、`pg.nt`、`s3.nt`、`compact.nt`、`cron.nt`、`worker.nt`、`dns.nt` 与 `mail.nt`。

## 从源码构建

如需按角色裁剪二进制体积或参与内核开发，可在主仓库根目录初始化并编译：

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

按角色组合独立构建示例：

```sh
# 仅构建存储底座（对象、键值、共识与压实）
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# 仅构建 PostgreSQL 与 S3 网关
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

单仓工作区校验、按模块运行测试与离线构建说明，见 [单仓构建与测试](https://atomgit.com/anydb/anydb/blob/main/BUILD.md)。

## 相关仓库与延伸阅读

- [Docker Hub 官方镜像](https://hub.docker.com/r/anydb/anydb)：Linux AMD64 与 ARM64 双架构预构建镜像。
- [容器编排与一键开发环境](https://github.com/anydb-run/docker)：单机与双库开发编排、原生 PostgreSQL 对照环境与网页控制台。
- [兼容性测试套件](https://atomgit.com/anydb/compat)：面向真实驱动与开源应用的端到端兼容验证。
- [性能评测工作区](https://atomgit.com/anydb/bench)：YCSB、TPC-H 与对象存储混合负载基准测试。
