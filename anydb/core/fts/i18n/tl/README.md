# anydb_fts_core

Multilingual na full-text tokenization at query core na walang koneksyon sa partikular na SQL dialect o storage engine; nakabase sa [mcut](https://crates.io/crates/mcut) para sa pag-tokenize ng Chinese at mixed-text, at pinagsasama ang [lexf](https://crates.io/crates/lexf) para sa lemmatization, at ginagamit din ng `core/expr`, `engine/fts`, at ng Valkey full-text search module.

## Mga Pangunahing Kakayahan

- Pinag-isang `TsConfig` (sumusuporta sa awtomatikong pagtukoy ng wika, Simplified at Traditional Chinese, Ingles, Pranses, Aleman, Espanyol, Ruso, Arabe, Hebreo, Hapon, Koreano, at iba pang wika)
- Paggawa at pag-serialize ng `TsVector` (pinapanatili ang 1-based na posisyon ng salita para sa suporta sa `<->` at `<N>` na phrase distance retrieval)
- Pagsusuri at pag-evaluate ng `TsQuery` (prefix matching, weight filtering, Boolean at phrase operators, at `ts_rank` relevance scoring)
