# anydb_fts_core

'n Taal-onafhanklike kern vir volledigeteks-ontleding en -soektogte, ontkoppel van spesifieke SQL-dialekte en bergingsmotore; die onderlaag gebruik [mcut](https://crates.io/crates/mcut) om Chinese en gemengde teks te segmenteer, en kombineer dit met [lexf](https://crates.io/crates/lexf) vir woordvormnormalisering, terwyl dit hergebruik word deur `core/expr`, `engine/fts` en Valkey se volledigetekssoekmodule.

## Hoofvermoëns

- Unifiseerde `TsConfig` (ondersteun outomatiese taaldeteksie, vereenvoudigde en tradisionele Chinees, asook Engels, Frans, Duits, Spaans, Russies, Arabies, Hebreeus, Japans en Koreaans)
- Bou en serialiseer `TsVector` (behoud 1-gebaseerde woordposisie-inligting om `<->`- en `<N>`-frasedistansiesoektogte te ondersteun)
- Ontleed en evalueer `TsQuery` (vooraanpassing, gewigfiltrering, Booleaanse en frase-operatore, en `ts_rank`-relevansiegradering)
