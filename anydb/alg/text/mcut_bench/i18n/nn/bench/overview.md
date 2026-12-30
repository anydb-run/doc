![Samanlikning av minnebruk og fleirspråkleg gjennomstrøyming mellom mcut og leiande Rust-tokeniseringsbibliotek](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplattform: **Apple M2 Max** (`darwin · arm64 · 本机实测 · bench profile (LTO=fat)`), kvar motor blir samla isolert i ein eigen underprosess ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Kalde start (ms) | Perverande Live-heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Per allokering i stabil tilstand |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 gonger / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 gonger / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 gong / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 gonger / 662424 B |

- **Null heap-perveranse og svært låg RSS**: `mcut-stream` / `mcut-sm` brukar berre read-only sidefeil-mapping via `&'static [u8]`, `Init Heap = 0.0 KB`, og sparar om lag ein orden av storleik fysisk minne samanlikna med `jieba-rs` (32.5 MB heap) og `charabia` (44.7 MB heap).
- **Null heap-allokering på varma vegen**: `cut_each` stremsamt grensesnitt utfører `0` heap-allokeringar per dokumentdeling; `jieba-rs` og `charabia` skaper høvesvis `1` og over tusen heap-allokeringar per gang.
- **Fulldekning av forenkla og tradisjonelt kinesisk samt fleirspråk**: `mcut-stream` og `mcut-sm` støttar opphavleg forenkla kinesisk, tradisjonelt kinesisk, japansk, thailandsk og blanda tekst på sju språk; `charabia` inkluderer ikkje japansk under standardinnstillingane for offlinebruk, sjå [den fullstendige vurderingsdetaljen](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
