# AnyDB 组织管理接口

复用 [hivk](https://docs.rs/hivk/) 的密码连接。平台管理组织、开库和分组。组织通过独立的只读凭据查有效组和每个数据库的用量。组织管理员可自主建库、管理本组织用户与数据库准入，金额查询尚未开放。

## 创建数据库

部署时分配来源号。来源内的绑定号对应一个业务组织。先调用 `ensure_org` 获取引擎组织号，保存后续回执时核对该编号。不要把站内组织号直接用于分组或查账。

以下示例在系统端口开库，用专属登录连接业务端口并选择逻辑库 7。运行前设置 `SYS_PASSWORD` 和 `DB_PASSWORD`。

```rust
use std::env;

use anydb_admin::{
  DbRequest, DirectoryExt, connect,
  error::{Error, Result},
  valkey_verifier,
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let sys_password = env::var("SYS_PASSWORD").map_err(|_| Error::Credential)?;
  let password = env::var("DB_PASSWORD").map_err(|_| Error::Credential)?;
  let mut sys = Conf::new();
  sys.addr("127.0.0.1", 6380);
  let client = connect(sys, "default", sys_password.as_bytes()).await?;
  let org = client.ensure_org(17, 42).await?;
  let request = DbRequest {
    source: 17,
    namespace: 0,
    binding: 42,
    ticket: 8,
    engine: "valkey",
    name: "orders",
  };
  let verifier = valkey_verifier(password.as_bytes())?;
  let receipt = client.create_db(request, verifier.as_bytes()).await?;
  if receipt.org != org {
    return Err(Error::Order);
  }
  let mut business = Conf::new();
  business.addr("127.0.0.1", 6379);
  let db = receipt
    .connect_valkey(business, password.as_bytes())
    .await?;
  db.select_db(7).await?;
  Ok(())
}
```

同一组织、命名空间和引擎内的展示名唯一。空间 0 为默认值。不同项目或用户可以分配不同空间，创建同名库。空间号不授予数据权限。

- 每次新建使用新票号。断线后以原参数和原校验串重试，服务端返回同一个库。使用 `get_org(17, 42)` 查询原组织号，使用 `get_db(17, 42, 0, 8)` 查询已发布的开通记录。回执只证明已经开通，再次交付前用原请求复核。查询不会创建、恢复组织或重发登录。
- PostgreSQL 提交 SCRAM 校验串。连接时使用回执的 `pg_database()` 取得物理名，用户名使用 `login@org_name`。名称和编号相同的其他登录不继承权限。
- 不把平台凭据交给业务用户。命令参数、返回值和部署方式见[管理协议](https://atomgit.com/anydb/anydb/tree/main/db/valkey/admin)。

## 停用与恢复

平台调用 `client.stop_org(17, 42).await?` 停用，调用 `client.resume_org(17, 42).await?` 恢复。只更新组织主记录。用户名、密码、计算组和引擎授权保持不变。恢复不会解禁原本停用的登录。

调用成功表示状态已提交。工作核收到变更通知后终止旧连接。不同节点之间可能有传播延迟。独立管理库和用量库的只读账号需另外撤权。

## 用户与授权

组织管理员用 `OrgUserExt` 管理本组织用户、登录角色绑定和数据库准入。组织号取自登录身份，不接受客户端传入；示例只调用管理视图，不访问物理键，也不按登录名自行解析组织。

```rust
use std::env;

use anydb_admin::{
  OrgUserExt, connect,
  error::{Error, Result},
  valkey_verifier,
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let admin_password = env::var("ORG_ADMIN_PASSWORD").map_err(|_| Error::Credential)?;
  let verifier_password = env::var("ROLE_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6380);
  let admin = connect(conf, "admin@org-1", admin_password.as_bytes()).await?;

  let user = admin.create_user("member", None).await?;
  admin.bind_user_role(user, "valkey", 200).await?;
  let verifier = valkey_verifier(verifier_password.as_bytes())?;
  admin
    .rotate_user_credential("valkey", 200, verifier.as_bytes())
    .await?;
  admin.grant_db(3, user).await?;

  let mut cursor = 0;
  loop {
    let (next, page) = admin.db_user_page(3, cursor).await?;
    for row in page {
      println!("{} {} {}", row.user, row.name, row.enabled);
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  let db_li = admin.user_db_li(user).await?;
  println!("{db_li:?}");

  admin.revoke_db(3, user).await?;
  admin.stop_user(user).await?;
  admin.resume_user(user).await?;
  Ok(())
}
```

- `create_user` 返回稳定的正整数用户号。同名同专属库重试返回同一用户号；`Some(db)` 表示该用户是此库的默认用户。`bind_user_role` 绑定已有登录角色，`rotate_user_credential` 替换校验串并使旧会话失效，`grant_db` 与 `revoke_db` 幂等更新数据库准入。
- `db_user_page` 读取 `db:<库号>:user` 视图，列出库授权用户；`user_db_page` 读取 `user:<用户号>:db` 视图，列出用户授权数据库。游标从 0 开始，返回 0 表示结束；`db_user_li` 与 `user_db_li` 汇总全部分页并按编号去重。库视图可能返回已停用库的空字段占位行，其 `status` 为 `Retired`。
- `org_user_page` 与 `org_db_page` 通过 `HSCAN user`、`HSCAN db` 分页读取当前认证组织的用户与数据库，`org_user_li` 与 `org_db_li` 汇总全部分页并按编号去重。游标绑定组织身份与视图名，篡改或跨组织游标会被拒绝；组织号始终来自已认证身份。
- 客户端在发送前校验正整数编号、引擎名 `pg`/`mariadb`/`oracle`/`valkey`（忽略大小写）和 1 到 1024 字节的校验串，失败返回 `Error::Id`、`Error::Engine`、`Error::Verifier` 或 `Error::UserName`；视图行字段或游标异常返回 `Error::Row`，同一编号分页内容变化返回 `Error::RowConflict`。
- 服务端拒绝通过 `Error::Valkey` 返回并保留错误码，例如 `NOPERM`、`NOUSER`、`USEREXISTS`、`BINDING`、`NOROLE`、`NODB`、`OWNED`、`RETIRED`、`NAMEINUSE` 与 `TRYAGAIN`。跨组织读取、最后管理员停用和停用组织操作会直接失败，调用方不得当作成功继续。

## 计算组

平台用 `GroupExt::init` 补齐初始配置。组 1 默认 1000 毫秒，组 2 默认 30000 毫秒。只统计语句或命令实际消耗的 CPU 时间。平台可直接在策略库执行以下命令。

```text
HSET group 2 30000
HGETALL group
SADD cpu:org:42 2
SADD cpu:user:42:7 2
```

`GroupExt` 提供 `set_group`、`grant_group`、`revoke_group`、`add_user_group` 和 `remove_user_group`。平台调用前先校验组织与用户归属。组名和价格由接入方维护。

平台用 `AdminExt::set_policy_password` 安装策略只读凭据。服务通过 `connect_policy(&socket, password)` 连接后调用 `cpu_ms(Some((42, 7)))`，按组织授权与用户选择的交集返回最大单次 CPU 上限，空交集使用默认组。策略账号只允许读取 `group`、`cpu:org:*`、`cpu:user:*` 并执行 `HGET`、`EVAL_RO`、`SINTER`，不能读取组织或用量视图，也不能改组或写入。组织侧分组管理使用已认证的组织管理身份调用 `ANYDB.GROUP.ADD`、`ANYDB.GROUP.REMOVE`，不直接授予物理策略键权限。各身份不可互换，凭据轮换会断开旧连接。

## 查看组织用量

用 `AdminExt::set_org_password(login, password)` 安装组织视图只读凭据。账号名由调用方给出，不包含也不解析组织号；组织号始终保存在服务端目录的角色与用户绑定中。下例读取 UTC 自然月的数据库清单，环境变量 `ANYDB_ORG_ID`、`ANYDB_ORG_LOGIN` 和 `ANYDB_READER_PASSWORD` 分别提供目录核实的组织号、登录名和只读密码。

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  OrgIdentity,
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let org_id = env::var("ANYDB_ORG_ID")
    .map_err(|_| Error::Id)?
    .parse::<u64>()
    .map_err(|_| Error::Id)?;
  let login = env::var("ANYDB_ORG_LOGIN").map_err(|_| Error::Credential)?;
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, OrgIdentity::new(org_id, login), password.as_bytes()).await?;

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

- `Reader::connect` 使用显式身份映射连接，并用管理视图 `HGET org <组织号>` 核对服务端认证身份。组织号错误、登录未绑定、平台或策略凭据、物理键及跨组织访问都会被拒绝。组织只读账号仅允许 `HGET`、`HMGET`、`HSCAN` 读取组织视图键 `org`、`db`、`user`、`db:<库号>:user`、`user:<用户号>:db`、`usage:<年月>`、`usage:<年月>:user:<用户号>`、`bill:<年月>`、`payment:<年月>`，不授予 `usage:<组织号>:<年月>` 等物理键范围。
- `scope.query("pg", 1)` 指定引擎和库号。用 `usage` 点查或 `usage_li` 批量读取。未登记返回空，已登记但未确认时 `Database.usage` 为空，两者均不同于用量为零。
- 设置 `Scope.user` 后可查用户明细。需要核对整库清单和确认时间时使用 `confirmed_user`。分页结果按引擎和库号去重，普通扫描不保证跨页快照一致。
- `as_of_ms` 是统计截止时间。`cpu_us` 是月累计 CPU 微秒数，排除网络等待。`storage_byte` 是当前逻辑容量，`storage_byte_day` 是月累计字节天数。整库和用户明细不能重复计费。

## 发布快照

后台使用独立身份调用 `UsageExt::publish_database`，提交可信回执、账期和按用户号排序的完整累计读数。先写变更明细，再确认整库。每库由一个发布者负责，失败后先重试同一批。当前容量允许下降，累计 CPU 与字节天数不能倒退。定价、货币转换和扣款由接入方处理。

## 验证管理接口

从 AnyDB 仓库根目录运行。基础测试只需 `valkey-server`，使用临时套接字，不占用 TCP 端口。带参数的测试还需要 `valkey-cli`。可通过 `VALKEY_SERVER` 和 `VALKEY_CLI` 指定路径。

- `./app/admin/test.sh` 检查分组、只读权限、用量快照与对账。
- `./app/admin/test.sh --policy` 只验证服务读取计算组策略。
- `./app/admin/test.sh --tikv` 只验证管理命令、开库与登录。
- `./app/admin/test.sh --ledger` 只验证从用量写入到只读查询的流程。

完整检查共用一次临时 TiKV 启动。先准备本地 Docker 镜像 `anydb/pd:latest` 与 `anydb/tikv:latest`，再运行以下命令。

```bash
cargo build -p anydb_srv --bin anydbd --all-features
./app/admin/test.sh --all
```

开库测试默认使用 `target/debug/anydbd`，也可设置 `ANYDBD_BIN`。临时集群退出后自动清理。设置 `ANYDB_TEST_PD` 会改用指定集群并保留写入的数据，只能指向测试环境。
