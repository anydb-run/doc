# AnyDB 容器编排与本机开发环境

提供分层拆分的 AnyDB 单节点超融合部署编排与本机一站式开发调试环境，开箱挂载持久化数据卷，并同时集成免密 pgAdmin 4、phpMyAdmin 与 DbGate 控制台且按宿主机系统语言自动配置界面语言。

## 克隆部署仓库

从公网代码托管仓库克隆本部署目录即可直接启动，无需下载完整主源码仓库：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

国内网络环境也可以从 AtomGit 源站克隆：

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## 目录说明

- `docker-compose.yml`：单节点超融合编排文件，运行 `anydbd` 并挂载持久化目录 `./data/anydb`
- `up.js`：一键启动最简单节点服务并生成随机密钥到 `.env`
- `dev.js`：一键启动本机开发环境，同时拉起 `./panel/` 中自动发现的管理控制台并配置界面语言
- `down.js`：统一停机脚本，默认保留 `./data/` 目录数据，追加 `--clean` 时同时清除本地持久化数据
- `lib/docker.js`：容器上下文探测、Compose 调用、数据目录初始化与健康等待公共逻辑
- `lib/env.js`：命令行解析、`.env` 随机凭据生成（权限 `0600`）与连接信息输出
- `lib/lang.js`：宿主机系统语言探测与控制台语言映射
- `.env.example`：环境变量示例，含镜像标签与宿主机回环映射端口
- `conf/anydb.nt`：容器内主服务配置模板，默认开启 PG、MariaDB、Valkey 与管理端口

## 本机一站式开发环境

适合日常本地开发与联调，同时拉起 `anydbd` 与内置管理控制台：

```bash
./dev.js
```

常用参数说明：

- `--pull`：启动前从公网仓库拉取最新镜像
- `--no-open`：完成初始化后不自动打开浏览器标签页
- `--context`：显式指定容器引擎上下文名称
- `--lang`：手动指定控制台界面语言代码

停止环境：

```bash
# 仅停止并删除容器，保留持久化数据与本地密码配置
./down.js

# 停止容器并同时清空持久化数据目录
./down.js --clean
```

## 启动最简单节点

仅需基础数据库与缓存服务时，直接执行 `./up.js` 或原生 Docker Compose 命令：

```bash
./up.js
```

也可通过原生 Docker Compose 启动：

```bash
mkdir -p data/anydb
docker compose up -d
```

查看运行状态与健康探测：

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

连接各兼容协议端口（密码见 `./up.js` 输出或 `.env`）：

```bash
# 连接 PostgreSQL 协议端口
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# 连接 MariaDB 协议端口
mysql -h 127.0.0.1 -P 3306 -u anydb

# 连接 Valkey 协议端口
redis-cli -h 127.0.0.1 -p 6379 -a <ANYDB_VALKEY_PASSWORD> PING
```
