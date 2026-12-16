# anydb_fts_core

'n Taaloverskrydende volle-teks-tokeniserings- en navraagkern, losgekoppel van spesifieke SQL-dialekte en bergingsenjins. Onder die motorkap gebruik dit [mcut](https://crates.io/crates/mcut) vir die tokenisering van Chinese en gemengde-taalteks, gekombineer met [lexf](https://crates.io/crates/lexf) vir morfologiese normalisering, en word dit gedeel deur `core/expr`, `engine/fts` en die Valkey-volle-tekssoenormodule.

## Sleutelvermoëns

- Geenigde `TsConfig` (ondersteun outomatiese taaldeteksie, Vereenvoudigde/Tradisionele Chinees, en tale soos Engels, Frans, Duits, Spaans, Russies, Arabies, Hebreeus, Japannese en Koreaans)
- Konstruksie en serialisering van `TsVector` (bewaar 1-gebaseerde termeposisies om `<->`- en `<N>`-frase-nabyheidsoektogte te ondersteun)
- Ontleding en evaluering van `TsQuery` (voorvoegselooreenstemming, gewiggebaseerde filtrering, Booleaanse en frase-operateurs, en `ts_rank`-relevansiegradering)
