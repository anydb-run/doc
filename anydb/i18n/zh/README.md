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

AnyDB 为此而生，基于 Rust 从零开始构建。

AnyDB = 对象存储 + 数据库 + 无服务器函数运行时 + 定时任务 + 邮件服务器 + 证书自动化申请 + 域名解析 + …

## 架构优势

### 一套底座覆盖全栈，降低运维成本

- 告别多套外部服务拼装：

  一份镜像统一承载完整网站后端所需能力，按需启用即可：

  - 分布式关系数据库（兼容 PostgreSQL，内置向量与全文检索）
  - 兼容 S3 的对象存储
  - 无服务器函数运行时
  - 分布式定时任务
  - 邮件服务器
  - 证书自动化申请
  - 权威域名解析

  不再需要在十几个外部云服务间反复配置密钥，围绕单个组织即可统一授权、限额与一键回收。

- 原生保护与按量计量：

  四级超时控制、资源配额与实时用量计量覆盖全协议，既能拦住失控任务，也方便直接按实际消耗计费。

### 高密度微库与极低闲置开销

- 单核极低底噪：

  底层基于自研每核单线程运行时 [hio](https://atomgit.com/anydb/hio)，单核常驻内存低于 64 KB，核内无锁调度。

  在 11 台跨平台真机、103 项基准场景对比中，相对主流 Rust 异步运行时平均提速 ×1.4。

- 海量空闲连接几乎不占内存：

  Linux 上实测 20,000 条空闲 TCP 连接仅占 311.2 KiB 堆内存，折合每条连接 15 字节。

  连接一旦闲下来，系统就会释放它的读写缓存与执行上下文，只留一个极小的标记监听端口，不再空耗内存。

  长时间没动静的连接，会话状态会被进一步集中打包；空出来的物理内存会定期整理并退还给操作系统。

  一旦客户端发来新请求，系统瞬间唤醒并还原现场，业务无感知。

- 空闲微库零常驻进程：

  组织与数据库在统一键空间内轻量隔离，不为空闲库分配独立进程或固定内存池，单机即可承载海量休眠库。

### 存储成本大幅下降

纠删码先比传统三副本省下 50% 至 58% 以上硬盘空间。

再叠加 `mzstd` 与 LZ4 分层透明压缩，结构化与文本类数据的实际硬盘占用可降至传统未压缩三副本的四分之一到八分之一。

### 突破单库上限，平滑水平扩容

- 起步极轻，爆量不迁库：

  不同于单库受限于 10 GB 与单点写入的方案，AnyDB 底层天然基于分布式分片存储。

  随手创建的微库在流量暴涨时自动跨分片、跨节点扩展，无需停机拆分或跨引擎迁移。

- 无状态的计算层：

  所有持久数据都沉淀在对象存储层，计算节点本地只留可随时丢弃的加速缓存。

  计算节点可按流量随时增减；即使意外宕机也无需抢救本地盘，租约到期后由其他节点自动接管，已提交事务零丢失。

- 支持热扩容：

  存储节点与存储池支持不停服在线扩容，小集群可平滑挂载更省空间的宽比例纠删码新池，按权重引流新数据并后台限速排空老池。

- 后台合并与在线查询解耦：

  重磁盘的数据合并与垃圾回收可剥离到独立低成本机器异步运行，不抢占在线查询的算力与磁盘带宽，保障高并发下的延迟稳定。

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
