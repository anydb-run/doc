# anydb_fts_core

Grŵr canolog amlieithog ar gyfer rhannu geiriau a chwiliadau testun llawn, sy'n annibynnol ar dafodiaeth SQL benodol a modd storio. Mae'n seiliedig ar [mcut](https://crates.io/crates/mcut) ar gyfer rhannu testun Tsieineaidd a chymysg, gan gyfuno â [lexf](https://crates.io/crates/lexf) i uno ffurfiau geiriau, ac ar gael i'w aildefnyddio gan `core/expr`, `engine/fts` a modwl chwiliad testun llawn Valkey.

## Prif alluoedd

- `TsConfig` unedig (gan gefnodi canfod awtomatig iaith, Tsieinëeg syml a thraddodiadol, ac iaithoedd fel Saesneg, Ffrangeg, Almaeneg, Sbaeneg, Rwseg, Arabeg, Hebraeg, Japaneg a Coreaeg)
- Creu a chyfresiogi `TsVector` (gan gadw gwybodaeth safle geiriau 1-based er mwyn cefnogi chwiliadau pellter ymadroddion `<->` a `<N>`)
- Dadansoddi a gwerthuso `TsQuery` (cyfatebiad rhagddodiad, hidlo pwysau, gweithredyddion bolean a ymadroddion, a sgorio perthnasedd `ts_rank`)
