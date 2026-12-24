# anydb_fts_core

Un núcleo de segmentación y consulta de texto completo multilingüe, desacoplado de dialectos SQL y motores de almacenamiento específicos. En su capa subyacente utiliza [mcut](https://crates.io/crates/mcut) para la segmentación de textos en chino y lenguas mixtas, e incorpora [lexf](https://crates.io/crates/lexf) para la normalización de formas léxicas, sirviendo de base compartida para `core/expr`, `engine/fts` y el módulo de búsqueda de texto completo de Valkey.

## Funcionalidades principales

- `TsConfig` unificado (con detección automática de idioma, chino simplificado y tradicional, además de inglés, francés, alemán, español, ruso, árabe, hebreo, japonés y coreano)
- Construcción y serialización de `TsVector` (conserva la información de posición de términos, que comienza en 1, para admitir la búsqueda de proximidad de frases mediante `<->` y `<N>`)
- Análisis y evaluación de `TsQuery` (coincidencia por prefijo, filtrado basado en pesos, operadores booleanos y de frases, y puntuación de relevancia mediante `ts_rank`)
