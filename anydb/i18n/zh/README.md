<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="点击试用 AnyDB 多协议分布式数据库" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB 是一个完全用 Rust 编写的多协议数据库，它基于统一的键值存储接口、单核无共享锁运行时以及本地高密度存储引擎构建而成。

它在统一的存储引擎、多租户和用量计量基础上集成了多种协议，无需为不同引擎维护独立的实例。它支持平滑扩展，并能暂停数百万个空闲连接。

除了作为独立的主数据库运行外，AnyDB 还可以直接挂载为现有 PostgreSQL (PG) 或 Valkey (Redis) 主库的副本，用于异地备份、只读分析负载分担以及增量迁移。MariaDB 和 Oracle 的等效功能仍在规划中。

## 协议支持

PostgreSQL 和 Valkey 默认在服务器端启用，可通过 Cargo 特性标志按需裁剪。MariaDB 和 Oracle 不属于默认特性集，必须显式启用。每种协议都监听自己的端口，并通过键空间前缀隔离其专属数据范围，从而允许单个实例托管多个工作空间而互不干扰。

- PostgreSQL (`pg`，默认启用，默认端口 `5432`)：PostgreSQL 19 协议，以及基于 `pgoutput` 的双向逻辑复制。
- Valkey (`valkey`，默认启用，默认端口 `6379`)：Valkey 9.2 协议（默认 RESP2，通过 `HELLO 3` 升级到 RESP3）、Lua 5.1/函数（默认 RESP2，通过 `setresp(3)` 启用 RESP3）以及 `PSYNC2`/AOF 复制。
- MariaDB (`mariadb`，默认禁用，规划中，默认端口 `3306`)：MariaDB 13.2 协议以及双向 Binlog 复制。
- Oracle (`oracle`，默认禁用，规划中，默认端口 `1521`)：基于 [IvorySQL](https://github.com/IvorySQL/IvorySQL) 的语义、TNS 协议以及逻辑变更流。

端到端回归测试，覆盖开源应用及管理工具核心工作流的兼容性；详情请参阅 [compat](https://atomgit.com/anydb/compat)。

## 复制与异地备份

通过接入各协议的原生复制流，AnyDB 无需修改现有主数据库或应用代码，即可将数据同步为副本：

- 跨数据中心灾备备份：订阅跨数据中心上游主数据库的变更，并将其持久化至统一键值存储。
- 只读与报表负载分流：承担只读业务查询、统计导出及备份拉取，以减轻源主库负载。
- 双向复制防环与分阶段割接：利用事务来源标识防止复制环路，支持迁移期间的双写比对与割接演练。

## 多租户与治理

- 组织与数据库隔离：支持 `u64` 组织标识符和 `u64` 数据库标识符。空闲组织仅消耗约 1 KB 元数据，且不分配专用线程或内存区域。
- 连接调度与状态脱水：通过 [hio](https://crates.io/crates/hio) 实现按核绑定与无锁网络事件循环。空闲连接状态可被脱水并挂起，从而将内存基线控制在合理范围内。
- 四级超时治理：取组织、数据库、用户和会话四级中最小的非零值作为超时上限，对慢查询和长事务施加统一约束。
- 用量计量与成本分摊：按组织、数据库和用户实时追踪读写、计算及存储用量，便于构建多组织计费体系。

## 超大规模容器与中文分词

- 亿级规模的容器存储：Valkey（Redis）中的 Hash、Set、ZSet、List、Stream 和 Bitmap 容器被分解为带版本号的子键并存储于键值存储中。大容器通过版本切换结合异步后台清理实现删除，阻塞队列的唤醒则由变更流与核间通知驱动。
- 中文分词与全文搜索：SQL 全文搜索与 Valkey Search 均使用 [mcut](https://crates.io/crates/mcut) 进行中文分词，并使用 [lexf](https://crates.io/crates/lexf) 进行词形还原，以构建倒排索引。

## 路线图：MariaDB 与 Oracle

本阶段面向用户的交付范围包括 PostgreSQL、Valkey 和共享基础设施。MariaDB 和 Oracle 的协议、方言、系统视图、复制功能以及兼容性套件仍保留在代码库和回归测试关卡中，但不包含在默认发行版中：

- `app/srv` 和 `app/embed` 的默认 Cargo 特性仅包含 `pg`、`valkey`、`builtin_all` 和 `pg_abi`；构建 MariaDB 或 Oracle 需要显式启用 `mariadb` 或 `oracle` 特性。
- 容器和本地开发配置默认将 `mariadb.enabled` 和 `oracle.enabled` 设为 `false`；专用的集成配置文件可重新启用它们。
- 相关任务卡片位于 `issue/next/` 目录下，按兼容性套件、管理、复制、生态系统应用和性能等类别分组。当前主线尚未为其分配并行的开发分支。
- `./test.sh` 和 `./sh/clippy.sh` 仍使用 `--all-features`，因此两个引擎的现有测试仍作为回归测试关卡，而非当前的验收标准。

若要重新启用它们，必须首先完成 PostgreSQL、Valkey 和共享基础设施的 P0/P1 积压项，提供至少一条可复现的真实应用验收路径，并确认它们不会再次争夺共享执行器或协议路径。

## 模块结构

- `core/`：协议无关的基础类型、算术编码、元组序列化、全文基础设施以及向量化表达式求值。
- `net/`：跨协议的共享网络基础组件和监听器组装。
- `kv/`：统一存储接口（`spi`）、紧凑格式、本地 LSM 引擎、MVCC 事务、分片路由、RPC 以及异步压缩。
- `engine/`：目录元数据、AutoID、索引、事务存储、在线 DDL、分区、全文搜索、组织目录、使用计量以及变更数据捕获。
- `sql/`：SQL 方言、中间表示、计划优化、执行器、虚拟机以及触发器。
- `db/pg/`：PostgreSQL 协议、解析、绑定、网络访问、引擎、系统视图以及逻辑复制。
- `db/valkey/`：Valkey 协议、存储、服务器、复制、队列、Lua、JSON 以及搜索。
- `db/mariadb/`、`db/oracle/`：路线图中的 MariaDB 和 Oracle 协议及实现。
- `plugin/`：内置扩展插件以及兼容 PG C ABI 的适配器。
- `app/`：嵌入式运行时、服务守护进程、管理界面以及命令行工具。
- `dev/`: 测试桩和开发辅助运行时。
- `tests/`: 核心兼容性评估和端到端验证测试用例。

## 使用容器的快速入门

克隆独立的 [AnyDB 容器部署仓库](https://github.com/anydb-run/docker)，即可通过一条命令启动本地单节点或内置控制台的开发环境：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 最小化单节点服务（数据持久化到 ./data/anydb）
./up.js

# 或启动一键式本地开发环境，其中包含免密码的 pgAdmin 4、phpMyAdmin 和 DbGate 控制台
./dev.js
```

对于中国大陆的网络，可以使用 AtomGit 地址 `https://atomgit.com/anydb/docker.git` 替代；有关配置选项和参数的更多信息，请参阅 [docker](https://atomgit.com/anydb/docker)。

## 构建与运行

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### 运行测试

在仓库根目录下运行 `./test.sh` 以启用所有功能、运行常规测试并汇总失败项。开发期间，可使用 `-p` 选择软件包，`--test` 选择测试组，从而避免编译无关测试。您还可以在末尾追加测试用例名称片段。

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey 的权限、命令、网络、管道和存储测试用例分别位于 `access`、`command`、`network`、`pipeline` 和 `storage` 目录下。请将新测试用例放入相应目录，并在 `main.rs` 中注册模块。需要独立全局分配器的测试必须单独编译。

管理界面有独立的工作区；运行 `./app/admin/test.sh` 可验证本地权限以及读写使用情况。添加 `--all` 参数后，还会验证实际的数据库创建、计算组和计量工作流程，但您必须先构建 `anydbd`。

### 配置

配置文件采用 [NestedText](https://nestedtext.org/) 格式，并由 [serde_nt](https://crates.io/crates/serde_nt) 解析：

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: 所有引擎共用的键空间前缀。
- `node_id`: 全局唯一的节点标识符。
- `auto_create_keyspace`: 指定在键空间不存在时是否自动创建。
- `worker_core_cnt`: 工作核心数。系统会自动为 CDC 和 GC 分配一个额外的基础设施核心。
- `admin_listen`: 管理界面和监控指标的监听地址。
- `default_org_timeout`：新创建组织的默认超时模板，单位为毫秒（`0` 表示无限制）。
- `tls_mode`：传输安全模式；支持 `disabled`、`allow` 和 `require`，后两者需同时配置 `tls_cert` 和 `tls_key`。
- `pg`、`mariadb`、`oracle`、`valkey`：各引擎的独立配置段；`enabled` 控制是否启用监听，`plain_listen` 配置明文监听地址。
- `valkey.inline_value_max_byte`：值内联的最大大小；超过此限制的值将走分块路径。

## 预编译版本与跨平台构建

每当推送 `pg-v*` 标签时，工作流会在 Linux 容器中并发为 Linux、macOS 和 Windows (MSVC) 上的六个目标构建发布包（`anydb.pg-<os>-<arch>.tar.zst` 和 `SHA256SUMS.txt`），并发布到 GitHub Releases。

本地试运行构建、验证与一键发布流程：

```bash
# 使用 Docker 在本地交叉编译并验证所有目标（默认使用 ci/env/local.env 镜像源）
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# 预览或执行一键发布（更新 VERSION、提交、打标签并通过 SSH 推送到 GitHub）
./dist.js --dry-run
./dist.js
```

关于分层环境变量（`ci/env/base.env`、`ci/env/ci.env`、`ci/env/local.env`）、定时镜像更新以及工作流脚本文档，请参阅[跨平台发布与持续集成](https://atomgit.com/anydb/anydb/blob/main/ci/README.md)。

性能压力测试与对比结果请参阅 [bench](https://atomgit.com/anydb/bench)。
