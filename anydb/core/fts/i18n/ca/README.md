# anydb_fts_core

Un nucli multilingüe de tokenització i consulta de text complet, desacoplat de dialectes SQL i motors d'emmagatzematge específics. A nivell baix, utilitza [mcut](https://crates.io/crates/mcut) per tokenitzar textos en xinès i llengües mixtes, i incorpora [lexf](https://crates.io/crates/lexf) per a la normalització de formes lèxiques, compartit entre `core/expr`, `engine/fts` i el mòdul de cerca a text complet de Valkey.

## Funcionalitats principals

- `TsConfig` unificat (admet la detecció automàtica d'idioma, xinès simplificat i tradicional, així com anglès, francès, alemany, espanyol, rus, àrab, hebreu, japonès i coreà)
- Construcció i serialització de `TsVector` (conserva la informació de posició dels termes, amb indexació a partir de 1, per permetre cerques de proximitat de frases amb `<->` i `<N>`)
- Anàlisi i avaluació de `TsQuery` (coincidència de prefixos, filtratge basat en pesos, operadors booleans i de frases, i puntuació de rellevància `ts_rank`)
