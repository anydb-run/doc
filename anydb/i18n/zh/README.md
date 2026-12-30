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

在 AI 时代，数据库的主要使用者正在从人类变成智能体。99% 的数据库将由 AI 在后台自动创建：一次对话、一个任务、一次应用生成，都需要立刻拥有独立的库与文件空间，用完即进入长眠或随时销毁。

这套「每个对话开一个数据库」的工作模式，直接击穿了沿用数十年的传统数据库架构：

- 扛不住海量微库与长闲置：传统数据库按实例分配独立进程、固定共享内存与连接池，哪怕没有请求也要吃掉数百兆资源。面对动辄数百万个由 AI 拉起的短命库和长周期休眠库，无论内存开销还是按实例计费都算不过账。
- 胶水架构拖垮智能体链路：一次完整的任务同时需要结构化事务、向量检索、中文全文搜索、文件与产物存储，甚至定时唤醒与脚本执行。把关系库、向量库、搜索引擎、对象存储和调度器硬拼在一起，既难保证一致性，也无法围绕单个任务做原子级权限隔离与一键回收。
- 缺少面向机器调用的隔离与护栏：AI 自动生成表结构与查询语句，流量高度突发且不可预测。缺少租户级硬隔离、多级超时限制、资源配额与细粒度实耗计量时，单个失控任务就能拖垮整片集群。
- 开发与生产割裂：本地跑一套单机轻库，线上换一套重型分布式集群再外挂协调与存储组件，迁移和运维成本居高不下。

AnyDB 正是为这种负载用纯 Rust 从零构建的分布式数据库与基础设施底座。

它把轻量多租户隔离、四级超时与配额护栏、实时用量计量下沉到统一内核，空闲组织几乎不占常驻线程与内存，空闲连接可脱水归还物理页。在同一套自研对称对象存储与分布式事务键值引擎之上，原生整合 PostgreSQL（内置向量与中文全文检索）、S3 对象存储以及按需启用的定时任务、无服务器脚本、DNS 与邮件能力。

单机部署时，它是一个无外部依赖的超融合可执行程序；扩展到多节点集群时，同一份镜像即可按角色拆分为存算分离架构，按需弹性扩缩。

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

- 每核无共享锁调度：每个工作核心独享事件循环、内存池与连接监听，热路径避免原子锁竞争与跨核切换。
- 原生异步驱动与弹性内存回收：在 Linux 上优先使用 `io_uring` 并自动回退至 `epoll`，同时适配 macOS 与 Windows 原生驱动；空闲连接可脱水挂起并归还物理内存，支撑高密度多租户长连接。
- 零拷贝传输与编码：节点间采用 QUIC 协议与双向 TLS 通信，配合紧凑二进制编解码与校验算法，降低序列化和网络开销。

### 对称对象存储层

`obj` 层直接管理本地目录或 Linux 裸块设备，是系统唯一的持久化底座。

- 段追加写入与设备防误认：数据以不可变数据段顺序落盘，写入校验与设备身份标记，防止盘符变化引起误写。
- 纠删码条带与自动自愈：多节点部署时按池配置切分数据块与校验块，配合日志复制保障持久性；单盘或单节点故障后，后台自动重建缺失分片。

### 见证共识与分片路由层

`cluster` 层负责集群成员管理、主控租约与分片定位，不依赖独立的重型元数据中心。

- 轻量见证共识：内置 `quepaxa` 见证共识维护集群拓扑、纪元递增与分片租约，防止故障切换期间发生脑裂。
- 一致性分片路由：使用 `memento_hash` 将分片稳定映射到目标节点，扩缩容时只迁移必要区间。

### 分布式键值、混合缓存与独立压实层

`kv`、`cache` 与 `compact` 在对象存储之上构建强一致的分布式事务键值引擎。

- 面向对象的 LSM 与 MVCC：基于混合逻辑时钟提供快照隔离与跨分片事务，有序数据文件直接写入下层对象层。
- 内存与本地盘混合缓存：通过 `HybridCache` 组合内存与本地 NVMe 区域缓存承接热点读写，降低对象层访问延迟。
- 算力解耦的异步压实：LSM 后台合并与孤立文件回收被剥离为无状态压实角色，既可随节点运行，也可交由独立进程 `anydb-compactd` 部署到低成本机器上执行，避免后台合并抖动影响在线查询延迟。

### 关系引擎与协议入口层

全部对外服务共享同一套键值与对象接口，以原生协议接入现有开发生态。

