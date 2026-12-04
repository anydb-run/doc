# AnyDB 参考仓库

管理 AnyDB 底层依赖、对标协议内核、参考竞品数据库与生态应用的多级只读源码清单，并提供版本检查、按需检出、焦点差分提取与提示词生成脚本。

源码目录按 .gitignore 规则按需从上游只读拉取（不向 AnyDB 仓库提交百万行外部源码），供开发对照实现与 [compat](https://atomgit.com/anydb/compat) 自动化转换脚本消费。

## 目录结构

| 目录 | 定位 | 典型追踪对象 |
| --- | --- | --- |
| `base/` | 底层存储与调度依赖 | TiKV、PD |
| `protocol/` | 对标协议参考内核 | PostgreSQL、MariaDB、IvorySQL(Oracle)、Valkey |
| `competitor/` | 同类架构与竞品参考 | TiDB、Kvrocks、Dragonfly、Neon、RisingWave |
| `eco/admin/` | 官方与主流管理控制台 | pgAdmin 4、phpMyAdmin |
| `eco/app/` | 主流开源应用生态基准 | Miniflux、Listmonk、River、Umami、PostgREST、Gitea、BullMQ、Asynq |
| `manifest.nt` | NestedText 统一清单 | 记录仓库地址、标签正则、当前基线、焦点路径与关联转换器 |
| `script/` | 版本追踪与升级引擎 | `nt.js` 解析器与 `upgrade.js` 执行器 |

## 常用命令

```bash
bun install
bun test script
bun script/upgrade.js check
bun script/upgrade.js checkout --only tikv,tidb,kvrocks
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
