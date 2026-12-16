# anydb_fts_core

En flerspråklig kjerne for fullteksttokenisering og -søking, frikoblet fra spesifikke SQL-dialekter og lagringsmotorer. Under panseret brukes [mcut](https://crates.io/crates/mcut) til å tokenisere kinesisk og blandet språktekst, kombinert med [lexf](https://crates.io/crates/lexf) for morfologisk normalisering, og deles av `core/expr`, `engine/fts` og Valkey-modulen for fulltekstsøking.

## Hovedfunksjoner

- Enhetlig `TsConfig` (støtter automatisk språkgjenkjenning, forenklet og tradisjonell kinesisk samt språk som engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk og koreansk)
- Oppbygging og serialisering av `TsVector` (bevarer 1-baserte termposisjoner for å støtte frasebasert nærhetssøking med `<->` og `<N>`)
- Parsing og evaluering av `TsQuery` (prefikssøking, vektbasert filtrering, booleske og fraseoperatorer samt relevansvurdering med `ts_rank`)
