![Primerjava mcut z vodilnimi Rust knjižnicami za tokenizacijo glede porabe pomnilnika in večjezične prepustnosti](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platforma za meritev: **Apple M2 Max** (`darwin · arm64 · lokalno merjeno · bench profile (LTO=fat)`), vsak pogon je bil ločeno izmerjen v lastnem podprocesu ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Hladen zagon (ms) | Rezidentna aktivna zbera (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Stabilno stanje: dodelitve na klic |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 krat / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 krat / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 krat / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 krat / 662424 B |

- **Ničelna rezidentna zbera in izjemno nizka RSS**: `mcut-stream` / `mcut-sm` zahtevata samo bralno kartiranje strani prek `&'static [u8]`, `Začetna zbera = 0,0 KB`, kar pomeni prihranek približno enega reda velikosti fizikalnega pomnilnika glede na `jieba-rs` (zbera 32,5 MB) in `charabia` (zbera 44,7 MB).
- **Ničelno dodeljevanje na vroči poti**: potokovni vmesnik `cut_each` pri vsaki segmentaciji dokumenta izvede `0` dodelitev zbere; `jieba-rs` in `charabia` pri vsaki izvedbi ustvarita posamično `1` oziroma tisoče dodelitev zbere.
- **Celovita pokritost poenostavljene in tradicionalne kitajščine ter večjezičnosti**: `mcut-stream` in `mcut-sm` izvorno podpirata poenostavljeno kitajščino, tradicionalno kitajščino, japonščino, tajščino ter mešana besedila sedmih jezikov; `charabia` v privzetih značilnostih brez povezave ne vključuje japonščine, podrobnosti so v [celotnem poročilu o preskusih](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