- PostgreSQL 兼容引擎（`rel`、`sql`、`db/pg`、`plugin`）：原生实现 PostgreSQL 线协议、查询优化器、向量化表达式执行、在线结构变更与逻辑复制。内置常用扩展（`pgvector`、`pg_trgm`、`pgcrypto`、`uuid-ossp`、`citext`、`hstore` 等）与中文分词全文检索，并保留 `pg_abi` 适配层用于加载外部兼容扩展。
- S3 对象存储网关（`proto/s3`）：原生提供 SigV4 签名鉴权、分片上传、版本控制、服务端加密、访问策略与生命周期清理；小对象自动内联打包，元数据落键值层，数据块直落对象层。
- 边缘与运维协议（`proto/dns`、`proto/mail`、`proto/cert`、`cron`、`worker`）：按需提供权威 DNS、邮件收发、证书管理、分布式定时任务以及基于 `workerd` 的无服务器脚本运行能力。
- 远期规划：后续将在同一套底座上继续扩展 Valkey、MariaDB 与 Oracle 协议支持。

### 多租户治理层

`tenant` 层横跨所有协议，为多组织共享同一集群提供原生隔离与成本核算。

- 轻量组织与数据库隔离：按组织与数据库标识切分键空间和权限边界，空闲组织几乎不占常驻线程与内存。
- 多级超时与配额约束：综合组织、数据库、角色与会话层级限制慢查询和并发连接，统一治理 PostgreSQL 与 S3 资源配额。
- 实时用量计量：按组织持续统计计算、读写与存储消耗，便于对接计费和成本分摊。

## 各层如何整合

分层不等于引入层层网络转发。AnyDB 通过三套机制把各层整合为既能单机极速运行、又能集群水平拆分的整体。

- 契约抽象与静态组装：各层边界统一定义在 `spi` 契约包中，启动前由编译期静态泛型链将已启用引擎装配在一起，热路径不引入虚表动态分派。
- 同进程直连与跨节点透明切换：单机超融合模式下，SQL 引擎、S3 网关、键值引擎与对象层在同一进程内直接调用本地接口，零网络序列化；拆分到多台机器时，同一套契约自动切换为基于 QUIC 的远程调用，上层逻辑无需改动。
- 编译期裁剪与目录式角色编排：服务端 `anydbd` 支持按 Cargo 特性裁剪二进制体积，运行时通过 `--conf-dir` 中的独立 `.nt` 文件声明本机角色。同一份镜像既可以拉起全能单节点，也可以按需拆成纯存储节点、见证节点、独立压实节点或无状态协议网关。

## 单机开发教程

官方容器镜像发布在 [Docker Hub](https://hub.docker.com/r/anydb/anydb)（`anydb/anydb`），原生支持 Linux AMD64 与 ARM64，基于非特权 `distroless` 基础镜像构建。镜像内置服务端 `anydbd`、命令行工具 `anydb` 以及开箱即用的单节点配置，默认同时启用对象存储、PostgreSQL 协议、S3 网关与管理监控接口。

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

从单机迈向生产集群不需要更换镜像或引入外部组件。只需为每台主机准备一份 [NestedText](https://nestedtext.org/) 配置目录（挂载到容器 `/etc/anydb`），即可组建三节点对称高可用集群，或进一步按角色拆分为存算分离架构。

### 端口与网络规划

除对外服务端口（`5432`、`9000`、`9187`）外，节点间内部通信使用 QUIC 协议，占用自 `peer_listen` 起的连续三个 UDP 端口（默认为 `9200/udp`、`9201/udp`、`9202/udp`）。请确保集群内网防火墙放通这组 UDP 端口。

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

- 独立无状态协议网关（例如节点 4 `10.0.0.4`）：在 `node.nt` 中显式关闭本地存储与共识，只保留指向后端集群的路由列表，并在配置目录中仅放置 `pg.nt` 或 `s3.nt`。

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

- 独立异步压实节点：单独在低成本机器上配置 `compact.nt` 并运行压实服务（`anydbd --roles compact` 或独立守护进程 `anydb-compactd`），把 LSM 合并与垃圾回收移出在线查询节点。
- 跨机房双向 TLS 加固：节点跨公网通信时，必须在 `node.nt` 的 `tls` 段配置完整的 `peer_ca_cert`、`peer_cert` 与 `peer_key`，启用节点间 QUIC 双向认证与加密。
- Linux 裸 NVMe 直写：生产存储节点可在 `obj.nt` 的 `nvme_li` 中声明裸块设备路径。首次初始化空白裸盘须通过 `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` 显式核准设备身份，避免误写系统盘。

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
