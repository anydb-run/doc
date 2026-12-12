# anydb_fts_core

Un núcleo multilingüe de tokenización e consulta de texto completo, desacoplado de dialectos SQL concretos e motores de almacenamento; na súa base, emprega [mcut](https://crates.io/crates/mcut) para segmentar textos en chinés e mixtos, e combina [lexf](https://crates.io/crates/lexf) para a normalización de formas léxicas, podendo ser reutilizado por `core/expr`, `engine/fts` e o módulo de busca de texto completo de Valkey.

## Capacidades principais

- Unificación de `TsConfig` (compatible coa detección automática de idioma, chinés simplificado e tradicional, inglés, francés, alemán, español, ruso, árabe, hebreo, xaponés, coreano, entre outros idiomas)
- Construción e serialización de `TsVector` (consérvanse as posicións de palabra baseadas en 1 para soportar a busca de proximidade de frases con `<->` e `<N>`)
- Análise e avaliación de `TsQuery` (coincidencia de prefixos, filtrado por peso, operadores booleanos e de frases, puntuación de relevancia con `ts_rank`)
