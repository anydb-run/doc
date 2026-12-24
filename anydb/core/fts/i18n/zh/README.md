# anydb_fts_core

一个与特定 SQL 方言及存储引擎解耦的多语言全文分词与查询核心。其底层使用 [mcut](https://crates.io/crates/mcut) 对中文及混合语言文本进行分词，并结合 [lexf](https://crates.io/crates/lexf) 实现词形归一化，供 `core/expr`、`engine/fts` 及 Valkey 全文搜索模块共享使用。

## 核心功能

- 统一的 `TsConfig`（支持自动语言检测、简繁中文，以及英语、法语、德语、西班牙语、俄语、阿拉伯语、希伯来语、日语和韩语）
- `TsVector` 的构建与序列化（保留 1 起始的词条位置信息，以支持 `<->` 和 `<N>` 短语邻近度检索）
- `TsQuery` 的解析与求值（前缀匹配、基于权重的过滤、布尔及短语运算符，以及 `ts_rank` 相关性评分）
