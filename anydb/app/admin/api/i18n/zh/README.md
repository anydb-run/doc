# AnyDB 组织管理接口

复用 [hivk](https://docs.rs/hivk/) 的密码连接。平台管理组织、开库和分组。组织通过独立的只读凭据查有效组、每个数据库的用量和金额。组织管理员可自主建库、管理本组织用户与数据库准入。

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

平台调用 `client.stop_org_account(17, 42, &identity).await?` 停用绑定组织，同时冻结对应管理账号并断开旧连接；调用 `client.resume_org_account(17, 42, &identity).await?` 恢复。停用只停访问，不停止数据库进程或删除数据；用户名、密码、计算组、引擎授权、历史账单和用量保持不变。恢复前重新核验组织为启用状态，只恢复因组织停用而冻结的账号，个人撤销或停用的账号保持禁用，不会批量解禁。冻结状态记录在管理库 `account:frozen` 哈希（登录名到组织号）；只有冻结操作实际禁用了启用账号时才写入，重复冻结保留标记。恢复只在该标记匹配当前组织号时启用账号并清除标记。组织号与停用结果不一致时返回 `Error::Org`，参数为零返回 `Error::Id`；重复停用、恢复和重试结果一致。

只更新目录时仍可调用 `stop_org`、`resume_org`；独立部署的管理库和用量库账号需随后用 `freeze_org_account`、`restore_org_account` 冻结或恢复。管理账号生命周期如下，开户、轮换、撤销和删除均按持久组织号与已绑定登录名操作，登录名不生成或解析组织号：

```rust
use anydb_admin::{AdminExt, OrgIdentity, error::Result};

async fn manage_account(admin: &hivk::Client) -> Result<()> {
  let identity = OrgIdentity::new(42, "tenant-reader");
  admin.open_org_account(&identity, b"first-password").await?;
  admin.rotate_org_account(&identity, b"second-password").await?;
  admin.revoke_org_account(&identity).await?;
  admin.delete_org_account(&identity).await?;
  Ok(())
}
```

- `open_org_account` 校验组织处于启用状态后安装只读视图权限和凭据、清除旧冻结标记，并断开同名旧会话；`rotate_org_account` 仅替换已存在账号的凭据并终止旧会话，冻结中的账号保持冻结和标记；`revoke_org_account` 清除凭据、权限和冻结标记并拒绝重连；`delete_org_account` 删除账号记录和冻结标记，保留 `usage`、`bill`、`payment` 历史记录。
- 组织停用时先用 `stop_org_account` 或 `stop_org` 加 `freeze_org_account` 冻结账号并断开旧连接。`restore_org_account` 和 `resume_org_account` 重新读取组织状态，只恢复 `account:frozen` 标记匹配当前组织号且保留凭据的账号；个人 `ACL SETUSER ... off` 禁用的账号、已撤销和已删除账号不会被恢复，开户、轮换和删除也不能让同名重建继承旧标记。保留的内置账号 `default`、`policy`、`platform`、`publisher`、`biller` 不能被覆盖或删除。
- 调用成功表示状态已提交。工作核收到变更通知后终止旧连接。不同节点之间可能有传播延迟。独立部署的管理库和用量库需调用上述生命周期方法冻结和断开旧连接。

## 用户与授权

组织管理员用 `OrgUserExt` 管理本组织用户、登录角色绑定和数据库准入。组织号取自登录身份，不接受客户端传入；示例只通过管理视图读取，不按登录名解析组织。运行示例前设置 `ORG_ADMIN_LOGIN`、`ORG_ADMIN_PASSWORD` 和 `ROLE_PASSWORD`，分别提供组织管理员登录名、密码和待轮换角色密码。

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  OrgUserExt, connect,
  error::{Error, Result},
  valkey_verifier,
};
use hivk::Conf;

const USER_NAME: &str = "member";
const DEDICATED_USER: &str = "owner";
const ENGINE: &str = "valkey";
const ROLE_ID: u64 = 200;
const DB_ID: u64 = 3;

