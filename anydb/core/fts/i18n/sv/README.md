# anydb_fts_core

Språkoberoende kärna för fulltextsegmentering och -sökning, frikopplad från specifika SQL-dialekter och lagringsmotorer. Bygger på [mcut](https://crates.io/crates/mcut) för segmentering av kinesiska och blandad text samt på [lexf](https://crates.io/crates/lexf) för lemmatisering, och är gemensam för `core/expr`, `engine/fts` samt Valkeys fulltextsökmodul.

## Huvudfunktioner

- Enhetlig `TsConfig` (stöd för automatisk språkdetektering, förenklad och traditionell kinesiska samt engelska, franska, tyska, spanska, ryska, arabiska, hebreiska, japanska, koreanska m. fl.)
- Bygge och serialisering av `TsVector` (bevarar 1-baserad ordpositionsinfo för att stödja `<->`- och `<N>`-frasavståndssökning)
- Parsning och utvärdering av `TsQuery` (prefixmatchning, viktfiltrering, booleska och frasoperatorer samt `ts_rank`-relevanspoäng)
