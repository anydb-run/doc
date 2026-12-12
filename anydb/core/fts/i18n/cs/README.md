# anydb_fts_core

Vícejazyčné jádro pro fulltextovou segmentaci a dotazování, odpojené od konkrétního SQL dialektu a úložného enginu. Ve spodní vrstvě využívá [mcut](https://crates.io/crates/mcut) k segmentaci čínského a smíšeného textu a společně s [lexf](https://crates.io/crates/lexf) provádí normalizaci tvarů slov. Zároveň je k dispozici pro opětovné využití v `core/expr`, `engine/fts` i modulu fulltextového vyhledávání Valkey.

## Hlavní možnosti

- Unifikovaný `TsConfig` (podporuje automatickou detekci jazyka, zjednodušenou i tradiční čínštinu, angličtinu, francouzštinu, němčinu, španělštinu, ruštinu, arabštinu, hebrejštinu, japonštinu, korejštinu a další jazyky)
- Vytváření a serializace `TsVector` (zachovává 1-based pozice slov pro podporu frázového vyhledávání podle vzdálenosti pomocí `<->` a `<N>`)
- Analýza a vyhodnocení `TsQuery` (shoda podle předpony, filtrování podle váhy, booleovské a frázové operátory, hodnocení relevance pomocí `ts_rank`)
