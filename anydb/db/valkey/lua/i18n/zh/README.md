# anydb_valkey_lua

AnyDB Valkey(Redis) 兼容 Lua 5.1 脚本与 Valkey 9 Function 运行时，基于协作式无栈/寄存器异步虚拟机驱动存储命令，零线程池与零跨核阻塞。

## 默认 RESP2 与 `setresp(3)` 启用 RESP3

- 对标上游 Valkey 规范，每一次 `EVAL`、`EVALSHA`、`EVAL_RO`、`EVALSHA_RO`、`FCALL`、`FCALL_RO` 调用均独立以 RESP2 初始化脚本运行环境，不继承或污染客户端连接级协议版本。
- 脚本与 Function 内部同时挂载 `redis` 与 `server` 全局接口表，可通过 `redis.setresp(3)` 或 `server.setresp(3)` 显式启用 RESP3（也可随时调用 `setresp(2)` 切回），后续 `call` / `pcall` 及返回值即按最新协议版本执行双向类型转换。
- 在 RESP3 模式下支持 `{ ok = ... }`、`{ err = ... }`、`{ double = ... }`、`{ big_number = ... }`、`{ verbatim_string = { format = ..., string = ... } }`、`{ map = ... }` 与 `{ set = ... }` 全量特殊类型映射；返回给客户端时再按连接会话协商版本自动编码或降级输出。
