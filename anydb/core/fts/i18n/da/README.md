# anydb_fts_core

En sprog- og databaseuafhængig kerne til fuldteksttokenisering og -søgning, frikoblet fra specifikke SQL-dialekter og lagringsmotorer. Underlaget bruger [mcut](https://crates.io/crates/mcut) til tokenisering af kinesisk og blandet tekst samt [lexf](https://crates.io/crates/lexf) til lemmatisering. Kernen genbruges af `core/expr`, `engine/fts` samt Valkeys fuldtekstsøgningsmodul.

## Hovedfunktioner

- Enartet `TsConfig` (understøtter automatisk sprogdetektion, forenklet og traditionelt kinesisk, engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk, koreansk m.fl.)
- Bygning og serialisering af `TsVector` (bevarer 1-baserede ordpositionsdata for at understøtte `<->` og `<N>`-frasedistancsøgning)
- Fortolkning og evaluering af `TsQuery` (præfiksmatchning, vægtfiltrering, booleske og fraseoperatorer samt relevansscore med `ts_rank`)
