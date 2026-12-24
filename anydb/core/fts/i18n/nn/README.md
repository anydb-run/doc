# anydb_fts_core

Ein fleirspråkleg kjerne for fulltekstsegmentering og -søking, frikopla frå spesifikke SQL-dialektar og lagringsmotorar. Underlaget nyttar [mcut](https://crates.io/crates/mcut) til å segmentere tekst på kinesisk og blanda språk, kombinert med [lexf](https://crates.io/crates/lexf) for normalisering av ordsformer. Kjernen delast mellom `core/expr`, `engine/fts` og fulltekstsøkemodulen til Valkey.

## Hovudfunksjonar

- Ein standardisert `TsConfig` (med støtte for automatisk språkgjenkjenning, forenkla og tradisjonell kinesisk, samt engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk og koreansk)
- Oppbygging og serialisering av `TsVector` (med bevaring av posisjonsinformasjon for termar som startar på 1, slik at nærleikssøking med `<->` og `<N>` for frasar er mogleg)
- Fortolking og utrekning av `TsQuery` (prefiksmatching, vekta filtrering, booleske operatorar og fraseoperatorar, i tillegg til relevanspoeng med `ts_rank`)
