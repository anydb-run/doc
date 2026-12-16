# anydb_fts_core

En flersproget kerne til fuldteksttokenisering og -søgning, som er frikoblet fra specifikke SQL-dialekter og lagringsmotorer. Under panseret bruger den [mcut](https://crates.io/crates/mcut) til at tokenisere kinesisk og blandet tekst, kombineret med [lexf](https://crates.io/crates/lexf) til morfologisk normalisering, og deles af `core/expr`, `engine/fts` og Valkey-modulen til fuldtekstsøgning.

## Nøglefunktioner

- En enhedlig `TsConfig` (understøtter automatisk sproglig detektering, forenklet og traditionel kinesisk samt sprog som engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk og koreansk)
- Opbygning og serialisering af `TsVector` (bevarer 1-baserede termpositioner for at understøtte `<->` og `<N>`-nærhedsbaseret sætningsgenvinding)
- Fortolkning og evaluering af `TsQuery` (præfiksmatchning, vægtbaseret filtrering, boolske og sætningsoperatorer samt relevansvurdering med `ts_rank`)
