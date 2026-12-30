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

  面对随时创建、长期休眠的无限微库，硬件捉襟见肘，望洋兴叹。

- 运维复杂度高：

  随着开发成本不断降低，「一句话做一个网站」成为常态。

  给智能体搭建环境、配置密钥，正在成为新的运维成本。

  数据库、对象存储、域名、证书、邮件与定时任务，等等等等。

  多套服务各自为政，维护成本高。

- 可扩容性受限：

  以 [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) 为代表的方案基于 SQLite 与对象存储构建，虽然起步轻，但单库容量上限只有 10 GB，写入也受限于单点串行。

  一旦某个随手创建的应用流量暴涨、数据激增，很快就会撞上容量与吞吐的架构天花板。

新的时代，需要新的架构。

AnyDB 为此而生，基于 Rust 从零开始构建，专为人工智能时代打造支持无限数据库的全栈底座。

AnyDB = 对象存储 + 数据库 + 无服务器函数运行时 + 定时任务 + 邮件服务器 + 证书自动化申请 + 域名解析 + …

## 架构优势

### 支持无限数据库与无限表

传统数据库每建一个库或一张表，都要在文件系统上新建目录与多个物理文件、复制系统目录，占用数 MB 磁盘与可观的内存和文件句柄，建到上万个就会拖垮节点。

在 AnyDB 中，每个组织、数据库和表只是统一键空间里的轻量编号前缀，不创建物理文件，也不分配独立进程或固定内存池。

新建一个空组织或空数据库，磁盘上只增加约 1 KB 元数据；新建一张空表，只增加几百字节元数据。

数据与元数据按需加载、空闲自动淘汰：即便集群中躺着数百万个智能体创建后长期休眠的数据库与表，无请求时内存开销几乎为零，有请求时即刻响应。

### 一套底座覆盖全栈，降低运维成本

一份镜像统一承载完整网站后端所需能力，按需启用即可：

- 分布式关系数据库（兼容 PostgreSQL，内置向量与全文检索）
- 兼容 S3 的对象存储
- 无服务器函数运行时
- 分布式定时任务
- 邮件服务器
- 证书自动化申请
- 权威域名解析

不再需要在十几个外部云服务间反复配置密钥，围绕单个组织即可统一授权、限额与一键回收。

### 存储成本大幅下降

- 对象存储：纠删码加分层透明压缩

  相比传统三副本需要占用 3 倍硬盘空间，纠删码只需 1.5 倍（小集群 `2+1`、`4+2`）甚至 1.25 倍（大集群 `8+2`、`16+4`），单靠冗余方式就省下 50% 至 58% 以上空间。

  再叠加纯 Rust 实现的 `mzstd` 与 LZ4 分层透明压缩，对日志、JSON 与文本类对象通常还能再省 50% 至 75%（已压缩的音视频与图片会自动跳过，不浪费算力）。

- 关系数据库：相比传统 PostgreSQL 三副本大幅降本

  传统高可用 PostgreSQL 一般采用一主两从三副本部署，表数据、索引与日志都要存满三份。

  同时，PostgreSQL 默认只对超过 2 KB 的大字段触发单值压缩（TOAST，使用 `pglz` 或 `lz4`），常规业务表里大量小行、短文本与索引页基本不压缩。

  AnyDB 把表和索引按数据块整体做分层压缩（热层用 LZ4，温冷层用压缩比更高的 `mzstd` 并支持共享字典），再按纠删码（1.5 倍或 1.25 倍）落盘，后台也只需合并一次。

  综合压缩率与纠删码优势：即便业务以大文本为主（PostgreSQL 已触发 TOAST 压缩），总硬盘占用通常也只有传统三副本的三分之一到五分之一；若以常规小行与多索引为主，硬盘占用甚至可降至五分之一到十分之一。

### 突破单库上限，平滑水平扩容

- 起步极轻，爆量不迁库：

  AnyDB 底层天然基于分布式分片存储。

  随手创建的微库在流量暴涨时自动跨分片、跨节点扩展，无需停机拆分或跨引擎迁移。

- 无状态的计算层：

  所有持久数据都沉淀在对象存储层，计算节点本地只留可随时丢弃的加速缓存。

  计算节点可按流量随时增减；即使意外宕机也无需抢救本地盘，租约到期（默认 15 秒，可按需配置）后由其他节点自动接管，已提交事务零丢失。

