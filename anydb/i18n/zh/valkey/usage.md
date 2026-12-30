# 连接与读写

完成[开通与授权](./provision.md)后，使用资源编号作为用户名，使用 `adb1` 令牌作为密码。下例连接资源 `101`，允许访问逻辑库 `0` 下的 `team:` 前缀。

## 连接客户端

```sh
valkey-cli -h 127.0.0.1 -p 6379 --user 101 --askpass
```

按提示输入令牌。应用驱动可以用 `AUTH <资源编号> <令牌>` 认证，也可以在 `HELLO 3` 中附带 `AUTH`。仅发送密码无法指定资源。

在同一个连接中执行以下命令。

```text
PING
SELECT 0
SET team:visits 41
INCR team:visits
GET team:visits
```

`PING` 应返回 `PONG`，最后一次读取应得到 `42`。连接默认使用授权的逻辑库，`SELECT` 只能选择该库。

## 批量读写与过期时间

```text
MSET team:a one team:b two
MGET team:a team:b
SET team:lock worker-1 NX EX 30
TTL team:lock
```

`MGET` 按请求顺序返回值。多键命令会先检查全部键的权限，任何一个键越界都会拒绝整条命令。

`NX` 表示只在键不存在时写入，`EX 30` 设置 30 秒有效期。再次执行相同命令时，如果键尚未过期，返回空值。用 `PTTL` 可查看剩余毫秒数。

当前主要支持字符串、整数增减、过期时间和脚本。应用接入前请核对所用命令，尤其是客户端启动时自动发送的管理命令。

## 常见错误

- `NOAUTH` 表示当前连接还未认证。再次认证失败也会清除原身份。
- `WRONGPASS` 时，核对资源编号、令牌范围和账号授权。若设置了上游，还需确认副本已经完成首次同步。
- `NOPERM` 时，检查逻辑库、键前缀和操作权限。
- `READONLY` 表示写入发往只读副本，请改为连接上游主库。

## 下一步

- [执行 Lua 脚本](./lua.md)
- [只读副本](./replica.md)
- [传输量与脚本用量](./metering.md)
