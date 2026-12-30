# 开通与部署

AnyDB 的证书自动化模块基于「数据库状态表 + SQL 触发器 + 定时扫描 + 函数运行时」实现全流程自动签发与续期，并通过 `anydb.tls_cert_set` 把证书写入只读系统表 `anydb.tls_cert_store`，供邮件服务与数据库零重启热加载。

模块源码位于 `proto/cert/`，流程状态全部持久化在数据库表中，不依赖内存保存任务状态，进程重启后可自动恢复。

## 组成与依赖

- `cron` 模式（兼容 `pg_cron`）：启用 `cron.nt` 后，使用定时任务定期唤醒全量扫描（`worker:///cert/scan`）。
- 函数运行时：启用 `worker.nt`，部署证书自动化函数并绑定数据库。
- 域名 DNS 接口：支持通过阿里云、华为云、腾讯云的云 DNS API 自动读写与清理 ACME `DNS-01` 验证 `TXT` 记录。

## 部署步骤

1. 在目标数据库中导入 `proto/cert/sql/` 下的初始化脚本（建表、状态函数、触发器与定时扫描任务）。
   - 触发器通过 `anydb.invoke('/cert/scan')`、`anydb.invoke('/cert/push')`、`anydb.invoke('/cert/alert')` 唤醒函数，详见 [触发器调用函数](../fn/trigger.md)。
   - 定时任务脚本 `50_cron.sql` 会注册每分钟扫描任务：

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. 部署证书自动化函数（`proto/cert/package/worker/`），确保 `anydb.invoke` 使用的路径映射至同一函数入口，并按 [开通与部署](../fn/provision.md) 配置函数密钥（云 DNS 凭据与 ACME 账号密钥通过信封加密存储，不写入代码包）。
3. 在 `cert.*` 状态表中登记需要自动管理证书的域名与对应 DNS 账号；证书写入统一通过 `anydb.tls_cert_set` 完成，系统表本身对 SQL 严格只读。

`proto/cert/deploy.js` 已封装了上述 SQL 导入与函数部署流程，可直接作为自动化部署入口参考。

## 签发与清理状态机

- 证书签发：依次经过新建订单、等待 DNS 挑战生效、轮询 ACME 订单、提交 CSR 并保存证书；失败时进入指数退避，耗尽重试后写入 `ops.err_log` 并触发告警函数。
- DNS 挑战清理：验证记录到期后自动进入清理队列；修改 DNS 前先核验归属记录，避免误删非本系统管理的 `TXT` 记录。

## 下一步

- [热加载与多端推送](./sync.md)：了解证书如何热加载到邮件服务、推送至云 CDN 或 TCP 目标。
- [邮件开通与域名验证](../mail/provision.md)：在邮件服务中复用已自动签发的 TLS 证书。
