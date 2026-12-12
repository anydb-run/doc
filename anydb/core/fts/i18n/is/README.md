# anydb_fts_core

Fjöltyngja kjarni fyrir heildartextaorðaskiptingu og leit, óháður tilteknum SQL-dialektum og geymsluvélmengjum; undirbúningurinn byggist á [mcut](https://crates.io/crates/mcut) til að skipta kínverskum og blönduðum texta í orð og nýtir [lexf](https://crates.io/crates/lexf) til að staðla orðformum, og er endurnýtanlegur fyrir `core/expr`, `engine/fts` og Valkey-heildartextaleitarúletil.

## Helstu eiginleikar

- Sameiginlegur `TsConfig` (styður sjálfvirka tungumálsgreiningu, einfaldaða og hefðbundna kínversku, ensku, frönsku, þýsku, spænsku, rússnesku, arabísku, hebreísku, japönsku, kóresku o.fl.)
- Smíði og raðun `TsVector` (varðveitir 1-grundaða orðstöðuupplýsingar til að styðja `<->` og `<N>` leitir eftir frasafrástöðu)
- Greining og útreikningur `TsQuery` (forskeytisviðmiðun, vægirhöfðun, bólsk og frasa-aðgerðir, `ts_rank` tengslamörk)
