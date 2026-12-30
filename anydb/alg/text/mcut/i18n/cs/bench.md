![Srovnání mcut s hlavními Rustovými knižnicemi pro tokenizaci: spotřeba paměti a throughput pro více jazyků](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testovací platforma: **Apple M2 Max** (`darwin · arm64 · místní test · bench profile (LTO=fat)`), jednotlivé enginy byly sbírány izolovaně v samostatných podprocesech ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Studený start (ms) | Rezidentní Live heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alokace v ustáleném stavu |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0× / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0× / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1× / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525× / 662424 B |

- **Nulový rezidentní heap a extrémně nízké RSS**: `mcut-stream` / `mcut-sm` používají pouze read-only page-fault mapping přes `&'static [u8]`, `Init Heap = 0.0 KB`, což šetří přibližně o řád fyzické paměti oproti `jieba-rs` (32,5 MB heap) a `charabia` (44,7 MB heap).
- **Nulová heap alokace na horké cestě**: streamovací rozhraní `cut_each` provádí při každém rozdělení dokumentu `0` heap alokací; `jieba-rs` a `charabia` generují respektive `1` a tisíce heap alokací za běh.
- **Kompletní pokrytí zjednodušené i tradiční čínštiny a více jazyků**: `mcut-stream` a `mcut-sm` nativně podporují zjednodušenou čínštinu, tradiční čínštinu, japonštinu, thajštinu i směsice sedmi jazyků; `charabia` ve výchozích offline funkcích japonštinu neobsahuje, podrobnosti viz [úplné výsledky testování](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
