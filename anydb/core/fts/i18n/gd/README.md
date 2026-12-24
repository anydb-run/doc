# anydb_fts_core

Core ioma-theangach airson sgaradh faclan iomlan-text agus rannsachadh, a tha neo-eisimeileach bho shàil SQL sònraichte agus bho innealan-stòraidh. Aig a bhunait, cleachdas e [mcut](https://crates.io/crates/mcut) gus teacsa Sìneach agus teacsa ioma-theangach a sgaradh, agus [lexf](https://crates.io/crates/lexf) gus cruthan faclan a chur gu aon chumadh, airson co-roinn le `core/expr`, `engine/fts` agus modul rannsachaidh iomlan-text Valkey.

## Prìomh ghnìomhan

- `TsConfig` aonaichte (a' toirt taic do lorg fèin-ghnàthach cànan, Sìonais shimplichte is traidiseanta, agus Beurla, Fraingis, Gearmailtis, Spàinntis, Ruisis, Arabais, Iùdhais, Iapanais agus Coirèanais)
- Togail agus sreathachadh `TsVector` (a' gleidheadh fiosrachadh suidheachaidh nam faclan a thòisicheas aig 1, gus taic a thoirt do rannsachadh dlùthachd abairtean le `<->` agus `<N>`)
- Deasachadh agus luachadh `TsQuery` (co-fhreagairt ro-ràdh, sgaoileadh stèidhichte air cuideam, gnìomhaichean Booleach agus abairtean, agus sgòr co-fhreagarraichd `ts_rank`)
