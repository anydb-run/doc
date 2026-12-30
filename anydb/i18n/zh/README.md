<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="点击试用 AnyDB 分布式数据库" />
    </picture>
  </a>
</p>

# AnyDB

人工智能时代，数据库的主要使用者，正在从人类变成智能体。

一次对话、一个任务、一次应用生成，数据库随时随地创建，持续增长。

这种无限数据库的新模式，直接击穿了传统数据库架构：

- 扛不住的海量微库：

  传统数据库按实例分配进程、共享内存与连接池，空跑也要占用大量内存。

  面对随时创建、长期休眠的无限微库，硬件捉襟见肘，望洋兴叹。

- 运维复杂度高：

  随着开发成本不断降低，「一句话做一个网站」成为常态。

  给智能体搭建环境、配置密钥，正在成为新的运维成本。

  数据库、对象存储、域名、证书、邮件与定时任务，等等等等。

  多套服务各自为政，维护成本高。

- 可扩容性受限：

  以 [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) 为代表的方案基于 SQLite 与对象存储构建，虽然起步轻，但单库容量上限只有 10 GB，写入也受限于单点串行。

  一旦某个随手创建的应用流量暴涨、数据激增，很快就会撞上容量与吞吐的架构天花板。

新的时代，需要新的架构。

AnyDB 为此而生，基于 Rust 从零开始构建。

## 技术架构

AnyDB = 对象存储 + 数据库 + 无服务器函数运行时 + 定时任务 + 邮件服务器 + 证书自动化申请 + 域名解析 + …

### 对象存储层

对象存储层是整个系统的持久化底座，采用对等节点设计，不依赖外部服务即可建立共识，基于纠删码与分层透明压缩存储数据，支持不停服在线热扩容。

#### 兼容 S3 协议

- 标准接口开箱即用：

  对外原生兼容 S3 协议，支持签名鉴权、分片上传、版本控制、服务端加密、访问策略、跨域配置与生命周期自动过期清理。

  现有各语言 S3 客户端与工具无需改动即可直接接入。

- 大小对象一体优化：

  小对象在写入前自动打包归并，避免海量小文件撑爆索引；大对象采用流式读写，不把整份文件缓存在内存。

  存储桶与对象元数据复用分布式键值层，实际数据块直落对象存储层。

#### 纠删码存储

- 按集群规模灵活配置：

  纠删码把一份数据切成 `K` 份数据块，再算出 `M` 份校验块，一共 `K+M` 份分片，分散存到不同节点或硬盘上。

  无论损坏的是数据块还是校验块，只要同时损坏不超过 `M` 份，靠剩下的任意 `K` 份分片就能完整反算出原始数据。

  例如 `2+1` 共 3 份，坏掉任意 1 份，剩下 2 份即可恢复；`4+2` 共 6 份，同时坏掉任意 2 份也能完整恢复。

  单机默认直写（`1+0`），零额外冗余。

  集群节点越多，校验块就能分摊到更多数据块上，单位有效存储成本越低。

  3 节点小集群可配 `2+1`，只需要 1.5 倍空间，比三副本省 50% 硬盘；6 盘以上可配 `4+2`，在同样 1.5 倍空间下能同时容忍两块盘故障；10 盘以上的大集群可配 `8+2` 或 `16+4`，只需要 1.25 倍空间，比三副本省 58% 以上硬盘。

- 慢盘跳过与并发读取：

  系统实时跟踪每块硬盘的健康状况，遇到慢盘或故障盘自动跳过。

  读取时多盘并发拉取，只要凑齐 `K` 份分片就立刻拼回完整数据，不被单块慢盘拖慢整体响应。

- 后台自愈与自动让路：

  后台定期巡检并修复损坏或缺失的数据分片。

  检测到线上读写繁忙时，自愈任务自动降速让路，不抢占业务带宽。

#### 分层透明压缩

