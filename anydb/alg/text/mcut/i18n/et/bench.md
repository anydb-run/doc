![mcut ja levinumate Rust tokeniseerimisteekide mälukasutuse ning mitmekeelse läbilaskevõime võrdlus](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Testplatvorm: **Apple M2 Max** (`darwin · arm64 · kohapealne test · bench profile (LTO=fat)`), iga mootori tulemused koguti isoleeritud alamprotsessis ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Mootor | Külm käivitamine (ms) | Residentne elav heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stsioonilaadne jaotus ühiku kohta |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 korda / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 korda / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 kord / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 korda / 662424 B |

- **Nulli heapi residentne ja äärmiselt madal RSS**: `mcut-stream` / `mcut-sm` kasutavad ainult `&'static [u8]` lugemis ainult nõudluspagerimist, `Init Heap = 0.0 KB`, suund umbes ühe suurusjärku füüsilist määrt võrreldes `jieba-rs` (32,5 MB heap) ja `charabia` (44,7 MB heap)ga.
- **Kuumal teel nulli heapi jaotuseid**: `cut_each` voogudevahetuse liides teostab iga dokumendi jagamisel `0` heapi jaotust; `jieba-rs` ja `charabia` tekitavad iga kord vastavalt `1` ja tuhandeid heapi jaotuseid.
- **Täielik tugi lihtsustatud ja traditsioonilisele hiina keelele ning mitmele keelele**: `mcut-stream` ja `mcut-sm` toetavad loomulikult lihtsustatud hiina, traditsioonilise hiina, jaapani, tai keelt ning seitsme keele segatekste; `charabia` ei sisalda vaikimisi võrguühenduseta režiimis jaapani keelt, täpsemalt vt [täielik hindamisdetail](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
