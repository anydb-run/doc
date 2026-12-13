# AnyDB 容器镜像构建与公网发布

提供面向 AnyDB 的多架构容器镜像定义、基础服务配置以及自动化编译推送工具。

镜像基于极简动态运行时底座封装，在缩减体积的同时保留动态加载外部扩展模块的能力，开箱即可对接分布式键值存储集群并提供兼容协议服务。

## 目录说明

- `.dockerignore`：构建上下文白名单，仅放行交叉编译产物与默认配置目录
- `Dockerfile`：面向跨架构产物打包的轻量运行时镜像定义
- `Dockerfile.source`：面向无交叉编译环境的独立多阶段源码构建定义
- `dist.js`：基于 Bun 的跨架构编译、公网仓库推送与简介页同步脚本
- `conf/anydb.nt`：打包进镜像的默认服务端配置模板

## 快速启动容器集群

日常体验、演示编排与含管理控制台的本机一键开发环境已拆分为独立子仓库，请直接克隆该部署仓库启动：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 启动轻量演示集群（自动挂载 ./data/pd 与 ./data/tikv）
mkdir -p data/pd data/tikv
docker compose up -d

# 或使用一键开发调试脚本启动含内置控制台的完整本机环境
cd dev && ./up.js
```

无法访问 GitHub 时可改用 AtomGit 地址克隆：`https://atomgit.com/anydb/docker.git`。更多目录与选项说明见 [容器部署仓库](https://github.com/anydb-run/docker)。

## 镜像选型与构建策略

- 运行底座采用 [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) 非特权变体，仅保留最小运行时动态库与证书，剔除命令解释器与包管理器，同时保留动态加载外部扩展的能力
- 编译期启用全量链接时优化、单编译单元、直接中止异常策略与符号裁剪，在宿主机经交叉编译产出双架构可执行文件后直接装入底座镜像
- 处理器指令基线方面，桌面及服务器平台要求支持 AVX2 与 AES 指令集，嵌入式与高密度服务器平台要求支持扩展加密与向量指令集

## 编译与发布到公网

### 环境要求

- 运行发布脚本所需的 Bun 运行时
- 工具链配置指定版本的夜间版 Rust 编译器及标准库源码组件
- 用于跨架构交叉编译的 Zig 与包装构建器
- 已提前完成目标公共镜像仓库认证登录的容器引擎环境

### 一键发布流程

进入镜像打包目录后，可按需执行预览、正式公网推送、仅更新简介页或本地单架构验证：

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
- `--readme`：显式指定用于更新 Docker Hub 仓库简介页的文档路径（默认优先使用部署仓库根文档，超限时回退至内置纯英文源文档）
- `--readme-only`：仅同步更新 Docker Hub 仓库简介页，跳过编译与镜像推送
- `--no-readme`：推送镜像后跳过同步 Docker Hub 仓库简介页
- `--dry-run`：仅打印解析结果与指令计划，不触发真实编译或镜像推送

### 独立源码多阶段构建

在无预装交叉编译器的持续集成环境，可在主代码工作区根目录运行标准多阶段描述文件完成打包推送：

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
