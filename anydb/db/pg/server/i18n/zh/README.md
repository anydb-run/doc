# anydb_pg_server

anydb 的 PostgreSQL 19 会话状态机：认证登录、SQL 与复制协议分流、五类超时、空闲连接停放。

## 解决什么问题

`pg/net` 只负责收发字节与 TLS 握手，引擎只暴露 SQL 与复制接口，两者之间还差一层协议状态机。本 crate 补齐这层：它把 `StartupMessage` 解析成登录请求，经组织路由完成 SCRAM-SHA-256 认证，再把后续报文按语法分派给 `SqlSessionSpi` 或 `ReplHandlerSpi`。

会话始终留在接受连接的那个 `hio` 核上。运行期没有跨核锁、原子量或共享会话状态；空闲连接连任务与定时器都不保留。

## 架构

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> 组织、数据库、角色元数据
      |
      +-- SqlSessionSpi      简单查询、扩展查询、执行与回滚
      +-- ReplHandlerSpi     replication=database 命令与 CopyBoth 流
```

`Server<S, R, A>` 对三个 SPI 泛型：`S` 执行 SQL，`R` 处理复制，`A` 解析登录元数据并校验连接配额。另由 `SessionOpenSpi` 在认证成功后创建 `S` 与 `R` 实例。

`Server::stat()` 返回本核的 `ServerStat`，其中 `active()` 是注册中的会话数，`idle()` 是停放连接数；两者都是 `Cell` 计数，同一 reactor 上的管理端可直接读取。

## 优雅停机

`stop` 命中后接受任务退出，`Server::run` 依次：

1. 取出空闲表中的每个连接，发送 `FATAL 57P01`（`terminating connection due to administrator command`）后关闭并释放槽位；
2. 在 `ServerCfg::shutdown_grace`（默认 30 秒）内等待活跃会话完成；
3. 超时后对仍注册的会话调用 `CancelRegistry::abort_all`，让执行器回滚；
4. 会话在两帧之间等待时也会监听中止令牌，因此停机或取消能唤醒读取并先回滚；仍阻塞的会话再由任务句柄取消，确保停机不会无限等待。

## 使用

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// 每个核构造一次；CancelCfg 可选，用于跨核 CancelRequest。
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener 由调用方用 net 配置绑定，见 examples 与集成测试。
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` 把 `Disabled` 变成“无证书、`SSLRequest` 回 `N`”，把 `Require` 的拒绝延后到启动包阶段，从而能向客户端返回 `28000` 而不是直接断开。

## 启动与登录

`StartupMessage` 支持 `user`、`database`、`options`、`org` 与 `replication=database`。

PostgreSQL 客户端连接默认关闭外键检查。用 `options='-c anydb.foreign_key_checks=on'` 为当前连接开启，也支持 `-canydb.foreign_key_checks=on`。只接受 `on` 和 `off`，缺值或值无效时拒绝登录并返回 `22023`。

可用 `SHOW anydb.foreign_key_checks` 查看设置。空闲连接恢复、执行 `RESET ALL` 或 `DISCARD ALL` 后沿用原值。对该参数单独执行 `SET`、`RESET` 或 `set_config()` 返回 `55P02`。更改设置需要重新连接。

主版本必须为 3；次版本高于 3.2 时回落到 3.2，并先发送 `NegotiateProtocolVersion`。以 `_pq_.` 开头的未知启动参数同样通过该消息回报，客户端据此判断哪些协议扩展未被接受。

组织来源按优先级解析：

1. TLS SNI 的 `<org>.domain`；
2. `options -c org=...` 或 `-c anydb.org=...`；
3. 复合角色名 `<role>@<org>`；
4. 单组织或嵌入式部署配置的默认组织。

`EngineAuthSpi` 按 `(org_id, name)` 返回组织隔离的角色、数据库与超时上限；随后校验 `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`，超额返回 `53300`。

认证固定使用 SCRAM-SHA-256，校验子来自角色的 `OrgRole.credential`。角色的 `rolvaliduntil`（`OrgRole.valid_until_us`）已过期时同样以 `28P01` 拒绝，客户端无法据此区分密码错误与凭据过期。成功后按 PG 19 顺序发送 `server_version=19.0`、`server_version_num=190000`、编码、`DateStyle`、`TimeZone`、`integer_datetimes`、`standard_conforming_strings` 与 `is_superuser`，再发 `BackendKeyData` 与首个 `ReadyForQuery`。

`SessionIdentity` 在认证时一次写入，并以 `Rc<SessionIdentity>` 在活动会话与停放会话之间共享；其中的数据库名是裸名，与目录里的 `pg_database.datname` 一致。

连接停放时保留登录角色的 OID。`pg_stat_activity.usesysid` 对应登录时的 `pg_roles.oid`，切换角色后仍可按原账号定位连接。管理员调用 `pg_terminate_backend(pid)` 会唤醒并关闭停放的连接。

## 查询协议

简单查询按顶层分号拆分，拆分使用 `anydb_parser` 的词法器，因此引号、美元引用、注释与转义字符串里的分号不会误拆。单条出错即停止后续语句。