- 冷热分级压缩：

  底层整合了纯 Rust 实现的 `mzstd`（Zstandard）与 LZ4。

  热数据走极速压缩保延迟，温冷数据走高压缩比 `mzstd` 并支持共享字典；对数据库记录、JSON、日志和文本等常见数据，通常还能再省下 50% 至 75% 空间。

- 自动跳过不可压数据：

  自动识别 JPEG、PNG、WebP、MP4、GZIP 等已压缩格式以及加密高熵数据，压不动就直接原样落盘，不浪费 CPU；压缩收益极小时也自动存原文。

- 叠加降本：

  纠删码配合透明压缩，相比传统未压缩三副本方案，常见文本与结构化数据的硬盘占用通常可降到原来的四分之一到八分之一。

#### 在线热扩容与优雅下线

- 新增池在线升级（如 `2+1` 升 `8+2`）：

  既有存储池的 `K+M` 落盘锁定，扩容不需要推倒旧盘重算数据。

  集群从小规模扩大后，只需将新机器按更省空间的宽比例（如 `8+2`）编成新池，系统预检全部新节点在线、盘数匹配且地址无冲突后即可原子上线，全程不停服。

  各节点后台持续监听集群拓扑变化，节点增删或更换地址时自动热刷新连接，无需重启服务。

- 按权重引流新数据：

  每个池可独立调整写入权重。新池上线后调高权重，新增数据就会自动流向更省空间的新池，老数据留在原池照常读取。

- 限速排空与安全退役老池：

  需要退役旧的 `2+1` 池或淘汰旧机器时，把老池权重设为 0 进入排空状态。

  后台会限速把老数据搬迁到新池，支持断点续传和内容校验，切换索引后再删除旧数据；遇到并发写入自动避让，搬空后即可安全退役老池或回收旧机器。

#### 共识协议与一致性路由

- QuePaxa 见证共识：

  基于自研 [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) 管理集群成员、分片归属与主备切换，不依赖独立的元数据集群。

  正常情况下一轮网络往返即可确认提交；遇到网络抖动或节点故障时自动切换收敛，避免脑裂。

- MementoHash 一致性路由：

  基于 [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) 把分片均匀映射到各个节点，无需维护笨重的虚拟节点环。

  新增或下线节点时只迁移受影响的那一小部分数据，避免扩容引发全网数据大搬家。

#### 本地目录与 Linux 裸盘直写

开发与轻量部署直接读写本地目录，开箱即用。

Linux 生产集群可直接接管裸硬盘，绕过文件系统减少额外开销。

### 关系数据库层

在对象存储层之上，构建原生兼容 PostgreSQL 的分布式关系数据库，兼顾单机轻量化与水平扩容能力。

#### 兼容 PostgreSQL

- 原生协议与生态兼容：

  直接兼容 PostgreSQL 线协议，可用 `psql` 与各语言现有驱动无缝连接，无需改写业务代码。

  支持完整事务、查询优化、在线改表与逻辑复制；除作为独立主库运行外，也可订阅现有 PostgreSQL 逻辑复制流用于备份、只读分流或平滑迁移。

