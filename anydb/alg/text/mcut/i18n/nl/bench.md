![Vergelijking van mcut met gangbare Rust-tokenisatiebibliotheken: geheugengebruik en meertalige doorvoer](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplatform: **Apple M2 Max** (`darwin · arm64 · lokaal getest · bench profile (LTO=fat)`), waarbij elke engine in een geïsoleerd subproces wordt geanalyseerd ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Koudstart (ms) | Standaard Live-heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabiel per toewijzing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 keer / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 keer / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 keer / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 keer / 662424 B |

- **Null-heap-staat en zeer laag RSS**: `mcut-stream` / `mcut-sm` gebruiken uitsluitend een read-only pagedefect-mapping via `&'static [u8]`, `Init Heap = 0.0 KB`, bespaart ongeveer een grootte-orde aan fysiek geheugen ten opzichte van `jieba-rs` (32.5 MB heap) en `charabia` (44.7 MB heap).
- **Null-heap-toewijzing op de hot path**: de streaming-interface `cut_each` voert bij elke documentsectie `0` heap-toewijzingen uit; `jieba-rs` en `charabia` produceren respectievelijk `1` en duizenden heap-toewijzingen per keer.
- **Volledige dekking van vereenvoudigd en traditioneel Chinees en meertalig**: `mcut-stream` en `mcut-sm` bieden native ondersteuning voor vereenvoudigd Chinees, traditioneel Chinees, Japans, Thais en gemengde teksten in zeven talen; `charabia` bevat onder de standaard offline-instellingen geen Japans. Zie de [gedetailleerde testresultaten](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md) voor meer informatie.
