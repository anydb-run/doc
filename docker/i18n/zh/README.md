# AnyDB 容器编排与本机开发环境

提供分层拆分的 AnyDB 最简部署编排与本机一站式开发调试环境，开箱挂载持久化数据卷，并同时集成免密 pgAdmin 4 与 phpMyAdmin 控制台且按宿主机系统语言自动配置界面语言。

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

## 存储镜像

部署集群时，Compose 从 `image/release.yaml` 读取固定提交对应的 `anydb/pd` 和 `anydb/tikv`，缺少镜像时自动拉取。日常使用无需编译源码。TiDB 只用于压测对照。

PD 和 TiKV 共用 `image/Dockerfile`，与 AnyDB 使用相同的 `gcr.io/distroless/cc-debian13:nonroot` 基础镜像。运行层只添加服务程序、健康检查用的 `curl` 和缺少的动态库。两个镜像共享健康检查层，均不带命令解释器或包管理器。

TiKV 构建阶段从 `liburing-dev` 取得 `liburing.a`，由 [rust-rocksdb](https://github.com/tikv/rust-rocksdb/pull/849) 传给 Cargo 静态链接。构建脚本核对 CMake 选中的静态库和 Cargo 链接指令，并用同一份库做读写测试。运行镜像无需安装 `liburing.so`。宿主机和容器仍需允许相应的系统调用。

### 本地验证

只改运行环境时，可从构建清单中对应的已发布镜像提取各架构的程序。首次发布新提交时，必须从源码构建，省略 `--skip-build`。构建会核对完整提交号、PD 内核类型，并在最终镜像中运行版本检查。

```sh
./image/publish.sh --skip-build --no-push
```

`--no-push` 将结果载入本机，标签为 `anydb/pd:local` 和 `anydb/tikv:local`。本机需支持多架构镜像存储。若只需按当前架构从源码构建，可运行 `docker compose -f image/compose.yaml build pd tikv`，生成的镜像使用构建清单中的标签。

### 升级与发布

TiKV 源码取自 [AnyDB 维护的 master](https://github.com/3tieto/tikv/tree/master)。构建清单 `image/compose.yaml` 固定完整提交号和镜像标签，`image/Dockerfile` 校验源码压缩包的 SHA-256。构建按 TiKV 的 `Cargo.lock` 下载依赖，无需本地参考源码或额外补丁。

- 在开发仓库执行 `./upgrade.sh tikv` 比较两条主线，用 `./upgrade.sh tikv --apply` 合并官方更新并刷新构建清单。脚本用维护分支提交号的前 12 位生成 `master-<提交号>` 标签。
- PD 和 TiDB 的提交号和版本仍在 `image/compose.yaml` 维护，标签见 `image/release.yaml`。更新时同时核对源码校验和。TiDB 的版本用上游 `NEXT_GEN=1 bash build/compute-tidb-release-version.sh` 核对。
- 运行 `./image/publish.sh --print pd tikv` 核对目标。登录 Docker Hub 后，运行 `./image/publish.sh pd tikv`。PD 和 TiKV 各自的提交标签和 `latest` 指向同一个多架构镜像。只更新运行环境时，加 `--skip-build` 从提交标签提取程序，重新发布这两种标签。
- 从源码构建且省略目标时还会发布 TiDB。TiDB 只发布提交标签。
- 用 `docker buildx imagetools inspect` 核对两种标签的摘要及 `linux/amd64`、`linux/arm64` 架构。验证通过后再将 TiKV 的提交标签写入部署清单 `image/release.yaml`，保留旧标签用于回滚。AnyDB 源码仓库的开发集群默认拉取 `latest`。

## 分区存储引擎

Compose 将 `conf/tikv.toml` 挂载到容器的 `/tikv.toml`。单独运行镜像时也需要挂载配置并指定 `--config=/tikv.toml`。

- `partitioned-raft-kv` 按区域隔离存储，沿用当前引擎默认的 10 GiB 区域分裂阈值，在大区域内按桶统计访问。状态接口 `/engine_type` 返回 `partitioned-raft-kv`，配置接口 `/config` 显示同义名称 `raft-kv2`。
- 保留第二代接口和过期清理。异步提交与一阶段提交的预写可在 Raft 提交后提前应答。启用自适应批处理、读线程池伸缩、配额自动调节和资源组公平调度。
- 关闭堆内存采样，排查内存问题时可重新开启。

旧引擎留下的 `./data/tikv/db` 即使为空也会让 TiKV 选择旧引擎。`./up.js` 和 `./dev.js` 遇到该目录会停止启动。切换引擎前先停机，保留所需数据，再用成对的空目录 `./data/pd` 和 `./data/tikv` 初始化。日常重启可直接复用分区引擎的数据。`./down.js --clean` 会同时删除管理面板数据。

### RocksDB 读写配置

- 新写入的表文件采用格式 5 和 XXH3 校验。已有 CRC32C 文件可继续读取，随正常压实逐步更新。调整这些参数后重启 TiKV 即可，无需清空目录。
- 写入列族存放多版本记录和短值，块大小设为 16 KiB，减少点查未命中缓存时载入的数据量。默认列族保留 32 KiB 块。较小的块会增加索引项，连续扫描时也可能需要读取更多块。
- 默认列族和写入列族只在刷盘时预热缓存。刷盘和浅层压实使用布隆过滤器。当前 TiKV 将 `ribbon-filter-above-level = 6` 换算为从第 5 层起使用 Ribbon，默认列族仍可跳过最底层过滤器。锁列族保留布隆过滤器。
- Ribbon 减少常驻过滤器占用，构建时需要更多计算和临时内存。压实期间内存紧张时，可移除两个 `ribbon-filter-above-level` 配置项并重启。缓存、写缓冲和后台线程沿用 TiKV 按容器资源计算的预算。

可在运行中查看有效配置。修改配置文件后，需要让各节点重新加载。

```sh
docker compose exec -T tikv curl -fsS http://127.0.0.1:20180/config
```

### TiKV 批量读取权限

`docker-compose.yml` 仅为 TiKV 加载 `seccomp/tikv.json`。复制部署文件时请保留 `seccomp` 目录。该文件基于 [Moby 默认策略](https://github.com/moby/profiles/blob/8c7b0d245fcc96dcb12ded02e1c2a976933cda90/seccomp/default.json)，只新增 `io_uring_setup` 和 `io_uring_enter`，无需特权模式。自定义策略会替换 [Docker 默认策略](https://docs.docker.com/engine/security/seccomp/)。如已有更严格的策略，请在原策略中审核并添加这两项，升级 Docker 时同步核对上游规则。

新部署默认设置 `ANYDB_TIKV_IO_URING=1`。已有部署若在 `.env` 中设置了 `0`，需改为 `1`。在运行中的集群更新配置后，按原部署方式重建 TiKV。单节点重建期间服务会短暂中断，数据目录保持不变。

```sh
docker compose up -d --no-deps --force-recreate --wait tikv
docker compose logs tikv | grep 'TiKV io_uring probe' | tail -1
```

- `enabled (rc=0)` 表示探测读取成功。确认业务是否用上批读，需在启动后单独统计 `io_uring_enter` 调用。
- `synchronous fallback` 表示探测失败，继续同步读取。检查宿主机内核和容器运行时限制。不要关闭 seccomp。
- 将 `ANYDB_TIKV_IO_URING` 设为 `0` 并重建可停用探测和批读。如需一并收回权限，删除 TiKV 的 `security_opt` 配置后再重建，恢复 Docker 默认策略。

RocksDB 的批读（`MultiRead`）在同一次调用中提交请求并等待完成。迭代器异步读取由 `ReadOptions.async_io` 单独控制，TiKV 沿用默认值 `false`。开启批读不会改变这个选项。

扫描预读独立控制，默认关闭。`ANYDB_TIKV_SCAN_READAHEAD=1` 允许不限定前缀且不填充缓存的全序扫描跨表文件沿用预读进度。

调整预读前，先区分单个文件内的预读和跨文件扫描。以下接口供代码调用，不能直接写入 `tikv.toml`。

- [文件内自动预读](https://github.com/tikv/rust-rocksdb/pull/869)可按表选项设置初始窗口、最大窗口和触发前的连续读取次数。短扫描可推迟触发以减少无效读取。长扫描可逐步增大上限，同时观察吞吐、实际读取字节数和点查尾延迟。
- [跨文件预读](https://github.com/tikv/tikv/pull/20492)已纳入维护分支，调用方可按扫描选择是否沿用预读进度，独立于是否填充块缓存。

### 在临时集群验证存储优化

在部署仓库根目录运行以下命令。需要 Docker Buildx、Compose 和 Python 3。构建只加载本机架构的 `anydb/tikv:io-local`，不修改发布标签。验证脚本创建独立网络和临时目录，不映射宿主机端口，也不读写已有集群数据。

```sh
./image/io/build.sh
./image/io/verify.sh
DIRECT_IO=true ./image/io/verify.sh
```

验证脚本写入随机二进制值，检查扫描结果、表文件和分区实际配置，重启后逐键校验摘要与过期状态。脚本默认请求两项读取优化，允许内核不支持时回退。要确认启动和重启均成功启用 io_uring，运行 `REQUIRE_IO_URING=1 ./image/io/verify.sh`。

可用 `TIKV_TEST_IMAGE` 指定已加载的发布镜像，用 `TIKV_TEST_PLATFORM` 指定 `linux/amd64` 或 `linux/arm64`。跨架构运行需要宿主机支持目标架构。

`DIRECT_IO=true` 只为测试集群的刷盘和压实开启直接 I/O，要求挂载目录支持。前台读和日志同步策略保持不变。

构建时还会在独立 RocksDB 库验证大值分离、快照和回收。当前分区合并只迁移表文件，未处理大值文件编号冲突和索引重写，TiKV 保持大值分离关闭。

## 目录与复用规划

编排配置按最简运行与开发扩展两层拆分，脚本逻辑抽取至公共模块复用，避免在多个文件重复维护相同服务定义与探测代码：

- `docker-compose.yml`：最简核心编排，仅定义元数据调度节点、键值存储节点与主服务，显式挂载持久化数据目录 `./data/pd` 与 `./data/tikv`
- `docker-compose.dev.yml`：开发扩展编排，复用最简核心网络与服务依赖并追加 pgAdmin 4 与 phpMyAdmin 管理控制台，不包含重复的底层节点定义
- `up.js`：最简集群一键启动脚本，自动生成高强度随机密钥并启动核心集群
- `dev.js`：开发环境一键启动脚本，同时拉起最简核心与开发控制台并自动配置控制台语言
- `down.js`：统一停止脚本，默认停止并移除最简与开发全部容器同时保留 `./data/` 数据，附加 `--clean` 参数同时清空本地持久化目录
- `lib/docker.js`：复用容器上下文探测、编排命令拼装、持久化目录初始化与就绪探针逻辑
- `lib/env.js`：复用命令行参数解析、`.env` 随机凭据生成持久化（权限 `0600`）与连接摘要打印逻辑
- `lib/lang.js`：复用宿主机操作系统语言探测与多控制台语言代码映射（pgAdmin 4 与 phpMyAdmin 共用同一探测入口）
- `.env.example`：环境变量示例文件，包含默认镜像标签、宿主机回环映射端口与可选配置项
- `conf/anydb.nt`：容器内主服务配置模板，默认接入同网络内调度节点并开放兼容协议端口
- `conf/pd.toml`：单副本元数据调度配置
- `conf/tikv.toml`：开启第二代接口与过期清理机制的分布式存储配置
- `conf/pgadmin/servers.json`：预置免密连接配置，通过环境变量自动注入后端登录密码

## 本机一键开发环境

适合日常本地研发与联调，同时启动元数据节点、存储引擎、主服务、pgAdmin 4 与 phpMyAdmin：

```bash
./dev.js
```

启动脚本自动完成以下准备：

- 首次运行自动生成仅限当前用户可读的本地环境文件 `.env`，写入随机生成的后端数据库与缓存接入密码，后续重启自动复用
- 自动读取宿主机操作系统界面语言，分别生成 pgAdmin 4 与 phpMyAdmin 的界面语言配置（例如中文环境分别自动配置简体或繁体界面）
- pgAdmin 4 默认启用免登录桌面模式并预置 `AnyDB` 连接条目，无需输入管理账号或数据库密码即可直接打开库表管理界面
- phpMyAdmin 默认指向同网络内 `anydb:3306` 与自动匹配语言界面；若已初始化对应账户，在 `.env` 配置 `ANYDB_MARIADB_USER`（及可选 `ANYDB_MARIADB_PASSWORD`）后重跑 `./dev.js` 即可直接免密进入
- 启动就绪后在桌面环境自动打开浏览器，并打印全部协议连接命令、控制台入口与缓存访问密码

常用参数说明：

- `--pull`：启动前拉取所选服务的镜像，包括 PD 和 TiKV
- `--no-open`：完成启动与语言配置后不自动拉起浏览器窗口
- `--context`：显式指定容器引擎上下文名称，未指定时自动探测可用守护进程
- `--lang`：手动覆盖界面语言代码，未指定时按宿主机系统语言自动匹配

停止环境：

```bash
# 仅停止并移除容器，保留持久化数据与本机密码配置
./down.js

# 停止容器并同时清除持久化数据目录
./down.js --clean
```

## 启动最简集群

仅需要基础数据库与缓存服务（无需图形控制台）时，可直接运行最简启动脚本或标准 Docker Compose 命令：

1. 一键启动最简集群（自动生成随机凭据与数据目录）：

```bash
./up.js
```

或直接使用原生 Docker Compose 启动（未初始化 `.env` 时使用示例默认密码）：

```bash
mkdir -p data/pd data/tikv
STORAGE_USER="$(id -u):$(id -g)" docker compose up -d
```

在 Linux 和 macOS 上，启动脚本默认用当前用户和组写入挂载目录。可在 `.env` 中设置 `STORAGE_USER=用户编号:组编号` 覆盖默认值。迁移前先停机备份，确认该用户可以读写已有文件。旧目录不会自动迁移。

2. 数据目录映射

- `./data/pd` 挂载至调度节点容器目录 `/pd-data`，持久保存集群拓扑与时间戳状态
- `./data/tikv` 挂载至存储节点容器目录 `/tikv-data`，持久保存底层键值与日志数据

编排默认仅绑定宿主机回环地址 `127.0.0.1`；如需开放外部网络或投入生产部署，请在 `.env` 单独配置高强度 `ANYDB_PASSWORD` 与 `ANYDB_VALKEY_PASSWORD` 并妥善保管接入边界。

3. 检查集群状态与探针接口：

```bash
docker compose ps
docker compose exec -T tikv curl -fsS http://127.0.0.1:20180/engine_type
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. 连接各兼容协议端口（密码请查看 `./up.js` 输出或 `.env`）：

```bash
# 连接 PostgreSQL 协议端口
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# 连接 MariaDB 协议端口
mysql -h 127.0.0.1 -P 3306 -u anydb

# 连接 Valkey 协议端口（带认证密码）
redis-cli -h 127.0.0.1 -p 6379 -a <ANYDB_VALKEY_PASSWORD> PING
```

## 镜像源码与公网发布

多架构轻量运行时镜像基于 Debian 极简非特权动态运行环境打包，对应构建脚本与描述文件维护于主源码仓库的容器打包子目录：[GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) 与 [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb)。
