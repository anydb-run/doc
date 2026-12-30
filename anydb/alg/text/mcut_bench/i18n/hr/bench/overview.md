![Usporedba memorijskog zauzeća i višejezične propusnosti mcut-a s glavnim Rust bibliotekama za segmentaciju riječi](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testna platforma: **Apple M2 Max** (`darwin · arm64 · lokalno testiranje · bench profile (LTO=fat)`), pri čemu se svaki mehanizam prikuplja izolirano u zasebnom podprocesu ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Pokretač | Hladni pokret (ms) | Stalni Live heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Dodjele u stacionarnom stanju |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 puta / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 puta / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 put / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 puta / 662424 B |

- **Nula stalnog heap-a i iznimno nizak RSS**: `mcut-stream` / `mcut-sm` koriste isključivo `&'static [u8]` samo-čitaj mapiranje s naknadnim učitavanjem stranica (fault-on-demand), `Init Heap = 0.0 KB`, čime uštedjavaju približno jedan red veličine fizičke memorije u odnosu na `jieba-rs` (32.5 MB heap) i `charabia` (44.7 MB heap).
- **Nula heap dodjela na vrućem putu**: strimsko sučelje `cut_each` obavlja `0` heap dodjela po svakoj podjeli dokumenta; `jieba-rs` i `charabia` po iteraciji generiraju odnosa `1` i tisuće heap dodjela.
- **Potpuna pokrivenost pojednostavljenim i tradicionalnim kineskim te više jezika**: `mcut-stream` i `mcut-sm` izvorno podržavaju pojednostavljeni kineski, tradicionalni kineski, japanski, tajlandski te miješane tekstove na sedam jezika; `charabia` u zadanoj izvanmrežnoj konfiguraciji ne uključuje japanski jezik. Više pojedinosti u [detaljan pregled testiranja](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