扩展查询支持 `Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Flush` 与 `Sync`。出错后忽略报文直到 `Sync`。

简单查询先发送列描述再发送数据行，扩展查询的 `Execute` 省略列描述。若结果还有后续行，暂停的游标返回 `PortalSuspended`，正常结束则返回 `CommandComplete`。

`SET TRANSACTION SNAPSHOT '<id>'` 在事务块外返回 `25001`，在事务内交给执行器关联全集群快照。

## 复制分流

`replication=database` 连接不整条移交给复制层。每个简单查询片段都先判断是否为复制命令：`IDENTIFY_SYSTEM`、`CREATE_REPLICATION_SLOT`、`START_REPLICATION` 等进入 `ReplHandlerSpi`，其余仍然是 SQL。同一个连接可先后执行 `BEGIN`、`COPY ... TO STDOUT` 与 `START_REPLICATION`，适配 PG 19 的 `CreateSubscription` 与 tablesync。

`START_REPLICATION` 返回的流按 `CopyBothResponse`、`CopyData`、`CopyDone` 与 `CommandComplete` 编码，同时读取订阅端发来的 `StandbyStatusUpdate`。

## 超时

五个 GUC 都由 `EffectiveTimeout::resolve(session, org, database, role)` 计算，每层取最小非零值。`0` 只表示该层未设，不能关闭上层上限；没有全局运行期硬顶。

| GUC | SQLSTATE | 级别 |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR，仅在实际锁等待期间计时，与 statement 同时到期时优先 |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

超时、取消与断开都会先触发 `AbortToken`，再调用 `abort_and_rollback()` 释放悲观锁与未提交事务。

组织、数据库与角色的上限在登录时写入不可变 `SessionIdentity`；每次 `SET` 后按这些上限重新求解。已认证连接要感知事后下调的元数据上限，需要重新登录。

会话还暴露 `anydb.on_conflict_defer_autoid`（默认 `on`），由 `SET`、`SHOW`、`RESET` 直接回答。

## 空闲连接

会话在 `ReadyForQuery('I')` 且读写缓冲为空时脱水：

- socket 与紧凑的 `PgIdleSession` 一起停进 `anydb_net::IdleConnPool`；该结构上限 112 字节，认证信息用 `Rc<SessionIdentity>` 共享，不复制身份；
- 停放连接不保留执行器任务、定时器或活动取消注册，只在 `IdleCancel` 中保留中止源与定长密钥；
- `GucDelta` 与 `PrepTable` 用 `Box` 按需持有；深休眠时序列化为 `DehydratedOverlay`，恢复时再解码；
- 每秒一次粗扫描执行 `idle_session_timeout`，命中后重新取回连接并发送 `FATAL 57P05`；
- 连接再次可读时从空闲集合取回，重新打开执行器、恢复 GUC 与命名预备语句，然后继续处理报文。取回与关闭路径沿用监听器的 `StreamCfg`，不再退回到默认配置。

本地 socket 没有停放路径，因此 `ServerCfg.idle_park` 对它自动关闭，会话保持活跃。

## 取消

活跃连接在 `CancelRegistry` 里保存密钥的定长 MAC。协议 3.0 使用 4 字节密钥，协议 3.2 使用派生出的 16 字节密钥，校验全部为常数时间。

空闲连接不保留 `CancelRegistry` 项，只保留一个含中止源与定长密钥的停放项：`CancelRequest` 到达后按 `pid`、`conn_epoch` 与协议版本重新派生并比较。取消经 `CancelHub` 投递到连接所属核，唤醒等待中的语句；停放的连接在下一次扫描时收到 `57014` 并关闭。

## 传输安全

- `Disabled`：无证书，`SSLRequest` 回 `N`，接受明文。
- `Allow`：同一监听同时接受明文与 TLS，支持 PG 17 直接 TLS 的 `0x16` 起始与内核 TLS 卸载。
- `Require`：明文启动返回 `28000`；组织的 `require_tls` 也返回 `28000`。

SNI 由传输集成方在 `serve_conn` 时传入。`pg/net` 当前的监听器不暴露 SNI，生产入口使用默认组织或 `options`/复合角色名完成路由；测试直接传入 SNI 覆盖优先级。

## 测试

集成测试用真实回环 TCP 与 TLS 连接，并实现三个 SPI 的模拟执行器：

- 启动、参数突发、`user@org`、`options`、SNI、SCRAM 与 `28P01`；
- 多语句遇错停止、完整 `ErrorResponse` 字段、扩展查询 `'E'` 状态与 `Sync` 恢复、`PortalSuspended`；
- `replication=database` 同连接混合 SQL 与复制命令；
- 五个超时、组织上限与零值绕过、FATAL 关闭；
- `CancelRequest` 的活跃与停放两条路径、错误密钥、3.0 与 3.2；
- `IdleTcpSet` 停放/取回、GUC 与预备语句恢复、深休眠页序列化；
- TLS 升级、直接 TLS 与 `Disabled` 回 `N`。

运行：

```text
cargo nextest run -p anydb_pg_server
```
