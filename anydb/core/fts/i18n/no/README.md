# anydb_fts_core

En språkuavhengig kjerne for fulltekstsegmentering og -søking, frikoblet fra bestemte SQL-dialekter og lagringsmotorer. Underlaget bruker [mcut](https://crates.io/crates/mcut) til å segmentere kinesisk og blandet språktekst, kombinert med [lexf](https://crates.io/crates/lexf) for normalisering av ordformer. Kjernen deles av `core/expr`, `engine/fts` og Valkeys fulltekstsøkemodul.

## Hovedfunksjoner

- En enhetlig `TsConfig` (med støtte for automatisk språkdeteksjon, forenklet og tradisjonell kinesisk samt engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk og koreansk)
- Bygging og serialisering av `TsVector` (bevarer 1-basert posisjonsinformasjon for termer for å støtte frase-nærhetssøk med `<->` og `<N>`)
- Parsing og evaluering av `TsQuery` (prefiksmatching, vektbasert filtrering, booleske og fraseoperatorer samt relevansvurdering med `ts_rank`)
