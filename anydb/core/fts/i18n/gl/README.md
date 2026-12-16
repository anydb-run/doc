# anydb_fts_core

Un núcleo multilingüe de tokenización e consulta de texto completo, desacoplado de dialectos SQL e motores de almacenamento específicos. Internamente, emprega [mcut](https://crates.io/crates/mcut) para tokenizar texto chinés e de linguas mixtas, combinado con [lexf](https://crates.io/crates/lexf) para a normalización morfolóxica, e compárteo `core/expr`, `engine/fts` e o módulo de busca de texto completo de Valkey.

## Capacidades clave

- `TsConfig` unificado (admite detección automática de idioma, chinés simplificado/tradicional e idiomas como inglés, francés, alemán, español, ruso, árabe, hebreo, xaponés e coreano)
- Construción e serialización de `TsVector` (conserva as posicións dos termos baseadas en 1 para soportar a recuperación de proximidade de frases mediante `<->` e `<N>`)
- Análise e avaliación de `TsQuery` (coincidencia de prefixos, filtraxe baseada en pesos, operadores booleanos e de frase, e puntuación de relevancia de `ts_rank`)
