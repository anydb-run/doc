# anydb_fts_core

Een meertalige fulltext-tokenisatie- en querykernel, losgekoppeld van specifieke SQL-dialecten en opslagmotoren, gebaseerd op [mcut](https://crates.io/crates/mcut) voor het tokeniseren van Chinees en gemengde teksten, gecombineerd met [lexf](https://crates.io/crates/lexf) voor lemma-normalisatie, en herbruikbaar door `core/expr`, `engine/fts` en de Valkey fulltext-searchmodule.

## Belangrijkste functionaliteiten

- Gelijkvormige `TsConfig` (ondersteunt automatische taalherkenning, vereenvoudigd en traditioneel Chinees, Engels, Frans, Duits, Spaans, Russisch, Arabisch, Hebreeuws, Japans, Koreaans, enz.)
- Constructie en serialisatie van `TsVector` (behoudt 1-based positie-informatie ter ondersteuning van `<->`- en `<N>`-fraseafstandzoekingen)
- Parsing en evaluatie van `TsQuery` (prefixmatching, wegingsfilters, Booleaanse en frase-operatoren, relevantiescoring via `ts_rank`)
