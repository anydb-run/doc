# 开通与部署

AnyDB 的对象存储与关系数据库共用同一套纠删码底座，通过配置 `obj.nt` 与 `s3.nt` 启用对外兼容 S3 协议的网关（默认端口 `9000`）。

## 配置存储池与 S3 网关

在配置目录（默认 `/etc/anydb`）下准备好 `obj.nt` 与 `s3.nt`：

- `obj.nt`：定义本机盘路径、初始纠删码池（`K+M` 比例）与可选存储层级标签（`tier`，默认 `standard`）。
- `s3.nt`：控制网关监听地址、虚拟主机域名与 `storage_class` 到存储池标签的映射。

`s3.nt` 示例：

```nt
enabled: true
listen: 0.0.0.0:9000
```

如需启用虚拟主机风格访问（`http://<bucket>.<domain>/<key>`），可在 `s3.nt` 中配置 `virtual_host_domain_li`（当前嵌入式网关最多支持 1 个域名），完整字段详见 [配置文件参考](../deploy/config.md)。

首次启动并完成引导后，各池的纠删码比例会持久化在共识状态中并在重启时做防篡改校验。

## 准备访问密钥

仅设置 `ANYDB_POSTGRESQL_PASSWORD` 不会签发 S3 密钥。

请先按 [初始化与凭据管理](../deploy/init.md) 执行 `anydb init` 完成全引擎统一初始化，并保存输出中的 `s3=<access_key>`：

- `Access Key ID`：命令输出的 `s3=` 后的字符串。
- `Secret Access Key`：执行 `anydb init` 时传入的密码。

当前版本中，系统表 `anydb.credential` 在 PostgreSQL 里仅支持只读查询，且密钥验证字段已隐藏，暂不支持直接通过 SQL `INSERT` 签发 S3 密钥。

按租户签发、限定桶与前缀权限、设置过期时间以及吊销 S3 访问密钥的底层接口已就绪，后续版本会通过 `s3.*` SQL 扩展对外开放（详见 [控制面分工与令牌](../deploy/control.md)）。

## 验证网关就绪

向网关根路径发送匿名请求：

```sh
curl -i http://127.0.0.1:9000/
```

收到 `403 AccessDenied` 响应即表示 S3 网关已正常启动且 SigV4 鉴权链路生效。

## 下一步

- [读写与客户端接入](./usage.md)：使用 AWS CLI、MinIO Client、`rclone` 与 SDK 读写对象。
- [在线扩容与运维](./ops.md)：预检并挂载更宽比例的新池，按权重引流与优雅排空老池。
- [对象存储层架构](../arch/storage.md)：了解纠删码、透明压缩与节点对等设计。
