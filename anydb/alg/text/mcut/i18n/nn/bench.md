![mcut samanlikna med store Rust-tokeniseringsbibliotek: minnebruk og flerspråkleg gjennomsetting](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplattform: **Apple M2 Max** (`darwin · arm64 · lokalt testa · bench profile (LTO=fat)`), kvar motor isolert i eigen underprosess ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Kalstart (ms) | Permanent live-haus (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabilt: allokeringar per kall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 gonger / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 gonger / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 gong / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 gonger / 662424 B |

- **Ingen permanent hus og svært låg RSS**: `mcut-stream` / `mcut-sm` brukar berre skriververnande side-innmapping av `&'static [u8]`, `Init Heap = 0.0 KB`, og sparar omtrent ein storleiksordre fysisk minne samanlikna med `jieba-rs` (32.5 MB hus) og `charabia` (44.7 MB hus).
- **Null husallokeringar i varmpasset**: `cut_each`-strømagreieret utfører `0` husallokeringar ved kvar dokumentsnitt; `jieba-rs` og `charabia` gjev høvesvis `1` og fleire tusen husallokeringar per kall.
- **Full dekning av forenkla/tradisjonell kinesisk og fleirspråk**: `mcut-stream` og `mcut-sm` har innbygd støtte for forenkla kinesisk, tradisjonelt kinesisk, japansk, thailandsk og blanda tekst på sju språk; `charabia` omfattar ikkje japansk med standardinnstillingane i frakople modus. Sjå [den fullstendige testrapporten](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md) for detaljar.
