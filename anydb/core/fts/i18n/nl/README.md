# anydb_fts_core

Een veeltalige full-text tokenisatie- en querykern, losgekoppeld van specifieke SQL-dialecten en opslagmotoren. De onderliggende laag gebruikt [mcut](https://crates.io/crates/mcut) om Chinese en gemengde teksten te tokeniseren en combineert dit met [lexf](https://crates.io/crates/lexf) voor lemmatisatie. Deze kern wordt gedeeld door `core/expr`, `engine/fts` en de Valkey full-text search-module.

## Kernfunctionaliteiten

- Een uniforme `TsConfig` (ondersteunt automatische taaldetectie, vereenvoudigd en traditioneel Chinees, alsmede Engels, Frans, Duits, Spaans, Russisch, Arabisch, Hebreeuws, Japans en Koreaans)
- Constructie en serialisatie van `TsVector` (behoudt 1-gebaseerde tokenposities, ter ondersteuning van `<->`- en `<N>`-frase-nabijheidszoekopdrachten)
- Analyse en evaluatie van `TsQuery` (prefixmatching, filtering op basis van gewichten, Booleaanse en frase-operatoren, en de `ts_rank`-relevantiescore)
