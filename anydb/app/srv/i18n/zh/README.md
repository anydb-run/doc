# anydbd

`anydbd` 是 anydb 的服务守护进程：在 `N` 个工作核上绑定 PostgreSQL 监听器，由独立的 Infra 核承载 catalog CDC、GC 与计费，并同时提供 Prometheus 管理端。

它面向需要在单机或容器内跑多组织 PostgreSQL 兼容服务的场景。每个工作核绑定自己的 `SO_REUSEPORT` 监听器，没有中心调度；每个会话只属于一个核。

真实集群启动走 `server::run_topology`：建立 `N + 1` 绑定拓扑（Infra 核 + 工作核），每个工作核绑定自己的监听器，首个工作核同时承载管理端。

同时启用多个引擎角色时，同一工作核在绑定 PostgreSQL 监听器之外，还会按 `anydb::module_li()` 提供的编译期 `EngineModuleDesc` 描述符为其余引擎绑定默认端口。全部协议共享同一个 `hio` 事件循环。

`role-sql` 特性同时启用 Wire 服务与管理端；`role-kv`、`role-obj`、`role-s3`、`role-consensus`、`role-worker`、`role-cron` 与 `role-compact` 在同一套每核运行时上装配对称存储、`HybridCache`、`quepaxa` 见证共识、S3 网关与后台工作平面。

## 启动和任务调度

节点按分片申请租约。后续分片仍在等待授权时，已取得的租约按本地安全期限续期。若租约已过期，节点会停止本次启动，不把失效的授权发布为可用分片。

纯计算节点通过远端键值存储领取任务。它不持有存储分片，领取时由存储端校验分片归属和认领代次。远端提交不会直接唤醒本地工作核，首个工作核会在一轮检查结束约一秒后再次检查。独立定时调度器按配置的调度间隔运行，间隔较短时复用租户列表。

处理程序写出对象后，调度器还要提交运行结果。需要确认任务完成时，应查询对应的运行记录。

## 退租恢复

持有回收租约的节点按任务号分批处理退租，领取每项任务前重新确认租约。单项失败时保留原任务，继续处理其他租户，轮转回来再重试。整页读取失败时，下次从原位置继续。

恢复时会重新核对扫描到的任务记录。只有租户已不存在、完成记录属于另一任务、旧行与扫描结果仍一致时，恢复循环才清除旧行。旧任务号不能用来确认新任务。

级联退租先清理子租户。子租户释放名称和配额后，父租户仍须等它完成清理。若范围删除失败或完成回执丢失，可以按原任务号恢复。回执和父级待清理计数在同一个事务中更新，重复确认不会再次扣减。可通过日志中的任务号和租户号定位失败项。

级联申请与暂停状态一起提交。若直接删除尚未完成，新的级联申请会返回冲突，不能据此认定退租成功。清理开始前会持久记录当前任务号。进入清理阶段后不能用新申请替换它。直接删除保留非级联约束，恢复时若发现新增的子租户或资源，不会替用户级联清理。升级时需确保所有退租驱动都理解新的任务阶段和父子依赖，再恢复领取。

## 脚本批量查询与写入

Worker 内置 PG 对象默认关闭外键检查。单条语句、批量写入和显式事务都保留外键定义，跳过父键检查和自动级联。执行 `SHOW anydb.foreign_key_checks` 可查看当前设置。

脚本数据库绑定的 `batch` 在同一事务内按顺序执行查询、插入、更新、删除和合并。后续语句可以读取前面的写入。结果按输入顺序返回，全部转换成功后统一提交。

批内禁止显式事务控制、调用存储过程、修改表结构、修改控制表和增删定时任务。不能在批内直接推进序列或取消其他会话。只读绑定拒绝写入。提交前出现错误或取消请求时，服务端回滚整批。提交期间断开连接可能无法确认结果，重试前应先核对业务记录。

## 资源组

`AnyDbConfig` 提供六个资源组名称：`resource_group_external`、`resource_group_oltp_high`、`resource_group_olap_batch`、`resource_group_throttled`、`resource_group_internal` 与 `resource_group_internal_bg`。`ResourceGroupPolicy` 会在任何监听器开始服务前校验它们：名称为空、使用保留名 `default`，或两个流量层共用同一个名称，都会按配置错误拒绝。

该策略只由服务端配置生成且不提供 setter，客户端协议参数无法覆盖请求所属的资源组。`group_for(TrafficClass)` 把每个流量类别映射到其配置的资源组名称。

## 自定义插件

`ServerApp` 默认装载当前特性启用的全部内置扩展，并可在其上叠加自定义扩展。无状态插件由 `with_auto_plugin` 在启动时自动安装，`with_plugin` 则只注册扩展、等待 `CREATE EXTENSION`：

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "自定义扩展示例")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

