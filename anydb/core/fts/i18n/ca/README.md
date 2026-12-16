# anydb_fts_core

Un nucli de tokenització i consulta de text complet multilingüe, desacoplat de dialectes SQL específics i motors d'emmagatzematge. Internament, utilitza [mcut](https://crates.io/crates/mcut) per tokenitzar text en xinès i text de llengües mixtes, combinat amb [lexf](https://crates.io/crates/lexf) per a la normalització morfològica, i és compartit per `core/expr`, `engine/fts` i el mòdul de cerca de text complet de Valkey.

## Capacitats clau

- `TsConfig` unificada (admet detecció automàtica de llengua, xinès simplificat/tradicional i llengües que inclouen anglès, francès, alemany, castellà, rus, àrab, hebreu, japonès i coreà)
- Construcció i serialització de `TsVector` (conserva posicions de terme basades en 1 per suportar la recuperació de proximitat de frases `<->` i `<N>`)
- Anàlisi i avaluació de `TsQuery` (coincidència de prefix, filtrat basat en pes, operadors booleans i de frase, i puntuació de rellevància `ts_rank`)
