# anydb_fts_core

A multilingual full-text tokenization and query core, decoupled from specific SQL dialects and storage engines. Under the hood, it uses [mcut](https://crates.io/crates/mcut) to tokenize Chinese and mixed-language text, combined with [lexf](https://crates.io/crates/lexf) for word-form normalization, shared by `core/expr`, `engine/fts`, and the Valkey full-text search module.

## Core Features

- Unified `TsConfig` (supports automatic language detection, Simplified and Traditional Chinese, as well as English, French, German, Spanish, Russian, Arabic, Hebrew, Japanese, and Korean)
- Construction and serialization of `TsVector` (preserving 1-based term position information to support `<->` and `<N>` phrase proximity retrieval)
- Parsing and evaluation of `TsQuery` (prefix matching, weight-based filtering, boolean and phrase operators, and `ts_rank` relevance scoring)