持有 `Rc`、`Cell` 等核内状态的插件用 `with_plugin_factory` 或 `with_auto_plugin_factory`，工厂闭包跨核传递，插件实例本身不要求 `Send`，由每个工作核重建：

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

完整示例见 `examples/custom_plugin.rs`。

不需要的内置扩展可在 `Cargo.toml` 中裁剪，同时保留所需引擎特性：

```toml
anydb_srv = { default-features = false, features = ["role-sql", "role-kv", "role-obj", "pg_trgm", "hstore"] }
```

启用 `pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore` 中的哪些，就只编入哪些；未启用的扩展及其依赖不会进入二进制。

## 构建与运行

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --conf-dir /etc/anydb --data-dir /var/lib/anydb --worker-core-cnt 2
```

单节点直接在 `data_dir` 上超融合运行（`sql` + `kv` + `obj`），或在 `--conf-dir` 内使用 `node.nt` + `obj.nt` + `pg.nt`，不依赖外部协调服务。多节点集群通过 QUIC `peer_listen` 互联（`N` 用于 KV RPC，`N+1` 用于 Obj RPC，`N+2` 用于 `quepaxa` 共识），并在 `node.nt` 中配置 `consensus.witness_li` 与 `consensus.seed_li`。

停止进程使用 `SIGTERM` 或 `SIGINT`：服务停止接收新连接，空闲连接收到 `FATAL 57P01` 后关闭；仍然活跃的会话最多等待 `--shutdown-grace-ms`，超时后通过中止令牌回滚并回收。

`/metrics` 的 `anydb_conn{state="active"|"idle"}` 取自各 `ServerStat`，反映当前会话与停放连接数，而不是语句执行计数。

### 验证角色依赖

在主仓的 `app` 工作区运行。先核对命令清单，再编译所选角色并检查普通依赖树。

```bash
bun ./roleMatrix.js --plan
bun ./roleMatrix.js --case role-storage
bun ./roleMatrix.js --case proto-pg --case proto-s3 --check
bun ./roleMatrix.js --plan --strict-r16
```

`role-storage` 启用键值、对象、共识与压缩。`role-gateway` 启用四个协议、定时调度和内嵌脚本运行时，不引入本地存储引擎。`role-full` 合并两组并启用内建扩展。单协议可选 `proto-pg`、`proto-s3`、`proto-dns` 或 `proto-mail`。以上预设单独构建时须关闭默认特性。`role-compact` 校验服务内的压缩角色，独立压缩进程须另行构建。

`--check` 只做编译检查。完整构建还会链接 `anydbd`。内嵌工作线程需通过 `--offline-bazel` 指定已备齐目标架构依赖的离线构建入口。当前默认配置保留九个角色，未启用内嵌脚本运行时，因此严格检查仍会报告默认配置差异并失败。缺失预设时展开旧开关只供诊断，不能算作该预设通过。

### 同进程多实例停机

同一进程的多个服务实例共享后端时，可以通过 `server::drain::DrainTicket::group` 预先为每个实例分配一张凭证，交给 `server::drain::serve`。停止时先通知所有成员，再逐一等待退出。成员完成本地写入后等待同组成员，期间保留后端。成员启动失败、取消或等待超时会使未完成的整组排空失败。

滚动重启中提前离开的实例应使用独立的停止信号和普通服务入口。进程内凭证无法协调其他机器。跨机停机另需确认各服务的最终写入已经持久化。

### 调试构建

在工作区内，`anydb_srv` 的开发和测试构建启用一级优化，保留调试断言与异常展开。这样可缩小全协议构建的栈展开表，避免超出 macOS 紧凑展开格式的偏移范围。

可用 `cargo build -p anydb_srv --all-features --bin anydbd` 构建服务端，再执行 `size -m target/debug/anydbd` 查看 `__eh_frame` 的大小。

## 命令行

- `--conf-dir <PATH>`（别名 `--config-dir`）：存放 `node.nt` 与可选角色 `.nt` 配置的目录，默认取 `ANYDB_CONF_DIR` 或 `/etc/anydb`。
- `--keyspace-prefix <NAME>`：各引擎共用的逻辑键空间前缀，默认 `anydb`。
- `--data-dir <PATH>`：本地存储目录，承载 `DiskObjStore`、KV WAL/SST 与 `quepaxa` 共识日志。
- `--node-id <N>`：全局唯一的节点标识。
- `--worker-core-cnt <N>`：SQL / KV 工作核数量；另有 1 个 Infra 核。
- `--pin-cpu-li <0,2,4>`：显式 CPU 绑定列表。
- `--roles <LIST>`：逗号分隔的启用角色（`sql`、`kv`、`obj`、`s3`、`consensus`、`worker`、`cron`、`compact`、`dns`、`mail`）。
- `--peer-listen <ADDR>`：内部 QUIC 对等 RPC 监听基地址（KV 用 `N`，Obj 用 `N+1`，共识用 `N+2`）。
- `--peer-endpoint-li <A,B>`：逗号分隔的集群对等节点端点。
- `--kv-peer-li <A,B>` / `--obj-peer-li <A,B>`：逗号分隔的远端 KV 或对象 RPC 对等端点。
- `--default-org-timeout <MS>`：`CREATE ORG` 的创建期模板，默认 `0` 表示不限。
- `--tls-mode <disabled|allow|require>`：传输安全模式；显式 `disabled` 不会被证书对改写为 `allow`。
- `--tls-cert <PATH>` / `--tls-key <PATH>`：服务端证书与私钥。
- `--pg-enabled <true|false>`、`--pg-plain-listen <ADDR>`、`--pg-tls-listen <ADDR>`：PostgreSQL 监听控制（各引擎都有对应的 `--valkey-*`、`--mariadb-*`、`--oracle-*` 开关）。
- `--s3-enabled <true|false>`、`--s3-listen <ADDR>`、`--dns-enabled <true|false>`、`--mail-enabled <true|false>`：网关与辅助服务开关。
- `--admin-listen <ADDR>`：管理端地址，默认 `127.0.0.1:9100`。
- `--uds-dir <DIR>`：本地 socket 目录；设置后额外监听 `.s.PGSQL.<port>`，端口取自 PostgreSQL 配置。
- `--admin-uds <PATH>` / `--node-key <PATH>`：本地 `0600` 管理 UDS socket 路径（`init` / `recover-root`），以及用于 HMAC 校验的节点私钥。
- `--shutdown-grace-ms <MS>`：关停宽限期，默认 `30000`。
- `--autoid-max-entry`、`--autoid-min-step`、`--autoid-max-step`、`--autoid-max-step-i32`、`--autoid-ttl-ms`：AutoID 缓存调优。

优先级固定为：命令行 > `.nt` 文件 > 内置默认。

## 配置文件

配置从 `--conf-dir` 加载（`node.nt` 必填，`pg.nt`、`obj.nt`、`valkey.nt`、`s3.nt`、`compact.nt`、`worker.nt`、`cron.nt`、`dns.nt`、`mail.nt` 可选）：

```nt
# node.nt
node_id: 1
keyspace_prefix: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9100
peer_listen: 127.0.0.1:19200
tls_mode: disabled
consensus:
  seed_li:
    - 127.0.0.1:19200
    - 127.0.0.1:29200
    - 127.0.0.1:39200
  witness_li:
    - 1@127.0.0.1:19202
    - 2@127.0.0.1:29202
    - 3@127.0.0.1:39202
  shard_count: 16
