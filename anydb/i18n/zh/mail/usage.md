# 路由、转发、配额与发信账号

完成 [开通与域名验证](./provision.md) 后，即可通过内置 `anydb_mail` 扩展的 `anydb.mail_*` SQL 函数配置配额组、转发目标、路由规则与 SMTP 发信账号。

## 配额组

为不同域名或账号配置每日发信上限、每日发送字节上限、每日转发上限与每分钟突发限制：

```sql
SELECT anydb.mail_quota_group_set(
  group_name => 'default',
  daily_send_limit => 1000,
  daily_send_byte_limit => 104857600,
  daily_forward_limit => 1000,
  burst_per_min => 60
);

SELECT anydb.mail_quota_group_assign('example.com', 'default');
```

## 转发目标与路由规则

添加外部转发目标并完成验证（或由管理员显式标记预验证），然后设置域名路由规则（支持按优先级匹配）：

```sql
-- 添加或更新转发目标
SELECT anydb.mail_forward_dest_set('ops@example.org', pre_verified => false);

-- 使用验证邮件中的令牌完成确认（如需重发可调用 anydb.mail_forward_dest_resend）
SELECT anydb.mail_forward_dest_verify('ops@example.org', '<验证令牌>');

-- 删除转发目标（可传 cascade => true 级联清理关联路由）
-- SELECT anydb.mail_forward_dest_rm('ops@example.org', cascade => true);

-- 配置路由规则（按优先级匹配）
SELECT anydb.mail_route_set(
  domain => 'example.com',
  priority => 10,
  match_kind => 'exact',
  pattern => 'hello@example.com',
  action => 'forward',
  target => 'ops@example.org'
);
```

`anydb.mail_forward_dest_rm` 用于删除转发目标配置；需要吊销的凭据类对象应使用对应 `revoke` 函数，例如 `anydb.token_revoke` 与 `anydb.s3_key_revoke`，这两个 `revoke` 函数均会保留审计轨迹。

## 创建发信账号

通过 `anydb.mail_account_set` 创建或更新 SMTP 发信账号（数据库仅存储单向密码哈希，不保存明文口令）：

```sql
SELECT anydb.mail_account_set(
  domain => 'example.com',
  local_part => 'noreply',
  password => '<高强度随机口令>',
  send_enabled => true,
  recv_enabled => false,
  enabled => true
);
```

客户端提交发信时：

- `465` 端口：隐式 TLS，支持 `AUTH PLAIN` 与 `AUTH LOGIN`。
- `587` 端口：显式 `STARTTLS` 升级至 TLS 后再执行认证提交。
- `25` 端口：仅用于外部邮件服务器入站投递。

## 查询运行态与用量视图

`anydb_mail` 同时暴露了一组单数只读视图，便于直接在 SQL 中核对配置与监控流量：

- `anydb.mail_domain`：已绑定域名与验证状态。
- `anydb.mail_route`：路由规则清单。
- `anydb.mail_forward_dest`：转发目标与验证状态。
- `anydb.mail_account`：发信/收信账号状态（不包含密码材料）。
- `anydb.mail_quota_group` 与 `anydb.mail_quota_usage_today`：配额策略与当日已用量。
- `anydb.mail_traffic_hourly` 与 `anydb.mail_traffic_daily`：按小时与按天统计的流量。
- `anydb.mail_delivery_log`：投递日志与诊断信息。

以上 9 个视图与全部 `anydb.*` 系统表均只支持只读查询；所有配置变更必须通过 `anydb.mail_*` 控制面函数完成。

## 下一步

- [开通与域名验证](./provision.md)：回看域名绑定、DKIM 配置与证书热加载前置要求。
- [证书热加载与多端推送](../cert/sync.md)：了解 `465` / `587` 证书续期与热切换机制。
- [控制面分工与令牌](../deploy/control.md)：查看完整控制面函数与权限模型。
