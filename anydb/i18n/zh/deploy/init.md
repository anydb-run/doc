# 初始化与凭据管理

AnyDB 提供两套初始化路径，分别对应本地仅体验 PostgreSQL 与全引擎统一初始化（含 PostgreSQL、S3 对象存储与其他已启用模块）。

按你的部署目标选择对应方式即可。

## 方式一：单机快速体验 PostgreSQL

启动时设置环境变量 `ANYDB_POSTGRESQL_PASSWORD`，即可为默认 PostgreSQL 角色 `anydb` 写入 SCRAM-SHA-256 密码。

若未设置该变量，默认口令会回退为 `secret`，仅建议在本地开发测试中使用。

需要注意的是，这条路径只会引导 PostgreSQL 引擎，不会签发 S3 访问密钥。

如果你只需要在本地通过 `psql` 或驱动连接 PostgreSQL，使用 [开发环境](./dev.md) 中的 `docker run` 命令即可上手。

## 方式二：全引擎统一初始化

当你需要使用 S3 对象存储，或部署线上集群时，推荐通过本地管理套接字执行 `anydb init`。

首先在 `node.nt` 中配置 `admin_uds`，例如：

```nt
admin_uds: /var/lib/anydb/admin.sock
```

服务端启动时会以 `0600` 权限创建该本地 Unix 套接字，仅允许本机有权限的用户调用，避免初始化接口暴露到网络。

服务启动后，在本机执行一次 `anydb init`：

```sh
anydb init \
  --socket /var/lib/anydb/admin.sock \
  --admin-user root \
  --admin-password 'your-strong-password'
```

如果服务运行在 Docker 容器中且配置了 `admin_uds`，可以通过 `docker exec` 在容器内执行：

```sh
docker exec anydb /usr/local/bin/anydb init \
  --socket /var/lib/anydb/admin.sock \
  --admin-user root \
  --admin-password 'your-strong-password'
```

执行后，AnyDB 会以原子方式完成以下操作：

- 创建根组织 `root` 与根管理员账号（默认名为 `root`）。
- 使用同一个密码为所有已启用引擎签发根凭据：PostgreSQL 侧保存 SCRAM-SHA-256 验证器，S3 侧自动编码生成带路由信息的 `Access Key ID`，并以本次密码作为 `Secret Access Key`。
- 在标准输出中打印已签发的根凭据（例如 `pg=root, s3=<access_key>`）以及根租户初始 `adb1` 令牌（`api_token`，明文仅输出一次）。

请妥善保存命令输出的 S3 `Access Key ID`。

`anydb init` 是幂等操作；对已经完成初始化的集群重复执行不会覆盖已有凭据。

无人值守自动化部署也支持通过环境变量触发启动时自动初始化，可设置 `ANYDB_INIT_PASSWORD` 或 `ANYDB_INIT_PASSWORD_FILE`（以及可选的 `ANYDB_INIT_USER`，默认为 `root`）。

由于自动初始化路径不会在终端打印生成的 S3 `Access Key ID`，并且不会写入独立的 PostgreSQL SCRAM 验证器，需要同时使用 PostgreSQL 与 S3 时，优先使用 `anydb init` 命令。

## 紧急恢复根管理员口令

若忘记根管理员密码，可以通过本地管理套接字配合节点私钥签名重置口令。

前提是 `node.nt` 中已配置 `admin_uds` 与 `node_key`，且 `node_key` 文件权限不对同组或其他用户开放（建议 `0600`）。

```sh
anydb recover-root \
  --socket /var/lib/anydb/admin.sock \
  --node-key /etc/anydb/node.key \
  --admin-user root \
  --new-password 'your-new-password'
```

该流程会同时校验本地套接字访问权限与节点私钥签名，远程客户端无法发起根凭据重置。

## 客户端认证与连接约定

使用 `anydb` 命令行或 `psql` 连接数据库时，推荐通过环境变量 `PGPASSWORD` 传入密码，避免明文 `--password` 留在终端历史中。

多组织场景下，可以通过以下两种等价方式指定登录组织：

- `--user role@org`
- `--user role --org org`

传输安全参数与 PostgreSQL 客户端习惯保持一致：

- `--sslmode`：支持 `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full`。
- `--no-tls`：强制使用明文连接（优先于 `--sslmode`）。

## 下一步

- [PostgreSQL 开通与权限](../pg/provision.md)：创建组织、数据库、角色与授权。
- [对象存储开通与部署](../storage/provision.md)：配置存储池与 S3 访问密钥。
- [控制面分工与令牌](./control.md)：了解数据库与 HTTP 接口分工以及统一令牌与权限模型。
- [配置文件参考](./config.md)：查看 `admin_uds`、`node_key` 与各模块配置项。
