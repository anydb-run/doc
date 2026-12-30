![Poređenje mcut-a sa vodećim Rust bibliotekama za segmentaciju reči – zauzeće memorije i višejezični protok](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testirana platforma: **Apple M2 Max** (`darwin · arm64 · lokalno merenje · bench profile (LTO=fat)`), podaci za svaki motor prikupljaju se izolovano u zasebnim podprocesima ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Hladni start (ms) | Stalni Live stog (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabilno: alokacije po operaciji |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 puta / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 puta / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 put / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 puta / 662424 B |

- **Nulto stalno zauzimanje stoga i izuzetno nizak RSS**: `mcut-stream` / `mcut-sm` koriste isključivo `&'static [u8]` mapiranje samo za čitanje sa mehanizmom page fault, `Init Heap = 0,0 KB`, čime štede otprilike jedan red veličine fizičke memorije u odnosu na `jieba-rs` (stog 32,5 MB) i `charabia` (stog 44,7 MB).
- **Nulte alokacije stoga u top putanji**: `cut_each` streaming interfejs vrši `0` alokacija stoga po segmentaciji dokumenta; `jieba-rs` i `charabia` stvaraju po `1` odnosno preko hiljadu alokacija stoga po operaciji.
- **Potpuna pokrivenost pojednostavljenim i tradicionalnim kineskim i višezimeničnim jezičkim sadržajem**: `mcut-stream` i `mcut-sm` izvorno podržavaju pojednostavljeni kineski, tradicionalni kineski, japanski, tajlandski i mešovite tekstove na sedam jezika; `charabia` u podrazumevanom offline skupu funkcionalnosti ne obuhvata japanski jezik, detalji u [potpunom izveštaju o ocenama](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
