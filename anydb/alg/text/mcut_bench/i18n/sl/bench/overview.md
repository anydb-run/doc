![Primerjava porabe pomnilnika in večjezične predelovalne zmogljivosti mcuta in glavnih knjižnic za razdrezovanje besed v Rustu](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Meritvena platforma: **Apple M2 Max** (`darwin · arm64 · lokalna meritev · bench profile (LTO=fat)`), posamezna okolja so izolirano merjena v ločenih podprocesih ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Modul | Gehla zagon (ms) | Stalni Live kopič (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabilno stanje – dodelitev na operacijo |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 krat / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 krat / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 krat / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 krat / 662424 B |

- **Ni stalne rabe kopiča in izjemno nizka RSS**: `mcut-stream` / `mcut-sm` uporabljata izključno bralno mapiranje strani prek `&'static [u8]`, `Init Heap = 0.0 KB`, kar pomeni prihranek približno enega reda velikosti fizičnega pomnilnika v primerjavi s `jieba-rs` (32,5 MB kopiča) in `charabia` (44,7 MB kopiča).
- **Ni dodelitev iz kopiča na toplotni poti**: vmesnik za pretok `cut_each` pri vsakem rezanju dokumenta izvede `0` dodelitev iz kopiča; `jieba-rs` in `charabia` pri vsakem poku ustvarita oziroma `1` oziroma tisoče dodelitev iz kopiča.
- **Celovita pokritost poenostavljene in tradicionalne kitajščine ter več jezikov**: `mcut-stream` in `mcut-sm` izvorno podpirata poenostavljeno kitajščino, tradicionalno kitajščino, japonščino, tajščino ter mešana besedila v sedmih jezikih; `charabia` v privzetem načinu brez povezave ne vključuje japonščine, podrobnosti so na voljo v [celovitem poročilu o preskusih](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
