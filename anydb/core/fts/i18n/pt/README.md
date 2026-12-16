# anydb_fts_core

Um núcleo multilíngue de tokenização e consulta de texto completo, desacoplado de dialectos SQL e motores de armazenamento específicos. Internamente, utiliza [mcut](https://crates.io/crates/mcut) para tokenizar textos em chinês e em idiomas mistos, combinado com [lexf](https://crates.io/crates/lexf) para normalização morfológica, e é compartilhado por `core/expr`, `engine/fts` e o módulo de busca de texto completo do Valkey.

## Principais Funcionalidades

- `TsConfig` unificado (suporta detecção automática de idioma, chinês simplificado/tradicional e idiomas como inglês, francês, alemão, espanhol, russo, árabe, hebraico, japonês e coreano)
- Construção e serialização de `TsVector` (mantém posições de termos com indexação a partir de 1 para suportar a recuperação de proximidade de frases com `<->` e `<N>`)
- Análise e avaliação de `TsQuery` (correspondência de prefixos, filtragem baseada em peso, operadores booleanos e de frase, e pontuação de relevância com `ts_rank`)
