# anydb_fts_core

Kiini cha kutenganisha maneno na kufanya maombi ya utafutaji wa maandishi kamili cha lugha nyingi, kilichotenganishwa na dialekti mahususi za SQL na injini za uhifadhi. Ndani yake, hutumia [mcut](https://crates.io/crates/mcut) kutenganisha maandishi ya Kichina na ya lugha mseto, pamoja na [lexf](https://crates.io/crates/lexf) kwa ajili ya usawazishaji wa kimorfolojia, na kinagawiwa na `core/expr`, `engine/fts`, na moduli ya utafutaji wa maandishi kamili ya Valkey.

## Uwezo Mkuu

- Umoja wa `TsConfig` (unaunga mkono utambuzi wa kiotomatiki wa lugha, Kichina Kilichorahisishwa/Kichina cha Kitamadhi, na lugha zikiwemo Kianglichi, Kifaransa, Kijerumani, Kihispania, Kirusi, Kiarabu, Kiebrania, Kijapani, na Kikorea)
- Uundaji na uandikishaji wa `TsVector` (uhifadhi wa nafasi za neno kuanzia 1 ili kuunga mkono utafutaji wa ukaribu wa maneno kwa `<->` na `<N>`)
- Uchanganuzi na tathmini ya `TsQuery` (ulinganishaji wa awali, uchujaji kulingana na uzito, viendeshaji vya Boolean na vya maneno, na ukadiriaji wa umuhimu wa `ts_rank`)
