# AnyDB

AnyDB 是纯 Rust 编写的分布式多协议数据库，基于 [TiKV](https://github.com/tikv/tikv) 键值存储与每核无锁调度构建。当前主线交付 PostgreSQL(PG) 与 Valkey(Redis)，并持续夯实组织、目录、事务、索引与回收等底座基础设施；MariaDB(MySQL) 与 Oracle(IvorySQL) 已保留实现与测试，但作为后续路线图，默认不启用。

它将多种协议收敛到同一套分布式存储、多组织与计量底座之上，避免为不同引擎分别维护集群；同时支持千万级规模以下的平滑横向扩展与百万级空闲连接托管。

除作为独立主库运行外，AnyDB 也可以直接挂载为现有 PostgreSQL(PG)、Valkey(Redis) 主库的从库，用于异地备份、只读分析分流与渐进式迁移。MariaDB 与 Oracle 的同类能力仍在后续路线图中。

## 协议支持

服务端默认启用 PostgreSQL 与 Valkey，可通过 Cargo 特性开关按需裁剪；MariaDB 与 Oracle 不在默认特性中，需要显式开启。各协议监听独立端口，并按可配置前缀隔离各自 Keyspace，因此单套 TiKV 集群可以承载多个互不干扰的 AnyDB 实例。

| 协议 | 默认端口 | 特性开关 | 默认状态 | 兼容与复制范围 |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | 启用 | PostgreSQL 19 协议与 `pgoutput` 双向逻辑复制 |
| Valkey(Redis) | `6379` | `valkey` | 启用 | Valkey 9.2 协议（默认 RESP2，支持 `HELLO 3` 升级 RESP3）、Lua 5.1/Function（默认 RESP2，支持 `setresp(3)` 启用 RESP3）与 `PSYNC2`/AOF 复制 |
| MariaDB(MySQL) | `3306` | `mariadb` | 关闭，后续路线图 | MariaDB 11.8 协议与 Binlog 双向复制 |
| Oracle(IvorySQL) | `1521` | `oracle` | 关闭，后续路线图 | 参考 [IvorySQL](https://github.com/IvorySQL/IvorySQL) 语义、TNS 协议与逻辑变更流 |

主流程兼容性与开源应用、管理端工具的端到端回归测试位于 [compat](https://atomgit.com/anydb/compat)。

## 从库与异地备份

借助各协议原生复制流接入，AnyDB 可以在不改动既有业务主库与应用代码的前提下作为从库同步数据：

- 异地容灾备份：跨机房订阅上游主库变更，集中持久化到同一套 TiKV 集群。
- 只读与报表分流：承接业务只读查询、统计导出与备份拉取，减轻源主库压力。
- 双向防回环与灰度切换：通过事务来源标识避免回环复制，支持迁移期间双写比对与切换演练。

## 组织与项目

平台和软件厂商可以分别用 [base0](https://atomgit.com/net3/base0) 管理自己的直接客户，按各自的价格出账。用户可加入多个组织，在各组织承担不同角色。组织负责付款，项目用于授权和分账。每个组织有一个名称为空的默认项目，也可创建具名项目。每个项目只属于一个组织，每个数据库只属于一个项目。

组织编号只在本站有效。可信后台核验建库回执后，调用 [base0 接入库](https://atomgit.com/net3/base0/tree/main/anydb) 的 `AnyDbSource::bind`，将来源、引擎和库号绑定到本站项目。来源号对应上游实例和上游组织。项目成员仍需单独取得 AnyDB 的数据库登录和权限。

base0 按业务命令审计。例如登记数据库归属时，PostgreSQL 通过审计视图的触发器调用处理函数，Valkey 在一次函数调用中完成处理。成功后写入 `audit_log`。读取、拒绝和失败需由可信后台另记。该日志不覆盖 AnyDB 中逐条执行的 SQL、Valkey 命令和 Lua 脚本。

## 资源隔离与用量

- 组织与数据库隔离：支持 `u64` 级组织与 `u64` 级数据库标识；空闲组织仅占用约 1 KB 元数据，不分配独立线程或空 Region。
- 连接调度与脱水：基于 [hio](https://crates.io/crates/hio) 实现每核绑定与无锁网络事件循环，空闲连接状态可脱水停放以控制内存地板。
- 单次请求的 CPU 时限取有效计算组的最大值，未分组时使用免费组，初始值为 100 毫秒。线程等待网络不计入 CPU。连接和事务超时独立处理。

同一组织可以同时使用 PostgreSQL 和 Valkey。两种引擎共享组织编号，各自管理登录凭据和权限。同名登录不会自动共享权限。

PostgreSQL 组织管理员可按权限建库。新库创建 `public` 模式，库主默认为创建者，也可指定已有角色。Valkey 的 `SELECT n` 直接选择组织内的逻辑库，可按用户限制可用编号。原生建库需另行授权。平台可通过[管理接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)在专用 Valkey 实例预留逻辑库，绑定项目后启用限库登录。

管理接口 `/v1/usage` 可按引擎、组织、库和角色筛选本节点用量。诊断延迟可能包含等待，存储净变动也不能直接换算为持有时长，因此节点统计无法直接用于结算。

组织和角色元数据保存在 TiKV 的 `<prefix>_sys` 键空间。PostgreSQL 可通过 `pg_roles`、`pg_auth_members` 查看角色和成员关系，Valkey 可通过 `ACL ROLES`、`ACL GETUSER` 查看访问权限。

通过[管理命令行](https://atomgit.com/anydb/anydb/tree/main/app/admin/cli)或 [Rust 接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) 在 Valkey 管理库配置计算组。PostgreSQL 和 Valkey 登录可显式绑定到同一组织内的数据库用户。服务用独立只读账号同步组配置。

计量后台向 Valkey 计费库发布每库的月累计 CPU 微秒、当前逻辑字节数和月累计存储用量（字节·天）。存储按实际占用时长累计。组织只读账号只能查看本组织的用量。尚未同步的用量不能当零处理。

AnyDB 不依赖 base0。base0 使用 `hivk` 连接计费库，由 `AnyDbSource::sync_month` 对照上游目录、项目绑定和历史记录导入月度快照。站点按每百万 CPU 毫秒和每 GB·月的价格结算。控制台显示 CPU 毫秒、当前 MB 和累计 MB·天。普通查询无需访问 base0 或计费库。

用户通过 base0 的 `bill_view(uid)` 查看所加入组织的开销，按权限查看项目和数据库明细。已发布的数据库用户明细可与整库总量核对，只计费一次。原生引擎组织自动开通、按用户自动发布用量和跨组织共享库分账仍待接入。

## 容器与中文分词

- 容器存储：Valkey(Redis) 下的 Hash、Set、ZSet、List、Stream、Bitmap 按版本化子键拆分存放在 TiKV 中，大容器删除通过版本切换配合后台异步清理完成，阻塞队列借助变更流与核间通知唤醒。
- 中文分词与全文检索：SQL 全文检索与 Valkey 搜索共用 [mcut](https://crates.io/crates/mcut) 中文分词及 [lexf](https://crates.io/crates/lexf) 词形归并构建倒排索引。

## 底层数据结构

### 路由与事务

各协议共享 TiKV 集群。请求按引擎的键空间编码物理键，再按区域分组。批量点查保留输入位置，只对未命中缓存的键排序去重。对编码键 k，区间 `[k, k || 0x00)` 只包含该键。

客户端按区间数量和请求字节拆批，向 PD 查询覆盖范围。若首批返回的区域已经覆盖后续键，无需再次查询。请求持有区域信息，缓存淘汰不影响本批的结果顺序和重复项。

设批量输入有 K 项，其中 M 项未命中缓存。除去键的字节比较、缓存查找和更新，排序与分组需要 O(K + M log M) 时间，位置索引需要 O(K + M) 空间。数据请求仍按区域发送。跨区成本还包括时间戳、提交和冲突重试。

事务在选定提交路径后移交写集。等待路由时取消仍可回滚。单阶段提交或异步提交的请求已发出而结果未知时，不能把取消当作服务端拒绝。主键确认提交后应保留提交决定及实际提交时间。当前普通两阶段提交的次键异常和时间戳刷新仍需修正。客户端使用 TiKV 的共享锁协议。三副本实测中，写者须等待同一键的所有共享持有者释放。分页清锁和主锁过期仍需独立验收。

### 组织与数据库的设计约束

名称用于查找，稳定的对象编号用于寻址。组织、库、表和分配器的身份不能靠截断高位拼接。删除对象时，清理范围只覆盖该对象的完整前缀。同名重建后，旧租约与延迟回收任务都不能触及新对象。

目标布局把名称索引与按编号寻址的描述符分开，在同一事务内维护。按名查询只需要索引和描述符两次点读。列举对象才分页扫描。计算节点按活跃集限制缓存字节，不为每个空库保留连接池、后台任务或区域。

组织间共享系统和各引擎的键空间。按名称与按编号读取同一身份时，目标是让较早的读取无法覆盖新权限。连接只应归还建立时实际取得的各层配额。目前并发刷新、动态限额切换和申请失败的回收路径仍有缺口。冷登录还会读入整户授权，须将常用身份点查与完整管理枚举分开。

容量估算包括实际组织、库、表、索引、分区和已退役但尚未回收的对象。逻辑编号宽度不代表可用的物理表容量。

### 大型集合的目标布局

控制记录维护组织代次、数据库映射与回收任务。数据键依次按组织、代次、空间和物理库分组。容器子键以固定长度的容器标识关联用户键，避免为每个成员重复存储长键。哈希只用于定位，判等以完整字节为准。

- 集合和哈希共用有界批量点查与分片计数。交集从最小集合分页读取，差集按首集合驱动。过期字段依据快照时间判定，即使后台清理延迟也不参与计数。
- 有序集合以分数和完整成员共同排序，同分数据也能分裂。成员索引用于点查，分层计数用于排名和按排名选取。计数分片能否分布到不同区域取决于实际键范围和分裂位置。
- 列表按块维护双向游标，局部插删只改边界块。流通过有序编号、逻辑下界和分段计数裁剪，同时保留消费者组的未确认状态。

大批量替换先分批写入不可见版本，最后核对来源和目标并原子切换。单个成员的写入无需复制整个容器。清空组织只更新代次和退役记录，旧写入必须与换代冲突，控制记录始终位于回收范围外。

### 回收边界

读者和复制任务以键空间内的屏障保护历史数据。事务安全点限制新事务可使用的快照。只有在对应范围清锁完成后，才能推进物理回收安全点。副本读进度不能授权删除。

物理销毁还要确认退役提交时间及所有可能持有副本的节点，包括正在下线的节点。关于当前接口和限制，见[存储客户端](../../kv/tikv/i18n/zh/README.md#垃圾回收)。

## 后续路线图：MariaDB 与 Oracle

当前阶段的用户可见交付范围是 PostgreSQL、Valkey 与底座基础设施。MariaDB 与 Oracle 的协议、方言、系统视图、复制与兼容性套件仍保留在代码仓和测试门禁中，但不作为默认发行能力：

- `app/srv` 与 `app/embed` 的默认 Cargo 特性只含 `pg`、`valkey`、`builtin_all` 与 `pg_abi`；构建 MariaDB 或 Oracle 需要显式加 `mariadb`/`oracle`。
- 容器与本地开发配置默认关闭 `mariadb.enabled` 与 `oracle.enabled`，只在专用联调配置中打开。
- 对应任务卡集中在 `issue/next/`，按兼容性套件、管理端、复制、生态应用与性能分组；当前主线不按这些卡派发并发泳道。
- `./test.sh` 与 `./sh/clippy.sh` 继续使用 `--all-features`，把这两个引擎的既有测试作为不回归门禁，而不是当前验收目标。

重新启用前，需要先清空 PostgreSQL、Valkey 与底座基础设施的 P0/P1 待办，给出至少一条可重复的真实应用验收，并确认不会反向占用共享执行器与协议路径。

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

# 最简核心集群（数据保存在 ./data/pd 和 ./data/tikv）
./up.js

# 或启动含免密 pgAdmin 4 与 phpMyAdmin 控制台的本机一键开发环境
./dev.js
```

国内网络可改用 AtomGit 地址 `https://atomgit.com/anydb/docker.git`；更多配置与参数说明见 [docker](https://atomgit.com/anydb/docker)。

## 本地三副本存储集群

开发集群复用[部署仓库](https://github.com/anydb-run/docker/blob/main/image/publish.sh)发布的 `anydb/pd:latest` 和 `anydb/tikv:latest`。镜像名由 `docker/.env` 中的 `PD_IMAGE` 和 `TIKV_IMAGE` 指定。每次启动都会拉取最新镜像。

```sh
docker compose --env-file docker/.env -f docker/docker-compose.yml up -d
./docker/wait_ready.sh
```

开发集群通过 `x-tikv-common` 为各 TiKV 节点加载 `docker/seccomp/tikv.json`，放行 `io_uring_setup` 和 `io_uring_enter`。PD 沿用 Docker 默认权限。`docker/.env` 中的 `ANYDB_TIKV_IO_URING=1` 开启探测。更新已有集群时，在仓库根目录逐个重建 TiKV，等当前节点恢复健康后再继续。

```sh
for node in tikv1 tikv2 tikv3; do
  docker compose --env-file docker/.env -f docker/docker-compose.yml up -d --no-deps --force-recreate --wait "$node" || break
done
docker compose --env-file docker/.env -f docker/docker-compose.yml logs tikv1 tikv2 tikv3 | grep 'TiKV io_uring probe'
```

`enabled` 表示探测成功，`synchronous fallback` 表示回退到同步读取。设为 `0` 只停用调用，收回授权还需删除 `x-tikv-common` 下的 `security_opt` 并逐个重建。详见[批量读取权限](https://atomgit.com/anydb/doc/blob/main/docker/i18n/zh/README.md#tikv-批量读取权限)。

离线启动时，在 `up -d` 后加 `--pull never`。验证[本地打包的镜像](https://atomgit.com/anydb/doc/blob/main/docker/i18n/zh/README.md#存储镜像)时，同时在命令前加 `PD_IMAGE=anydb/pd:local TIKV_IMAGE=anydb/tikv:local`。

`docker/tikv.toml` 启用分区存储引擎。就绪脚本逐个检查节点的 `/engine_type` 是否返回 `partitioned-raft-kv`。同机运行时可设置 `TIKV_MEMORY_LIMIT=2g`，让每个节点按各自的内存上限计算缓存和写缓冲预算。默认值 `0` 表示不额外限制。

开发集群沿用[部署仓库的 RocksDB 配置](https://atomgit.com/anydb/doc/blob/main/docker/i18n/zh/README.md#rocksdb-读写配置)，新表文件采用 XXH3 校验，写入列族使用 16 KiB 数据块，深层压实按需构建 Ribbon 过滤器。修改这些参数后依次重启各 TiKV 节点，待当前节点恢复健康再重启下一个，保留原卷。

集群沿用 `pd1_master`、`tikv1_master` 等卷名，镜像默认以 `65532:65532` 运行。旧引擎的数据不会自动转换。确认可以丢弃全部开发数据后，运行 `./tool/env/reset_tikv.sh`。脚本先拉取镜像，成功后才删除 `anydb-tikv` 的卷并重建集群。`SKIP_UP=1` 只删除集群及其卷。

## 构建与运行

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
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
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`：API v2 Keyspace 名称。
- `auto_create_keyspace`：Keyspace 缺失时是否通过 PD 自动创建。
- `worker_core_cnt`：工作核数量，另外自动分配 1 个基础设施核负责 CDC 与 GC。
- `plain_listen`：明文服务监听地址。
- `admin_listen`：管理端与监控指标监听地址。
- `default_org_timeout`：新建组织默认超时模板（毫秒，`0` 表示不限制）。
- `tls_mode`：传输安全模式，支持 `disabled`、`allow`、`require`。
- `tikv.pd_endpoint_li`：逗号分隔的 PD 节点地址列表。

性能压测与对比结果见 [bench](https://atomgit.com/anydb/bench)。
