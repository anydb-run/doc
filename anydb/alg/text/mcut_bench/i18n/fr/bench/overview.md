![Comparaison de l'empreinte mémoire et du débit multilingue de mcut et des principales bibliothèques de tokenisation Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Plateforme de test réelle : **Apple M2 Max** (`darwin · arm64 · test local · bench profile (LTO=fat)`), chaque moteur est isolé et mesuré dans un sous-processus distinct ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)) :

| Moteur | Démarrage à froid (ms) | Tas live résident (Ko) | Max RSS (Ko) | zh_doc (Mo/s) | zht_doc (Mo/s) | mixed_doc (Mo/s) | Allocations par opération en régime permanent |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 fois / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 fois / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 fois / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 fois / 662424 B |

- **Tas résident nul et RSS extrêmement faible** : `mcut-stream` / `mcut-sm` repose uniquement sur des mappages en lecture seule avec défaut de page sur `&'static [u8]`, `Init Heap = 0,0 Ko`, ce qui représente une économie d'environ un ordre de grandeur en mémoire physique par rapport à `jieba-rs` (32,5 Mo de tas) et `charabia` (44,7 Mo de tas).
- **Zéro allocation tas sur le chemin critique** : l'interface en flux `cut_each` effectue `0` allocation tas à chaque découpage de document ; `jieba-rs` et `charabia` en génèrent respectivement `1` et plus d'un millier par opération.
- **Couverture complète du chinois simplifié, traditionnel et multilingue** : `mcut-stream` et `mcut-sm` prennent nativement en charge le chinois simplifié, le chinois traditionnel, le japonais, le thaï et des mélanges de sept langues ; `charabia` n'inclut pas le japonais dans ses fonctionnalités par défaut hors ligne, voir [le détail complet de l'évaluation](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
