# anydb_cli

`anydb` 是 anydb 的统一命令行入口：既是纯 Rust 实现的 PostgreSQL v3 交互式客户端，也是租户、库、角色、复制与计费的一站式运维工具。二进制名为 `anydb`，crate 名为 `anydb_cli`，刻意不依赖 `app/embed`，因此可以与嵌入式引擎并行构建。

协议层直接复用 [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) 的分帧与 TLS 传输、[`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) 的启动包、SCRAM-SHA-256、`RowDescription` 与 `DataRow` 编解码。keyspace 与巡检命令通过 PD HTTP API v2 访问，不需要启动 TiKV 客户端运行时。

## 特性

- 单核 `hio` 运行时，连接、TLS 与 PD HTTP 请求都在当前核完成，没有跨线程共享状态。
- `clap_args` 负责命令行解析，支持自动 `--version` / `--help`；每个子命令都有独立帮助页。
- `serde_nt` 读取 NestedText 配置；优先级固定为 命令行 > 环境变量 > `.nt` > 默认值。
- 认证支持 cleartext、MD5 与 SCRAM-SHA-256（RFC 5802 / 7677）。
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` 与 `--no-tls` 控制传输安全；`--no-tls` 优先级最高。
- 结果统一输出为对齐表格、CSV 或 JSON；JSON 中整型、浮点与布尔值保留原生类型，其余按字符串输出。
- `42501` 由服务端返回时，进程以非零码退出并打印可操作的 HINT。

## 构建与运行

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

也可以直接运行：

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## 全局选项

| 选项 | 说明 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd 地址，默认 `127.0.0.1` |
| `--port <PORT>` | 端口，默认 `5432` |
| `--user <USER>` | 登录角色，可写成 `role@tenant` |
| `--password <PASSWORD>` | 密码；未给出时读取 `PGPASSWORD` |
| `--database <DATABASE>` | 目标数据库 |
| `--tenant <TENANT>` | 会话租户；优先于 `role@tenant` 中的租户 |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace 前缀，默认 `anydb` |
| `--pd <PD>` | PD HTTP 地址，默认 `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | 强制明文，忽略 `sslmode` |
| `--format <FORMAT>` | `table`、`json`、`csv`，默认 `table` |
| `--config <PATH>` | 读取 `.nt` 配置文件 |

显式给出的 `--keyspace-prefix` 会作为启动参数 `keyspace` 发送给 anydbd，并同时供 `keyspace` / `doctor` 子命令访问 PD API v2。

登录路由与 `pg/server` 对齐：

1. `--tenant` 通过启动参数 `tenant` 与 `options=-c tenant=...` 传递。
2. `--user role@tenant` 直接把复合角色名交给服务端解析。
3. TLS SNI 使用 `--host`；证书按 `<tenant>.domain` 约定覆盖时，服务端会按最左标签取得租户。

## 配置文件

NestedText 配置示例：

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` 只在 `tenant create` / `tenant set-timeout` 未显式给出任何超时参数时，作为 `statement_timeout` 兜底。CLI 不会施加任何全局硬上限，最终限制由租户、库、角色与会话四层取非零最小值。

## 子命令

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` 可重复。交互模式按 `;` 结束语句，`\q`、`quit`、`exit` 退出。`RowDescription` 与 `DataRow` 直接由协议层解析，表格模式会收集行以计算列宽；CSV / JSON 同样支持。

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` 默认只加载；缺失时加 `--auto-create` 走 `POST /pd/api/v2/keyspaces`。`state` 在状态不是 `ENABLED` 时返回非零退出码。

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` 在当前会话执行 `SET anydb.tenant`，进程退出后不保留；后续命令请显式传 `--tenant acme`。

超时参数支持 `ms`、`s`、`m`、`h`、`d` 后缀，生成 `CREATE TENANT ... WITH (...)` 或 `ALTER TENANT ... SET (...)`。

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` 超出当前租户上限或把租户内上限设为 `0` 时，服务端返回 `42501`；CLI 原样显示并提示降低数值或联系 `TenantAdmin`。`RESET` 让子层重新继承租户上限。

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

角色存放在 `SYS_META_ROLE`（物理表 14）中，按租户隔离；同名角色在其它租户不可见。`--conn-limit` 与超时上限同样受租户天花板约束。

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` 按 `ORDER BY <pk>` 做 keyset 分页（`WHERE (pk...) > (last_pk...)`），逐行流式计算 256 位确定性 XOF 哈希（`ihash`），内存占用为 O(1)。每块比较行数与哈希，第一处差异会输出已校验行数并返回非零退出码。`--sslmode` / `--no-tls` 对两端同时生效。

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

只读查询 `pg_stat_tenant_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly` 与 `pg_billing_usage_daily`。`export` 在全局格式为 `table` 时自动改用 CSV，可用 `--format json` 导出 JSON。

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

依次检查 PD 版本、API v2 keyspace 状态、Region 数量、Store 列表（含 `slow_score`，若 PD 提供）、以及 PostgreSQL 端口的明文连通性与 `SSLRequest` 响应。PD、TiKV（Region 数量或 Store 状态）或 PostgreSQL 探测失败，以及 keyspace 缺失、未启用、Store 离线、墓碑或 `slow_score` 高于 1 时返回非零退出码，诊断结果仍会完整输出。

## TLS 说明

- `disable`：只发明文 `StartupMessage`。
- `allow`：先发明文 `StartupMessage`；服务端拒绝（如 `28000`）时重新连接并经 `SSLRequest` 升级 TLS。与 libpq 一致。
- `prefer`：先发 `SSLRequest`，服务端接受则升级 TLS，拒绝或握手失败则回退明文。
- `require`：必须升级 TLS，但不校验证书（与 libpq 语义一致）。
- `verify-ca`：校验证书链但不校验主机名；`verify-full`：同时校验证书链与主机名。根证书优先读取 `SSL_CERT_FILE`，否则依次探测常见系统 bundle（Debian、RHEL、Alpine 等路径），最后回退到 `SSL_CERT_DIR` 目录。

## 已知边界

- `repl slot-status` 输出 `pg_replication_slots` 的原始 LSN；`pgoutput` 端到端延迟与 TiKV `ResolvedTs` 需要直连 TiKV/CDC 运行时，本 CLI 不建立该连接。
- `doctor` 给出 PD、keyspace、Region 总数、Store 健康（含 PD 暴露的 `slow_score`）与 PG 端口可达性；逐表 Region 分布与热点需要额外的 PD 统计接口。

## 测试

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

测试覆盖：

- `clap_args` 解析、`serde_nt` 配置优先级、`--sslmode` / `--no-tls` 与 `role@tenant` 目标格式化。
- SQL 生成、时长解析、JSON/CSV 格式化与哈希分块逻辑。
- 使用 `pg/net` 监听器搭建的轻量 mock PG Wire 应答器：cleartext 与 SCRAM-SHA-256 认证、`shell -c`、`billing current`、`tenant create` DDL 原样校验，以及 `42501` 透传。
- `sslmode=allow` 在明文被 `28000` 拒绝后重连升级 TLS；`hash_page` 出错后连接仍可复用。
- 模拟 PD 与 PG 端点，验证离线或高负载 Store、缺失 Region 数量、必需 TLS 被拒时 `doctor` 返回非零退出码。
