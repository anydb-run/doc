![mcut og ledende Rust-tokeniseringsbiblioteker: sammenligning af hukommelsesforbrug og flersproget throughput](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplatform: **Apple M2 Max** (`darwin · arm64 · lokal test · bench profile (LTO=fat)`), hvor hver motor indsamles isoleret i en separat underproces ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Koldstart (ms) | Vedvarende Live-hæk (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabil pr. allokering |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 gange / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 gange / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 gang / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 gange / 662424 B |

- **Nul hæk-residens og ekstremt lav RSS**: `mcut-stream` / `mcut-sm` bruger kun read-only fault-in-mapping af `&'static [u8]`, `Init Heap = 0.0 KB`, hvilket sparer ca. en ordre af stor fysisk hukommelse sammenlignet med `jieba-rs` (32.5 MB hæk) og `charabia` (44.7 MB hæk).
- **Nul hæk-allokeringer på varm sti**: `cut_each`-streaminggrænsefladen udfører `0` hæk-allokeringer ved hver dokumentsplitning; `jieba-rs` og `charabia` genererer henholdsvis `1` og tusindvis af hæk-allokeringer pr. gang.
- **Fuld dækning af forenklet og traditionelt kinesisk samt flersproget tekst**: `mcut-stream` og `mcut-sm` har indbygget understøttelse af forenklet kinesisk, traditionelt kinesisk, japansk, thailandsk samt tekst med blanding af syv sprog; `charabia` omfatter ikke japansk under de offline standardfunktioner. Se [fulde evalueringsdetaljer](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
