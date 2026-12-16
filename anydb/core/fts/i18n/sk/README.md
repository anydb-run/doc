# anydb_fts_core

Viacestný jadrový modul pre tokenizáciu a priespychovanie v plnom texte, oddelený od konkrétnych SQL dialektov a ukladacích mechanizmov. Vo vnútornom jadre využíva [mcut](https://crates.io/crates/mcut) na tokenizáciu čínskeho a zmiešaného textu spolu s [lexf](https://crates.io/crates/lexf) na morfologickú normalizáciu a zdieľajú ho `core/expr`, `engine/fts` a modul Valkey pre priespychovanie v plnom texte.

## Kľúčové schopnosti

- Jednotný `TsConfig` (podporuje automatickú detekciu jazyka, zjednodušenú a tradičnú čínštinu a jazyky vrátane angličtiny, francúzštiny, nemčiny, španielčiny, ruštiny, arabčiny, hebrejčiny, japončiny a kórejčiny)
- Vytváranie a serializácia `TsVector` (zachováva pozície termínov počnúc od 1, aby podporovala priespychovanie blízkosti fráz pomocou `<->` a `<N>`)
- Parsovanie a vyhodnocovanie `TsQuery` (zodpovedanie predpony, filtrovanie podľa váhy, Booleovské a frázové operátory a hodnotenie relevancie `ts_rank`)
