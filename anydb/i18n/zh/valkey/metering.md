# 传输量与脚本用量

Valkey 分别记录客户端发来的字节数、服务端返回的字节数和 Lua 占用的线程 CPU 时间。普通命令不按行数或通用 CPU 时间计量。

## 如何计算

- `in_byte` 记录请求字节，包括命令名、参数和 RESP 协议头。
- `out_byte` 记录编码后的回复字节，包括空值和错误回复。
- `lua_cpu_ns` 记录脚本编译与执行期间的线程 CPU 时间，单位为纳秒。等待异步读写时挂起的时间不计入。

例如，执行一次 `GET team:visits`，请求中的键计入入站流量，返回的值计入出站流量。即使键不存在，空值回复仍有协议开销。

一个 Lua 脚本内部多次调用 `redis.call`，只计算客户端发送脚本和接收最终回复的流量。认证握手、复制快照和增量回放不计入客户端流量。

## 查看小时用量

通过 PostgreSQL 查询只读表 `anydb.usage_delta`。下例查看 Valkey 资源 `101` 的近期用量。

```sql
SELECT hour_ts, in_byte, out_byte, lua_cpu_ns
FROM anydb.usage_delta
WHERE engine_id = 3 AND subject_kind = 2 AND subject_id = 101
ORDER BY hour_ts DESC
LIMIT 24;
```

`engine_id = 3` 选择 Valkey。按资源查看用 `subject_kind = 2`，按账号查看用 `subject_kind = 1` 并将 `subject_id` 换成账号编号。这两种统计包含同一批请求，不能相加。

## 为什么用量没有立即变化

工作线程按租户、资源、账号和小时在内存中累计用量，再批量交给后台写入。流水线中的完整请求合并上报，未收齐的请求留到下一批。

计量复用 PostgreSQL 的缓冲与汇总机制。单条命令无需为计量额外读写系统表。后台繁忙时会推迟上报，进程异常退出时可能丢失尚未写入的数据。查询结果适合观察用量趋势，不能用于逐条核对请求。
