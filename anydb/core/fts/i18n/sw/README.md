# anydb_fts_core

Kiini cha kugawanya maneno na utafutaji wa maandishi kamili katika lugha nyingi, kilichotenganishwa na dialecti maalum za SQL na injini za uhifadhi. Sehemu yake ya chini hutumia [mcut](https://crates.io/crates/mcut) kugawanya maandishi ya Kichina na mchanganyiko wa lugha, huku ikichanganywa na [lexf](https://crates.io/crates/lexf) kufanya uwekaji wa maneno katika umbo la msingi, ili kushirikiwa na `core/expr`, `engine/fts` na moduli ya utafutaji wa maandishi kamili ya Valkey.

## Utendaji wa kuu

- `TsConfig` ya pamoja (inaunga mkono utambuzi wa kiotomatiki wa lugha, Kichina cha urahisisho na cha jadi, pamoja na Kiingereza, Kifaransa, Kijerumani, Kihispania, Kirusi, Kiarabu, Kiebrania, Kijapani na Kikorea)
- Ujenzi na usiryalizesheni wa `TsVector`（huhifadhi taarifa za nafasi za maneno zilizopangwa kuanzia 1 ili kuwezesha utafutaji wa ukaribu wa misemo kwa kutumia `<->` na `<N>`）
- Uchambuzi na ukadiriaji wa `TsQuery`（ulinganishaji wa kiambishi, uchujaji unaotegemea uzani, opereta za Boolean na za misemo, pamoja na alama ya uhusiano ya `ts_rank`）
