# AnyDB 组织管理界面

通过 [hivk](https://docs.rs/hivk/) 连接到管理和计费数据库。平台负责配置计算组；组织管理员将数据库用户分配到各个组，而财务程序仅能读取其所属组织的使用数据。

如需配置连接，请直接使用 `hivk::Conf`。在 Linux 上，`io_uring` 默认启用。若要让应用程序自行选择后端，请禁用本库的默认特性，并在应用程序中启用所需的 [hio](https://docs.rs/hio/) 后端。

此处的组织编号来自当前 AnyDB 数据源。软件供应商的下游站点可独立分配本地组织编号；后端必须将两个编号与激活收据进行交叉核对。站点用户可以加入多个组织；项目隶属于组织，数据库隶属于项目。项目成员通过 base0 查询其有权限访问的项目，且不持有组织级别的凭据。

## 查看本组织中各数据库的使用情况

数据按 UTC 日历月读取。以下示例通过环境变量提供只读密码，并列出 2026 年 12 月组织 42 中已注册的数据库。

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

- `usage_page` 从游标 0 开始，返回下一页游标以及当前页数据。字段为引擎和数据库 ID，例如 `pg:1` 和 `valkey:1`。迭代过程中字段可能会出现重复；应按字段去重，切勿直接对分页结果求和用于计费。
- 使用 `let query = scope.query("pg", 1);` 指定引擎和数据库编号。调用 `org.usage(query).await?` 可查询单个数据库。将 `Scope.user` 设置为 `Some(7)` 即可查看用户 7 的已发布详情。如果数据库未注册，则返回 `None`；如果已注册但仍在等待同步，则返回的 `Database.usage` 为 `None`。
- `org.usage_li([query, scope.query("valkey", 1)]).await?` 执行批量点查询；也可以传入一个生成查询的迭代器。读取器以 `BATCH` 为单位分发请求。结果按输入顺序返回，保留重复项以及未注册数据库的空槽位。
- `as_of_ms` 是数据截止时间，`cpu_ns` 是当前月的累计计算纳秒数，`storage_byte` 是当前逻辑字节数，`storage_byte_sec` 是当前月的累计字节秒数。存储量根据实际使用情况随时间累积；当前容量仅用于显示。CPU 仅接受执行时间；请勿将包含网络等待在内的端到端延迟视为 CPU 时间。

## 平台发布快照

后端使用一个专用账户连接到 `usage::Publisher`，该账户的权限仅限于计费数据库中的 `usage:*` 键。所需命令包括 `HGET`、`HSET`、`HSETNX`、`EVAL` 和 `EVALSHA`。账户配置权限由运维程序另行授予。

`publisher.publish(42, scope.query("pg", 1), &row).await?` 接受单个数据库的累计值。`Database { name, usage: None }` 仅注册缺失的数据库，不会覆盖现有的使用情况。之后，传入 `Some(Usage { ... })` 即可发布测量值。

对于同一字段，仅接受更新的 as-of 时间戳；陈旧快照或内容相同的重试操作将返回 `false`，而相同时间戳下的内容冲突则会引发错误。当累计 CPU 或字节秒数减少，或无法解码现有快照时，发布操作将被拒绝。删除操作可能导致当前容量下降。概览和用户详情是两种查询视角，不会重复计费。

后端在 Rust 中验证整数，并使用 Lua 原子地比较和替换原始内容，从而避免大整数出现精度丢失。此过程仅在后端执行。客户关系和定价由 [base0](https://atomgit.com/net3/base0) 中的站点服务处理；业务查询不会访问计费数据库。

## 服务读取组时间限制

平台通过 `Admin::set_policy_password` 配置一个专用的只读账户。服务使用 `PolicyReader::local` 通过本地套接字连接；其他程序可将连接配置传递给 `PolicyReader::connect`。

`cpu_ms(Some((42, 7)))` 使用一个只读脚本计算组织 42 的授权与用户 7 的选择之间的交集，并返回其中最大的单个 CPU 毫秒值。当交集为空或调用 `cpu_ms(None)` 时，将使用免费套餐。配置缺失、无效的时间限制以及连接失败均会引发错误。此账户无法修改分组或读取使用情况。

## 管理员分组

- 使用 `Admin::connect` 连接到管理员数据库。`init` 用于填充初始分组；`set_group` 用于调整每个请求的毫秒预算。`grant_group` 和 `revoke_group` 用于启用或暂停可分配给组织的分组。
- `set_org_password` 用于配置管理员数据库上的分组账户；`set_reader_password` 用于配置计费数据库上的只读账户。请分别为每个连接传入一个 `hivk::Conf` 和一个非空密码。远程连接应配置 `Conf::tls`。使用访问控制文件的部署必须在任何账户变更后持久化权限。
- `Org::connect` 用于连接到管理员数据库。`group_li` 列出可分配的分组；`add_user_group` 和 `remove_user_group` 用于修改选择。`user_group_li` 返回选择与授权之间的交集。`user_cpu_ms` 取活动分组中的最大值，若无活动分组则回退到免费分组。仅在登录或策略刷新时进行查询。
- 调用方必须先验证组织、用户和数据库标识符。管理员账户绝不能暴露给普通登录用户，下游客户也不得持有供应商的组织级只读密码。
