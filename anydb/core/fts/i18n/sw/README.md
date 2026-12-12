# anydb_fts_core

Kiini cha ugawaji wa maneno na utafutaji wa maandishi yote cha multilanguage, kilichotenganishwa na dialekti mahususi za SQL na injini za uhifadhi; kiwango cha chini hutegemea [mcut](https://crates.io/crates/mcut) kugawanya maneno ya Kichina na maandishi ya mchanganyiko, na kichanganya [lexf](https://crates.io/crates/lexf) kukamilisha usawa wa maumbo ya maneno, huku kikikaa kwa `core/expr`, `engine/fts`, na moduli ya utafutaji wa maandishi yote ya Valkey ili kutumika tena.

## Uwezo mkuu

- Kuwashirikisha `TsConfig` (linatafutwa kiotomatiki, Kichina cha urahisishwa na cha jadi, Kiangalizi, Kifaransa, Kijerumani, Kihispania, Kirusi, Kiarabu, Kiyahudi, Kijapani, Kikorea, na lugha nyingine)
- Kujenga na kuserialisha `TsVector` (huhifadhi taarifa za nafasi za maneno za 1-based ili kuingiliza utafutaji wa umbali wa maneno ya `<->` na `<N>`)
- Kuchanganua na kukokotoa `TsQuery` (utambuzi wa awali, kuchuja kwa uzito, opereta za Boolean na za maneno, kupima uhusiano kwa `ts_rank`)
