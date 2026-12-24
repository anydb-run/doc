# anydb_fts_core

En flerspråkig kärna för fulltextsegmentering och -sökning som är frikopplad från specifika SQL-dialekter och lagringsmotorer. Underlagget använder [mcut](https://crates.io/crates/mcut) för att segmentera text på kinesiska och blandade språk samt [lexf](https://crates.io/crates/lexf) för lemmatisering. Kärnan delas av `core/expr`, `engine/fts` och Valkeys fulltextsökmodul.

## Huvudfunktioner

- En enhetlig `TsConfig` (stöder automatisk språkidentifiering, förenklad och traditionell kinesiska samt engelska, franska, tyska, spanska, ryska, arabiska, hebreiska, japanska och koreanska)
- Byggande och serialisering av `TsVector` (bevarar positionsinformation för termer med startindex 1 för att möjliggöra närhetssökning med `<->` och `<N>`)
- Parsering och utvärdering av `TsQuery` (prefixmatchning, viktad filtrering, booleska och frasoperatorer samt relevanspoäng med `ts_rank`)
