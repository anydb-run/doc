# 开通与配置

AnyDB 内置权威域名解析服务，与关系数据库共享底层记录表，同时支撑邮件验证记录与动态合成解析。

## 启用域名解析服务

在配置目录（默认 `/etc/anydb`）下创建并启用 `dns.nt`，配置监听地址、端口、UDP 响应限速、每核响应缓存预算与默认 `SOA` 参数。

各配置项说明详见 [配置文件参考](../deploy/config.md)。

启动时需确保编译产物已开启 `dns` 特性；开启后服务端会自动将解析系统表注册进 PostgreSQL 引擎。PostgreSQL 自定义模式仅保留 `cron`（兼容 `pg_cron`）与 `anydb`，解析控制面函数统一位于 `anydb` 模式。

## 管理区域与解析记录

连接 PostgreSQL 后，在当前租户作用域内通过 `anydb.*` 控制面函数管理域名解析：

- `anydb.dns_zone_set` 与 `anydb.dns_zone_rm`：新增或更新、删除权威区域（按租户与域名隔离）。
- `anydb.dns_record_set` 与 `anydb.dns_record_rm`：新增或更新、删除区域下的资源记录（如 `A`、`AAAA`、`CNAME`、`TXT`、`MX`、`NS`、`SRV`、`CAA` 等）。
- 只读表 `anydb.dns_zone`、`anydb.dns_record` 与系统内部分配表 `anydb.dns_alloc`：全部 `anydb.*` 系统表对 SQL 严格只读，仅支持 `SELECT`。

控制面函数会在服务端完成行级领域校验，覆盖域名格式、记录类型、`TTL` 合法范围与 `zone` 归属租户边界，非法写入返回 `SQLSTATE 23514`，跨租户访问返回 `SQLSTATE 42501`。修改落库后会同步驱动权威解析应答，无需重启解析进程。

## 与证书和邮件的配合

- 证书自动化：使用 ACME `DNS-01` 挑战时，可通过云 DNS 接口（阿里云、华为云、腾讯云）自动写入与清理验证 `TXT` 记录。
- 邮件服务：绑定发信域名后，需要把 `MX`、`SPF`、`DKIM`、`DMARC` 与反向解析记录生效，详见 [动态合成记录](./synth.md) 与 [邮件开通与域名验证](../mail/provision.md)。

## 下一步

- [动态合成记录](./synth.md)：了解自动生成的邮件解析与缓存失效机制。
- [证书自动化开通与部署](../cert/provision.md)：自动申请与续期域名 TLS 证书。
- [邮件开通与域名验证](../mail/provision.md)：绑定域名并校验邮件解析记录。
- [控制面分工与令牌](../deploy/control.md)：查看 `anydb.dns_*` 控制面函数与统一权限模型。
