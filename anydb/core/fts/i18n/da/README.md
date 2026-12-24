# anydb_fts_core

En flersproget kerne til fuldteksttokenisering og -søgning, der er uafhængig af bestemte SQL-dialekter og lagringsmotorer. Underlaget bruger [mcut](https://crates.io/crates/mcut) til at tokenisere kinesisk og blandede sprogtekster og kombinerer dette med [lexf](https://crates.io/crates/lexf) til ordformnormalisering; kernen deles af `core/expr`, `engine/fts` samt Valkeys fuldtekstsøgningsmodul.

## Kernefunktioner

- En enhedlig `TsConfig`（understøtter automatisk sprogdetektering, forenklet og traditionel kinesisk samt engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk og koreansk）
- Bygning og serialisering af `TsVector`（bevarer positionsinformation for termer med startposition 1 for at understøtte nærhedssøgning med `<->` og `<N>`-fraser）
- Fortolkning og evaluering af `TsQuery`（præfiksmatchning, vægtbaseret filtrering, booleske og fraseoperatorer samt relevansvurdering med `ts_rank`）
