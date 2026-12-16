# anydb_fts_core

Een meertalige core voor full-text tokenisatie en query's, losgekoppeld van specifieke SQL-dialecten en opslagmotoren. Intern gebruikt het [mcut](https://crates.io/crates/mcut) voor het tokeniseren van Chinese en gemengd-talige tekst, gecombineerd met [lexf](https://crates.io/crates/lexf) voor morfologische normalisatie, en wordt gedeeld door `core/expr`, `engine/fts` en de Valkey-module voor full-text search.

## Belangrijkste functionaliteiten

- Uniforme `TsConfig` (ondersteunt automatische taaldetectie, vereenvoudigd en traditioneel Chinees, en talen waaronder Engels, Frans, Duits, Spaans, Russisch, Arabisch, Hebreeuws, Japans en Koreaans)
- Constructie en serialisatie van `TsVector` (behoudt 1-gebaseerde termposities om `<->` en `<N>`-zoekopdrachten voor zinsnededichtbijheid mogelijk te maken)
- Parsing en evaluatie van `TsQuery` (prefixmatching, op gewicht gebaseerde filtering, Booleaanse en zinsnede-operatoren, en relevantiescore via `ts_rank`)
