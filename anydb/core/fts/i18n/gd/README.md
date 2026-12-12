# anydb_fts_core

Crann-cridhe ioma-chànanach airson sgaradh-facail is rannsachaidh iomlan-text, neo-eisimeileach bho shàl SQL sònraichte is bho innleadairean-stòraidh; air a bhunait, stèidhichte air [mcut](https://crates.io/crates/mcut) airson sgaradh facal ann an teacsa Sìonais is measgaichte, còmhla ri [lexf](https://crates.io/crates/lexf) airson cruthan-facail a chur còmhla, agus rim faighinn airson ath-chleachdadh le `core/expr`, `engine/fts` agus modul rannsachaidh iomlan-text Valkey.

## Prìomh chomasan

- `TsConfig` aon-ghnèitheach (a' toirt taic do lorg fèin-obrachail cànan, Sìonais shimplichte is traidiseanta, Beurla, Fraingis, Gearmailtis, Spàinntis, Ruisis, Arabais, Iodha, Seapanais is Coirèanais)
- `TsVector` a thogail agus a shèirealachadh (a' gleidheadh fiosrachadh suidheachaidh facal 1-based gus taic a thoirt do rannsachadh astair abairtean le `<->` is `<N>`)
- `TsQuery` a mhìneachadh is a luachadh (co-fhreagairt ro-ràdh, sgaoileadh cuideim, gnìomhaichean Booleach is abairtean, sgòr co-fhreagarraichd `ts_rank`)
