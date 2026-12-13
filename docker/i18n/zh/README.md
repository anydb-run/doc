# AnyDB 容器编排与本机开发环境

提供用于快速启动 AnyDB 演示集群与本机一站式开发调试环境的容器编排配置，开箱挂载持久化数据卷并接入内置管理控制台。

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

- `.env.example`：演示集群环境变量示例文件，包含默认镜像标签、宿主机回环映射端口与示例凭据
- `docker-compose.yml`：轻量演示集群编排文件，按序拉起元数据调度节点、键值存储节点与主服务
- `conf/anydb.nt`：容器内主服务配置模板，默认接入同网络内的调度节点并开放兼容协议端口
- `conf/pd.toml`：单副本元数据调度配置
- `conf/tikv.toml`：开启第二代接口与过期清理机制的分布式存储配置
- `conf/pgadmin/servers.json`：预置无密码连接参数列表，通过环境变量自动注入后端登录密码
- `dev/docker-compose.yml`：本机开发调试编排文件，在演示集群基础上集成无登录控制台服务
- `dev/up.js`：一键初始化密钥与系统语言并启动全套开发服务的脚本
- `dev/down.js`：停止开发集群容器的脚本，默认保留本地持久化数据目录

## 本机一键开发环境

适合日常本地研发与联调，同时启动元数据节点、存储引擎、主服务与内置管理控制台：

```bash
cd dev
./up.js
```

启动脚本自动完成以下准备：

- 首次运行自动生成仅限当前用户可读的本地环境配置文件，写入随机生成的后端数据库与缓存接入密码，避免凭据直接暴露在命令行参数或仓库历史中
- 自动读取宿主机当前操作系统界面语言并写入控制台偏好配置，无需手动切换语言或输入控制台登录账号
- 已在控制台预置连接条目，无需手动填写主机地址与数据库密码即可直接打开库表管理界面
- 启动就绪后在桌面环境自动打开浏览器访问控制台，并打印全部协议连接命令与缓存访问密码

常用参数说明：

- `--pull`：启动前从公网镜像仓库拉取最新版本镜像
- `--no-open`：完成启动与语言配置后不自动拉起浏览器窗口
- `--context`：显式指定容器引擎上下文名称，未指定时自动探测可用守护进程
- `--lang`：手动覆盖界面语言代码，未指定时按宿主机系统语言自动匹配

停止开发集群：

```bash
# 仅停止并移除容器，保留持久化数据与本机密码配置
./down.js

# 停止容器并同时清除持久化数据目录
./down.js --clean
```

## 启动演示集群

以下编排适用于最小化验证或服务器试跑，将持久化目录显式挂载至宿主机工作目录：

1. 创建持久化挂载目录并后台启动：

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. 宿主机与容器数据卷映射关系如下：

- `./data/pd` 挂载至调度节点容器目录 `/pd-data`，持久保存集群拓扑与时间戳状态
- `./data/tikv` 挂载至存储节点容器目录 `/tikv-data`，持久保存底层键值与日志数据

演示编排默认仅绑定宿主机回环地址，并通过环境变量启用本地快速试用免密接入；如需开放公网或投入生产环境，请参考示例环境文件独立配置访问凭据并移除免密开关。

3. 检查集群状态与探针接口：

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. 连接各兼容协议端口进行试用：

```bash
# 连接 PostgreSQL 协议端口
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# 连接 MariaDB 协议端口
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# 连接 Valkey 协议端口
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. 检查磁盘写入、停止或重置数据：

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## 镜像源码与公网发布

多架构轻量运行时镜像基于 Debian 极简非特权动态运行环境打包，对应构建脚本与描述文件维护于主源码仓库的容器打包子目录：[GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) 与 [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb)。
