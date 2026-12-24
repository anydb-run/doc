# anydbd

`anydbd` 是 anydb 的服务守护进程：在 `N` 个工作核上绑定 PostgreSQL 监听器，由独立的 Infra 核承载 catalog CDC、GC 与计费，并同时提供 Prometheus 管理端。

它面向需要在单机或容器内跑多组织 PostgreSQL 兼容服务的场景。每个工作核绑定自己的 `SO_REUSEPORT` 监听器，没有中心调度；每个会话只属于一个核。

真实集群启动走 `server::run_topology`：由 `anydb_pg_engine::run_topology` 建立 `N + 1` 绑定拓扑（Infra 核 + 工作核），每个工作核绑定自己的监听器，首个工作核同时承载管理端。

同时启用多个引擎特性时，同一工作核在绑定 PostgreSQL 监听器之外，还会按 `EngineModuleSpi` 描述符为其余引擎绑定默认端口（MariaDB `3306`、Oracle `1521`、Valkey `6379`），全部协议共享同一个 `hio` 事件循环。非 PostgreSQL 引擎的协议处理由各自的服务 crate 后续接入，当前装配负责监听、工作核数量与优雅关停。

`pg` 特性同时启用 Wire 服务与管理端；只启用 `mariadb`、`oracle` 或 `valkey` 时，`serve` 只绑定对应引擎的默认端口，管理端不可用。各单特性均可独立编译，互不拉取无关协议栈。

## 组织管理与计算组

专用部署可设 `ANYDB_VALKEY_PLANE=sys` 开放组织目录，或设为 `usage` 开放本组织用量查询。两者分别部署，使用独立键空间与凭据。启动时必须提供 `ANYDB_VALKEY_PASSWORD`。未设置用途时，普通监听器不提供这些命令。`SELECT` 不能切换用途。详见[管理接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)。

组织停用状态保存在系统键空间。PostgreSQL 目录与系统目录分开时，工作节点额外订阅组织元数据，按各自进度恢复订阅。Valkey 复用系统变更流。停用提交后，各节点接到通知才会关闭旧连接。单独部署的管理账号和用量读账号需要另行撤权。

原型使用新的组织和数据库记录格式。切换版本时使用空键空间，重新初始化计算组和账号权限。服务不自动迁移旧数据。

同时设置 `ANYDB_POLICY_SOCKET` 和 `ANYDB_POLICY_PASSWORD`，让 PostgreSQL 与 Valkey 工作核通过本机套接字读取管理库。先用 `anydb_admin::AdminExt::set_policy_password` 开通服务只读账号。变量缺一或为空会报错。两者均未设置时使用本地默认组，单次请求的 CPU 时限为 1 秒。

每个工作核按组织和已绑定的用户缓存时限。未绑定用户只读组 1。平台用数字组号配置 `group` 哈希，组织账号只读。首次读取合并并发请求，缓存命中时无需等待管理库。活跃用户在缓存满 2.5 秒后触发后台刷新，满 5 秒后必须取得新值。空闲用户不会触发轮询。

组读取包含排队最多等待 2 秒，等待不计入业务 CPU。没有有效策略时拒绝执行，PostgreSQL 会回滚打开的事务。已开始的请求沿用原预算。配置组不会改变库权限或历史用量。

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
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

启用 `pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore` 中的哪些，就只编入哪些；未启用的扩展及其依赖不会进入二进制。

## 构建与运行

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

先启动 PD 与 TiKV。通过 `--pd-endpoint-li` 或配置文件指定 PD 地址。服务经 PD 解析键空间并连接 TiKV，首次创建键空间时需开启 `--auto-create-keyspace`。

停止进程使用 `SIGTERM` 或 `SIGINT`：服务停止接收新连接，空闲连接收到 `FATAL 57P01` 后关闭；仍然活跃的会话最多等待 `--shutdown-grace-ms`，超时后通过中止令牌回滚并回收。

`/metrics` 的 `anydb_conn{state="active"|"idle"}` 取自各 `ServerStat`，反映当前会话与停放连接数，而不是语句执行计数。

### 调试构建

在工作区内，`anydb_srv` 的开发和测试构建启用一级优化，保留调试断言与异常展开。这样可缩小全协议构建的栈展开表，避免超出 macOS 紧凑展开格式的偏移范围。

可用 `cargo build -p anydb_srv --all-features --bin anydbd` 构建服务端，再执行 `size -m target/debug/anydbd` 查看 `__eh_frame` 的大小。

## 命令行

