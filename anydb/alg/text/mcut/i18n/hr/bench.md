![Usporedba potrošnje memorije i propusnosti za više jezika mcuta s glavnim Rust bibliotekama za tokenizaciju](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testna platforma: **Apple M2 Max** (`darwin · arm64 · lokalno testiranje · bench profile (LTO=fat)`), podaci za svaki mehanizam prikupljani su izolirano u zasebnim podprocesima ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Hladni start (ms) | Residentna Live poluh (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alociranje po pozivu (stabilno stanje) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 puta / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 puta / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 puta / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 puta / 662424 B |

- **Nula residentne poluhe i izrazito nizak RSS**: `mcut-stream` / `mcut-sm` koriste isključivo read-only page-in mapiranje putem `&'static [u8]`, `Init Heap = 0.0 KB`, što donosi uštedu od približno jedan red veličine fizičke memorije u odnosu na `jieba-rs` (32.5 MB poluhe) i `charabia` (44.7 MB poluhe).
- **Nula alociranja poluhe na top putu**: streaming sučelje `cut_each` izvršava `0` alociranja poluhe po segmentiranju dokumenta; `jieba-rs` i `charabia` svaki put generiraju `1` odnosno tisuće alociranja poluhe.
- **Potpuna pokrivenost pojednostavljenog i tradicionalnog kineskog te više jezika**: `mcut-stream` i `mcut-sm` izvorno podržavaju pojednostavljeni kineski, tradicionalni kineski, japanski, tajlandski te miješane tekstove na sedam jezika; `charabia` u zadanim značajkama za izvanmrežni rad ne uključuje japanski, za više pojedinosti vidi [detaljan pregled testiranja](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