autoid:
  max_entry: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

```nt
# pg.nt
enabled: true
plain_listen: 0.0.0.0:5432
default_org_timeout: 0
```

```nt
# obj.nt
enabled: true
```

`default_org_timeout` 只影响 `CREATE ORG` 未显式给出限额时的创建期模板，不是运行期硬上限。

`cron.nt` 的 `refresh_ms` 控制独立调度器跨节点租户发现兜底刷新的最大周期，默认 30000；`worker.nt` 的 `refresh_ms` 控制工作平面远端租户扫描周期，默认 1000。

## 见证与分片交接

配置外部见证时，持片节点立即更新本机处理路径，订阅方只采纳见证已提交的变更。撤销必须指定原持有者和授权纪元。见证按同一条日志的提交顺序核实授权。只有持有者、分片、纪元都匹配且已经发布的授权才可用来更新路由。撤销之后迟到的首次公告不会恢复持片记录。节点失联后，不能以本地版本号相同作为已追平的依据，还需核对成员状态、持片记录和实际读写。

旧见证无法重放按纪元撤销的新日志，也可能忽略公告里的授权校验标记，导致同一提交产生不同路由。升级前需暂停拓扑变更，排空旧提案、在途授权与撤销，确认全部见证和学习节点升级、追平并取得相同快照后再开放写入。写入新格式日志后，不可直接用旧程序回退重放。

## 纠删池启动与恢复

### 首次使用 Linux 裸卷

首次建池会写入超级块、卷绑定和布局。先逐机核对节点、逻辑卷标识、设备号、容量和元数据目录的挂载来源。确认全部目标都已获准初始化、未挂载、无其他使用者且全卷为零。新建或扩容的逻辑卷仍可能留有旧数据。核验期间停用常规服务和自动重启。

使用启用了 `role-obj` 的程序，将 `OBJ_CONF` 设为独立的对象配置目录。

