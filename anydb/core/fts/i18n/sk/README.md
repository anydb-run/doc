# anydb_fts_core

Viacjazyčné jadro pre segmentáciu textu a celotextové vyhľadávanie, ktoré je nezávislé od konkrétneho dialektu SQL a ukladacieho enginu. V základnej vrstve využíva [mcut](https://crates.io/crates/mcut) na segmentáciu čínskych aj zmiešaných textov a v kombinácii s [lexf](https://crates.io/crates/lexf) realizuje normalizáciu tvarov slov; jadro je spoločne využívané modulmi `core/expr`, `engine/fts` a modulom celotextového vyhľadávania Valkey.

## Hlavné funkcie

- Jednotný `TsConfig` (so podporou automatickej detekcie jazyka, zjednodušenej aj tradičnej čínštiny, ako aj angličtiny, francúzštiny, nemčiny, španielčiny, ruštiny, arabčiny, hebrejčiny, japončiny a kórejčiny)
- Vytvorenie a serializácia `TsVector` (so zachovaním pozícií výrazov začínajúcich od 1, aby bolo možné realizovať vyhľadávanie blízkosti fráz pomocou operátorov `<->` a `<N>`)
- Analýza a vyhodnotenie `TsQuery` (zhody podľa predpony, filtrovanie podľa váh, booleovské a frázové operátory, ako aj hodnotenie relevance pomocou `ts_rank`)
