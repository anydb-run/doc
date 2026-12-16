# anydb_fts_core

Crŵn tokenio a chwestiynau testun llawn amlieithog, wedi'i ddatgysylltu rhag cyfleoedd SQL penodol a pheiriannau storio. Yn y cefndir, mae'n defnyddio [mcut](https://crates.io/crates/mcut) i dtokenio testun Tsieineaidd a thestunau amlieithog, ynghyd â [lexf](https://crates.io/crates/lexf) ar gyfer normaliad morfolegol, ac mae'n cael ei rannu gan `core/expr`, `engine/fts`, a modwl chwiliad testun llawn Valkey.

## Prif Alluoedd

- `TsConfig` unedig (yn cefnogi canfod iaith awtomatig, Tsieinëeg Symlaidd/Traddodiadol, ac ieithoedd gan gynnwys Saesneg, Ffrangeg, Almaeneg, Sbaeneg, Rwseg, Arabeg, Hebraeg, Japaneg a Choreaeg)
- Gwneud a chyfresi `TsVector` (yn cadw safleoedd termau 1-seiliedig i gefnogi adlethu agosder mynegiannau `<->` a `<N>`)
- Dadansoddi a gwerthuso `TsQuery` (cydweddu rhagflaen, hidlo ar sail pwysau, gweithredyddion Booleaidd a mynegiannau, a sgorio perthnasedd `ts_rank`)
