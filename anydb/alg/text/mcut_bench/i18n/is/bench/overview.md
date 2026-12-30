![Samanburður á minnisnotkun og fjöltyngdum afköstum mcut og helstu Rust-orðgreiningarsafna](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Prófunarvettvangur: **Apple M2 Max** (`darwin · arm64 · staðbundin prófun · bench profile (LTO=fat)`), hver vél var safnað í aðskildu undirferli ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Eiginleiki | Kalt ræs­ing (ms) | Stöðugur lif­andi hrepp­ur (KB) | Hámark RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stöðugar skipt­ingar á hverju sinni |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 skipti / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 skipti / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 skipti / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 skipti / 662424 B |

- **Enginn stöðugur hrepp­ur og mjög lágt RSS**: `mcut-stream` / `mcut-sm` not­ast eingang­iliga af skrif­lausri bláð­síðun á `&'static [u8]`, `Init Heap = 0.0 KB`, sem spar­ar um eða stærð­argráðu af raun­verulegum minni í sömu mynd `jieba-rs` (32,5 MB hrepp­ur) og `charabia` (44,7 MB hrepp­ur).
- **Engin hrepp­sskipt­ing á hit­aleið**: `cut_each` straum­­inntak­linan fram­kvæmir `0` hrepps­skipt­ingar á hverri skipt­ingu texta­skjal­a; `jieba-rs` og `charabia` koma fram með `1` og fleiri­þúsund skipt­ingar á hverju sinni að sinni.
- **Fullt úrval af einfölduðu og hefðbundnu kínversku og fleiri tungumálum**: `mcut-stream` og `mcut-sm` styðja innbyggð einfalaða og hefðbundið kínverskt, japönsku, taílensku og texta sem blanda saman sjö tungumálum; `charabia` inniheldur ekki japönsku í sjálfgefinum eiginleika í ótengdu stöðu, sjá [fullar upplýsingar um prófunarnar](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
