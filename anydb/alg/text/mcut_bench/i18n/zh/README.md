# mcut_bench

独立基准评测工具，在相同语料与编译优化口径下横向对比 [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) 与主流 Rust 分词库（[jieba-rs](https://docs.rs/jieba-rs)、[charabia](https://docs.rs/charabia)、[unicode-segmentation](https://docs.rs/unicode-segmentation)）的吞吐、冷启动堆内存与进程 RSS 占用。

该工具仅用于本地评测与数据采集，不对外发布。

## 运行方式

```bash
# 运行全部引擎独立子进程内存与吞吐评测
cargo run --profile bench -p mcut_bench

# 输出 JSON 采集结果供 SVG 图表与文档生成器消费
cargo run --profile bench -p mcut_bench -- --json data/local.json

# 生成对比 SVG 图表并写入中英文评测文档
./bench/bench.js --local

# 打印常见简繁体中文与混杂测试句的 Precise / Search 分词结果
cargo run --profile bench -p mcut_bench -- --sample
```

## 评测设计

- 进程隔离：默认主控模式为每个引擎派生独立的 `--worker <engine>` 子进程，避免各库内部静态缓存或已加载词典互相污染堆内存与 `Max RSS`。
- 内存统计：分配器记录堆存活字节、堆峰值与分配次数。引擎初始化结束时，子进程通过 `getrusage` 读取自启动以来的峰值常驻内存。报告中的 `rss_kb` 以 KiB 为单位，保留系统返回的零值。
- 采集失败：系统调用失败、读数为负或平台不支持采集（如 Windows）时，命令向标准错误输出引擎名和原因，以非零状态退出。`--json` 不会写入或覆盖报告。
- 场景覆盖：同时对比 `mcut-stream`（默认大词表）、`mcut-sm`（小词表）、`mcut-zh` 与主流基线，覆盖简体中文短句（`zh_short`）、简体中文长文（`zh_doc`）、繁体中文长文（`zht_doc`）、中文搜索模式（`zh_search`）、日文长文（`ja_doc`）、泰文长文（`th_doc`）与七语种混合长文（`mixed_doc`）。
- 对照范围：`charabia` 在离线可用范围内启用 `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition`（不包含构建期需联网下载大型词典的 `japanese` 与 `korean` 特性）。
