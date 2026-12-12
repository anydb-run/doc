# anydb_fts_core

A multilingual full-text tokenization and query core decoupled from specific SQL dialects and storage engines. Under the hood, it uses [mcut](https://crates.io/crates/mcut) for tokenizing Chinese and mixed-language text, combined with [lexf](https://crates.io/crates/lexf) for morphological normalization, and is shared by `core/expr`, `engine/fts`, and the Valkey full-text search module.

## Key Capabilities

- Unified `TsConfig` (supports automatic language detection, Simplified/Traditional Chinese, and languages including English, French, German, Spanish, Russian, Arabic, Hebrew, Japanese, and Korean)
- Construction and serialization of `TsVector` (retains 1-based term positions to support `<->` and `<N>` phrase proximity retrieval)
- Parsing and evaluation of `TsQuery` (prefix matching, weight-based filtering, Boolean and phrase operators, and `ts_rank` relevance scoring)
