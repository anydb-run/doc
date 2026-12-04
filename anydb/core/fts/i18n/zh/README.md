# anydb_fts_core

与具体 SQL 方言与存储引擎解耦的多语言全文分词与查询核，底层基于 [mcut](https://crates.io/crates/mcut) 进行中文与混合文本切词，并结合 [lexf](https://crates.io/crates/lexf) 完成词形归并，同时供 `core/expr`、`engine/fts` 以及 Valkey 全文搜索模块复用。

## 主要能力

- 统一 `TsConfig`（支持自动语种检测、简繁中文、英法德西俄阿希日韩等语种）
- 构建与序列化 `TsVector`（保留 1-based 词位信息以支持 `<->` 与 `<N>` 短语距离检索）
- 解析并求值 `TsQuery`（前缀匹配、权重过滤、布尔与短语算子、`ts_rank` 相关性打分）
