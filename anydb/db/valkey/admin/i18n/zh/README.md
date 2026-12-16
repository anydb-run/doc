# AnyDB 管理命令协议

在 [Valkey 服务端](https://atomgit.com/anydb/anydb/tree/main/db/valkey/server)和 [Rust 管理接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)之间共享命令名和用量键。这个包不建立连接，也不负责鉴权。

- 系统库的 `ANYDB.ORG.ENSURE` 和 `ANYDB.ORG.LOOKUP` 接收来源号和绑定号。对应同一组织的重试返回相同的十进制编号。
- 系统库的 `ANYDB.DB.RESERVE` 接收来源号、绑定号、请求号、引擎和库名。`ANYDB.DB.LOOKUP` 只接收前三项。成功时依次返回组织号、预留令牌、引擎和库名，前两项用十进制文本传输。预留令牌只用于协调创建流程。
- 计费库的 `ANYDB.USAGE.DB` 接收账期、引擎和库号。`ANYDB.USAGE.USER` 额外接收用户号。服务端按登录账号解析组织，再检查读取权限。
- `usage_key(81, 202612, None)` 得到 `usage:81:202612`。给定 `Some(7)` 时，键以 `:user:7` 结尾。账期格式为 UTC 自然月，非法月份返回空值。

普通业务连接没有原生管理命令。访问示例与部署说明见[管理接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)。
