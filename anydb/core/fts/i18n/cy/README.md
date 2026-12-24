# anydb_fts_core

Craidd rhannu a chwiliad testun llawn mewn lluosog ieithoedd, sydd wedi'i wahanu o dafodiaith SQL a pheiriant storio penodol. Mae haen isaf yn defnyddio [mcut](https://crates.io/crates/mcut) i rannu testun Tsieineaidd a chymysg, ac yn defnyddio [lexf](https://crates.io/crates/lexf) ar gyfer normaliad ffurfiau geiriau, er defnydd cyffredinol gan `core/expr`, `engine/fts` a modwl chwiliad testun llawn Valkey.

## Prif swyddogaethau

- `TsConfig` unedig (sy'n cefnogi canfod iaith yn awtomatig, Tsieinëeg syml a thraddodiadol, yn ogystal â Saesneg, Ffrangeg, Almaeneg, Sbaeneg, Rwseg, Arabeg, Hebraeg, Japaneg a Choreeg)
- Adeiladu a chyfresoli `TsVector` (gan gadw gwybodaeth safle eiriau sy'n dechrau o 1, er cefnogi chwiliadau agosrwydd ffrasi `<->` a `<N>`)
- Dadansoddi a gwerthuso `TsQuery` (cyfatebi rhagair, hidlo seiliedig ar bwysau, gweithredyddion Boole a ffrasi, yn ogystal â sgôr perthnasedd `ts_rank`)
