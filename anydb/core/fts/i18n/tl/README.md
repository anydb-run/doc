# anydb_fts_core

Isang multilingual na core para sa full-text tokenization at query na hiwalay sa partikular na SQL dialect at storage engine. Nasa likod, ginagamit nito ang [mcut](https://crates.io/crates/mcut) para sa pag-tokenize ng tekstong Tsino at halong-wika, pinagsasama ang [lexf](https://crates.io/crates/lexf) para sa morphological normalization, at ibinabahagi ng `core/expr`, `engine/fts`, at ang Valkey full-text search module.

## Mga Pangunahing Kakayahan

- Pinag-isang `TsConfig` (sumusuporta sa awtomatikong pagtukoy ng wika, Simplified/Traditional na Tsino, at mga wika na kasama ang Ingles, Pranses, Aleman, Espanyol, Ruso, Arabe, Hebreo, Hapon, at Koreano)
- Paggawa at serialization ng `TsVector` (pinapanatili ang 1-based na posisyon ng term upang suportahan ang `<->` at `<N>` na phrase proximity retrieval)
- Pagsusuri at ebalwasyon ng `TsQuery` (prefix matching, weight-based na pag-filter, Boolean at phrase operator, at `ts_rank` na relevance scoring)
