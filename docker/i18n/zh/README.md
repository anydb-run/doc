# AnyDB 容器编排与本地开发环境

提供容器编排配置，用于快速启动 AnyDB 演示集群及一站式本地开发与调试环境，开箱即用地支持持久化数据卷挂载，并内置管理控制台访问入口。

## 克隆部署仓库

从公共代码托管平台克隆部署目录即可快速上手——无需下载完整的源码仓库：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

在中国大陆网络环境下，也可从 AtomGit 源克隆：

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## 目录说明

- `.env.example`：演示集群的环境变量示例文件，包含默认镜像标签、主机回环映射端口及示例凭据
- `docker-compose.yml`：轻量级演示集群编排文件，按顺序启动元数据调度器、键值存储节点及主服务
- `conf/anydb.nt`：容器内主服务配置模板，默认配置为连接同一网络内的调度器并暴露兼容协议端口
- `conf/pd.toml`：单副本元数据调度器配置
- `conf/tikv.toml`：分布式存储配置，已启用第二代接口及基于 TTL 的清理策略
- `conf/pgadmin/servers.json`：预配置的免密连接参数列表；后端登录密码通过环境变量自动注入
- `dev/docker-compose.yml`：本地开发与调试编排文件，在演示集群基础上增加免登录控制台服务
- `dev/up.js`：一键脚本，用于初始化密钥和系统语言，然后启动所有开发服务
- `dev/down.js`：停止开发集群的脚本；本地持久化数据目录默认予以保留

## 一键本地开发环境

适用于日常本地开发与集成测试；同时启动元数据节点、存储引擎、主服务及内置管理控制台：

```bash
cd dev
./up.js
```

启动脚本会自动执行以下配置：

- 首次运行时，将生成一个仅当前用户可读的本地环境配置文件，并将随机生成的后端数据库与缓存连接密码写入其中，避免凭据出现在命令行参数或仓库历史中
- 系统会自动检测主机操作系统的用户界面语言，并将其写入控制台偏好设置，无需手动切换语言或输入控制台登录凭据
- 控制台中已预配置连接条目，您无需手动填写主机地址或数据库密码，即可直接打开数据库和表管理界面
- 启动完成后，桌面环境会自动启动浏览器并打开控制台，同时打印所有协议连接命令及缓存访问密码

常用参数说明：

- `--pull`：启动前从公共注册表拉取最新镜像
- `--no-open`：启动和语言配置完成后，跳过自动启动浏览器窗口
- `--context`：显式指定容器引擎上下文名称；若省略，则自动检测可用的守护进程
- `--lang`：手动覆盖用户界面语言代码；若省略，则自动匹配主机系统语言

停止开发集群：

```bash
# 仅停止并移除容器；保留持久化数据和本地密码配置
./down.js

# 停止容器并清除持久化数据目录
./down.js --clean
```

## 启动演示集群

以下编排方式适用于最小化验证或服务器试用，会将持久化目录显式挂载到主机工作目录：

1. 创建持久化挂载目录并在后台启动：

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. 主机到容器的数据卷映射如下：

- `./data/pd` 挂载到调度器容器的 `/pd-data` 目录，用于持久化存储集群拓扑和时间戳状态
- `./data/tikv` 挂载到存储容器的 `/tikv-data` 目录，用于持久化存储底层键值数据和日志

演示编排默认仅绑定到主机回环地址，并通过环境变量启用免密码本地快速试用；如需对外暴露或部署到生产环境，请参考示例环境文件独立配置访问凭据，并移除免密码标志。

3. 检查集群状态并探测端点：

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. 连接到各兼容协议端口进行试用：

```bash
# 连接到 PostgreSQL 协议端口
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# 连接到 MariaDB 协议端口
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# 连接到 Valkey 协议端口
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. 检查磁盘写入、停止或重置数据：

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## 镜像源代码与公开发布

多架构轻量级运行时镜像基于 Debian 最小化的无特权动态运行时环境打包而成。相应的构建脚本和描述文件维护在主源代码存储库的容器打包子目录中：[GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) 和 [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb)。
