# anydb_fts_core

'n Taal-onafhanklike voltekssegmenterings- en -navraekern wat losgekoppel is van spesifieke SQL-dialekte en bergingsmotors. Die onderliggende laag gebruik [mcut](https://crates.io/crates/mcut) om Chinese en gemengde-taakontekste te segmenteer, en kombineer dit met [lexf](https://crates.io/crates/lexf) vir woordvormnormalisering, wat gedeel word deur `core/expr`, `engine/fts` en Valkey se voltekssoekmodule.

## Kernfunksies

- 'n Gestandaardiseerde `TsConfig` (ondersteun outomatiese taaldeteksie, vereenvoudigde en tradisionele Chinees, asook Engels, Frans, Duits, Spaans, Russies, Arabies, Hebreeus, Japannese en Koreaans)
- Die konstruksie en serialisering van `TsVector` (behoud posisie-inligting van terme wat met 1 begin, om frase-nabyheidsoektogte met `<->` en `<N>` moontlik te maak)
- Die ontleding en evaluering van `TsQuery` (vooraanpassings, geweegde filtrering, Booleaanse en frase-operatore, asook die `ts_rank`-relevansiegradering)
