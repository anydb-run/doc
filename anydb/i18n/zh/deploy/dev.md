# 开发环境

官方镜像发布在 [Docker Hub](https://hub.docker.com/r/anydb/anydb)（`anydb/anydb`），提供 Linux AMD64 与 ARM64 双架构，基于非特权 `distroless` 构建。

镜像内置服务端 `anydbd`、客户端 `anydb` 与默认单节点配置，启动即启用对象存储、PostgreSQL、Valkey、S3 网关与管理监控接口。

## 一条命令启动

拉取镜像并启动带持久卷的单节点实例，将口令替换为你的密码：

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:6379:6379 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

默认暴露的本地端口如下：

- `127.0.0.1:5432`：PostgreSQL 协议入口，兼容 `psql` 与标准驱动，默认用户名与库名均为 `anydb`。
- `127.0.0.1:6379`：Valkey 协议入口（兼容 Redis 客户端），按租户资源编号与 `adb1` 令牌认证；使用前需在 PostgreSQL 中开通，详见 [Valkey 开通与授权](../valkey/provision.md)。
- `127.0.0.1:9000`：S3 对象存储 HTTP 网关，默认开启 SigV4 签名校验。
- `127.0.0.1:9187`：运维管理入口，提供 `/livez` 存活探测、`/healthz` 就绪探测、`/metrics` 监控指标与管理接口。

若希望将数据直接挂到宿主机目录，建议传入与当前用户一致的 `--user` 以避免非特权容器（默认 UID `65532`）写权限不足：

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:6379:6379 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

## 检查节点健康状态

确认节点就绪并查看指标输出：

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

也可以直接运行镜像内置的诊断命令检测 PostgreSQL 协议栈：

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

## 连接数据库并验证持久化

镜像自带客户端 `anydb`，即使宿主机没有安装 `psql` 也可以直接建表查询：

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

本机装有 `psql` 或任意语言 PostgreSQL 驱动时，直接按标准方式连接：

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

重启容器，确认数据已持久化到下层对象段存储中：

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

## 验证 S3 网关入口

匿名访问同节点的 S3 网关根路径：

```sh
curl -i http://127.0.0.1:9000/
```

收到 `403 AccessDenied` 响应说明 S3 网关与 SigV4 鉴权链路已生效。

需要注意，上面启动时传入的 `ANYDB_POSTGRESQL_PASSWORD` 仅初始化 PostgreSQL 默认角色，不会签发 S3 访问密钥。

如需签发 S3 密钥并读写对象，请先按 [初始化与凭据管理](./init.md) 执行 `anydb init`，再查看 [对象存储开通与部署](../storage/provision.md)；多组织管理、向量检索与定时任务等用法见 [PostgreSQL 开通与权限](../pg/provision.md)。

## 使用 Compose 编排本地开发环境

本地长期开发推荐使用 `compose.yaml` 管理口令、数据卷与健康检查：

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:6379:6379"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

启动并等待健康检查通过：

```sh
docker compose up -d --wait
docker compose ps
```

如需带有免密网页控制台（pgAdmin 4、DbGate 等）或原生 PostgreSQL 对照环境的一键编排，可直接使用独立的 [容器部署仓库](https://github.com/anydb-run/docker)（国内镜像：[AtomGit](https://atomgit.com/anydb/docker)）：

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## 下一步

- [初始化与凭据管理](./init.md)：了解单机口令、`anydb init` 全引擎初始化与根凭据恢复。
- [PostgreSQL 开通与权限](../pg/provision.md)：连接数据库、管理多组织与多数据库、使用扩展与定时任务。
- [Valkey 开通与授权](../valkey/provision.md)：开通租户 Valkey 资源、限制逻辑库与键前缀并签发令牌。
- [对象存储开通与部署](../storage/provision.md)：使用访问密钥通过 AWS CLI 或 SDK 读写对象。
- [函数运行时开通与部署](../fn/provision.md)：发布函数、配置触发器与进程内绑定。
- [线上集群](./cluster.md)：部署三节点对称高可用集群或存算分离集群。
- [配置文件参考](./config.md)：自定义 `node.nt` 与各角色模块配置项。
