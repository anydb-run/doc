![Vergelijking van geheugengebruik en meertalige doorvoer tussen mcut en populaire Rust-tokenizerbibliotheken](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplatform: **Apple M2 Max** (`darwin · arm64 · lokale meting · bench profile (LTO=fat)`), waarbij elke engine geïsoleerd wordt geanalyseerd in een apart subproces ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Koude start (ms) | Vast Live-heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabiele allocaties per doorgang |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 keer / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 keer / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 keer / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 keer / 662424 B |

- **Nul-heap-residentie en zeer lage RSS**: `mcut-stream` / `mcut-sm` gebruiken uitsluitend read-only page-fault-mappings via `&'static [u8]`, `Init Heap = 0.0 KB`, wat ongeveer een order van grootte minder fysiek geheugen bespaart ten opzichte van `jieba-rs` (32.5 MB heap) en `charabia` (44.7 MB heap).
- **Nul-heap-allocaties op de hot path**: het stromende `cut_each`-interface voert per documentsegmentatie `0` heap-allocaties uit; `jieba-rs` en `charabia` genereren respectievelijk `1` en duizenden allocaties per doorgang.
- **Volledige dekking van vereenvoudigd en traditioneel Chinees en meertalige teksten**: `mcut-stream` en `mcut-sm` bieden native ondersteuning voor vereenvoudigd Chinees, traditioneel Chinees, Japans, Thais en gemengde teksten in zeven talen; `charabia` bevat onder de standaard offline-instellingen geen Japans. Zie [volledige evaluatiedetails](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
