# anydb_fts_core

Többnyelvű teljes szöveges tokenizálási és lekérdezési mag, amely az adott SQL-dialektusoktól és tárolómotoroktól független. Belső működésében a [mcut](https://crates.io/crates/mcut) eszközt alkalmazza a kínai és vegyes nyelvű szövegek tokenizálására, a [lexf](https://crates.io/crates/lexf) morfologikus normalizálásával kiegészítve, és a `core/expr`, az `engine/fts` valamint a Valkey teljes szöveges keresési modulja által is megosztva van.

## Főbb képességek

- Közös `TsConfig` (automatikus nyelvfelismerést, egyszerűsített és hagyományos kínai nyelvet, valamint olyan nyelveket támogat, mint az angol, francia, német, spanyol, orosz, arab, héber, japán és koreai)
- Az `TsVector` felépítése és sorozatba rendezése (megőrzi az 1-től indexelt terminushelyeket a `<->` és `<N>` kifejezés-közelségi keresések támogatásához)
- Az `TsQuery` elemzése és kiértékelése (előtag-megfeleltetés, súlyalapú szűrés, Boolei és kifejezés-kezelő operátorok, valamint `ts_rank` relevanciaértékelés)
