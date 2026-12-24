# anydb_fts_core

一個與特定 SQL 方言及儲存引擎解耦的多語言全文分詞與查詢核心。其底層使用 [mcut](https://crates.io/crates/mcut) 對中文及混合語言文本進行分詞，並結合 [lexf](https://crates.io/crates/lexf) 實現詞形歸一化，供 `core/expr`、`engine/fts` 及 Valkey 全文搜尋模組共享使用。

## 核心功能

- 統一的 `TsConfig`（支援自動語言檢測、簡繁中文，以及英語、法語、德語、西班牙語、俄語、阿拉伯語、希伯來語、日語和韓語）
- `TsVector` 的建構與序列化（保留 1 起始的詞條位置資訊，以支援 `<->` 和 `<N>` 短語鄰近度檢索）
- `TsQuery` 的解析與求值（前綴匹配、基於權重的過濾、布爾及短語運算元，以及 `ts_rank` 相關性評分）
