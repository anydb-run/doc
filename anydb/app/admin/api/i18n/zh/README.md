# AnyDB 组织管理接口

通过 [hivk](https://docs.rs/hivk/) 连接管理库和计费库。平台配置计算组，组织管理员给数据库用户分组，财务程序只读本组织的用量。

连接配置直接使用 `hivk::Conf`。Linux 默认启用 `io_uring`。如需由应用选择后端，关闭本库的默认特性，并在应用中启用所需的 [hio](https://docs.rs/hio/) 后端。

这里的组织号来自当前 AnyDB 来源。软件厂商的下游站点可独立分配本地组织号，后台须根据开通回执核对两者。站内用户可加入多个组织，项目属于组织，数据库属于项目。项目成员通过应用后台查询获授权的项目，不持有组织级密码。

## 复用连接

每个地址和账号建立一个 `hivk::Client`。`anydb_admin::connect` 使用密码登录到库 0。已有连接直接引入对应接口，无需再建连接、重复认证或切库。不同权限使用独立连接。

- `AdminExt` 轮换密码，用 `client.org(id)` 取得组织视图。改密时断开该账号已有会话。
- `GroupExt` 配置计算组与授权，按用户读取单次 CPU 时限。
- `DirectoryExt` 在专用系统库登记组织、预留库名、创建 PostgreSQL 或 Valkey 数据库和回查申请。
- `usage::UsageExt` 发布和查询用量。`client.reader(id)` 用标准命令读取指定组织，服务端仍校验键权限。专用计费库的 `client.read_usage(query)` 直接从登录账号取得组织号。

## 用 valkey-cli 管理

下例假设本机分别在 6380 和 6381 部署了独立的 AnyDB 系统库和计费库。密码从环境变量传入。远程访问应启用 TLS。

系统库设置 `ANYDB_VALKEY_PLANE=sys`。只有默认系统组织使用密码登录的 `default` 管理员可在库 0 执行目录操作。来源号由受信任的平台从站点登记信息取得，不接受终端用户指定。下面将来源 17 的本地组织 42 绑定到一个 AnyDB 组织。

```sh
VALKEYCLI_AUTH="$SYS_PASSWORD" valkey-cli -p 6380 ANYDB.ORG.ENSURE 17 42
VALKEYCLI_AUTH="$SYS_PASSWORD" valkey-cli -p 6380 ANYDB.ORG.LOOKUP 17 42
```

`ENSURE` 原子写入组织、名称索引和外部绑定，返回十进制组织号。重试复用原编号。不同来源可有相同的本地组织号。`LOOKUP` 未命中返回空。创建组织不会自动建库、分配登录或开通计费账号。

### 预留库名

平台为每次申请保存一个非零请求号。下例用请求号 7 为已绑定的组织预留 PostgreSQL 库名 `orders`。

```sh
VALKEYCLI_AUTH="$SYS_PASSWORD" valkey-cli -p 6380 ANYDB.DB.RESERVE 17 42 7 pg orders
VALKEYCLI_AUTH="$SYS_PASSWORD" valkey-cli -p 6380 ANYDB.DB.LOOKUP 17 42 7
```

Rust 端复用同一连接调用 `client.reserve_db(17, 42, 7, "pg", "orders").await` 和 `client.lookup_reservation(17, 42, 7).await`。返回组织号、预留令牌、引擎和库名。已绑定组织查不到请求时返回空。

- 响应丢失时沿用原请求号。相同来源、绑定和请求号只能对应同一组参数，改参数会收到 `REQUESTCONFLICT`。
- 同一组织、同一引擎内的名称冲突返回 `NAMEINUSE`。`pg` 和 `valkey` 可以同名。库名分别最多 63 和 128 个 UTF-8 字节，不允许空名、首尾空白或控制字符。
- 预留仅占用目录中的名称。当前没有释放接口。请勿把令牌当作库号用于登录、项目交付或计费。

### 创建 PostgreSQL 数据库

系统库进程同时启用 PostgreSQL 后，平台使用同一条管理连接调用 `client.create_db(DbRequest { source: 17, binding: 42, ticket: 7, engine: "pg", name: "orders" }, verifier).await`。可直接创建，也可沿用已预留的申请。客户端保管密码，只上传 SCRAM-SHA-256 校验串。

```sh
printf '%s' "$SCRAM_VERIFIER" | VALKEYCLI_AUTH="$SYS_PASSWORD" valkey-cli -p 6380 -x ANYDB.DB.CREATE 17 42 7 pg orders
```

核对回执中的来源、绑定、请求号和库名。使用回执的 `login@org_name` 和原密码连接指定库。默认登录可在本库建模式和对象。断线后用同一请求号和同一校验串重试，已停用的登录不会被恢复。

### 创建 Valkey 数据库

平台在系统库开通具名库。业务应用用回执中的专属登录连接业务端口，初始选中逻辑库 0。不同具名库可以各自使用 `SELECT 7`，键和脚本互不共享。

```rust
let verifier = valkey_verifier(password.as_bytes())?;
let receipt = client.create_db(request, verifier.as_bytes()).await?;
if receipt.org != org {
  return Err(Error::Order);
}
let db = receipt.connect_valkey(business, password.as_bytes()).await?;
db.select_db(7).await?;
```

[完整示例](https://atomgit.com/anydb/anydb/blob/main/app/admin/api/examples/create_valkey.rs) 使用 `SYS_PASSWORD` 和 `DB_PASSWORD`。同一申请重试须保留请求号和校验串。校验串为密码的 SHA-256 小写十六进制文本，不加 `#`。命令行可用标准输入传入，避免放进进程参数。

```sh
printf '%s' "$DB_PASSWORD" | openssl dgst -sha256 -binary | xxd -p -c 32 | tr -d '\n' |
  VALKEYCLI_AUTH="$SYS_PASSWORD" valkey-cli -p 6380 -x ANYDB.DB.CREATE 17 42 8 valkey orders
VALKEYCLI_AUTH="$DB_PASSWORD" valkey-cli -p 6379 --user "$LOGIN@$ORG_NAME" -n 7 PING
```

其中 `LOGIN` 和 `ORG_NAME` 取自开库回执。计费用回执里的库号，逻辑库编号只在连接内选择。

### 只读查询用量

计费库设置 `ANYDB_VALKEY_PLANE=usage`。以下示例假设上游返回的组织号为 81。平台先用 `set_reader_password` 开通 `reader-81`。只读账号可以查本组织数据库的整库或单用户快照。分页使用标准 `HSCAN`，首次传 0，随后传返回的游标，直到它回到 0。

```sh
export VALKEYCLI_AUTH="$READER_PASSWORD"
valkey-cli -p 6381 --user reader-81 ANYDB.USAGE.DB 202612 pg 1
valkey-cli -p 6381 --user reader-81 ANYDB.USAGE.USER 202612 pg 1 7
valkey-cli -p 6381 --user reader-81 HSCAN usage:81:202612 0
unset VALKEYCLI_AUTH
```

这些命令读取已发布的累计快照。自动从引擎明细发布仍待接通。普通 Valkey 也可通过 `HGET usage:81:202612 pg:1` 和 `HGET usage:81:202612:user:7 pg:1` 读取同一数据格式。原生命令只在对应的 AnyDB 专用部署可用。

测试使用 `valkey-cli`，可用 `VALKEY_CLI` 指定可执行文件。运行 `./app/admin/test.sh --policy` 还需要 `valkey-server`，可用 `VALKEY_SERVER` 指定。脚本用临时套接字验证分组、越权拒绝和工作核缓存刷新。

## 分配专用 Valkey 逻辑库

后台通过 `provision::Pool::connect(conf, user, password, key, last_db)` 连接支持按库授权的专用实例。管理员凭据与随机生成的 32 字节密钥独立保管。关闭匿名访问，保留库 0 存放分配目录，独占从 1 到 `last_db` 的空库。禁止和管理、计费、站点实例混用。

- 从可信目录组装 `Order`。部署号在池内唯一。部署、实例、上游组织、站点与票号共同确定一次申请，重试时项目和库名也必须相同。清空重建站点后更换部署号。
- `pool.reserve(order).await` 原子登记库号，检查占用情况。尚未启用时不授予访问权限。调用方在本站复核成员权限并持久化项目绑定。
- `pool.activate(order, db).await` 创建仅能访问指定库的登录。重试时检查目录、密码摘要、可选库号、命令和附加权限，再实测登录。已有启用记录却找不到账号时拒绝恢复。后台交付前再次核验授权，禁止记录或公开返回 `Login`。
- 账号只允许基础键值、哈希、计数与过期操作。禁止脚本和管理命令。该接口分配逻辑库，创建引擎组织和发布用量需另行接入。

本实现不回收库号，也不会自动保存访问控制文件。部署方需验证目录、账号、业务数据和密钥的一致恢复。访问规则由本服务独占维护。禁止其他程序同时修改账号。参见[开库与隔离测试](https://atomgit.com/anydb/anydb/blob/main/app/admin/api/tests/valkey.rs)。

在 AnyDB 根目录构建 `cargo build -p anydb_srv --bin anydbd`，再运行 `./app/admin/test.sh --tikv`。可用 `ANYDBD_BIN` 指定程序路径。

默认使用本地镜像 `anydb/pd:latest`、`anydb/tikv:latest` 和相邻的 `../docker` 配置目录。可用 `ANYDB_DOCKER_DIR` 指定目录。测试占用本机回环端口 42379 和 42160。数据只存在临时容器内，退出时删除本次容器。开发环境的 `docker/data` 不参与测试。

如需复用外部测试集群，设置 `ANYDB_TEST_PD`。这种方式会保留测试键空间，请只指定可丢弃的集群。

脚本并发启动独立键空间，验证系统库的组织绑定、同请求并发预留与回查，以及专用池的逻辑库分配、受限登录和计费读写权限。写入后终止计算进程，在同一键空间启动新进程，先用原凭据读取原值并检查跨库拒绝，再重试开库。测试结束会关闭计算进程。该用例不覆盖存储节点故障或自动采集用量。

## 查看本组织每个数据库的用量

按 UTC 自然月读取。下例用环境变量提供只读密码，列出组织 42 在 2026 年 12 月已登记的数据库。

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, 42, password.as_bytes()).await?;

  let scope = Scope {
    month: 202612,
    user: None,
  };
  let mut cursor = 0;
  loop {
    let (next, page) = org.usage_page(scope, cursor).await?;
    for (db, usage) in page {
      writeln!(stdout(), "{db} {usage:?}")?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  Ok(())
}
```

- `usage_page` 从游标 0 开始，返回下个游标和本页数据。字段为引擎与库号，例如 `pg:1` 和 `valkey:1`。遍历期间字段可能重复，按字段去重，禁止直接累加分页结果出账。
- 用 `let query = scope.query("pg", 1);` 指定引擎和库号。调用 `org.usage(query).await?` 点查单库。`Scope.user` 填 `Some(7)` 可查看已发布的用户 7 明细。库未登记时返回 `None`，已登记但待同步时返回的 `Database.usage` 为 `None`。
- 同一月份、同一用户范围使用 `org.database_li(scope, &[("pg", 1), ("valkey", 2)]).await?`。每批只发送一次 `HMGET`。缺项保留原位置，跨批汇总前核对截至时间。已有计费只读账号需重新配置限定本组织的 `HMGET` 权限。
- `org.usage_li([query, scope.query("valkey", 1)]).await?` 批量点查，也可传入生成查询的迭代器。读取器按 `BATCH` 分批发送，结果按输入顺序排列，保留重复项和未登记库的空位。

### 快照字段

- `as_of_ms: u64` 是截至时间，按 Unix 毫秒记录。
- `cpu_us: u128` 是当月累计 CPU 微秒数，排除网络等待。单次请求的计算组时限仍用毫秒。
- `storage_byte: u64` 是当前逻辑字节数。删除数据后可以减少。
- `storage_byte_day: u128` 是当月累计字节·天。1 GB 数据保留 12 小时会增加 500,000,000 字节·天。计量后台按实际占用时间累计，不能据月末容量倒推。

## 平台发布快照

`Usage::from_cumulative(as_of_ms, cpu_ns, storage_byte, byte_ms)` 接收当月累计的 CPU 纳秒、当前字节数和累计字节毫秒，换算为完整微秒和字节·天。采集端保留高精度累计值，避免按请求或采样间隔截断。每个独立计数器到月底的尾差小于 1 微秒和 1 字节·天。

共享库按用户换算，包含未归属项。调用方确认名单完整且已去重，传给 `Usage::from_shares(&shares)` 得到整库读数。空列表、不同时间、零时间或求和溢出会返回错误。请勿再用未换算的总量独立取整。

后台使用独立发布账号，通过 `usage::UsageExt` 写入快照，且只能操作计费库的 `usage:*`。所需命令为 `HGET`、`HSET`、`HSETNX`、`EVAL` 和 `EVALSHA`。账号配置权单独授予运维程序。

`publisher.publish_usage(42, scope.query("pg", 1), &row).await?` 接收单库累计值。`Database { name, usage: None }` 仅登记缺失库，不能覆盖已有用量。随后传入 `Some(Usage { ... })` 发布实测值。

同一字段只接受更新的截至时间，旧快照和相同内容重试返回 `false`，同一时刻的内容冲突会报错。累计 CPU 时间或存储用量下降、已有快照无法解码时拒绝发布。整库用量与同一批用户明细只计费一次。

后台用 Rust 校验整数，通过 Lua 原子比较原始内容再替换，避免大整数丢失精度。该过程只在后台执行。客户关系与价格由 [base0](https://atomgit.com/net3/base0) 的站点服务负责，业务查询不访问计费库。

## 服务读取组限时

平台用 `AdminExt::set_policy_password` 配置独立的只读账号。服务用 `connect_policy` 连接本机套接字，远程程序用 `connect(conf, "policy", password)`。

`cpu_ms(Some((42, 7)))` 用一次只读脚本取组织 42 授权与用户 7 选择的交集，并返回其中最大的单次 CPU 毫秒数。交集为空或调用 `cpu_ms(None)` 时读取免费组。缺失配置、无效时限和连接失败都会报错。该账号不能修改分组或读取用量。

## 管理组

- 用 `anydb_admin::connect` 连接管理库。`init` 补齐初始组，`set_group` 修改每次请求的毫秒数。`grant_group` 和 `revoke_group` 开通或暂停某组织可分配的组。
- `set_org_password` 在管理库配置分组账号，`set_reader_password` 在计费库配置只读账号。两个连接分别传入 `hivk::Conf` 和非空密码。远程连接应配置 `Conf::tls`。使用访问控制文件的部署需在账号变更后持久化权限。
- `Org::connect` 连接管理库，`group_li` 列出可分配组，`add_user_group` 和 `remove_user_group` 改变选择。`user_group_li` 取选择和授权的交集。`user_cpu_ms` 取有效组最大值，无有效组回落到免费组。仅在登录或策略刷新时查询。
- 调用方要先校验组织、用户及数据库编号。管理账号不可交给普通登录用户，下游客户不能持有厂商的全组织只读密码。

平台初始化时可用标准命令补齐缺失的组，再向组织授权。下例分别使用管理账号和组织账号。撤销授权用 `SREM cpu:org:81 paid`，移出用户用 `SREM cpu:user:81:7 paid`。

```sh
export VALKEYCLI_AUTH="$SYS_PASSWORD"
valkey-cli -p 6380 HSETNX cpu:group free 1000
valkey-cli -p 6380 HSETNX cpu:group paid 30000
valkey-cli -p 6380 SADD cpu:org:81 paid
export VALKEYCLI_AUTH="$ORG_PASSWORD"
valkey-cli -p 6380 --user org-81 SADD cpu:user:81:7 paid
valkey-cli -p 6380 --user org-81 SINTER cpu:org:81 cpu:user:81:7
unset VALKEYCLI_AUTH
```
