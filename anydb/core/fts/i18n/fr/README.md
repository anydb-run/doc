# anydb_fts_core

Un noyau multilingue de tokenisation et de requête en texte intégral, indépendant de tout dialecte SQL ou moteur de stockage spécifique. Il s'appuie en interne sur [mcut](https://crates.io/crates/mcut) pour segmenter les textes en chinois et en langues mixtes, et sur [lexf](https://crates.io/crates/lexf) pour la normalisation lexicale, et est partagé par `core/expr`, `engine/fts` ainsi que le module de recherche en texte intégral de Valkey.

## Fonctionnalités principales

- Un `TsConfig` unifié (avec détection automatique de la langue, prise en charge du chinois simplifié et traditionnel, ainsi que de l'anglais, du français, de l'allemand, de l'espagnol, du russe, de l'arabe, de l'hébreu, du japonais et du coréen)
- La construction et la sérialisation de `TsVector` (en conservant les positions des termes, indexées à partir de 1, afin de prendre en charge la recherche de proximité des phrases avec `<->` et `<N>`)
- L'analyse et l'évaluation de `TsQuery` (correspondance par préfixe, filtrage pondéré, opérateurs booléens et de phrase, ainsi que le calcul du score de pertinence `ts_rank`)
