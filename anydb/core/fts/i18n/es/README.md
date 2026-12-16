# anydb_fts_core

Un núcleo multilingüe de tokenización y consulta de texto completo, desacoplado de dialectos SQL y motores de almacenamiento específicos. Internamente, utiliza [mcut](https://crates.io/crates/mcut) para tokenizar texto en chino y en idiomas mixtos, combinado con [lexf](https://crates.io/crates/lexf) para la normalización morfológica, y es compartido por `core/expr`, `engine/fts` y el módulo de búsqueda de texto completo de Valkey.

## Funcionalidades clave

- `TsConfig` unificado (admite detección automática de idioma, chino simplificado y tradicional, e idiomas como inglés, francés, alemán, español, ruso, árabe, hebreo, japonés y coreano)
- Construcción y serialización de `TsVector` (mantiene las posiciones de los términos basadas en 1 para admitir la recuperación de proximidad de frases mediante `<->` y `<N>`)
- Análisis y evaluación de `TsQuery` (coincidencia de prefijos, filtrado basado en peso, operadores booleanos y de frases, y puntuación de relevancia con `ts_rank`)
