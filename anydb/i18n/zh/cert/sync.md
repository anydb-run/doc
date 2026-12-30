# 热加载与多端推送

证书签发或续签完成后，AnyDB 会自动把证书分发到内部服务与外部边缘节点，避免手工拷贝私钥或重启线上进程。

## 与邮件服务的零重启联动

AnyDB 邮件服务（`465` 隐式 TLS 与 `587` 显式 STARTTLS）直接从系统表 `anydb.tls_cert_store` 读取加密存储的证书与私钥：

- 证书自动化流程完成签发或续签后，通过 SQL 函数 `anydb.tls_cert_set` 将最新证书写入 `anydb.tls_cert_store`。
- 邮件服务检测到证书版本更新后自动热加载，线上连接无需中断，也不需要重启进程。
- 如需手动或由外部流水线写入证书，同样调用加密 SQL 函数 `anydb.tls_cert_set(domain, cert_pem, key_pem)`；`anydb.tls_cert_store` 对 SQL 严格只读，仅支持 `SELECT`。

## 云 CDN 绑定与 TCP 推送

- CDN 绑定：证书新增或更新时，触发器会为所有启用的 CDN 绑定生成新代任务，支持阿里云 CDN / ESA、Cloudflare SaaS 与腾讯云 EdgeOne 自动同步证书并按天清理过期云端证书。
- TCP 推送：支持把证书推送到配置的外部目标端点；启用目标或证书更新时会通过触发器 `anydb.invoke('/cert/push')` 自动唤醒推送流程。

## 告警与故障排查

- 签发、推送或每日清理任务重试耗尽后，会写入 `ops.err_log` 并通过触发器 `anydb.invoke('/cert/alert')` 唤醒告警函数发送通知。
- 如果函数暂时不可用，已注册的定时扫描任务 `cert-scan` 会在函数恢复后自动兜底接管待处理任务。
- 与触发器投递本身相关的失败或防环熔断记录，可按 [触发器调用函数](../fn/trigger.md) 查询 `anydb.trigger_error`。

## 下一步

- [开通与部署](./provision.md)：回看证书状态表、触发器与定时任务的部署步骤。
- [邮件开通与域名验证](../mail/provision.md)：使用已自动就绪的域名证书启用加密发信与收信。
- [控制面分工与令牌](../deploy/control.md)：查看 TLS 证书 SQL 函数与统一权限模型。
