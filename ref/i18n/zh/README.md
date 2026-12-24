# AnyDB 参考仓库

管理 AnyDB 底层依赖、对标协议内核、参考竞品数据库与生态应用的多级只读源码清单，并提供版本检查、按需检出、焦点差分提取与提示词生成脚本。

源码目录按 .gitignore 规则按需从上游只读拉取（不向 AnyDB 仓库提交百万行外部源码），供开发对照实现与 [compat](https://atomgit.com/anydb/compat) 自动化转换脚本消费。

## 目录结构

| 目录 | 定位 | 典型追踪对象 |
| --- | --- | --- |
| `base/` | 底层存储、纠删码、缓存、共识、路由、运行时与定时参考 | `obj/rustfs`、`ec/{reed_solomon_simd,reed_solomon_rs,klauspost_rs,isa_l}`、`lsm/slatedb`、`cache/foyer`、`consensus/quepaxa`、`route/{anchorhash,consistent_hash,power_hash}`、`worker/workerd`、`cron/pg_cron` |
| `protocol/` | 对标协议参考内核 | PostgreSQL、MariaDB、IvorySQL(Oracle)、Valkey |
| `competitor/` | 同类架构与竞品参考 | TiDB、Kvrocks、Dragonfly、Neon、RisingWave |
| `eco/admin/` | 官方与主流管理控制台 | pgAdmin 4、phpMyAdmin |
| `eco/app/` | 主流开源应用生态基准 | Miniflux、Listmonk、River、Umami、PostgREST、Gitea、BullMQ、Asynq |
| `manifest.nt` | NestedText 统一清单 | 记录仓库地址、标签正则、当前基线、焦点路径与关联转换器 |
| `script/` | 版本追踪与升级引擎 | `nt.js` 解析器与 `upgrade.js` 执行器 |

## 同步主线源码

外层开发仓库的 `./sync.js` 先更新 ref，再运行刚拉取的 `ref/script/sync.js`。脚本读取 `manifest.nt`，自动补齐 `base/` 下按技术域分组的 13 个参考仓库（`obj/rustfs`、`ec/reed_solomon_simd`、`ec/reed_solomon_rs`、`ec/klauspost_rs`、`ec/isa_l`、`lsm/slatedb`、`cache/foyer`、`consensus/quepaxa`、`route/anchorhash`、`route/consistent_hash`、`route/power_hash`、`worker/workerd`、`cron/pg_cron`）以及 `competitor/tidb`。这些仓库均跟踪清单中 `source_ref` 指定的分支，本地分支指向 `pinned` 指定的完整提交号。其他按标签跟踪的项目只同步已经检出的目录。

从开发仓库根目录执行以下命令。两台机器分别拉取相同的清单和上游对象，无需复制源码目录。

```sh
./sync.js
ssh pj 'cd ~/rs/any && ./sync.js'
```

只更新参考仓库可运行 `./sync.js ref`。单独使用 ref 仓库时，在仓库根目录执行 `bun script/sync.js`。脚本只从上游读取。遇到未提交改动、来源不符或分支上存在自行提交的内容，先处理对应目录，再重新执行。首次替换未受管理的分离提交时，旧提交保存在该仓库的 `refs/anydb/saved/` 下。

### 更新主线基线

按分支跟踪的仓库需手动核对主线提交。执行 `./upgrade.sh check --only rustfs,reed_solomon_simd,reed_solomon_rs,klauspost_rs,isa_l,slatedb,foyer,quepaxa,workerd,pg_cron,tidb`，确认后同步更新 `manifest.nt` 中的 `pinned` 提交号，再执行 `bun script/sync.js` 拉取对应提交。

## 常用命令

```bash
bun install
bun test script
bun script/sync.js
bun script/upgrade.js check
bun script/upgrade.js checkout --only rustfs,slatedb,foyer,quepaxa
bun script/upgrade.js apply --only postgres
bun script/upgrade.js convert --only postgres
```

- `check`：通过 `git ls-remote` 检查远端最新标签与 `manifest.nt` 中 `pinned` 基线的差异。
- `checkout`：将指定组件当前 `pinned` 标签无 blob 按需检出到对应子目录，方便开发期间查阅参考实现。
- `apply`：拉取旧新标签差分并聚焦 `focus_paths`，联动同级 [compat](https://atomgit.com/anydb/compat) 的转换脚本，生成供 AI 审阅的提示词并在转换全通过后更新 `pinned`。
- `convert`：对已检出目录重跑绑定的语法或错误码转换脚本。

## 关联仓库

- 主引擎工作区：[anydb](https://atomgit.com/anydb/anydb)
- 兼容性评测与转换脚本：[compat](https://atomgit.com/anydb/compat)
- 性能压测套件：[bench](https://atomgit.com/anydb/bench)
