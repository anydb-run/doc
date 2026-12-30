![mcut dhe bibliotekat kryesore të tokenizimit në Rust: krahasimi i përdorimit të memories dhe xhiros shumëgjuhëshe](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platforma e testuar: **Apple M2 Max** (`darwin · arm64 · test lokal · profil benchmark (LTO=fat)`), çdo motor u mbledh i izoluar në një nën-proces të veçantë ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Nisje e ftohtë (ms) | Live Heap e qëndrueshme (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Ndarje në gjendje të qëndrueshme (për iteracion) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 herë / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 herë / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 herë / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 herë / 662424 B |

- **Bazë e kujteses nulle dhe RSS shumë i ulët**: `mcut-stream` / `mcut-sm` përdorin vetëm hartim vetëm-për-lexim të faqeve statike `&'static [u8]`, `Init Heap = 0.0 KB`, duke kursyer rreth një rend madhësie kujtesë fizike krahasuar me `jieba-rs` (32.5 MB heap) dhe `charabia` (44.7 MB heap).
- **Zero allocations në shtegun e nxehtë**: interfaqsi e rrjedhshme `cut_each` kryen `0` ndarje kujtese për çdo dokumente; `jieba-rs` dhe `charabia` prodhojnë përkatësisht `1` dhe mijëra ndarje kujtese për çdo dokumente.
- **Mbulojë e plotë për kinezishten e thjeshtuar, tradicionale dhe gjuhë të shumta**: `mcut-stream` dhe `mcut-sm` mbështesin në mënyrë native tekstin në kinezishten e thjeshtuar, kinezishten tradicionale, japonisht, tajlandisht dhe shtatë gjuhë të përziera; `charabia` në konfigurimin e saj parazgjedhor offline nuk përfshin japonishten, shih [detajet e plota të vlerësimit](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
