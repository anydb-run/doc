# anydb_fts_core

Crann ioma-theangach airson teacsa làn a thagadh agus ceistean a làimhseachadh, air a sgaradh bho dhàileagan SQL sònraichte agus einnseanan stòraidh. Fon uachdar, cleachdaidh e [mcut](https://crates.io/crates/mcut) airson teacsa Sìneach agus measgaichte a thagadh, còmhla ri [lexf](https://crates.io/crates/lexf) airson gnàthachadh morfolòigeach, agus tha e air a cho-roinn le `core/expr`, `engine/fts`, agus modul lorg teacsa làn Valkey.

## Prìomh Chomasan

- `TsConfig` aonaichte (a' toirt taic do lorg fèin-ghnàthachail chànan, Sìonais Shimplichte/Tradiseanta, agus cànanan a' gabhail a-steach Beurla, Fraingis, Gearmailtis, Spàinntis, Ruisis, Arabais, Iùdhais, Seapanais, agus Coirèanais)
- Togail agus sreathachadh `TsVector` (a' cumail suidheachaidhean teirm 1-bhunait gus taic a thoirt do lorg faisgachd abairtean `<->` agus `<N>`)
- Seòladh agus measadh `TsQuery` (co-fhreagairt ro-ràdh, sgaoileadh stèidhichte air cuideam, gnìomhaichean Booleach agus abairteach, agus sgòradh buntainneachd `ts_rank`)
