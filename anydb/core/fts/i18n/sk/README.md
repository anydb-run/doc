# anydb_fts_core

Viacjazyčné jadro plnotextovej segmentácie a dopytovania, odlúčené od konkrétnych SQL dialektov a ukladacích motorov. V spodnej vrstve využíva [mcut](https://crates.io/crates/mcut) na segmentáciu čínskeho a zmiešaného textu a spolu s [lexf](https://crates.io/crates/lexf) zabezpečuje normalizáciu tvarov slov. Zároveň ho môžu opakovane využívať `core/expr`, `engine/fts` a modul plnotextového vyhľadávania Valkey.

## Hlavné funkcie

- Jednotný `TsConfig` (podporuje automatickú detekciu jazyka, zjednodušenú aj tradičnú čínštinu, angličtinu, francúzštinu, nemčinu, španielčinu, ruštinu, arabčinu, hebrejštinu, japončinu, kórejčinu a ďalšie jazyky)
- Konštrukcia a serializácia `TsVector` (zachováva 1-based informácie o pozíciách slov na podporu vyhľadávania vzdialenosti fráz `<->` a `<N>`)
- Parsovanie a vyhodnocovanie `TsQuery` (zhodnotenie predpony, filtrovanie podľa váhy, booleovské a frázové operátory, hodnotenie relevancie pomocou `ts_rank`)
