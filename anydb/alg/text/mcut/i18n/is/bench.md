![Samanburður á mcut og helstu Rust skiptingarbiblíum – minnismagn og gagnflæði á mörgum tungumálum](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Prófunarvettvangur: **Apple M2 Max** (`darwin · arm64 · prófað á staðnum · bench profile (LTO=fat)`), gögnin söfnuð fyrir hvern möttul í sérstökum undirferlum aðskilinnar ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Umfjöllunartól | Kalt ræs (ms) | Fastur Live-hópur (KB) | Hámark RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stöðug hópskipting / sinn |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 sinnum / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 sinnum / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 sinni / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 sinnum / 662424 B |

- **Núll-hópsfesting og mjög lágt RSS**: `mcut-stream` / `mcut-sm` notar eingöngu `&'static [u8]` aðeins lesanleg blaðsl eftir þörf, `Init Heap = 0.0 KB`, og sparar um eina stigarstærð af líkamlegri minni miðað við `jieba-rs`（32,5 MB hópur）og `charabia`（44,7 MB hópur）.
- **Hitaleið með núll-hópskipting**: Streymiflertösk `cut_each` framkvæmir `0` hópskiptingar á hverri skjalaflokkun; `jieba-rs` og `charabia` búa til `1` og yfir þúsund hópskiptingar í hverju sinni, í sömu röð.
- **Fullt úrval einfaldrar og hefðbundinnar kínversku auk fleiri tungumála**: `mcut-stream` og `mcut-sm` styðja innbyggð einfaldaða kínversku, hefðbundna kínversku, japönsku, taílensku og texta sem blanda saman sjö tungumálum; `charabia` inniheldur ekki japönsku með sjálfgefnum afnettnum eiginleikum, sjá [ítarlegar niðurstöður prófunar](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
