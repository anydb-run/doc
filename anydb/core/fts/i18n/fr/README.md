# anydb_fts_core

Un noyau multilingue de tokenisation et de requête en texte intégral, découplé des dialectes SQL et des moteurs de stockage spécifiques. En interne, il utilise [mcut](https://crates.io/crates/mcut) pour la tokenisation du texte chinois et multilingue, combiné à [lexf](https://crates.io/crates/lexf) pour la normalisation morphologique, et est partagé par `core/expr`, `engine/fts` et le module de recherche en texte intégral de Valkey.

## Fonctionnalités clés

- `TsConfig` unifié (prise en charge de la détection automatique de la langue, du chinois simplifié/traditionnel, et de langues telles que l'anglais, le français, l'allemand, l'espagnol, le russe, l'arabe, l'hébreu, le japonais et le coréen)
- Construction et sérialisation de `TsVector` (conserve les positions des termes indexées à partir de 1 pour prendre en charge la récupération par proximité de phrases via `<->` et `<N>`)
- Analyse et évaluation de `TsQuery` (correspondance par préfixe, filtrage pondéré, opérateurs booléens et de phrase, et calcul de pertinence via `ts_rank`)