#[hio::main]
async fn main() -> Result<()> {
  let login = env::var("ORG_ADMIN_LOGIN").map_err(|_| Error::Credential)?;
  let admin_password = env::var("ORG_ADMIN_PASSWORD").map_err(|_| Error::Credential)?;
  let role_password = env::var("ROLE_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6380);
  let admin = connect(conf, &login, admin_password.as_bytes()).await?;

  let user = admin.create_user(USER_NAME, None).await?;
  let owner = admin.create_user(DEDICATED_USER, Some(DB_ID)).await?;
  admin.bind_user_role(user, ENGINE, ROLE_ID).await?;
  let verifier = valkey_verifier(role_password.as_bytes())?;
  admin
    .rotate_user_credential(ENGINE, ROLE_ID, verifier.as_bytes())
    .await?;
  admin.grant_db(DB_ID, user).await?;

  let mut cursor = 0;
  loop {
    let (next, page) = admin.db_user_page(DB_ID, cursor).await?;
    for row in page {
      writeln!(
        stdout(),
        "db user {} {} {}",
        row.user,
        row.name,
        row.enabled
      )?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }

  let mut cursor = 0;
  loop {
    let (next, page) = admin.org_user_page(cursor).await?;
    for row in page {
      writeln!(stdout(), "org user {} {}", row.user, row.name)?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  let user_db_li = admin.user_db_li(user).await?;
  let org_db_li = admin.org_db_li().await?;
  writeln!(
    stdout(),
    "dedicated {owner} user dbs {user_db_li:?} org dbs {org_db_li:?}"
  )?;

  admin.revoke_db(DB_ID, user).await?;
  admin.stop_user(user).await?;
  admin.resume_user(user).await?;
  Ok(())
}
```

- `create_user(name, dedicated_db)` 返回稳定的正整数用户号。同名同专属库重试返回同一用户号；`Some(db)` 表示该用户是此库的默认用户，同名但专属库不同返回 `USEREXISTS`。`bind_user_role(user, engine, role)` 绑定已有登录角色；同一对绑定重放幂等，角色已绑定其他用户返回 `BINDING`，角色不存在返回 `NOROLE`，角色不可登录返回 `NOPERM`。`rotate_user_credential(engine, role, verifier)` 替换校验串并使该角色旧会话失效。`grant_db(db, user)` 与 `revoke_db(db, user)` 幂等更新数据库准入；库或用户不属于本组织时，授权返回 `NODB` 或 `NOUSER`，撤销只清理本组织索引，跨组织编号不会生效。
- `stop_user(user)` 只禁用该用户，不改写组织记录，不删除绑定和准入，并断开该用户现有会话；`resume_user(user)` 重新启用。停用最后一个有效组织管理员返回 `NOPERM`，组织停用期间用户与授权写操作返回 `NOPERM`。
- 命令对应关系：`create_user` 调用 `ANYDB.USER.CREATE <用户显示名> [专属库号]`，`bind_user_role` 调用 `ANYDB.USER.BIND <用户号> <引擎> <角色号>`，`rotate_user_credential` 调用 `ANYDB.USER.ROTATE <引擎> <角色号> <校验串>`，`stop_user` 与 `resume_user` 调用 `ANYDB.USER.STOP <用户号>` 与 `ANYDB.USER.RESUME <用户号>`，`grant_db` 与 `revoke_db` 调用 `ANYDB.DB.GRANT <库号> <用户号>` 与 `ANYDB.DB.REVOKE <库号> <用户号>`。组织号始终取自服务端认证身份，用户、角色和数据库解析仅限本组织，跨组织编号按不存在或空操作处理。
- 分页读取：`db_user_page(db, cursor)` 读取 `db:<库号>:user` 视图，列出库授权用户；`user_db_page(user, cursor)` 读取 `user:<用户号>:db` 视图，列出用户授权数据库；`org_user_page(cursor)` 与 `org_db_page(cursor)` 读取当前认证组织的用户与数据库。游标从 0 开始，返回 0 表示结束。`db_user_li`、`user_db_li`、`org_user_li` 与 `org_db_li` 汇总全部分页并按编号去重。`user_db_page` 与 `user_db_li` 可能返回已停用库的空字段占位行，其 `status` 为 `Retired`。
- 游标绑定组织身份与视图名，篡改或跨组织游标会被服务端拒绝；汇总方法检测到游标未前进返回 `Error::Row`，同一编号分页内容变化返回 `Error::RowConflict`。普通扫描不保证跨页快照一致，需要完整清单时使用汇总方法。
- 客户端在发送前校验正整数编号、用户显示名（1 到 128 字节、不含 `@` 和控制字符且首尾无空白）、引擎名 `pg`/`mariadb`/`oracle`/`valkey`（忽略大小写）和 1 到 1024 字节的校验串，失败返回 `Error::Id`、`Error::Engine`、`Error::Verifier` 或 `Error::UserName`；视图行字段异常返回 `Error::Row`。
- 服务端拒绝通过 `Error::Valkey` 返回并保留错误码，例如 `NOPERM`、`NOUSER`、`USEREXISTS`、`BINDING`、`NOROLE`、`NODB`、`OWNED`、`RETIRED`、`NAMEINUSE` 与 `TRYAGAIN`。跨组织读取、越权管理命令、最后管理员停用和停用组织操作会直接失败，调用方不得当作成功继续。
- 用户号、库号和组织号是稳定标识，授权与视图按编号关联。同名重建数据库或使用同名登录绑定到新的组织会得到新编号，不继承旧编号的登录绑定、数据库准入、凭据、管理账号冻结标记、用量与账单；用户创建按相同名称与专属库幂等返回原用户号，名称相同但属性不同返回 `USEREXISTS`。历史记录保留在原编号下，接入方应保存并使用编号。

## 计算组

平台用 `GroupExt::init` 补齐初始配置。组 1 默认 1000 毫秒，组 2 默认 30000 毫秒。只统计语句或命令实际消耗的 CPU 时间。

`GroupExt` 提供 `set_group`、`grant_group`、`revoke_group`、`add_user_group` 和 `remove_user_group`。平台调用前先校验组织与用户归属。组号必须为正整数且已由平台配置，单次 CPU 上限必须为正数；未授权组织选择计算组返回 `Error::NotGranted`，未知组返回 `Error::Group`，无效上限返回 `Error::Budget`。组名和价格由接入方维护。

平台用 `AdminExt::set_policy_password` 安装策略只读凭据。服务通过 `connect_policy(&socket, password)` 连接后调用 `cpu_ms(Some((42, 7)))`，按组织授权与用户选择的交集返回最大单次 CPU 上限，空交集使用默认组。策略账号只允许执行只读求值，不能读取组织、用户或用量视图，也不能改组或写入。组织侧分组管理使用已认证的组织管理身份调用 `ANYDB.GROUP.ADD <组号> <用户号>` 与 `ANYDB.GROUP.REMOVE <组号> <用户号>`，仅能修改本组织已获授权的组。各身份不可互换，凭据轮换会断开旧连接。

## 查看组织用量

平台用 `AdminExt::open_org_account(&OrgIdentity::new(org_id, login), password)` 按持久组织号与已绑定登录开户并安装组织视图只读凭据，后续用 `rotate_org_account`、`revoke_org_account`、`delete_org_account` 轮换、撤销或删除。账号名由调用方给出，不包含也不解析组织号；组织号始终保存在服务端目录的角色与用户绑定中。下例读取 UTC 自然月的数据库清单，环境变量 `ANYDB_ORG_ID`、`ANYDB_ORG_LOGIN` 和 `ANYDB_ORG_PASSWORD` 分别提供目录核实的组织号、登录名和只读密码。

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
  let password = env::var("ANYDB_ORG_PASSWORD").map_err(|_| Error::Credential)?;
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

- `Reader::connect` 使用显式身份映射连接，并用管理视图 `HGET org <组织号>` 核对服务端认证身份。组织号错误、登录未绑定或已停用、凭据错误、平台或策略凭据、物理键及跨组织访问都会被拒绝。管理账号生命周期中，不存在、已停用或与身份不匹配的组织返回 `Error::Org`，缺失或已撤销的账号返回 `Error::Account`。组织只读账号仅允许 `HGET`、`HMGET`、`HSCAN` 读取组织视图键 `org`、`db`、`user`、`db:<库号>:user`、`user:<用户号>:db`、`usage:<年月>`、`usage:<年月>:user:<用户号>`、`bill:<年月>`、`payment:<年月>`，不授予 `usage:<组织号>:<年月>` 等物理键范围。
- `scope.query("pg", 1)` 指定引擎和库号。用 `usage` 点查或 `usage_li` 批量读取。未登记返回空，已登记但未确认时 `Database.usage` 为空，两者均不同于用量为零。
- 设置 `Scope.user` 后可查用户明细。需要核对整库清单和确认时间时使用 `confirmed_user`。分页结果按引擎和库号去重，普通扫描不保证跨页快照一致。
- `as_of_ms` 是统计截止时间。`cpu_us` 是月累计 CPU 微秒数，排除网络等待。`storage_byte` 是当前逻辑容量，`storage_byte_day` 是月累计字节天数。整库和用户明细不能重复计费。

## 查看金额

组织只读账号用同一 `Reader` 读取已发布的对账金额。金额读取要求 `Scope.user` 为空，带用户明细的请求返回 `Error::Snapshot`。

- `org.bill(scope, "pg", 1).await?` 读取单个库的整库账单，缺失返回 `None`，表示尚未发布结算结果，展示时继续使用已确认用量视图；`bill_page(scope, cursor)` 分页读取 `bill:<年月>` 视图。`Bill.status` 为 `pending`、`zero` 或 `priced`；`pending` 没有金额，`zero` 表示已确认零费用，`priced` 带币种和金额。`Bill` 引用已确认的用量版本，并带有 `user_detail`、`upstream` 与 `downstream`，后三者不得重复计入整库金额。
- `org.bill_total(scope).await?` 按币种汇总整库金额，只累加 `zero` 与 `priced` 条目；分页结果按资源编号去重，同一资源内容变化返回 `Error::Conflict`。
- `org.payment(scope, "tx-1").await?` 按交易号读取一笔支付记录，`payment_page(scope, cursor)` 分页读取 `payment:<年月>` 视图。每笔支付只记录一次，不按数据库复制。

## 发布快照

后台使用独立身份调用 `UsageExt::publish_database`，提交可信回执、账期和按用户号排序的完整累计读数。先写变更明细，再确认整库。每库由一个发布者负责，失败后先重试同一批。当前容量允许下降，累计 CPU 与字节天数不能倒退。

结算服务调用 `BillExt::publish_bill(org, month, &resource, &bill)` 发布引用当前已确认用量版本的整库账单，仅在内容变化时写入；引用过期版本、同一结算版本内容冲突或时间戳倒退返回错误，相同重试返回 `false`。`BillExt::publish_payment(org, month, &payment)` 按交易号幂等写入支付记录，同一交易号内容不同返回 `Error::Conflict`。定价、货币转换和扣款由接入方处理。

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
