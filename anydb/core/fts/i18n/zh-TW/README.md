# anydb_fts_core

與具體 SQL 方言與儲存引擎解耦的多語言全文分詞與查詢核心，底層基於 [mcut](https://crates.io/crates/mcut) 進行中文與混合文本切詞，並結合 [lexf](https://crates.io/crates/lexf) 完成詞形歸併，同時供 `core/expr`、`engine/fts` 以及 Valkey 全文搜尋模組複用。

## 主要功能

- 統一 `TsConfig`（支援自動語種檢測、簡繁中文、英法德西俄阿希日韓等語種）
- 建立與序列化 `TsVector`（保留 1-based 詞位資訊以支援 `<->` 與 `<N>` 短語距離檢索）
- 解析並求值 `TsQuery`（前綴匹配、權重過濾、布爾與短語運算子、`ts_rank` 相關性評分）
