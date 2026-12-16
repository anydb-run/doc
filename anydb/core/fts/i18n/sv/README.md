# anydb_fts_core

En flerspråkig kärna för fulltexttokenisering och sökfrågor, frikopplad från specifika SQL-dialekter och lagringsmotorer. Under huven används [mcut](https://crates.io/crates/mcut) för att tokenisera kinesisk och blandad text, i kombination med [lexf](https://crates.io/crates/lexf) för morfologisk normalisering. Kärnan delas av `core/expr`, `engine/fts` samt Valkeys fulltextsökmodul.

## Huvudfunktioner

- Enhetlig `TsConfig` (stödjer automatisk språkdetektering, förenklad och traditionell kinesiska samt språk som engelska, franska, tyska, spanska, ryska, arabiska, hebreiska, japanska och koreanska)
- Skapande och serialisering av `TsVector` (behåller 1-baserade termpositioner för att stödja närhetssökning med `<->` och `<N>`)
- Parsning och utvärdering av `TsQuery` (prefixmatchning, viktbaserad filtrering, booleska operatorer och frasoperatorer samt relevanspoäng med `ts_rank`)
