# anydb_fts_core

Núcleo multilíngue de segmentação e consulta de texto completo, desacoplado de dialetos SQL específicos e de motores de armazenamento; na camada base, utiliza [mcut](https://crates.io/crates/mcut) para segmentação de chinês e textos mistos, em combinação com [lexf](https://crates.io/crates/lexf) para normalização de formas lexicais, e é reutilizado por `core/expr`, `engine/fts` e pelo módulo de busca de texto completo do Valkey.

## Principais funcionalidades

- `TsConfig` unificado (suporta detecção automática de idioma, chinês simplificado e tradicional, inglês, francês, alemão, espanhol, russo, árabe, hebraico, japonês, coreano, etc.)
- Construção e serialização de `TsVector` (mantém posições de palavras baseadas em 1 para permitir busca por distância de frases com `<->` e `<N>`)
- Análise e avaliação de `TsQuery` (correspondência por prefixo, filtragem por peso, operadores booleanos e de frase, pontuação de relevância com `ts_rank`)
