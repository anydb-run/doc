# anydb_cli

`anydb` 是 anydb 的统一命令行入口：它既是用于 PostgreSQL v3 的纯 Rust 交互式客户端，也是面向组织、数据库、角色、复制和计费的综合性运维工具。该二进制文件命名为 `anydb`，crate 命名为 `anydb_cli`，并刻意避免依赖 `app/embed`，以便能够与嵌入式引擎并行构建。

协议层直接复用了 [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) 中的帧格式与 TLS 传输，以及 [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) 中的启动包、SCRAM-SHA-256、`RowDescription` 和 `DataRow` 的编码/解码。键空间与健康检查命令通过 PD HTTP API v2 访问，无需启动 TiKV 客户端运行时。

## 功能特性

- 在单核 `hio` 运行时下，连接、TLS 及 PD HTTP 请求均在当前核心上处理，各线程之间不共享状态。
- `clap_args` 负责命令行解析，并支持自动提供 `--version` / `--help`；每个子命令均有独立的帮助页面。
- `serde_nt` 用于读取 NestedText 配置；优先级固定为：命令行 > 环境变量 > `.nt` 文件 > 默认值。
- 身份验证支持明文、MD5 及 SCRAM-SHA-256（RFC 5802 / 7677）。
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` 与 `--no-tls` 用于控制传输安全；其中 `--no-tls` 的优先级最高。
- 结果统一以对齐表格、CSV 或 JSON 格式输出；在 JSON 中，整数、浮点数和布尔值保留其原生类型，其余所有值均以字符串形式输出。
- 当服务器返回 `42501` 时，进程将以非零退出码终止，并打印一条可操作的 HINT 提示。

## 构建与运行

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

您也可以直接运行：

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## 全局选项

| 选项 | 说明 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd 地址，默认 `127.0.0.1` |
| `--port <PORT>` | 端口，默认 `5432` |
| `--user <USER>` | 登录角色，可写成 `role@org` 形式 |
| `--password <PASSWORD>` | 密码；若未提供，则读取 `PGPASSWORD` |
| `--database <DATABASE>` | 目标数据库 |
| `--org <ORG>` | 会话组织；其优先级高于 `role@org` 中的组织 |
| `--keyspace-prefix <PREFIX>` | API v2 键空间前缀，默认 `anydb` |
| `--pd <PD>` | PD HTTP 地址，默认 `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | 强制使用明文传输，忽略 `sslmode` |
| `--format <FORMAT>` | `table`、`json`、`csv`；默认 `table` |
| `--config <PATH>` | 读取 `.nt` 配置文件 |

显式提供的 `--keyspace-prefix` 会作为 `keyspace` 启动参数传递给 anydbd，同时供 `keyspace` / `doctor` 子命令用于访问 PD API v2。

登录路由与 `pg/server` 保持一致：

1. `--org` 通过 `org` 启动参数及 `options=-c org=...` 传递。
2. `--user role@org` 将复合角色名直接传递给服务器进行解析。
3. TLS SNI 使用 `--host`；当证书覆盖 `<org>.domain` 约定时，服务器会从最左侧标签解析出 org。

## 配置文件

NestedText 配置示例：

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` 仅在 `org create` / `org set-timeout` 中未显式指定超时参数时，才作为 `statement_timeout` 的后备值。CLI 未设置全局硬性上限；实际生效的限制是 org、数据库、角色和会话各层级中最小的非零值。

## 子命令

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` 可重复使用。在交互式模式下，语句以 `;` 结尾，`\q`、`quit` 或 `exit` 可结束会话。`RowDescription` 和 `DataRow` 由协议层直接解析；表格模式会收集行以计算列宽；CSV / JSON 格式同样受支持。

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` 默认仅执行加载操作；若 keyspace 不存在，可添加 `--auto-create` 以发出 `POST /pd/api/v2/keyspaces` 请求。当状态非 `ENABLED` 时，`state` 会返回非零退出码。

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` 会在当前会话中执行 `SET anydb.org`，但该设置在进程退出后不会保留；后续命令应显式传递 `--org acme`。

