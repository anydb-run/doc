# 开通与授权

在 PostgreSQL 中开通租户的 Valkey 资源、设置访问范围并签发令牌。应用拿到资源编号和令牌后，直接连接 Valkey 端口读写键值。

## 启用监听

在启用了 `sql` 角色的节点上配置 [valkey.nt](../deploy/config.md)。本地开发可用以下配置。

```nt
enabled: true
plain_listen: 127.0.0.1:6379
```

当前监听使用明文 TCP。请只在可信网络内使用，避免将端口直接暴露到公网。要求 TLS 的租户无法通过明文连接认证。

## 开通租户资源

以租户管理员身份[连接 PostgreSQL](../pg/usage.md)，在目标租户内执行以下语句。

```sql
SELECT anydb.valkey_enable();
SELECT db_user_id, name FROM anydb.db_user WHERE name = 'app_user';
```

开通函数返回 `resource_id`。重复开通会返回同一资源编号。第二条语句用于确认应用账号的编号，找不到账号时先[创建角色](../pg/provision.md)。

以下示例假设资源编号为 `101`，应用账号编号为 `42`。请按查询结果替换。账号编号用于授权，资源编号用于连接。

## 限制逻辑库和键前缀

允许应用账号在逻辑库 `0` 中读写以 `team:` 开头的键，并执行 Lua 脚本。

```sql
SELECT anydb.valkey_acl_set(42::bigint, 0, 'team:', 7::bigint);

SELECT resource_id, principal_id, db_id, key_prefix, cap_mask
FROM anydb.valkey_acl
WHERE resource_id = 101;
```

- `principal_id` 对应 `anydb.db_user` 的 `db_user_id`。
- `db_id` 是 Valkey 逻辑库编号，可选范围为 `0` 至 `15`。
- `key_prefix` 按字节匹配。空前缀允许访问该逻辑库中的所有键。
- `cap_mask` 按位组合权限。读为 `1`，写为 `2`，脚本为 `4`。读写用 `3`，只读并允许执行脚本用 `5`。

同一资源内，每个账号只有一条规则。再次调用 `valkey_acl_set` 会替换原规则。没有规则的账号无法登录。

## 签发应用令牌

下面的令牌仅用于 Valkey 资源 `101`，签发给账号 `42`。

```sql
SELECT anydb.token_new(
  42::bigint, 'team-cache', 8::bigint, 7::bigint,
  101::bigint, NULL::bigint
);
```

第三个参数是引擎掩码。Valkey 的引擎编号为 `3`，对应掩码 `8`。第四个参数是权限掩码。最后一个参数是过期时间，使用 Unix 毫秒时间戳。示例中的 `NULL` 表示不指定过期时间。

实际权限取账号已有授权、令牌权限和 Valkey 访问规则的交集。如果账号缺少写权限，给令牌设置 `7` 也无法写入。

保存返回的 `credential_id` 和 `token`。令牌明文仅在签发时返回一次。应用只需资源编号和令牌，无需租户管理员的 PostgreSQL 密码。

## 收回访问权限

吊销单个令牌时，传入签发结果中的 `credential_id`，下例假设为 `305`。

```sql
SELECT anydb.token_revoke(305::bigint);
```

要取消账号对整个资源的访问，删除该账号的规则。

```sql
SELECT anydb.valkey_acl_rm(42::bigint);
```

新连接按当前授权认证。已有连接会定期复核权限。验证变更时请重新连接。

## 下一步

- [连接与读写](./usage.md)
- [控制面分工与令牌](../deploy/control.md)
