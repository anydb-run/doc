![mcut og ledende Rust-tokeniseringsbiblioteker: sammenligning av minnebruk og flerspråklig gjennomstrømning](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Måleplattform: **Apple M2 Max** (`darwin · arm64 · lokal måling · bench profile (LTO=fat)`), data for hver motor samles isolert i en egen underprosess ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Kald start (ms) | Permanent Live-haug (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Steady-state-allokeringer per kjøring |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 ganger / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 ganger / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 gang / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 ganger / 662424 B |

- **Nullt permanent haugbruk og svært lav RSS**: `mcut-stream` / `mcut-sm` bruker kun readbare minnekort-mappinger via `&'static [u8]`, med `Init Heap = 0.0 KB` – omtrent en størrelsesklasse lavere fysisk minnebruk enn `jieba-rs` (32.5 MB haug) og `charabia` (44.7 MB haug).
- **Nullt haugallokering på varm stikkvei**: `cut_each`-strøm-grensesnittet utfører `0` haugallokeringer per dokumentdeling. `jieba-rs` og `charabia` genererer henholdsvis `1` og over tusen haugallokeringer per kjøring.
- **Full dekning av forenklet og tradisjonell kinesisk samt flerspråklige tekster**: `mcut-stream` og `mcut-sm` støtter nativt forenklet kinesisk, tradisjonell kinesisk, japansk, thailandsk og blande tekster på sju språk; `charabia` inneholder ikke japansk i frakoblet modus med standardfunksjoner, se [fullstendige testdetaljer](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
