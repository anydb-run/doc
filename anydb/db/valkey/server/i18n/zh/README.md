# anydb_valkey_server

AnyDB Valkey(Redis) 无状态多核服务端，承载请求调度、分布式 `WATCH`/`MULTI`/`EXEC` 事务、稀疏无限逻辑库（`u64`）、多租户 ACL 与 Pub/Sub 集群事件总线。

## 登录缓存与连接配额

使用 TiKV 存储租户信息时，首次登录按角色加载身份和权限。身份缓存命中时，重复登录无需再次扫描租户数据。各节点独立缓存身份，租户连接上限由所有节点共享。

## 连接级与脚本级协议策略

- 客户端端口默认以 RESP2 对外服务，支持 `HELLO 2` / `HELLO 3` 动态切换并同步适配订阅模式命令白名单、阻塞回复与推送帧格式。
- 服务端 Lua 与 Function 调度路径（`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`）默认每次以 RESP2 启动宿主桥，在脚本调用 `redis.setresp(3)` / `server.setresp(3)` 时切换宿主协议版本，最终按连接自身协商版本写出线协议响应，完整支持 RESP2 连接执行 RESP3 函数以及 RESP3 连接执行 RESP2 函数。
