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

  随着开发成本不断降低，「一句话做一个网站」成为常态。

  给智能体搭建环境、配置密钥，正在成为新的运维成本。

  数据库、对象存储、域名、证书、邮件与定时任务，等等等等。

  多套服务各自为政，维护成本高。

- 可扩容性受限：

  以 [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) 为代表的方案基于 SQLite 与对象存储构建，虽然起步轻，但单库容量上限只有 10 GB，写入也受限于单点串行。

  一旦某个随手创建的应用流量暴涨、数据激增，很快就会撞上容量与吞吐的架构天花板。

新的时代，需要新的架构。

AnyDB 为此而生，基于 Rust 从零开始构建。

## 技术架构

AnyDB = 对象存储 + 数据库 + 无服务器函数运行时 + 定时任务 + 邮件服务器 + 证书自动化申请 + 域名解析 + …

### 对象存储层

对象存储层是整个系统唯一的持久化底座，不依赖外部对象存储或独立元数据中心，为上层所有数据库与服务提供统一、强一致、可水平扩容的存储能力。

#### 分级落盘与多通道写入

- 按对象体积分级存储：

  不超过 16 KiB 的微小对象直接内联，减少小文件元数据开销。

  中小对象在单核内经 2 毫秒微批窗口合并为不可变包卷（S3 网关 3.5 MiB 封卷、硬上限 4 MiB；对象池默认 64 MiB、最高 256 MiB）。

  大对象直接切分为纠删条带（默认 64 KiB 条带单元，热块 512 KiB、冷块 1.5 MiB）。

- 高频日志独立多数派通道：

  预写日志与清单等高频小元数据走独立多副本多数派通道，与大对象纠删池分流，兼顾低延迟提交与强一致校验。

#### 纠删码与后台自愈

- 宽条带纠删码池：

  按池灵活配置数据块 `K` 与校验块 `M`（默认宽度上限 32，开启宽条带最高支持 255），编码路径启用 SIMD 加速。

  `2+1` 或 `4+2` 仅 1.5 倍空间开销，`8+2` 仅 1.25 倍，较传统三副本（3 倍）省下 50% 至 58% 裸盘空间。

- 慢盘熔断与对冲读：

  读路径实时跟踪每块盘的健康状态，异常或慢盘自动进入熔断跳过列表。

  并发读取支持对冲请求，凑齐 `K` 份分片即刻重组返回，避免单块慢盘拉高尾延迟。

- 静默损坏自愈与前台退让：

  后台自愈任务周期性巡检并重建静默损坏或缺失分片，实时感知在线负载与排队深度（0 至 10,000 基点），前台繁忙时自动限速退让。

#### 在线热扩容与优雅下线

- 两步原子池级扩容：

  既有存储池的 `K+M` 几何结构持久化锁定，扩容不推翻旧条带，而是直接在线挂载新存储池。

  预检确认新池全部节点在线、盘数匹配且无端点冲突后签发扩容票据，随后基于拓扑代次执行原子比较交换即可上线。

- 新写按权重自动引流：

  新池激活后，写入调度按池权重自动将新数据引流至新池，业务全程不中断、无停顿。

- 限速再平衡与优雅排空：

  需要均衡旧池容量或下线旧池时，可将旧池切入排空状态（或将权重置为 0），后台再平衡按字节与时间预算限速迁移冷对象。

  迁移支持检查点断点续传与逐对象摘要校验，原子切换索引定位后再按版本号条件删除源对象；遇到并发写入冲突自动跳过，不丢数据。

#### 共识协议与一致性路由

- QuePaxa 单轮见证共识：

  集群成员、纪元递增与分片租约由自研纯状态机引擎 [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) 驱动。

  无冲突时首选主节点一轮网络往返即可提交槽位；出现竞争或分区恢复时自动退回多轮随机优先级收敛。

  共识驱动严格执行先落盘再应答，支持心跳追赶、带校验的紧凑快照流安装与快照预算准入控制。

- MementoHash 一致性路由：

  节点与分片映射采用 [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash)（在 JumpHash 上扩展轻量替换记录表），无需维护庞大的虚拟节点环。

  节点增删或恢复时只迁移受影响槽位，并按后进先出顺序归位，避免扩缩容引发全网数据重排。

#### 本地目录与 Linux 裸盘直写

- 双存储介质模式：

  开发与轻量部署直接管理本地目录，开箱即用；Linux 生产集群可直接接管裸块设备，绕过文件系统减少额外读写开销。

- 顺序段追加与裸盘防误认：

  底层按 4 KiB 扇区对齐、以不可变数据段顺序落盘，配合 4 槽位 64 KiB 超级块校验与集群/设备身份绑定。

  首次接入空白 Linux 裸盘时，必须显式核准集群标识、主次设备号与容量后才允许初始化，防止盘符漂移导致误写。

### 分布式键值、混合缓存与独立压实层

在对象存储之上，构建强一致的分布式事务键值引擎、本地缓存与异步压实体系。

- 面向对象 LSM 与 MVCC：

  基于混合逻辑时钟提供快照隔离与跨分片事务，有序数据直接沉淀到对象层。

- 内存与 NVMe 混合缓存：

  组合内存缓存与本地 NVMe 区域缓存，承接热点读写，屏蔽对象层访问延迟。

- 独立异步压实：

  LSM 合并与垃圾回收拆分为无状态压实角色，可交由 `anydb-compactd` 在独立低成本机器运行，不干扰在线查询。

### 关系引擎与协议入口层

