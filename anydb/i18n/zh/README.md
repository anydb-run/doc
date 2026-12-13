# AnyDB

AnyDB 是纯 Rust 编写的分布式多协议数据库，基于 [TiKV](https://github.com/tikv/tikv) 键值存储与每核无锁调度构建，原生兼容 PostgreSQL(PG)、MariaDB(MySQL)、Oracle(IvorySQL) 与 Valkey(Redis) 四种协议。

它将多种协议收敛到同一套分布式存储、多租户与计量底座之上，避免为不同引擎分别维护集群；同时支持千万级规模以下的平滑横向扩展与百万级空闲连接托管。

除作为独立主库运行外，AnyDB 也可以直接挂载为现有 PostgreSQL(PG)、MariaDB(MySQL)、Oracle、Valkey(Redis) 主库的从库，用于异地备份、只读分析分流与渐进式迁移。

## 协议支持

服务端默认启用全部协议，可通过 Cargo 特性开关按需裁剪；各协议监听独立端口，并按可配置前缀隔离各自 Keyspace，因此单套 TiKV 集群可以承载多个互不干扰的 AnyDB 实例。

| 协议 | 默认端口 | 特性开关 | 兼容与复制范围 |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 协议与 `pgoutput` 双向逻辑复制 |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 协议与 Binlog 双向复制 |
| Oracle(IvorySQL) | `1521` | `oracle` | 参考 [IvorySQL](https://github.com/IvorySQL/IvorySQL) 语义、TNS 协议与逻辑变更流 |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 协议（默认 RESP2，支持 `HELLO 3` 升级 RESP3）、Lua 5.1/Function（默认 RESP2，支持 `setresp(3)` 启用 RESP3）与 `PSYNC2`/AOF 复制 |

主流程兼容性与开源应用、管理端工具的端到端回归测试位于 [compat](https://atomgit.com/anydb/compat)。

## 从库与异地备份

借助各协议原生复制流接入，AnyDB 可以在不改动既有业务主库与应用代码的前提下作为从库同步数据：

- 异地容灾备份：跨机房订阅上游主库变更，集中持久化到同一套 TiKV 集群。
- 只读与报表分流：承接业务只读查询、统计导出与备份拉取，减轻源主库压力。
- 双向防回环与灰度切换：通过事务来源标识避免回环复制，支持迁移期间双写比对与切换演练。

## 多租户与治理

- 租户与数据库隔离：支持 `u64` 级租户与 `u64` 级数据库标识；空闲租户仅占用约 1 KB 元数据，不分配独立线程或空 Region。
- 连接调度与脱水：基于 [hio](https://crates.io/crates/hio) 实现每核绑定与无锁网络事件循环，空闲连接状态可脱水停放以控制内存地板。
- 四级超时治理：按租户、数据库、用户、会话四层取最小非零值作为超时上限，统一约束慢查询与长事务。
- 用量分账：按租户、按数据库、按用户实时统计读写、计算与存储用量，便于搭建多租户计费体系。

## 海量容器与中文分词

- 亿级容器存储：Valkey(Redis) 下的 Hash、Set、ZSet、List、Stream、Bitmap 按版本化子键拆分存放在 TiKV 中，大容器删除通过版本切换配合后台异步清理完成，阻塞队列借助变更流与核间通知唤醒。
- 中文分词与全文检索：SQL 全文检索与 Valkey 搜索共用 [mcut](https://crates.io/crates/mcut) 中文分词及 [lexf](https://crates.io/crates/lexf) 词形归并构建倒排索引。

## 模块结构

| 目录 | 职责 |
| --- | --- |
| `core/` | 协议无关的类型、算术编码、元组序列化与向量化表达式求值 |
| `codec/` | 二进制编码与代码生成工具 |
| `kv/` | TiKV gRPC 传输层、流控、Keyspace 句柄与事务协调 |
| `engine/` | 目录元数据、AutoID、索引、事务存储、在线 DDL、分区与全文检索 |
| `pg/` | PostgreSQL 线协议、网络接入、SPI、逻辑复制与服务端 |
| `sql/` | SQL 解析、优化器、执行计划生成、系统视图、过程语言与触发器 |
| `plugin/` | 内置扩展插件与 PG C ABI 兼容适配 |
| `app/` | 嵌入式运行时、服务守护进程与命令行工具 |
| `tests/` | 核心兼容性评测与端到端校验用例 |

## 容器快速启动

克隆独立的 [AnyDB 容器部署仓库](https://github.com/anydb-run/docker) 即可一键体验演示集群或含内置控制台的本机开发环境：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 最小演示集群（数据持久化挂载在 ./data/pd 与 ./data/tikv）
mkdir -p data/pd data/tikv && docker compose up -d

# 或启动含免密 pgAdmin 控制台的本机一键开发环境
cd dev && ./up.js
```

国内网络可改用 AtomGit 地址 `https://atomgit.com/anydb/docker.git`；更多配置与参数说明见 [docker](https://atomgit.com/anydb/docker)。

## 构建与运行

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

配置文件采用 [NestedText](https://nestedtext.org/) 格式（由 [serde_nt](https://crates.io/crates/serde_nt) 解析）：

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`：API v2 Keyspace 名称。
- `auto_create_keyspace`：Keyspace 缺失时是否通过 PD 自动创建。
- `worker_core_cnt`：工作核数量，另外自动分配 1 个基础设施核负责 CDC 与 GC。
- `plain_listen`：明文服务监听地址。
- `admin_listen`：管理端与监控指标监听地址。
- `default_tenant_timeout`：新建租户默认超时模板（毫秒，`0` 表示不限制）。
- `tls_mode`：传输安全模式，支持 `disabled`、`allow`、`require`。
- `tikv.pd_endpoint_li`：逗号分隔的 PD 节点地址列表。

性能压测与对比结果见 [bench](https://atomgit.com/anydb/bench)。
