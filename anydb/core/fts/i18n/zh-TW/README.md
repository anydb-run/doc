# anydb_fts_core

一個與特定 SQL 方言及儲存引擎解耦的多語言全文詞元化與查詢核心。底層使用 [mcut](https://crates.io/crates/mcut) 對中文及混合語言文字進行詞元化，並結合 [lexf](https://crates.io/crates/lexf) 進行形態歸一化，由 `core/expr`、`engine/fts` 及 Valkey 全文搜尋模組共用。

## 主要功能

- 統一的 `TsConfig`（支援自動語言偵測、簡體/繁體中文，以及英語、法語、德語、西班牙語、俄語、阿拉伯語、希伯來語、日語與韓語等語言）
- `TsVector` 的建立與序列化（保留 1 為起點的詞項位置，以支援 `<->` 與 `<N>` 短語相近性檢索）
- `TsQuery` 的解析與求值（前綴匹配、權重篩選、布爾運算子與短語運算子，以及 `ts_rank` 相關性評分）
