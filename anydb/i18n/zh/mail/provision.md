# 开通与域名验证

AnyDB 内置多租户邮件服务（SMTP 监听 `25`、`465`、`587` 端口），并通过内置 PostgreSQL 扩展 `anydb_mail` 在 `anydb` 模式提供完整的 SQL 控制面。

开通邮件服务前，建议先完成两项前置准备：

- 域名解析：确保目标域名可配置 `MX`、`SPF`、`DKIM`、`DMARC` 与反向解析（详见 [域名解析](../dns/provision.md)）。
- TLS 证书：确保证书已通过 `anydb.tls_cert_set` 写入覆盖发信域名的有效证书（推荐通过 [证书自动化](../cert/provision.md) 自动签发并续期，邮件服务会零重启热加载）。

## 启用邮件服务

在配置目录（默认 `/etc/anydb`）下配置并启用 `mail.nt`，详见 [配置文件参考](../deploy/config.md)。

服务启动后，连接 PostgreSQL 执行 `anydb.mail_*` 函数即可开通租户邮件服务并绑定域名：

```sql
-- 1. 为当前租户开通邮件服务
SELECT anydb.mail_enable();

-- 2. 绑定邮件域名（可选模式：如 send / recv / both）
SELECT anydb.mail_domain_bind('example.com', 'both');
```

## 配置 DKIM 与验证域名

为域名生成活跃 DKIM 密钥并获取需要配置的 DNS `TXT` 记录：

```sql
-- 确保域名 DKIM 密钥并返回需要配置的 DNS 记录（不泄露私钥）
SELECT anydb.mail_dkim_ensure('example.com');
```

把 `anydb.mail_domain_bind` 返回的待配 DNS 清单以及 DKIM `TXT` 记录生效后，执行验证：

```sql
SELECT anydb.mail_domain_verify('example.com');
```

可通过只读视图查看域名绑定与验证状态：

```sql
SELECT * FROM anydb.mail_domain;
```

全部 `anydb.*` 系统表对 SQL 严格只读，仅支持 `SELECT`；邮件配置写入统一走上述 `anydb.mail_*` 控制面函数。

## 与证书的联动说明

- 端口 `465`（SMTPS）要求隐式 TLS；端口 `587`（Submission）要求显式 `STARTTLS` 升级后再认证提交；端口 `25` 仅用于外部邮件服务器入站投递。
- 若 [证书自动化](../cert/sync.md) 已通过 `anydb.tls_cert_set` 将对应域名证书写入 `anydb.tls_cert_store`，证书续期后邮件服务会自动切换至新证书，无需手动重启。

## 下一步

- [路由、转发、配额与发信账号](./usage.md)：配置收信转发、配额组、SMTP 发信账号与流量查询。
- [动态合成记录](../dns/synth.md)：配合内置权威解析自动合成 `MX`、`SPF`、`DKIM`、`FCrDNS`。
- [控制面分工与令牌](../deploy/control.md)：查看完整 `anydb.mail_*` 函数与只读视图清单。