超时参数支持 `ms`、`s`、`m`、`h` 和 `d` 后缀，生成 `CREATE ORG ... WITH (...)` 或 `ALTER ORG ... SET (...)`。

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

当 `SET` 超过当前组织上限，或将组织内部上限设为 `0` 时，服务器返回 `42501`；CLI 会原样显示该错误，并建议降低数值或联系 `OrgAdmin`。`RESET` 会使子层重新继承组织上限。

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

角色存储在 `SYS_META_ROLE`（物理表 14）中，并按组织隔离；名称相同的角色在其他组织中不可见。`--conn-limit` 和超时上限同样受组织上限约束。

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` 通过 `ORDER BY <pk>`（即 `WHERE (pk...) > (last_pk...)`）执行键集分页，以 O(1) 内存逐行流式计算 256 位确定性 XOF 哈希（`ihash`）。每个区块比较行数与哈希值；首次发现差异时，输出已验证的行数并返回非零退出码。`--sslmode` / `--no-tls` 会同时应用于两端。

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

对 `pg_stat_org_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly` 和 `pg_billing_usage_daily` 的只读查询。当全局格式为 `table` 时，`export` 会自动回退为 CSV；使用 `--format json` 可导出为 JSON。

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

依次检查 PD 版本、API v2 键空间状态、Region 数量、Store 列表（如果 PD 提供了 `slow_score`，则一并检查），以及 PostgreSQL 端口的明文连接和 `SSLRequest` 响应。当 PD、TiKV（Region 数量或 Store 状态）或 PostgreSQL 探测失败，或键空间缺失/禁用、Store 离线/被墓碑化、`slow_score` 超过 1 时，程序将返回非零退出码；但完整的诊断输出仍会生成。

## TLS 相关说明

- `disable`：仅发送明文 `StartupMessage`。
- `allow`：先发送明文 `StartupMessage`；若服务器拒绝（例如返回 `28000`），则重新连接并通过 `SSLRequest` 升级到 TLS。与 libpq 行为一致。
- `prefer`：先发送 `SSLRequest`；若服务器接受则升级到 TLS，若被拒绝或握手失败则回退到明文连接。
- `require`：必须升级 TLS，但不验证证书（与 libpq 语义一致）。
- `verify-ca`：验证证书链，但不验证主机名；`verify-full`：同时验证证书链和主机名。首先从 `SSL_CERT_FILE` 读取根证书；若未找到，则依次尝试常见的系统证书包（Debian、RHEL、Alpine 及其他路径），最终回退到 `SSL_CERT_DIR` 目录。

## 已知限制

- `repl slot-status` 输出的是 `pg_replication_slots` 中的原始 LSN；`pgoutput` 和 TiKV `ResolvedTs` 的端到端延迟需要直接连接到 TiKV/CDC 运行时，而本 CLI 并未建立此类连接。
- `doctor` 会报告 PD、键空间、Region 总数、Store 健康状况（包括 PD 提供的 `slow_score`）以及 PG 端口可达性；表级 Region 分布和热点检测需要额外的 PD 统计接口。

## 测试

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

测试覆盖范围：

- `clap_args` 解析、`serde_nt` 配置优先级、`--sslmode` / `--no-tls` 以及 `role@org` 目标格式。
- SQL 生成、时长解析、JSON/CSV 格式化和哈希分块逻辑。
- 基于 `pg/net` 监听器构建的轻量级 PG Wire 模拟响应器：支持明文和 SCRAM-SHA-256 认证、`shell -c`、`billing current`、`org create` DDL 透传验证以及 `42501` 透传。
- `sslmode=allow` 在明文连接因 `28000` 错误被拒绝后会重新连接并升级到 TLS；即使发生 `hash_page` 错误，连接仍可复用。
- 模拟 PD 和 PG 端点，以验证当 Store 离线或过载、缺少 Region 计数，或所需的 TLS 被拒绝时，`doctor` 是否返回非零退出码。
