# anydb_fts_core

Egy adott SQL-dialektustól és tárolómotortól független, többnyelvű teljes szöveges szótöredezésre és lekérdezésre szolgáló mag. Alapvetően a [mcut](https://crates.io/crates/mcut) segítségével szövegeket bont szavakra kínai és vegyes nyelvű szövegeknél, a [lexf](https://crates.io/crates/lexf) felhasználásával pedig a szókori normalizálást biztosítja; a `core/expr`, az `engine/fts` és a Valkey teljes szöveges keresési modulja egyaránt használhatja.

## Alapfunkciók

- Közös `TsConfig` (automatikus nyelvfelismeréssel, egyszerűsített és hagyományos kínai nyelvvel, valamint angol, francia, német, spanyol, orosz, arab, héber, japán és koreai nyelvvel)
- A `TsVector` létrehozása és sorozatba rendezése (megőrzi az 1-től kezdődő szócikkhelyeket, hogy támogassa a `<->` és `<N>` kifejezés-közelségi kereséseket)
- A `TsQuery` elemzése és kiértékelése (előtag-megfeleltetés, súlyalapú szűrés, boole- és kifejezés-operátorok, valamint a `ts_rank` relevancia-score)
