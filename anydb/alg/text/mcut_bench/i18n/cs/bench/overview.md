![Srovnání mcut s hlavními Rust knihovnami pro tokenizaci z hlediska paměťové náročnosti a vícejazyčné propustnosti](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testovací platforma: **Apple M2 Max** (`darwin · arm64 · místní test · bench profile (LTO=fat)`), jednotlivé enginy byly sbírány izolovaně v samostatných podprocesech ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Studený start (ms) | Trvalý live heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alokace na cyklus (ustálený stav) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0× / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0× / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1× / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525× / 662424 B |

- **Nulový trvalý heap a velmi nízké RSS**: `mcut-stream` / `mcut-sm` používají pouze čtení z mapování na poptávku (demand paging) přes `&'static [u8]`, `Init Heap = 0.0 KB`, což šetří přibližně o řád fyzické paměti oproti `jieba-rs` (32,5 MB heap) a `charabia` (44,7 MB heap).
- **Nulové alokace v kódu na horké cestě**: Streamovací rozhraní `cut_each` při každém dělení dokumentu provede `0` alokací v kódu; `jieba-rs` a `charabia` generují za každý cyklus resp. `1` a přes tisíc alokací v kódu.
- **Kompletní pokrytí zjednodušené i tradiční čínštiny a více jazyků**: `mcut-stream` a `mcut-sm` nativně podporují zjednodušenou čínštinu, tradiční čínštinu, japonštinu, thajštinu a směsice sedmi jazyků; `charabia` ve výchozích offline funkcích neobsahuje japonštinu, podrobnosti viz [úplné výsledky testování](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
