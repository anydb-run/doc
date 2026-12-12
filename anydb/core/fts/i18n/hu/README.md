# anydb_fts_core

Egy a konkrét SQL-dialektusoktól és tárolómotoroktól független, többnyelvű teljes szöveges szegmentáló és lekérdező mag; belsőleg a [mcut](https://crates.io/crates/mcut) eszközt használja a kínai és vegyes szövegek szavakra bontásához, a [lexf](https://crates.io/crates/lexf) pedig a szótani alakok egybesegítéséhez, és a `core/expr`, az `engine/fts`, valamint a Valkey teljes szöveges keresési modul számára is elérhető.

## Főbb képességek

- Egységes `TsConfig` (automatikus nyelvfelismeréssel, valamint egyszerűsített és hagyományos kínai, angol, francia, német, spanyol, orosz, arab, héber, japán és koreai nyelvekkel)
- `TsVector` létrehozása és sorozatba rendezése (az 1-alapú szópozíciós információk megtartásával a `<->` és az `<N>` kifejezés-távolság szerinti keresések támogatásához)
- `TsQuery` elemzése és kiértékelése (előtag-megfeleltetés, súlyozott szűrés, boole-i és kifejezés-kezelő operátorok, `ts_rank` relevanciaértékelés)
