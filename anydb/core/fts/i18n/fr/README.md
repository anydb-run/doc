# anydb_fts_core

Noyau multilingue de segmentation et de requête plein texte, indépendant des dialectes SQL et des moteurs de stockage. Il s'appuie sur [mcut](https://crates.io/crates/mcut) pour la segmentation du chinois et des textes mixtes, et combine [lexf](https://crates.io/crates/lexf) pour la normalisation des formes de mots. Il est réutilisable par `core/expr`, `engine/fts` ainsi que par le module de recherche plein texte de Valkey.

## Fonctionnalités principales

- `TsConfig` unifié (prend en charge la détection automatique de la langue, le chinois simplifié et traditionnel, ainsi que l'anglais, le français, l'allemand, l'espagnol, le russe, l'arabe, l'hébreu, le japonais, le coréen, etc.)
- Construction et sérialisation de `TsVector` (conserve les positions des mots en base 1 pour permettre les recherches de distance de phrase avec `<->` et `<N>`)
- Analyse et évaluation de `TsQuery` (correspondance de préfixe, filtrage par poids, opérateurs booléens et de phrase, score de pertinence `ts_rank`)
