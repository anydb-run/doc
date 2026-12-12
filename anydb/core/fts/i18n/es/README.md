# anydb_fts_core

Un núcleo multilingüe de tokenización y consulta de texto completo, desacoplado de dialectos SQL específicos y motores de almacenamiento. En su capa inferior, se basa en [mcut](https://crates.io/crates/mcut) para la segmentación de texto en chino y textos mixtos, y combina [lexf](https://crates.io/crates/lexf) para la normalización de formas léxicas. Además, está disponible para su reutilización en `core/expr`, `engine/fts` y el módulo de búsqueda de texto completo de Valkey.

## Capacidades principales

- `TsConfig` unificado (compatible con detección automática de idioma, chino simplificado y tradicional, inglés, francés, alemán, español, ruso, árabe, hebreo, japonés, coreano, etc.)
- Construcción y serialización de `TsVector` (conserva la información de posición de palabras basada en 1 para admitir búsquedas de distancia de frases con `<->` y `<N>`)
- Análisis y evaluación de `TsQuery` (coincidencia de prefijos, filtrado por peso, operadores booleanos y de frases, y puntuación de relevancia con `ts_rank`)
