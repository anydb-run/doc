# anydb_fts_core

Ein fleirspråkleg kjerne for fulltekstsegmentering og -søking, frikopla frå spesifikke SQL-dialektar og lagringsmotorar. Underlaget byggjer på [mcut](https://crates.io/crates/mcut) for segmentering av kinesisk og blanda tekst, og kombinerer dette med [lexf](https://crates.io/crates/lexf) for normalisering av ordformer. Han er òg gjenbruksbar i `core/expr`, `engine/fts` og fulltekstsøkemodulen i Valkey.

## Hovudfunksjonar

- Ein samla `TsConfig` (støttar automatisk språkgjenkjenning, forenkla og tradisjonell kinesisk, engelsk, fransk, tysk, spansk, russisk, arabisk, hebraisk, japansk, koreansk og fleire andre språk)
- Byggjing og serialisering av `TsVector` (bevarer 1-basert ordposisjonsinformasjon for å støtte `<->` og frasesøking med avstand uttrykt med `<N>`)
- Parseting og utrekning av `TsQuery` (prefiksmatching, vektfiltrering, booleske og fraseoperatorar, relevanspoengsetting med `ts_rank`)
