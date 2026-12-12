# anydb_fts_core

En språkuavhengig kjerne for fulltekstsegmentering og -søking, frikoblet fra spesifikke SQL-dialekter og lagringsmotorer. Underlaget benytter [mcut](https://crates.io/crates/mcut) til segmentering av kinesisk og blandet tekst, kombinert med [lexf](https://crates.io/crates/lexf) for lemmatisering. Den kan dessuten gjenbrukes av `core/expr`, `engine/fts` og Valkeys fulltekstsøkemodul.

## Hovedfunksjonalitet

- Enhetlig `TsConfig` (understøtter automatisk språkdeteksjon, forenklet og tradisjonell kinesisk samt engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk, koreansk og andre språk)
- Bygging og serialisering av `TsVector` (bevarer 1-basert posisjonsinformasjon for å støtte `<->` og `<N>`-frasesøk basert på avstand)
- Parsing og evaluering av `TsQuery` (prefiksmatching, vektfiltrering, booleske operatorer og fraseoperatorer samt relevansvurdering med `ts_rank`)
