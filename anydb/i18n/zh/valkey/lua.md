# 执行 Lua 脚本

用脚本把相关操作放在一次请求中执行。脚本及其调用的命令共享同一事务，脚本可以读到自己刚写入的值。

## 传递键和参数

在[已认证的连接](./usage.md)中执行以下命令。

```text
SET team:visits 40
EVAL "redis.call('INCRBY', KEYS[1], ARGV[1]); return redis.call('GET', KEYS[1])" 1 team:visits 2
```

脚本后的 `1` 表示传入一个键。脚本通过 `KEYS[1]` 取得 `team:visits`，通过 `ARGV[1]` 取得增量 `2`。返回值为 `42`。

## 只读执行

```text
EVAL_RO "return redis.call('GET', KEYS[1])" 1 team:visits
```

脚本权限只允许启动脚本。脚本中的每次键访问仍受账号读写权限、键前缀和副本状态约束。即使账号有写权限，`EVAL_RO` 与 `EVALSHA_RO` 中也不能写入。

## 复用脚本

```text
SCRIPT LOAD "return redis.call('GET', KEYS[1])"
```

将返回的摘要替换到下面的命令中。

```text
EVALSHA_RO <脚本摘要> 1 team:visits
```

脚本缓存容量有限。更换连接或缓存淘汰后，遇到 `NOSCRIPT` 可重新执行 `SCRIPT LOAD`，再按摘要调用。写入型脚本使用 `EVALSHA`。

## 下一步

- [传输量与脚本用量](./metering.md)
- [修改账号权限](./provision.md)
