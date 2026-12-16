# AnyDB 管理命令协议

在 [Valkey 服务端](https://atomgit.com/anydb/anydb/tree/main/db/valkey/server)和 [Rust 管理接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)之间共享命令名和用量键。这个包不建立连接，也不负责鉴权。

- 系统库的 `ANYDB.ORG.ENSURE` 和 `ANYDB.ORG.LOOKUP` 接收来源号和绑定号。对应同一组织的重试返回相同的十进制编号。
- 系统库的 `ANYDB.DB.RESERVE` 接收来源号、绑定号、请求号、引擎和库名。`ANYDB.DB.LOOKUP` 只接收前三项。成功时依次返回组织号、预留令牌、引擎和库名，前两项用十进制文本传输。预留令牌只用于协调创建流程。
- 计费库的 `ANYDB.USAGE.DB` 接收账期、引擎和库号。`ANYDB.USAGE.USER` 额外接收用户号。服务端按登录账号解析组织，再检查读取权限。
- `usage_key(81, 202612, None)` 得到 `usage:81:202612`。给定 `Some(7)` 时，键以 `:user:7` 结尾。账期格式为 UTC 自然月，非法月份返回空值。

系统库命令 `ANYDB.DB.CREATE <来源号> <绑定号> <请求号> <引擎> <库名> <校验串>` 在默认登录发布后返回来源号、绑定号、请求号、组织号、库号、用户号、登录角色号、引擎、库名、组织名和登录名。所有编号用十进制文本传输。仅系统管理员可在库 0 执行。

`pg` 使用 SCRAM-SHA-256 校验串，`valkey` 使用密码的 SHA-256 小写十六进制文本。Valkey 专属登录在业务端口使用，`SELECT` 只在该库内生效。

普通业务连接没有原生管理命令。访问示例与部署说明见[管理接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)。
