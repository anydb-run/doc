![Poređenje potrošnje memorije i višejezičnog protoka između mcut-a i vodećih Rust biblioteka za tokenizaciju](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Тестирана платформа: **Apple M2 Max** (`darwin · arm64 · локално тестирање · bench profile (LTO=fat)`), сваки енџин се изолује у засебном подпроцесу за прикупљање података ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Inžin | Hladno pokretanje (ms) | Stalni Live heap (KB) | Maks. RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alokacije u stacionarnom stanju |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 poziva / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 poziva / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 poziv / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 poziva / 662424 B |

- **Nula stalnog heap-a i izuzetno nizak RSS**: `mcut-stream` / `mcut-sm` koriste isključivo read-only mapiranje stranica preko `&'static [u8]`, `Init Heap = 0.0 KB`, što štedi približno jedan red veličine fizičke memorije u poređenju sa `jieba-rs` (32,5 MB heap) i `charabia` (44,7 MB heap).
- **Nula heap alocacija na kritičnom putu**: `cut_each` streaming interfejs izvodi `0` heap alocacija pri svakom sečenju dokumenta; `jieba-rs` i `charabia` svakim putom izazivaju po `1` odnosno hiljadu alocacija.
- **Потпуна подршка за поједностављени и традиционални кинески, као и за више језика**: `mcut-stream` и `mcut-sm` изворно подржавају поједностављени кинески, традиционални кинески, јапански, тајландски и мешовит текст на седам језика; `charabia` у подразумеваним офлајн функцијама не обухвата јапански језик, детаље погледајте у [потпуној анализи резултата](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
