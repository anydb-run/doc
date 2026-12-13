# AnyDB 容器化部署与镜像发布

提供面向 AnyDB 的多架构容器镜像、本地演示编排集群以及公网发布工具。

镜像基于最小动态运行时封装，兼顾紧凑体积与外部扩展能力，开箱即可对接 TiKV 集群体验 PostgreSQL、MariaDB 与 Valkey 协议服务。

## 目录说明

- `.dockerignore`：构建上下文白名单，仅放行编译产物与默认配置目录
- `.env`：演示编排使用的默认镜像标签与宿主机映射端口环境变量
- `Dockerfile`：面向跨架构产物打包的轻量运行时镜像定义
- `Dockerfile.source`：面向无交叉编译环境的独立多阶段源码构建定义
- `dist.js`：基于 Bun 的跨架构编译与公网仓库推送脚本
- `docker-compose.yml`：单节点演示集群编排文件，显式挂载持久化数据目录
- `conf/anydb.nt`：容器内主服务配置模板，默认对接同网络内的 PD 节点
- `conf/pd.toml`：单副本 PD 服务配置
- `conf/tikv.toml`：开启第二代接口与 TTL 的 TiKV 存储配置

## 镜像选型与构建策略

- 运行底座采用 [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) 非特权变体，仅保留最小运行时动态库与证书，剔除命令解释器与包管理器，在缩减体积的同时保留动态加载外部 PostgreSQL 扩展的能力
- 编译期启用全量链接时优化、单编译单元、直接中止异常策略与符号裁剪，在宿主机经交叉编译产出双架构可执行文件后直接装入底座镜像
- 处理器指令基线方面，桌面及服务器平台要求支持 AVX2 与 AES 指令集，嵌入式与高密度服务器平台要求支持扩展加密与向量指令集

## 启动演示集群

以下编排会同时拉起元数据调度节点、分布式键值存储节点以及主服务，并将持久化数据目录直接挂载至宿主机工作目录，便于观察磁盘写入并在重建容器后保留状态。

1. 创建宿主机持久化挂载目录并后台启动集群：

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. 宿主机与容器数据卷映射关系如下：

- `./data/pd` 挂载至调度节点 `/pd-data`，用于持久保存集群拓扑与时间戳分配状态
- `./data/tikv` 挂载至存储节点 `/tikv-data`，用于持久保存底层键值与日志数据

演示编排默认仅绑定宿主机回环地址 `127.0.0.1`，并通过环境变量 `ANYDB_VALKEY_ALLOW_NO_PASSWORD` 允许本地快速试用免密接入协议；生产部署请移除该环境变量并改为设置 `ANYDB_VALKEY_PASSWORD`。

3. 检查集群健康状态与内置探测探针：

```bash
# 查看容器运行与健康检查状态
docker compose ps

# 运行内置诊断工具，校验元数据节点、存储引擎与协议监听连通性
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# 访问管理端健康与存活探针
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. 连接各协议监听端口进行读写体验：

```bash
# 连接 PostgreSQL 协议端口
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# 连接 MariaDB 协议端口
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# 连接 Valkey 协议端口
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. 查看持久化目录、停止与重置数据：

```bash
# 检查宿主机挂载目录下的持久化数据文件
ls -lh data/tikv data/pd

# 仅停止并卸载容器，保留宿主机磁盘数据以便下次恢复
docker compose down

# 需要全新初始化集群时清理本地数据目录
rm -rf data/pd data/tikv
```

若宿主机启用了独立命名的守护进程上下文，请附加 `--context` 参数或导出对应环境变量后再运行编排命令。

## 编译与发布到公网

### 环境要求

- 运行发布脚本所需的 Bun 运行时
- 工具链配置指定版本的夜间版 Rust 编译器及标准库源码组件
- 用于跨架构交叉编译的 Zig 与包装构建器
- 已提前完成目标公共镜像仓库认证登录的容器引擎环境

### 一键发布流程

进入容器目录后，可按需执行预览、正式公网推送或本地单架构验证：

```bash
cd anydb/docker/anydb

# 预览识别到的上下文、仓库名、版本号与待执行命令序列
./dist.js --dry-run

# 交叉编译双架构产物，制作混合清单镜像，推送至公网仓库并同步英文简介页
./dist.js

# 仅同步仓库英文简介页至 Docker Hub，不触发镜像编译与推送
./dist.js --readme-only

# 仅在本地构建当前架构镜像用于验证，不向公网推送
./dist.js --no-push --platforms linux/arm64
```

常用脚本选项说明：

- `--image`：覆盖目标镜像仓库名称，未传时优先读取环境变量或当前已登录账号默认仓库
- `--tag`：追加指定发布的镜像标签，缺省同时发布版本标签、版本加提交摘要标签与默认最新标签
- `--platforms`：覆盖目标构建平台列表，默认涵盖常见个人电脑与云主机处理器架构
- `--glibc`：覆盖目标基础库最低兼容版本后缀
- `--context`：显式指定容器引擎上下文名称，未传时自动逐一探测存活节点
- `--builder`：覆盖多架构构建器实例名称
- `--skip-build`：跳过编译器构建步骤，直接复用本地目标目录中已有的发行产物重新封包
- `--no-push`：关闭公网推送动作，单平台构建时直接装入本地镜像库
- `--readme`：显式指定用于更新 Docker Hub 仓库简介页的 Markdown 文件路径（默认优先使用根目录英文文档，超限时回退至纯英文源文档）
- `--readme-only`：仅同步更新 Docker Hub 仓库简介页，跳过编译与镜像推送
- `--no-readme`：推送镜像后跳过同步 Docker Hub 仓库简介页
- `--dry-run`：仅打印解析结果与指令计划，不触发真实编译或镜像推送

### 独立源码多阶段构建

在无预装交叉编译器的持续集成环境，可在代码工作区根目录运行标准多阶段描述文件完成打包推送：

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
