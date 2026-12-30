![mcut jämfört med ledande Rust-tokeniseringsbibliotek avseende minnesanvändning och flerspråkig genomströmning](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplattform: **Apple M2 Max** (`darwin · arm64 · lokal testning · bench profile (LTO=fat)`), där varje motor samlar in data isolerat i en separat underprocess ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Kallstart (ms) | Resident live-heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stadigstillning per tilldelning |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 gånger / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 gånger / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 gång / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 gånger / 662424 B |

- **Noll resident heap och extremt låg RSS**: `mcut-stream` / `mcut-sm` använder enbart skrivskyddad sidmappning av `&'static [u8]`, `Init Heap = 0,0 KB`, vilket sparar ungefär en storleksordning fysiskt minne jämfört med `jieba-rs` (32,5 MB heap) och `charabia` (44,7 MB heap).
- **Noll heap-tilldelningar på het spår**: ström-gränssnittet `cut_each` utför `0` heap-tilldelningar per dokumentdelning; `jieba-rs` och `charabia` skapar å respektive `1` och tusentals heap-tilldelningar per anrop.
- **Fullt stöd för förenklad och traditionell kinesiska samt flerspråkig text**: `mcut-stream` och `mcut-sm` har inbyggt stöd för förenklad kinesiska, traditionell kinesiska, japanska, thailändska samt text blandad på sju språk; `charabia` inkluderar inte japanska i standardinställningen för offline-läge. Se [detaljerad utvärdering](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