- `--config <PATH>`：读取 `.nt` 配置文件。
- `--keyspace <NAME>`：API v2 keyspace 名，默认 `anydb`。
- `--keyspace-id <24-BIT>`：显式的 keyspace 标识。
- `--auto-create-keyspace <true|false>`：keyspace 缺失时经 PD API v2 创建，默认开启；显式 `false` 覆盖默认值。
- `--worker-core-cnt <N>`：SQL 工作核数量；另有 1 个 Infra 核。
- `--pin-cpu-li <0,2,4>`：显式 CPU 绑定列表。
- `--default-org-timeout <MS>`：`CREATE ORG` 创建期模板，默认 `0` 表示不限。
- `--tls-mode <disabled|allow|require>`：传输安全模式；显式 `disabled` 不会被证书对改写为 `allow`。
- `--tls-cert <PATH>` / `--tls-key <PATH>`：服务端证书与私钥。
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`：明文与独立 TLS 监听地址；两者同时生效。
- `--admin-listen <ADDR>`：管理端地址，默认 `127.0.0.1:9187`。
- `--pg-port <PORT>`：本地 socket 文件名中的端口。
- `--uds-dir <DIR>`：本地 socket 目录；设置后额外监听 `.s.PGSQL.<port>`。
- `--shutdown-grace-ms <MS>`：关停宽限期，默认 `30000`。
- `--grpc-compression <none|gzip>` 及 `--grpc-gzip-level`、`--grpc-compress-min-byte`、`--grpc-max-decode-byte`：TiKV gRPC 压缩。
- `--autoid-max-entries`、`--autoid-min-step`、`--autoid-max-step`、`--autoid-max-step-i32`、`--autoid-ttl-ms`：AutoID 缓存。
- `--pd-endpoint-li <A,B>`：逗号分隔的 PD 地址。

优先级固定为：命令行 > `.nt` 文件 > 内置默认。

## 配置文件

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` 与 `autoid.max_entry` 都可用，二者等价。

`default_org_timeout` 只影响 `CREATE ORG` 未显式给出限额时的创建期模板，不是运行期硬上限。

## 用量批量写入

`usage.flush_interval_ms` 控制后台向 TiKV 写入用量的间隔，默认 60 秒。查询按计算组实时检查 CPU 时限。两项配置独立。

业务库按稳定用户号汇总线程 CPU 纳秒，无法识别的用户单列。存储按各进程的本地净变化计算，每分钟检查一次是否增减达到 128 MB，余量等到 UTC 整点提交。组织目录和用量查询专库不接入计费队列。管理端按角色展示的诊断统计不再写入计费库。

同一收集器合并各组织的增量，收到第一笔后开始计时。持续查询不会推迟提交。空闲时不写数据库用量，每个引擎的每个节点只在整点更新提交进度。待写条目达到容量的一半、显式刷新或正常停机时会提前尝试提交。一次刷新按目标键空间分块，失败后复用批次编号重试。

单事件循环的 PostgreSQL 服务每 10 秒随心跳收取增量并检查是否到期。默认配置下，刚错过心跳的增量可能要等约 70 秒才开始写入。多核服务在收到增量时唤醒收集器。

多核 PostgreSQL 停机时等待工作核完成并接收剩余增量。Valkey 在业务监听前等待写入端登记，正常停机时最多等待 1 秒排空队列。超时仍会尝试提交已收到的数据，并保留缺报状态。进程异常退出可能丢失未提交的增量。缩短间隔可以减小正常运行时的风险窗口，也会增加写入次数。

## 发布每库用量

可信后台调用 `server::ledger::publish_database`，传入业务键空间的用量存储、计费库连接、经目录核验的开库回执和 `end_hour`。每个库由一个发布任务按时间顺序处理。普通查询不连接计费库。

- `end_hour` 为不含在统计内的截止小时。按 UTC 自然月累计，次月一日零点用于上月关账。
- 从业务引擎的 TiKV 快照自动读取节点进度。登记中、活动和缺报节点均参与核对。请求的截止时间超过最慢节点的确认时间时拒绝发布。用 `TiKvUsageStore::source_progress` 排查。后台自动调度和缺报修复仍待接入。
- 默认用户即使空闲也保留零值。未归属用量单列为用户号零。整库汇总与明细来自同一次读取，不能重复计收。发布失败时先重试同一批次。

在仓库根目录运行 `./app/admin/test.sh --ledger`。需要 Docker 测试镜像、`valkey-server` 和 `valkey-cli`。可用 `VALKEY_SERVER` 指定程序路径。脚本启动临时 TiKV 和 Valkey，验证双节点重放、跨月容量、缺报拒绝与只读查询，退出后清理。指定 `ANYDB_TEST_PD` 会复用外部测试集群并保留其中的测试数据。

## 验证 Valkey 后台回收

运行 `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`，检查重启后积压任务能否清空、每轮达到上限后能否立即继续，以及空闲时能否停止扫描。小范围数据逐键删除，大范围数据可合并回收。测试核对待回收队列，不能从整段删除的次数推算已处理的任务数或存储用量。

## 管理端

- `GET /healthz`：就绪检查，返回 `ok`。
- `GET /livez`：存活检查，返回 `ok`。
- `GET /metrics`：Prometheus 文本，包含连接数、TSO 延迟、TiKV `slow_score`、CDC 延迟、计费刷写、paging/bucket 回退、锁解析、Region 重试与复制延迟。连接数与请求计数来自工作核的实时计数器，查询后会立即变化。

每个管理端连接在独立任务中处理，读请求头有超时，并发数有上限，慢客户端不会阻塞 `/metrics`、`/healthz` 或 `/livez`。

## 网络与内核

监听器启用 `SO_REUSEPORT` 与 `TCP_DEFER_ACCEPT`，并为连接设置 keep-alive 与尽力而为的 `TCP_USER_TIMEOUT`。仅依赖 `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` 的 sysctl 自动调优，不钳制 `SO_RCVBUF`，避免关闭接收窗口自动调优。
