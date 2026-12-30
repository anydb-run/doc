![mcut kaj ĉefaj Rust-vortiglibrejoj: komparo de memuzo kaj multlingva trapaso](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Praktika testplatformo: **Apple M2 Max** (`darwin · arm64 · loka mezuro · bench profile (LTO=fat)`), ĉiuj inĝenoj estas izole kolektitaj en sendependaj subprocezoj ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Inĝeno | Malvarma starto (ms) | Loĝanta Live-ĉasmo (KB) | Maks RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Ĉi-stala aloko per operaco |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 foje / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 foje / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 foje / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 foje / 662424 B |

- **Nula loĝanta ĉasmo kaj tre malalta RSS**: `mcut-stream` / `mcut-sm` uzas nur `&'static [u8]` nur-legan pagfal-mapadon, `Init Heap = 0.0 KB`, proksimume unu ordono malpli da fizika memo ol `jieba-rs` (32.5 MB ĉasmo) kaj `charabia` (44.7 MB ĉasmo).
- **Nula ĉasmalo en la varma vojo**: `cut_each` flua interfaco faras `0` ĉasmojn per dumenta divido; `jieba-rs` kaj `charabia` produktas respektive `1` kaj milojn da ĉasmoj per vico.
- **Plena kovro de simpligita ĉina, tradicia ĉina kaj multlingva teksto**: `mcut-stream` kaj `mcut-sm` nature subtenas simpligitan ĉinan, tradician ĉinan, japanan, tajlandan kaj tekston kun sep lingvoj miksitaj; `charabia` ne enhavas japanan lingvon sub la defaŭta fora trajto; por detaloj, vidu [plenan detalan testan liston](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