- 支持热扩容：

  存储节点与存储池全程支持不停服在线扩展，无需停机倒库或重建旧数据。

  例如起步阶段用 3 台机器建了 `2+1` 存储池，随着数据增长添置新机器后，可直接按更省空间的 `8+2` 比例挂载新池，调高新池权重即可让新增数据自动流向新池。

  需要下线旧机器时，将老池权重降为 0，后台会自动限速把老数据搬迁到新池并为线上读写让路，搬空后即可安全退役老池。

- 后台合并与在线查询解耦：

  重磁盘的数据合并与垃圾回收可剥离到独立低成本机器异步运行，不抢占在线查询的算力与磁盘带宽，保障高并发下的延迟稳定。

### 自研底层运行时与连接休眠

- 自研异步运行时与网络库：

  底层基于自研的 [hio](https://atomgit.com/anydb/hio)，完整涵盖异步调度、文件 I/O 以及 TCP、UDP、TLS、HTTP 与 QUIC 网络栈，在 Linux 上默认启用 `io_uring` 并自动兼容 `epoll`。

  采用每核单线程架构，工作线程与 CPU 核心一对一绑定，每核独占独立的事件循环与内存池，消除热点路径上的跨核锁竞争与上下文切换。

  在 11 台跨平台真机、103 项基准场景对比中，相对主流 Rust 异步运行时平均提速 ×1.4。

- 海量空闲连接几乎不占内存：

  Linux 上实测 20,000 条空闲 TCP 连接仅占 311.2 KiB 堆内存，折合每条连接 15 字节。

  连接一旦闲下来，系统就会释放它的读写缓存与执行上下文，只留一个极小的标记监听端口，不再空耗内存。

  长时间没动静的连接，会话状态会被进一步集中打包；空出来的物理内存会定期整理并退还给操作系统。

  一旦客户端发来新请求，系统瞬间唤醒并还原现场，业务无感知。

## 快速体验

用 Docker 一条命令拉起带持久卷的单节点实例（将口令替换为你的密码）：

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

更多本地开发、健康检查与 Compose 编排见 [开发环境部署](./deploy/dev.md)；生产裸机二进制安装与高可用集群见 [线上集群部署](./deploy/cluster.md)。

## 文档导航

- [技术架构](./arch.md)：对象存储、关系数据库、分布式事务、无服务器函数与多租户治理设计。
- [开发环境部署](./deploy/dev.md)：Docker 单节点快速启动、验证持久化、多组织管理与 Compose 编排。
- [线上集群部署](./deploy/cluster.md)：Linux 二进制安装包与 systemd 部署、三节点高可用与存算分离集群。
- [配置文件参考](./config.md)：`node.nt` 及各可选角色 `.nt` 文件与环境变量完整说明。

## 从源码构建

如需按角色裁剪二进制体积或参与内核开发，可直接克隆开源仓库 `anydb` 构建（提前安装 Rust 工具链与 [Bun](https://bun.sh)）：

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# 拉取锁定版本的独立 workerd（解析应用工作区依赖所需）
./sync.js

# 构建服务端（anydbd）与命令行工具（anydb）
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

默认构建已包含 PostgreSQL、S3、对象存储、分布式键值、共识、定时任务、域名解析与邮件能力，无需安装 Bazel。如需将无服务器函数运行时（`workerd`）一并编入，安装 Bazel 后开启 `worker_workerd` 特性即可。

按角色组合独立构建示例：

```sh
# 仅构建存储底座（对象、键值、共识与压实）
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# 仅构建 PostgreSQL 与 S3 网关
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

如需参与开发并运行测试套件，执行 `./init.sh` 安装共享开发脚本后再运行 `./test.sh`；构建前也可用 `./sync.js --dry-run` 预检工作区目录。更多工作区校验、按模块测试与离线构建说明，见 [单仓构建与测试](https://atomgit.com/anydb/anydb/blob/main/BUILD.md)。

## 相关仓库与延伸阅读

- [Docker Hub 官方镜像](https://hub.docker.com/r/anydb/anydb)：Linux AMD64 与 ARM64 双架构预构建镜像。
- [容器编排与一键开发环境](https://github.com/anydb-run/docker)：单机与双库开发编排、原生 PostgreSQL 对照环境与网页控制台。
- [兼容性测试套件](https://atomgit.com/anydb/compat)：面向真实驱动与开源应用的端到端兼容验证。
- [性能评测工作区](https://atomgit.com/anydb/bench)：YCSB、TPC-H 与对象存储混合负载基准测试。
