# anydb_fts_core

Ei fleirspråkleg kjerne for fullteksttokenisering og forespurning, frikopla frå spesifikke SQL-dialektar og lagringsmotorar. Under panseret nyttar han [mcut](https://crates.io/crates/mcut) til tokenisering av kinesisk og blanda tekst, i kombinasjon med [lexf](https://crates.io/crates/lexf) for morfologisk normalisering, og er delt mellom `core/expr`, `engine/fts` og Valkey-modulen for fulltekstsøk.

## Viktige funksjonar

- Einha `TsConfig` (støttar automatisk språkgjenkjenning, forenkla og tradisjonell kinesisk, og språk som engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk og koreansk)
- Oppbygging og serialisering av `TsVector` (bevarer termposisjonar som startar frå 1 for å støtte nærheitssøk av frasar med `<->` og `<N>`)
- Parsing og utrekning av `TsQuery` (prefiksmatching, vektbasert filtrering, booleske og fraseoperatorar, samt `ts_rank`-relevanspoeng)