- 开箱即用的内置插件：

  我们用 Rust 重写了以下常用 PostgreSQL 插件，直接内置在引擎中，无需安装外部动态库，执行 `CREATE EXTENSION` 即可启用：

  - [pgvector](https://github.com/pgvector/pgvector)：向量存储与相似度检索，用于智能体记忆与语义搜索。
  - [pg_cron](https://github.com/citusdata/pg_cron)：数据库内置定时任务，用标准 Cron 语法定期执行 SQL。
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)：基于三元组的文本模糊匹配与相似度检索。
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html)：哈希、加密与密码摘要等常用加解密函数。
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html)：生成多种标准格式的全局唯一标识 UUID。
  - [citext](https://www.postgresql.org/docs/current/citext.html)：忽略大小写的字符串类型，常用于邮箱与用户名。
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html)：去除多语种字符重音符号，便于统一检索。
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html)：计算字符串编辑距离与读音近似度。
  - [hstore](https://www.postgresql.org/docs/current/hstore.html)：在单列内存储轻量键值对集合。

  此外，引擎原生支持中文及多语言全文检索，同时提供原生 C 扩展兼容层，可按需加载外部 PostgreSQL 插件。

#### 建在对象存储上的键值引擎

- 面向对象存储的分布式引擎（参考 [SlateDB](https://github.com/slatedb/slatedb)）：

  传统数据库直接把表和索引写成一堆本地文件，受限于单机容量和文件句柄数量。

  AnyDB 参考 [SlateDB](https://github.com/slatedb/slatedb) 的思路，把分布式 LSM 引擎直接建在对象存储层之上：写入先落预写日志，数据刷盘后形成不可变有序数据文件与版本清单，全部沉淀到对象存储层。

  相比传统三副本分布式数据库（数据存三份副本、三份各自重复合并），直接落在对象存储层天然继承纠删码与透明压缩优势，硬盘占用省下一半以上，也消除了多副本重复合并带来的额外写入与算力浪费。

  后台数据文件合并与垃圾回收只需执行一次，还能拆给独立进程 `anydb-compactd` 部署在廉价机器上异步完成，不抢占在线查询的 CPU 与磁盘带宽。

- 对象存储与数据库引擎融合，省去远程调用开销：

  市面上常见的「数据库加云对象存储」方案，每次日志落盘或冷数据回源都要走 HTTPS 调用外部 S3 服务，经过域名解析、加密握手、签名鉴权与网关转发，单次请求通常需要 10 至 50 毫秒，长尾常达 50 至 150 毫秒以上，高频写入还会产生可观的接口调用账单。

  AnyDB 把对象存储与数据库引擎做到了一套系统里，彻底绕开外部 S3 网关链路：

  单机或存算混部节点上，数据库引擎在同一个进程内直接调用对象存储层，零网络序列化开销，直接走本地 NVMe 读写，单次往返在 0.1 至 0.5 毫秒级别。

  多节点集群中，即便跨机器读写，节点之间也走轻量 QUIC 二进制长连接直连通信（内网默认免加密直传配合 CRC32C 校验，跨公网按需开启双向 TLS 加密认证），局域网内往返通常在 0.5 至 2 毫秒左右。

  综合估算，相比外接云对象存储的架构，AnyDB 在事务日志同步落盘和冷查询回源这两条核心路径上，延迟通常可降低 10 到 50 倍（从数十毫秒降至亚毫秒或 1 至 2 毫秒），同时完全省去外部对象存储的按次请求费用。

  在 8 核 YCSB 基准实测中，端到端 SQL 点查中位延迟约 0.13 毫秒，读写混合负载中位延迟约 0.86 毫秒，整体响应接近本地数据库水平。

#### 两级混合缓存与按需冷读

- 内存加本地盘两级混合缓存（参考 [foyer](https://github.com/foyer-rs/foyer)）：

  为了既有对象存储的低成本与无限容量，又有本地数据库般的低延迟，引擎参考 [foyer](https://github.com/foyer-rs/foyer) 实现了每核无锁的两级混合缓存。

  第一级使用内存中的 `S3-FIFO` 缓存，第二级使用本地 NVMe 区域盘缓存，并通过频率过滤器只让反复访问的热点数据块入盘，避免偶发的大表扫描把热缓存冲空。

  同一数据块的并发回源请求还会自动合并去重，防止热点失效引发缓存击穿。

- 细粒度按需冷读：

  冷查询未命中缓存时，无需下载整个数据文件。

  点查按默认 16 KB 数据块（可调 4 KB 至 64 KB）精确范围拉取，首次读取冷文件尾部时按 64 KB 一次合并拉回索引与过滤器。

  范围扫描则把相邻块自动合并为最大 1 MB 的连续读取，兼顾冷启动延迟与顺序吞吐。

#### 无状态计算与持久化保证

- 计算层无状态，随时扩缩容、宕机无负担：

  负责连接与查询执行的 SQL 网关完全无状态，本地不存任何持久数据，可以按流量随时增减节点。

  承载分片读写的键值计算节点同样不依赖本地盘保存权威数据：内存写缓冲、两级缓存都只是可随时丢弃的加速层，节点仅通过带租约的独占权服务分片。

  任何计算节点意外断电、被杀掉或直接下线，都不需要人工抢救或拷贝本地盘。

  旧节点租约到期（默认 15 秒，可按需配置）或主动停机交接后，集群内其他节点自动接管分片：先在对象存储层原子递增纪元号立起栅栏，直接拒绝旧节点可能残留的延迟写入，防止脑裂；再从对象存储读取最新清单并重放未刷盘日志，即可迅速恢复服务。

- 持久化保证（已提交事务零丢失）：

  关系数据库的所有事务提交——无论是单分片还是跨分片——都强制走同步组提交路径：多个并发事务的预写日志合并成批，必须等待持久化写入对象存储层并收到确认后，才向客户端返回提交成功。

  多节点集群下，日志会经过底层多机冗余落盘；只要客户端收到 `COMMIT` 成功，即便计算节点下一毫秒断电，已提交数据也绝不丢失（零数据丢失），未提交事务则在故障恢复后自动回滚。

  底层键值引擎同时也保留了可选的异步批量落盘模式，供能容忍极短窗口丢数据、追求极致吞吐的缓存类场景按需选用，而标准 SQL 事务默认严格保证同步落盘。

#### 分布式事务实现

- 无中心授时与多版本快照：

  AnyDB 不依赖独立的中心授时服务器，避免了中心单点瓶颈与跨节点取时间戳的额外往返。

  每个节点使用混合逻辑时钟（HLC）生成全局单调递增的版本时间戳，所有数据按键加时间戳多版本保存，读请求直接读取对应快照版本，读写互不阻塞。

- 本地写缓冲与轻量保存点：

  事务执行期间的修改先缓存在本地覆盖层，提交前不污染底层存储。

  嵌套 `SAVEPOINT` 与局部回滚只撤销该子事务自身修改的键，开销与子事务改动量成正比，适合复杂业务逻辑与异常处理。

- 单分片零协调快速路径：

  绝大多数单库或单分片事务无需启动复杂的两阶段提交。

  提交时如果所有修改落在同一个分片，引擎直接在分片内串行校验写冲突与前置条件，通过一次同步组提交写入日志即原子生效，没有额外事务状态记录，也没有跨节点协调开销。

- 跨分片按需两阶段提交：

  当一个事务同时修改多个分片时，自动升级为以主键作为单一原子提交点的两阶段提交：

  第一阶段（准备）：并发向所有参与分片写入持久化的意图锁（记录主键位置与过期时间）和待定记录并同步落盘；任一分片发现冲突则立即中止并清理意图锁。

  第二阶段（主键原子提交）：向主键所在分片写入已提交状态与提交时间戳并同步落盘。这一步一旦成功，整个分布式事务即宣告原子生效；即便协调节点此时崩溃，后续读到残留意图锁的请求也会自动查询主键状态，推进提交或清理过期锁。

  第三阶段（从分片生效）：并发将其他参与分片的意图锁转为正式数据版本并清理锁记录。

- 完整隔离级别与悲观行锁：

  原生支持 PostgreSQL 标准的 `READ COMMITTED`（默认，每条语句读取最新已提交快照）、`REPEATABLE READ`（事务级快照隔离）以及分布式 `SERIALIZABLE`（提交时校验读集与谓词纪元，防止写偏斜）。

  同时支持 `SELECT ... FOR UPDATE` 与 `FOR SHARE` 悲观行锁，高竞争热点行更新直接排队加锁，避免乐观重试空转。

#### 无限数据库与无限表

原生 PostgreSQL 每建一个库或一张表，都要在文件系统上新建目录、多个物理文件并复制系统目录，占用数 MB 磁盘与可观的常驻内存和文件句柄，建到上万个就会拖垮节点。

在 AnyDB 中，每个组织、数据库和表只是统一有序键空间里的轻量编号前缀，所有行数据、索引与系统目录都以统一键值编码存放。

建库和建表不创建物理文件、不分配独立进程或固定内存池：新建一个空组织或空数据库，磁盘上只增加约 1 KB 元数据；新建一张空表，只增加几百字节表结构元数据。

运行期元数据与数据块按需加载、空闲自动淘汰。即便集群中躺着数百万个智能体创建后长期休眠的数据库与表，无请求时内存开销几乎为零，有请求时即刻响应，业务爆量时同一套底层分片机制自动水平扩容。

#### 远期规划

后续将在同一套底座上扩展 Valkey、MariaDB 与 Oracle 协议支持。

这并非简单把多个数据库塞进同一个进程，而是源于底层的解耦设计：

- 协议与存储执行解耦：

  对象存储、分布式事务键值、索引、全文检索以及通用的 SQL 查询计划与执行器，全部与具体数据库线协议解耦。

  接入新数据库协议，只需实现对应的网络协议与语法方言适配，直接复用经过验证的存储与执行内核。

- 统一的多租户与键空间隔离：

  网络监听、组织隔离、权限校验与实时用量计量从设计之初就按引擎类型抽象，不同协议按独立键空间前缀存放数据、互不干扰。

  未来启用多种数据库协议时，仍只需维护同一套存储集群与运维体系，无需为每种数据库单独部署和备份。

### 无服务器函数运行时层

集成 Cloudflare 开源引擎 [workerd](https://github.com/cloudflare/workerd) 作为无服务器函数运行时，支持直接运行 JavaScript 与 WebAssembly 代码，让智能体和开发者把业务逻辑直接部署在数据旁边。

- 同进程直连数据库、对象存储与邮件：

  函数运行在 AnyDB 同一套服务体系内，通过内置绑定即可直接访问本组织的数据库（只读或读写）、对象存储桶与邮件发送能力。

  业务代码无需再拼装外部连接串和一堆第三方接口密钥，也省去了跨外网网关的额外延迟。

  同时提供加密密钥管理、标准 `fetch` 请求与出站网络策略控制。

- 原子发布与事务事件触发：

  代码包以版本清单原子发布和切换，部署时自动同步关联的定时任务配置。

  内置基于数据库事务发件箱的事件触发机制：业务写库的同时在同一事务内登记触发事件，确保数据提交与函数触发严格一致，投递失败按指数退避自动重试。

- 多租户隔离与资源护栏：

  依托 V8 隔离沙箱运行，按核控制并发实例数，并对单实例内存（默认 64 MB）与单次执行超时（默认 30 秒）设限，防止异常脚本拖垮节点。

### 定时任务层

建在分布式键值底座之上的统一调度层，一份引擎同时覆盖数据库周期任务与无服务器函数定时唤醒，无需再单独部署外部调度系统。

- 兼容 `pg_cron` 与跨服务调度：

  数据库内原生兼容 `pg_cron` 1.6，用标准 SQL 即可管理周期任务与一次性定时任务，并可查询执行历史。

  同一套调度引擎还能按计划直接触发无服务器函数或事件流，适合定期清理数据、定时汇总报表以及智能体定时唤醒。

- 分布式防重跑与故障自愈：

  调度状态持久化在分布式键值分片中，结合分片纪元栅栏与任务租约（默认 30 秒）认领执行。

  每个到期任务在同一时间点只由合法主节点认领一次；如果执行节点中途宕机，租约过期后由其他节点自动接管，既不漏跑也不重复执行。

- 事件驱动唤醒与并发控制：

  调度循环按最早到期时间精确休眠唤醒，新任务写入或分片切换时立即响应，避免高频空轮询消耗 CPU；同时限制单机最大并发数，防止集中触发打垮下游。

### 邮件、证书与域名解析

面向「一句话上线完整网站」场景，按需启用即可补齐网站后端常用的网络与通信基础设施，共享同一套存储与多租户权限体系：

- 邮件服务：按需启用入站收信与出站发信能力，并支持与无服务器函数联动处理邮件。
- 证书自动化申请：集中校验、存储并下发域名 TLS 证书，简化多域名 HTTPS 运维。
- 权威域名解析：内置 UDP/TCP 权威域名解析服务，配合数据库与对象存储一站完成站点托管。

### 多租户治理层

统一的多租户机制贯穿所有协议，让海量组织安全共享同一套集群。

- 轻量隔离：

  按组织与数据库隔离数据空间和权限，空闲组织几乎不占常驻线程与内存。

- 超时与配额：

  支持组织、数据库、角色与会话四级超时限制，统一约束 PostgreSQL 与 S3 的资源配额。

- 实时计量：

  按组织持续统计计算、读写与存储用量，方便直接对接计费与成本分摊。

### 各层如何整合

分层不意味着多套微服务来回转发。AnyDB 通过两套机制把所有能力整合成一个整体。

- 同进程直连与跨节点透明切换：

  单机部署时，各层在同一个进程内直接调用，没有网络序列化开销。

  拆成多台机器后，同一套接口自动切换为节点间 QUIC 网络调用（内网默认免加密 + CRC32C 校验降开销，跨公网启用双向 TLS 加密认证），上层逻辑不变。

- 按需裁剪与目录式角色编排：

  服务端支持编译期按需裁剪模块，运行时只需在配置目录放入对应的 `.nt` 文件即可决定本机角色。

  同一份镜像，既可以启动全能单节点，也可以拆分为纯存储节点、共识见证节点、后台合并节点或无状态协议网关。

## 架构优势

### 高密度微库与极低闲置开销

- 单核极低底噪：

  底层基于自研每核单线程运行时 [hio](https://atomgit.com/anydb/hio)，单核常驻内存低于 64 KB，核内无锁调度。

  在 11 台跨平台真机、103 项基准场景对比中，相对主流 Rust 异步运行时平均提速 ×1.4。

- 海量空闲连接几乎不占内存：

  Linux 上实测 20, 000 条空闲 TCP 连接仅占 311.2 KiB 堆内存，折合每条连接 15 字节（见 [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)）。

  长期空闲的会话会自动脱水休眠，并把空闲物理内存归还操作系统。

- 空闲微库零常驻进程：

  组织与数据库在统一键空间内轻量隔离，不为空闲库分配独立进程或固定内存池，单机即可承载海量休眠库。

### 存储成本大幅下降

- 纠删码叠加透明压缩：

  纠删码先比传统三副本省下 50% 至 58% 以上硬盘空间，再叠加 `mzstd` 与 LZ4 分层透明压缩，结构化与文本类数据的实际硬盘占用可降至传统未压缩三副本的四分之一到八分之一。

- 免去外部对象存储账单：

  数据直接落在自有硬盘上，省去外购云对象存储的请求费与出网流量费。

### 突破单库上限，平滑水平扩容

- 起步极轻，爆量不迁库：

  不同于单库受限于 10 GB 与单点写入的方案，AnyDB 底层天然基于分布式分片存储。

  随手创建的微库在流量暴涨时自动跨分片、跨节点扩展，无需停机拆分或跨引擎迁移。

- 后台合并与在线查询解耦：

  重磁盘的数据合并与回收可剥离到独立低成本机器运行，保障高并发下的查询延迟稳定。

### 一套底座覆盖全栈，降低运维成本

- 告别多套外部服务拼装：

  一份镜像统一承载数据库（含向量与全文检索）、S3 对象存储，以及按需启用的域名解析、证书自动化申请、邮件、定时任务与无服务器函数运行时。

  不再需要在十几个外部云服务间反复配置密钥，围绕单个组织即可统一授权、限额与一键回收。

- 原生保护与按量计量：

  四级超时控制、资源配额与实时用量计量覆盖全协议，既能拦住失控任务，也方便直接按实际消耗计费。

## 单机开发教程

官方镜像发布在 [Docker Hub](https://hub.docker.com/r/anydb/anydb)（`anydb/anydb`），提供 Linux AMD64 与 ARM64 双架构，基于非特权 `distroless` 构建。

镜像内置服务端 `anydbd`、客户端 `anydb` 与默认单节点配置，启动即启用对象存储、PostgreSQL、S3 网关与管理监控接口。

### 一条命令启动

拉取镜像并启动带持久卷的单节点实例，将口令替换为你的密码：

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

默认暴露的本地端口如下：

- `127.0.0.1:5432`：PostgreSQL 协议入口，默认用户名与库名均为 `anydb`。
- `127.0.0.1:9000`：S3 对象存储入口，默认开启 SigV4 签名校验。
- `127.0.0.1:9187`：运维管理入口，提供 `/livez` 存活探测、`/healthz` 就绪探测与 `/metrics` 监控指标。

若希望将数据直接挂到宿主机目录，建议传入与当前用户一致的 `--user` 以避免非特权容器（默认 UID `65532`）写权限不足：

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### 检查节点健康状态

确认节点就绪并查看指标输出：

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

也可以直接运行镜像内置的诊断命令检测 PostgreSQL 协议栈：

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### 连接数据库并验证持久化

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

### 体验多组织管理与 S3 网关

用内置客户端创建组织并查看组织列表：

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

检测同节点 S3 网关端口。匿名访问根路径会按 S3 规范返回 `403 AccessDenied`，说明鉴权链路已生效：

```sh
curl -i http://127.0.0.1:9000/
```

为组织签发访问密钥后，即可将任意兼容 S3 的 SDK 或命令行工具端点指向 `http://127.0.0.1:9000`，在同一实例内读写对象。

### 使用 Compose 编排本地开发环境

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

## 集群部署教程

从单机迈向集群，不需要更换镜像或引入外部协调组件。

只需为每台主机准备一份 [NestedText](https://nestedtext.org/) 配置目录并挂载到 `/etc/anydb`，即可拉起三节点高可用集群，或进一步拆分为存算分离架构。

### 端口与网络规划

除对外端口（`5432`、`9000`、`9187`）外，节点间 QUIC 通信会占用自 `peer_listen` 起的连续三个 UDP 端口（默认 `9200` 至 `9202`）。

部署前请在集群内网防火墙放通这组 UDP 端口。

### 场景一：三节点对称高可用集群

假设三台内网主机分别为 `10.0.0.1`（节点 1）、`10.0.0.2`（节点 2）、`10.0.0.3`（节点 3），共同组成三副本见证共识与 `2+1` 纠删码对象池，容忍单节点宕机不丢数据、不断服务。

在节点 1 上创建配置目录 `./conf`，写入以下四个文件：

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

在节点 2 与节点 3 上使用相同目录，仅将 `node.nt` 中的 `node_id`、`admin_listen` 与 `peer_listen` 分别改为节点 2（`2`、`10.0.0.2:9187`、`10.0.0.2:9200`）和节点 3（`3`、`10.0.0.3:9187`、`10.0.0.3:9200`）。

三台主机分别挂载本地配置与数据目录，以宿主机网络模式启动容器：

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

三台节点全部启动后，验证节点就绪状态与见证共识成员：

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
```

此时向任意节点的 `5432` 或 `9000` 端口写入数据，都会经由分片路由与对象层自动完成跨节点持久化；业务侧在前端挂接常规四层负载均衡器即可对外提供统一入口。

### 场景二：按角色拆分为存算分离集群

当业务吞吐继续增长时，可以把有状态存储与无状态计算入口拆开部署，各层独立扩缩。

- 独立无状态协议网关（例如节点 4 `10.0.0.4`）：

  在 `node.nt` 中关闭本地存储与共识，只保留指向后端集群的路由列表，并在配置目录中仅放置 `pg.nt` 或 `s3.nt`。

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- 独立异步压实节点：

  在低成本机器上配置 `compact.nt`，运行 `anydbd --roles compact` 或独立守护进程 `anydb-compactd`。

  将 LSM 合并与垃圾回收移出在线查询节点。

- 跨机房双向 TLS 加固：

  节点跨公网通信时，必须在 `node.nt` 的 `tls` 段配置完整的 `peer_ca_cert`、`peer_cert` 与 `peer_key`，启用节点间 QUIC 双向认证与加密。

- Linux 裸 NVMe 直写：

  生产存储节点可在 `obj.nt` 的 `nvme_li` 中声明裸块设备路径。

  首次初始化空白裸盘，须通过 `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` 显式核准设备身份，避免误写系统盘。

### 配置项速查

`node.nt` 常用字段说明：

- `node_id`：集群内唯一的节点编号。
- `worker_core_cnt`：工作核心数，系统会为每个工作核绑定独立事件循环，并额外保留基础设施核心处理后台回收与变更流。
- `pin_cpu_li`：可选的 CPU 核心绑定列表（如 `1,2,3,4`），用于生产环境核间隔离。
- `keyspace_prefix`：各引擎共享的键空间逻辑前缀。
- `data_dir`：本地对象段与目录元数据落盘路径。
- `admin_listen`：内置 HTTP 运维与管理接口监听地址，提供 `/healthz`、`/livez`、`/metrics` 探针指标，以及函数部署、触发器、证书与见证共识管理接口；生产环境建议绑定内网或本机地址，避免暴露到公网。
- `peer_listen`：节点间 QUIC 内部通道监听地址。
- `consensus`：集群标识 `cluster_id`、共识成员 `consensus_peer_li`、种子地址 `seed_li`、见证列表 `witness_li` 与初始分片数 `shard_count`。
- `tls`：客户端与节点间传输安全配置，包含 `mode`（`disabled`、`allow`、`require`）、`cert`、`key` 以及节点间双向认证的 `peer_ca_cert`、`peer_cert`、`peer_key`。
- 可选角色文件：同目录内可按需增减 `obj.nt`、`pg.nt`、`s3.nt`、`compact.nt`、`cron.nt`、`worker.nt`、`dns.nt` 与 `mail.nt`。

## 从源码构建

如需按角色裁剪二进制体积或参与内核开发，可直接克隆开源仓库 `anydb` 构建（提前安装 Rust 工具链与 [Bun](https://bun.sh)）：

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# 拉取锁定版本的独立 workerd（解析应用工作区依赖所需）
./sync.js

# 构建服务端（anydbd）与命令行工具（anydb）
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

默认构建已包含 PostgreSQL、S3、对象存储、分布式键值、共识、定时任务、域名解析与邮件能力，无需安装 Bazel。如需将无服务器函数运行时（`workerd`）一并编入，安装 Bazel 后开启 `worker_workerd` 特性即可。

按角色组合独立构建示例：

```sh
# 仅构建存储底座（对象、键值、共识与压实）
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# 仅构建 PostgreSQL 与 S3 网关
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

如需参与开发并运行测试套件，执行 `./init.sh` 安装共享开发脚本后再运行 `./test.sh`；构建前也可用 `./sync.js --dry-run` 预检工作区目录。更多工作区校验、按模块测试与离线构建说明，见 [单仓构建与测试](https://atomgit.com/anydb/anydb/blob/main/BUILD.md)。

## 相关仓库与延伸阅读

- [Docker Hub 官方镜像](https://hub.docker.com/r/anydb/anydb)：Linux AMD64 与 ARM64 双架构预构建镜像。
- [容器编排与一键开发环境](https://github.com/anydb-run/docker)：单机与双库开发编排、原生 PostgreSQL 对照环境与网页控制台。
- [兼容性测试套件](https://atomgit.com/anydb/compat)：面向真实驱动与开源应用的端到端兼容验证。
- [性能评测工作区](https://atomgit.com/anydb/bench)：YCSB、TPC-H 与对象存储混合负载基准测试。