全部对外服务共享同一套键值与对象接口，以原生协议接入现有生态。

- PostgreSQL 兼容引擎：

  原生实现线协议、查询优化器、向量化执行、在线结构变更与逻辑复制。

  内置 `pgvector`、`pg_trgm`、`pgcrypto`、`uuid-ossp`、`citext`、`hstore` 与中文全文检索，并支持加载外部原生 C 扩展。

- S3 对象存储网关：

  原生提供 SigV4 鉴权、分片上传、版本控制、服务端加密与生命周期清理。

  小对象自动打包，元数据落键值层，数据块直落对象层。

- 边缘与运维协议：

  按需启用权威域名解析、邮件收发、证书自动化申请、分布式定时任务与基于 `workerd` 的无服务器函数运行时。

- 远期规划：

  后续将在同一套底座上扩展 Valkey、MariaDB 与 Oracle 协议支持。

### 多租户治理层

统一的多租户平面贯穿所有协议，为多组织共享集群提供隔离与计量。

- 轻量隔离：

  按组织与数据库切分键空间和权限边界，空闲组织几乎不占常驻线程与内存。

- 超时与配额：

  按组织、数据库、角色与会话多级限制慢查询与并发，统一约束 PostgreSQL 与 S3 配额。

- 实时计量：

  按组织持续统计计算、读写与存储消耗，便于对接计费。

### 各层如何整合

分层不意味着层层网络转发。AnyDB 通过三套机制把多层能力整合成一个整体。

- 契约抽象与静态组装：

  各层边界通过纯接口契约隔离，编译期由静态泛型链装配已启用引擎，热路径无动态分派。

- 同进程与跨节点透明切换：

  单机时，各层在同进程内零序列化直连。

  多机拆分时，同一套接口自动切换为 QUIC 远程调用。

- 编译裁剪与目录编排：

  `anydbd` 支持按 Cargo 特性裁剪体积，运行时由 `--conf-dir` 中的 `.nt` 文件决定本机角色。

  一份镜像既可启动全能单节点，也可拆分为纯存储、见证、压实或无状态网关。

## 架构优势

### 高密度微库与极低闲置开销

- 单核常驻低于 64 KB：

  自研 [hio](https://atomgit.com/anydb/hio) 运行时的任务头仅 56 字节，就绪环 2 KB，分层时间轮 4 KB，热路径零原子指令。

  在 11 台跨平台真机（Linux x86_64/aarch64、macOS、Windows）、103 项基准场景对比中，相对主流 Rust 异步运行时实现 ×1.4 几何平均加速（同步原语 ×6.6、域名解析 ×4.4、定时器 ×3.8、任务派生 ×2.6）。

- 空闲连接每条仅占几十字节：

  Linux 上实测 20,000 条空闲 TCP 连接总堆内存仅 311.2 KiB，折合每条连接 15 字节（见 [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)）。

  协议层接入三级空闲脱水池，单条休眠连接的固定槽位元数据在编译期断言不超过 112 字节；长期空闲的会话状态自动沉入页对齐共享区，并向操作系统归还物理页。

- 空闲微库零常驻进程：

  组织与数据库均以 64 位整数标识，并支持最深 16 层级联租户树，在统一键空间内隔离。

  空闲库不分配专属线程或独立内存池，单机即可承载高密度长连接与海量休眠库。

### 存储成本与写放大双降

- 空间开销砍半：

  纠删码对象池相对传统三副本直接省下 50% 至 58% 裸盘空间，同时免去外购云对象存储的请求费与出网流量费。

- 小对象不拖垮吞吐：

  微小对象内联加 2 毫秒微批封卷，把海量随机小写收敛为连续大块顺序写，保护 NVMe 寿命与尾延迟。

### 水平分片扩容与算力解耦

- 起步极轻，突破单库容量与写入天花板：

  底层基于分布式 LSM、MVCC 事务与 `memento_hash` 一致性分片，不受单机文件容量上限与单点串行写入束缚。

  随手创建的微库在业务爆量时，数据与写入并发自动跨分片、跨节点水平扩展，无需停机拆分或跨引擎迁移。

- 后台压实独立剥离：

  LSM 合并与孤立文件清理可拆出到低成本独立节点运行 `anydb-compactd`（默认 2 秒租约心跳、10 秒租约超时、60 秒安全回收宽限、每循环最多 4 路并发任务）。

  重磁盘合并移出在线查询节点，保障高并发下的尾延迟稳定。

- 热路径零虚表，单机到集群无缝演进：

  各层通过抽象接口契约在编译期静态泛型拼接，热路径零动态分派。

  单机时同进程零序列化直连；扩展到多节点时，同一套接口透明切换为 QUIC 双向 TLS 远程调用。

### 统一底座压低运维成本

- 一份二进制覆盖完整网站后端：

  同一镜像与同一套租户权限平面，统一承载 PostgreSQL（内置向量与中文全文检索）、S3 对象存储，以及按需启用的域名解析、证书自动化申请、邮件、定时任务与无服务器函数运行时。

  无需在多套外部云服务之间反复申请和同步密钥，围绕单个组织即可统一隔离、配额治理与一键回收。

- 内置机器调用护栏与实耗计量：

  定时任务默认限制单节点 16 路并发，无服务器脚本默认单隔离体 64 MiB 内存上限与 30 秒执行超时。

  组织、数据库、角色、会话四级超时与实时用量计量贯穿全部协议，防止单个失控任务拖垮集群，并直接支持按实耗核算成本。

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
