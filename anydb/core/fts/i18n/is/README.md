# anydb_fts_core

Kjarni fyrir margmála heiltextaskiptingu og leit, sem er óháð sérstökum SQL-dialektum og gagnagrunnsvélar. Undirbúningurinn notar [mcut](https://crates.io/crates/mcut) til að skipta kínverskum og blönduðum texta í orð og [lexf](https://crates.io/crates/lexf) til að staðla orðform, svo `core/expr`, `engine/fts` og heiltextaleitarhlutur Valkey geti öll notað hann sameiginlega.

## Aðalfall

- Sameiginlegur `TsConfig` (styður sjálfvirka tungumálsgreiningu, einfaldaða og hefðbundið kínversku, auk ensku, frönsku, þýsku, spænsku, rússnesku, arabísku, hebresku, japönsku og kóresku)
- Smíði og raðun `TsVector` (varðveitir orðastaðarupplýsingar frá 1 til að styðja frasanálgunarleit með `<->` og `<N>`)
- Greining og útreikningur `TsQuery` (forskeytissamsvar, vægisíun, bólskir og frasaoperatör, auk `ts_rank`-tengslamats)
