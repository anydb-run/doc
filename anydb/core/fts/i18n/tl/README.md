# anydb_fts_core

Isang multi-language na sentro para sa paghahati ng salita at paghahanap sa buong teksto na naihiwalay sa partikular na SQL dialect at storage engine. Sa ibabang antas, ginagamit ang [mcut](https://crates.io/crates/mcut) para sa paghahati ng mga teksto sa Chinese at mixed-language, at isinasama ang [lexf](https://crates.io/crates/lexf) para sa normalisasyon ng anyo ng salita, na maaaring i-share ng `core/expr`, `engine/fts`, at sa full-text search module ng Valkey.

## Mga Pangunahing Feature

- Isang pinagsamaang `TsConfig` (sumusuporta sa awtomatikong pagtukoy ng wika, Simplified at Traditional Chinese, pati na rin sa English, French, German, Spanish, Russian, Arabic, Hebrew, Japanese, at Korean)
- Pagtayo at pag-serialize ng `TsVector` (pinapanatili ang posisyon ng mga termino na nagsisimula sa 1 para suportahan ang phrase proximity search gamit ang `<->` at `<N>`)
- Pag-parse at pag-evaluate ng `TsQuery` (prefix matching, pag-filter batay sa bigat, mga Boolean at phrase operator, pati na rin ang `ts_rank` relevance scoring)
