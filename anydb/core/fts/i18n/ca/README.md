# anydb_fts_core

Un nucli multilingüe de segmentació i consulta de text complet, desacoblat de dialectes SQL i motors d'emmagatzematge específics, basat a nivell inferior en [mcut](https://crates.io/crates/mcut) per segmentar xinès i text mixt, i combinat amb [lexf](https://crates.io/crates/lexf) per normalitzar les formes dels mots; alhora, està disponible per a reutilització per part de `core/expr`, `engine/fts` i el mòdul de cerca de text complet de Valkey.

## Capacitats principals

- Unificació de `TsConfig` (compatibilitat amb detecció automàtica de l'idioma, xinès simplificat i tradicional, anglès, francès, alemany, castellà, rus, àrab, hebreu, japonès, coreà i altres idiomes)
- Construcció i serialització de `TsVector` (conservació de la informació de posicions dels mots basada en 1 per permetre cerques de distància de frases amb `<->` i `<N>`)
- Anàlisi i avaluació de `TsQuery` (correspondència de prefixos, filtratge per ponderació, operadors booleans i de frases, i puntuació de rellevància mitjançant `ts_rank`)
