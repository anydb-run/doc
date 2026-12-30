# 在 AnyDB 使用 Valkey

SQL 节点可以同时提供 PG 和 Valkey 服务。管理员通过 PG 管理租户资源，应用通过 RESP 读写键值。数据沿用 AnyDB 的键值存储和事务。

## 开通与授权

在 SQL 节点的配置目录增加 `valkey.nt`。运维部署配置会默认生成该文件并启用监听。监听复用节点证书支持 TLS，`plain_listen` 指定明文监听地址，`tls_listen` 指定 TLS 监听地址。节点或 `valkey.nt` 的 `tls_mode` 取 `disabled`、`allow` 或 `require`；配置 `tls_listen` 时须为 `allow` 或 `require` 并具备证书与私钥，且支持通过 `valkey.nt` 的 `tls` 子段覆盖。租户侧另以布尔项 `require_tls` 提出加密要求。两者在要求加密时均会拒绝明文认证。

```yaml
enabled: true
plain_listen: 127.0.0.1:6379
tls_listen: 127.0.0.1:6380
```

直接启用上述示例中的 `tls_listen` 需满足前置条件：`tls.mode` 为 `allow` 或 `require`，并具备有效的 `tls.cert` 与 `tls.key`，否则启动会报错。

租户管理员运行 `SELECT anydb.valkey_enable()`，返回默认资源的 `resource_id`。重复开通返回已有资源。开通不会自动授予键访问权。

假设主体编号为 42、资源编号为 101。管理员可以把主体限制在逻辑库 0 的 `team:` 前缀下。

```sql
SELECT anydb.valkey_acl_set(42::bigint, 0, 'team:', 7::bigint);
SELECT * FROM anydb.valkey_acl;
```

权限位为读 1、写 2、脚本 4，按位组合。再次设置会替换该主体在此资源下的授权。实际权限取角色、令牌与授权的交集。调用 `anydb.valkey_acl_rm(42::bigint)` 撤销。

主体可通过 PG 为自己签发限定资源的令牌。示例中的引擎掩码 8 只允许 Valkey。生产环境应设置令牌到期时间，并安全保存返回的令牌。

```sql
SELECT anydb.token_new('valkey', 8::bigint, 7::bigint, 101::bigint, NULL::bigint);
```

在已保护的连接中执行以下命令，将占位符替换为令牌。也可使用 `HELLO 3 AUTH` 协商 RESP3。

```text
AUTH 101 <token>
SET team:x 41
EVAL "return redis.call('INCR', KEYS[1])" 1 team:x
GET team:x
```

连接会在处理新一批请求时检查权限缓存，距上次验证满 15 秒才重新校验。撤销、切换副本与令牌到期对已有连接可能延迟生效。重新认证失败会清除原身份。

## 命令与事务

支持字符串点读、批量读写、整数增减、删除和过期时间等操作。普通 `GET` 直接点读，覆盖式 `SET` 不读取旧值。条件写和保留过期时间需要读取旧值。

`EVAL`、`EVALSHA` 及其只读形式复用一笔事务。脚本内的每次键操作都检查库、前缀和读写权限。未处理的脚本错误会回滚整笔事务。`SCRIPT LOAD`、`EXISTS` 和 `FLUSH` 的缓存范围为当前连接。

## 接收上游复制

仅在负责同步的节点配置允许连接的上游。以下示例允许租户 1 从指定地址拉取数据。

```yaml
replica_source_li:
  - 1@127.0.0.1:6380
```

租户管理员再通过 PG 绑定同一地址。控制表只读，不能直接增删改。

```sql
SELECT anydb.valkey_replica_set('127.0.0.1', 6380);
SELECT * FROM anydb.valkey_replica;
```

当前节点配置支持无需认证的上游。首个完整快照发布前，新连接无法读取副本。支持字符串及 Hash、List、Set、ZSet 集合类型的全量快照与增量回放；遇到暂不支持的项（如带字段过期的 HASH_2、Stream）或不支持的增量命令会明确拒绝并停止同步，保留最后已提交位置。副本拒绝客户端写入。

调用 `anydb.valkey_replica_rm()` 后切回原本的本地数据，副本数据不会提升为主库。副本快照代次具备生命周期（Visible、Staging、Retired、Reclaiming），引擎库提供基于读者与暂存租约的有界分批回收接口（`reclaim_generation`、`reclaim_generations`），服务端暂未内置后台定时调度循环。

## 用量口径

按租户、资源、主体和小时累计，沿用 PG 的批量写入和小时汇总。

- `in_byte` 记录解析完成的客户端请求字节。
- `out_byte` 记录编码完成的响应字节，包含错误回复。断开连接时，已编码的字节可能没有全部发出。
- `lua_cpu_ns` 记录脚本编译和执行期间的线程 CPU 纳秒。挂起等待存储的时间、普通命令和缓存查询不计入。

收发量包含 RESP 帧头，不重复计算半包、脚本内部调用、复制和认证交互。跨小时的流水线按批次开始时间归属。进程异常退出可能丢失尚未写入的增量。价格换算留给结算端。

## 计量开销对照

对照构建启用 `no-metering` 特性，只关闭计量记录、交接和脚本 CPU 采样，命令行为与数据路径不变。使用同一压测程序固定数据集、会话数和流水线深度，分别运行点读、覆盖写、批量命令、脚本和多租户写入，并覆盖定时交接、队列满与跨小时结算。

```bash
cargo run --release -p anydb_valkey_engine --example meter_bench -- --out meter-on.json
cargo run --release -p anydb_valkey_engine --features no-metering --example meter_bench -- --out meter-off.json
```

原始数据保留每次重复的每秒请求数、`P50`、`P99`、峰值内存、存储读写次数和后台批次数，并单独汇总重复之间的调度噪声。普通命令不采样线程 CPU，重复热键不增加前台存储访问。

## 运行示例

在内存存储中运行示例，验证脚本返回值和外层请求的收发字节。示例直接构造已认证会话，实际连接由监听器验证身份。

```bash
cd db/valkey
cargo run --example pipeline
```