- 在 `node.nt` 中指定已核实挂载来源的 `data_dir`，各卷的元数据子目录应为空或尚未创建。多节点设置 `peer_listen` 和 `obj_peer_li`，多核也需要非零监听端口。不要配置 `kv_peer_li` 或启用其他服务。
- 在 `obj.nt` 中启用对象存储，在 `nvme_li` 逐项列出互不重复的设备绝对路径和一致的纠删参数。

以下示例适用于本机配置两卷的节点。各节点使用同一个非零集群标识 `CLUSTER_ID`，格式为不带连字符的 32 位十六进制数。`FIRST_DEVICE` 和 `SECOND_DEVICE` 分别填入本机对应卷的 `主设备号:次设备号:容量字节数`，三项均用十进制。按 `nvme_li` 的顺序为每卷重复一次 `--init-raw-device`。

```sh
anydbd --conf-dir "$OBJ_CONF" --roles obj \
  --init-raw-cluster "$CLUSTER_ID" \
  --init-raw-device "$FIRST_DEVICE" \
  --init-raw-device "$SECOND_DEVICE"
```

首建参数只在本次命令行传入，不写入配置文件或常驻服务。各节点应协调启动。程序排他打开本机设备，整组检查通过后才开始写入，逐卷写入前还会复查。任一设备已有绑定、身份或容量不符、存在非零数据时都会拒绝初始化。多卷写入不会一起回滚，失败后不要自动重试首建命令。

首次建池时，各节点核对成员地址和纠删参数。只有本次挂载刚完成格式化的整组卷能参与新建。旧卷没有布局、首次初始化中断、同一版本的副本内容不一致时，应停止启动并保留原卷、目录和日志。先核对原有布局和拓扑备份，避免把空目录挂到原路径。

首次挂载为等待其他节点完成全盘校验预留 15 分钟，常规挂载和布局发现各为 30 秒。进入创建元数据目录的阶段后，即使收到停机信号也会继续逐卷复查与写入。启动前必须在所有节点核对相同的集群标识与成员清单，握手只核对成员和纠删参数。

### 正常重启

确认布局已持久化后正常停机。保留 `data_dir`、每卷的目录绑定、设备路径和清单顺序，按常规角色配置启动，去掉全部 `--init-raw-cluster` 和 `--init-raw-device` 参数。常规启动不会初始化未绑定的裸块设备。遇到绑定缺失或校验失败时，停止操作并核对恢复副本，不要删除目录后重新建池。

已有池启动时，先从各卷只读检查布局。确认原副本组和多数记录后，按卷标识恢复数据位置。连接重建时会重新取得卷表，不能把盘序当作卷身份。不要在生产环境换盘序做验证。恢复后应另行核验对象版本和内容。

## 管理端

- `GET /healthz`：就绪检查，初始化并开始服务后返回 `200 ok`，否则返回 `503 uninitialized` 或 `503 draining`。
- `GET /livez`：存活检查，返回 `200 ok`。
- `GET /metrics`：Prometheus 文本，包含 `anydb_up`、`anydb_node_info`、`anydb_core_cnt`、`anydb_conn`、`anydb_billing_flush_total`、`anydb_billing_request_total` 与 `anydb_uptime_seconds`。连接数与请求计数来自工作核的实时计数器，查询后会立即变化。

每个管理端连接在独立任务中处理，读请求头有超时，并发数有上限，慢客户端不会阻塞 `/metrics`、`/healthz` 或 `/livez`。

`/api/v1/` 下的管理路由统一使用根令牌或租户 `adb1` API 令牌校验，请求头为 `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`。`anydb init` 与 `anydb recover-root` 成功后会在响应中一次性返回根租户令牌；也可通过 SQL 函数 `auth.create_token`、`auth.list_tokens`、`auth.revoke_token` 或 `GET`/`POST`/`DELETE /api/v1/token` 管理令牌。令牌的有效能力是主体授权与令牌范围的交集，引擎范围与能力范围都必须满足路由声明，签发时还会按调用方自身的引擎范围、资源绑定与能力位做单调衰减；`/api/v1/point-stats/reset`、`/api/v1/witness/*` 与 `/api/v1/obj/pool/*` 只允许根租户的集群管理员访问，普通租户管理员只能管理自己租户的令牌。旧的静态管理令牌与部署令牌不再生效。

## 网络与内核

macOS 上，多个对象网关工作核共享同一个监听队列。每核最多为其他核保留一个待接管的连接。目标忙或已停止时，由接收连接的核就地处理。停止时按同一排空时限处理已接收的连接与进行中的请求。

监听器启用 `SO_REUSEPORT` 与 `TCP_DEFER_ACCEPT`，并为连接设置 keep-alive 与尽力而为的 `TCP_USER_TIMEOUT`。仅依赖 `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` 的 sysctl 自动调优，不钳制 `SO_RCVBUF`，避免关闭接收窗口自动调优。
