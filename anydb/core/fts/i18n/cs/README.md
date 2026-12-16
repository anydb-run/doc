# anydb_fts_core

Multijazyčné jádro pro tokenizaci a dotazování plného textu, oddělené od konkrétních dialektů SQL a úložných mechanismů. Interně využívá [mcut](https://crates.io/crates/mcut) k tokenizaci čínského a smíšeného textu, v kombinaci s [lexf](https://crates.io/crates/lexf) pro morfologickou normalizaci, a je sdíleno moduly `core/expr`, `engine/fts` a modulem plnotextového vyhledávání Valkey.

## Klíčové možnosti

- Jednotný `TsConfig` (podporuje automatickou detekci jazyka, zjednodušenou a tradiční čínštinu a jazyky včetně angličtiny, francouzštiny, němčiny, španělštiny, ruštiny, arabštiny, hebrejštiny, japonštiny a korejštiny)
- Tvorba a serializace `TsVector` (zachovává 1-based pozice termínů pro podporu vyhledávání sousednosti frází pomocí `<->` a `<N>`)
- Analýza a vyhodnocování `TsQuery` (shoda podle předpon, filtrování podle váhy, booleovské a frázové operátory a hodnocení relevance pomocí `ts_rank`)
