# AnyDB 组织管理接口

通过 [hivk](https://docs.rs/hivk/) 连接管理库和计费库。平台配置计算组，组织管理员给数据库用户分组，财务程序只读本组织的用量。

连接配置直接使用 `hivk::Conf`。Linux 默认启用 `io_uring`。如需由应用选择后端，关闭本库的默认特性，并在应用中启用所需的 [hio](https://docs.rs/hio/) 后端。

这里的组织号来自当前 AnyDB 来源。软件厂商的下游站点可独立分配本地组织号，后台须根据开通回执核对两者。站内用户可加入多个组织，项目属于组织，数据库属于项目。项目成员通过 base0 查询获授权的项目，不持有组织级密码。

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
- `org.usage_li([query, scope.query("valkey", 1)]).await?` 批量点查，也可传入生成查询的迭代器。读取器按 `BATCH` 分批发送，结果按输入顺序排列，保留重复项和未登记库的空位。

### 快照字段

- `as_of_ms: u64` 是截至时间，按 Unix 毫秒记录。
- `cpu_us: u128` 是当月累计 CPU 微秒数，排除网络等待。单次请求的计算组时限仍用毫秒。
- `storage_byte: u64` 是当前逻辑字节数。删除数据后可以减少。
- `storage_byte_day: u128` 是当月累计字节·天。1 GB 数据保留 12 小时会增加 500,000,000 字节·天。计量后台按实际占用时间累计，不能据月末容量倒推。

## 平台发布快照

`Usage::from_cumulative(as_of_ms, cpu_ns, storage_byte, byte_seconds)` 从当月累计值换算完整微秒和字节·天。采集端保留高精度累计值，避免按请求或采样间隔截断。每个独立计数器到月底的尾差小于 1 微秒和 1 字节·天。

共享库按用户换算，包含未归属项。调用方确认名单完整且已去重，传给 `Usage::from_shares(&shares)` 得到整库读数。空列表、不同时间、零时间或求和溢出会返回错误。请勿再用未换算的总量独立取整。

后台使用独立账号连接 `usage::Publisher`，且只能操作计费库的 `usage:*`。所需命令为 `HGET`、`HSET`、`HSETNX`、`EVAL` 和 `EVALSHA`。账号配置权单独授予运维程序。

`publisher.publish(42, scope.query("pg", 1), &row).await?` 接收单库累计值。`Database { name, usage: None }` 仅登记缺失库，不能覆盖已有用量。随后传入 `Some(Usage { ... })` 发布实测值。

同一字段只接受更新的截至时间，旧快照和相同内容重试返回 `false`，同一时刻的内容冲突会报错。累计 CPU 时间或存储用量下降、已有快照无法解码时拒绝发布。整库用量与同一批用户明细只计费一次。

后台用 Rust 校验整数，通过 Lua 原子比较原始内容再替换，避免大整数丢失精度。该过程只在后台执行。客户关系与价格由 [base0](https://atomgit.com/net3/base0) 的站点服务负责，业务查询不访问计费库。

## 服务读取组限时

平台用 `Admin::set_policy_password` 配置独立的只读账号。服务用 `PolicyReader::local` 连接本机套接字，其他程序可向 `PolicyReader::connect` 传入连接配置。

`cpu_ms(Some((42, 7)))` 用一次只读脚本取组织 42 授权与用户 7 选择的交集，并返回其中最大的单次 CPU 毫秒数。交集为空或调用 `cpu_ms(None)` 时读取免费组。缺失配置、无效时限和连接失败都会报错。该账号不能修改分组或读取用量。

## 管理组

- 用 `Admin::connect` 连接管理库。`init` 补齐初始组，`set_group` 修改每次请求的毫秒数。`grant_group` 和 `revoke_group` 开通或暂停某组织可分配的组。
- `set_org_password` 在管理库配置分组账号，`set_reader_password` 在计费库配置只读账号。两个连接分别传入 `hivk::Conf` 和非空密码。远程连接应配置 `Conf::tls`。使用访问控制文件的部署需在账号变更后持久化权限。
- `Org::connect` 连接管理库，`group_li` 列出可分配组，`add_user_group` 和 `remove_user_group` 改变选择。`user_group_li` 取选择和授权的交集。`user_cpu_ms` 取有效组最大值，无有效组回落到免费组。仅在登录或策略刷新时查询。
- 调用方要先校验组织、用户及数据库编号。管理账号不可交给普通登录用户，下游客户不能持有厂商的全组织只读密码。
