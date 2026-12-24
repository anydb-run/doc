# AnyDB 管理命令协议

[Valkey 服务端](https://atomgit.com/anydb/anydb/tree/main/db/valkey/server)和 [Rust 管理接口](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)共用命令名和用量键。平台在系统入口的逻辑库 0 执行管理命令。业务端口不能通过切库获取管理权限。

## 组织

- `ANYDB.ORG.ENSURE <来源> <绑定>` 幂等创建组织，返回引擎组织号。
- `ANYDB.ORG.GET <来源> <绑定>` 查询绑定，未绑定返回空。停用期间仍返回原组织号。查询不会创建或恢复组织。
- `ANYDB.ORG.STOP <来源> <绑定>` 停用整个组织。返回组织号表示状态已提交，旧连接由各节点接收通知后处理。
- `ANYDB.ORG.RESUME <来源> <绑定>` 恢复组织访问。角色、授权和用量保持不变。
- 按命令授权时分别授予 `ANYDB.ORG.STOP` 和 `ANYDB.ORG.RESUME`。

## 数据库

- `ANYDB.DB.CREATE <来源> <绑定> <空间> <票号> pg|valkey <展示名> <校验串>` 创建数据库及默认用户。空间号可为 0，其余编号为正整数。PostgreSQL 使用 SCRAM-SHA-256 校验串，Valkey 使用密码 SHA-256 的小写十六进制文本。
- `ANYDB.DB.GET <来源> <绑定> <空间> <票号>` 读取历史开通回执。未知绑定返回 `NOORG`，缺票返回空，未发布返回 `TRYAGAIN`，命中停用组织或禁用引擎返回 `NOPERM`。查询只读，不创建、不恢复组织、不重发登录，也不恢复已撤销登录。恢复开通时按原参数重试创建。
- 成功回执依次为来源号、绑定号、空间号、票号、组织号、库号、用户号、角色号、引擎、展示名、组织路由名和登录名。编号全部按十进制文本传输。

## 用量

- `ANYDB.USAGE.DB <年月> <引擎> <库号>` 和 `ANYDB.USAGE.USER <年月> <引擎> <库号> <用户号>` 在用量入口按只读登录解析组织，再执行普通哈希读取权限检查。
- `usage_key(81, 202612, None)` 返回 `usage:81:202612`，指定 `Some(7)` 时追加 `:user:7`。月份按 UTC 计算。
