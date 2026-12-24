# anydb_fts_core

Vícejazyčné jádro pro tokenizaci a dotazování plného textu, nezávislé na konkrétním SQL dialektu a úložném enginu. V základní vrstvě využívá [mcut](https://crates.io/crates/mcut) k tokenizaci čínského a smíšeného textu a [lexf](https://crates.io/crates/lexf) k normalizaci tvarů slov. Tímto jádrem sdílejí `core/expr`, `engine/fts` i modul plného textového vyhledávání Valkey.

## Klíčové funkce

- Jednotný `TsConfig` (podporuje automatickou detekci jazyka, zjednodušenou i tradiční čínštinu, angličtinu, francouzštinu, němčinu, španělštinu, ruštinu, arabštinu, hebrejštinu, japonštinu a korejštinu)
- Konstruování a serializace `TsVector` (zachovává se informace o pozicích termínů počínající číslem 1, aby bylo možné provádět vyhledávání sousedních frází pomocí `<->` a `<N>`)
- Analýza a vyhodnocení `TsQuery` (shoda předpon, filtrování podle vah, booleovské a frázové operátory a hodnocení relevance pomocí `ts_rank`)
