# anydb_fts_core

Un núcleo multilingüe de tokenización e consulta de texto completo, desacoplado de dialectos SQL e motores de almacenamento específicos. Na súa base emprega [mcut](https://crates.io/crates/mcut) para tokenizar textos en chinés e linguas mixtas, e combínao con [lexf](https://crates.io/crates/lexf) para a normalización morfolóxica, para uso compartido entre `core/expr`, `engine/fts` e o módulo de busca de texto completo de Valkey.

## Funcionalidades principais

- `TsConfig` unificado (con detección automática de idioma, chinés simplificado e tradicional, e inglés, francés, alemán, español, ruso, árabe, hebreo, xaponés e coreano)
- Construción e serialización de `TsVector` (conserva a información da posición das entradas, que comeza en 1, para permitir a busca de proximidade de frases con `<->` e `<N>`)
- Análise e avaliación de `TsQuery` (coincidencia de prefixos, filtraxe baseada en pesos, operadores booleanos e de frases, e puntuación de relevancia de `ts_rank`)
