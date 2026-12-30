![Compararea mcut cu principalele biblioteci Rust de segmentare: amprenta de memorie și randamentul multilingv](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platforma de testare reală: **Apple M2 Max** (`darwin · arm64 · testare locală · profil de benchmark (LTO=fat)`), fiecare motor este izolat și monitorizat într-un subproces separat ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Pornire la rece (ms) | Live Heap rezident (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alocări pe ciclu în regim staționar |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 ori / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 ori / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 ori / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 ori / 662424 B |

- **Zero heap rezident și RSS extrem de scăzut**: `mcut-stream` / `mcut-sm` utilizează exclusiv o mapare read-only on-page de tip `&'static [u8]`, cu `Init Heap = 0.0 KB`, economisind aproximativ un ordin de mărime de memorie fizică față de `jieba-rs` (32,5 MB heap) și `charabia` (44,7 MB heap).
- **Zero alocări pe heap pe calea fierbinte**: interfața streaming `cut_each` efectuează `0` alocări pe heap la fiecare segmentare de document; `jieba-rs` și `charabia` generează respectiv `1` și mii de alocări pe heap per operație.
- **Acoperire completă: chineză simplificată, tradițională și multilingv**: `mcut-stream` și `mcut-sm` susțin nativ textele în chineză simplificată, chineză tradițională, japoneză, thailandeză și combinații mixte în șapte limbi; `charabia` nu include japoneza în modul implicit offline, pentru detalii, consultați [detaliile complete ale evaluării](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
