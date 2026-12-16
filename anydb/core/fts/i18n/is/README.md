# anydb_fts_core

Margtungumállegur kjarni fyrir orðaskiptingu og fyrirspurnir í frjálsri textagerð, lausliðinn frá sérstökum SQL-málsháttum og geymsluvélar. Innan aðra aðila notar hann [mcut](https://crates.io/crates/mcut) til að skipta kínverskum og fjöltyngdum texta í orð, ásamt [lexf](https://crates.io/crates/lexf) til mótunareiningar, og er sameiginlegur fyrir `core/expr`, `engine/fts` og Valkey-eininguna fyrir leit í frjálsri textagerð.

## Helstu eiginleikar

- Sameiginlegur `TsConfig` (styður sjálfvirkja tungumálsgreiningu, einfaldaða og hefðbundna kínversku og tungumál eins og ensku, frönsku, þýsku, spænsku, rússnesku, arabísku, hebresku, japönsku og kóresku)
- Smíði og raðun `TsVector` (varðveitir 1-grundaðar orðastaðsetningar til að styðja nálgunartengdar leitir með `<->` og `<N>`)
- Greining og útreikningur `TsQuery` (forskeytissamsvar, sía eftir vega, bólsk- og setningsátak og viðeigundarmat með `ts_rank`)
