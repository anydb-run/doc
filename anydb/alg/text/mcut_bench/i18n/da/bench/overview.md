![Sammenligning af hukommelsesforbrug og flersproget gennemstrømning mellem mcut og førende Rust-tokeniseringsbiblioteker](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplatform: **Apple M2 Max** (`darwin · arm64 · lokal benchmark · bench profile (LTO=fat)`), hvor hver motor indsamles isoleret i en separat underproces ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Koldstart (ms) | Permanent Live-hæ (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabil allocation pr. gang |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 gange / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 gange / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 gang / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 gange / 662424 B |

- **Nul permanent hæ og ekstremt lav RSS**: `mcut-stream` / `mcut-sm` bruger udelukkende read-only page-mapping af `&'static [u8]`, med `Init Heap = 0.0 KB` – en besparelse på næsten en størrelsesorden i fysisk hukommelse i forhold til `jieba-rs` (32,5 MB hæ) og `charabia` (44,7 MB hæ).
- **Nul hæ-allocation i varmpasset**: `cut_each`-streaminggrænsefladen udfører `0` hæ-allocationer pr. dokumentdeling; `jieba-rs` og `charabia` genererer henholdsvis `1` og tusindvis af hæ-allocationer pr. gang.
- **Fuld dækning af forenklet og traditionel kinesisk samt multilinguale tekster**: `mcut-stream` og `mcut-sm` har native understøttelse af forenklet kinesisk, traditionel kinesisk, japansk, thailandsk og tekst med syv blandede sprog; `charabia` indeholder ikke japansk under offline-defaultfeatures, se [fulde evalueringsdetaljer](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
