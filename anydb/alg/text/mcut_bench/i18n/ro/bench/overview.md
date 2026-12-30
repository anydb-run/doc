![Comparație între mcut și bibliotecile populare de tokenizare Rust privind consumul de memorie și debitul multilingv](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platformă de testare reală: **Apple M2 Max** (`darwin · arm64 · testare locală · bench profile (LTO=fat)`), fiecare motor a fost izolat și colectat într-un subproces separat ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Pornire rece (ms) | Stivă Live rezidentă (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alocări pe apel la regim stabil |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 ori / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 ori / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 ori / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 ori / 662424 B |

- **Stivă rezidentă nulă și RSS extrem de scăzut**: `mcut-stream` / `mcut-sm` utilizează doar mapare pe pagini de doar citire `&'static [u8]`, `Init Heap = 0.0 KB`, economisind aproximativ un ordin de mărime de memorie fizică comparativ cu `jieba-rs` (stivă de 32.5 MB) și `charabia` (stivă de 44.7 MB).
- **Alocare zero pe stivă în calea fierbinte**: interfața în flux `cut_each` execută `0` alocări pe stivă per segmentare de document; `jieba-rs` și `charabia` generează respectiv `1` și mii de alocări pe stivă per apel.
- **Acoperire completă a chinezei simplificate/tradiționale și a textelor multilingve**: `mcut-stream` și `mcut-sm` suportă nativ text în chineză simplificată, chineză tradițională, japoneză, thailandeză și texte mixte în șapte limbi; `charabia` nu include japoneza în setul de funcții implicite offline, pentru detalii consultați [detaliile complete ale evaluării](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
