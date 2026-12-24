# anydb_fts_core

Um núcleo multilíngue de segmentação e consulta de texto completo, desacoplado de dialectos SQL e motores de armazenamento específicos. No nível inferior, utiliza [mcut](https://crates.io/crates/mcut) para segmentar textos em chinês e em línguas mistas e emprega [lexf](https://crates.io/crates/lexf) para a normalização de formas lexicais, sendo compartilhado por `core/expr`, `engine/fts` e o módulo de busca de texto completo do Valkey.

## Funcionalidades principais

- `TsConfig` unificado (suporta detecção automática de idioma, chinês simplificado e tradicional, além de inglês, francês, alemão, espanhol, russo, árabe, hebraico, japonês e coreano)
- Construção e serialização de `TsVector` (mantém as posições dos termos com base 1 para suportar busca de proximidade de frases com `<->` e `<N>`)
- Análise e avaliação de `TsQuery` (correspondência por prefixo, filtragem baseada em pesos, operadores booleanos e de frase, além da pontuação de relevância `ts_rank`)
