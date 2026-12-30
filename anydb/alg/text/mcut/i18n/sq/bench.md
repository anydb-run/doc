![mcut dhe bibliotekat kryesore Rust të segmentimit fjalor: krahasim i përdorimit të memorisë dhe i prodhueshmërisë multigjuhësore](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platforma e provuar: **Apple M2 Max** (`darwin · arm64 · provim lokal · profil benchmark (LTO=fat)`), çdo motor u mbledh i izoluar në një nën-proces të pavarur ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motori | Nisja e ftohtë (ms) | Kujtesa Live e qëndruese (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Shpërndarje për cikël në regjim të qëndrueshëm |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 herë / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 herë / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 herë / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 herë / 662424 B |

- **Zero kujtesë e qëndruese dhe RSS jashtëzakonisht i ulët**: `mcut-stream` / `mcut-sm` përdorin vetëm mapim vetëm-për-lexim me faqe munguese (`&'static [u8]`), `Init Heap = 0.0 KB`, duke ruajtur rreth një urdhër më shumë kujtesë fizike krahasuar me `jieba-rs` (32.5 MB kujtesë) dhe `charabia` (44.7 MB kujtesë).
- **Zero shpërndarje kujtese në shtegun e nxehtë**: interfasi i rrjedhës `cut_each` ekzekton `0` shpërndarje kujtese për çdo ndarje dokumenti; `jieba-rs` dhe `charabia` gjenerojnë përkatësisht `1` dhe mijëra shpërndarje kujtese për çdo herë.
- **Mbulim i plotë i kinezishtes së thjeshtuar, tradicionale dhe multigjuhësh**: `mcut-stream` dhe `mcut-sm` mbështesin në mënyrë origjinale tekstin në kinezishten e thjeshtuar, kinezishten tradicionale, japonisht, tajlandisht dhe shtatë gjuhë të përziera; `charabia` në veçoritë standarde offline nuk përfshin japonishten, shih [detajet e plota të vlerësimit](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
