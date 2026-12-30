![Comparaison de mcut et des principaux tokenizers Rust en termes d'empreinte mémoire et de débit multilingue](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Plateforme de test réel : **Apple M2 Max** (`darwin · arm64 · test local · bench profile (LTO=fat)`), chaque moteur étant isolé et mesuré dans un sous-processus distinct ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)) :

| Moteur | Démarrage à froid (ms) | Live Heap résident (KB) | RSS max (KB) | zh_doc (Mo/s) | zht_doc (Mo/s) | mixed_doc (Mo/s) | Allocations par appel (régime nominal) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 fois / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 fois / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 fois / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 fois / 662424 B |

- **Zéro heap résident et RSS extrêmement faible** : `mcut-stream` / `mcut-sm` reposent uniquement sur un mapping en lecture seule de `&'static [u8]` (défaut de page), avec `Init Heap = 0,0 KB`, soit environ un ordre de grandeur de mémoire physique en moins que `jieba-rs` (32,5 Mo de heap) et `charabia` (44,7 Mo de heap).
- **Zéro allocation heap sur le chemin critique** : l'interface stream `cut_each` effectue `0` allocation heap par découpage de document ; `jieba-rs` et `charabia` génèrent respectivement `1` et des milliers d'allocations heap par appel.
- **Couverture complète du chinois simplifié/traditionnel et multilingue** : `mcut-stream` et `mcut-sm` prennent nativement en charge le chinois simplifié, le chinois traditionnel, le japonais, le thaï et des textes mêlant sept langues ; `charabia` n'inclut pas le japonais dans ses fonctionnalités par défaut hors ligne, voir les [détails complets de l'évaluation](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
